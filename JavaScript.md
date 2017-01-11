#Basics
```js
var myString = "undefined";
var myNumber = 5;
var myBoolean = true;


// Print
console.log("Name: " + myString);
```
If instead of print you just want to save result use "return"

#Random
Random number between 0 and 1
```js
Math.random();
```

Random number between 0 and 50
```js
Math.random() * 50;
```

#Round down
```js
Math.floor();
```

#Comments
// Small comment
/* Long comment */

#If true
```js
var needCoffee = true;
if (needCoffee) {
    console.log('Finding coffee');
} else {
    console.log('Keep on keeping on!');
}
```

#Comparisons
"==="
"!=="

#Switch statement
For more readability with long else ifs

```js
var groceryItem = 'papaya';

switch (groceryItem) {
  case 'tomato':
    console.log('Tomatoes are $0.49');
    break;
  case 'lime':
    console.log('Limes are $1.49');
    break;
  case 'papaya':
    console.log('Papayas are $1.29');
    break;
  default:
    console.log('Invalid item');
    break;
}
```

#Functions
```js
var calculatorOn = false;

function pressPowerButton() {
  if (calculatorOn) {
    console.log('Calculator turning off.');
    calculatorOn = false;
  } else {
    console.log('Calculator turning on.');
    calculatorOn = true;
  }
}

pressPowerButton();
// Output: Calculator turning on.

pressPowerButton();
// Output: Calculator turning off.
```
