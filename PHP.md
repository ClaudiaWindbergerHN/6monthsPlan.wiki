# INTRODUCTION
With php you can evaluate form data sent from a browser, build custom web content to serve the browser, talk to a database, and even send and receive cookies etc.

Why not using JavaScript? Because JS only runs in the browser and can only get information from the website. PHP is server based so has access to all information on the machine.

```HTML
<!DOCTYPE html>
<html>
	<head>
	</head>
	<body>
        <p>
          <?php
        
          ?>
        </p>   
	</body>
</html>
```

## Output
```PHP
    <?php
      echo "I'm learning PHP!";
    ?>
```

## + in JS = . in PHP
```PHP
<?php
   echo "Hello," . " " . "world" . "!";
?>
```

## Math
```PHP
<?php
  echo 5 * 7;
?>
```
You can also use comparison operators like <, !== etc.

**Note: needs spacing - 8 > 5 not 8>5**

## Variables
```PHP
$myName = "Beyonce";
$myAge = 32;
```

## Comments
```PHP
<?php
    // I'm a comment.
?>
```

# IF STATEMENTS
```php
<?php
  $name = "Edgar";

  if ($name == "Simon") {
    print "I know you!";
  }
  else {
    print "Who are you?";
  }
?>
```

# SWITCH STATEMENTS
```php
    <?php
    switch (2) {
        case 0:
            echo 'The value is 0';
            break;
        case 1:
            echo 'The value is 1';
            break;
        case 2:
            echo 'The value is 2';
            break;
        default:
            echo "The value isn't 0, 1 or 2";
    }
    ?>
```
Different cases, same output - don't add break:
```php
case 1:
case 2:
case 3:
    echo '$i is somewhere between 1 and 3.';
    break;
```

# ARRAYS
```php
      <?php
        $tens = array(10, 20, 30, 40, 50);
        $tens[2] = 5;
        echo $tens[2];
      ?>
```
Changes and prints 3rd number;

## Remove elements from array or whole array
```php
unset($array[2]);
unset($array);
```

# LOOPS
```php
<?php
for ($i = 0; $i < 10; $i++) {
    echo $i;
}
// echoes 0123456789
?>
```

## ForEach loops
Goes through every element of a list
```php
<?php
  $numbers = array(1, 2, 3);

  foreach($numbers as $item) {
      echo $item;
  }
?>
```
For each thing in $numbers, assign that thing temporarily to the variable $item.

## While loops
You don't know how many times you want to repeat the loop - will operate as long as condition is true
```php
while(cond) {
   // looped statements go here
}
```

## Do while loops
Code will be executed at least once - will be checked after
```php
<?php
$i = 0;
do {
    echo $i;
} while ($i > 0);
?>
```

