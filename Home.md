This is a fork for MinuteMedia properties currently on WordPress that need to use Akamai CDN network.

Since the standard plugin also doesn't allow for Cache Tags, this fork has been updated to handle that technology, largely copying the format used by [Fastly's WP Plugin](https://github.com/fastly/WordPress-Plugin) (which calls their tag-caching/purging system "Surrogate Keys").

Pages here are created to explain the changes integrated into the (default) [`mm/working` branch](https://github.com/theplayerstribune/wp-akamai/tree/mm/working), as distinct from the default capabilities of the original plugin.

Each page explains a little about the given action, and documents customization hooks (filters and actions). A good place to start is [Admin and Settings](https://github.com/theplayerstribune/wp-akamai/wiki/Admin-and-Settings), detailing the updated admin menu pictured below:

<center>
<img src="https://user-images.githubusercontent.com/11182894/82369653-3b91a400-99cc-11ea-991e-522606732d9b.png" width="400">
</center>