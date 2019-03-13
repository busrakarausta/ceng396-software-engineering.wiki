
# Requirements
### Group Members Büşra KARAUSTA, Elif SOLMAZ, Merve DADAŞ
## Table of Contents
* [Vision Statement](https://github.com/busrakarausta/ceng396-software-engineering/wiki#vision-statement)
* [Feature List](https://github.com/busrakarausta/ceng396-software-engineering/wiki#feature-list)
* [Domain Analysis](https://github.com/busrakarausta/ceng396-software-engineering/wiki#domain-analysis)
* [UI Sketches](https://github.com/busrakarausta/ceng396-software-engineering/wiki#ui-sketches)
* [Use Cases](https://github.com/busrakarausta/ceng396-software-engineering/wiki#use-cases)
* [Architecture](https://github.com/busrakarausta/ceng396-software-engineering/wiki#architecture)
## Vision Statement
The goal of our project is for everyone to manage their neccessary tasks step by step with or without their friends and team. Users have a seed from begginning of the task and this seed become a tree at the end of the task. This process aims to control users if they missed a step while that task. Also a friend of user can approve the steps if that steps are complited or not, in condition they allow to see. When a task is complited, the tree of the task is going to added into forest ,it doesn't matter whole task is complited with success or not. All trees are eventually goes to the forest and users can see their successes.
## Feature List
The core feature of our project is for user to organize their tasks.
* Add task 
* Creat and according to development of task grow a tree
* Scheduling 
* Calender 
* Add Due Dates 
* Task Description
* Repeat Task(Daily, weekly, monthly, yearly)
* Reminders
* Push Notification
* Social Media Integration
* Social Network
* Comments and like tasks
* Ios/Android mobile devices
* * Score Table (optional)
* * Add image their task(optional)
## Domain Analysis
![Domain Analysis ](https://user-images.githubusercontent.com/33478107/54072249-61300300-4289-11e9-9a46-5b11220cc2ee.png)
## UI Sketches 
## Use Cases
Splash Page:
1. When the user wants to click on the application icon and open the application, the splash screen appears.
2. On this screen, the application icon is displayed to the user while waiting for the application to be installed depending on the internet speed.

Welcome page:
1. User choose the Login or Signup option.
2. The user clicks on the option how wishes to continue.

Signup:
1. User's fill the name & surname, username, password, and password validation boxes.
2. The user fills boxes completely and register to the application.

Login:
1. The user enters the application with the user name and password that the user has previously registered.

Main page:
1. The user meets a forest on the home screen. This forest is shown as a summary of the tasks that the user previously determined.
2. The user can see in main page the tasks that has previously created, actively executed and finished. 
3. The status of these tasks is expressed by the state of the tree in each task. The color of these trees indicates the status of the task.
4. When the user wants to add a new task, press the Create New Task button on the screen to switch to the task addition screen.

Create New Task:
1. On this screen the user must fill in some boxes to create a task. 
2. On this screen the user must fill in some boxes to create a task. The form that needs to be filled includes the task name, task description, the due date and time that the task considers to be completed. The user can add photos to the task and create memories if he wants to.

Discover:
1. The user can socialize on this screen.
2. The user can connect with friends who use the application, follow common tasks with friends, follow the completed tasks of friends and like&comment the tasks completed by friends.

## Architecture
We are going to design this app both IOS and Android mobile devices. So we are using React Native cross platform as  framework. 

## Design
* Figma
## Frontend
* [React Native](https://facebook.github.io/react-native/)
## Backend
* [Node.js](https://nodejs.org/en/about/)
* [Express.js](https://expressjs.com/)
* Javascript
## Database
* [MongoDB](https://www.mongodb.com/)
