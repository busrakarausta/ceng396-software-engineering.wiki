
### Group Members<br/> 
#### Büşra KARAUSTA 201511037<br/> Elif SOLMAZ 201511053<br/> Merve DADAŞ 201511016
## Table of Contents
* [Vision Statement](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-2---Design#vision-statement)
* [Feature List](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-2---Design#feature-list)
* [Domain Analysis](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-2---Design#domain-analysis)
* [UML Use Case Diagram](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-2---Design#uml-use-case-diagram)
* [UML Class Diagram](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-2---Design#uml-class-diagram)
* [UI Sketches](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-2---Design#ui-sketches)
* [Use Cases](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-2---Design#use-cases)
* [Architecture](https://github.com/busrakarausta/ceng396-software-engineering/wiki/Iteration-2---Design#architecture)
## Vision Statement
The goal of MANAS is for everyone to manage their neccessary projects step by step with or without their friends and team. Users have a platform that they can add, delete, edit, like and comment. This process aims to control users if they missed a step while that task. Also a member of team can see the steps if that steps are completed or not. When a task is completed, all team members including the user will be notificated by application and also these steps will be shown on Discover page of the app. Management of the tasks and control the steps will be easier with notification. MANAS also aims to allow users to easily adapt to the rapid changes in the project.
 
## Feature List
The core feature of our project is for user to organize their projects and tasks.
* Add/Delete Project or task
* Discover
When the project is edited or any changes are, will be show at discover page. Each discovery page is specific to the user. The discover page consists of the own tasks and the work of the members of the project carried out together.
* Project Description
* Task Description
* Add Due Dates projects and tasks
* Add subtask under the main project
* Add project member in project or own project
* Ios/Android mobile devices
* Add photos from project(Optional)
* Comments and like project or Subtask(Optional)
* Edit Projects and Tasks(Optional)

## Domain Analysis
![Domain Analysis ](https://user-images.githubusercontent.com/33478107/54369595-409bea80-4687-11e9-9eea-b1b8e5434800.png)

## UML Use Case Diagram
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/use%20case%20model%20final%20project.png)
## UML Class Diagram 
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/classdiagram_final.png)

## UI Designs 

![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/UI-1.png)
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/UI-2.png)
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/UI3.png)
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/UI4.png)
![](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/images/UI5.png)


## Use Cases
### **Signup Page**
1.	User's fill the username, password, and password validation boxes.
2.	The user fills boxes completely and register to the application. 
### **Login Page**
1.	The user enters the application with the username and password that the user has previously registered.
### **Discover Page**
1.	When the project is edited or any changes are, will be show at discover page. Each discovery page is specific to the user. The discover page consists of the own tasks and the work of the members of the project carried out together.
2.	On this screen user can follow all the in project actions.

###  **Create New Project Page**
1.	On this screen the user must fill in some boxes to create a project.
2.	The form that needs to be filled includes the project name, project description, prohect manager, project participant and due date and time that the task considers to be completed. The user can create and delete new projects.
### **Create New Task Page**
1.	On this screen the user must fill in some boxes to create a task.
2.	The form that needs to be filled includes the task description, the due date and time that the task considers to be completed. The user can create add and delete new tasks in the enrolled project.
### **Task Screen**
1.	User can follow ‘to do’,’in progress’ and ‘completed’ tasks.
### **To Do Screen**
1.	Keeps a list of tasks to be performed and their duedates.
### **In Progress Screen**
1.	Keeps a list of tasks to in progress and their duedates.
### **Completed Screen**
1.	Keeps a list of tasks to be completed and their duedates.
### **Done Screen**
1.	Keeps a list of projects to be done and their day of completion.
### **Doing Screen**
1.	Keeps a list of projects to be doing and their duedates.
### **Project Detail Screen**
1.	It contains Project name, Project description,Project duedate in addition tasks screen.
###  **Edit Project Screen**
1.	Edited Project without Project manager and Project participant section.
### **Edit Task Screen**
1.	Edited Task description and task duedates.
###  **Settings**
1.	Notification open/closed.
2.	Logout
### **User Profile**
1.	User can see username, user photo and user’ friends.

## Architecture
We are going to design this app both IOS and Android mobile devices. So we are using React Native cross platform as  framework in frontend. We will also use Node.js, Express.js, MongoDB in backend.

## Design
* Figma
## Frontend
* React Native - [Demo App](https://gitlab.com/karaustabusra/egap) (P.S. Check 'dev' branch)
## Backend
* [Node.js](https://nodejs.org/en/about/)
* [Express.js](https://expressjs.com/)
* Javascript
## Database
* [MongoDB](https://www.mongodb.com/)
