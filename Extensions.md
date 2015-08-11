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

Below is an example of using the hooks API to append a smile to the bottom of each page's body:

```php
<?php

class AppendSmile {

  private $DatabaseHandle;

  public function __construct() {

    //
  }

  public function manageHooks() {

    global $Hook;

    if (isset($_GET["page_url"])) {

      $Hook->addAction(

        "page_body",

        $this,

        "appendSmile"
      );
    }
  }

  public function appendSmile() {

    // Select the page body.
    $statement = "

      SELECT body
      FROM " . DB_PREF . "pages
      WHERE url = ?
    ";

    $query = $this->DatabaseHandle->prepare($statement);

    // Prevent SQL injections.
    $query->bindParam(1, $_GET["page_url"]);

    $query->execute();

    if (!$query || $query->rowCount() == 0) {

      // Query failed or returned zero rows.
      echo "FAIL";
    }

    // Fetch the result as an object.
    $result = $query->fetch(PDO::FETCH_OBJ);

    $body = $result->body;

    // Append smile to page body.
    $body .= " :)";

    return $body;
  }

  public function setDatabaseHandle($handle) {

    $this->DatabaseHandle = $handle;
  }
}

?>
```

You can also pass a fourth argument to `addAction()` for passing arguments to the specified method.

Check out [hooks.php](https://github.com/ecj2/kaku/blob/master/includes/classes/hook.php) to view the hooks class in its entirety.