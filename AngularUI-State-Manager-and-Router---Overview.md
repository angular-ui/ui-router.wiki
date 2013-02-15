## **Main Goal**
To evolve the concept of an Angular "Route" into a more general concept of a "State" for managing coarse application UI states.

## **Main Features:**
1. A state manager `$stateProvider` and `$state`, keeps state logic separate from routing logic.
2. Nested states (parent/child relationships).
3. Can set multiple views via named views. `ui-view` directive.
4. Backwards compatible with Angular v1 router
5. Various other nuggets of goodness. 

## #1: State Manager

The new $stateProvider works similar to Angular's v1 router, but it focuses purely on state. 
* A state corresponds to a "place" in the application in terms of the overall UI and navigation. 
* A state describes (via the controller / template / view properties) what the UI looks like and does at that place. 
* States often have things in common, and the primary way of factoring out these commonalities in this model is via the state hierarchy, i.e. parent/child states aka nested states. 

### The simplest form of state
A state in its simplest form can be added like this (typically within module.config):
```html
<!-- in index.html -->
<header></header>
<section ui-view></section>
<footer></footer>
```
```javascript
// in app-states.js (or whatever you want to name it)
$stateProvider.state("contacts", {
  template: "<h1>My Contacts</h1>"
}
```

#### Alternative ways to set the Template
Instead of writing the template inline you can load a partial. This is probably how you'll set templates most of the time.
```javascript
$stateProvider.state("contacts", {
  templateUrl: "contacts.html"
}
```
Or you can use a template provider function which can be injected, like this:
```javascript
$stateProvider.state("contacts", {
  templateProvider: function ($timeout) {
    return $timeout(function () { return "<h1>My Contacts</h1>" }, 100);
  }
}
```









, as well as what dependencies those controllers need to be provided with (via the resolve property). There are also optional 'onEnter' and 'onExit' callbacks that get called when a state becomes active and inactive respectively. The callbacks also have access to all the resolved dependencies.