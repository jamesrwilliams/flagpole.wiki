This plugin adds a utility shortcode to help to debug the use of feature flags. 

```php
echo do_shortcode('[debugFeatureFlags]');
```

The shortcode by default shows all feature flags that are not enforced found in your theme. You can also specify which flags you're looking to debug specifically using the flag parameter like so with either a single key or a comma separated list:

```php
// Single Key
echo do_shortcode('[debugFeatureFlags flag="key-1"]');

// Mutliple keys
echo do_shortcode('[debugFeatureFlags flag="key-1,key-2,key-3"]');
```