Some useful information extracted from this [comment.](https://github.com/angular-ui/ui-router/issues/26#issuecomment-15820695)

$urlRouterProvider.when(match, handler)

Match can be
* a RegExp
* a UrlMatcher
* a String (gets compiled into a UrlMatcher via $urlMatcherFactory) 

If the handler is a function, it gets invoked if $location matches. It can return:
* falsy to indicate that the rule didn't match after all, then $urlRouter will continue trying to find another one that matches
* a String, which is treated as a redirect and passed to $location.url()
* nothing or any truthy value tells $urlRouter that the url was handled

The handler can also be a string, which is treated as a redirect, and is interpolated according to the syntax of match (i.e. like String.replace() for RegExp, or like a UrlMatcher pattern otherwise).

There's also a lower-level function $urlRouterProvider.rule() that takes an arbitrary function that gets passed $location.