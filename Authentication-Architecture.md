### Highlights ###
* Fastpass Exchange uses Firebase's Simple Login service to authenticate users via Facebook and Google.
* Authentication code is centralized in the "authService" factory located in services.js, in the ".run" initialization block of apps.js, and in the route definitions located in apps.js

### General Logic ###
1.  When the app starts up, the "authService" factory will initialize Firebase's Simple Login object as a private variable named "auth".
2.  If a user is authenticated, the "user" property of "auth" will be populated with an object.
3.  If a user is not authenticated, the "user" property of "auth" will be null.
4.  On any angular route state change, the listener on "$stateChangeStart" will execute code that restricts access based on user authentication if necessary.
5.  The state change listener will determine whether the next page (the page the user is navigating To) requires authentication by checking the "authenticate" property of the route definitions in apps.js.
6.  If the page requires authentication, the listener will execute "authService.isAuthenticated" to determine authentication status.
7.  If the "user" property of "auth" is null, the user is not authenticated and should be redirected to the signin.html page.
8.  If the "user" property of "auth" is populated, the user is authenticated and should be allowed access to the next page.
9.  Additionally, "authService.isAuthenticated" will also check the user's geolocation to determine whether the user is within Disneyland park boundaries.
10.  If the "user" is located outside of the park, the user will not be allowed to use the app and will be redirected to the "signin.html" page.