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

