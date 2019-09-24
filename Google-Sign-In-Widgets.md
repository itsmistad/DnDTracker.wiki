### Implementing Google Sign-In Widgets

DnDTracker contains two partial views (widgets) for Google Sign-In: `_GoogleSignIn.cshtml` and `_GoogleSignOut.cshtml`.
These widgets are implemented on `/Views/Login/Index.cshtml`, the default login page.

To add the sign-in widget to a page, add this line:
```C#
@await Html.PartialAsync("~/Views/Shared/Snippets/_GoogleSignIn.cshtml")
```

To add the sign-out widget to a page, add this very similar line:
```C#
@await Html.PartialAsync("~/Views/Shared/Snippets/_GoogleSignOut.cshtml")
```

Both of these widgets will look for their callback functions, `loginCallback(user)` and `logoutCallback()` respectively, on the page that they're loaded on. The following is an example of these callbacks with AuthService communication:

```javascript
   <script>
        // user has:
        // fullName, firstName, lastName, imageUrl, email, token
        function loginCallback(user) {
            // Only attempt to authenticate if we're not logged in on our current session.
            if ('@session.Get("UserGuid", "", HttpContextAccessor)' === '') {
                network.post('/Login/Auth', user, json => { // Wait for an AuthCallback event from the server.
                    console.log(`${json.response}. ${json.message}`);
                });
            }
        }

        function logoutCallback() {
            network.post('/Login/SignOut', '', () => {
                window.location.href = '/'; // Redirect to the landing page.
            });
        }
    </script>
```

By default, the widgets do not communicate with the application's AuthService, only Google Auth API.