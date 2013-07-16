This article presents a methodology in which we use UI-Router to organize the presentation layer for our large-scale application (very big site in the retail space), in order to minimize redundancies and special-case logic, and maximize re-use and DRY  principle. We will first list the principles that guide us, and then delve into the ones that we touched upon, which are all about routing. Also, it describes a couple of patches we did (which might be already supported in newer versions or through PRs). 
All this is presented here as a suggestion and as basis for discussion: we would love to get comments and ideas.
 
Also, if you want the TLDR, just scroll to the end. This way you’ll see some of the nice diagrams on the way :)

# Principles
There are a few principles that guide us for the design of the UI layer. Our architecture should include:
* 	Reusable decoupled components
* 	Events
* 	MVC
* 	Data binding
* 	Dependency Injection
* 	Unit Testing
* 	…
* 	Layouts
* 	Widgets


While Angular.js itself took care of Events, MVC, Reusability, DI, and UT etc rather nicely, we needed a way to organize layouts and widgets. This is particularly important in an environment like ours, where business teams would like to easily change layouts, sometimes according to content. For example, when category is Electronics, let's show a 3-row layout, and for books, a new marketing ad should appear with advertising a new campaign.

# The Router
The main component which is responsible for all this is the Router.  It really provides the skeleton of the application, by way of managing an 'application state'. 

## States
What is an application state? in theory, every time the user changes something on the screen, it’s a new state. Clicking on an 'read more...' link, typing inside an input box, all these really changes internal memory structures and external presentation and could be considered as a new state. But for us, states mean those changes which the user can bookmark, and the small changes do not count. What counts are those big transitions - usually changing the whole look of the pages, and bringing in new content in large areas of the screen. In other words, changes that caused a new URL to appear in the URL line.

A word about a URL. In the old server-side world, a new URL would have meant a trip to the server, requesting a full new page and presenting it as a whole in the browser. For us, it is different. A single page application looks at the URL line as just another, even if very important, field of the application. Remember how it works: let's say a link /category/Electronics is displayed on some widget of the app, and the user clicks on it. The browser then takes over and does the first important thing: 

(1) Change of the URL line

