Metaboxes, tabs and fields should be added using the `metaboxes` array property inside the `init()` method of your metaboxer [Post Model](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Post-Model).

## Content

 * Metaboxes
    * Options
 * Tabs
    * Options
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