Immediately on start up, the POS application makes a request to the server for important configuration settings, this includes: 

* **Params**, such as tax rates, default customer, menu items, etc. A full list of parameters can be found in the [`WC_POS_Params Class`](https://github.com/kilbot/WooCommerce-POS/blob/master/includes/class-wc-pos-params.php). 
* **Templates**, these are [Handlebars ](http://handlebarsjs.com/) templates used to render the various POS components. Templates can be found in the [`woocommerce-pos/includes/views`](https://github.com/kilbot/WooCommerce-POS/tree/master/includes/views) directory.
* **i18n**, the translation strings used in the POS application