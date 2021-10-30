# ctx : context

## ctx is an abbreviation of the word context.
> Javalin Documentation - Javalin 1.X Handlers
> https://javalin.io/archive/docs/v1.7.0.html#handlers

- Context Is An Object
- Context Handles HTTP-Requests
- Context contains the servlet request and response as well as getters and setters
- Context contains request object getter methods
- Context contains response object setters
- Context Getters are NOT limited to request objects
- Context Setters are limited to response objects
### Request Method List
1. ctx.request();
- Obtain the underlying HttpServletRequest
2. ctx.anyFormParamNull("k1", "k2");
- Returns True If "Any" "Form-param" Is Null
3. ctx.anyQueryParamNull("k1", "k2");
- Returns True IF "any" "query-param" is null
4. ctx.body();
- Obtains the request body as a string
5. ctx.bodyAsBytes();
- Obtains the request body as a Byte-Array
6. ctx.bodyAsClass(clazz);
- Converts The java script object notation (json) body to an object
7. ctx.formParam("key");
- Obtains the form param
8. ctx.formParams("key");
- Obtains The Form Param With Multiple Values
9. ctx.formParamMap();
- Obtains A Map of All Form Param Key/Values
10. ctx.param("key");
- Obtains The Path Parameter
- E.G. "/:id" -> param("id")
11. ctx.paramMap();
- Obtains a map of all param key/values
12. ctx.splat(0);
- 'Get Splat By nr'
- E.G. "/*" -> splat(0)
13. ctx.splats();
- Obtain An Array Of Splat Values
14. ctx.attribute("key", "value");
- Sets The Request Attribute
15. ctx.attribute("key")
- Obtains The Request Attribute
16. ctx.attributeMap();
- Obtains A Map Of All Attribute Key/Values
17. ctx.basicAuthCredentials()
- Gets The Username And Password Used In Basic Authentication
18. ctx.contentLength();
- Obtains the Length OF The Request Content
19. ctx.contentType();
- Obtains the type of request contesnt
20. ctx.cookie("key")
- Obtains The Cookie by name
21. ctx.cookieMap();
- Obtains A Map Of All Cookie Key/Values
22. ctx.header("key");
- 'Get A Header'
23. ctx.headerMap();
- Obtain A Map Of Header Key/Values
24. ctx.host();
- 'Get Request Host'
25. ctx.ip();
- 'Get Request IP'
26. ctx.isMultipart();
- checks If The Request is multipart
27. ctx.mapFormParams("k1", "K2");
- Maps Form Parameters To THeir Values
- Returns Null If Any Form Parameter IS Missing
28. ctx.mapQueryParams("k1", "k2");
- Maps QUery Parameters To Their Values
- Returns Null IF ANy QUery Parameter is missing
29. ctx.matchedPath();
- Obtain the 'matched path'
- E.G. "/path/:param"
30. ctx.next();
- Passes Request To The 'Next Handler'
31. ctx.path();
- Get Request Path
32. ctx.port();
- Get Request Port
33. ctx.protocol();
- get Request protocol
34. ctx.queryParam("key");
- Obtain query parameter
35. ctx.queryParams("key");
- Query A Parameter With Multiple Values
36. ctx.queryParamMap();
- Obtain A Map Of Query Parameter Key/Values
37. ctx.queryString();
- Obtain the request query string
38. ctx.method();
- OBtain the request method
39. ctx.scheme();
- Obtain the request scheme
40. ctx.sessionAttribute("foo", "bar");
- Set The Session Attribute From "foo" To "Bar"
41. ctx.sessionAttribute("foo");
- Obtain the session attribute "foo"
42. ctx.sessionAttributeMap();
- Obtain A Map Of All Session Attributes
43. ctx.uploadedFile("key");
- Get A File From A 'Multipart' Form
44. ctx.uploadedFiles("Key");
- Get All Files From A "Multipart" form
45. ctx.uri();
- get the request URI
46. ctx.url();
- get the request url
47. ctx.userAgent();
- Obtain the Request's user Agent

### Response Method List
1. ctx.response();
- Obtain the Underlying 'HttpServletResponse'
2. ctx.result("result");
- Set The Result String
3. ctx.result(inputStream);
- Set the Result Input Stream
4. ctx.result(future);
- 'Set Result (Future)'
5. ctx.resultString();
- Get The Response Result String
6. ctx.resultStream();
- Get THe Response's Result Stream
7. ctx.resultFuture();
- 'Get Response Result (Future)'
8. ctx.charset("charset");
- Set THe Response Character Encoding
9. ctx.header("key", "value");
- Set The Response's Header
10. ctx.html("body html");
- Set Result
- Set HTML Content Type
11. ctx.json(object);
- set The Result with 'object-as-json'
12. ctx.redirect("/location");
- Redirect To A Specific Location
13. ctx.redirect("/location", 302);
- Redirect TO A Specific Location
- Set The Status
14. ctx.status();
- Get The Response Status
15. ctx.status(404);
- Set The Response Status
16. ctx.cookie("key", "value");
- Set A Cookie With A Key/Value
17. ctx.cookie("key", "value", 0);
- 'Set Cookie With Key, Value, And Maxage'
18. ctx.cookie(cookieBuilder);
- Set Cookie Using 'cookieBuilder'
19. ctx.removeCookie("key");
- Remove Cookie By Key
20. ctx.removeCookie("/path", "key");
- Remove Cookie By Path And Key

