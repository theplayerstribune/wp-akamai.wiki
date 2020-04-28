Beware! Do not add this plugin to a working sight without testing and seeing what headers it adds to your front end. How it integrates and emits headers (if any) have not been investigated. Since we believe it purges by permalink (in the default plugin), it may not affect these at all.

> _**NOTES:**   
> <br>Since we are using headless WordPress, I have skipped the process of adding the correct cache headers   (`Cache-Control` and `Edge-Cache-Tag`) to the WP front end. This could be accomplished in a straightforward way by copying the system used in the Fastly plugin, since the purge code will integrate with that for the most part._  
> <br>_— Philip (TPT)_