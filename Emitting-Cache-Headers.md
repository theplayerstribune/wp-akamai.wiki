> **Beware!**
>
> The cache headers have not thoroughly been tested, since TPT uses a headless CMS pattern. We do use sitemaps and feeds directly from WordPress, and have only tested the plugin to ensure it works in those instances.
>
> *Do not add this plugin to a working sight without testing and seeing what headers it adds to your front end!*
> <br>_— Philip (TPT)_

The plugin "emits", ie sends / adds, two headers to WordPress: `Cache-Control` and `Edge-Cache-Tag`. The use and general control of these headers is managed in [Admin and Settings](https://github.com/theplayerstribune/wp-akamai/wiki/Admin-and-Settings#cache-options), but there are a number of hooks for further customization:

## Hooks

### Filter Hooks

```
/**
         * Filter: akamai_do_emit_cache_control
         *
         * @since 0.7.0
         *
         * @param bool          $do_emit Whether to emit the header.
         * @param \WP_Query     $wp_query The main query object.
         * @param Cache_Headers $cache This instance. Good helpers!
         */
        $do_emit = apply_filters(
            'akamai_do_emit_cache_control',
            $this->plugin->setting( 'emit-cache-control' ),
            $wp_query,
            $this::$instance
        );

/**
         * Filter: akamai_cache_control_header
         *
         * @since 0.7.0
         *
         * @param string        $header The Cache-Control header value.
         * @param \WP_Query     $wp_query The main query object.
         * @param Cache_Headers $cache This instance. Good helpers!
         */
        $cache_control = apply_filters(
            'akamai_cache_control_header',
            $this->plugin->setting( 'cache-default-header' ),
            $wp_query,
            $this::$instance
        );

/**
         * Filter: akamai_do_emit_cache_tags
         *
         * @since 0.7.0
         *
         * @param bool          $do_emit Whether to emit the header.
         * @param \WP_Query     $wp_query The main query object.
         * @param Cache_Headers $cache This instance. Good helpers!
         */
        $do_emit = apply_filters(
            'akamai_do_emit_cache_tags',
            $this->plugin->setting( 'emit-cache-tags' ),
            $wp_query,
            $this::$instance
        );
        if ( ! $do_emit ) {
            return;
        }

        /**
         * Filter: akamai_cache_include_related_tags
         *
         * @since 0.7.0
         *
         * @param bool          $do_emit Whether to include related
         *                      objects tags.
         * @param \WP_Query     $wp_query The main query object.
         * @param Cache_Headers $cache This instance. Good helpers!
         */
        $include_related = apply_filters(
            'akamai_cache_include_related_tags',
            $this->plugin->setting( 'cache-related-tags' ),
            $wp_query,
            $this::$instance
        );
```

### Action Hooks

```
        /**
         * Action: akamai_pre_emit_{$HEADER_NAME}
         * Action: akamai_post_emit_{$HEADER_NAME}
         *
         * Eg:
         *    - akamai_pre_emit_cache_control
         *    - akamai_pre_emit_edge_cache_tag
         *
         * @since 0.7.0
         *
         * @param string $value The value of the header.
         * @param bool   $replace Whether this header will replace (or
         *               be in a addition to) any headers already set
         *               with the same name.
         */
do_action( "akamai_pre_emit_{$snake_name}", $value, $replace );
do_action( "akamai_post_emit_{$snake_name}", $value, $replace );
`