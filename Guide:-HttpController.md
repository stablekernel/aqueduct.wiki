#Using HttpController

An *HttpController* maps *ResourceRequest*s to Dart methods much like an ORM maps database rows to Dart model objects. *HttpController*s must be subclassed. The methods that the controller maps requests to are called *handler methods*. Subclasses implement handler methods that are used to process and respond to requests. 

Each handler method is associated with an HTTP method, like GET, POST, etc. To associate an *HttpController* method with an HTTP method, the method must have an *HttpMethod* metadata instance. 

```
class ExampleController extends HttpController {

	@HttpMethod("get")
	Future<Response> getOK() async {
		return Response.ok("Hello");
	}
}
```	

In this example, the method *getOK* is associated with the GET HTTP method by use of the *HttpMethod* metadata. The argument in the metadata is the case-insensitive HTTP method to be associated with the controller's instance method. There are pre-defined constant variables for the common HTTP methods (**httpGet**, **httpPost**, **httpDelete**, **httpPut**, **httpPatch**), so the previous method could be written as:

```
@httpGet
Future<Response> getOK() async {
	return Response.ok("Hello");
}
```

All handler methods must return a *Response* as a *Future*. Handler methods may be named whatever you like; this example uses the word 'get' in the method name, but that has no impact on when this method is called.

To use an *HttpController* subclass, it must be instantiated, have its *resourceRequest* property set, and have its *process* method invoked. *HttpController* instances must NOT be reused for multiple requests.

```
HttpServer.bind(InternetAddress.ANY_IP_V4, 8080)
	.map((req) => new ResourceRequest(req))
	.listen((resReq) {
		var controller = new ExampleController();
			..resourceRequest = resReq;

		controller.process();
	});
```

Typically, a *HttpController* is used in conjunction with a *Router*. The router splits incoming requests into the different types of resources being requested by inspecting the path of the request. An *HttpController* is handles all of the different requests for a particular resource. 

```
var router = new Router();
var userStream = router.addRoute("/users/[:id]");

userStream.listen((req) {
   var controller = new UserController()
     ..resourceRequest = req;
   controller.process();
});
```

Once a controller has its *process* method invoked, it will find the appropriate method in its implementation for its *resourceRequest* to execute. The appropriate method is determined by matching the request's HTTP method to the *HttpMethod* metadata of the controller's methods. 

The controller is also aware of a request's *pathParameters* property. Consider the following controller:

```
class UsersController extends HttpController {
	@httpGet
	Future<Response> getAllUsers() async {
		return new Response.ok(db.getUsers());
	}
	
	@httpGet
	Future<Response> getSingleUser(int id) async {
		var user = db.getUser(id);
		if(user == null) {
			return new Response.notFound();
		}
		
		return new Response.ok(user);
	}
}
```

This controller has two handler methods that handle HTTP GETs, but they have a different signature - *getAllUsers* takes no parameters and *getSingleUser* takes an *int* parameter named 'id'. A controller will inspect the incoming *ResourceRequest*'s *pathParameters* property to determine which method is called:

- If the incoming *ResourceRequest* has no key-value pairs in its *pathParameters*, *getAllUsers* is called.
- If the incoming *ResourceRequest* has a single key-value pair whose key is explicitly 'id', *getSingleUser* is called and the value for that key-value pair is passed as *id*.
- If the incoming *ResourceRequest* has anything else, the controller responds with a 404 Not Found.

The type of the parameters passed to handler methods matters. The *pathParameters* property of a *ResourceRequest* is always a *Map<String, String>*. Therefore, the parameters passed to a handler method default to being a *String*. However, types that implement a *parse* method (like *int*, *DateTime*, *double*) may also be used. The base implementation of *HttpController* will automatically convert the path parameters into the handler method parameter type. However, if a type cannot be parsed the controller will respond with a 400 response; if the type of the parameter does not implement a *parse* method, the controller will respond with a 500 response.

**Note that the name of the parameter must exactly match the name of the path parameter.**

A handler method may also have the query string parsed into method parameters by declaring optional arguments.

```
@httpGet
Future<Response> getAllUsers({String firstName: null}) async {
	if(firstName != null) {
		return new Response.ok(db.getUsersByName(firstName));
	}
	
	return new Response.ok(db.getUsers());
}
```

Query parameters do not impact how a request is mapped to a handler method. The method *getAllUsers* will match any GET request with no *pathParameters*; if it happens to have a *firstName* key in the query string, that value will be available in the *firstName* argument. If it does not, *firstName* will be null. Optional query parameters will also be converted into the appropriate type in the same way path parameters are. This is simply a convenience: users of *HttpController* can get query parameters from the underlying *HttpRequest* of the *ResourceRequest*.

An *HttpController* has a few implicit variables. First, every *HttpController* has a property *resourceRequest* - this is the request instance it is processing. Additionally, every controller instance has a *requestBody* property that contains a parsed HTTP request body, if one was submitted.

Request bodies are parsed according to the controller's *acceptedContentType* property. By default, this property contains ContentType.JSON. When a handler method is called, the *requestBody* has already been parsed according to the matching *acceptedContentType* - thus, if a request has a JSON object request body, the *requestBody* property will be a *Map* of that data.

If a request is made with a content type that is not accepted, the controller will respond with an Unsupported Media response.

Controllers will also automatically encode response bodies according to their *responseBodyEncoder*. By default, this encoder will encode Dart objects into JSON. Additionally, a controller has a *responseContentType* which defaults to "application/json; charset=utf-8". Therefore, the responses returned from handler methods should have Dart object bodies and let the controller encode them to the appropriate type.

```
@httpPost
Future<Response> createUser() async {
	// Request body is JSON like so: {"name" : "Joe"}
	var username = requestBody["name"];
	
	// Returns a Dart object of type User
	User newUser = db.createUserWithName(username);
	
	// Generates a JSON response of {"id" : 1, "name" : "Joe"}
	return new Response.ok(newUser);
}
```

Handler methods are meant to be written declaratively, where possible errors generate exceptions that the controller knows how to turn into the appropriate responses. For this purpose, every controller has an *exceptionHandler* property. By default, any exception thrown in a handler method is caught and causes a 500 response to be returned. This behavior can be improved by setting the *exceptionHandler* property of a controller.

An exception handler is a closure that takes the following form:

	void handle(ResourceRequest offendingRequest, dynamic exceptionOrError, StackTrace stacktrace);
	
As an example, a database library might throw an exception if a connection to the database can't be established. A controller that will interact with that database library should use an exception handler that catches this exception and throws a 503:
```
UsersController() {
	exceptionHandler = (req, exception, trace) {
		if(exception is TimeoutException) {
			return new Response(503, null, null);
		}
		
		return new Response.serverError();
	};
}
```

This pattern avoids needless check code in every handler. Thus, instead of the following code in a handler method:

```
@httpGet
Future<Response> getAll() async {
	var conn = null;
	try {
		conn = await pool.getConnection();
	} on TimeoutException {
		return new Response(503, null, null);
	}
	
	var things = conn.getThings();
	
	return new Response.ok(things);
}
```

The code can be more succint and declarative:
```
@httpGet
Future<Response> getAll() async {
	var things = await pool.getConnection().getThings();
	
	return new Response.ok(things);
}
```
