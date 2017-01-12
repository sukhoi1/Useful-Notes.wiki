### POST/REDIRECT/GET pattern
1. Receive a POST request;
2. Redirect to browser so that GET request is made for another request.

The most frequent use of a redirect is in action methods that process HTTP POST requests. If you just return HTML following the processing of a request, you run the risk that user will click the browser's reload button and resubmit the form a second time, causing unexpected and undesirable results.

### Comparison of GET and POST requests

| | GET  | POST |
| ------------- | ------------- | ------------- |
| Request parts | - | Has body |
| Data is posted | URL | Request body |
| Can be cached | Yes | - |
| Data Volume | Since form data is in the URL and URL length is restricted ~2048 characters| No restrictions |


### HTTP codes
* 302 temporary redirection (MVC4 book p. 411), is more preferable over 301 => MVC: Redirect, RedirectToRoute, RedirectToAction;
* 301 permanent redirection => MVC: RedirectPermanent;
* 404 not found => MVC: HttpNotFound();
* 401 unauthorized => MVC: HttpAnauthorizedResult();
* MVC: new HttpStatusCodeResult(404, msg);