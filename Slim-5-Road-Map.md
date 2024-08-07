**Status:** Draft / Planning

Current working branch: https://github.com/odan/Slim/tree/5.x

Changelog: https://github.com/odan/Slim/blob/5.x/CHANGELOG.md

Slim 5 Issues: https://github.com/slimphp/Slim/issues?q=is%3Aissue+is%3Aopen+label%3A%22Slim+5%22

## Planning

- [x] Collect feedback from the Slim community to identify pain points and desired features.
- [x] Identify how new PHP 8 features can be integrated to enhance Slim 5

## Changes

- [x] Bring back the simplicity. Simplify App instantiation. The AppFactory should not be needed anymore. 
- [x] Improve DI container integration. Make the DI container a first-class citizen. Require a PSR-11 package.
- [x] Ensure that route attributes are always in the Request #3280. See new `RoutingArgumentsMiddleware`.
- [x] Unify `CallableResolver` and `AdvancedCallableResolver` #3073. Resolved with the new CallableResolver.
- [x] Resolving middleware breaks if resolver throws unexpected exception type #3071. Resolved with the new CallableResolver.
- [x] Forward logger to own `ErrorHandlingMiddleware` #2943. See new `ExceptionLoggingMiddleware`.

## New Features

- [x] Provide interfaces for each integrated feature. See new 
- [x] Add new `RoutingMiddleware` and the new `EndpointMiddleware`.
- [x] Optimize middleware execution pipeline: Provide FIFO middleware support. FIFO by default. Can be changed to LIFO using the AppBuilder.
- [x] Provide integrated base path middleware. See new `BasePathMiddleware`.
- [x] Provide support for other routing packages. The `RoutingMiddleware` and/or `EndpointMiddleware` can be replaced with custom middleware implementations.
- [x] Provide support for custom error handlers using a new interface (`ExceptionHandlerInterface`). See new `ExceptionHandlingMiddleware`.
- [x] Provide support for custom error logging. See new `ExceptionLoggingMiddleware`.
- [ ] Provide [CallbackStream](https://gist.github.com/odan/75c2938c419af2a590675bddeb941a0d#file-callbackstream-php).
- [ ] Provide a ShutdownHandler (using a new ShutdownHandlerInterface)

## Dependencies

- [x] Require >= PHP 8.2
- [x] PSR-7 and PSR-15 compliance: Require at least psr/http-message 2.0.
- [x] PSR-11 compliance: Require at least psr/container 2.0.
- [x] PSR-3 compliance: Require at least psr/log 3.0

## Documentation

- [ ] Update and expand the official documentation to cover new features and best practices.
- [ ] Provide updated tutorials and example applications to help developers get started with Slim 5.
- [ ] Add migration guide

## Remove

- [ ] Move ErrorMiddleware from Slim 4 into a new package? TBD

## Testing

- [x] Require PHPUnit 11.  
- [ ] Optimize tests. Avoid mocking where possible.
- [ ] Use Mockery for all new tests which require mocking. Drop prophecy?

##  Final Release

* Release Candidate: Prepare and release the Slim 5 release candidate for final testing.
* Official Release: Launch Slim 5 with complete documentation and migration guides.


## Minimal Slim 5 Example

**Installation:**

```
composer require slim/slim:5.*
composer require slim/psr7
composer require php-di/php-di
```

File: `public/index.php`

```php
<?php

use Slim\Builder\AppBuilder;
use Slim\Middleware\BodyParsingMiddleware;
use Slim\Middleware\EndpointMiddleware;
use Slim\Middleware\ExceptionHandlingMiddleware;
use Slim\Middleware\ExceptionLoggingMiddleware;
use Slim\Middleware\RoutingMiddleware;

require __DIR__ . '/../vendor/autoload.php';

// Build the App instance
$builder = new AppBuilder();

$app = $builder->build();

// Add middleware (New: FIFO by default)
$app->add(RoutingMiddleware::class);
$app->add(BodyParsingMiddleware::class);
$app->add(ExceptionHandlingMiddleware::class);
$app->add(ExceptionLoggingMiddleware::class);
$app->add(EndpointMiddleware::class);

// Register Routes
$app->get('/', function ($request, $response, $args) {
    $response->getBody()->write("Hello, World!");
    return $response;
});

// Register route with action class
$app->get('/ping', \App\Action\PingAction::class);

// Run the app
$app->run();
```

 