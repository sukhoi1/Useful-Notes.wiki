## MVC Classes
* RequestContext => IController { void Execute(RequestContext requestContext); }
* object: requestContext.HttpContext;

## Controllers
* SyncController
* AsyncController
* IController



## Using Tuple vs. Strong typization in views
* Tuple (but there is parameter count limitation for Tuple not more than 5);
* ViewModel;

## Temporary Data Properties
* ViewData/ViewBag (key-value pair/dynamic properties): available for the current request only, **if redirection occurs**, then its value becomes **null**;
* TempData values are marked for deletion when they are read and they are removed when the request has been processed (**ideal for redirection**). You can preserve a value that would otherwise be deleted by using TempData.Keep method;
* State (?);

http://stackoverflow.com/questions/12676924/what-is-the-right-time-for-viewdata-viewbag-session-tempdata
http://www.c-sharpcorner.com/blogs/difference-between-viewdata-viewbag-and-tempdata1