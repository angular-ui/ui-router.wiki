## **Main Goal**
To evolve the concept of an Angular "Route" into a more general concept of a "State" for managing coarse application UI states.

## **Main Features:**
1. A state manager `$stateProvider` and `$state`, keeps state logic separate from routing logic.
2. Nested states (parent/child relationships).
3. Can set multiple views via named views. `ui-view` directive.
4. URL Routing
5. Backwards compatible with Angular v1 router
6. Various other nuggets of goodness

## State Manager

The new $stateProvider works similar to Angular's v1 router, but it focuses purely on state. 
* A state corresponds to a "place" in the application in terms of the overall UI and navigation. 
* A state describes (via the controller / template / view properties) what the UI looks like and does at that place. 
* States often have things in common, and the primary way of factoring out these commonalities in this model is via the state hierarchy, i.e. parent/child states aka nested states. 

### The simplest form of state
A state in its simplest form can be added like this (typically within module.config):
```html
<!-- in index.html -->
<body ng-controller="MainCtrl">
<section ui-view></section>
</body>
```
```javascript
// in app-states.js (or whatever you want to name it)
$stateProvider.state("contacts", {
  template: "<h1>My Contacts</h1>"
}

// main-controller.js
function MainCtrl($state){
  $state.transitionTo("contacts");
}

```
The template is automatically placed into the lone `ui-view` when the state is transitioned to.

#### Alternative ways to set the Template
Instead of writing the template inline you can load a partial. **This is probably how you'll set templates most of the time.**
```javascript
$stateProvider.state("contacts", {
  templateUrl: "contacts.html"
}
```
Or you can use a template provider function which can be injected and has access to locals, like this:
```javascript
$stateProvider.state("contacts", {
  templateProvider: function ($timeout) {
    return $timeout(function () { return "<h1>My Contacts</h1>" }, 100);
  }
}
```
### Controllers
You can pair a template with a controller like this:
```javascript
$stateProvider.state("contacts", {
  template: "<h1>{{title}}</h1>",
  controller: function($scope){
    $scope.title = "My Contacts";
  }
}
```
#### Resolve
You can use resolve to provide your controller with content or data custom to the state. This allows you to reuse controllers for similar objects that needs different data.
```javascript
$stateProvider.state("contacts", {
  template: "<h1>{{title}}</h1>",
  resolve: { title: "My Contacts" },
  controller: function($scope, title){
    $scope.title = title;
  }
}
```
### onEnter and onExit callbacks
There are also optional 'onEnter' and 'onExit' callbacks that get called when a state becomes active and inactive respectively. The callbacks also have access to all the resolved dependencies.
```javascript
$stateProvider.state("contacts", {
  template: "<h1>{{title}}</h1>",
  controller: function($scope, title){
    $scope.title = "My Contacts";
  },
  onEnter: function(..what to inject?...){
    ... need simple useful example here ...
  },
  onExit: function(..what to inject?...){
    ... need simple useful example here ...
  }
}
```
## Nested states
States can be nested within each other, you can do this in several ways:

First you can use dot syntax to infer your heirarchy to the $stateProvider. Below, `"contacts.list"` becomes a child of `"contacts"`
```javascript
$stateProvider
  .state("contacts", {});
  .state("contacts.list", {});
```









### Inheritance from parent states
## URL Routing
### Parameter Options 