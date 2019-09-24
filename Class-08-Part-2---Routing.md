Router in Express is like a mini Express application that provides routing APIs such as .use, .get, .param, and route. To run it, you call an instance of Router like const router = express.Router(). You then apply the routes to the instance and use those routes (router.get('/test'). You're able to create multiple instances of Router for different types of routes. 

Router.use() lets us define some middleware before a request is processed. The order of this middleware is essential because the functions will execute in the order they appear. They need to happen before a route. 

We can also insert parameters into a route. We can then use .param() to create middleware for certain route parameters. 

app.route is a shortcut of express.Router(), which allows us to start applying our routes. We can also define multiple actions on a single login route. 