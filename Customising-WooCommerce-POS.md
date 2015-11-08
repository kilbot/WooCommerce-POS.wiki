WooCommerce POS is a single page javascript web application using [Backbone](http://backbonejs.org/) as a framework. Anyone seeking to customise the POS frontend should be familiar with the following concepts:

* [WordPress hooks](http://codex.wordpress.org/Plugin_API/Hooks), ie: filters and actions
* [Backbone](http://backbonejs.org/) models and collections
* [Backbone Marionette](http://marionettejs.com/) views and router

## A maintainable approach to customising WooCommerce POS

Customising the core WooCommerce POS is *not* recommended. A better approach is enqueue your own javascript file which customises the main POS application before it starts. The Pro plugin works in this manner - it adds functionality to the core plugin. By keeping your customisations separate you are free to update the core files when new features are added.

A customisation may look like the following: 

1. [Filter the WooCommerce POS menu params to add a new item](https://github.com/kilbot/WooCommerce-POS/wiki/POS-Params#filtering-the-pos-params)
2. [Enqueue your javascript file](https://github.com/kilbot/WooCommerce-POS/wiki/Custom-Javascript)
3. [Add your new page to the Application Router](https://github.com/kilbot/WooCommerce-POS/wiki/Application-Router)