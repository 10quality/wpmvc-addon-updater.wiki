This **addon** will let you update custom themes and plugins built using Wordpress MVC.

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

Make sure to add the `base_file` of your project in the paths list, like this:
```php
    'paths' => [

        'base'          => __DIR__ . '/../',
        'controllers'   => __DIR__ . '/../Controllers/',
        'views'         => __DIR__ . '/../../assets/views/',
        'log'           => get_wp_home_path() . './wpmvc/log',
        'base_file'     => 'your-projects-folder-name/plugin.php',

    ],
```

If your project is located at `wp-content/plugins/my-plugin` the base file would be `my-plugin/plugin.php`. If your project is located at `wp-content/themes/my-theme` the base file would be `my-theme/functions.php`.

Make sure to define the project's text domain at the `localize` section of the configuration file, this will act as your project's slug (or ID) for updating purposes.