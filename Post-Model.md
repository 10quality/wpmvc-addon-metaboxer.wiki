Custom fields are managed in a metaboxer post model, this model will also auto-generate metaboxes based on the configuration defined.

A metaboxer post model is an extension of the [Post Model](https://www.wordpress-mvc.com/v1/models/post-models/); a project can hold multiple post models if needed.

## Content

 * [Create a post model](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Post-Model#create-a-post-model)
 * [Convert to a metaboxer model](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Post-Model#convert-to-a-metaboxer-model)
 * [Register metaboxer models](https://github.com/10quality/wpmvc-addon-metaboxer/wiki/Post-Model#register-metaboxer-models)

## Create a Post model

Since a metaboxer model is essentially a [Post Model](https://www.wordpress-mvc.com/v1/models/post-models/), it can be creating the following WordPress MVC commands:

### For existing post types

To add custom fields to a custom post type not be registered by your project, use the following command:
```bash
php ayuco create model:{model name}
```

For example (for posts):
```bash
PHP ayuco create model:Post
```

### For custom post types

To register a custom post type and add custom fields, use the following command:
```bash
php ayuco register type:{type} {model}
```

For example:
```bash
php ayuco register type:book Book
```

This will create the model and allow you to fill additional registration properties, as explained in [WordPress MVC](https://www.wordpress-mvc.com/v1/models/post-models/) documentation.

*IMPORTANT:* The metaboxer addon will replace automated models, this means that you can remove the `$registry_controller` property from your model.

---

## Convert to a metaboxer model

To convert your Post model to a metaboxer model, it will need the following modifications:

* Replace `use WPMVC\MVC\Models\PostModel` for `use WPMVC\Addons\Metaboxer\Abstracts\PostModel`.
* Add `const` TYPE and use it on property `$type`.
* Add a protected `init()` method.

```php
use WPMVC\MVC\Traits\FindTrait;
use WPMVC\Addons\Metaboxer\Abstracts\PostModel as Model;

class Post extends Model
{
    use FindTrait;
    /**
     * Type constant (post type).
     * @var string
     */
    const TYPE = 'post';
    /**
     * Post type.
     * @var string
     */
    protected $type = self::TYPE;
    /**
     * Initializes metaboxer configuration.
     */
    protected function init()
    {
        // TODO
    }
}
```

### Metaboxes

Your metaboxes and custom fields configuration are defined inside the `init()` method:
```php
// Namespace and use statement...

class Post extends Model
{
    // Class properties and methods...

    protected function init()
    {
        $this->metaboxes = [...];
    }
}
```

### Enqueue

Enqueue additional scripts or styles inside the `enqueue()` method to load them when your custom fields are metaboxes are rendered, for example:
```php
// Namespace and use statement...

class Post extends Model
{
    // Class properties and methods...

    public function enqueue()
    {
        wp_enqueue_script(
            'my-custom-settings',
            assets_url( 'js/admin.js' )
        );
    }
}
```

### Footer

Render HTML templates at the footer using the `footer()` method, for example:
```php
// Namespace and use statement...

class Post extends Model
{
    // Class properties and methods...

    public function footer()
    {
        get_bridge( 'MyNamespace' )->view( 'my-model.metaboxer-templates' );
    }
}
```

---

## Register metaboxer models

To enable custom fields and metaboxes, each metaboxer post model needs to be registered into the Add-on. There are 2 ways to register models:

 * Register via the config file
 * Register via filter hook

### Register via the config file

In the `[project folder]/app/Config/app.php` file, the following configuration must be added:
```php
    'metaboxer_models' => [
        '[unique_id]' => '[Namespace]\Models\[Model]',
    ],
```

`[model_id]` must be replaced with a unique model ID, `[Namespace]` with your project namespace and `[Model]` with the model's class name, like in the next example:
```php
    'metaboxer_models' => [
        'myapp_post' => 'MyNamespace\Models\Post',
    ],
```

### Register via filter hook

Use the following filter hook to do so:

```php
use [Namespace]\Models\Post;

add_filter( 'metaboxer_models', function( $models ) {
    $models['myapp_post'] = Post::class;
    return $models;
} );
```