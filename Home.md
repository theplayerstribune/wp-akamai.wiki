![](https://github.com/theplayerstribune/wp-akamai/raw/mm/working/assets/banner-1544x500.jpg)

This is a fork for MinuteMedia properties currently on WordPress that need to use the Akamai CDN network.

Since the standard plugin also doesn't allow for Cache Tags, this fork has been updated to handle that technology, largely copying the format used by [Fastly's WP Plugin](https://github.com/fastly/WordPress-Plugin) (which calls their tag-caching/purging system "Surrogate Keys").

Pages here are created to explain the changes integrated into the (default) [`mm/working` branch](https://github.com/theplayerstribune/wp-akamai/tree/mm/working), as distinct from the default capabilities of the original plugin.

Each page explains a little about the given action, and documents customization hooks (filters and actions):

> 1.  **[Admin and Settings](https://github.com/theplayerstribune/wp-akamai/wiki/Admin-and-Settings)**
> 2.  [Global Functions](https://github.com/theplayerstribune/wp-akamai/wiki/Globally-defined-Functions)
> 3.  [Emitting Cache Headers](https://github.com/theplayerstribune/wp-akamai/wiki/Emitting-Cache-Headers)
> 4.  [Purging](https://github.com/theplayerstribune/wp-akamai/wiki/Purging)
> 5.  [Cache Tags](https://github.com/theplayerstribune/wp-akamai/wiki/Cache-Tags)