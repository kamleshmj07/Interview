# ASP.NET Web Forms, MVC & Web API

See also: [Design_Patterns.md](../OOP%20&%20Design/Design_Patterns.md) (MVC as a pattern), [WCF.md](WCF.md).
Reference book: [MVC_by_Shivprasad_Koirala.pdf](MVC_by_Shivprasad_Koirala.pdf)

---

## 1. ASP.NET Web Forms

### Q: The HTTP request/response cycle
- When a browser is launched, an HTTP request is made to access a resource (typically a web page) on a remote server.
- HTTP is a text-based protocol built on a request/response paradigm.
- For example, navigating to http://www.facebook.com: the browser uses **DNS** to convert the URL into an IP address, opens a socket connection (typically port 80 for non-secure) and sends the HTTP request to the site.

### Q: What is the Page Life Cycle and its methods?
*Asked at: Deloitte; ASP.NET request life cycle asked at: Visible Alpha*
Basically a two-step process:
1. **ASP.NET application environment creation** – four main objects: AppManager/AppDomain, Request, Response, Context.
2. **Processing of the request** – Handlers, Modules, Page methods.
   - Both handlers and modules inject pre-processing logic such as authentication and authorisation.
   - **Handler**: injected based on file extension.
   - **Module**: injected based on request events (Begin, Authorize, Authenticate, …).

Order: **E**nvironment → **M**odule → **H**andler → **P**age

Page events mnemonic **SILVERU**: Start, Init, Load, Validation, Events, Render, Unload.

### Q: What is a Postback?
- A request sent from the client to the server from the same page the user is already working with.

### Q: What are the types of validation controls in ASP.NET?
- `RequiredFieldValidator` – validates compulsory input.
- `RegularExpressionValidator` – validates input against a regular expression.
- `RangeValidator` – validates that input falls within a range.
- `CompareValidator` – compares input with another control's value or a fixed value.
- `CustomValidator` – custom validation logic.
- `ValidationSummary` – displays all errors on the page together.

### Q: What is state management?
*Asked at: Deloitte*
HTTP is stateless (state of a page, control, object, etc. is not kept).
1. **Client-side**: View State, Hidden Fields, Cookies, Query String.
2. **Server-side**: Application State, Session State, Cache.

### Q: What are the session state modes in ASP.NET?
- **In-Proc** (default): stored in memory on the same web server as the application.
- **StateServer**: stored in a separate process. Accessible from multiple servers in a web farm, and survives application restarts.
- **SQLServer**: stored in a SQL Server database. Same advantages as StateServer.
- **Custom**: your own storage provider.
- **Off**: disables session storage.

### Q: GridView events
| Event | Description |
|---|---|
| `RowDataBound` | Occurs when a data row is bound to data. |
| `RowCommand` | |
| `RowEditing` | |
| `RowDeleting` | |
| `RowDeleted` | |

### Q: Repeater events
| Event | Description |
|---|---|
| `ItemDataBound` | After an item is data-bound but before it is rendered. |
| `ItemCreated` | |
| `ItemCommand` | |

### Q: Which ASP.NET version did you use in your last project?
- 4.0

---

## 2. ASP.NET MVC Basics

### Q: What is MVC?
- An architectural pattern separating three concerns:
  1. **Model** – classes
  2. **View** – look and feel
  3. **Controller** – handles the request
- `MVC 6` → ASP.NET vNext.

### Q: MVC request life cycle
Mnemonic **FFRCER** — "Fight For Respect Can Evoke Revolution":
1. **F**ill the route table with the route collection in `global.asax`.
2. **F**etch the route from the `RouteData` object.
3. `RouteData` is used to create the `RequestContext`.
4. The request object is sent to an `MvcHandler` instance, which creates the **C**ontroller instance.
5. `ControllerActionInvoker` determines which action to **E**xecute and executes it.
6. The action method creates a **R**esult: view result, file result, JSON result, etc.

