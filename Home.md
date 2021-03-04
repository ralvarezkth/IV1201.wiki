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
    * [constructor()](#constructor)
    * [.setUser(user : UserDTO) : UserDTO](#setuseruser--userdto--userdto)
    * [.getUser(username : string, password : string) : Person](#getuserusername--string-password--string--person)
    * [.getApplicant(id : integer) : Applicant](#getapplicantid--integer--applicant)
* [Integration](#integration)
  * [UserDAO](#userdao)
    * [constructor()](#constructor-1)
    * [.setUser(user : UserDTO) : UserDTO](#setuseruser--userdto--userdto-1)
    * [.getUser(username : string, password : string) : Person](#getuserusername--string-password--string--person-1)
    * [.getApplicant(id : integer) : Applicant](#getapplicantid--integer--applicant-1)
* [Model entities and DTOs](#model-entities-and-dtos)
  * [LogEntry](#logentry)
    * [.createModel(sequelize : Sequelize) : LogEntry](#createmodelsequelize--sequelize--logentry)
  * [LogEntryDTO](#logentrydto)
    * [constructor(id : integer, event : string, createdAt : string, updatedAt : string, deletedAt : string](#constructorid--integer-event--string-createdat--string-updatedat--string-deletedat--string)
  * [Person](#person)
    * [.createModel(sequelize : Sequelize) : Person](#createmodelsequelize--sequelize--person)
  * [PersonDTO](#persondto)
    * [constructor(id : integer, firstName : string, lastName : string, username : string, password : string, failedLoginAttempts : integer, createdAt : string, updatedAt : string, deletedAt : string)](#constructorid--integer-firstname--string-lastname--string-username--string-password--string-failedloginattempts--integer-createdat--string-updatedat--string-deletedat--string)
  * [Applicant](#applicant)
    * [.createModel(sequelize : Sequelize) : Applicant](#createmodelsequelize--sequelize--applicant)
  * [ApplicantDTO](#applicantdto)
    * [constructor(id : integer, email : string, ssn : string, createdAt : string, updatedAt : string, deletedAt : string)](#constructorid--integer-email--string-ssn--string-createdat--string-updatedat--string-deletedat--string)
  * [UserDTO](#userdto)
    * [constructor(id : integer, firstName : string, lastName : string, username : string, password : string, email : string, ssn : string)](#constructorid--integer-firstname--string-lastname--string-username--string-password--string-email--string-ssn--string)
* [Util](#util)
  * [ValidatorUtil](#validatorutil)
    * [.validateUserId(id : integer) : Object|integer](#validateuseridid--integer--objectinteger)
    * [.validateUserLogin(username : string, password : string) : Object|string](#validateuserloginusername--string-password--string--objectstring)
    * [.validateNewUser(user : UserDTO) : Object|UserDTO](#validatenewuseruser--userdto--objectuserdto)
  * [constructor()](#constructor-2)
    * [.log(event : string) : void](#logevent--string--void)

***
## Controllers
### UserController
### constructor
### .setUser(user : UserDTO) : UserDTO

### .getUser(username : string, password : string) : Person

### .getApplicant(id : integer) : Applicant

***
## Integration

### UserDAO

### constructor

### .setUser(user : UserDTO) : UserDTO

### .getUser(username : string, password : string) : Person

### .getApplicant(id : integer) : Applicant

***
## Model entities and DTOs

### LogEntry

### .createModel(sequelize : Sequelize) : LogEntry

### LogEntryDTO

### constructor(id : integer, event : string, createdAt : string, updatedAt : string, deletedAt : string

### Person

### .createModel(sequelize : Sequelize) : Person

### PersonDTO

### constructor(id : integer, firstName : string, lastName : string, username : string, password : string, failedLoginAttempts : integer, createdAt : string, updatedAt : string, deletedAt : string)

### Applicant

### .createModel(sequelize : Sequelize) : Applicant

### ApplicantDTO

### constructor(id : integer, email : string, ssn : string, createdAt : string, updatedAt : string, deletedAt : string)

### UserDTO

### constructor(id : integer, firstName : string, lastName : string, username : string, password : string, email : string, ssn : string)

***
## Util

### ValidatorUtil

### .validateUserId(id : integer) : Object|integer

### .validateUserLogin(username : string, password : string) : Object|string

### .validateNewUser(user : UserDTO) : Object|UserDTO

### constructor()

### .log(event : string) : void
