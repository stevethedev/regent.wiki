Regent's default configuration is to use [Nunjucks] to render templates, though
you can override this yourself in the [application configuration](#configuration).
When Regent boots, templates become available through both the HTTP Response
class and the Controller class.

Both methods take two parameters. The first parameter is the name of a file to
load from the "views" directory. The second parameter is a dictionary object;
the keys of which will be made available within the template as top-level 
variables. Both methods are identical

## HTTP Response Templates

To run a template in the HTTP Response class, invoke the `render()` method.
Since the HTTP Response object is also available on the HTTP Controller class
(`this.getRequest()`), this method would work in handler functions *and* HTTP
Controllers; but it would take more typing to do so in the latter.

```javascript
router.get('hello-world', (request, response) => {
    // define my template
    const templateFile  = 'my-template.njk';

    // define my context object
    const contextObject = { hello: 'hello', world: 'world' };

    // send the value off to the user
    return response.render(templateFile, contextObject);
});
```

## Controller Templates

The Regent Controller class includes a shorthand for sending templates back to
the user. Within any Controller class that derives from the Regent Controllers,
you may use the `view()` method to accomplish the same thing:

```javascript
const RegentController = requireLib('http/controllers/abstract');

class MyController extends RegentController
{
    index()
    {
        // define my template
        const templateFile = 'my-template.njk';

        // define my context object
        const contextObject = { hello: 'hello', world: 'world' };

        // send the value off to the user
        return this.view(templateFile, contextObject);
    }
}
```

## Template Syntax

In order to prevent conflicts between Nunjucks and a frontend rendering system, such as Vue or Handlebars, the default template tags have been changed.

```html
{# This is a comment and will not render #}
{% if conditional %}
    {$ variable $}{# handled by server #}
{% else %}
    {{ handlebarsVariable }}{# handled by frontend library #}
{% endif %}
```

[Nunjucks]: https://mozilla.github.io/nunjucks/
