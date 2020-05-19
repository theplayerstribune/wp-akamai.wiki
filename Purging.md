According to behaviors defined in the [Admin and Settings](https://github.com/theplayerstribune/wp-akamai/wiki/Admin-and-Settings) page, this plugin acts as a client for the [Akamai Fast Purge v3 API](https://learn.akamai.com/en-us/webhelp/fast-purge/fast-purge/GUID-3A497865-28DF-4CAB-A507-F588F21368F8.html). You can turn on a fair amount of logging via the settings in order to debug or watch purge activities in your logs and notices.

### Direct Purges

These are not implemented yet. When they are, this option will be available in the admin menu.

### Purge on Update

If you turn on the **Purge on Update** setting, the plugin will generate a purge request whenever an editor updates an object (a post, page, user or taxonomy) in WordPress. Using the hooks defined below,

[&lt;&nbsp; Back to home](https://github.com/theplayerstribune/wp-akamai/wiki)

## Hooks

### Filters

-   **`akamai_do_purge( $do_purge, ...$params )`:**
    - `$do_purge` `bool`: Whether to trigger a purge on this update: ie the current admin menu setting.   
      `$params` `mixed`: A list of parameters defining all aspects of the queued purge. [See the codebase for the current values](https://github.com/theplayerstribune/wp-akamai/blob/mm/working/includes/purge/class-purge.php).
    - This filter can be used to short-circuit or force "purge on update". Example:

      ```php
      // Only allow purging when settings say so AND on production:
      \add_action( 'akamai_do_purge', 'purge_only_on_production' );
      function purge_only_on_production( $do_purge ) {
          return 'production' === getenv( 'WP_ENV' ) && $do_purge;
      }
      ```
- `akamai_purge_post_actions` (`[ 'save_post', 'deleted_post', 'trashed_post', 'delete_attachment', 'future_to_publish' ]`)
- `akamai_purge_post_statuses` (`[ 'publish', 'trash', 'future', 'draft' ]`)
- TODO: `akamai_purge_term_statuses` (`[ ??? ]`)
- `akamai_related_taxonomies` (`$taxonomies`)
- `akamai_always_purged_tags` (`$tags, $ak_cache_tags_instance`)
- `akamai_always_cached_tags` (`$tags, $ak_cache_tags_instance`)
- `akamai_purge_post_related_posts` (`$tags, $post, $ak_cache_tags_instance`)
- `akamai_purge_post_related_terms` ("")
- `akamai_purge_post_related_authors` ("")
- `akamai_purge_post_tags` ("")

### Actions

- `akamai_to_purge`
- `akamai_purged`
