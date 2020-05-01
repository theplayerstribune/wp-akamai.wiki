```
// public function chunk_cache_tags( $cache_tags ) {
    //     $num = count( $cache_tags );
    //
    //     // Split keys for multiple requests if needed.
    //     if ( $num >= AKAMAI_MAX_HEADER_KEY_SIZE ) {
    //         $parts = $num / AKAMAI_MAX_HEADER_KEY_SIZE;
    //         $additional = ( $parts > (int) $parts ) ? 1 : 0;
    //         $parts = (int) $parts + (int) $additional;
    //         $chunks = ceil( $num / $parts );
    //         $cache_tags = array_chunk( $cache_tags, $chunks );
    //     } else {
    //         $cache_tags = [ $cache_tags ];
    //     }
    //
    //     return $cache_tags;
    // }

    // /**
    //  * ...
    //  *
    //  * @param  ... $options ...
    //  * @param  ... $post    ...
    //  * @return mixed|string|void
    //  */
    // public function get_purge_body( $options, $post ) {
    //     $baseUrl   = parse_url( get_bloginfo( 'wpurl' ), PHP_URL_PATH ) . '/';
    //     $permalink = get_permalink( $post->ID );
    //
    //     $objects = array(
    //         $this->get_item_url( $permalink ), // Post
    //     );
    //
    //     // TODO: fix me: create a purge front on URL setting and blah.
    //     $options['purge_front'] = true;
    //     if ( $options['purge_front'] ) {
    //         $objects[] = $baseUrl;
    //     }
    //
    //     if ( $options['purge_tags'] ) {
    //         $tags = get_the_tags( $post->ID );
    //         if ( $tags !== false && ! ( $tags instanceof WP_Error ) ) {
    //             foreach ( $tags as $tag ) {
    //                 $objects[] = $this->get_item_url( get_tag_link( $tag ) );
    //             }
    //         }
    //     }
    //
    //     if ( $options['purge_categories'] ) {
    //         $categories = get_the_category( $post->ID );
    //         if ( $categories !== false && ! ( $categories instanceof WP_Error ) ) {
    //             foreach ( $categories as $category ) {
    //                 $url       = $this->get_item_url( get_category_link( $category ) );
    //                 $objects[] = $url;
    //             }
    //         }
    //     }
    //
    //     if ( $options['purge_archives'] ) {
    //         $archive = get_month_link( get_post_time( 'Y', false, $post ), get_post_time( 'm', false, $post ) );
    //         if ( $archive !== false && ! ( $archive instanceof WP_Error ) ) {
    //             $objects[] = $this->get_item_url( $archive );
    //         }
    //     }
    //
    //     $data = array(
    //         'hostname' => $options['hostname'],
    //         'objects'  => $objects
    //     );
    //
    //     return wp_json_encode( $data );
    // }

    // /**
    //  * ...
    //  *
    //  * @since  0.7.0
    //  * @param  string       $url ...
    //  * @return mixed|string ...
    //  */
    // public function get_item_url( $url ) {
    //     $itemUrl = parse_url( $url, PHP_URL_PATH );
    //     if ( strpos( $url, '?' ) !== false ) {
    //         $itemUrl .= '?' . parse_url( $url, PHP_URL_QUERY );
    //     }
    //
    //     return $itemUrl;
    // }
```