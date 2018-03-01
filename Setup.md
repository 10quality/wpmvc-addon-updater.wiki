This **addon** will let you update custom themes and plugins your Wordpress MVC.

## Requirements
* Wordpress MVC >= 1.0.0

## Composer
Download the addon to your project using composer command:
```bash
composer require 10quality/wpmvc-addon-updater
```

## Configuration

### Addon list
At your project's configuration file `app\Config\app.php`, add this to the addons list:
```php
    'addons' => [
        'WPMVC\Addons\Updater\UpdaterAddon',
    ],
```

Make sure to add the `root_folder` of your project in the paths list, like this:
```php
    'paths' => [

        'base'          => __DIR__ . '/../',
        'controllers'   => __DIR__ . '/../Controllers/',
        'views'         => __DIR__ . '/../../assets/views/',
        'log'           => get_wp_home_path() . './wpmvc/log',
        'root_folder'   => 'your-projects-folder-name',

    ],
```

If your project is located at `wp-content/plugins/my-plugin` the root folder would be `my-plugin`. If your project is located at `wp-content/themes/my-theme` the root folder would be `my-theme`.

At your project's configuration file `app\config\app.php`, add these new settings:
```php
    'updater' => [
        'option'   => 'WORDPRESS TO BE NOTIFIED WHEN UPDATED'
    ],
```
This option will be set to `true` when updated.