### Group Members<br/> 
#### Büşra KARAUSTA 201511037<br/> Elif SOLMAZ 201511053<br/> Merve DADAŞ 201511016
## Table of Contents
[1. Introduction](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-4-System-Design-Document#1-introduction) <br>
[2. Current Software Architecture](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-4-System-Design-Document#2-current-software-architecture) <br>
[3. Proposed Software Architecture](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-4-System-Design-Document#3-proposed-software-architecture) <br>
[4. Subsystem Services](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-4-System-Design-Document#4-subsystem-services) <br>
[Glossary](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-4-System-Design-Document#Glossary) <br>

## 1. Introduction
The goal of MANAS is for everyone to manage their neccessary projects step by step with or without their friends and team. Users have a platform that they can add, delete, edit, like and comment. This process aims to control users if they missed a step while that task.  Also a member of team can see the steps if that steps are completed or not. When a task is completed, all team members including the user will be notificated by application and also these steps will be shown on Discover page of the app. Management of the tasks and control the steps will be easier with notification. MANAS also aims to allow users to easily adapt to the rapid changes in the project.
### Purpose of the system
The main purpose of your application is to manage projects step by step. The application allows one or more people to work together. With the help of the the application, the progress of the project can be observed and contribute to the project by the project team. The application can also be used individually. The user can also use our application to organize their daily work.
### Design goals
#### Usability 
* MANAS can be use mobile platform Android/IOS. 
* MANAS has usable and simple UI Design.
* There will be "about" and "help" sections in the MANAS. These sections will contain information about the application and a hint of how to use it.
#### Reliability
* The MANAS codes will be continuously tested during the development phase.
* When the project is completed, it will be tested by people with IOS and Android.
#### Performance
* Projects or tasks information will be be constantly up to date by the MANAS.
* User can easily and smoothly change the their project and tasks.
#### Supportability
* MANAS must be run Android and IOS.
* A change made by the developers in the MANAS will be immediately notified to the users.
* Errors seen in the MANAS can be reported as a report to the developers.
#### Implementation
* MANAS will be implemented in Javascript.
### Definitions, acronyms, and abbreviations
* **Sign Up** - User register a system with two verification. <br/>
* **Login** - User logs into the Manas Application. <br/>
* **Discover** - When the project is edited or any changes are, will be show in this page and user can see. Every discover page specific to the user. <br/>
* **Doing** - The name of the page that the idefiniton of unfinished and ongoing projects is received. <br/>
* **Done** - The name of the page of finished projects. <br/>
* **Tasks** - The name of the page of showing daily and upcoming projects or tasks. <br/>
* **Calendar** - The name of the page in which the user can monitor their activities within the month.
### References
[Scrum](https://resources.collab.net/agile-101/what-is-scrum)
### Overview
* This application helps people for manage their projects and daily tasks.
* An easy-to-use user interface design has been developing for everyone.
## 2. Current Software Architecture
The goal of our project is for everyone to manage their neccessary projects step by step with or without their friends and team. Users have a platform that they can add, delete, edit and comment. This process aims to control users if they missed a step while that task. Also a member of team can see the steps if that steps are complited or not. When a task is complited, all team members including the user will be notificated by application and also these steps will be shown on Discover page of the app. Management of the tasks and control the steps will be easier with notification.

## 3. Proposed Software Architecture
### Overview
This section describes the requirements of the distinct proposed software architecture.

### Subsystem decomposition
* We divided the MANAS project subsystem into two packages, frontend and backend.
* We have developed user interface in frontend. This refers to everything the user can see.
* In backend part we had developed how the app works, updates and changes. 
This section also refers to everything the user cannot see in the application, such as databases and servers.

![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/subsystem.png)

#### Mobile Application
* Provides the basic and necessary systems required by the system.

#### Network
* Provides communication platform for other subsystems. For example, who use the application can share their tasks and can see scrum comments.

#### User Interface
* We provide a graphical user interface. MANAS application have two interface, these are admin and user interface.

#### Data Storage
* It allows us to store tasks information,task detail and dates, users information and tasks comments.

#### Session
* Provides a session for users.


#### Hardware/software mapping
* We are going to design this app both IOS and Android mobile devices. So we are using React Native cross platform as framework. We are going to create backend with Node.js and Express.js . Database system will create with MongoDB.

#### Persistent data management
* The persistent data will be stored in the file system.

#### Access control and security
* There is no security problem in the MANAS mobile application. The user who opens the project manages the system as admin in the project and can add users to the project. Users who are not involved in the project cannot see the project and task details, they cannot comment and they cannot be included in the scrum system.

#### Global software control
* External control flow <br>
Control flow is distributed within the application. This means that there is no central control instance. The services use asynchronous callbacks to communicate with each other.
* Concurrent control <br>
Failure of one model must not affect the application and the other models or views.
* Internal control <br>
Application uses synchronous callbacks for interprocess communication.
#### Boundary conditions
* One of the main proposals of boundary conditions is to describe how the whole system can be started. The server and the database should run at first because if a user wants to use the system, the user should log in the system and after that do what want to do.

## 4. Subsystem Services
* #### Services of Mobile Application <br>
The purpose of the Mobile Application is that provides the core functionalities for user inputs, management sevices etc.
* #### Services of Network <br>
The purpose of the Network is that provides the communication platform for the other subsystems. It is going to have role of bridge between application and the data management.
* #### Services of User Interface <br>
The purpose of the User Interface is that provides interaction with the user, by displaying information provided by other subsystems and by fetching user input and altering the data, if necessary. The User Interface Subsystem will provide a set of user-friendly interfaces, which will handle display and input of data in the process of interaction between the MANAS and end users.
* #### Services of Data Storage <br>
The purpose of the Storage is that provides a data storage.
## Glossary
**Project Manager** - person who created the project and added a member. <br/>
**Project Contributor** - person later included in the project by project manager. <br/>
**Discover** - personal page showing the work of the people involved in the project. <br/>
**Doing** - The page showing the tasks and projects that are under construction. <br/>
**Done** - The page showing the tasks and projects that are finished. <br/>
**Scrum** - Scrum is an agile project management methodology or framework used primarily for software development projects with the goal of delivering new software capability every 2-4 weeks. It is one of the approaches that influenced the Agile Manifesto, which articulates a set of values and principles to guide decisions on how to develop higher-quality software faster.