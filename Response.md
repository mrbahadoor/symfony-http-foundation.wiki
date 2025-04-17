### Response

A `Response` object holds all the information that needs to be sent back to the client from a given request. The constructor takes up to three arguments:
* The response content
* The status code
* An array of HTTP headers

```
use Symfony\Component\HttpFoundation\Response;

$response = new Response(
    'Content', //response body
    Response::HTTP_OK, //status code, default is 200
    ['content-type' => 'text/html'] // Array of HTTP headers
);
```
**Response properties**<br>
<table>
<thead>
<tr><th>Property</th><th>Type</th><th>Description</th></tr>
</thead>
<tbody>
<tr><td>$headers</td><td>ResponseHeaderBag</td><td>Manages HTTP headers</td></tr>
<tr><td>$content</td><td>string</td><td>The body of the response</td></tr>
<tr><td>$statusCode</td><td>int</td><td>The HTTP status code</td></tr>
<tr><td>$statusText</td><td>string</td><td>The associated status text ("OK", "Not Found")</td></tr>
<tr><td>$charset</td><td>string</td><td>UTF-8 by default</td></tr>
</tbody>
</table>
<br>

**ResponseHeaderBag**<br/>

ResponseHeaderBag class is responsible for managing HTTP headers within the Response object. It provides a structured way to manipulate headers, ensuring that they adhere to HTTP standards.
<br>

**Features of ResponseHeaderBag**<br>

1. **Case-Insensitive Header Management**<br>
   HTTP headers are case-insensitive, and ResponseHeaderBag ensures that they are stored and retrieved correctly.

2. **Structured Header Manipulation**<br>
   Methods like set(), get(), has(), remove(), and all() provide an easy way to manage headers.

3. **Cache Control Handling**<br>
   Provides built-in methods to work with cache headers (Cache-Control, **ETag**, etc.).

4. **Cookies Management**<br>
   It allows adding and managing cookies inside the response.

### Response methods
* `setContent()`
* `setStatusCode()`
* `setCharset()`
* `send()` - as from Symfony 6.4, `send()` takes a default `flush` argument, `send(bool $flush = true)`, allowing PHP to continue execution while the response is already sent to the client.
* `prepare()` - automatically called when using `send()` method but can be used to modify headers before sending the response
<br>

**Note**: Any type of response can be created via the `Response`class by setting the right content and headers.

### JsonResponse
Returns JSON data
* Automatically sets Content-Type: application/json
*  JSON-encodes the provided data

```
use Symfony\Component\HttpFoundation\JsonResponse;

$response = new JsonResponse(['status' => 'success', 'message' => 'Hello!']);
$response->send();

```

Using Response

```
use Symfony\Component\HttpFoundation\Response;

$response = new Response();
$response->setContent(json_encode([
    'status' => 'success', 'message' => 'Hello!'
]));
$response->headers->set('Content-Type', 'application/json');
```


### RedirectResponse
Handles redirections
* Automatically sets `Location` header
 
```
use Symfony\Component\HttpFoundation\RedirectResponse;

$response = new RedirectResponse('https://example.com');
$response->send();
```

### BinaryFileResponse
Sends Files for download
* Handles large file downloads efficiently
* Sets proper headers for file downloads
* Supports `Content-Disposition` (inline or attachment)

```
use Symfony\Component\HttpFoundation\BinaryFileResponse;

$response = new BinaryFileResponse('/path/to/file.pdf');
$response->setContentDisposition('attachment', 'document.pdf');
$response->send();
```

### StreamedResponse
Streams large file content
* Streams output without consuming too much memory
* Ideal for real-time updates or large data sets.

```
use Symfony\Component\HttpFoundation\StreamedResponse;

$response = new StreamedResponse(function () {
    for ($i = 0; $i < 10; $i++) {
        echo "Chunk $i\n";
        flush(); // Send output to the client
        sleep(1); // Simulate delay
    }
});
$response->send();
```

### StreamedJsonResponse
Introduced in Symfony 6.3. Allows to stream large JSON responses using PHP generators to keep the used resources low.