### Q: What is routing?
*Managing routes asked at: Crimson Interactive*
- Defines a URL structure and maps it to controllers.
- `routes.MapRoute()` maps routes in the `RouteConfig` class, which is registered in `global.asax`.
- https://goo.gl/TEU38s

### Q: What is attribute-based routing?
- Apply `[Route("Users/about")]` over action methods.

### Q: What are HTML helpers?
- Render HTML controls in the view. Many overloads exist.
  ```aspx
  <%= Html.TextBox("LastName") %>
  <%= Html.CheckBox("Married") %>
  <%= Html.TextBoxFor(m => m.CustomerCode) %>   <%-- strongly typed --%>
  ```
- Others: `Html.Display`, `Html.DisplayFor`, `Html.DropDownList`, `Html.ActionLink`.

### Q: How do you navigate from one view to another with a hyperlink?
```aspx
<%= Html.ActionLink("Home", "Gotohome") %>
```

### Q: What are partial views?
*Asked at: Rave Technologies*
- A reusable view (like a user control).
  ```aspx
  <% Html.RenderPartial("MyView"); %>
  ```

### Q: What are Areas?
- Group functionality into independent modules, e.g. "Invoicing" and "Accounting", to keep the project organised.
- Add one by right-clicking the MVC solution → Add → Area.
- Every area has its own Models, Views and Controllers.
- Every area must be registered individually.

### Q: What is Razor?
- A lightweight view engine introduced in MVC 3. Before that the only view type was ASPX.

### Q: Why Razor when we already had ASPX?
- Razor is clean and lightweight, and its syntax is simpler than ASPX.

### Q: What is a Layout?
- The MVC equivalent of a master page.
- Applying a layout to Razor views: http://www.tutorialsteacher.com/mvc/layout-view-in-asp.net-mvc

### Q: What is scaffolding?
- The MVC template auto-generates CRUD code: controller, views and table structure.
- https://www.c-sharpcorner.com/UploadFile/26b237/scaffolding-in-mvc5/

### Q: `[HttpGet]` and `[HttpPost]`
- Attributes restricting an action to GET or POST requests.

---

## 3. Action Results

### Q: What are the different types of results in MVC?
1. `ViewResult` – renders a view to the response stream.
2. `PartialViewResult` – renders a partial view.
3. `EmptyResult` – empty response.
4. `RedirectResult` – HTTP redirect to a URL.
5. `RedirectToRouteResult` – HTTP redirect to a URL determined by the routing engine.
6. `JsonResult` – serialises an object to JSON.
7. `JavaScriptResult` – returns JavaScript to run on the client.
8. `ContentResult` – writes content without a view.
9. `FileContentResult` – returns a file.
10. `FileStreamResult` – returns a file from a `Stream`.
11. `FilePathResult` – returns a file.

### Q: `ActionResult` vs `ViewResult`
- `ActionResult` is an abstract class; `ViewResult` derives from it.
- Returning `ActionResult` lets the controller use polymorphism to return different result types.

---

## 4. State Between Requests

### Q: How can we maintain session in MVC?
*TempData vs Session and ViewData vs ViewBag asked at: Crimson Interactive*
1. **TempData** – keeps data when moving from one controller/action to another, i.e. across redirects. Uses session variables internally.
2. **ViewData** – passes data from controller to view.
3. **ViewBag** – a dynamic wrapper around ViewData; no type casting needed. Uses `dynamic` internally.
4. **Session variables** – keep data from any entity to any entity.
5. **Hidden fields and HTML controls** – send data from UI to controller only, via POST or GET.

### Q: What is the life of TempData?
- Available for the current request. In the next request it is available only if it has not been read.
- Once read, it is gone in the subsequent request unless kept:
  ```csharp
  @TempData["MyData"];
  TempData.Keep("MyData");
  string str = TempData.Peek("Td").ToString();   // read without marking for deletion
  ```

