## Web Routing
[Web Routing]: #web-routing

Regent uses Web Routes to define how to respond to HTTP Requests.

1. [Registering Routes]
1.1. [Basic Routing]
1.1. [Wildcard Routing]
1.1. [Controller Routing]
1. [Route Parameters]
1.1. [Required Parameters]
1.1. [Optional Parameters]
1.1. [Parameter Constraints]

### Registering Routes
[Registering Routes]: #register-routes

Regent's Web Routes are defined in the ```/app/routes/web.js``` file. When 
Regent launches, it will load and execute the route definitions in this file. 
Once all of the routes are loaded, Regent will compile the routes and load them 
into the HTTP Router to respond to HTTP Requests.

```javascript
function loadWebRoutes(router) 
{
    // your routes are defined in here
}
```

#### Basic Routing
[Basic Routing]: #register-routes-basic

[HTTP Verbs]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods

Regent's HTTP Router provides six basic HTTP routing methods, corresponding to 
the six [HTTP Verbs] most commonly supported by RESTful APIs. The first
argument for each of these functions accepts a string, representing the URI
which the route should respond to. The second parameter accepts a function to
execute when the route is executed.

```javascript
function callback(request, response)
{
    // callback function
    response.send(200);
}

function loadWebRoutes(router)
{
    router.get(uri, callback);
    router.post(uri, callback);
    router.put(uri, callback);
    router.patch(uri, callback);
    router.delete(uri, callback);
    router.options(uri, callback);
}
```

#### Wildcard Routing
[Wildcard Routing]: #register-routes-wildcard

Regent's HTTP Router provides two wildcard routing methods, which allow a 
callback to be bound to many HTTP Verbs at a time.

```javascript
function loadWebRoutes(router)
{
    // match multiple verbs
    router.match(['get', 'post'], uri, callback);

    // match all verbs
    router.any(uri, callback);
}
```

#### Controller Routing
[Controller Routing]: #register-routes-controller

Regent's HTTP Router provides a ```resource()``` method to allow routing to an
HTTP Controller. This is a convenience function that sets some sensible default 
values and binds many routes at once.

There are two ways to bind a controller. The first is to bind a constructor
which inherits from Regent's core HttpConstructor class. The second is to bind
a string, which would load a constructor if it were passed into the helper
```requireApp()```.

```javascript
function loadWebRoutes(router)
{
    router.resource(uri, HttpController); // pass a constructor
    router.resource(uri, controllerPath); // pass a string
}
```

| Verb   | URI              | Action  | Route Name  |
|--------|------------------|---------|-------------|
| GET    | `/uri`           | index   | uri.index   |
| GET    | `/uri/create`    | create  | uri.create  |
| POST   | `/uri`           | store   | uri.store   |
| GET    | `/uri/{id}`      | show    | uri.show    |
| GET    | `/uri/{id}/edit` | edit    | uri.edit    |
| PATCH  | `/uri/{id}`      | update  | uri.update  |
| PUT    | `/uri/{id}`      | replace | uri.replace |
| DELETE | `/uri/{id}`      | destroy | uri.destroy |

### Route Parameters
[Route Parameters]: #route-parameters

It is a common practice in web-based systems to pass variables through a URI.
Regent uses some syntactical sugar in registered URI to identify and include
those parameters as variables in the callback function. When a route associated
with a given URI is executed, the variables are loaded into a [Map] instance
and passed as the third parameter to the callback function.

[Map]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map

#### Required Parameters
[Required Parameters]: #route-parameters-required

Usually, you will want a route parameter to be explicitly defined in the HTTP
Request. These variables are identified by placing `{brackets}` around a URI
segment.

```javascript
router.get('user/{id}', (request, response, { variables }) => {
    return `User ID: ${variables.get('id')}`;
});
```

#### Optional Parameters
[Optional Parameters]: #route-parameters-optional

It is also possible that you want to match on a URI segment if one is provided,
but you do not necessarily require a variable to be passed for the URI to be
valid. Optional Parameters are identified by suffixing a Route Parameter's name
with a question-mark: `{optional?}`.

```javascript
router.get('user/{userId}/{friendId?}', (request, response, { variables }) => {
    let content = `User ID: ${variables.get('userId')}`;
    if (variables.has('friendId')) {
        content += `\nFriend ID: ${variables.get('friendId')}`;
    }
    return content;
});
```

#### Parameter Constraints
[Parameter Constraints]: #route-parameters-constraints

Your application may require some constraints to be placed on URI parameters
which would either limit the range of acceptable responses, or differentiate
between otherwise identical routes. Regent supports this through use of the
```route.where()``` function.

```javascript
// Define a pattern for UUID strings
const uuid = '[0-9a-f]{8}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{4}-[0-9a-f]{12}';

// Only match "id" when it's a valid lower-case UUID
router.get('user/{id?}', (request, response, { variables }) => {
    if (!variables.has('id')) {
        return 'Show all User IDs';
    }
    return `Show User ID: ${variables.get('id')}`;
}).where({ id: uuid });
```

In the above example, the `id` parameter matches if (and only if) it is either
blank or a UUID.
