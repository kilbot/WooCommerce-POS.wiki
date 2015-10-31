WooCommerce POS is a single page javascript web application using [Backbone](http://backbonejs.org/) as a framework. Anyone seeking to customise the POS frontend should be familiar with the following concepts:

* [WordPress hooks](http://codex.wordpress.org/Plugin_API/Hooks), ie: filters and actions
* [Backbone](http://backbonejs.org/) models and collections
* [Backbone Marionette](http://marionettejs.com/) views and router

## A maintainable approach to customising WooCommerce POS

Customising the core WooCommerce POS is *not* recommended. A better approach is enqueue your own javascript file which customises the main POS application before it starts. A customisation may look like the following: 

1. Filter the WooCommerce POS menu params to add a new item
2. Enqueue your javascript file
3. Add your new page to the Application Router
4. Print 'Hello World' on a new page
