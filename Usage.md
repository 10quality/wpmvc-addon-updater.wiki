The addon will filter WordPress updater's transient, which runs twice a day to check for plugin and theme updates.

The addon will create a profile, which will contain the versioning information, downloading URL and other information needed to perform an update of the project.

To make the updater process a new update, you need to hook and filter the created profile, adding the new version and downloadable link of the project.

## Update Profile

An instance of the `\WPMVC\Addons\Updater\Models\UpdateData` [class](https://github.com/10quality/wpmvc-addon-updater/blob/v2.0/addon/Models/UpdateData.php).

### Public Methods

The following methods will allow you to indicate the information about the update and the newer version.

| Method | Parameters | Description |
| --- | --- | --- |
| `set_version( $version )` | `string` **$version** | Used to indicate the new version of the project, related to the update. (i.e. *"v1.0.0"* or *"1.0.0"*) |
| `set_package( $package_url )` | `string` **$package_url** | URL where to download the new update (ZIP file). |
| `set_url( $url )` | `string` **$url** | URL where the change log or project information is found. |
| `set_icon( $icon )` | `mixed` **$icon** | An array with different icon resolutions or an icon url. |

**NOTE:** The addon will need a valid profile (with a version and package set) in order to process an update.

## Hook

Use the following hook to filter the profile and add the information of the update. 

```
wpmvc_update_data_{slug}
```

Replace `{slug}` with the project's *textdomain*, for example, if the project text domain is `updater-pro`, then the hook to call should be:

```
wpmvc_update_data_updater-pro
```

### Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| *$update* | `\WPMVC\Addons\Updater\Models\UpdateData` | Update profile. |

### Returns

Should return an instance of `\WPMVC\Addons\Updater\Models\UpdateData`.

Filter example:

```php
add_filter( 'wpmvc_update_data_updater-pro', function( $update ) {

    // Check for new update
    $response = wp_remote_get( $sample_url );

    // Modify profile to match update data
    $update->set_version( $response['version'] );
    $update->set_package( $response['package'] );
    $update->set_icon( 'http://domain.com/icon.png' );

    return $update;
} );
```


