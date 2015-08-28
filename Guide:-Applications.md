#Creating an Application

*Application*s encapsulate a web server application. They can be configured, started and stopped. They can split up requests across multiple isolates. Applications are defined by their *configuration* and their *pipelineType*.

The *configuration* property determines things like which port it listens on, the IP address, whether or not to use https, etc. The *pipelineType* implements the application-specific logic for handling a request. Once started, neither the *configuration* or *pipelineType* should be changed and both must be set prior to starting the application.

```
main() async {
	var app = new Application();
	app.configuration.port = 8080;
	app.pipelineType = TestPipeline;
	await app.start();
}

// Application now responding to requests on port 8080
// as dictated by TestPipeline.
```

Once started, an *Application* will create a *Stream* of *ResourceRequest*s that represent each incoming HTTP request and then invoke its pipeline's *attachTo* method with the stream. Therefore, an implementation of *ApplicationPipeline* must implement *attachTo* to listen to this stream to process and respond to HTTP requests. 

```
// A pipeline that returns 200 OK to every requestor.
class SimplePipeline implements ApplicationPipeline {
  void attachTo(Stream<ResourceRequest> reqStream) {
  	reqStream.listen((ResourceRequest req) {
  		req.response.statusCode = 200;
  		req.response.write("OK");
  		req.response.close();
  	});
  }
}
```

Most pipelines will utilize classes like *HttpController* and *Router* to fill this pipeline. 

```
class AlmostSimplePipeline implements ApplicationPipeline {
  Router router = new Router();

  void attachTo(Stream<ResourceRequest> reqStream) {
  
  	router.addRoute("/users/[:id]").listen((userReq) {
		... handle userReq ...  	
  	});

   reqStream.listen(router.routeRequest);
  }
}
```

Pipelines are instantiated when the application is started and have the same lifespan as the application itself. Therefore, it is likely that pipelines will have instance properties like the *Router* in the previous example. A pipeline may also hang onto a database adapter to provide each incoming request.

```
class TPipeline implements ApplicationPipeline {
  Router router = new Router();
  DatabaseAdapter adapter = new DatabaseAdapter("sql://myserver:5432/db");

  void attachTo(Stream<ResourceRequest> reqStream) {
  	router.addRoute("/users/[:id]").listen((userReq) {
		... handle userReq ...  	
  	});

	// Give each request an adapter prior to sending it into the router
	reqStream.map((req) {
		req.context["adapter"] = adapter;
	})
	.listen(router.listener);
  }
}
```

You may want an application to behave differently depending on some environment differences, for example, an application running in production vs. development. It would not make sense to create separate pipeline types for each environment, rather, it makes more sense to be able to pass some variables to the pipeline to be used in *attachTo*. You can set the *Application.configuration.pipelineOptions* property to be a map that the pipeline will receive in its *options* property prior to executing *attachTo*.

```
main() async {
	var app = new Application();
	app.configuration.pipelineOptions = {"databaseAddress" : "..."};
	app.pipelineType = TestPipeline;
	await app.start();	
}

class TestPipeline {
	DatabaseAdapter adapter;
	void attachTo(Stream<ResourceRequest> reqStream) {
		// options is inherited
		adapter = new DatabaseAdapter(options["databaseAddress"]);

		...
	}
}


```