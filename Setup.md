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
At your project's configuration file `app\config\app.php`, add this to the addons list:
```php
    'addons' => [
        'WPMVC\Addons\Updater\UpdaterAddon',
    ],
```