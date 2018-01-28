## Introduction

Regent makes it easy to protect your application from [Cross-Site Request Forgery] (CSRF) attacks. A Cross-Site Request Forgery is a type of malicious attack that causes an unsuspecting end-user to execute unwanted actions using their authentication credentials. If the user has normal permissions, a CSRF attack could cause them to change their personal information, delete their account, or other destructive actions. If the user has administrative permissions, a CSRF attack could damage the entire application.

Regent automatically generates a CSRF token for each active user session managed by the application. This token is used to verify that actions sent to the server are originating from the correct user. If HTTP actions imply a change to the server &mdash; POST, PATCH, PUT, DELETE, etc. &mdash; it will be automatically checked by the CSRF Middleware, and rejected if the request does not include the correct token.

### X-XSRF-TOKEN Cookie

Regent will check the X-XSRF-TOKEN Cookie first. If this token exists but does not match the expected value, then the request will fail.

### X-CSRF-TOKEN Header

If there is no CSRF Token in the Cookie, then the Header will be checked. If the header does not match the expected value, then the request will fail.

### HTML Forms

If there is no CSRF Token in the header, then the HTTP POST parameters will be checked. If the POST parameters do not match the expected value, then the request will fail. Since HTTP POST, PUT, DELETE, and PATCH will all be checked, you should include the CSRF field on all HTML forms within your application:

```django
<form method="POST" action="/me">
    <!-- These two lines have the same result -->
    <input type="hidden" name="csrf-token" value="{$ csrf_token() $}" />
    {$ csrf_field() $}
</form>
```

### JavaScript &amp; AJAX

Since JavaScript is constrained by the [Same-Origin Policy], you can also put the CSRF Token in a ```<meta>``` tag, and attach the token to AJAX requests.

```django
<head>
    <!-- These two lines have the same result -->
    <meta name="csrf-token" content="{$ csrf_token() $}">
    {$ csrf_meta() $}
</head>
```

```javascript
var tokenMeta = document.querySelectorAll('meta[csrf-token]');
var csrfToken = tokenMeta.getAttribute('content');
```

## Middleware Configuration

The CSRF Middleware can have HTTP Methods enabled or disabled from protection by using the ```CsrfMiddleware::setProtected``` method:

``` javascript
class MyCsrfMiddleware extends CsrfMiddleware {
    initialize() {
        // Require CSRF Token to view a resource
        this.setProtected('GET');
        // Disable CSRF Tokens when creating resources.
        this.setProtected('POST', false);
    }
}
```

[Cross-Site Request Forgery]: https://www.owasp.org/index.php/Cross-Site_Request_Forgery_(CSRF)
[Same-Origin Policy]: https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy