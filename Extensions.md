# Extensions
Extensions are special PHP objects which extend the functionality of Kaku. They can be used to hook into core functions and to manipulate [tags](https://github.com/ecj2/kaku/wiki/Tags).

## File Structure
Extensions are stored under `/extensions` in their own directories. Within an extension's directory, a single PHP file must exist with the same name as the directory.

For example, if you were to create an extension which appends a smiley face to the end of posts, you would create a directory called "append_smiley"; then, within said directory, you would create "append_smiley.php" to act as the extension's entry point.

Example structure:
```.
├── extensions
│   ├── append_smiley
│   │   └── append_smiley.php
```

Note: append_smiley.php would contain a class, as all Kaku extensions are classes. The class name does not matter though.

## Extension Skeleton
Here is the basic makeup of an extension.

```php
<?php

if (!defined("KAKU_ACCESS")) {

  // Deny direct access to this file.
  exit();
}

// Give the class a name and extend the Extensions class.
// The name of the extension does not have to match the file name.
// Try to make the extension a unique name though, to avoid conflicts.
class Untitled extends Extension {

  public function __construct() {

    // Give the extension a name.
    // This will appear in the extensions page in the admin panel.
    Extension::setName("Untitled Extension");

    // Do the rest of your code here.
    // The constructor is the entry point for extensions.
  }
}

?>
```

## Communicating with the Database
Kaku uses a global database class that wraps around [PDO](http://php.net/manual/en/book.pdo.php) to communicate with the database.

```php
class Untitled extends Extension {

  public function __construct() {

    Extension::setName("Untitled Extension");

    // Interface with PDO directly using the getHandle() method.
    $Handle = $GLOBALS["Database"]->getHandle();

    // Through $Handle, you can access all of PDO's methods,
    // like query() and prepare().
    $Query = $Handle->query("SELECT something FROM some_table");
  }
}
```

Refer to [PDO's documentation](http://php.net/manual/en/book.pdo.php) for all its uses.

## Using Hooks
Kaku offers a simple hooking API to allow for core functionalities to be manipulated and overwritten by extensions without having to hack the core itself. Here is an example of hooking into the `blog_title` tag.

```php
class Untitled extends Extension {

  public function __construct() {

    Extension::setName("Untitled Extension");

    $GLOBALS["Hook"]->addFilter(

      "blog_title", // The name of the tag you want to manipulate.

      $this, // The object that will handle the manipulation (this one).

      "scrambleBlogTitle" // The method that will handle manipulation.
    );
  }

  // This method will handle manipulating the "blog_title" tag. This is known
  // as the filter method, as it will handle applying the filter to the
  // "blog_title" tag. Filter methods must always be public. A "callback" is
  // passed to the filter method; this "callback" contains the contents
  // already stored in "blog_title".
  public function scrambleBlogTitle($callback) {

    // Return the contents of "blog_title", but scrambled.
    // Filter methods must always return something.
    return str_shuffle($callback);
  }
}
```

The above code scrambles the blog title by shuffling its contents. Assuming that the blog's title is "Bob's Bakery", for example, the extension may output "srao eByB'kb". For more on using hooks, please read the [Hooks](https://github.com/ecj2/kaku/wiki/Hooks) wiki page.

## Append Smiley Extension
Now let's put all that we've learned together by making the "append smiley" extension described in the file structure portion of this page.

```php
<?php

if (!defined("KAKU_ACCESS")) {

  // Deny direct access to this file.
  exit();
}

class AppendSmiley extends Extension {

  public function __construct() {

    Extension::setName("Append Smiley");

    $GLOBALS["Hook"]->addFilter(

      "post_body",

      $this,

      "appendSmileyFaces"
    );
  }

  public function appendSmileyFaces($callback) {

    // Check whether the current page is a single post or a bunch of posts.
    if (isset($_GET["post"])) {

      // Viewing a single post (not on the index or by range).

      // Return the contents of callback (the post body) and add a smiley face
      // to the end.
      return $callback . " :)";
    }
    else {

      // Viewing either the index of posts by range.

      // Create a bodies array. Since we're viewing multiple posts, we'll have
      // to work with arrays, as $callback is now assumed to be an array. The
      // $bodies array will store the manipulated values in $callback.
      $bodies = [];

      foreach ($callback as $body) {

        // Cycle through each post body as a single $body variable.

        // Add the current body plus the smiley face to the $bodies array.
        $bodies[] = $body . " :)";
      }

      // Return the bodies array. Since $callback is an array when dealing
      // with multiple bodies, we must return an array.
      return $bodies;
    }
  }
}

?>
```