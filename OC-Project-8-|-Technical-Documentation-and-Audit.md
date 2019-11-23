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

**The main goals of this project were:**
- to get the grasp of the codebase, 
- then find and fix the bugs
- write tests in Jasmine
- optimize the application's performance 
- perform audits to compare performance with the competitor's application.

## Project Structure

The basic file system tree of the project looks like this:
```
.
├── index.html
├── js
├── license.md
├── node_modules
├── package.json
├── package-lock.json
├── README.md
└── test

3 directories, 5 files
```

The `root` directory contains few important files like:
- `index.html`: This is the landing page of our ToDo application. All the CSS and JS are loaded.
The route is `'/'`, hence the controller shows all Todos by default.
- `license.md`: This file contains license details for the code.
- `package.json`: This file contains the package's information, version, author and all installed packages used in the project.
- `package-lock.json`: This file contains the locked configuration of the node_modules, this changes if we change package.json and run `npm i`.
- `README.md`: This file contains basic information about the project.

### Directories

#### /js/
```
js
├── app.js
├── controller.js
├── helpers.js
├── model.js
├── store.js
├── template.js
└── view.js
```

- `app.js`: This is the file that creates a new instance of all the required MVC components like storage, model, template, view, and controller.
- `controller.js`: This file is responsible for the Controller part of the MVC pattern. It contains all the actions that are required for the app and links the model and view together.
- `helpers.js`: This file includes functions for the interactions with the DOM such as complex DOM Query templates
- `model.js`: This file is responsible for the Model part of the MVC pattern. This file contains functions that manage the data of the App and all model-related things.
- `store.js`: This file acts as the App's fake database. The storage utilizes localStorage which creates a temporary file on the user's PC and acts as a fake persistent DB, however upon emptying the cache this database will go away.
- `template.js`: This file contains templates for List elements, HTML escape characters, and other DOM templates that help our App.
- `view.js`: This is responsible for the View. This file contains functionality that allows us displaying the data to the user, and visualize the app.

#### /node_modules/

```
node_modules
├── jasmine-core
├── todomvc-app-css
└── todomvc-common

3 directories, 0 files
```
- `jasmine-core`: that enables us to write automated tests with the Jasmine test framework that tests the functionalities of our application.
- `todomvc-app-css`: that package that contains the CSS styles of the app that is inherited from the TodoMVC application.
- `todomvc-common`: It contains common files needed to bootstrap the TodoMVC project.

#### /test/

```
test
├── ControllerSpec.js
└── SpecRunner.html

0 directories, 2 files
```
- `ControllerSpec.js`: This file contains all the unit tests that were written for this application using the Jasmine Framework. The tests are written in suites and then each suite contains tests.
- `SpecRunner.html`: This is the front page that shows the results of the automated tests that were run on our project. The contents of the page depending on the tests written in the ControllerSpec.js file.


Now moving towards the goal of the project
## Goals

### Bug Fixes

There were 2 bugs that I found on analyzing the application.

#### Bug 1 (Typo @ `/js/controller.js:95`)

An extra `d` in function name prevented from adding new todos.

Before fix:
```js
Controller.prototype.adddItem = function (title) {
     var self = this;
     if (title.trim() === '') {
         return;
     }
```

```js
Controller.prototype.addItem = function(title) {
    var self = this;
    if (title.trim() === "") {
      return;
    }
````

#### Bug 2 (ID Duplication Check @ `/js/store.js:83`)

The IDs generated for the new todo were not checked for uniqueness, which will lead to duplication of ID in HTML.

Before fix:
```js
// Generate an ID
var newId = ""; 
var charset = "0123456789";
for (var i = 0; i < 6; i++) {
    newId += charset.charAt(Math.floor(Math.random() * charset.length));
}
```

After fix:
```js
// Generate an ID
var newId = "";
var charset = "0123456789";
let isUnique = false;
while (!isUnique) {
    for (var i = 0; i < 6; i++) {
        newId += charset.charAt(Math.floor(Math.random() * charset.length));
    }
    isUnique = true;
    todos.forEach(todo => {
        if (todo.id === newId) {
            isUnique = false;
        }
    });
}
```