---

## 5. Model Binding & Validation

### Q: What are Model Binders?
*Asked at: Rave Technologies*
- A model binder maps HTTP request data to the model. Useful when HTML control names differ from class property names.
```html
<form id="frm1" method="post" action="/Customer/SubmitCustomer">
    Customer code: <input name="CCode" type="text" />
    Customer name: <input name="CName" type="text" />
    <input type="submit" />
</form>
```
```csharp
public class Customer
{
    public string CustomerCode { get; set; }
    public string CustomerName { get; set; }
}

public class CustomerBinder : IModelBinder
{
    public object BindModel(ControllerContext controllerContext, ModelBindingContext bindingContext)
    {
        HttpRequestBase request = controllerContext.HttpContext.Request;
        string strCustomerCode = request.Form.Get("CCode");
        string strCustomerName = request.Form.Get("CName");

        return new Customer
        {
            CustomerCode = strCustomerCode,
            CustomerName = strCustomerName
        };
    }
}

public ActionResult SubmitCustomer([ModelBinder(typeof(CustomerBinder))] Customer obj)
{
    return View("DisplayCustomer");
}
```

### Q: How do we do validation in MVC?
- With **data annotations**:
  ```csharp
  [Required(ErrorMessage = "Customer code is required")]
  [StringLength(160)]
  [RegularExpression(@"[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,4}")]
  [Range(10, 25)]
  [Compare("Password")]
  ```
  ```aspx
  <%= Html.TextBoxFor(m => m.CustomerCode) %>
  <%= Html.ValidationMessageFor(m => m.CustomerCode) %>
  ```
- In the controller, check `ModelState.IsValid` and act accordingly.
- Get a particular error through the `Errors` collection.

### Q: Can we display all errors in one go?
```aspx
<%= Html.ValidationSummary() %>
```

### Q: How do we enable data annotation validation on the client side?
1. Reference the jQuery files:
   ```html
   <script src="<%= Url.Content("~/Scripts/jquery-1.5.1.js") %>" type="text/javascript"></script>
   <script src="<%= Url.Content("~/Scripts/jquery.validate.js") %>" type="text/javascript"></script>
   <script src="<%= Url.Content("~/Scripts/jquery.validate.unobtrusive.js") %>" type="text/javascript"></script>
   ```
2. Call `EnableClientValidation`:
   ```aspx
   <% Html.EnableClientValidation(); %>
   ```

---

## 6. Filters

### Q: What are filters in MVC?
*Action filters and action attributes asked at: Rave Technologies*
- Implement behaviour before or after action execution. Types:
  1. Action filters
  2. Authorization filters
  3. Result filters
  4. Exception filters

### Q: What are Action Filters?
- Logic executed before or after a controller action.
- **OutputCache** – caches the action's output for a duration.
  ```csharp
  [OutputCache(Duration = 3600, VaryByParam = "none", Location = OutputCacheLocation.Client, NoStore = true)]
  ```
  - `NoStore` tells proxies and browsers not to store a permanent copy.
  - https://www.c-sharpcorner.com/article/outputcache-action-filter-in-asp-net-mvc/
- **HandleError** – on an exception, redirects to a custom error page.
  ```csharp
  [HandleError(View = "Error", ExceptionType = typeof(DivideByZeroException), Order = 1, Master = "")]
  ```
  - `Master` sets the master view used to display the exception.
- **Authorize** – restricts access to authorised users.
  ```csharp
  [Authorize(Users = "user@example.com")]
  ```

---

## 7. Authentication & Authorization

### Q: How do you do authentication and authorization in MVC?
Use Windows or Forms authentication.

**1. Windows authentication**
```xml
<authentication mode="Windows"/>
<authorization>
    <deny users="?"/>
</authorization>
```
```csharp
[Authorize(Users = @"WIN-3LI600MWLQN\Administrator")]
public class StartController : Controller
{
    [Authorize(Users = @"WIN-3LI600MWLQN\Administrator")]
    public ActionResult Index()
    {
        return View("MyView");
    }
}
```

