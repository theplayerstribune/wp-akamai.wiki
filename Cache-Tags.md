Cache tags are the way to disassociate specific request URLs that are cached by Akamai and the underlying purge behavior of a site. By attaching various tags (in other contexts or systems, these are often known as *surrogate keys*) to a cached request via the Akamai-respected header `Edge-Cache-Tag`, you can purge this page by requesting a purge of any of its tags.

Therefore tags are handled in the plugin in one of two ways:

- **emitted tags**: tags generated as part of the process of serving a page, ie they are "emitted" (sent) in the `Edge-Cache-Tag` header and stored in the Akamai caching layer;
- **purge tags**: tags that are being sent as part of a purge request to the [Akamai Fast Purge v3 API](https://learn.akamai.com/en-us/webhelp/fast-purge/fast-purge/GUID-3A497865-28DF-4CAB-A507-F588F21368F8.html).

> *Note: while there are a few ways to purge content on Akamai, the plugin currently only supports purging via cache tags.*

You can set general rules for [emitting tags](https://github.com/theplayerstribune/wp-akamai/wiki/Emitting-Cache-Headers) or [purging](Purging) in the [Admin and Settings](https://github.com/theplayerstribune/wp-akamai/wiki/Admin-and-Settings#cache-options) menu, but there are also a number of hooks for managing what tags get emitted on a given page, or what tags are included in an automatic "purge on update."

[&lt;&nbsp; Back to home](https://github.com/theplayerstribune/wp-akamai/wiki)

## Hooks

### Filters

- `akamai_tags_code( $code, $description )`

#### Emitted Tags

- `akamai_tags_emit_always( $tags, $ct )`
- `akamai_tags_emit_post_self( $tags, $post, $ct )`
- `akamai_tags_emit_post_related_posts( $tags, $post, $ct )`
- `akamai_tags_emit_post_related_terms( $tags, $post, $ct )`
- `akamai_tags_emit_post_related_authors( $tags, $post, $ct )`
- `akamai_tags_emit_post( $tags, $post, $ct )`
- `akamai_tags_emit_term_self( $tags, $post, $ct )`
- `akamai_tags_emit_term_ancestor_terms( $tags, $term, $ct )`
- `akamai_tags_emit_term_related_posts( $tags, $term, $ct )`
- `akamai_tags_emit_term( $tags, $term, $ct )`

#### Purge Tags

- `akamai_tags_purge_always( $tags, $ct )`
- `akamai_tags_purge_post_self( $tags, $post, $ct )`
- `akamai_tags_purge_post_related_posts( $tags, $post, $ct )`
- `akamai_tags_purge_post_related_terms( $tags, $post, $ct )`
- `akamai_tags_purge_post_related_authors( $tags, $post, $ct )`
- `akamai_tags_purge_post( $tags, $post, $ct )`
- `akamai_tags_purge_term_self( $tags, $post, $ct )`
- `akamai_tags_purge_term_ancestor_terms( $tags, $term, $ct )`
- `akamai_tags_purge_term_related_posts( $tags, $term, $ct )`
- `akamai_tags_purge_term( $tags, $term, $ct )`