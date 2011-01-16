# Road Map
*Created September 25, 2010*<br/>
*Updated January 10, 2011*

This is the official Slim framework roadmap **working draft**. This is a living document that may very well change in the future.

## What are Slim's goals?

1. Remain light-weight, simple, and easy to use for both amateur programmers and professional programmers
2. Always favor clean syntax and simple solutions instead of messy syntax and complex solutions
3. Respect the 80/20 rule: satisfy 80% of common use cases rather than muddle the code-base for 20% of edge use cases
4. Support PHP 5 and above

## Git Workflow

Slim uses the same Git workflow as described at <http://nvie.com/posts/a-successful-git-branching-model/>. The `master` branch will always represent the latest production-ready point release. The `develop` branch will contain the latest features pending the next point release; the `develop` branch is not guaranteed to be stable, but it will more than likely work since new features are developed locally on separate Git branches and only merged into the `develop` branch when thought to be stable.

## Version 1.1 (In Progress)

* New default template for fresh install
* Convert to 4-space indents instead of using TABs
* <del>Support for HTTP HEAD requests</del>
* <del>Full inline documentation review.</del>
* <del>Better application logging</del> <ins>Done. See develop branch.</ins>
* <del>View interface updates</del>
    * The View class now has a brand new method interface
    * In custom View classes, CustomView::render() should `return` output rather than `echo` output
    * View now supports `View::render()` to **return** a rendered template, and `View::display()` to **echo** a rendered template
* <del>Plugin architecture</del><ins>See <https://github.com/codeguy/Slim/wiki/Slim-Framework-Documentation#slim-plugins></ins>
* <del>Content negotiation</del> <ins>Removed from 1.1. Will be scheduled for later release.</ins>
* <del>Authentication</del><ins>Removing from 1.1. Someone can feel free to create an authentication plugin using the new Hook Plugin System. I don't think this needs to be hard-coded into the core framework.</ins>
* Routing updates
    * <del>Application-wide route conditions</del> <ins>Done. See develop branch.</ins>
    * <del>Optional route segments with default values</del> <ins>Done. See develop branch.</ins>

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

* HTTP OPTIONS and TRACE method support
* Route memoization <https://github.com/codeguy/Slim/issues/issue/74/>