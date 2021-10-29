# ctx : context

## ctx is an abbreviation of the word context.

## ctx is used inside of a handler in java.

> Revature Connect / Manuals / Training Notes / Week 3 / Thur JS Cont Javalin
- "Javalin uses what it calls HTTP Handlers to take in requests and return responses. There are four main types of handlers"
- "Endpoint Handlers - pertains to a particular endpoint (URI) and HTTP verb.  These will be used most often to handle requests."
- "Before Handlers - executes before every matching HTTP request."
- "After Handlers - Execute after every matching HTTP request"
- "Exception/Error Handlers - Handles errors or exceptions happening."
- "The Handler Functional Interface method we will use returns void so we will need to use the object passed into the function, the context object or ctx, in order to define the response we want sent back."
- "The context object has the request information and methods to build the information in the response."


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