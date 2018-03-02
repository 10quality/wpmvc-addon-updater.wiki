Available hooks:

## action:wpmvc_{REFERENCE}_updated

Called when a plugin / theme has been updated.
```php
add_action( 'wpmvc_'.$ref.'_updated', 'my_action' );
```
Replace `$ref` with the namespace (in lowercase) for plugins or the word **theme** for themes.