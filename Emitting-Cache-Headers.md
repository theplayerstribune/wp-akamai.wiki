> **Beware!**
>
> The cache headers have not thoroughly been tested, since TPT uses a headless CMS pattern. We do use sitemaps and feeds directly from WordPress, and have only tested the plugin to ensure it works in those instances.
>
> *Do not add this plugin to a working sight without testing and seeing what headers it adds to your front end!*
> <br>_— Philip (TPT)_

The plugin "emits", ie sends / adds, two headers to WordPress: `Cache-Control` and `Edge-Cache-Tag`. The use and general control of these headers is managed in [Admin and Settings](https://github.com/theplayerstribune/wp-akamai/wiki/Admin-and-Settings#cache-options), but there are a number of hooks for further customization:

## Hooks

The below hooks are specific to emitting cache headers. But you can perform further customization by hooking into cache tag filters, eg `akamai_emit_post_tags`. See [Cache Tags](https://github.com/theplayerstribune/wp-akamai/wiki/Cache-Tags) for these.

### Filter Hooks

-   **`akamai_do_emit_cache_control( $do_emit, $wp_query, $cache )`:**
    - `$do_emit` `bool`: Whether to emit the header: ie the current admin menu setting.   
      `$wp_query` `WP_Query`: The main query object.   
      `$cache` `Akamai\WordPress\Cache\Cache_Headers`: The cache headers singleton instance, which has helpful helpers!
    - This filter can be used to short-circuit or force emitting the `Cache-Control` header. Example:

      ```php
      \add_filter( 'akamai_do_emit_cache_control', '__return_false' );
      ```

      ... or ...

      ```php
      \add_filter( 'akamai_do_emit_cache_control', 'single_posts_only', 10, 2 );
      function single_posts_only( $do_emit, $wp_query ) {
          return is_a( $wp_query, 'WP_Query') && $wp_query->is_single();
      }
      ```
-   **`akamai_do_emit_cache_tags( $do_emit, $wp_query, $cache )`:**
    - `$do_emit`    `bool`: Whether to emit the header: ie the current admin menu setting.   
      `$wp_query`   `WP_Query`: The main query object.   
      `$cache`      `Akamai\WordPress\Cache\Cache_Headers`: The cache headers singleton instance, which has helpful helpers!
    - This filter can be used to short-circuit or force emitting the `Edge-Cache-Tags` header. Example:

      ```php
      \add_filter( 'akamai_do_emit_cache_tags', 'feeds_only', 10, 2 );
      function feeds_only( $do_emit, $wp_query ) {
          return is_a( $wp_query, 'WP_Query') && $wp_query->is_feed();
      }
      ```
```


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