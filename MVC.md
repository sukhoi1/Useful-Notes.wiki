## MVC Classes
* RequestContext => IController { void Execute(RequestContext requestContext); }
* object: requestContext.HttpContext;

## Controllers
* IController;
* Controller;
* "Sessionless" controller => [SessionState(SessionStateBehaviour.Disabled)];
* AsyncController;

## Helper, Reusing Partial View
* using System.Web.Mvc.Html;

       `public static MvcHtmlString AlphaHelper(this HtmlHelper helper)
        {
            return helper.Partial("~/Views/Demo/Alpha.cshtml", new { Alpha = "Alpha", Delta = "Delta" });
        }`

http://stackoverflow.com/questions/2086365/asp-net-mvc-using-render-partial-from-within-an-html-helper

## Using Tuple vs. Strong typization in views
* Tuple (but there is parameter count limitation for Tuple not more than 5);
* ViewModel;

## Temporary Data Properties
* ViewData/ViewBag (key-value pair/dynamic properties): available for the current request only, **if redirection occurs**, then its value becomes **null**;
* TempData values are marked for deletion when they are read and they are removed when the request has been processed (**ideal for redirection**). You can preserve a value that would otherwise be deleted by using TempData.Keep method;
* Session State must be managed so that they expire appropriately; Session data consumes **server memory** or **some in some other location (db storage)** and needing to synchronize the data across multiple servers (which makes your application harder to run on an application farm).
* Application State;

http://stackoverflow.com/questions/12676924/what-is-the-right-time-for-viewdata-viewbag-session-tempdata
http://www.c-sharpcorner.com/blogs/difference-between-viewdata-viewbag-and-tempdata1

### MVC pipeline
* A Controller is created for every request by DefaultControllerFactory (create an empty constructor for a controller and put a break point in the constructor. It got hit every time there was a new request).
* Understanding of the bright-color elements is enough.
![](https://s-media-cache-ak0.pinimg.com/originals/d9/ab/a8/d9aba804c78525eee0fd0a86be3d20b1.jpg)

### Authentication Providers
* Windows Authentication Provider
* Forms Authentication Provider

https://msdn.microsoft.com/en-us/library/eeyk640h.aspx