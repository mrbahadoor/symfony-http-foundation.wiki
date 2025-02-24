### Symfony HttpFoundation Component
* The HttpFoundation component replaces PHP’s native global variables with an object-oriented layer for handling HTTP requests and responses.
* It provides tools for managing **requests, responses, sessions, cookies, file uploads, and headers**.

Under the hood, HttpFoundation replaces the use of PHP's superglobals ($_GET, $_POST, $_SERVER, $_FILES, etc.) with an object-oriented approach.<br>
When Symfony initializes a Request object, it does this:
```
$request = Request::createFromGlobals();
```
Internally, this maps:
```
$_GET → $request->query
$_POST → $request->request
$_SERVER → $request->server
$_FILES → $request->files
$_COOKIE → $request->cookies
```
