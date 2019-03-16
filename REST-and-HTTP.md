## HTTP

HTTP stands for Hypertext Transfer Protocol. It's a stateless, application-layer protocol for communicating between distributed systems, and is the foundation of the modern web.

HTTP allows for communication between a variety of hosts and clients, and supports a mixture of network configurations.

ExpressJS provides a simple API for doing just that. We won't cover the details of the API. Instead, we will provide links to the detailed documentation on ExpressJS guides. The methods in the API are self-explanatory in most cases. A sampling of the request-related API is below:

req.body: get the request body.

req.query: get the query fragment of the URL.

req.originalUrl

req.host: reads the Host header field.

req.accepts: reads the acceptable MIME-types on the client side.

req.get OR req.header: read any header field passed as argument.

On the way out to the client, ExpressJS provides the following response API:

res.status: set an explicit status code.

res.set: set a specific response header.

res.send: send HTML, JSON or an octet-stream.

res.sendFile: transfer a file to the client.

res.render: render an express view template.

res.redirect: redirect to a different route. Express automatically adds the default redirection code of 302.

## REST

if the website is a client at a table, then the waiter in a restaraunt is the waiter and the kitchen is the server

representational state transfer

HTTP requests are the standards for REST

treats server side objects as resources

uses only HTTP and JSON

works with most programming languages

- Get: retrieve data from a specified resource
- Post: Submit data to be processed to a specified resource
- Put: update a specified resource
- Delete: delete a specified resource



