Now that you have added a new menu item using [POS Params](https://github.com/kilbot/WooCommerce-POS/wiki/POS-Params) and you've enqueued your [custom javascript file](https://github.com/kilbot/WooCommerce-POS/wiki/Custom-Javascript), it's now time to add your page to the application router. 

WooCommerce POS uses [Backbone Marionette](http://marionettejs.com/) to provide a framework for routing and rendering views. If you are not familiar with Marionette you should read the docs on [AppRouter](http://marionettejs.com/docs/marionette.approuter.html) and [ItemView](http://marionettejs.com/docs/marionette.itemview.html) which will be used below.

1. create a new Marionette View
2. create a new application Route (Controller)
3. add the route to the application Router

```js
(function(app, Marionette){

  var View = Marionette.ItemView.extend({
    template: function(){
      return 'Hello World!';
    }
  });

  var CustomRoute = app.Route.extend({
    render: function(){
      var container = app.layout.getRegion('main');
      var view = new View();
      container.show(view);
    }
  });

  var CustomRouter = app.Router.extend({
    routes: {
      'my-custom-page' : function(){
        return new CustomRoute();
      }
    }
  });

  new CustomRouter();

}(POS, Marionette));
```