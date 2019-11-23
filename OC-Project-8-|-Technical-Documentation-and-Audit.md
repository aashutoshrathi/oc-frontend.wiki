# Project 8 - Enhance an Existing Project

## Overview
In this project, an already existing codebase is provided by OpenClassroom.
The codebase belongs to the famous [TodoMVC](http://todomvc.com/) Project, the language they chose was Vanilla JS.

The application's architecture is based on MVC i.e. Model, View and Controller.

**The core features of the application are:**
- Ability to create and add ToDo.
- Edit existing ToDos.
- Mark/Unmark ToDos as completed.
- Clear completed ToDos.
- Delete ToDos.

The basic idea of MVC Architecture is that a user sees a view when entered the correct URL as routes are handled by Controllers to render view, some controllers also help in triggering the manipulation in models and then the views are updated with the changes in the data. The below image can define the flow in a better way.

![MVC](https://mdn.mozillademos.org/files/16042/model-view-controller-light-blue.png)

**The main goals of this project were: **
- to first get the grasp of the codebase, 
- then find and fix the bugs
- write tests in Jasmine
- optimize the application's performance 
- perform audits to compare performance with the competitor's application.

## Project Structure

The basic file system tree of the project looks like this:
```
.
├── js
├── node_modules
│   ├── jasmine-core
│   │   ├── images
│   │   │   └── __pycache__
│   │   ├── jasmine_core.egg-info
│   │   └── lib
│   │       ├── console
│   │       └── jasmine-core
│   │           └── example
│   │               ├── node_example
│   │               │   ├── lib
│   │               │   │   └── jasmine_examples
│   │               │   └── spec
│   │               │       ├── helpers
│   │               │       │   └── jasmine_examples
│   │               │       └── jasmine_examples
│   │               ├── spec
│   │               └── src
│   ├── todomvc-app-css
│   └── todomvc-common
└── test

22 directories
```



