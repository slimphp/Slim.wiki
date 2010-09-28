<h1>Slim Framework Documentation</h1>

<h2 id="slim-toc">Table of Contents</h2>

* [Overview](#overview)
* [Initialize Slim](#init)
* [RESTful Routes](#routes)
    * [Route Parameters](#route-params)
    * [Route Conditions](#route-conditions)
    * [Named Routes](#named-routes)
    * [URL Helper](#url-helper)
* [The Request Object](#request)
* [The Response Object](#response)
* [Views](#views)
* [Before and After Callbacks](#callbacks)
* [Errors](#errors)

<h2 id="overview">Overview</h2>

Slim lets you build a complete PHP web service with only a single PHP file. It's quite simple. The typical process for writing a Slim application is:

	//Require Slim
	require('slim/Slim.php');

	//Initialize Slim
	Slim::init();

	//Define routes
	Slim::get('/books/:id', function ($id) {
		//Show book with id = $id
	});

	//Run Slim
	Slim::run();
	
<h2>Requiring Slim</h2>

The first thing you must do is `require()` Slim into your bootstrap file. If you move the `slim/` directory elsewhere on your file system, it is important that you keep Slim's dependencies in the same directory as `Slim.php`. Keeping the files together enables you to only require `Slim.php` and have the other files required automatically for you. Assuming the `slim/` directory is on your include path, you only need to call:

	require('slim/Slim.php');
	
[Back to Top](#slim-toc)