**2. Forms authentication**
```xml
<authentication mode="Forms">
    <forms loginUrl="~/Home/Login" timeout="2880"/>
</authentication>
```
```csharp
// Set the cookie value
public ActionResult Login()
{
    if ((Request.Form["txtUserName"] == "Shiv") && (Request.Form["txtPassword"] == "Shiv@123"))
    {
        FormsAuthentication.SetAuthCookie("Shiv", true);
        return View("About");
    }
    else
    {
        return View("Index");
    }
}

// All other actions are marked [Authorize]; unauthorised calls redirect to the Login controller.
[Authorize]
public ActionResult Default() { return View(); }

[Authorize]
public ActionResult About() { return View(); }
```

---

## 8. AJAX

### Q: How do you implement AJAX in MVC? What events can be tracked?
- https://www.c-sharpcorner.com/blogs/using-ajax-in-asp-net-mvc
- https://www.codeproject.com/Tips/886473/Implementing-AJAX-in-ASP-NET-MVC

---

## 9. Web API & REST

### Q: What is Web API?
- Technology to expose data over HTTP following REST (REpresentational State Transfer) principles.

---

### Q: What is REST? What are the HTTP verbs?
*Asked at: Crimson Interactive; RESTful APIs asked at: Rave Technologies*
- **REST** is an architectural style for networked APIs:
  - Resources identified by URLs (`/api/orders/42`).
  - Stateless requests.
  - Standard HTTP verbs.
  - Representations such as JSON/XML.
  - Cacheable responses and a uniform interface.

| Verb | Use | Idempotent |
|---|---|---|
| GET | Read | Yes |
| POST | Create | No |
| PUT | Replace / full update | Yes |
| PATCH | Partial update | No (usually) |
| DELETE | Delete | Yes |

- Status codes: 200 OK, 201 Created, 204 No Content, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 500 Server Error.

### Q: SOA vs REST
- **SOA** is a broad architecture of reusable business services, typically SOAP/WSDL with WS-* standards (security, transactions) — e.g. WCF. Heavier, contract-first, can use many transports.
- **REST** is a lightweight style over HTTP using resources and verbs, usually JSON. Simpler, cacheable, browser/mobile friendly.
- REST can be one way to implement SOA.

---

## 10. More Web Forms Questions

### Q: What is ViewState? Can a ViewState value be changed during the page cycle? If yes, before which event?
*Asked at: Deloitte*
- ViewState keeps page/control values across postbacks in a base64-encoded hidden field, `__VIEWSTATE`.
- Yes, it can be changed. Changes must be made **before the `SaveStateComplete` event**: ViewState is saved just after `PreRenderComplete`, so `PreRender`/`PreRenderComplete` is the last safe place. Later changes are not persisted.
- It is loaded after `Init` (`LoadViewState`), so it's available from `InitComplete`/`Load` onward.

### Q: Session vs static class for keeping state
*Asked at: Deloitte*
- **Session** is **per user**: isolated for each browser session, expires on timeout, and can be stored out-of-process (StateServer/SQL) for web farms.
- **Static** members are **shared by all users** in the app domain, live until the app restarts, aren't thread-safe by default, and aren't shared across servers.
- Never keep user-specific data in a static field — one user would see another user's data.

### Q: Scenario: a shopping cart website spanning multiple pages
*Asked at: Deloitte*
- Keep the cart in **Session** (small, per user) or persist it in a **database** keyed by user ID / a cart ID cookie, so it survives logins and server restarts.
- Use a cookie (with an ID only, not the data) for anonymous users.
- Use a web farm-safe session mode (SQLServer/StateServer/Redis).
- On checkout, validate prices and stock on the server, then clear the cart.

