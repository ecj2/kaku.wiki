# Templates
Kaku offers a relatively simple template system that allows blogs to look however you want them. Templates are composed of pure HTML, CSS, and (optionally) PHP and JavaScript. [Template-specific tags](https://github.com/ecj2/kaku/wiki/Tags#reserved-tags) are used to tell Kaku to generate special data in templates.

## Switching Templates
The template in which a blog currently uses can be changed to that of another template by editing the `template_name` tag in the admin panel. By default, the template name is "default". The name contained in the tag corresponds to the template's directory name located under the /templates/ directory.

## Template Anatomy
Templates are made up of six files (of any extension). These files are named `comment_block.*`, `latest.*`, `page.*`, `post_block.*`, `post.*`, and `range.*`; their purposes are listed below:

__comment_block.*__: Used to display comment extension at end of individual posts.

__latest.*__: Used to display latest posts and pagination links.

__page.*__: Used when viewing an individual page.

__post_block.*__: Used to display post sections on `latest.html` and `range.html`.

__post.*__: Used when viewing an individual post.

__range.*__: Used to display pagination links and posts by pagination range.

To understand how to write your own templates, please delve into the source code for the [default template](https://github.com/ecj2/kaku/tree/master/templates/default).

## Template-Specific Tags
Please refer to the [tags page](https://github.com/ecj2/kaku/wiki/Tags#reserved-tags).