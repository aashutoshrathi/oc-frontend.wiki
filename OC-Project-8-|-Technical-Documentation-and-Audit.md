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

#### Bug 3 [toggleAll button] (index.html)

The toggle button wasn't active because of the missing id attribute.

Before fix:
```
				<input class="toggle-all" type="checkbox">
				<label for="toggle-all">Mark all as complete</label>
```

After fix:
```
				<input class="toggle-all" id="toggle-all" type="checkbox">
				<label for="toggle-all">Mark all as complete</label>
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
    - DOMContentLoaded: 107ms
![NetworkOnline](https://i.imgur.com/cQmUijn.png)

- Network (Slow 3G)
    - DOMContentLoaded: 182ms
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
The array now takes 3KBs which earlier took 0KBs of memory.
![newMem](https://i.imgur.com/KLjTFAR.png)

- Adding a single todo
    - Scripting Time: 81ms
    - Rendering Time: 24ms 
![oneTodo](https://i.imgur.com/8jABCYi.png)

- Marking a todo as completed
    - Scripting Time: 60ms
    - Rendering Time: 5ms
![markOne](https://i.imgur.com/oLFrxwm.png)

Here since the only small change was there in view, but scripting efforts are similar to if we add a new todo, i.e. rendering time will depend on view changes, while scripting time will remain nearly the same for even heavy tasks.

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

We are going to take out performance audits of Competitor's Application on the very same machine.
The competitor's application can be accessed using this [link](http://todolistme.net/)

#### Overview

The competitor site is a complete package of features in the name of a todo manager. It offers out of the box features like scheduling todos, printing all todos, syncing the todos with account and opening a phone compatible view.

Furthermore, the visualization and the UX of the app is much more advanced as well featuring drag and drop functionality, modals/dialogs, pop up windows.

The CSS was well written but media queries could have been improved as when we make the screen size to square, there are buttons that are being cropped from the screen, also it is tough to use all features on a small website.

A few more advantages are the website is equipped with tooltips and mouse hover events to make buttons descriptive.
This app also uses localStorage as their fake database for every operation on the website.


#### Application Loading

The application fetches jQuery and fetches it from CDN and also makes network calls to show advertisements on the side, there are too many performance blockers on the site.

- Application Load (Online)
    - Scripting Time: 2516ms
    - Rendering Time: 110ms
![lonline](https://i.imgur.com/ZDgNB71.png)

We see here that the page contains just too many elements that the rendering time is nearly 2 times our application while the network calls increase the scripting time by **50 times** more than ours.

In addition to this, all the 8-9 network requests for CSS, Font, JS, and Ads took on an average of 500ms each.
![dekho](https://imgur.com/jmPGqof.png)

- Network (Online)
    - DOMContentLoaded: 1.76 secs
![doms](https://i.imgur.com/FvV6PCq.png)
The DOM loading took nearly 10 times more than our application even on high-speed internet.

- Application Load (Slow 3G)
    - Scripting Time: 1885ms
    - Rendering Time: 137ms
![l3g](https://i.imgur.com/nPEBNU0.png)

On slow 3G the rendering time shot up by 1.5x. at this stage, the application is pretty unusable for the functionality.

- Network (Slow 3G)
    - DOMContentLoaded: 3.88 secs
![domslow](https://i.imgur.com/ryRmkVc.png)

On slow 3G the basic dom content loading is nearly 20 times our app and 2 times the app itself if ran on better internet.

- Application Memory
    - Memory Usage: 57MB
![mem](https://i.imgur.com/YWHU2Vj.png)

The application now takes 57MB which is 19 times more than our application. It not only takes this plus also takes the JS Heap size of around 100 MB which is a very very large amount for an application used for managing Todo.

#### Usage Audits

- Adding a single todo
    - Scripting Time: 359ms
    - Rendering Time: 66ms
![addOne](https://i.imgur.com/j2FH8uN.png)

For this task, the scripting time is around 5 times more than our application while the rendering time is 3 times more than ours.

- Marking a single Todo as completed
    - Scripting Time: 383ms
    - Rendering Time: 123ms
![addOne](https://i.imgur.com/j2FH8uN.png)

For this task the rendering is more than 20 times slower than our application, the competitor's application is so much bloated with heavy CSS effects that even a single change that took 5ms on our app took 120 here. The scripting time here is also around 7 times more than ours.

- Marking multiple Todos as completed
    - Scripting Time: 615ms
    - Rendering Time: 401ms
![markMult](https://i.imgur.com/8dzohv4.png)

The scripting is 2 times slower than the single mark one and the rendering is 4 times slower. We can say that here the rendering time is linear with the number of todos marked complete.
When we compare it to our app, the results are clear enough to say that our application is way faster.
Our app was 7 times faster in scripting and 8 times faster rendering.

- Changing all 3 views [All-Active-Completed]
    - Scripting Time: 615ms
    - Rendering Time: 401ms
![switch](https://i.imgur.com/98Ie8Pi.png)

When we change the views on this app it takes 12 times and the rendering took around 20 times our application, the pages are pretty heavy and the animations, CSS and the DOM loading is taking more than the actions in our application.

### Overall Comparision

|  Benchmark | Our Application  | Competitor's Application  |
|---|---|---|
|  App size |  50KBs | 100KBs |
|  Load time |  167ms-238ms | ~2.5s  |
|  DOMContentLoaded |  54ms | 1.87s |
|Memory heap allocation | 2.2MB| 100MB |

The performance audit above clearly states that our application is way faster than the competitor's app, their application is overkill for the task that needs to be carried out here. Out application is blazing fast and has no network dependencies. The CDN dependence and jQuery let down the performance of the competitor's application and not only that the styles here are also inconsistent in many places.

Apart from performance, the competitor's application offers less accessibility in comparison to ours, the checkmark button to mark the todo as completed is not convenient enough, even after plenty of stylized components, the very basic checkmark should have been made more accessible, like ours.
Our application outperforms their's as we used Vanilla JS with some ES6 Syntax and a light implementation of MVC, while they use network files and show advertisements.
The competitor's application can be made efficient by refactoring their code and removing reduntant loops in their code like we did in ours.