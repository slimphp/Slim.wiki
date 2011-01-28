# Road Map
*Created September 25, 2010*<br/>
*Updated January 16, 2011*

This is the official Slim framework roadmap **working draft**. This is a living document that may very well change in the future.

## What are Slim's goals?

1. Remain light-weight, simple, and easy to use for both amateur programmers and professional programmers
2. Always favor clean syntax and simple solutions instead of messy syntax and complex solutions
3. Respect the 80/20 rule: satisfy 80% of common use cases rather than muddle the code-base for 20% of edge use cases
4. Support PHP 5 and above

## Git Workflow

Slim uses the same Git workflow as described at <http://nvie.com/posts/a-successful-git-branching-model/>. The `master` branch will always represent the latest production-ready point release. The `develop` branch will contain the latest features pending the next point release; the `develop` branch is not guaranteed to be stable, but it will more than likely work since new features are developed locally on separate Git branches and only merged into the `develop` branch when thought to be stable.

## Version 1.2 (In Progress)

* REST improvements
    * Nested resource routing
    * <del>Improved Request class</del>
    * <del>Abstract URI parsing and handling from Request</del>
    * Abstract Mimetype parsing and handling from Request
    * Content negotiation
    * See <http://code.google.com/p/implementing-rest/wiki/RESTImplementationToolkit>
* <del>New class auto loader</del> (see [here](http://groups.google.com/group/php-standards/web/psr-0-final-proposal))
* <del>Work with or without web server URL rewriting</del>
* Improved debugging (Development, Production, Test modes)
* Improved Hook and Filter system

## Version 1.1 (Released January 16, 2011)

* Full inline documentation review
* New default template for fresh application install
* Convert to 4-space indents instead of using TABs
* Support HTTP HEAD requests
* New, extensible application logging
* View interface updates
* Plugin hook architecture
* Application-wide route conditions
* Optional route segments with default values

## Version 1.0 (Released November 2, 2010)

* Initial test coverage for primary classes
* Slim class loader
* Establish version numbering system
* Move Getting Started and Documentation to GitHub Wiki
* HTTP caching (ETag and LastModified)
* Cookie management
* Route redirects
* Route passing
* Route naming and urlFor helper
* Instantiate View in Slim::init()
* Improve Exception and Error handling
* Add "Contributing to Slim" Wiki page with expectations, style guidelines, etc.
* Write example custom View classes for Twig, Smarty, Mustache, etc.
* Add Slim app settings
* Add Slim app logging
* Improve test coverage for Request and Response
* Ensure inline documentation for Slim classes is complete

## Long Term Features

* Route::urlWithparams(array(key => value))... more object oriented URL generation for a given route.
* HTTP OPTIONS and TRACE method support
* Route memoization <https://github.com/codeguy/Slim/issues/issue/74/>