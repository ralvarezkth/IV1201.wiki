## Documentation
This page details the architecture and related information for further development of the application.

* [Architecture](#Architecture)
  * [Frameworks](#Frameworks)
  * [Database and ORM](#Database-and-ORM)
  * [Logs](#Logs)
  * [Hosting](#Hosting)
  * [Naming conventions](#Naming-conventions)
* [Endpoints](#Endpoints)
* [API Reference](#API-reference)

***
## Architecture

### Frameworks

### Database and ORM

### Logs

### Hosting

### Naming conventions

***
## Endpoints

***
## API Reference
* [Controllers](#controllers)
  * [UserController](#UserController)
* [Integration](#integration)
  * [UserDAO](#userdao)
* [Model entities and DTOs](#model-entities-and-dtos)
  * [LogEntry](#logentry)
  * [LogEntryDTO](#logentrydto)
  * [Person](#person)
  * [PersonDTO](#persondto)
  * [Applicant](#applicant)
  * [ApplicantDTO](#applicantdto)
  * [UserDTO](#userdto)
* [Util](#util)
  * [ValidatorUtil](#validatorutil)
  * [Logger](#logger)

***
## Controllers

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
## Integration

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
## Model entities and DTOs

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
## Util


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

