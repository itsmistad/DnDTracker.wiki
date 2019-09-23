DnDTracker.Web uses the MVC (or Model-View-Controller) design pattern for web applications. When creating a View for a page, a .cshtml file is required. When creating a Controller a `Controller` class is required. Models are usually just classes that hold data fields and properties. They aren't usually required, however.

The following examples are for the creation of a "Profile" page.

### Understanding the _ViewStart.cshtml and _Layout.cshtml
ASP.NET is designed to automatically check if you have a `_ViewStart.cshtml` defined. If you do, the application uses this file as the template (or wrapper) for the page you are about to visit.

The `_ViewStart.cshtml` file is usually just a pointer to your layout file, usually `_Layout.cshtml`. Because of the hierarchy, all pages will load through `./Views/_ViewStart.cshtml -> ./Views/Shared/_Layout.cshtml`.

*If you want a custom Layout template*, create a new ViewStart and Layout in the `./Views/*` directory that you desire. However, the following code blocks are **not** required to continue in adding your own page.

**_ViewStart.cshtml**
```C#
@{
    Layout = "_Layout";
}
```

**_Layout.cshtml**
```C#
<!doctype html>
<html>
    <body>
        @RenderBody()
    </body>
</html>
```
The `@RenderBody()` tag is the C# that Razor parses before the page is sent to the client. This tag will be replaced by whatever .cshtml you're about to load (usually Index, but can be whatever the client is requesting).

### Creating a new Page
In this example, we want to create the Index.cshtml (view) and the ProfileController.cs (controller) for the section of Profile pages. This would be the file that's loaded when visiting `https://dnd.mistad.net/Profile/`:
1. Create a new directory in `Views` called `Profile`
2. Create a new View in VS. This is where all your usual HTML, Javascript, CSS, and occasional C# would go

![new view visual studio](http://cdn.mistad.net/540126.png)

3. Title it `Index` and leave the other fields blank. Click `Add`
4. Create a new Controller in `Controllers` in VS. This is how the server handles client requests. Core logic belongs here.

![new controller visual studio](http://cdn.mistad.net/736418.png)

5. Select `MVC Controller - Empty` and click `Add`
6. Name it `ProfileController`
7. Run it, and navigate to the `Profile` URI in your address bar. You should see this

![profile example](http://cdn.mistad.net/020438.png)

It is important to note that all C# in a .cshtml file is parsed *before* being sent to the client. If you need to do something to update the page while it's being viewed through client-only scripting, use Javascript and jQuery. If you need the server to update the client's page, use (network.js)[https://github.com/itsmistad/DnDTracker/wiki/Connecting-Over-Network].