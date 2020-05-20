According to behaviors defined in the [Admin and Settings](https://github.com/theplayerstribune/wp-akamai/wiki/Admin-and-Settings) page, this plugin acts as a client for the [Akamai Fast Purge v3 API](https://learn.akamai.com/en-us/webhelp/fast-purge/fast-purge/GUID-3A497865-28DF-4CAB-A507-F588F21368F8.html). You can turn on a fair amount of logging via the settings in order to debug or watch purge activities in your logs and notices.

### Direct Purges

These are not implemented yet. When they are, this option will be available in the admin menu.

### Purge on Update

If you turn on the **Purge on Update** setting, the plugin will generate a purge request whenever an editor updates an object (a post, page, user or taxonomy) in WordPress. The purges will, by default, follow the settings in the admin menu, but using the hooks defined below you can customize exactly when and how the purge will fire.

[&lt;&nbsp; Back to home](https://github.com/theplayerstribune/wp-akamai/wiki)

## Hooks

### Filters

-   **`akamai_do_purge( $do_purge, $purge_params )`:**
    - `$do_purge` `bool`: Whether to trigger a purge on this update: ie the current admin menu setting.   
      `$purge_params` `array`: A hash of parameters with purge information. First and foremost is `$purge_params['ctx']`, with a mutable copy of the `Purge\Context`, but you can check for more params in [the codebase](https://github.com/theplayerstribune/wp-akamai/blob/mm/working/includes/purge/class-purge.php).
    - This filter can be used to short-circuit or force "purge on update". Example:

      ```php
      // Only allow purging when settings say so AND on production:
      \add_action( 'akamai_do_purge', 'purge_only_on_production' );
      function purge_only_on_production( $do_purge ) {
          return 'production' === getenv( 'WP_ENV' ) && $do_purge;
      }
      ```
- `akamai_purge_post_actions( $actions )`   
  `[ 'save_post', 'deleted_post', 'trashed_post', 'delete_attachment', 'future_to_publish' ]`
- `akamai_purge_term_actions( $actions )`   
  `[ 'edit_term', 'delete_term' ]`
- `akamai_purge_post_statuses( $statuses )`   
  `[ 'publish', 'trash', 'future', 'draft' ]`
- `akamai_purge_post_types( $types )`   
  `[ 'post', 'page' ]`
- `akamai_purge_taxonomies( $taxonomies )`   
  `[ ... all taxonomies ... ]`
- `akamai_purge_notice_failure( $message )`
- `akamai_purge_notice_success( $message )`

### Actions

- `akamai_pre_purge( $params )`
- `akamai_pre_purge_{$OBJECT_TYPE}( $params )`
- `akamai_post_purge( $response, $params )`
- `akamai_post_purge_{$OBJECT_TYPE}( $response, $params )`
