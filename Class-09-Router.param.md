Using router.params allows us to add callback functions to the route parameters. The callback function takes in req, res, and next parameters. It will only be called once during a request/response cycle, even if the parameter matches multiple routes. 

We can change the behavior of the router.param by passing in a function that takes a URL parameter and any other parameter, which is what will determine the behavior of what happens when a URL parameter is captured. 

Unlike app.param, router.param cannot accept an array of parameters. 