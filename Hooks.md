# Hooks
Kaku offers a simple hook API to aid in writing extensions. A hook is a special method which allows an extension to hook into the core of Kaku.

## Actions
At various points during execution, actions are called internally to allow extensions to hook into particular bits of data. An action is essentially Kaku telling extensions "you can change this data".

Actions can be added and removed by calling `addAction()` and `removeAction()` respectively. See examples below.

```php
<?php

global $Hook;

// Using an object:

$Hook->addAction(

  "action_name",
  
  $ObjectName,
  
  "methodName",
  
  $optional_arguments
);

// Using a string:

$Hook->addAction(

  "action_name",
  
  "string_value"
);

?>
```

```php
<?php

global $Hook;

$Hook->removeAction("action_name");

?>
```

Do note that the hook class is global, and can be used within any scope by either writing `global $Hook` or by prefixing methods with `$GLOBALS["Hook"]`.

One can use `hasAction()` and `doAction()` to check if an action exists and to get the return value of an action respectively.

```php
<?php

global $Hook;

if ($Hook->hasAction("post_body")) {
  
  // Get a post's body.
  $post_body = $Hook->doAction("post_body");
  
  // Display post body on page.
  echo $post_body;
}

?>
```

One is not likely to need to use the action methods. Instead, most extensions will use filters instead.

# Filters
Filters are methods which take the value of a hook and manipulate it somehow. See example using a class below.

```php
<?php

class FilterExample {
  
  public function manageHooks() {
    
    global $Hook;
    
    if ($Hook->hasAction("blog_title")) {
      
      $Hook->addFilter(
      
        "blog_title",
        
        $this,
        
        "scrambleBlogTitle"
      );
    }
    
    public function scrambleBlogTitle($callback) {
      
      return str_shuffle($callback);
    }
  }
}

?>
```

The above adds a filter to the hook named "blog_title" and scrambles its string value ("My Title" becomes "elT iytm", for example).

When used within a class, filter methods must be called within `manageHooks()`. Filters _can_ be used elsewhere, but it is not suggested to do so. Using filters outside of `manageHooks()` can lead to security issues.

# Example Extension
To demonstrate how to use filters in a real world setting, observe the following:

```php
<?php

class AppendSmiley {

  public function __construct() {

    //
  }

  public function manageHooks() {

    global $Hook;
    
    $Hook->addFilter(

      "post_body",

      $this,

      "appendSmiley"
    );
  }

  public function appendSmiley($callback) {

    if (isset($_GET["post_url"])) {

      return $callback . " &#128515;";
    }
    else {

      $post_bodies = array();

      foreach ($callback as $body) {

        $post_bodies[] = $body . " &#128515;";
      }

      return $post_bodies;
    }
  }
}

?>
```

The above extension appends a Unicode smiley face to the end of post bodies.