But, no round trip is happening, since it was suppressed (either by a hash bang # more or by html5/pushstate mode) by the angular framework. Rather, the next step is done by the router. it looks at the new URL and decides what to do. But we need to explain that further. What does 'decides what to do' mean? What we really do on a new URL, is move to a new 'State':

(2) Router receive a notification on the URL change, and moves to a new State (based on a set of rules it has built on configuration time)

And here we the router does two very simple actions: loading of new HTML partials ('templates' or 'views' in ui-router lingo), and running new JavaScript functions ('Controllers') to populate them ('bind') with data.

Now, this is the simple core of the UI router. As the name 'router' implies, the request (given in a format of a URL), routes to a set of actions, that are configured by the new state. 

## A structured approach
While UI-router is built to allow several different use cases (and rightfully so, as it is a framework that needs to serve many webmasters), but in a large organization, this might mean a mess. As architects, we have decided to enforce a certain methodology, or process, on the way the router should be used. We did that in order to simplify the design, to adhere to our Principles listed above, and to prevent the users (i.e. the application functional programmers) from cornering themselves into hardly used special cases. Our approach is built around layouts and widgets. 

### Layouts and Widgets
We divide conceptually our world to 2: Layouts and Widgets. Widgets are Angular directives, that code the functionality – getting data from the server and presenting it, and Layouts are HTML files that are used to position the widgets. Our router is configured so that for every state it knows which layout to use, and for each layout, which widget  to display. For each layout, one (and so far, only one) a sub-layout could be configured. This approach is repeated recursively in each sub layout. That's really the crux of it. 

Lets jump to some examples and some code to see how it works. Let's say we want to configure our catalog side of the application - where the customer can search and browse the products.

At the root level, we are looking on an app where every page has an header and a footer. Hence we need to attach a layout to the 'home' state where that is configured:
<img src="http://imageshack.us/a/img5/6866/df6e.png"></img>

Since we want this to exist in every state, this should be mapped to every URL that starts with / or with /home - meaning, xx.com/ or xx.com/home

Once we move further into the application catalog area, (/home/catalog), we want it to have a 3 column layout, with a marketing widget on one side and a recommendation directive on another side:
<img src="http://imageshack.us/a/img33/9320/6rn.png" /><br/>

And continuing with a nested approach, the middle sub section could be used for product details and product list.  

The configuration for that, using UI-Router, is very simple and consists of two types of files:
1. routingstates.js where the state is configured, residing (for us) under the folder - <project root>/app/js
2. the different layouts HTML files, residing under <project root>/app/partials/layouts 

for the home and catalog states, the routingstates.js would look like:
     
     // home state
     appModule.config(function($stateProvider) { 
    
        $stateProvider.state('home', {
            url: '/home',
            templateUrl: '/partials/layouts/home.html'
        });
    
    });
    
    // catalog state
    
    appModule.config(function($stateProvider) {
    
        $stateProvider.state('catalog', {
    
            parent: 'home',
            url: '/catalog',
            templateUrl: '/partials/layouts/catalog.html'
    
        });
    
    });


The fields are pretty self-explanatory. Note that we specified that home state is the parent of catalog state.
The layouts are whatever we specify inside templateURL:
home.html:
    <div class="span12">

      <div>

        <xx1header></xx1header>

      </div>

      <div ui-view>

         <!--subsection comes here-->

      </div>

      <div>

        <xx1footer></xx1footer>

      </div>

   </div>

catalog.html
    <div class="col3">

      <div>

        <recommendation></recommendation>

      </div>

      <div ui-view>

        <!--subsection comes here-->

      </div>

      <div>

        <marketing zoneid='12'></marketing>

      </div>

   </div>


As you can see, the URL is bound to a template. The templates are html files. Here, it carries just simple styling for the divs but of course on the developed site it would be much richer. Each template contains 2 types of entities:
1.	Widgets (directives)
2.	The ui-view subsection

The widgets on the home page are the <ww1header></ww1header> and the <ww1footer></ww1footer> directives. The subsection is inserted by the router at the ui-view location, replacing it with the child. For this example, if the URL line is www.xx.com/home/catalog, it will replace the ui-view with the catalog.html. Catalog.html in turn specify the recommendation and marketing (ad) directives (on a side note, the marketing directive carries also a unique zone id, so it could request data from the ad server). It expects an inner layout for its subsection - for example, we could specify the product details layout, which does not require any more nested sections:



    <div class="span12">

        <productdetails></productdetails>

    </div>


That's it! Once the the URL line changes - due to a click, or at application boot, the flow commences and eventually, places widgets inside the app. 

The important thing is what is not present in the layouts: no logic. No controllers, models or any Angular directives – maybe except animation or other presentation-related directives.

### Flow
The following diagram shows what happens when the router moves to a new state:
<img src="http://imageshack.us/a/img844/8290/0ts6.png" /><br/>

## Remarks
A few remarks are needed. First, note that it is the individual widget that performs the actual binding work. Although Angular-UI-Router supports it, we do not run any javascript controller as part of moving into a new state. We only use the layouts for a positional configurations.


Also, if you think the architecture is clean, some might say it's too clean. It has some shortcomings. For one, it does not allow for a page without a footer, for example. Second, what about content-driven layouts? Let's touch on it in the next sections

## Special cases
UI-Router supports a simple when-style route, which allows to specify a full template for a certain URL. This should give us a nice fallback in case someone comes with a crazy page that does not fits inside our nested scheme. We would then add the following when to $stateProvider:

    appModule.config(function($stateProvider) {
    
        $stateProvider.state('helppagefordummies', {
    
            url: '/catalog/helppage/:helpId',
            templateUrl: 'partials/layouts/help.html'
    
        });
    
A more interesting and needed solution is for content-driven layouts. For this, we had to patch the UI-Router a little.

## TemplateProvider
UI-Router allows to specify a templateProvider function instead of the templateUrl static config option. This in principle allows us to look on the state parameters ($stateParams) and use it to get the right template. So we could do something like:

    // catalog state
    appModule.config(function($stateProvider) {
    
        $stateProvider.state('category', {
            parent: 'catalog',
            url: '/category/:categoryId',
            templateProvider: dynamicTemplateProvider
        });
    
    });

Where dynamicTemplateProvider is a global function that will ask the server for a template based on the state and the parameters:


    function dynamicTemplateProvider(config,$state, $http, $stateParams,$templateCache){
    
        if (config.name=="")
            return null;
        var url = '/api/CMSTemplate?state='+config.name;
        // add all the parameters
        angular.forEach($stateParams, function(value, key){
            url = url + '&'+key+'='+value;
        });
    
        return $http
            .get(url, { cache: $templateCache })
            .then(function(response) {
                return response.data; });
    }
    
    dynamicTemplateProvider.$inject = ['config','$state', '$http', '$stateParams','$templateCache'];


The function calls a 'CMS' system, that has a pre-configured template for every state. The state name (config.name) is passed as a parameter.

The only small issue was that the state name that we are transitioning to was not available on the injectables list. . We patched angular-ui-router a line so can inject a 'config' parameter with the state name:

       // Template
        locals.config = view; // added to inject 'config'
        promises.push($q
          .when($templateFactory.fromConfig(view, $stateParams, locals) || '')
          .then(function (result) {
            $view.$template = result;
          }));


## Client Redirects

Last, we needed the ability to support redirects. This is done for two main purposes. First, in order to preserve SEO ranking - if we had a page with good ranking and its name now changed (since we moved from .NET to HTML5 maybe?), we would like to have a new link shown to the crawler bots. Also, we need to compensate for changed category names that hasn't yet been reflected in all referencing widgets: we are a large company, so a team building an HTML ad somewhere, could still link a category whose id was changed. 
Usually, this was easily supported on server side - just go to a database and get the new link, if any. We could do that for crawlers - see if the link has changed, and return a 301 if it did. The crawler then would request the new URL and would still preserve the ranking. However, for in-app links, this should be supported on the app itself. We dont wont waits, so I've used an asynchronous call to the server, and get the 'real' state to transition to. For example, the following 'when' would call the server for redirected URL for every URL that includes Electronics 

    appModule.config(function($routeProvider,   $urlRouterProvider, $stateProvider) {
    ...
       $urlRouterProvider.when(/Electronics/i,function (match,location) {
           var stateProvider = $stateProvider;
            var http = angular.injector(['ng']).get('$http');
            var urlStr = encodeURIComponent(location.url());
            http.get('/api/fancy/?url='+urlStr).then(function(result) {
                    if (result.data.state !== "undefined")
                        $stateProvider.transitionTo(result.data.state,result.data.params);
                    });
            return true;
        });
    	

There's one problem though: the original ui-router does not support a 'transitionTo' function to be exposed through $stateProvider. Yet at the time of configuration (when this 'when' is called, $state (where $transitionTo API is available) cannot be injected - only providers can (you could see my explanation here on stackoverflow). Again I changed ui-router

    // Expose transitionTo on $stateProvider too
    this.transitionTo = transitionTo;
    function transitionTo(to, toParams, updateLocation,reloadOnSearch) ...


The other problem is that we could end up with too many word-specific redirects, and an extra call for the server. For that, we could maybe add this to the dynamicTemplateProvider and send it all out in one call, being less chatty and a little bit more chunky. Still on the to do list. 

# TL; DR
The router design proposed here uses the Angular-ui-router as a base, using the ability to nest layouts. It adds to it several important concepts and functionalities
1. A schema where layouts are separated from directives, allowing business and ‘technicians’ to change layouts, while developers are responsible for the directives
2. A server side CMS template provider in order to dynamically serve layouts, based on the content
3. A redirect engine for converting old URLs to new ones

All in all, we are suggesting this architecture in order to strike the right balance between structure and flexibility, all with the elegance of this great new ui-router. 