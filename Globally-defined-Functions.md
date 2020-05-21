The plugin register a few functions in the global namespace for ease in integrating the plugin and referencing customization hooks.

[&lt;&nbsp; Back to home](https://github.com/theplayerstribune/wp-akamai/wiki)

### Functions

> *Each of these functions calls a filter hook of the same name, defined below, that should be used to integrate custom post types and taxonomies, or to change the basic behavior of post purging.*

- **`akamai_cacheable_post_statuses() => [string]`**.  
  Returns a list of post statuses that will be used to filter when to emit cache tags, trigger purges on update or to add to related items to purge requests.
- **`akamai_cacheable_post_types() => [string]`**   
  Returns a list of post types that will be used to filter when to emit cache tags, trigger purges on update or to add to related items to purge requests.
- **`akamai_cacheable_taxonomies() => [string]`**   
  Returns a list of term taxonomies that will be used to filter when to emit cache tags, trigger purges on update or to add to related items to purge requests.

### Hooks

- **`akamai_cacheable_post_statuses( $statuses )`**
  -   `$statuses` `[string]`: the list of post statuses that are "cacheable" (see above).
  -   Defaults to: `[ 'publish', 'trash', 'future', 'draft' ]`. Example:<br><br>
      ```php
      \add_filter( 'akamai_cacheable_post_statuses', 'do_not_cache_previews' );
      function do_not_cache_previews( $statuses ) {
          return array_diff( $types, [ 'draft' ] );
      }
      ```
- **`akamai_cacheable_post_types( $types )`**
  -   `$types` `[string]`: the list of post types that are "cacheable" (see above).
  -   Defaults to: `[ 'post', 'page' ]`. Example:<br><br>
      ```php
      \add_filter( 'akamai_cacheable_post_types', 'add_cacheable_cpts' );
      function add_cacheable_cpts( $types ) {
          return array_merge( $types, [ 'video', 'gallery' ] );
      }
      ```
- **`akamai_cacheable_taxonomies( $taxonomies )`**
  -   `$taxonomies` `[string]`: the list of taxonomies that are "cacheable" (see above).
  -   Defaults to: `[ 'tag', 'category' ]`. Example:<br><br>
      ```php
      \add_filter( 'akamai_cacheable_taxonomies', 'cache_all_taxonomies' );
      function cache_all_taxonomies() {
          return (array) \get_taxonomies();
      }
      ```