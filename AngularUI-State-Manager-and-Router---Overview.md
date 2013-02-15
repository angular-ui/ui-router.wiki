**Main Features:**
* A state manager, keeps state logic separate from routing logic.
* Can set multiple views via named views.
* Backwards compatible with Angular v1 router
* Various other nuggets of goodness

***

## 1. State Manager

The new $stateProvider works similar to Angular's v1 router, but it focuses purely on state. 
* A state corresponds to a "place" in the application in terms of the overall UI and navigation. 
* A state describes (via the controller / template / view properties) what the UI looks like and does at that place. 
* States often have things in common, and the primary way of factoring out these commonalities in this model is via the state hierarchy, i.e. parent/child states aka nested states. 

A state in its simplest form can be added like this (typically within module.config):
```
$stateProvider.state( still working on this.
```









, as well as what dependencies those controllers need to be provided with (via the resolve property). There are also optional 'onEnter' and 'onExit' callbacks that get called when a state becomes active and inactive respectively. The callbacks also have access to all the resolved dependencies.