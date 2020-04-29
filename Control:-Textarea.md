Control used as a [field type](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Metaboxes,-Tabs-and-Fields#field-types-controls-list) to display a HTML `<textarea>`.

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

                            'textarea_field' => [
                                'type' => 'textarea',
                                'title' => __( 'Textarea' ),
                                'description' => __( 'Textarea description.' ),
                                'control' => [
                                    'wide' => true,
                                    'attributes' => [
                                        'placeholder' => __( 'Description', 'my-domain' ),
                                        'rows' => 5,
                                    ]
                                ],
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
| `attributes` | `array` | HTML attributes listed as an array. |