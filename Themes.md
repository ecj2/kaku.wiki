# Themes
Kaku offers a relatively simple theme system that allows blogs to look however you want them. Themes are composed of pure HTML, CSS, and (optionally) JavaScript. In lieu of PHP, [theme-specific tags](https://github.com/ecj2/kaku/wiki/Tags#reserved-tags) are used.

## Switching Themes
The theme in which a blog currently uses can be changed to that of another theme by editing the `theme_name` tag in the admin panel. By default, the theme name is "default". The name contained in the tag corresponds to the theme's directory name located under the /content/themes/ directory.

## Theme Anatomy
Themes are made up of six HTML files. These files are named `comment_block.html`, `latest.html`, `page.html`, `post_block.html`, `post.html`, and `range.html`; their purposes are listed below:

__comment_block.html__: Used to display comment extension at end of individual posts.

__latest.html__: Used to display latest posts and pagination links.

__page.html__: Used when viewing an individual page.

__post_block.html__: Used to display post sections on `latest.html` and `range.html`.

__post.html__: Used when viewing an individual post.

__range.html__: Used to display pagination links and posts by pagination range.

To understand how to write your own themes, please delve into the source code for the [default theme](https://github.com/ecj2/kaku/tree/master/content/themes/default).

## Theme-Specific Tags
Please refer to the [tags page](https://github.com/ecj2/kaku/wiki/Tags#reserved-tags).