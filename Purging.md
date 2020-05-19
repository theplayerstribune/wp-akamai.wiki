...

[&lt;&nbsp; Back to home](https://github.com/theplayerstribune/wp-akamai/wiki)

## Hooks

### Filters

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

### Short-circuiting purge based on environment or other factors

Updates include a filter, `akamai_do_purge`, that you can hook in to in order to not send a purge request. For example:

```php
function purge_only_on_production() {
    return 'production' === getenv( 'WP_ENV' );
}
\add_filter( 'akamai_do_purge', 'purge_only_on_production' );
```

The filter's signature is:

```php
$do_purge = \apply_filters( 'akamai_do_purge', true, $action, $item_type, $item, $cache_tags, $purge_type );
```