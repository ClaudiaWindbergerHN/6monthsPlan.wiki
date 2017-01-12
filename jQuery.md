#Call a function when the page is ready
```js
function main(){
}

$(document).ready(main);
```

#Define a variable and select a class
It is a common convention to name variables that hold jQuery selectors with a dollar sign $.
```js
  var $skillset = $(".skillset");
```

#Hide, show and toggle elements
```js
$('.my-selector').hide();
```

```js
$('.example-class').show();
```

```js
$('example-class').toggle();
```

#FadeIn elements
```js
$('.example-class').fadeIn(400);
```
Within fadeIn's parentheses, we can specify how long we want the fade to last in milliseconds. 400 (0.4secs) is the default.

#Click event
```js
$('.example-class').on('click', function() {
  // execute the code here when .example-class is clicked.
});
```

