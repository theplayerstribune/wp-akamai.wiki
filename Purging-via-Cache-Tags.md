TBD.

- filters: 
  - `akamai_purge_post_actions` (`[ 'save_post', 'deleted_post', 'trashed_post', 'delete_attachment', 'future_to_publish' ]`)
  - `akamai_purge_post_statuses` (`[ 'publish', 'trash', 'future', 'draft' ]`)
- TODO filter: `akamai_purge_term_statuses` (`[ ??? ]`)

### Short-circuiting purge based on environment or other factors

Updates include a filter, `do_akamai_purge`, that you can hook in to in order to not send a purge request. For example:

```php
function purge_only_on_production() {
    return 'production' === getenv( 'WP_ENV' );
}
\add_filter( 'do_akamai_purge', 'purge_only_on_production' );
```

The filter's signature is:

```php
$do_purge = \apply_filters( 'do_akamai_purge', true, $array_of_tags_to_purge );
```