### Q: Cache vs cookie

| Cache | Cookie |
|---|---|
| Server-side memory | Client-side, stored in the browser |
| Shared by all users (application-wide) | Per user; sent with every request |
| Large data, frequently read | Small (~4 KB), e.g. preferences, auth token |
| Has expiry/dependency policies | Has an expiry date; user can delete/tamper with it |

### Q: How could someone edit data using another user's session ID, and how do you prevent it?
- That's **session hijacking**: an attacker steals the session cookie (through XSS, network sniffing, or an ID in the URL) and replays it.
- Prevention:
  - HTTPS everywhere; cookies set to `HttpOnly` + `Secure` + `SameSite`.
  - Regenerate the session ID on login; short timeouts; never put the session ID in the URL.
  - Check **authorisation on every request** (does this user own this record?).
  - Anti-forgery tokens against CSRF; optionally bind the session to IP/user agent.

### Q: How do you implement an HTTP handler?
- Implement `IHttpHandler` (`ProcessRequest`, `IsReusable`) and register it for a path or extension in `web.config`.
```csharp
public class ImageHandler : IHttpHandler
{
    public bool IsReusable => true;
    public void ProcessRequest(HttpContext context)
    {
        context.Response.ContentType = "image/png";
        context.Response.WriteFile(context.Server.MapPath("~/img/logo.png"));
    }
}
```
```xml
<system.webServer>
  <handlers>
    <add name="ImageHandler" path="*.img" verb="*" type="MyApp.ImageHandler" />
  </handlers>
</system.webServer>
```
- Or use a generic handler (`.ashx`) with no registration.

### Q: HttpHandlers and HttpModules for an MVC request
*Asked at: Rave Technologies*
- **HttpModules** run for **every** request and hook pipeline events (`BeginRequest`, `AuthenticateRequest`, …). `UrlRoutingModule` is the module that matches the route.
- **HttpHandler** produces the response for a matched request. For MVC, the route gives `MvcRouteHandler` → **`MvcHandler`**, which creates the controller and runs the action.
- Flow: Request → Modules (incl. `UrlRoutingModule`) → `MvcRouteHandler` → `MvcHandler` → Controller → Result.

---

## 11. More MVC Questions

### Q: What challenges did you face migrating an ASP.NET project to MVC?
*Asked at: Crimson Interactive*
- Typical points to talk about:
  - No ViewState/postback or server controls: GridViews and events rewritten as views, partial views, AJAX.
  - Code-behind logic moved into controllers/services; session/ViewState usage reworked into models, TempData, etc.
  - URL changes: routing plus 301 redirects for old `.aspx` links.
  - Auth moved to `[Authorize]` filters; validation moved to data annotations.
  - Team learning curve; running both side by side during an incremental migration.

### Q: Can we have multiple routes in `RouteConfig`?
*Asked at: Crimson Interactive*
- Yes. Call `routes.MapRoute()` several times with unique names. Routes are matched **in order**, first match wins, so register specific routes before the generic `{controller}/{action}/{id}` default.

### Q: How do you enable attribute routing?
*Asked at: Crimson Interactive*
- Call `routes.MapMvcAttributeRoutes();` in `RouteConfig.RegisterRoutes` (Web API: `config.MapHttpAttributeRoutes()`).
- Then use `[Route("...")]` on actions and `[RoutePrefix("...")]` on controllers.

### Q: How do you ignore a dev route in production?
*Asked at: Crimson Interactive*
- Register it conditionally:
  ```csharp
  #if DEBUG
      routes.MapRoute("Dev", "dev/{action}", new { controller = "Dev" });
  #endif
  ```
  or check a config flag / `HttpContext.Current.IsDebuggingEnabled`.
- `routes.IgnoreRoute("dev/{*pathInfo}")` makes routing skip a URL pattern.
- In ASP.NET Core, check `env.IsDevelopment()`.

