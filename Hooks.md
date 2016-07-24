# Hooks
Kaku offers a simple hook API to aid in writing extensions. A hook is a special method which allows an extension to hook into the core of Kaku.

## Actions
At various points during execution, actions are called internally to allow extensions to hook into particular bits of data. An action is essentially Kaku telling extensions "you can change this data".

Actions can be added and removed by calling `addAction()` and `removeAction()` respectively. See examples below.

```php
global $Hook;

// Add an action named "action_name", and set its contents
// to the return value of $ObjectName->methodName().
$Hook->addAction(

  "action_name",
  
  $ObjectName,
  
  "methodName"
);
```

```php
global $Hook;

// Remove the action named "action_name".
$Hook->removeAction("action_name");
```

Do note that the hook class is global, and can be used within any scope by either writing `global $Hook` or by prefixing methods with `$GLOBALS["Hook"]`.

One can use `doAction()` to get the return value of a given action.

```php
global $Hook;

// Get a post's body.
$post_body = $Hook->doAction("post_body");
  
// Display post body on page.
echo $post_body;
```

One is not likely to need to use the action methods. Instead, most extensions will use filters instead.

# Filters
Filters are methods which take the value of a hook and manipulate it somehow. See example using a class below.

```php
class FilterExample extends Extension {
  
  public function __construct() {

    Extension::setName("Example Extension");
    
    $GLOBALS["Hook"]->addFilter(

      "blog_title",

      $this,

      "scrambleBlogTitle"
    );
  }
    
  public function scrambleBlogTitle($callback) {
      
    return str_shuffle($callback);
  }
}
```

The above adds a filter to the hook named "blog_title" and scrambles its string value ("My Title" becomes "elT iytm", for example).

Please refer to the [extensions](https://github.com/ecj2/kaku/wiki/Extensions) wiki page for more information on writing extensions.