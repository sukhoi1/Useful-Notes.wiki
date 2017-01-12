### POST/REDIRECT/GET pattern
1. Receive a POST request;
2. Redirect to browser so that GET request is made for another request.

The most frequent use of a redirect is in action methods that process HTTP POST requests. If you just return HTML following the processing of a request, **you run the risk that user will click the browser's reload button and resubmit the form a second time**, causing unexpected and undesirable results.

### References:
* Not simple to read, but official documentation (good for reference): [W3 ORG Methods Definition](https://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)
* HTTP: The Definitive Guide (Definitive Guides)
* High Performance Browser Networking: What every web developer should know about networking and web performance

<img src="https://images-na.ssl-images-amazon.com/images/I/51d8owXibnL._SX392_BO1,204,203,200_.jpg" width="100"/>
<img src="https://images-na.ssl-images-amazon.com/images/I/51-7aadGhUL._SX379_BO1,204,203,200_.jpg" width="100"/>

> [SO Source:](http://stackoverflow.com/questions/1233372/is-an-http-put-request-required-to-include-a-body) HTTP requests have a body if they have a Content-Length or Transfer-Encoding header (RFC 2616 4.3). If the request has neither, it has no body, and your server should treat it as such.

Request:

<img src="http://flylib.com/books/2/320/1/html/2/files/03fig02.gif" />

Response:

<img src="http://flylib.com/books/2/320/1/html/2/files/03fig03.gif" />

### Comparison of GET and POST requests

| | GET  | POST |
| ------------- | ------------- | ------------- |
| 1. Has body | **No** | Yes |
| 2. Effect on server | **Idempotent** (multiple requests result into same results) | - |
| 3. Data is posted | Form data is posted in **URL** | Request body |
| 4. Data Volume | **URL** length is restricted ~2048 characters| No restrictions |
| 5. Can be cached | Yes | - |
| 6. 'Back' button | Will not resubmit if cached | Resubmitted |


### Comparison of POST and PUT requests

| | PUT | POST |
| ------------- | ------------- | ------------- |
| 1. Has body | Yes | Yes |
| 2. Effect on server | Idempotent | - |


### HTTP codes
* 302 temporary redirection (MVC4 book p. 411), is more preferable over 301 => MVC: Redirect, RedirectToRoute, RedirectToAction;
* 301 permanent redirection => MVC: RedirectPermanent;
* 404 not found => MVC: HttpNotFound();
* 401 unauthorized => MVC: HttpAnauthorizedResult();
* MVC: new HttpStatusCodeResult(404, msg);