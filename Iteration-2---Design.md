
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
The goal of our project is for everyone to manage their neccessary projects step by step with or without their friends and team. Users have a platform that they can add, delete, edit and comment. This process aims to control users if they missed a step while that task. Also a member of team can see the steps if that steps are complited or not. When a task is complited, all team members including the user will be notificated by application and also these steps will be shown on Discover page of the app. Management of the tasks and control the steps will be easier with notification.
 
## Feature List
The core feature of our project is for user to organize their tasks.
* Add/Delete/Edit Project
* Discover<br/>
When the project is edited or any changes are, will be show at discover page. Each discovery page is specific to the 
user. The discover page consists of the own tasks and the work of the members of the project carried out together.
* Project Description
* Add Due Dates 
* Add subtask under main project 
* Add group member in project or own project
* Scheduling <br/>
The user is notified by push notifications.
* Calender 
* Repeat Task(Daily, weekly, monthly, yearly) <br/>
User can customize tasks for a long time and daily/weekly/monthly/yearly.
* Reminders
* Push Notification <br/>
User will be notified by push notifications when the due date is approached for the project or tasks.
* Ios/Android mobile devices
* Add profile photo and photos from project(optional)
* Comments and like project or Subtask(Optional) <br/>
Tasks or projects will be able to receive comments and likes.

## Domain Analysis
![Domain Analysis ](https://user-images.githubusercontent.com/33478107/54369595-409bea80-4687-11e9-9eea-b1b8e5434800.png)

## UML Use Case Diagram
![UML Use Case Diagram](https://raw.githubusercontent.com/busrakarausta/ceng396-software-engineering/dev/assets/Manas%20Use%20Case%20Diagram.png)

## UML Class Diagram 
![UML Class Diagram](https://github.com/busrakarausta/ceng396-software-engineering/blob/dev/assets/ManasUmlClass.jpeg?raw=true)

## UI Sketches 
![UI Sketches](https://raw.githubusercontent.com/busrakarausta/ceng396-software-engineering/dev/assets/UI1.png)
![UI Sketches](https://raw.githubusercontent.com/busrakarausta/ceng396-software-engineering/dev/assets/UI2.png)
![UI Sketches](https://raw.githubusercontent.com/busrakarausta/ceng396-software-engineering/dev/assets/UI3.png)

## Use Cases
**Splash Page:**
1. When the user wants to click on the application icon and open the application, the splash screen appears.
2. On this screen, the application icon is displayed to the user while waiting for the application to be installed depending on the internet speed.

**Welcome Page:**
1. User choose the Login or Signup option.
2. The user clicks on the option how wishes to continue.

**Signup Page:**
1. User's fill the name & surname, username, password, and password validation boxes.
2. The user fills boxes completely and register to the application.

**Login Page:**
1. The user enters the application with the user name and password that the user has previously registered.

**Discover Page:**
1. When the project is edited or any changes are, will be show at discover page. Each discovery page is specific to the user. 
2.The discover page consists of the own tasks and the work of the members of the project carried out together.
3. On this screen user can follow all the in-project actions.

**Create New Task Page:**
1. On this screen the user must fill in some boxes to create a task. 
2. The form that needs to be filled includes the task name, task description, the due date and time that the task considers to be completed. The user can add photos to the task and create memories if user wants to.
4. User can add, delete and edit new tasks in the enrolled project.

**Calendar Page:**
1. The user can monitor their activity during the month on this screen.
2. The colors of the boxes change from light to dark according to the user's activity.
3. User can track changes in tasks and projects on this screen.
4. The user can follow the activity status of other friends in the same project or different projects.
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
