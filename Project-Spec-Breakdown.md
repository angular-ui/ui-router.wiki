#### OK how about the following to deliver to Google Core team as our short breakdown??
------

To evolve the concept of an Angular "Route" into a more general concept of a "State" for managing coarse application UI state.

* With $route, the 'truth' is in $location, we want to move it into the state abstraction, and map bi-directionally to $location (State -> $location can be lossy though depending on how the app is designed). We do this by having $state and $urlRouter as separate concepts. You can define a state with or without a route.

```javascript
// in app-states.js (or whatever you want to name it)
$stateProvider.state('contacts', {
  template: '<h1>My Contacts</h1>'
}

// main-controller.js
function MainCtrl($state){
  $state.transitionTo('contacts');
}
```

```html
<!-- in index.html -->
<body ng-controller="MainCtrl">
    <section ui-view></section>
</body>
```


Of course, most states will have transitions so we've integrated it will with $state, but its not integral to the $state.
```javascript
// in app-states.js
$stateProvider.state('contacts', {
  url: "/contacts",
  template: '<h1>My Contacts</h1>'
}
```

* Unlike $routes, states can be nested (aka form a parent/child relationship). We want to do this with well-defined semantics based on Hierarchical State Machines.
```javascript
$stateProvider
  .state('contacts', {
      url: "/contacts",
      templateUrl: 'contacts.html'
  }
  .state('contacts.list', {
      url: "/list",
      templateUrl: 'contacts.list.html'
  }    
```

* Places support multiple named views with well-defined semantics.
```html
<!-- somereportthing.html -->
<body>
    <div ui-view="filters"></div>
    <div ui-view="tabledata"></div>
    <div ui-view="graph"></div>
</body>
```
```javascript
$stateProvider
    .state('report', {
      views: {
        'filters': { ... templates, controllers, resolve, etc ... },
        'tabledata': {},
        'graph': {},
      }
    })
```
* Finally, to provide utility directives around this core concept that make it easy to implement navigation between places, highlighting the current place in the UI, and other app navigation-related tasks.