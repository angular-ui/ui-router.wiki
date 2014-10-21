Верхнее условие то же, что и в остальных случаях -иерархия стейтов приложения.

провайдер роутинга (конфиг)
---------------------------


    .config(
        ['$locationProvider', '$stateProvider', '$urlRouterProvider', '$i18nUrlMatcherFactoryProvider',
        function($locationProvider, $stateProvider, $urlRouterProvider, $i18nUrlMatcherFactoryProvider) {
    
        $locationProvider
        .html5Mode(true)
        .hashPrefix('!');
    
        $urlRouterProvider.otherwise('/');
        $i18nUrlMatcherFactoryProvider.rootLocale('rus'); 

** ! в конфиге определяется локаль по-умолчанию !**

app parent state
=========

    $stateProvider
      .state('app', {
         views: {
            }
      })


Верхний стейт стоит родителем к стейту локали, здесь можно выполнять всякую предзагрузку и прединициализацию (подгрузить templateCache напр)

app.locale
--------

    .state('app.locale', { 
                url : $i18nUrlMatcherFactoryProvider.compile({
                  rus: '/',
                  en: '/:locale'
                }),
                views: {
                  
                  '@': {
                    templateUrl : '/partials/home.html',
                  },
                  'header' : {
                    templateUrl : '/header.html',
                  }
                }
            })

**От этого стейта должны расходиться все остальные стейты приложения**

State пользовательского view
----------------------------


      .state('app.locale.login', {  
        url: $i18nUrlMatcherFactoryProvider.compile({
          rus: '/login',
          en: '/:locale/login'
        }),
        views: {
           // Show login page
        }
      })

      .state('app.locale.logout', {
        url: $i18nUrlMatcherFactoryProvider.compile({
          rus: '/logout',
          en: '/:locale/logout'
        }),
        views: {
          '@': {
            controller: ['$state', function($state) {
    	          // переходим на другой вью в текущей локале
              $state.go('app.locale');
            }]
          }
        }
      })


Модифицированный провайдер ui-router, поддерживающий концепцию $i18nUrlMatcherFactory

    function I18nUrlMatcher(patterns, useCaseInsensitiveMatch, rootLocale, $urlMatcherFactoryProvider) {
      this.urlMatchers = [];
      this.params = [];
      this.values = {};
      this.rootLocale = rootLocale;
    
      Object.keys(patterns).forEach(function(locale) {
        var pattern = patterns[locale];
        var urlMatcher = $urlMatcherFactoryProvider.compile(pattern, useCaseInsensitiveMatch);
        this.urlMatchers[locale] = urlMatcher;
        this.params = urlMatcher.params;
        if (this.rootLocale == locale) {
          this.params.push('rootLocale');
        }
        if (this.params.indexOf('locale') < 0) {
          if (!this.rootLocale) {
            throw new Error("Missing ':locale' parameter in url '"+locale+": "+pattern+"'. If you still want to use it, you must set default locale by $I18nUrlMatcherFactory.rootLocale(rootLocale).");
          } else if (this.rootLocale != locale) {
            throw new Error("Missing ':locale' parameter in url '"+locale+": "+pattern+"'. Only urls of default locale, which is '"+this.rootLocale+"', can be without ':locale' parameter.");
          } else {
            this.params.push('locale');
          }
        }
      }.bind(this));
    }
    
    I18nUrlMatcher.prototype.format = function (values) {
      this.values = angular.extend({}, values);
      // Remove locale from default locale url
      if (values.locale == this.rootLocale) delete values.locale;
      return this.urlMatchers[this.values.locale] ? this.urlMatchers[this.values.locale].format(values) : null;
    };
    
    I18nUrlMatcher.prototype.concat = function (pattern) {
      return this.urlMatchers[this.values.locale] ? this.urlMatchers[this.values.locale].concat(pattern) : null;
    };
    
    I18nUrlMatcher.prototype.exec = function (path, searchParams) {
      var values;
      Object.keys(this.urlMatchers).some(function(locale) {
        var urlMatcherValues = this.urlMatchers[locale].exec(path, searchParams) || {};
        // Inject default locale
        if (this.rootLocale && urlMatcherValues.hasOwnProperty('rootLocale')) urlMatcherValues.locale = this.rootLocale;
        if (urlMatcherValues.locale == locale) {
          values = urlMatcherValues;
          return true;
        }
      }.bind(this));
      return values;
    };
    
    I18nUrlMatcher.prototype.parameters = function () {
      return this.params;
    };
    
    /*
    I18nUrlMatcher.prototype.toString = function () {
      return this.source;
    };
    */
    
    /**
     * @ngdoc object
     * @name ui.router.util.$i18nUrlMatcherFactory
     *
     * @description
     * Factory for {@link ui.router.util.type:I18nUrlMatcher} instances. The factory is also available to providers
     * under the name `$i18nUrlMatcherFactoryProvider`.
     */
    function $I18nUrlMatcherFactory($urlMatcherFactoryProvider) {
    
      var useCaseInsensitiveMatch = false;
      var rootLocale;
    
      this.rootLocale = function(value){
        if (value) {
          rootLocale = value;
        } else {
          return rootLocale;
        }
      };
    
      /**
       * @ngdoc function
       * @name ui.router.util.$i18nUrlMatcherFactory#caseInsensitiveMatch
       * @methodOf ui.router.util.$i18nUrlMatcherFactory
       *
       * @description
       * Define if url matching should be case sensistive, the default behavior, or not.
       *   
       * @param {bool} value false to match URL in a case sensitive manner; otherwise true;
       */
      this.caseInsensitiveMatch = function(value){
        useCaseInsensitiveMatch = value;
      };
    
      /**
       * @ngdoc function
       * @name ui.router.util.$i18nUrlMatcherFactory#compile
       * @methodOf ui.router.util.$i18nUrlMatcherFactory
       *
       * @description
       * Creates a {@link ui.router.util.type:UrlMatcher} for the specified pattern.
       *   
       * @param {string} pattern  The URL pattern.
       * @returns {ui.router.util.type:I18nUrlMatcher}  The I18nUrlMatcher.
       */
      this.compile = function (patterns) {
        return new I18nUrlMatcher(patterns, useCaseInsensitiveMatch, rootLocale, $urlMatcherFactoryProvider);
      };
    
      /**
       * @ngdoc function
       * @name ui.router.util.$i18nUrlMatcherFactory#isMatcher
       * @methodOf ui.router.util.$i18nUrlMatcherFactory
       *
       * @description
       * Returns true if the specified object is a UrlMatcher, or false otherwise.
       *
       * @param {Object} object  The object to perform the type check against.
       * @returns {Boolean}  Returns `true` if the object has the following functions: `exec`, `format`, and `concat`.
       */
      this.isMatcher = function (o) {
        return isObject(o) && isFunction(o.exec) && isFunction(o.format) && isFunction(o.concat);
      };
    
      /* No need to document $get, since it returns this */
      this.$get = function () {
        return this;
      };
    }

подключаем в основной модуль

    angular.module('ui.router').provider('$i18nUrlMatcherFactory', ['$urlMatcherFactoryProvider', $I18nUrlMatcherFactory]);


Использование в контроллере:
----------------------------

    //  url in current :locale
    $state.go('app.locale.login');

    // Указываем локаль при переходе
    $state.go('app.locale.login', {locale: 'en' });

templates
---------

**With binding:**

    <a ng-href="{{$state.href('app.locale.login')}}">State's url in current :locale language</a>


    <a ng-href="{{$state.href('app.locale.login', { locale: 'en' })}}">State's url in en language</a>

**Without binding:**

    <a ui-sref="app.locale.login">State's url in current :locale language</a>
    <a ui-sref="app.locale.login({ locale: 'en' })">State's url in en language</a>


Преимущества возможно
---------------------

При этом подходе core-service angularjs остается нетронутым, то есть все его директивы работают как и прежде.

Портал возможен к индексации поисковиком во всех локалях, благодаря разным урлам.

Контент остается в своем view (упрощает редактирование кода)