### Q: TempData vs Session variable when reading data
*Asked at: Crimson Interactive*
- **TempData**: reading it **marks it for deletion** at the end of the request. It survives one redirect only, unless you call `Keep()` or read it with `Peek()`.
- **Session**: reading does **not** remove anything. It lasts until timeout or `Session.Remove()`.
- TempData is stored in session by default, but is meant for one-time messages (e.g. "Saved successfully" after a redirect).

### Q: New features in MVC 5
*Asked at: Rave Technologies*
- Attribute routing.
- ASP.NET Identity (replaces Membership).
- Authentication filters and filter overrides.
- Bootstrap in the default templates.
- One ASP.NET project template.
- Scaffolding improvements.

### Q: Content negotiation in MVC / Web API
- The server picks the response format based on the client's **`Accept`** header (e.g. `application/json` vs `application/xml`).
- Web API does this automatically through media-type formatters: return an object, and the formatter serialises it.

### Q: Can we create a custom view engine?
- Yes. Implement `IViewEngine` (or derive from `VirtualPathProviderViewEngine`) and an `IView`, then register it:
  ```csharp
  ViewEngines.Engines.Add(new MyViewEngine());
  ```
- Common lighter use: subclass `RazorViewEngine` to change the view search locations.

### Q: `TryUpdateModel` and `AddModelError`
- `TryUpdateModel(model)` binds request values onto an existing model and returns `false` instead of throwing if validation fails (`UpdateModel` throws).
- `ModelState.AddModelError("Field", "message")` adds a custom validation error (e.g. "email already exists"). `ModelState.IsValid` becomes false and the message shows in `ValidationMessageFor`/`ValidationSummary`.

### Q: `IModelBinderProvider`; `DefaultModelBinder` vs `IModelBinder`
- `IModelBinder` is the interface for writing a fully custom binder (`BindModel`).
- `DefaultModelBinder` is the built-in implementation that maps form/query/route values to properties by name. Derive from it to tweak only part of the binding.
- `IModelBinderProvider` returns the right binder for a given type at runtime, instead of registering binders one by one.

### Q: `IModelBinder` exists in two different namespaces. Why?
- MVC and Web API were separate frameworks with separate pipelines:
  - `System.Web.Mvc.IModelBinder` – MVC.
  - `System.Web.Http.ModelBinding.IModelBinder` – Web API.
- ASP.NET Core unified them into `Microsoft.AspNetCore.Mvc.ModelBinding`.

---

## 12. JavaScript
*Asked at: Rave Technologies, Visible Alpha*

### Q: JavaScript events and the sequence in which they fire
- Page: `DOMContentLoaded` (DOM ready) → `load` (images/CSS loaded) → `beforeunload` → `unload`.
- Mouse click: `mousedown` → `mouseup` → `click` (→ `dblclick`).
- Keyboard: `keydown` → `keypress` (deprecated) → `input` → `keyup`.
- Focus: `focus` → … → `change` (on blur) → `blur`.
- Propagation: **capturing** (window → target) → **target** → **bubbling** (target → window). Stop it with `stopPropagation()`.

### Q: Hoisting, event loop, closures, scopes and versions
- **Hoisting**: declarations move to the top of their scope. `var` is hoisted and initialised to `undefined`; `let`/`const` are hoisted but in the "temporal dead zone"; function declarations are fully hoisted.
- **Event loop**: one thread. The call stack runs sync code. When it's empty, the loop runs all **microtasks** (Promises), then one **macrotask** (`setTimeout`, I/O).
- **Closures**: a function remembers variables from the scope where it was defined, even after that scope has returned. Used for private state and callbacks.
- **Scopes**: global, function (`var`), block (`let`/`const`).
- **Versions**: ES5 (2009); ES6/ES2015 added `let`/`const`, arrow functions, classes, Promises, modules, template literals. ES2017 added `async`/`await`; yearly releases since.
