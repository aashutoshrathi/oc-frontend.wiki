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

### 1. Bug Fixes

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

### 2. Writing Tests in Jasmine

The existing code base had todo comments in the code for the following tests that were to be written:

- Should show entries on start-up
```js
it("should show entries on start-up", function() {
    var todo = { title: "my todo" };
    setUpModel([todo]);

    subject.setView("");

    expect(view.render).toHaveBeenCalledWith("showEntries", [todo]);
});
```

- Should show active entries
```js
it("should show active entries", function() {
      var todo = { title: "my todo", completed: false };
      setUpModel([todo]);

      subject.setView("#/active");

      expect(model.read).toHaveBeenCalledWith(
        { completed: false },
        jasmine.any(Function)
      );

      expect(view.render).toHaveBeenCalledWith("showEntries", [todo]);
});
```

- Should show completed entries
```js
it("should show completed entries", function() {
      var todo = { title: "my todo", completed: true };
      setUpModel([todo]);

      subject.setView("#/completed");

      expect(model.read).toHaveBeenCalledWith(
        { completed: true },
        jasmine.any(Function)
      );

      expect(view.render).toHaveBeenCalledWith("showEntries", [todo]);
});
```

- Should show the content block when todos exist
```js
it("should show the content block when todos exists", function() {
    setUpModel([{ title: "my todo", completed: true }]);

    subject.setView("");

    expect(view.render).toHaveBeenCalledWith("contentBlockVisibility", {
      visible: true
    });
});
```

- Should highlight "All" filter by default
```js
it('should highlight "All" filter by default', function() {
    setUpModel([]);

    subject.setView("");

    expect(view.render).toHaveBeenCalledWith("setFilter", "");
});
```

- Should toggle all todos to completed
```js
beforeEach(function() {
      var todos = [
        { title: "one todo", completed: false, id: 42 },
        { title: "another todo", completed: false, id: 43 }
      ];
      setUpModel(todos);

      subject.setView("");

      view.trigger("toggleAll", { completed: true });
});

it("should toggle all todos to completed", function() {
    expect(model.update).toHaveBeenCalledWith(
      42,
      { completed: true },
      jasmine.any(Function)
    );
    expect(model.update).toHaveBeenCalledWith(
      43,
      { completed: true },
      jasmine.any(Function)
    );
});
```

- Should update the view
```js
it("should update the view", function() {
    expect(view.render).toHaveBeenCalledWith("elementComplete", {
      id: 42,
      completed: true
    });
    expect(view.render).toHaveBeenCalledWith("elementComplete", {
      id: 43,
      completed: true
    });
});
```

- Should add a new todo to the model
```js
beforeEach(function() {
    setUpModel([]);
    subject.setView("");
});

it("should add a new todo to the model", function() {
    view.trigger("newTodo", "a new todo");
    expect(model.create).toHaveBeenCalledWith(
      "a new todo",
      jasmine.any(Function)
    );
});
```

- Should remove an entry from the model
```js
beforeEach(function() {
    setUpModel([{ title: "my todo", completed: true, id: 37 }]);
    subject.setView("");
    view.trigger("itemRemove", { id: 37 });
});

it("should remove an entry from the model", function() {
    expect(model.remove).toHaveBeenCalledWith(37, jasmine.any(Function));
});
```

### 3. Optimizations

The project included loops that can be optimized and logging statements that were not necessary.
I removed and optimized them in the process.

Before optimization:
```js
Controller.prototype.removeItem = function (id) {
		var self = this;
		var items;
		self.model.read(function(data) {
			items = data;
		});

		items.forEach(function(item) {
			if (item.id === id) {
				console.log("Element with ID: " + id + " has been removed.");
			}
		});

		self.model.remove(id, function () {
			self.view.render('removeItem', id);
		});

		self._filter();
	};

```

After optimizations:
```js
Controller.prototype.removeItem = function(id) {
    var self = this;
    var items;
    self.model.read(function(data) {
      items = data;
    });

    // this stops as soon as element with ID is found
    var found = items.find(function(item) {
      return item.id === id;
    });

    if (found) {
      // console.log("Element with ID: " + id + " has been removed.");
      self.model.remove(id, function() {
        self.view.render("removeItem", id);
      });

      self._filter();
    }
  };
```

Apart from this many test suites had repeated stuff in their tests, so I added beforeEach which saved nearly 40 lines of repeated code.

## Audit
For comparing the performances of two sites, we need to create a base benchmark and use the same machine, configuration, and internet speed so that both of them can be compared genuinely.

### Testing Environment

