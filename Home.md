# Recruitment Application Wiki
This page details the architecture and related information for further development of the application.
* [Architecture](#Architecture)
  * [Use cases](#use-cases)
  * [Endpoints](#Endpoints)
  * [Express.js](#expressjs)
  * [Sequelize with PostgreSQL](##sequelize-with-postgresql)
  * [Logs](#Logs)
  * [Heroku hosting](#heroku-hosting)
* [API Reference](#API-reference)

# Architecture
The application is designed with the MVVM design pattern and uses RESTful APIs with client side rendering. It is written in Node.js using the Express.js framework. 
This project also includes a simple React.js web client which is not covered in this wiki. 

This section gives a brief overview of each application layer. Read the [API Reference](#api-reference) or the [endpoints](#endpoints) section for more information.
### View

The View is the entry point for the server. Using the Express framework, the view layer is split into separate routes, each handling their own [endpoints](#endpoints). 
### Controller

The Controller layer is separated into multiple controllers, each handling a specific set of operations, handling all calls to the other layers. The current implementation includes controllers handling users, applications and content. 
### Model

The Model layer holds all entities and data transfer objects (DTOs). The entities are mapped to database tables using the Sequelize framework.
### Integration

The Integration layer handles all calls to the database using the entities in the Model. The database used is further described [here](#sequelize-with-postgresql)
### Util

The tools in this layer handles either input validation and sanitization or logging. [Logs](#logs) are stored in a [separate database](#sequelize-with-postgresql) and mostly consist of truncated error stack traces. 

The image below shows the application structure and connections.

<img src="https://github.com/ralvarezkth/IV1201/blob/main/wiki/image/IV1201%20-%20Folder%20Structure.jpeg?raw=true" width="800">
  
***
## Endpoints

This section gives an overview of the implemented endpoints

### GET /admin, PUT /admin:id

These endpoints are handled by AdminRouter and are used to retrieve applications or to update the status of an existing application.

### POST /apply (GET /apply)

This endpoint is handled by ApplyRouter and is not fully implemented. It is supposed to be used to post application forms. 
The router currently only accepts GET requests as a proof-of-concept for limited endpoint access without the proper JSON web token given only to users that are logged in. 

### GET /content, GET /content/:id

These endpoints are handled by ContentRouter and are used to retrieve content in the form of available languages or available content fragments for a specified language when providing an id.

### GET /login

This endpoint is handled by LoginRouter and is used for login.
It accepts two query parameters: 'username' and 'password',
e.g. GET /login?username=someuser&password=secret

### POST /register

This endpoint is handled by RegisterRouter and is used for Applicant account creation.
The request body should contain an object called newUser with the properties
firstName, lastName, username, password, email and ssn.

***
## Use Cases

This section details the fully implemented use cases. The remaining use cases can be implemented using similar patterns.
### Create Account

In this use case we have a user creating an account for an applicant user type. The client sends a POST request to the /register endpoint and the request is handled and routed by RegisterRouter. A UserDTO is created with the provided user data and sent to the userController which routes the call to UserDAO. The user is stored in the database using the Model entities Person and Applicant, each holding part of the user data. Any errors thrown are logged in the log database using the logger in the Util layer. 

<img src="https://github.com/ralvarezkth/IV1201/blob/main/wiki/image/IV1201%20-%20Register%20UC.jpeg?raw=true" width="800">

### Login

The login use case has the user sending their username and password as query parameters in a GET request to the /login endpoint. The request is handled by the loginRouter which calls UserDAO through userController. UserDAO retrieves the user by username and compare its password with the provided password. A match results in the return of the user entity corresponding to the provided username. The loginRouter uses that user's id to sign a JSON web token and then returns the token along with the user entity. 

<img src="https://github.com/ralvarezkth/IV1201/blob/main/wiki/image/IV1201%20-%20Login%20UC.jpeg?raw=true" width="800">

Remaining use cases that have not been fully modeled include: Apply for a position, List applications and Show application.

## Express.js

This section gives a brief overview of how Express is used

app.js in the root directory initializes the Express app
```
const express = require('express');
const app = express();
```
Each router handles a specific endpoint, also any middleware used is specified here, e.g.
```
app.use('/', IndexRouter);
app.use('/admin', AdminRouter);
app.use('/apply', verifyToken, authApplicant, ApplyRouter);
app.use('/content', ContentRouter);
app.use('/login', LoginRouter);
app.use('/register', RegisterRouter);
```
This results in routers operating on their respective root directories, e.g. LoginRouter
```
router.get('/', function(req, res) {...}
router.post('/', function(req, res) {...}
```
Some example usage of the request and response objects (req, res).

Returning a user and token to the client
```
res.json({user, token});
``` 
Extracting query parameters from the request
```
const username = req.query.username;
const password = req.query.password;
```
For further information on Express, read their [API Reference](https://expressjs.com/en/4x/api.html)

## Sequelize with PostgreSQL

This section gives an overview of the database and ORM framework used for the application.

[Sequelize](https://sequelize.org/v4/) is a promise-based ORM for Node.js with solid transaction support. This application uses PostgreSQL which can be paired effectively with Sequelize. Using model entities representing database tables there is no need for any SQL in the code. 

Integration layer classes establish a connection by creating a new Sequelize instance in the constructor. The code below shows how a connection is made to a local database using mostly default configurations. By defining that table names are frozen we make sure that table names are not automatically changed to their plural forms. 
```
this.database = new Sequelize('dbtest', 'postgres', 'admin', {
    host: 'localhost',
    port: '5432',
    dialect: 'postgres',
    define: {
        freezeTableName: true
    }
});
```
The model entities are initialized using the .init method on each model
```
static createModel(sequelize) {
    Person.init({
        id: {
            type: DataTypes.INTEGER,
            allowNull: false,
            unique: true,
            autoIncrement: true,
            primaryKey: true
        },
        firstName: {
            field: 'first_name',
            type: DataTypes.STRING,
            allowNull: false
        },
        lastName: {
            field: 'last_name',
            ...
``` 
The actual database tables are created automatically if non existent
```
this.database.sync();
```
[Managed transactions](https://sequelize.org/v4/manual/tutorial/transactions.html) are used to simplify the code, having commits and rollbacks managed automatically. Rollbacks can however be forced by throwing an error within the transaction. 
```
return await this.database.transaction(async (t) => {
    const createdPerson = await Person.create(newPerson, {transaction: t});
    const newApplicant = new ApplicantDTO(createdPerson.id, email, ssn);
    // throw Error to force rollback
    const createdApplicant = await Applicant.create(newApplicant, {include: Person, transaction: t});

    return ...
```
For further information on Sequelize, read their [API Reference](https://sequelize.org/v4/identifiers.html)

The database design can be viewed in the image below

<img src="https://github.com/ralvarezkth/IV1201/blob/main/wiki/image/IV1201%20-%20Recruit%20DB%201.jpeg?raw=true" width="800">

## Logs
Logging is handled by the utility class logger.js which logs events into a separate database, much is the same way as for the application database.
The code below shows how a connection is made to a local database using mostly default configurations. 
```
this.logger = new Sequelize('recruit-log', 'postgres', 'admin', {
    host: 'localhost',
    port: '5432',
    dialect: 'postgres',
    define: {
        freezeTableName: true
    }
});
``` 
In the current implementation, the log contains error stack traces and other useful error messages related to failed login attempts. 
A log entry is created using the logEntry model entity.
```
LogEntry.create(new LogEntryDTO(...));
``` 

## Heroku hosting

The application is hosted on [Heroku](https://www.heroku.com) servers with built in PostgreSQL database support in the form of addons. Both application and databases can be scaled according to the required needs using different plans. The current database plans are set to "hobby-dev" which are very limited but free and perfect for a proof-of-concept. The Heroku app repository is directly connected to the repository on GitHub. The Heroku pipeline currently has two stages in use, dev and main. Any code pushed to the dev branch is automatically copied over to the Heroku dev app. The same goes for the main branch which copies over to the Heroku main app. 

Hosting a React.js app along with the server requires some additional configurations in package.json in the form of a script
```
"scripts": {
   "heroku-postbuild": "cd client && npm install && npm run build"
```
The databases are connected using environment variables. Note the additional required dialect options regarding ssl:
```
this.database = new Sequelize(process.env.DATABASE_URL, {
    dialect: 'postgres',
    define: {
        freezeTableName: true
    },
    dialectOptions: {
        ssl: {
            require: true,
            rejectUnauthorized: false
        }
    }
})

```
The logging database is connected in the same way but using a different environment variable:
```
process.env.HEROKU_POSTGRESQL_BRONZE_URL
```
All environment variables can be found by either using the website gui or the Heroku CLI:
```
heroku config
```
Read their [API Reference](https://devcenter.heroku.com/articles/platform-api-reference) to learn more. 

***
# API Reference
* [Controllers](#controllers)
  * [ApplicationController](#applicationcontroller)
  * [ContentController](#contentcontroller)
  * [UserController](#usercontroller)
* [Model entities and DTOs](#model-entities-and-dtos)
  * [Applicant](#applicant)
  * [ApplicantDTO](#applicantdto)
  * [Application](#application)
  * [ApplicationCompetence](#applicationcompetence)
  * [ApplicationDTO](#applicationdto)
  * [Availability](#vailability)
  * [Competence](#competence)
  * [Content](#content)
  * [ContentDTO](#contentdto)
  * [ContentFragment](#contentfragment)
  * [Duration](#duration)
  * [Fragment](#fragment)  
  * [LogEntry](#logentry)
  * [LogEntryDTO](#logentrydto)
  * [Person](#person)
  * [PersonDTO](#persondto)
  * [Recruiter](#recruiter)
  * [Status](#status)
  * [UserDTO](#userdto)
* [Integration](#integration)
  * [ApplicationDAO](#applicationdao)
  * [ContentDAO](#contentdao)
  * [UserDAO](#userdao)
* [Util](#util)
  * [Logger](#logger)
  * [ValidatorUtil](#validatorutil)

***
## Controllers

<a name="ApplicationController"></a>

## ApplicationController
**Kind**: global class

* [ApplicationController](#ApplicationController)
    * [new ApplicationController()](#new_ApplicationController_new)
    * [.getApplication()](#ApplicationController+getApplication) ⇒ <code>languages</code>
    * [.getApplications()](#ApplicationController+getApplications) ⇒ <code>languages</code>

<a name="new_ApplicationController_new"></a>

### new ApplicationController()
Creates a new instance of this class and attaches a new ContentDAO instance.
Upon creation the ContentDAO instance will attempt to connect to the database.

**Throws**:

- Throws an exception if unable to connect to the database.

<a name="ApplicationController+getApplication"></a>

### applicationController.getApplication() ⇒ <code>languages</code>
Gets list of available languages (content).

**Kind**: instance method of [<code>ApplicationController</code>](#ApplicationController)
**Returns**: <code>languages</code> - languages The list of available languages.
**Throws**:

- Throws an exception if unable to fetch a list of available languages from database.

<a name="ApplicationController+getApplications"></a>

### applicationController.getApplications() ⇒ <code>languages</code>
Gets list of available languages (content).

**Kind**: instance method of [<code>ApplicationController</code>](#ApplicationController)
**Returns**: <code>languages</code> - languages The list of available languages.
**Throws**:

- Throws an exception if unable to fetch a list of available languages from database.

<a name="ContentController"></a>

## ContentController
**Kind**: global class

* [ContentController](#ContentController)
    * [new ContentController()](#new_ContentController_new)
    * [.getLanguages()](#ContentController+getLanguages) ⇒ <code>languages</code>
    * [.getContent(id)](#ContentController+getContent) ⇒ <code>ContentDTO</code>

<a name="new_ContentController_new"></a>

### new ContentController()
Creates a new instance of this class and attaches a new ContentDAO instance.
Upon creation the ContentDAO instance will attempt to connect to the database.

**Throws**:

- Throws an exception if unable to connect to the database.

<a name="ContentController+getLanguages"></a>

### contentController.getLanguages() ⇒ <code>languages</code>
Gets list of available languages (content).

**Kind**: instance method of [<code>ContentController</code>](#ContentController)
**Returns**: <code>languages</code> - languages The list of available languages.
**Throws**:

- Throws an exception if unable to fetch a list of available languages from database.

<a name="ContentController+getContent"></a>

### contentController.getContent(id) ⇒ <code>ContentDTO</code>
Gets dynamic content for the client side view (content).

**Kind**: instance method of [<code>ContentController</code>](#ContentController)
**Returns**: <code>ContentDTO</code> - content The actual content of the active language.
**Throws**:

- Throws an exception if unable to fetch linguistic content from database.


| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | The id of the active language. |

<a name="UserController"></a>

## UserController
**Kind**: global class

* [UserController](#UserController)
    * [new UserController()](#new_UserController_new)
    * [.setUser(user)](#UserController+setUser) ⇒ <code>UserDTO</code>
    * [.getUser(username, password)](#UserController+getUser) ⇒ <code>Person</code>
    * [.getApplicant(id)](#UserController+getApplicant) ⇒ <code>Applicant</code>

<a name="new_UserController_new"></a>

### new UserController()
Creates a new instance of this class and attaches a new UserDAO instance.
Upon creation the UserDAO instance will attempt to connect to the database.

**Throws**:

- Throws an exception if unable to connect to the database.

<a name="UserController+setUser"></a>

### userController.setUser(user) ⇒ <code>UserDTO</code>
Creates a new applicant type user in the database.

**Kind**: instance method of [<code>UserController</code>](#UserController)
**Returns**: <code>UserDTO</code> - createdUser The created user.
**Throws**:

- Throws an exception if unable to create the specified user.


| Param | Type | Description |
| --- | --- | --- |
| user | <code>UserDTO</code> | The user to be created. |

<a name="UserController+getUser"></a>

### userController.getUser(username, password) ⇒ <code>Person</code>
Retrieves a user with matching username and password.

**Kind**: instance method of [<code>UserController</code>](#UserController)
**Returns**: <code>Person</code> - The user with matching username and password.

| Param | Type | Description |
| --- | --- | --- |
| username | <code>string</code> | The username to be found in the database. |
| password | <code>string</code> | The password to be checked if matching he one in the database. |

<a name="UserController+getApplicant"></a>

### userController.getApplicant(id) ⇒ <code>Applicant</code>
Retrieves a user of type applicant by matching the parameter id.

**Kind**: instance method of [<code>UserController</code>](#UserController)
**Returns**: <code>Applicant</code> - The applicant with person id matching the parameter id.

| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | The applicant person id to be searched for in the database. |
***

## Model entities and DTOs

<a name="Applicant"></a>

## Applicant
An Applicant entity representing an applicant user type of the recruitment application.

**Kind**: global class
<a name="Applicant.createModel"></a>

### Applicant.createModel(sequelize) ⇒ [<code>Applicant</code>](#Applicant)
Initializes the model.

**Kind**: static method of [<code>Applicant</code>](#Applicant)
**Returns**: [<code>Applicant</code>](#Applicant) - A sequelize model describing the Applicant entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | A sequelize connection instance object. |

<a name="ApplicantDTO"></a>

## ApplicantDTO
A DTO representing an applicant user type of the recruitment application.

**Kind**: global class
<a name="new_ApplicantDTO_new"></a>

### new ApplicantDTO(id, email, ssn, createdAt, updatedAt, deletedAt)

| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | The id of the applicant. This field is auto-generated and need not be provided. |
| email | <code>string</code> | The email address of the applicant. |
| ssn | <code>string</code> | The social security number of the applicant. |
| createdAt | <code>string</code> | The time when the applicant was created. This field is auto-generated and need not be provided. |
| updatedAt | <code>string</code> | The time when the applicant was last updated. This field is auto-generated and need not be provided. |
| deletedAt | <code>string</code> | The time when the applicant was deleted. This field is auto-generated and need not be provided. |

<a name="Application"></a>

## Application
The various languages to dynamically populate the view.

**Kind**: global class
<a name="Application.createModel"></a>

### Application.createModel(sequelize) ⇒ <code>Content</code>
**Kind**: static method of [<code>Application</code>](#Application)
**Returns**: <code>Content</code> - A sequelize model describing the Content entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | The sequelize connection instance object |

<a name="ApplicationCompetence"></a>

## ApplicationCompetence
The various languages to dynamically populate the view.

**Kind**: global class
<a name="ApplicationCompetence.createModel"></a>

### ApplicationCompetence.createModel(sequelize) ⇒ <code>Content</code>
**Kind**: static method of [<code>ApplicationCompetence</code>](#ApplicationCompetence)
**Returns**: <code>Content</code> - A sequelize model describing the Content entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | The sequelize connection instance object |

<a name="ApplicationDTO"></a>

## ApplicationDTO
Linguistic (content) to populate the client side view of the application.

**Kind**: global class
<a name="new_ApplicationDTO_new"></a>

### new ApplicationDTO(id, menuHome, menuLogin, menuRegister, menuApply)

| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | The id of the language. This field is auto-generated and need not be provided. |
| menuHome | <code>string</code> | The content of the home link. |
| menuLogin | <code>string</code> | The content of the login link. |
| menuRegister | <code>string</code> | The content of the registration link. |
| menuApply | <code>string</code> | The content of the apply link. |

<a name="Availability"></a>

## Availability
The various languages to dynamically populate the view.

**Kind**: global class
<a name="Availability.createModel"></a>

### Availability.createModel(sequelize) ⇒ <code>Content</code>
**Kind**: static method of [<code>Availability</code>](#Availability)
**Returns**: <code>Content</code> - A sequelize model describing the Content entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | The sequelize connection instance object |

<a name="Competence"></a>

## Competence
The various languages to dynamically populate the view.

**Kind**: global class
<a name="Competence.createModel"></a>

### Competence.createModel(sequelize) ⇒ <code>Content</code>
**Kind**: static method of [<code>Competence</code>](#Competence)
**Returns**: <code>Content</code> - A sequelize model describing the Content entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | The sequelize connection instance object |

<a name="Content"></a>

## Content
The various languages to dynamically populate the view.

**Kind**: global class
<a name="Content.createModel"></a>

### Content.createModel(sequelize) ⇒ [<code>Content</code>](#Content)
**Kind**: static method of [<code>Content</code>](#Content)
**Returns**: [<code>Content</code>](#Content) - A sequelize model describing the Content entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | The sequelize connection instance object |

<a name="ContentDTO"></a>

## ContentDTO
Linguistic (content) to populate the client side view of the application.

**Kind**: global class
<a name="new_ContentDTO_new"></a>

### new ContentDTO(id, menuHome, menuLogin, menuRegister, menuApply)

| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | The id of the language. This field is auto-generated and need not be provided. |
| menuHome | <code>string</code> | The content of the home link. |
| menuLogin | <code>string</code> | The content of the login link. |
| menuRegister | <code>string</code> | The content of the registration link. |
| menuApply | <code>string</code> | The content of the apply link. |

<a name="ContentFragment"></a>

## ContentFragment
The many-to-many mapping between the languages and the actual content.

**Kind**: global class
<a name="ContentFragment.createModel"></a>

### ContentFragment.createModel(sequelize) ⇒ [<code>ContentFragment</code>](#ContentFragment)
**Kind**: static method of [<code>ContentFragment</code>](#ContentFragment)
**Returns**: [<code>ContentFragment</code>](#ContentFragment) - A sequelize model describing the ContentFragment entity.


| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | The sequelize connection instance object |

<a name="Duration"></a>

## Duration
The various languages to dynamically populate the view.

**Kind**: global class
<a name="Duration.createModel"></a>

### Duration.createModel(sequelize) ⇒ <code>Content</code>
**Kind**: static method of [<code>Duration</code>](#Duration)
**Returns**: <code>Content</code> - A sequelize model describing the Content entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | The sequelize connection instance object |

<a name="Fragment"></a>

## Fragment
The many-to-many mapping between the languages and the actual content.

**Kind**: global class
<a name="Fragment.createModel"></a>

### Fragment.createModel(sequelize) ⇒ [<code>Fragment</code>](#Fragment)
**Kind**: static method of [<code>Fragment</code>](#Fragment)
**Returns**: [<code>Fragment</code>](#Fragment) - A sequelize model describing the Fragment entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | The sequelize connection instance object |

<a name="LogEntry"></a>

## LogEntry
A LogEntry entity representing a log entry in the log.

**Kind**: global class
<a name="LogEntry.createModel"></a>

### LogEntry.createModel(sequelize) ⇒ [<code>LogEntry</code>](#LogEntry)
Initializes the model.

**Kind**: static method of [<code>LogEntry</code>](#LogEntry)
**Returns**: [<code>LogEntry</code>](#LogEntry) - A sequelize model describing the LogEntry entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | A sequelize connection instance object. |

<a name="LogEntryDTO"></a>

## LogEntryDTO
A DTO representing a log entry in the log.

**Kind**: global class
<a name="new_LogEntryDTO_new"></a>

### new LogEntryDTO(id, event, createdAt, updatedAt, deletedAt)

| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | The id of the log entry. This field is auto-generated and need not be provided. |
| event | <code>string</code> | The event to be logged. |
| createdAt | <code>string</code> | The time when the log entry was created. This field is auto-generated and need not be provided. |
| updatedAt | <code>string</code> | The time when the log entry was last updated. This field is auto-generated and need not be provided. |
| deletedAt | <code>string</code> | The time when the log entry was deleted. This field is auto-generated and need not be provided. |

<a name="Person"></a>

## Person
A Person entity representing a user of the recruitment application.

**Kind**: global class
<a name="Person.createModel"></a>

### Person.createModel(sequelize) ⇒ [<code>Person</code>](#Person)
Initializes the model.

**Kind**: static method of [<code>Person</code>](#Person)
**Returns**: [<code>Person</code>](#Person) - A sequelize model describing the Person entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | A sequelize connection instance object. |

<a name="PersonDTO"></a>

## PersonDTO
A DTO representing a user of the recruitment application.

**Kind**: global class
<a name="new_PersonDTO_new"></a>

### new PersonDTO(id, firstName, lastName, username, password, failedLoginAttempts, createdAt, updatedAt, deletedAt)

| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | The id of the person. This field is auto-generated and need not be provided. |
| firstName | <code>string</code> | The first name of the person. |
| lastName | <code>string</code> | The last name of the person. |
| username | <code>string</code> | The username of the person. |
| password | <code>string</code> | The password of the person. |
| failedLoginAttempts | <code>integer</code> | The number of failed login attempts. This field is used internally and should not be provided. |
| createdAt | <code>string</code> | The time when the person was created. This field is auto-generated and need not be provided. |
| updatedAt | <code>string</code> | The time when the person was last updated. This field is auto-generated and need not be provided. |
| deletedAt | <code>string</code> | The time when the person was deleted. This field is auto-generated and need not be provided. |

<a name="Recruiter"></a>

## Recruiter
The various languages to dynamically populate the view.

**Kind**: global class
<a name="Recruiter.createModel"></a>

### Recruiter.createModel(sequelize) ⇒ <code>Content</code>
**Kind**: static method of [<code>Recruiter</code>](#Recruiter)
**Returns**: <code>Content</code> - A sequelize model describing the Content entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | The sequelize connection instance object |

<a name="Status"></a>

## Status
The various languages to dynamically populate the view.

**Kind**: global class
<a name="Status.createModel"></a>

### Status.createModel(sequelize) ⇒ <code>Content</code>
**Kind**: static method of [<code>Status</code>](#Status)
**Returns**: <code>Content</code> - A sequelize model describing the Content entity.

| Param | Type | Description |
| --- | --- | --- |
| sequelize | <code>Sequelize</code> | The sequelize connection instance object |

<a name="UserDTO"></a>

## UserDTO
This class includes the fields of the corresponding person entity.itment application.

**Kind**: global class
<a name="new_UserDTO_new"></a>

### new UserDTO(id, firstName, lastName, username, password, email, ssn)

| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | The id of the user. This field is auto-generated and need not be provided. |
| firstName | <code>string</code> | The first name of the user. |
| lastName | <code>string</code> | The last name of the user. |
| username | <code>string</code> | The username of the user. |
| password | <code>string</code> | The password of the user. |
| email | <code>string</code> | The email address of the user. |
| ssn | <code>string</code> | The social security number of the user. |

***

## Integration

<a name="ApplicationDAO"></a>

## ApplicationDAO
This class handles all content-specific communication with the database.

**Kind**: global class

* [ApplicationDAO](#ApplicationDAO)
    * [new ApplicationDAO()](#new_ApplicationDAO_new)
    * [.getApplications()](#ApplicationDAO+getApplications) ⇒

<a name="new_ApplicationDAO_new"></a>

### new ApplicationDAO()
Creates a new instance of this class and initializes the database connection
using the environment variable DATABASE_URL, or using the default credentials 
for a local database.
Initialization creates the model entities and the required database tables 
if they are non-existent.

**Throws**:

- Throws an exception if unable to connect to the database.

<a name="ApplicationDAO+getApplications"></a>

### applicationDAO.getApplications() ⇒
Gets the available languages from the database and returns holding the data if successful
or throws a GetLanguagesFailedError exception otherwise.

**Kind**: instance method of [<code>ApplicationDAO</code>](#ApplicationDAO)
**Returns**: promise holding available languages.
**Throws**:

- GetLanguagesFailedError exception if database call fails.

<a name="ContentDAO"></a>

## ContentDAO
This class handles all content-specific communication with the database.

**Kind**: global class

* [ContentDAO](#ContentDAO)
    * [new ContentDAO()](#new_ContentDAO_new)
    * [.getLanguages()](#ContentDAO+getLanguages) ⇒
    * [.getContent(id)](#ContentDAO+getContent) ⇒

<a name="new_ContentDAO_new"></a>

### new ContentDAO()
Creates a new instance of this class and initializes the database connection
using the environment variable DATABASE_URL, or using the default credentials 
for a local database.
Initialization creates the model entities and the required database tables 
if they are non-existent.

**Throws**:

- Throws an exception if unable to connect to the database.

<a name="ContentDAO+getLanguages"></a>

### contentDAO.getLanguages() ⇒
Gets the available languages from the database and returns holding the data if successful
or throws a GetLanguagesFailedError exception otherwise.

**Kind**: instance method of [<code>ContentDAO</code>](#ContentDAO)
**Returns**: promise holding available languages.
**Throws**:

- GetLanguagesFailedError exception if database call fails.

<a name="ContentDAO+getContent"></a>

### contentDAO.getContent(id) ⇒
Gets the content fragments for the specified languages and returns a promise holding the data
if successful, or throws a GetContentFailedError exception otherwise.

**Kind**: instance method of [<code>ContentDAO</code>](#ContentDAO)
**Returns**: promise holding content fragment data.
**Throws**:

- GetContentFailedError exception if database call fails.


| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | id of specified language for which to return the content fragment data for. |

<a name="UserDAO"></a>

## UserDAO
This class handles all user-specific communication with the database.

**Kind**: global class

* [UserDAO](#UserDAO)
    * [new UserDAO()](#new_UserDAO_new)
    * [.setUser(user)](#UserDAO+setUser) ⇒ <code>UserDTO</code>
    * [.getUser(username, password)](#UserDAO+getUser) ⇒ <code>Person</code>
    * [.getApplicant(id)](#UserDAO+getApplicant) ⇒ <code>Applicant</code>

<a name="new_UserDAO_new"></a>

### new UserDAO()
Creates a new instance of this class and initializes the database connection
using the environment variable DATABASE_URL, or using the default credentials 
for a local database.
Initialization creates the model entities and the required database tables 
if they are non-existent.

**Throws**:

- Throws an exception if unable to connect to the database.

<a name="UserDAO+setUser"></a>

### userDAO.setUser(user) ⇒ <code>UserDTO</code>
Stores a new applicant user type in the database.

**Kind**: instance method of [<code>UserDAO</code>](#UserDAO)
**Returns**: <code>UserDTO</code> - createdUser The created user
**Throws**:

- Throws an exception if unable to set the specified user.


| Param | Type | Description |
| --- | --- | --- |
| user | <code>UserDTO</code> | The user to be created |

<a name="UserDAO+getUser"></a>

### userDAO.getUser(username, password) ⇒ <code>Person</code>
Retrieves a user as a Person entity from the database by username and compares 
its password with the provided password. The parameters are validated and sanitized
before use. 
Repeated failed login attempts are logged.

**Kind**: instance method of [<code>UserDAO</code>](#UserDAO)
**Returns**: <code>Person</code> - The found person.
**Throws**:

- Throws an exception if unable to retrieve Person or if the provided password is incorrect.


| Param | Type | Description |
| --- | --- | --- |
| username | <code>string</code> | The username to find in the database. |
| password | <code>string</code> | The password to compare with |

<a name="UserDAO+getApplicant"></a>

### userDAO.getApplicant(id) ⇒ <code>Applicant</code>
Retrieves a user as an Applicant entity from the database by the user id.
The parameter is validated and sanitized before use.

**Kind**: instance method of [<code>UserDAO</code>](#UserDAO)
**Returns**: <code>Applicant</code> - The applicant with the matching id or null if not found.

| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | The user id to find in the database. |

***

## Util

<a name="Logger"></a>

## Logger
**Kind**: global class

* [Logger](#Logger)
    * [new Logger()](#new_Logger_new)
    * [.log(event)](#Logger+log) ⇒ <code>LogEntry</code>

<a name="new_Logger_new"></a>

### new Logger()
Creates a new instance of this class and initializes the database connection
using the environment variable DATABASE_URL, or using the default credentials 
for a local database.
Initialization creates the model entities and the required database tables 
if they are non-existent.

**Throws**:

- Throws an exception if unable to connect to the database.

<a name="Logger+log"></a>

### logger.log(event) ⇒ <code>LogEntry</code>
Stores a log entry in the log.
The parameter is truncated to 2000 chars.

**Kind**: instance method of [<code>Logger</code>](#Logger)
**Returns**: <code>LogEntry</code> - createdLogEntry The stored log entry.
**Throws**:

- Throws an exception if unable to store the log entry


| Param | Type | Description |
| --- | --- | --- |
| event | <code>string</code> | The event to be logged. |

<a name="ValidatorUtil"></a>

## ValidatorUtil
This utility class is used to validate and sanitize input before use.

**Kind**: global class

* [ValidatorUtil](#ValidatorUtil)
    * [.validateUserId(id)](#ValidatorUtil+validateUserId) ⇒ <code>Object</code> \| <code>integer</code>
    * [.validateUserLogin(username, password)](#ValidatorUtil+validateUserLogin) ⇒ <code>Object</code> \| <code>string</code>
    * [.validateNewUser(user)](#ValidatorUtil+validateNewUser) ⇒ <code>Object</code> \| <code>UserDTO</code>

<a name="ValidatorUtil+validateUserId"></a>

### validatorUtil.validateUserId(id) ⇒ <code>Object</code> \| <code>integer</code>
Validates the provided id, checking for null or non integer values.

**Kind**: instance method of [<code>ValidatorUtil</code>](#ValidatorUtil)
**Returns**: <code>Object</code> \| <code>integer</code> - Returns an object containing the validation errors as Object.                          the validated id.

| Param | Type | Description |
| --- | --- | --- |
| id | <code>integer</code> | The user's provided id. |

<a name="ValidatorUtil+validateUserLogin"></a>

### validatorUtil.validateUserLogin(username, password) ⇒ <code>Object</code> \| <code>string</code>
Validates the provided username and password, checking if they are empty.
The username is also sanitized.

**Kind**: instance method of [<code>ValidatorUtil</code>](#ValidatorUtil)
**Returns**: <code>Object</code> \| <code>string</code> - Returns an object containing the validation errors as Object.error or
the validated and sanitized username.

| Param | Type | Description |
| --- | --- | --- |
| username | <code>string</code> | The user's provided username. |
| password | <code>string</code> | The user's provided password. |

<a name="ValidatorUtil+validateNewUser"></a>

### validatorUtil.validateNewUser(user) ⇒ <code>Object</code> \| <code>UserDTO</code>
Validates and sanitizes the values in the provided UserDTO instance.

**Kind**: instance method of [<code>ValidatorUtil</code>](#ValidatorUtil)
**Returns**: <code>Object</code> \| <code>UserDTO</code> - Returns an object containing the validation errors as Object.error or 
the validated and sanitized UserDTO instance.

| Param | Type | Description |
| --- | --- | --- |
| user | <code>UserDTO</code> | The UserDTO instance to be validated and sanitized. |

