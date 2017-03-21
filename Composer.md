Now you can run `composer install` then `composer update` within your `./public_html directory`. This will install WordPress into the `./public_html/wp` directory and install plugins into the `./public_html/wp-content/plugins` directory.

The following default plugins will be installed:
- [wordpress-seo](https://wordpress.org/plugins/wordpress-seo/)
- [google-analytics-for-wordpress](https://wordpress.org/plugins/google-analytics-for-wordpress/)
- [redirection](https://wordpress.org/plugins/redirection/)
- [regenerate-thumbnails](https://wordpress.org/plugins/regenerate-thumbnails/)
- [akismet](https://wordpress.org/plugins/akismet/)

Once composer has completed installing WordPress and the default Plugins, change directories to `cd public_html/wp-content/themes/wp-foundation-six` then you can run `npm install` or `yarn`. This will install the node modules so that Gulp can run its tasks. Jump down to the Gulp Tasks section to learn more about the tasks.