### Additional CTX Methods
1. ctx.cookieStore(Key, value);
- Stores Any Type Of Value
2. ctx.cookieStroe(key);
- Reads Any Type Of Value
3. ctx.clearCookieStore();
- Clear The Cookie-store

## ctx is used inside of a handler in java.

> Revature Connect / Manuals / Training Notes / Week 3 / Thur JS Cont Javalin
- "Javalin uses what it calls HTTP Handlers to take in requests and return responses. There are four main types of handlers"
- "Endpoint Handlers - pertains to a particular endpoint (URI) and HTTP verb.  These will be used most often to handle requests."
- "Before Handlers - executes before every matching HTTP request."
- "After Handlers - Execute after every matching HTTP request"
- "Exception/Error Handlers - Handles errors or exceptions happening."
- "The Handler Functional Interface method we will use returns void so we will need to use the object passed into the function, the context object or ctx, in order to define the response we want sent back."
- "The context object has the request information and methods to build the information in the response."

> Javalin Documentation - Javalin 1.X Handlers
> https://javalin.io/archive/docs/v1.7.0.html#handlers
- 3 main types of handlers
1. Before-Handlers
- Matched Before Every Request
- Says "Including Static Files, If You Enable Those"
- Says They Are The Same As 'filters', 'interceptors', or 'middleware' within other libraries
- app.before("/some-path/*", ctx -> { ... }); : Runs Before All Requests To The Specified path
- app.before(ctx -> { ... }); : Is Called Before ("/*", handler)

2. Endpoint-Handlers
- Matched In Their Definition Order
- Same As 'Routes', or 'middleware' Within Other Libraries
- app.get("/", ctx -> { ctx.json(object) });
- app.post("/", ctx -> { ctx.status(201) });
- Note : Status 201 Means Successful Creation
- Can Include Path Parameters : available via Context.param()
- get("/hello/:name, ctx -> { ctx.result("Hello: " + ctx.param("name")); });
- Can Include Wildcard Parameters Called Splats : Available via Context.splat()
- get("/hello/*/and/*", ctx -> { ctx.result("hello: " + ctx.splat(0) + " and " + ctx.splat(1)); });
- Note : Splats Seem To Be The Same As The (?) Within JDBC Prepared Statements

3. After-Handlers
- Run After Every Request Unless An Exception Prevents It
- Also Known as 'filters', 'interceptors', or 'middleware' within other libraries
- app.after("/some-path/*', ctx -> { ... }); : Runs After all requests to the specified path have ran excluding static files
- app.after( ctx -> { ... }); : Runs After Every Request Excluding Static Files

- 3 Handler Parts
1. Verb : before, get, post, put, delete, after
2. Path : /, /hello-world
3. Implementation : ctx -> { ... }

## ctx is used with lambda functions.

> Revature Pro/Week 3/ Day 2/ Lambdas
- The Value Is Returned By Default
> Revatue Pro / Week 3 / Day 2 / Functional Interfaces
- Lambdas Implement Abstract Methods Within Functional Interfaces
- n -> n * 2;
- n -> n - 2;
> Revature Connect / Manuals / Training Notes / Week 3 / Thur JS Cont Javalin
- "Javalin is event driven - Each HTTP request to your server is an event, which triggers a lambda function in response"
> Revature Connect / Manuals / Training Notes / Week 3 / Thur JS Cont Javalin
- "When creating a lambda, a temporary class is created that implements the interface; then, the method defined in the interface is given the implementation proved in the lambda expression; then an object of the class is created so the method can be called."


## ctx has status codes used when interfacing with a database.

> Revature Connect / Manuals / Training Notes / Week 3 / Thur JS Cont Javalin
#### 1. 100's - Information
- 101 : Switching Protocols
#### 2. 200's - Success
- 200 : OK
- 201 : Created
- 202 : Accepted
- 204 : No Content
#### 3. 300's - Redirections
- 300 : Multiple Redirection Choices
- 301 : Page Moved Permanently
- 307 : Temporary Navigation Redirection
#### 4. 400's - Client
- 400 : Bad Request
- 401 : Un Authorized
- 403 : Forbidden
- 404 : Not Found
- 418 : Requesting To Do Something Application Not Designed For
- 420 : DDS - Too Many Requests From The Same Source
#### 5. 500's - Server 
- 500 : Internal Server Error
- 501 : Not Implemented Server Side
- 502 : Bad Gateway
- 504 : Gateway Timeout