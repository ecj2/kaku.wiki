# Tags

Tags are special bits of data that, when placed on a page, are dynamically replaced with the body content of the corresponding tag residing within the database.

## Syntax

The syntax of a tag is `{%tag_title%}`, where `tag_title` is the literal title of the given tag residing within the database. Tags can be placed in theme files, post titles, post bodies, page titles, page bodies, and even within the bodies of other tags.

## Evaluating Sources

Tags can be set to be evaluated as if raw PHP code by checking the "Evaluate as PHP Code" check box within the admin panel. Tags that are checked to be evaluated are passed through PHP's `eval()` function, and must include a return statement, or else error messages will appear.

Evaluating a tag can be especially useful for including small snippets of PHP code on the fly. However, for larger, more complex code, it is suggested that [extensions](https://github.com/ecj2/kaku/wiki/Extensions) be used instead.

## Example Usage

Let's say you have a tag entitled "favorite_color" with a body of "blue". Should you write "My favorite color is {%favorite_color%}" in a post, for example, Kaku will replace "{%favorite_color%}" with "blue".

If down the line you decide that your new favorite color is green, all you would have to do would be to edit the tag in the admin panel, and wherever the tag is called will be updated to now read "green".

## Reserved Tags

There are several reserved tags that are controlled by the internal system. Such tags and their purposes are listed below.

**post_title**: Get the title of a post.

**post_body**: Get the body of a post.

**post_description**: Get the description of a post

**post_relative_epoch**: Get the relative difference in time between when a post was written and now.

**post_absolute_epoch**: Get the absolute date and time of when a post was written.

**post_date_time_epoch**: Get the date time string of a post to be used with `<time>`'s `datetime` attribute.

**post_author**: Get the name of the user who wrote a post.

**post_url**: Get the URL of a post.

**post_keywords**: Get an unordered list containing links to search keywords belonging to a post.

**page_title**: Get the title of a page.

**page_body**: Get the body of a page.

**page_description**: Get the description of a page.

**page_url**: Get the URL of a page.

**navigation_items**: Get an unordered list with items containing navigational links.

**head_content**: To be used by extensions to add content to the head section of a document.

**body_content**: To be used by extensions to add content to the head section of a document.

**latest_posts**: To be used on latest.html to display the most recent posts. Each post block is populated from the markup found within post_block.html.

**comments**: Get the markup contents of comment_block.html.

**posts_range**: Get latest posts in pagination format, where each post block is made up of the contents of post_block.html.

**comment_source**: Get the source of comments. By default, the Disqus extension uses this.