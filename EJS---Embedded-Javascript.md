# EJS - Templating Engine
* Full form - Embedded javascript

## Installation
* npm i -S ejs
```
var express = require('express');
var ejs = require('ejs');
var app = express();
app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views')); //optional
```

### Using Partial
* <% include path/filename %>

### Passing data to views
```
app.get('/', function(req, res) {
  var drinks = [
    {name: "Bloody Mary", drunkness: 3},
    {name: "Martini", drunkness: 5},
    {name: "Scotch", drunkness: 10}
  ];
  vat tagline = "Sample tagline to use on page";
  res.render('partial/index', {
    drinks: drinks,
    tagline: tagline
  })
})
```
* Using data in to view
```
//single variable
<h2><%= tagline %></h2>

//Looping over data
<ul>
  <% drinks.forEach(function(drink) { %>
    <li><%= drink.name %> - <%= drink.drunkness %></li>
  <% }); %>
</ul>
```
