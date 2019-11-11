## Summary

- [Summary](#summary)
- [WaterPipe configuation](#waterpipe-configuration)
- [Creating Pipes](#creating-pipes)
  - [Using anonymous functions](#using-anonymous-functions)
  - [Using RouteActions](#using-routeactions)
  - [Using callables](#using-callables)
- [Defining routes](#defining-routes)
  - [Static routes](#static-routes)
  - [Routes with named parameters](#routes-with-named-parameters)
  - [Regex-based routes](#regex-based-routes)
- [Handling incoming Requests](#handling-incoming-requests)
  - [Request URI](#request-uri)
  - [Request method](#request-method)


***


## WaterPipe configuration

If you want, you can customize the behaviour of WaterPipe using the `WaterPipeConfig` class. Available options are:

- `queryStringEnabled`: This option is a `boolean` defining if the use of **query strings** are enabled in your pipes. The default value is **`true`** ;
- `defaultCharset`: This option is a `string` defining the default charset to use when processing responses. The default value is **`"utf-8"`** ;
- `useStdrr`: This option is a `boolean` defining if WaterPipe have to use the `STDERR` output channel to print errors and uncaught exceptions. The default value is **`true`** .

To configure WaterPipe, you just have to retrieve the singleton and define values, **before** creating pipes.

```php
<?php

use \ElementaryFramework\WaterPipe\WaterPipeConfig;

// Edit configuration
$config = WaterPipeConfig::get();
$config->setUseStderr(false);
$config->setDefaultCharset("ISO-8859-1");

// You can now create your pipes...
```

## Creating Pipes

There are several ways to create routes with WaterPipe. Each of them has been designed to match common Web Design Patterns and architectures.

### Using anonymous functions

This is the way you have seen in the [Getting Started](Getting-Started) guide. Here you create your URI callback in an anonymous function, wrapping as parameters the Request and the Response of the current context.

```php
$pipe->request('/hello/to/world', function (Request $req, Response $res) {
    $res->sendText("Hello, world !");
});
```

By this way, you have the hability to leave URIs and their callbacks at the same place. It can help you for maintenenance, but can make the file hard to edit if many routes are created into it...

### Using [RouteAction]s

[RouteAction] help you wrap your URI callback in a specific class. This class must extend the abstract `RouteAction` class and implement the `execute()` method. Using RouteAction, you have to access the Request and the Response of the current context through `RouteAction::_request` and `RouteAction::_response` properties.

```php
class RouteActionExample extends \ElementaryFramework\Routing\RouteAction
{
    public function execute()
    {
        $this->_response->sendText("Hello, world !");
    }
}

$pipe->request('/hello/to/world', RouteActionExample::class);
// -- OR --
$pipe->request('/hello/to/world', new RouteActionExample);
```

The main advantage of RouteAction is the code reuse when many URI have the same callback (or the callback change only according to URI parameters).

### Using callables

Besides anonymous functions, WaterPipe support any kind of callable forms supported by PHP.

```php
class HelloWorldController
{
    public static function helloToWorldStatic(Request $req, Response $res)
    {
        $res->sendText("Hello, world !");
    }

    public function helloToWorld(Request $req, Response $res)
    {
        $res->sendText("Hello, world !");
    }
}

function helloWorld(Request $req, Response $res)
{
    $res->sendText("Hello, world !");
}

// Using static method with callable array form
$pipe->request('/hello/to/world', [HelloWorldController::class, 'helloToWorldStatic']);

// Using instance method with callable array form
$pipe->request('/hello/to/world', [new HelloWorldController, 'helloToWorld']);

// Using function names
$pipe->request('/hello/to/world', 'helloworld');

// Using closures
$pipe->request('/hello/to/world', \Closure::fromCallable(/* Any previous callable form as parameter */));
```

> Note it is important that the called function in the callable form **must** have as parameters the Request and the Response.

## Defining routes

When you create pipes, you have to define route on which the pipe will be executed.

```php
$pipe->request('your_route_here', function (Request $req, Response $res) {
    // Execute...
});
```

There are many ways to define a route, according to your needs.

### Static routes

Static routes doesn't change anymore during the pipe resolution process, for example `/api/posts/all`. They are resolved as is, and used as is.

### Routes with named parameters

It's possible to create a route and provide to it a *named parameter*, for example `/api/posts/:id`, where `:id` is the parameter. It's possible to give to the route an infinite number of parameters.

Named parameters are resolved during the pipe resolution process, for example, incoming requests to `/api/posts/1`, `/api/posts/92345`, `/api/posts/category_php`, `/api/posts/user5517`, `/api/posts/no-category`, `/api/posts/all.json` will match the `/api/posts/:id` route. So, when using named parameters, it's important to parse the resolved value to be sure it contains what you want.

### Regex-based routes

With WaterPipe, you can create routes based on Regular Expressions (RegEx). It can give you more flexibility and safety to process your requests. For example, a regex route like `/api/posts/(\d+)` will only be executed for incoming requests to `/api/posts/10`, `/api/posts/8823`, etc...

There is no restriction on the kind of regular expression used, for example, a regex route like `/posts/(?<category>\w+)/(?<id>\d+)/(\d+)-(\k<category>)-(\k<id>).html` will be executed for incoming requests to `/posts/test/1727/123123123-test-1727.html` or `/posts/programming/33491/20191103-programming-33491.html`, but not `/posts/games/385/9914346-minecrat-385.html` because it's doesn't match the regex.

## Handling incoming [Request]s

The [Request] class manages in an OOP way all the datat sent by the client. When you receive an HTTP request, an unique instance of this class (representing that request) can be accessed via `Request::capture()`.

The [Request] class is composed of methods and properties allowing you retrieve information from the raw HTTP request:

- `Request::$uri`: This property returns an instance of the [RequestUri] class.
- `Request::getMethod()`: This method returns an `integer`, representing the HTTP request method. This `integer` represent values from the static class [RequestMethod].
- `Request::getParams()`: This method returns a [RequestData] instance, storing all information about **HTTP GET parameters**.
- `Request::getBody()`: This method returns a [RequestData] instance, storing all information about the **request body**.
- `Request::getCookies()`: This method returns a [RequestData] instance, storing all information about **HTTP cookies** associated to the request.
- `Request::getHeader()`: This method returns an instance of the [RequestHeader] class, and allow you to retreive HTTP headers associated to the request.
- `Request::isAjax()`: This method is used to check if the request was sent using AJAX. It's helpful for REST services.

### Request URI

The URI of the incoming request is accessed via the `Request::$uri` property:

```php
$pipe->request('your_route_here', function (Request $req, Response $res) {
    // Access to informations about the URI via $req->uri
});
```

This will return an instance of the [RequestUri] class.

With this, you can access resolved values of variables in routes with named parameters or regex-based routes, using the `RequestUri::getParams()` method.

> The `RequestUri::getParams()` method is totally different than the `Request::getParams()` method. The first one returns URI paramters, and the second returns request parameters, formerly GET parameters.

[RouteAction]:https://github.com/ElementaryFramework/WaterPipe/blob/master/src/WaterPipe/Routing/RouteAction.php
[Request]:https://github.com/ElementaryFramework/WaterPipe/blob/master/src/WaterPipe/HTTP/Request/Request.php
[RequestUri]:https://github.com/ElementaryFramework/WaterPipe/blob/master/src/WaterPipe/HTTP/Request/RequestUri.php
[RequestMethod]:https://github.com/ElementaryFramework/WaterPipe/blob/master/src/WaterPipe/HTTP/Request/RequestMethod.php
[RequestData]:https://github.com/ElementaryFramework/WaterPipe/blob/master/src/WaterPipe/HTTP/Request/RequestData.php
[RequestHeader]:https://github.com/ElementaryFramework/WaterPipe/blob/master/src/WaterPipe/HTTP/Request/RequestHeader.php
