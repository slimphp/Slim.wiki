# Slim Framework Documentation

<h2 id="toc">Table of Contents</h2>

<ul>
	<li><a href="#overview">Overview</a></li>
	<li><a href="#init">Initializing Slim</a></li>
	<li><a href="#routes">RESTful Routes</a>
		<ul>
			<li><a href="#route-params">Route Parameters</a></li>
			<li><a href="#route-conditions">Route Conditions</a></li>
			<li><a href="#named-routes">Named Routes</a></li>
			<li><a href="#url-helper">URL Helper</a></li>
		</ul>
	</li>
	<li><a href="#request">The Request Object</a></li>
	<li><a href="#response">The Response Object</a></li>
	<li><a href="#views">Views</a></li>
	<li><a href="#middleware">Middleware</a></li>
	<li><a href="#errors">Error Handling</a></li>
</ul>

<h3 id="overview">Overview</h3>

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
	
### Requiring Slim

The first thing you must do is `require()` Slim into your bootstrap file. If you move the `slim/` directory elsewhere on your file system, it is important that you keep Slim's dependencies in the same directory as `Slim.php`. Keeping the files together enables you to only require `Slim.php` and have the other files required automatically for you. Assuming the `slim/` directory is on your include path, you only need to call:

	require('slim/Slim.php');
	
[Back to Top](#toc)