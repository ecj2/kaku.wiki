# Extensions
Extensions are special PHP objects which extend the functionality of Kaku. They can be used to hook into core functions and to manipulate [tags](https://github.com/ecj2/kaku/wiki/Tags).

## Replacing Tags
The methods `getTags()` and `getReplacements()` can be used to replace the value of [tags](https://github.com/ecj2/kaku/wiki/Tags) on a page.

```php
<?php

class TagExample {

  public function getTags() {

    return array(

      "blog_title"
    );
  }
  
  public function getReplacements() {

    return array(

      "Changed by Extension"
    );
  }
}

?>
```

The above reserves the tag "blog_title" and replaces it with "Changed by Extension". Any number of tags can be reserved and replaced by adding onto the respective return arrays.

## Communicating with the Database
Kaku uses [PDO](http://php.net/manual/en/book.pdo.php) to communicate with the database. To use PDO within an extension, the `setDatabaseHandle()` method must exist.

```php
<?php

class DatabaseExample {

  private $DatabaseHandle;
  
  public function setDatabaseHandle($handle) {

    $this->DatabaseHandle = $handle;
  }
}

?>
```

Once the database handle has been set, it can be used by calling `$this->DatabaseHandle` as an object.

## Using Hooks
Kaku offers a simple hooking API to allow for core functionalities to be manipulated and overwritten by extensions without having to hack the core itself. The method `manageHooks()` is used for managing hook actions.

```php
<?php

// Prevent direct access to this file. It's always a good idea
// to prevent these sort of files from being viewed directly.
if (!defined("KAKU_EXTENSION")) exit();

// This will appear as the name of the extension in the admin panel.
$name = "Post Smiley";

// The name of the extension does not matter. This extension could be
// named "EatPoop" and Kaku wouldn't mind.
class AppendSmiley {

  public function __construct() {

    // Even if it doesn't do anything, it's always a good idea to have
    // a constructor for your extensions.
  }

  public function manageHooks() {

    // This let's us access the Hook class.
    global $Hook;

    // Use a filter to pass the contents of a hook (post_body) to a
    // method (appendSmiley), manipulate said contents, and then
    // finally to return the newly manipulated contents back to the
    // hook for when $Hook->doAction() is called within Kaku.
    $Hook->addFilter(

      "post_body",

      $this,

      "appendSmiley"
    );
  }

  public function appendSmiley($callback) {

    // The callback variable contains the contents of the specified
    // action (in this case, "post_body").

    if (isset($_GET["post_url"])) {

      // Append a Unicode smiley emote to the end of post bodies on
      // individual post pages.
      return $callback . " &#128515;";
    }
    else {

      // To manipulate data on the index (latest posts), the
      // extension needs to return an array value.

      $post_bodies = array();

      foreach ($callback as $body) {

        // Cycle through each post body and append a Unicode smiley to
        // the end of each.

        $post_bodies[] = $body . " &#128515;";
      }

      return $post_bodies;
    }
  }
}

?>
```

The above appends a text smile face to the end of post titles when viewing a single post. For more on using hooks, please read the [Hooks](https://github.com/ecj2/kaku/wiki/Hooks) wiki page.