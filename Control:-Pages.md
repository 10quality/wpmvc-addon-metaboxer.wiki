Control used as a [field type](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Metaboxes,-Tabs-and-Fields#field-types-controls-list) to display a dropdown (`<select>`) with all WordPress pages listed.

## Usage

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
                        'fields' => [

                            'my_page' => [
                                'type' => 'pages',
                                'title' => __( 'My Page', 'my-domain' ),
                            ],

                            // Other fields...
                        ],
                    ],
                ],
            ],
        ];
    }
}
```

## Control options

| Control | Data type | Description |
| --- | --- | --- |
| `wide` | `bool` | Flag that indicates if the input should display wider or small. |
| `show_option_none` | `string` | See [WordPress documentation](https://developer.wordpress.org/reference/functions/wp_dropdown_pages/#parameters). |
| `show_option_no_change` | `string` | See [WordPress documentation](https://developer.wordpress.org/reference/functions/wp_dropdown_pages/#parameters). |
| `option_none_value` | `string` | See [WordPress documentation](https://developer.wordpress.org/reference/functions/wp_dropdown_pages/#parameters). |
| `value_field` | `string` | See [WordPress documentation](https://developer.wordpress.org/reference/functions/wp_dropdown_pages/#parameters). |
| `depth` | `int` | See [WordPress documentation](https://developer.wordpress.org/reference/functions/wp_dropdown_pages/#parameters). |