use Symfony\Component\HttpFoundation\StreamedJsonResponse;
```
// any method or function returning a PHP Generator
function loadArticles(): \Generator {
     yield ['title' => 'Article 1'];
     yield ['title' => 'Article 2'];
     yield ['title' => 'Article 3'];
};

$response = new StreamedJsonResponse(
    // JSON structure with generators in which will be streamed as a list
    [
        '_embedded' => [
            'articles' => loadArticles(),
        ],
    ],
);
```

When loading data via Doctrine, you can use the `toIterable()` method to fetch results row by row and minimize resources consumption:

```
public function __invoke(): Response
{
    return new StreamedJsonResponse(
        [
            '_embedded' => [
                'articles' => $this->loadArticles(),
            ],
        ],
    );
}

public function loadArticles(): \Generator
{
    // get the $entityManager somehow (e.g. via constructor injection)
    $entityManager = ...

    $queryBuilder = $entityManager->createQueryBuilder();
    $queryBuilder->from(Article::class, 'article');
    $queryBuilder->select('article.id')
        ->addSelect('article.title')
        ->addSelect('article.description');

    return $queryBuilder->getQuery()->toIterable();
}
```

Example: to return 100 rows and send contents to the browsers:

 ```
public function loadArticles(): \Generator
{
    // ...

    $count = 0;
    foreach ($queryBuilder->getQuery()->toIterable() as $article) {
        yield $article;

        if (0 === ++$count % 100) {
            flush();
        }
    }
}
```

**Note**: The StreamedJsonResponse support of `iterables` was introduced in Symfony 6.4.

<hr>

### Setting Cookies
```
use Symfony\Component\HttpFoundation\Cookie;

$cookie = Cookie::create('foo')
    ->withValue('bar')
    ->withExpires(strtotime('Fri, 20-May-2011 15:25:52 GMT'))
    ->withDomain('.example.com')
    ->withSecure(true);

$response->headers->setCookie($cookie);
```
<hr>

### Http Cache

`setCache()` method can be used to set the most commonly used cache information in one method call:
```
$response->setCache([
    'must_revalidate'  => false,
    'no_cache'         => false,
    'no_store'         => false,
    'no_transform'     => false,
    'public'           => true,
    'private'          => false,
    'proxy_revalidate' => false,
    'max_age'          => 600,
    's_maxage'         => 600,
    'stale_if_error'   => 86400, //Introduced in Symfony 6.1
    'stale_while_revalidate' => 60, //Introduced in Symfony 6.1
    'immutable'        => true,
    'last_modified'    => new \DateTime(),
    'etag'             => 'abcdef',
]);
```

`isNotModified()` - If the Response is not modified, it sets the status code to 304 (Not Modified) and removes the actual response content.

```
if ($response->isNotModified($request)) {
    $response->send();
}
```
<hr>

### Serving files
The header Content-Disposition can either be used to force download (Attachment) or display the file on the browser. 
<br>
When using non ASCII filenames:

```
use Symfony\Component\HttpFoundation\HeaderUtils;
use Symfony\Component\HttpFoundation\Response;

$filename = 'document-éxample.pdf'; // Non-ASCII filename
$disposition = HeaderUtils::makeDisposition(
    HeaderUtils::DISPOSITION_ATTACHMENT, 
    $filename
);

$response = new Response();
$response->headers->set('Content-Disposition', $disposition);
$response->headers->set('Content-Type', 'application/pdf');

// Send response with file content
$response->setContent(file_get_contents($filename));
$response->send();
```

The header will be:

```
Content-Disposition: attachment; filename="document-éxample.pdf"; filename*=utf-8''document-%C3%A9xample.pdf
```

<hr>

### JSONP callback

**JSONP** (JSON with Padding) is a technique used to overcome the **same-origin policy** in web browsers, allowing a webpage to make cross-domain requests. JSONP works by dynamically inserting a `<script>` tag into the page, which loads a JSON response wrapped in a function call (the "padding").

**Limitations of JSONP**:
* Only supports `GET` requests.
* Security risks (e.g., potential for cross-site scripting (XSS) attacks).
* Modern alternative: Use `CORS` (Cross-Origin Resource Sharing) instead.

