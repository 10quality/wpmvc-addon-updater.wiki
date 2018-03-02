Updater will handle / download **ZIP** files and will `unzip` them either on the _themes_ or _plugins_ Wordpress folders.

**NOTE:** Updater will not handle your project's version checking, neither will connect to an API to verify available downloads. You must implement this by your own.

## Updater button
To create and updater button, you must your [Main Class](https://www.wordpress-mvc.com/v1/main-class/) method `addon_updater_button()`, like:

```php
/**
 * This will echo an updater button
 * $myplugin is an example of a main class global variable.
 *
 * @param string $url   URL where your ZIP file is located.
 * @param string $class CSS classes to append to button (i.e. 'button-primary').
 */
$myplugin->addon_updater_button(
    $url,
    $class
);
```

A real sample would be:
```php
$theme->addon_updater_button(
    'http://my-server/downloads/my-software-v1.zip',
    'button-primary'
);
```

Updater will perform the update upon click, and will notify the progress using `.dashicons`. Updater will only work for Wordpress administrators.

## Preparing ZIP files

Use command `gulp build` on Wordpress MVC to build your zip files.

