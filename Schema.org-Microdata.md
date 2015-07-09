Microdata is no longer supported in the framework and we believe that it should be added in theme and not using the framework because of complexity of the structure and markup.

Theme can add support for `tamatebako-microdata` and it will load several filters to add microdata markup for WordPress generated output.

```php
add_theme_support( 'tamatebako-microdata' );
```
the example for adding microdata in theme is available in [schema](https://github.com/turtlepod/nokonoko/tree/schema) branch.

Schema Microdata support is generally unmaintained feature in tamatebako.