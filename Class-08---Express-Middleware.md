Express is a framework made up essentially of middleware function calls. Middleware functions access request and response objects and the next function in the cycle, and have the ability to execute code, change the request and response objects, and the cycle, and call the next function. 
Express calls will be executed in the order they are written. The typical order of calls is to declare the req and res variables, call the route handler, and then end the call. The middleware serves basically as a middle man for server routes. 
Some of the most common middleware includes:
* body-parser: Parses the body of requests with payloads
* cookie-parser: Parses the cookie header and populates req.cookies
* express-session: Creates a session middleware