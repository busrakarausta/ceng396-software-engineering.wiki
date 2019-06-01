## Requirements Analysis Document (RAD)
## Table of Contents
* [Introduction](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-3-RAD-Document-and-First-Implementation#1-introduction)
* [Current System](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-3-RAD-Document-and-First-Implementation#2-current-system)
* [Proposed System](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-3-RAD-Document-and-First-Implementation#3-proposed-system)
* [Glossary](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-3-RAD-Document-and-First-Implementation#4-glossary)

## 1. Introduction
   The goal of MANAS is for everyone to manage their neccessary projects step by step with or without their friends and team. Users have a platform that they can add, delete, edit, like and comment. This process aims to control users if they missed a step while that task.  Also a member of team can see the steps if that steps are completed or not. When a task is completed, all team members including the user will be notificated by application and also these steps will be shown on Discover page of the app. Management of the tasks and control the steps will be easier with notification. MANAS also aims to allow users to easily adapt to the rapid changes in the project.
### 1.1 Purpose of the System
The main purpose of your application is to manage projects step by step. The application allows one or more people to work together. With the help of the the application, the progress of the project can be observed and contribute to the project by the project team. The application can also be used individually. The user can also use our application to organize their daily work.
### 1.2 Scope of the System
Manas is an scrum application provide easy utilization and better interface for everyone. User can add, delete and project. The person who created the project can add users to the project. project manager also can add definition,subtask and delivery time of project. when comes the project or subtask delivery time  related contributor warning push notification.
### 1.3 Objectives and success criteria of the project
The purpose of the project is to enable everyone to manage their own business. It is also to facilitate project management in large companies. For people working at intense pace to organize their work and to prevent disruption to their projects or tasks. Our success criteria positive feedback of the application users.
### 1.4 Definitions, acronyms, and abbreviations
**Sign Up** - User register a system with two verification. <br>
**Login** - User logs into the Manas Application. <br>
**Discover** - When the project is edited or any changes are, will be show in this page and user can see. Every discover page specific to the user. <br>
**Doing** - The name of the page that the idefiniton of unfinished and ongoing projects is received. <br>
**Done** -The name of the page that the definition of completed projects.<br>
**To Do** – To do task list <br>
**In Progress** – In progress task list <br>
**Completed** – Completed task list

### 1.5 References
[Scrum](https://resources.collab.net/agile-101/what-is-scrum)
### 1.6 Overview
* This application helps people for manage their projects and daily tasks.
* An easy-to-use user interface design has been developing for everyone.
## 2. Current System
When our project is finished, we will put the full version on the Google Play / App Store.
## 3. Proposed system
### Overview
In this section, we will provide a functional overview of the project system. We divided into 3 parts, and we mentioned about that functional requirements, non functional requirements and system models.
1.  ### Functional requirements 
* User should be register to the system, that is, should be create a account for use the application.
* User should be log in the system.
* User should be create a project and their properties such as definition, subtask, deadline etc.
* There are 2 type of users, project manager and project participant.
* Project manager can add project participant.
* Also can be defined project status, Done, Doing, To Do, InProgress and Completed.

2. ### Non functional requirements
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
#### Interface 
Manas' interface is being developed in Figma. <br/>

#### Packaging
The packages we use are in Visual Studio Code, React Native and MongoDB.
#### Legal
MANAS will be active after taking the copyright. <br/> <br/> 
### System Models 
* Scenarios
First, the user registers to the MANAS. Creates the user profile and is ready to use the MANAS. The user can edit his / her profile at a later time. The user creates the project and saves the project's information to the application, such as the definition, deadline. This user, which we call the project manager, can add another user to his/her project and more than one person can process on the same project. The added project member(Contributor) can add, edit or delete subtasks in the project. As with the deadline for submission, the tasks have a deadline and the user will be notified by push notification before the deadline. Each user has his / her own discover page. There you can see, like or comment(optional) on the actions of the project members. At the same time, each user will have pages where he / she can see their current work, their finished work or their upcoming work. The user can access all these pages from his / her profile and homepage. <br>
* **Use Case Model**
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/use%20case%20model%20final%20project.png) <br>
* **Object Model**
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/classdiagram_final.png)


* **Dynamic Model**
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/manas_SequenceDiagram.jpeg)
* **User interface—navigational paths and screen mock-ups** <br>
Register -> Login -> Home -> CreateProject -> CreateTask -> ProjectDetail -> DiscoverScreen -> DoingScreen -> DoneScreen -> TasksScreen -> UserProfile -> Home -> (In Drawer) Settings -> LogOut

![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/UI-1.png)
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/UI-2.png)
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/UI3.png)
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/UI4.png)
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/UI5.png)

## 4. Glossary
**Project Manager** - person who created the project and added a member. <br/>
**Project Contributor** - person later included in the project by project manager. <br/>
**Discover** - personal page showing the work of the people involved in the project. <br/>
**Doing** - The page showing the tasks and projects that are under construction. <br/>
**Done** - The page showing the tasks and projects that are finished. <br/>
**Scrum** - Scrum is an agile project management methodology or framework used primarily for software development projects with the goal of delivering new software capability every 2-4 weeks. It is one of the approaches that influenced the Agile Manifesto, which articulates a set of values and principles to guide decisions on how to develop higher-quality software faster.


