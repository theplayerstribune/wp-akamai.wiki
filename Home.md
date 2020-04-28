This is a fork for MinuteMedia properties currently on WordPress that need to use Akamai CDN network.

Since the standard plugin also doesn't allow for Cache Tags, this fork has been updated to handle that technology, largely copying the format used by [Fastly's WP Plugin](https://github.com/fastly/WordPress-Plugin) (which calls their tag-caching/purging system "Surrogate Keys").

Pages here are created to explain the changes integrated into the `mm/working` branch, as distinct from the default capabilities of the original plugin.