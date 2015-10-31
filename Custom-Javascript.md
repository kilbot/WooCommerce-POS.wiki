You can enqueue javascript using the `woocommerce_pos_enqueue_footer_js` filter.

### Enqueuing inline javascript
```php
function my_custom_pos_inline_js($js){
    $js['my_custom_pos_inline_js'] = 'var foo = "bar";';
    return $js;
}
add_filter('woocommerce_pos_enqueue_footer_js', 'my_custom_pos_inline_js');
```

### Enqueuing a javascript file
```php
function my_custom_pos_js_file($js){
    $js['my_custom_pos_js_file'] = 'http://yourdomain/path/to/your/file.js';
    return $js;
}
add_filter('woocommerce_pos_enqueue_footer_js', 'my_custom_pos_js_file');
```