Unlike standard AJAX requests, which are restricted by the **same-origin policy**, JSONP allows data retrieval from a different domain by leveraging script tag execution.

1. The client requests data using a <script> tag with a callback parameter:

```
<script src="https://example.com/api/data?callback=myFunction"></script>
```

2. The server responds with JSON data wrapped inside the specified callback function:

```
myFunction({"message": "Hello, world!"});
```

3. The browser executes the function `myFunction()`, which processes the JSON data.

**JSONP in Symfony controller**<br>
```
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\Routing\Annotation\Route;

class ApiController
{
    #[Route('/api/data', name: 'api_data')]
    public function getData(): JsonResponse
    {
        $data = [
            'message' => 'Hello, world!',
            'status' => 'success'
        ];

        $response = new JsonResponse($data);
        $response->setCallback('myFunction'); // JSONP callback function

        return $response;
    }
}
```

<hr>

### CORS
CORS(Cross-Origin Resource Sharing) allows web servers to specify which origins (domains) are permitted to access resources. This is done via HTTP headers. Unlike `JSONP`, CORS supports all HTTP methods (`GET`, `POST`, `PUT`, `DELETE`, etc.) and provides more control over security.

Why use CORS over JSONP:

* More secure (JSONP is vulnerable to XSS attacks)
* Supports all HTTP methods (JSONP is limited to GET)
* Works with modern APIs and authentication (e.g., JWT, OAuth)
<br>

**Enable CORS in Symfony**

If you are using Symfony 6+ and API requests are made through controllers, the best way is to configure CORS in your config/packages/framework.yaml file:

```
# config/packages/framework.yaml
framework:
    http_client:
        default_options:
            headers:
                'Access-Control-Allow-Origin': '*'
                'Access-Control-Allow-Methods': ['GET', 'POST', 'OPTIONS']
                'Access-Control-Allow-Headers': ['Content-Type']

```

Packages like **NelmioCorsBundle** can be used for fine-grained control over CORS<br>

```
nelmio_cors:
    defaults:
        allow_origin: ['*']
        allow_methods: ['GET', 'POST', 'PUT', 'DELETE', 'OPTIONS']
        allow_headers: ['Content-Type', 'Authorization']
        max_age: 3600
    paths:
        '^/api/': # Apply CORS to all API routes
            allow_origin: ['https://example.com'] # Restrict access to this domain
            allow_methods: ['GET', 'POST', 'OPTIONS']
            allow_headers: ['Content-Type', 'Authorization']

```

**CORS in controller:**

```
use Symfony\Component\HttpFoundation\JsonResponse;
use Symfony\Component\Routing\Annotation\Route;

class ApiController
{
    #[Route('/api/data', name: 'api_data', methods: ['GET'])]
    public function getData(): JsonResponse
    {
        $data = [
            'message' => 'Hello, world!',
            'status' => 'success'
        ];

        $response = new JsonResponse($data);
        $response->headers->set('Access-Control-Allow-Origin', '*'); // Allow all origins (for testing)

        return $response;
    }
}
```




<hr>

### Etag
An ETag (Entity Tag) is an HTTP header used for caching and conditional requests. It helps optimize web performance by reducing bandwidth usage and improving efficiency.<br>

**Why Use ETags?**

* Improves Performance – Reduces unnecessary data transfer.
* Saves Bandwidth – The server avoids resending unchanged content.
* Enhances Caching – Works alongside Cache-Control and Last-Modified headers.

Example Response header from Server:

```
HTTP/1.1 200 OK
ETag: "abc123"
Content-Type: text/html
```

Example Request header from client
```
GET /page.html HTTP/1.1
If-None-Match: "abc123"
```
<br>

**Etags in Symfony**

```
use Symfony\Component\HttpFoundation\Response;

$response = new Response('Hello, Symfony!');
$response->setETag(md5('Hello, Symfony!')); // Generate an ETag from content
$response->setPublic(); // Make the response cacheable
$response->isNotModified($request); // Check if ETag matches

$response->send(); // Will send code 304 and remove content, if above line is true
```
```
HTTP/1.1 304 Not Modified
```



