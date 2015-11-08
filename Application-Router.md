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