The performance measurements of our application and competitor's application were taken on a Linux based environment on distro Arch Linux.

#### System Configuration
```sh
                   -`                    jiren@namek 
                  .o+`                   ----------- 
                 `ooo/                   OS: Arch Linux x86_64 
                `+oooo:                  Host: X556UF 1.0 
               `+oooooo:                 Kernel: 5.3.11-arch1-1 
               -+oooooo+:                Uptime: 11 hours, 37 mins 
             `/:-:++oooo+:               Packages: 1278 (pacman), 1 (dpkg) 
            `/++++/+++++++:              Shell: zsh 5.7.1 
           `/++++++++++++++:             Resolution: 1920x1080 
          `/+++ooooooooooooo/`           DE: GNOME 3.34.1 
         ./ooosssso++osssssso+`          WM: Mutter 
        .oossssso-````/ossssss+`         WM Theme: Arc-Dark 
       -osssssso.      :ssssssso.        Theme: Materia-dark [GTK2/3] 
      :osssssss/        osssso+++.       Icons: Papirus-Dark [GTK2/3] 
     /ossssssss/        +ssssooo/-       Terminal: gnome-terminal 
   `/ossssso+/:-        -:/+osssso+-     CPU: Intel i5-6200U (4) @ 2.800GHz 
  `+sso+:-`                 `.-/+oso:    GPU: NVIDIA GeForce 930M 
 `++:.                           `-/+/   GPU: Intel Skylake GT2 [HD Graphics 52 
 .`                                 `/   Memory: 7288MiB / 11845MiB 
```

### Our application's performance

#### Application Loading

Our application loads quite faster due to small size, no network calls to fetch CSS or JS from CDN, plus it uses VanillaJS and doesn't fetch any mime or binary from the network too.
The load tests were also done by both simulating low 3G network speeds, and online speeds. Result examples will be attached as images below later.

The average results on Linux Machine are:

|  Benchmark | Results  |
|---|---|
|  App size |  50KB |
|  Load time |  167ms-238ms |
|  DOMContentLoaded |  54ms |
|Memory heap allocation | 2.2MB|


- Page Load (Online Network)
![Perf1](https://i.imgur.com/HPSyvXQ.png)

- Page Load (Slow 3G)
![Perf2](https://i.imgur.com/pKPeMF8.png)

- Network (Online)
![NetworkOnline](https://i.imgur.com/cQmUijn.png)

- Network (Slow 3G)
![Network3G](https://i.imgur.com/1E1FwE4.png)

- Memory Allocation
![Network3G](https://i.imgur.com/xIk6IY8.png)

Our application doesn't contain any array hence the app size is already quite low i.e. 1837 KB

#### Usage Audits

- All the tasks in the application were performed in 10 seconds.
    - Scripting Time: 67ms
    - Rendering Time: 74ms
![allTasks](https://i.imgur.com/olhaDqo.png)


- Application's memory usage went from 1837K to 2137K after performing all kinds of operations, which is still quite low
The array now take 3KBs which earlier took 0KBs of memory.
![newMem](https://i.imgur.com/KLjTFAR.png)

- Adding a single todo
    - Scripting Time: 81ms
    - Rendering Time: 24ms 
![oneTodo](https://i.imgur.com/8jABCYi.png)

- Marking a todo as completed
    - Scripting Time: 60ms
    - Rendering Time: 5ms
![markOne](https://i.imgur.com/oLFrxwm.png)

Here since only small change was there in view, but scripting efforts are similar to if we add a new todo, i.e. rendering time will depend on view changes, while scripting time will remain nearly same for even heavy tasks.

- Marking multiple todos as completed
    - Scripting Time: 50ms
    - Rendering Time: 55ms
![multiple](https://i.imgur.com/tg0BvFY.png)

Here we can see that rendring time increased nearly 11 times, as multiple todos are checked, while scripting time remained the same.

- Changing all 3 views [All-Active-Completed]
    - Scripting Time: 55ms
    - Rendering Time: 23ms
![switch](https://i.imgur.com/87LpALq.png)

Here we see that the scripting time remains nearly the same while the rendering time is quite low even considering the complexity of operation because nothing new was introduced from the initial view, instead dom elements were removed as we change filters.

- Clearing all completed Todos
    - Scripting Time: 98ms
    - Rendering Time: 26ms
![switch](https://i.imgur.com/mXfVZWX.png)

Here we can see that clearing all the todos which are completed is a tedious task as we have to iterate through all the todos and remove them from localStorage and this took sufficient time, while the rendering time is quite low as for the view part only a few elements were removed from the DOM.

### Competitor's Application





