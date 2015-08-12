# Extensions

Extensions are PHP files that hook into core system calls and extend the usage of [tags](https://github.com/ecj2/kaku/wiki/Tags).

## Class Structure

Extensions are defined as classes. The basic structure of an extension manipulating tags is as follows:

```php
<?php

class ExampleClass {
  
  public function getTags() {
    
    return array(
      
      "the_tag_you_want_to_replace"
    );
  }
  
  public function getReplacements() {
    
    return array(
      
      "The replacement for said tag"
    );
  }
}

?>
```

As can be inferred from above, an extension requires only two methods to exist: `getTags()` and `getReplacements()`. The method `getTags()` returns an array of the tag titles the extension wishes to seize, and `getReplacements()` returns an array for what the tags should be replaced with.

## Talking to the Database

Kaku uses [PDO](http://php.net/manual/en/book.pdo.php) to communicate with the database. It's an object-oriented approach to database communication, and is not dependent solely upon one API. This means that one is not limited to using only MySQL; other SQL systems can be used.

To use PDO in an extension, the `setDatabaseHandle()` method must exist. See below for an example:

```php
<?php

class ExampleClass {
  
  private $DatabaseHandle;
  
  public function getTags() {
    
    return array(
      
      "the_tag_you_want_to_replace"
    );
  }
  
  public function getReplacements() {
    
    return array(
      
      "The replacement for said tag"
    );
  }
  
  public function setDatabaseHandle($handle) {
    
    $this->DatabaseHandle = $handle;
  }
}

?>
```

Once an extension has access to the database, queries can be performed by calling `$this->DatabaseHandle->query()`. Please note that you are not limited to what the class or database handle variables are called; you can call those whatever you please.

## Using Hooks

To take control of core system routines without hacking the core itself, you can use the hooks API.

The basic API consists of two methods: `addAction()` and `doAction()`. Arguments for `addAction()` are the name of the action you wish to seize, the name of the object which will perform the action, and finally the name of the object's method that will actually do all of the heavy lifting. `doAction()` takes the name of the action, and contains the return value of `doAction()`.

Below is an example of using the hooks API to convert new lines within post bodies to HTML <br> tags:

```php
<?php

class ConvertNewLines extends Utility {

  private $DatabaseHandle;

  public function __construct() {

    // Always a good idea to have a constructor, even an empty one.
  }

  public function manageHooks() {

    global $Hook;

    $callback_content = null;

    if ($Hook->hasAction("post_body")) {

      // Get the contents of the post_body from the previous
      // extension.
      $callback_content = $Hook->getCallback("post_body");

      // Remove the previous action on the post_body hook so this
      // extension can overwrite it.
      $Hook->removeAction("post_body");
    }

    $Hook->addAction(

      "post_body",

      $this,

      "convertNewLines",

      $callback_content
    );
  }

  public function convertNewLines($callback_content = null) {

    $search[] = "^\n^";

    $replace[] = "<br>";

    if (isset($_GET["post_url"])) {

      if ($callback_content == null) {

        // Get the post body and convert new lines to HTML line breaks.
        return preg_replace($search, $replace, $this->getPostBody());
      }
      else {

        // Convert new lines to HTML line breaks within the callback content.
        return preg_replace($search, $replace, $callback_content);
      }
    }
    else {

      // Replace new lines on latest posts and posts by page ranges.

      $bodies = null;

      if ($callback_content == null) {

        foreach ($this->getPostBody() as $body) {

          // Get the post bodies and convert new lines to HTML line breaks.
          $bodies[] = preg_replace($search, $replace, $body);
        }
      }
      else {

        foreach ($callback_content as $body) {

          // Convert new lines to HTML line breaks within the callback content.
          $bodies[] = preg_replace($search, $replace, $body);
        }
      }

      return $bodies;
    }
  }

  public function setDatabaseHandle($handle) {

    $this->DatabaseHandle = $handle;
  }

  private function getPostBody() {

    if (isset($_GET["post_url"])) {

      // Select post body.
      $statement = "

        SELECT body
        FROM " . DB_PREF . "posts
        WHERE url = ?
      ";

      $query = $this->DatabaseHandle->prepare($statement);

      // Prevent SQL injections.
      $query->bindParam(1, $_GET["post_url"]);

      $query->execute();

      if (!$query || $query->rowCount() == 0) {

        // Query failed or post body does not exist.
        Utiltiy::displayError("failed to select post body");
      }

      // Fetch result as an object.
      $result = $query->fetch(PDO::FETCH_OBJ);

      // Get post body.
      return $result->body;
    }
    else {

      // Select posts per page.
      $statement = "

        SELECT body
        FROM " . DB_PREF . "tags
        WHERE title = 'posts_per_page'
      ";

      $query = $this->DatabaseHandle->query($statement);

      if (!$query || $query->rowCount() == 0) {

        // Query failed or post body does not exist.
        Utiltiy::displayError("failed to select posts per page");
      }

      // Fetch result as an object.
      $result = $query->fetch(PDO::FETCH_OBJ);

      // Get posts per page.
      $posts_per_page = $result->body;

      if (isset($_GET["page_number"])) {

        // Viewing posts by a page range.

        $offset = $posts_per_pages * ($_GET["page_number"] - 1);

        // Select post body.
        $statement = "

          SELECT body
          FROM " . DB_PREF . "posts
          ORDER BY id DESC
          LIMIT {$posts_per_page}
          OFFSET {$offset}
        ";
      }
      else {

        // Viewing latest posts on the index.

        // Select post body.
        $statement = "

          SELECT body
          FROM " . DB_PREF . "posts
          ORDER BY id DESC
          LIMIT {$posts_per_page}
        ";
      }

      $query = $this->DatabaseHandle->query($statement);

      if (!$query || $query->rowCount() == 0) {

        // Query failed or post body does not exist.
        Utiltiy::displayError("failed to select post body");
      }

      $bodies = null;

      // Fetch result as an object.
      while ($result = $query->fetch(PDO::FETCH_OBJ)) {

        // Get post body.
        $bodies[] = $result->body;
      }

      return $bodies;
    }
  }
}

?>
```

You can also pass a fourth argument to `addAction()` for passing arguments to the specified method.

Check out [hooks.php](https://github.com/ecj2/kaku/blob/master/includes/classes/hook.php) to view the hooks class in its entirety.