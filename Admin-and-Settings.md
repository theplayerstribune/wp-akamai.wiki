## Akamai for WP

When the plugin is activated, and the user is logged on to the WP Admin interface with sufficient capabilites, you should see a new menu in your navigation: **Akamai for WP**. This menu is a single page that includes all of the current settings and keys to run the Akamai WP plugin. The sections include:

<img src="https://user-images.githubusercontent.com/11182894/82369653-3b91a400-99cc-11ea-991e-522606732d9b.png" width="600">

### API Credentials

In this section you can set your API credentials. You can use the "Verify Credentials" button to ensure you have entered them correctly even before saving, avoiding lots of do-overs.

### General Settings

Use this section for, as the name implies, general settings! Read the descriptions for more info. **Public Hostname** is not hooked up to anything yet, but **Unique Site Code** *must* be set. The debug mode options are useful for getting more information about how the plugin is working.

### Cache Options

This section includes settings around "emitting" (or sending) headers that Akamai understands: both the `Cache-Control` header (which Akamai can use for its own settings, pass thru, &c) and the `Edge-Cache-Tag` header (necessary for purging with cache tags). This section should probably include a lot more options, but for now all customization must be done via filter hooks. These hooks are detailed in the [Emitting Cache Headers](https://github.com/theplayerstribune/wp-akamai/wiki/Emitting-Cache-Headers) and [Cache Tags](https://github.com/theplayerstribune/wp-akamai/wiki/Cache-Tags) sections of the Wiki.

### Purge Options

This section includes settings around purging content via the Akamai Control Center PHP client. For the moment there are some guardrails on what options you can choose, due to time restrictions (specifically, we are only purging via cache tags). There are a fair number of hooks to customize purging, especially via cache tags. These hooks are detailed in the [Purging](https://github.com/theplayerstribune/wp-akamai/wiki/Purging) section of the Wiki.

### Purge Requests *(Not Implemented)*

This section will allow the user to send purge requests to Akamai directly using the PHP client. The requests will be by URL, cache tag(s), or the Akamai CP (content-provider) code for purging all, according to the current settings for Purge Network and Purge Type. This is not implemented currently due to time constraints, but would be nice! :)

## Hooks

### Filter Hooks

-   **`akamai_settings_to_validate( $settings, $admin )`:**
    - `$settings` `[string=>string]`: The updated list of settings sent in the POST request. The returned list is forwarded to validation.   
      `$admin` `Akamai\WordPress\Admin\Admin`: The admin singleton instance, which you can use to set your own, custom errors, warnings or notices.
    - This filter can be used to channel / enforce rules or restrictions on settings without having to edit the settings page manually, or to add extra validation. Example:

      ```php
      \add_filter( 'akamai_settings_to_validate', 'disallow_delete_purges', 10, 2 );
      function disallow_delete_purges( $settings, $admin ) {
          if ( isset( $settings['purge-type'] ) && 'delete' === $settings['purge-type'] ) {
              $settings['purge-type'] = 'invalidate';
              $admin->add_settings_error( 'disallow-delete', 'May not set purge type to "delete".', 'warning' );
          }
          return $settings;
      }
      ```

### Action Hooks

-   **`akamai_settings_page_template( $admin )`:**  
    - `$admin` `Akamai\WordPress\Admin\Admin`: The admin singleton instance, which you can use to reference the inner workings of the plugin, esp via `$admin->plugin`.
    - This action is fired at the end of templating the settings page. More "settings" can be added here, and then handled in the `akamai_settings_to_validate` filter, though this would all be a lot of work to avoid having to create a PR for some extended functionality! Example:

      ```php
      $your_ctx = $this;
      \add_action( 'akamai_settings_page_template', 'include_section' );
      function include_section() use ( $your_ctx ) {
          $current = $your_ctx->get_new_setting();
          <?php 
          <h3><span><?php esc_attr_e( 'Some New Settings Section', 'wp_admin_style' ); ?></span></h3>
          <table class="form-table">
              <tbody>
              <tr>
                  <th scope="row"><label for="new-setting">New Setting</label></th>
                  <td><input type="text" id="new-setting" name="new-setting" value="<?= $current ?>"/></td>
              </tr>
              </tbody>
          </table>
          ?>
      }
      ```

***[&lt; &nbsp; Back to home](https://github.com/theplayerstribune/wp-akamai/wiki)***