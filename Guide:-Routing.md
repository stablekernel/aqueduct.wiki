#Router

Instances of a *Router* will map a *ResourceRequest* to another request handler based on the request's URI. A request handler is simply a function that takes a single *ResourceRequest* parameter.

*Router*s are effectively a mapping of *Route*s to *ResourceRequest* *Stream*s. During setup, routes are added to a router via the method *addRoute*. This method takes a route format string to describe the route pattern and returns a *Stream* of *ResourceRequest*s. A handler for that route can be attached by listening on the returned stream.

```
var router = new Router();
var userStream = router.addRoute("/users");

userStream.listen((req) {
	req.statusCode = 200;
	req.write("This is the /users endpoint.");
	req.close();
});

``` 

A router is delivered requests to route via its *routeRequest* method. This method can be hooked up to a stream delivering *ResourceRequest*s.

```

var router = new Router();
var userStream = router.addRoute("/users");

userStream.listen((req) {
	req.statusCode = 200;
	req.write("This is the /users endpoint.");
	req.close();
});


HttpServer.bind(InternetAddress.ANY_IP_V4, 8080)
	.map((HttpRequest req) => new ResourceRequest(req))
	.listen(router.routeRequest);

```

A router, in other words, routes a stream of *ResourceRequest*s to other streams that have been attached to the *Router*. Each of these streams is a *ResourceRequest* stream, so further listeners can be attached to each one to handle the routed request.

If a request does not match any pattern in a *Router*, the *Router* will automatically respond to the request with a 404 Not Found response and *will not* insert the request into any of the streams it handles. That is, the request dies at the router and the appropriate response is returned to the client.

Routes may also contain variables, optional parts, wildcard matching and regular expression constraints.

A route format string that only uses constant components must be matched exactly for the router to find a match. Thus, the route 

	/users 
	
will only ever match the exact path */users*, and not */users/1* or */api/users*.

To add variables to a route, you may use the ':variable' syntax. The route 

	/users/:id 
	
will match the path */users/1*. It will read the value 1 from path as the variable id. It will also match */users/2*, */users/3*, */users/foobar* and so on - anytime there is a two-part path where the first path segment is *users*, this route will match.

When a router matches a route with path variables in it, it adds the value to a *Map*. The name of the variable is the key in the map, and the value is the path segment in the incoming request URI. The router sets the *ResourceRequest*'s *pathParameters* property to this map. (Note that "1" is a string, because all query parameters are strings.)

```

var router = new Router();
var mimicStream = router.addRoute("/mimic/:mimicValue");

mimicStream.listen((req) {
	req.statusCode = 200;
	
	// Get the mimicValue from the routed request.
	var mimicValue = req.pathParameters["mimicValue"];
	req.write("The path parameter was $mimicValue.");
	req.close();
});

HttpServer.bind(InternetAddress.ANY_IP_V4, 8080)
	.map((HttpRequest req) => new ResourceRequest(req))
	.listen(router.routeRequest);

```

A route can have multiple variables. Note that no two parameters can have the same name, because they are placed in the same map.

You may also apply constraints to variables in the route. For example, if you wanted a route to only match when a variable is a number, you can apply a regular expression to the route variable. Regular expressions that further restrict a variable are placed in parantheses next to the variable name. It is important that there are no spaces between the variable name and the regular expression parantheses. The following pattern would match only paths for which the first path segment is *users* and the second path segment is a numeric value.

```
router.addRoute("/users/:id(\d+)
```

You may also make parts of a route optional. For example, it often makes sense to structure code so that the handler for */users* and */users/23* are the same. Wrapping a part of a path segment in square brackets ([]) will make the part of the route optional. Thus, the following route:

	router.addRoute("/users/[:id]");
	
will match both */users* and */users/23*. The handler attached to the stream returned by *addRoute* can then handle whether or not the *id* was included in the path. It may do so by checking the *pathParameters* of the *ResourceRequest*:

```
var router = new Router();

// Note that :mimicValue has been made optional
var mimicStream = router.addRoute("/mimic/[:mimicValue]");

mimicStream.listen((req) {
	req.statusCode = 200;
	
	var mimicValue = req.pathParameters["mimicValue"];
	
	if (mimicValue == null) {
		req.write("You didn't say what to mimic!");
	} else {	
		req.write("$mimicValue.");
	}
	
	req.close();
});

```

Here, a request for */mimic* would return a response "You didn't say what to mimic!" and a request for */mimic/hey* would return a response body of "hey".

The opening square bracket must appear after a path delimeter (/). You may also include multiple optional path components, however, they must be nested:

	router.addRoute("/mimic/[:mimicValue/[:exclaim]])
		.listen((req) {
			req.statusCode = 200;
	
			var mimicValue = req.pathParameters["mimicValue"];
			
			if (mimicValue == null) {
				req.write("You didn't say what to mimic!");
			} else {	
				req.write("$mimicValue");
			}
			
			// If we also have exclaim...
			var exclaim = req.pathParameters["exclaim"];
			if(exclaim != null) {
				req.write(exclaim);	
			}
			
			req.close();
		});
	
Finally, it sometimes makes sense to allow for wild card matching - that is, match the rest of the path no matter what. This is often the case when mapping a virtual path to a file system path. The remaining path will be exposed in the *pathParameters* of the outgoing *ResourceRequest* under the key *ResourcePattern.remainingPath*.

	router.addRoute("/file/*")
		.listen((req) {
			req.statusCode = 200;
	
			var filePath = req.pathParameters[ResourcePattern.remainingPath];
			
			req.write("Remaining path is $filePath");
			
			req.close();
		});
