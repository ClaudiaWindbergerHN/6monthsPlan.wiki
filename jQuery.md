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

##Toggle a class
Second selector doesn't have a "." or "#"
```js
$('.example-class').toggleClass('active')
```

##SlideToggle
Animates the entry
```js
$('.example-class').slideToggle(400);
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

#This
We can select the specific element we clicked on with the jQuery selector $(this).
```js
$('.example-class').on('click', function() {
  $(this).toggleClass('active');
});
```

#Next
Select elements that are next to another element. Hide item two when clicking on item one:
```html
<div class='item-one'> ... </div>
<div class='item-two'> ... </div>
```
```js
$('.item-one').next().hide();
```

#Change text of an element
```js
$('.my-selector').text('Hello world!');
```


