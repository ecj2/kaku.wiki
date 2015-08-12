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

class HookExample extends Utility {

  private $DatabaseHandle;

  public function __construct() {

    // Always a good idea to have a constructor, even an empty one.
  }

  public function manageHooks() {

    // Get the Hook class.
    global $Hook;

    if (isset($_GET["post_url"])) {

      // Only manipulate post titles if viewing a single post.

      $callback_content = null;

      if ($Hook->hasAction("post_title")) {

        // Get the callback of the action from the previous extension
        // (if applicable).
        $callback_content = $Hook->getCallback("post_title");
      }

      $Hook->addAction(

        "post_title",

        $this,

        "manipulatePostTitle",

        $callback_content
      );
    }
  }

  public function setDatabaseHandle($handle) {

    $this->DatabaseHandle = $handle;
  }

  public function manipulatePostTitle($callback_content = null) {

    if ($callback_content == null) {

      echo "No callback.<br>";

      // Get the post title, since no prior extension has used it before.
      $title = $this->getPostTitle();

      // Add a smile to the end of the post title.
      return $title . " :)";
    }
    else {

      echo "Callback!!<br>";

      // Add a smile to the end of the post title.
      // The post title contents comes from a prior extension.
      return $callback_content . " :)";
    }
  }

  private function getPostTitle() {

    // Select the post title;
    $statement = "

      SELECT title
      FROM " . DB_PREF . "posts
      WHERE url = ?
    ";

    $query = $this->DatabaseHandle->prepare($statement);

    // Prevent SQL injections.
    $query->bindParam(1, $_GET["post_url"]);

    $query->execute();

    if (!$query || $query->rowCount() == 0) {

      // Query failed or post title does not exist.
      Utility::displayError("failed to select post title");
    }

    // Fetch the result as an object.
    $result = $query->fetch(PDO::FETCH_OBJ);

    // Get the post title.
    return $result->title;
  }
}

?>
```

The above appends a text smile face to the end of post titles when viewing a single post.