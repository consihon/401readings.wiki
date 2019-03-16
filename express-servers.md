
# Express 4 

## Express Router

What is the Express Router? It is a mini express application without all the bells and whistles of an express application, just the routing stuff.

we can use router.use to define middleware

middleware routes will appear in the order that they appear

Use express.Router() multiple times to define groups of routes

Apply the express.Router() to a section of our site using app.use()

Use route middleware to process requests

Use route middleware to validate parameters using .param()

Use app.route() as a shortcut to the Router to define multiple requests on a route

## Middleware

Middleware functions are functions that have access to the request object (req), the response object (res), and the next middleware function in the application’s request-response cycle. These functions are used to modify req and res objects for tasks like parsing request bodies, adding response headers, etc.


