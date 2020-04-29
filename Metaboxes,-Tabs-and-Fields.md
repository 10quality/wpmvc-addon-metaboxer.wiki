Metaboxes, tabs and fields should be added using the `metaboxes` array property inside the `init()` method of your metaboxer [Post Model](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Post-Model).

## Content

 * [Metaboxes](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Metaboxes,-Tabs-and-Fields#metaboxes)
    * [Options](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Metaboxes,-Tabs-and-Fields#metabox-options)
 * [Tabs](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Metaboxes,-Tabs-and-Fields#tabs)
    * [Options](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Metaboxes,-Tabs-and-Fields#tab-options)
 * Fields
    * Options
    * Types/Controls

## Metaboxes

Use the `metaboxes` property to add multiple metaboxes:
```php
class Post extends Model
{
    // Class properties and methods...

    protected function init()
    {
        $this->metaboxes = [
            'metabox_id' => [...],
            'metabox_id2' => [...],
            // Other metaboxes...
        ];
    }
}
```

### Metabox options

The following are the metabox options that can be configured:
```php
class Post extends Model
{
    // Class properties and methods...

    protected function init()
    {
        $this->metaboxes = [

            'metabox_id' => [

                // The metabox title to be displayed
                'title' => __( 'Metabox #1', 'my-domain' ),

                // The context within the screen where the boxes should display.
                // Available contexts vary from screen to screen. Post edit screen
                // contexts include 'normal', 'side', and 'advanced'.
                // @link https://developer.wordpress.org/reference/functions/add_meta_box/
                // Default: advanced
                'context' => 'advanced',

                // The priority within the context where the boxes should show ('high', 'low')
                // @link https://developer.wordpress.org/reference/functions/add_meta_box/
                // Default: default
                'priority' => 'default',

                // Additional custom CSS class.
                // Default: empty
                'class' => 'custom-css-class',

                // Default tab to be displayed.
                // Default: Empty (first in line will be set)
                'default_tab' => 'tab_id',

                // List of tabs to be displayed.
                // Default: Empty array
                'tabs' => [...],
            ],

            // Other metaboxes...
        ];
    }
}
```

## Tabs

Tabs are defined inside each `metabox` array, for example:
```php
class Post extends Model
{
    // Class properties and methods...

    protected function init()
    {
        $this->metaboxes = [
            'metabox_id' => [
                'tabs' => [
                    'tab_id' => [...],
                    'tab_id2' => [...],
                    // Other tabs...
                ],
            ],
            // Other metaboxes...
        ];
    }
}
```

### Tab options

The following are the tab options that can be configured:
```php
class Post extends Model
{
    // Class properties and methods...

    protected function init()
    {
        $this->metaboxes = [

            'metabox_id' => [
                'tabs' => [

                    'tab_id' => [

                        // The tab title to be displayed in the toggle button
                        'title' => __( 'Metabox #1', 'my-domain' ),

                        // The tab description to be displayed at the beginning
                        // of the tab content.
                        // Default: Empty (not displayed)
                        'description' => __( 'Custom tab description', 'my-domain' ),

                        // Font Awesome version 4.7 icon to be displayed
                        // before the title
                        'icon' => 'fa-share',

                        // List of fields to display.
                        // Default: Empty array
                        'fields' => [],
                    ],

                    // Other tabs...
                ],
            ],

            // Other metaboxes...
        ];
    }
}
```

### No tabs

If your model will not have multiple tabs, you can use `self::NO_TAB` as tab ID:
```php
class Post extends Model
{
    // Class properties and methods...

    protected function init()
    {
        $this->metaboxes = [
            'metabox_id' => [
                'tabs' => [
                    self::NO_TAB => [...],
                ],
            ],
        ];
    }
}
```