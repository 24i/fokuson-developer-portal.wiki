# Using routes with widgets #

NB! This feature is available form 3.26

## Step one ##
Add your route to the widget descriptor.
The routes tag needs to be added inside the widget descriptor tag.

An example of the widget the descriptor could look like this.

``` syntaxhighlighter-pre
<routes>
 <route>/vod/play/:id</route>
 <route>/vod/:page/:id</route>
 <route>/vod/*</route>
</routes>
```

You can add multiple routes to the widget descriptor.
The routes need to be less specific the further down the list they are.
Because the evaluation of the routes is being done top-down and if the route at the top is less specific than the one underneath that the route underneath can not be hit.

You can define parameters for your route. These are defined by using the colon and a name for the variable. If you define a variable in your routes, you'll be able to retrieve the value of that variable in the route info object that is returned to the widget.

You can also use the asterisk (*) in the routes. This is the wildcard and will match everything from thereon. This is very useful to define fallback for a widget.

Four devices that are running in a browser the routing is hash-based. And there, the routes are also executed on initial load. This means that you can control what widget is shown on the first load. You can also use it for deep linking.

URLs that are matching the routes in the example. The example underneath is for browser-based devices. For other devices like Apple TV, the route might differ. But the part after the # will be the same.

``` syntaxhighlighter-pre
/vod/play/:id -> client-portal/custom/multiscreen/#/vod/play/32426
/vod/:page/:id-> client-portal/custom/multiscreen/#/vod/moviePage/32426
/vod/*-> client-portal/custom/multiscreen/#/vod
```

## Step two ##
Now that you have added the routes to the widget descriptor. Then you need to build and upload the widget to ITV Admin.

You need to add an event listener to the widget where you handle your routes. The event is called onRouteChanged and will be involved right before the widget is shown.
When the callback function for onRouteChanged is called a routeInfo object is passed to the function. You can find the documentation on the route info object in the client docs.

Here is an example of how to add an onRouteChanged event handler to a widget.

``` syntaxhighlighter-pre
widget.addEvent(“onRouteChanged”, function(routeInfo, state){
// do something.

})
```

Now it's up to you to handle all the routes that you have added to the widget descriptor and make the widget do the actions for the different routes.

## Step three ##
If you want to use routes for you on the main navigation in the widget. For example, for internal pages, then take a look at the navigation manager in the client docs. Here there are navigation functions that can be used to change the routes and pass state. For browser-based devices, it is using the history object and hash-based routing.