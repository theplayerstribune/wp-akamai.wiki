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
      // Ignore the admin settings.
      \add_filter( 'akamai_do_emit_cache_control', '__return_true' );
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
-   **`akamai_cache_include_related_tags( $do_emit, $wp_query, $cache )`:**
    - `$do_emit`    `bool`: Whether to include related object tags in the Edge-Cache_Tag header: ie the current admin menu setting.   
      `$wp_query`   `WP_Query`: The main query object.   
      `$cache`      `Akamai\WordPress\Cache\Cache_Headers`: The cache headers singleton instance, which has helpful helpers!
    - This filter can be used to short-circuit or force emitting related tags in the `Edge-Cache-Tags` header. Example:

      ```php
      \add_filter( 'akamai_cache_include_related_tags', 'term_pages_only', 10, 3 );
      function term_pages_only( $do_emit, $wp_query, $cache ) {
          $template_types = $cache->template_types( $wp_query );
          return in_array( 'term', $template_types, true );
      }
      ```
-   **`akamai_cache_control_header( $header, $wp_query, $cache )`:**
    - `$header` `string`: The Cache-Control header value.   
      `$wp_query` `WP_Query`: The main query object.   
      `$cache` `Akamai\WordPress\Cache\Cache_Headers`: The cache headers singleton instance, which has helpful helpers!
    - This filter can be used to edit the value of the `Cache-Control` header. This is a weak spot for the plugin, since we should allow more customization in the admin settings. Therefore, you'll likely have a lot of logic here! Examples:

      ```php
      \add_filter( 'akamai_cache_control_header', 'feeds_cache_control', 10, 2 );
      \add_filter( 'akamai_cache_control_header', 'home_cache_control', 10, 2 );
      function feeds_cache_control( $header, $wp_query ) {
          return is_a( $wp_query, 'WP_Query') && $wp_query->is_feed() 
              ? 'max-age=3600, public, must-revalidate' 
              : $header;
      }
      function home_cache_control( $header, $wp_query ) {
          return is_a( $wp_query, 'WP_Query') 
              && ( $wp_query->is_home() ||  $wp_query->is_posts_page() )
              ? 'no-cache'
              : $header;
      }
      ```
-   **`akamai_emit_{$TEMPLATE}_cache_tags( $cache_tags, $wp_query, $cache )`:**
    - `$cache_tags` `[string]`: The list of cache tags to emit.   
      `$wp_query` `WP_Query`: The main query object.   
      `$cache` `Akamai\WordPress\Cache\Cache_Headers`: The cache headers singleton instance, which has helpful helpers!
    - This filter is passed all the cache tags that have been generated for the current page. It runs before the catch-all cache tags filter to allow for more targeted additions or filtrations of certain tags. It runs once for each template type identified for the current page. Example:

      ```php
      // Given a custom post type of video, add a special tag to all video posts:
      \add_filter( 'akamai_emit_video_cache_tags', 'add_general_video_tag', 10, 3 );
      function add_general_video_tag( $cache_tags, $wp_query, $cache ) {
          $cache_tags[] = $cache->tagger->get_site_prefix() . '-video-all';
          return $cache_tags;
      }
      ```
-   **`akamai_emit_cache_tags( $cache_tags, $wp_query, $cache )`:**
    - `$cache_tags` `[string]`: The list of cache tags to emit.   
      `$wp_query` `WP_Query`: The main query object.   
      `$cache` `Akamai\WordPress\Cache\Cache_Headers`: The cache headers singleton instance, which has helpful helpers!
    - This filter is passed all the cache tags that have been generated for the current page. The result is emitted as the header value, so have at it! Example:

      ```php
      // Filter out some tags when others exist:
      $your_ctx = $this;
      \add_filter( 'akamai_emit_cache_tags', 'remove_video_tags_from_preview', 10, 3 );
      function remove_video_tags_from_preview( $cache_tags, $wp_query, $cache ) use ( $your_ctx ) {
          $special_tag = $cache->tagger->get_site_prefix() . '-video-all';
          if ( $your_ctx->some_check() && in_array( $special_tag, $cache_tags, true ) ) {
              return [
                  $cache->tagger->get_site_tag(),
                  $cache->tagger->get_template_tag( 'preview' ),
              ];
          }
          return $cache_tags;
      }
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