# Road Map
*Created September 25, 2010*<br/>
*Updated October 22, 2011*

This is the official Slim framework roadmap **working draft**. This is a living document that may very well change in the future.

## What are Slim's goals?

1. Remain light-weight, simple, and easy to use for both amateur programmers and professional programmers
2. Always favor clean syntax and simple solutions instead of messy syntax and complex solutions
3. Respect the 80/20 rule: satisfy 80% of common use cases rather than muddle the code-base for 20% of edge use cases
4. Support PHP 5 and above

## Git Workflow

Slim uses the same Git workflow as described at <http://nvie.com/posts/a-successful-git-branching-model/>. The `master` branch will always represent the latest production-ready point release. The `develop` branch will contain the latest features pending the next point release; the `develop` branch is not guaranteed to be stable, but it will more than likely work since new features are developed locally on separate Git branches and only merged into the `develop` branch when thought to be stable.

## Features Under Consideration

These are not assigned to a specific version, but they will likely be included sometime in the future. These are not assigned to a specific upcoming version release because they are under active discussion to determine the best approach for implementation. Do not submit pull requests for these features until you have discussed implementation plans with Josh Lockhart (the project creator/maintainer).

* HTTP Authentication support
* Issue separate request from within the app <https://github.com/codeguy/Slim/issues/121/>

## Version 1.6.x (Upcoming)

* Parse `Accept`, `Accept-Charset`, `Accept-Encoding`, `Accept-Language` request headers
* Introduce official plugin architecture
* Allow custom router dispatchers
* Offer Slim as a .phar archive

## Version 1.6.1 (Upcoming)

* Allow wildcard "*" characters in route patterns
* Allow true regular expression route patterns
* Let `urlFor()` be compatible with wild card or regex route patterns
* Simplify `Slim_Router` internal regular expression matching
* Stream file, data, or process output to HTTP client

## Version 1.6.0 (Upcoming)

All 1.6.0 changes are complete and available in the **develop** branch. Because these are large changes, I will leave them in the **develop** branch for a month to allow users time to vet their applications against the new version.

* New: Abstract server environment parsing out of Slim_Request.
* New: Use abstracted server environment parsing to enable mock requests for testing.
* New: Introduce Slim application middleware stack, similar to Rack.
* New: Clean up Slim run loop in favor of external middleware.
* New: Bump system requirements to PHP >= 5.2
* New: Ensure all new releases adhere to **major.minor.release** version scheme
* New: Parse JSON, XML, CSV HTTP request body using middleware

## Version 1.5.1 (Released September 3, 2011)

* Add setting to toggle response HTTP version between 1.1 and 1.0
* Add support for mapping routes to one or more HTTP methods without redefining routes
* Add support for HTTP OPTIONS method
* Return 405 response status if resource exists but for different HTTP request method(s)
* Pass caught Exception into custom Slim Error handler as first and only argument
* Delay `set_error_handler` and `set_exception_handler` until after Slim instantiation

## Version 1.5.0.1 (Released August 2, 2011)

* Delay custom error handler until Slim is ready to handle errors
* Force session serialization before HTTP response is sent to the client

## Version 1.5.0 (Released July 28, 2011)

See upgrade notes at <http://www.slimframework.com/documentation/upgrade_to_150>.

* Convert Slim to instance model rather than a Singleton model. This affects:
    * App initialization
    * Logging
    * Isolated Error and Exception handlers
* Application names
* Improved unit test coverage

## Version 1.3 (Released March 26, 2011)

* Sessions
    * CookieStore session handler (signed; encrypted if `mcrypt` available)
    * Flash messaging
* Application modes & configuration
* Improved Hook and Filter system
* Route middleware
* Restructure unit tests
* Move custom views to separate repository

### Upgrade Notes

Upgrading from 1.2 to 1.3 should be a straight-forward process. Just replace your `Slim/` directory with the latest version. The only potential gotchas you should watch out for are:

#### Sessions

PHP `$_SESSION` data is now stored in signed, encrypted Cookies using Slim's own Session handler. If your `$_SESSION` data will be larger than 4Kb, you should revert to PHP's default Session handler like this:

    Slim::init(array(
        'session.handler' => null
    ));

Sessions are started automatically by Slim. You do not need to call `session_start()`. <del>Session IDs are regenerated on each request for additional security</del> <ins>Removed due to issues with many simultaneous AJAX or asset requests</ins>.

#### Application Hooks and Filters

To invoke a hook in 1.3 (unlike prior versions), you now call `Slim::applyHook('name.of.hook')`. Assigning callables to a hook remains the same with `Slim::hook('name.of.hook', $callable)`.

#### Custom Views

To keep the core repository as light-weight as possible, all custom Views have moved to a separate repository at:

<https://github.com/codeguy/Slim-Extras>

## Version 1.2 (Released March 5, 2011)

This release marks the most important changes to-date within the Slim PHP 5 micro framework. All class names are updated so that Slim can use the industry-standard class autoloader (see link below). The class names in this release are final and will not be changed again in the future.

* REST improvements
    * Improved Request class
    * Abstract URI parsing and handling from Request
* New class auto loader (see [here](http://groups.google.com/group/php-standards/web/psr-0-final-proposal))
* Work with or without web server URL rewriting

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