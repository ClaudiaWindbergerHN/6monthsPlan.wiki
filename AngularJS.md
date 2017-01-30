AngularJS is a JavaScript framework for data driven coding - especially dynamic web apps and single page web apps
Makes it easy to build apps

#BASICS
##Include Angular
```html
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.4.8/angular.min.js"></script>
```

##Modules
A module contains the different components of an AngularJS app
```js
var app = angular.module("myApp", []);
```

##Directives
We use the ng-app directive to define the application scope.
```js
<body ng-app="myApp">
```
This tells AngularJS that the myApp module will live within the <body> element

##Controller
A controller manages the app's data. 
```js
app.controller('MainController', ['$scope', function($scope) { 
  $scope.title = 'Bla bla'; 
  $scope.promo = 'More bla bla'; 
  $scope.product = {
  	name: 'The Book of Trees', 
  	price: 19 
  }
}]);
```
Here we use the property title to store a string, and attach it to $scope.

Like ng-app, ng-controller is a directive that defines the controller scope. This means that properties attached to $scope in MainController become available to use within the div.
```js
<div class="main" ng-controller="MainController">
```

Advantage with repeat: whenever you add more elements in the controller it automatically adds it on the website

#ARRAYS (in controllers)
The property of a controller can also contain arrays
```js
  $scope.product = [ 
  { 
    name: 'The Book of Trees', 
    price: 19, 
    pubdate: new Date('2014', '03', '08'), 
    cover: 'img/the-book-of-trees.jpg' 
  }, 
  { 
    name: 'Program or be Programmed', 
    price: 8, 
    pubdate: new Date('2013', '08', '01'), 
    cover: 'img/program-or-be-programmed.jpg' 
  } 
]
```
Use the whole array in div
```html
<div ng-repeat="product in products" class="col-md-6"> 
```


#EXPRESSIONS
Are used to display values on the page that we defined in the controller before.
```js
<h1>{{ title }}</h1>
```

##Format the value of an expression
Format a number - to display currency
```html
{{ product.price | currency }}
```
Display a date
```
{{ product.pubdate | date }}
```
Display uppercase
```html
{{ product.name | uppercase }}
```

##Use the image of a controller
Especially handy if you repeat elements of an array
```html
<img ng-src="{{ product.cover }}">
```

#INTERACTIVE (ng-click)
##ng-click
We added the property likes to $scope.products and set it to 0. Now we want to increase the number each time the user clicks on it.
```js
$scope.plusOne = function(index) { 
  $scope.products[index].likes += 1; 
}; 
```
```html
<p class="likes" ng-click="plusOne($index)">{{product.likes}}</p>
```
The ng-click is a directive. When <p> is clicked, it tells to run the plusOne() function in the controller.

Advantage: The function in the controller updates the state of the data. The view automatically changes and displays the updated data. The page doesn't need to reload at any point.

#DIRECTIVES
So far we've repeated the properties for each product when defining it in the controller.
To avoid this we're using a seperate js file with directives
