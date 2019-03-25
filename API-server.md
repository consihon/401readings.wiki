# API Server

## Router.param()

- Param callback functions are local to the router on which they are defined. They are not inherited by mounted apps or routers. Hence, param callbacks defined on router will be triggered only by route parameters defined on router routes.

- A param callback will be called only once in a request-response cycle, even if the parameter is matched in multiple routes, as shown in the following examples.

## Mongoose Middleware

- mongoose middleware is determined by the schema.pre(action) syntax

- calling next will not stop the next lines of code in a middleware function from completing

- can be used for complex validation, removing dependant docs, and asynchronous tasks that are triggered by certain actions

## post middleware

- executed after hooked tasks

- The save() function triggers validate() hooks, because mongoose has a built-in pre('save') hook that calls validate(). This means that all pre('validate') and post('validate') hooks get called before any pre('save') hooks.


