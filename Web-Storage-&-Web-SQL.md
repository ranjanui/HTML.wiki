# Web Storage & Web SQL

## Web Storage
* Cookies are included with every HTTP request, so it may cause slowing down the application
* Cookies are limited to 4Kb of data 

* Web Storage API Provide a mechanism by which a browser can stores data in key value pairs.
* 2 Mechanism -> Session Storage & Local Storage
* **sessionStorage:** maintains a separate storage area for each given origin, that is available for the duration of the page session. 

* **localStorage:** does the same thing but it persists even after the browser is closed
* two properties added to window object - window.localStorage and window.sessionStorage

* localStorage:
```
localStorage.prop = "val"; //setting value
localStorage.length

//methods
localStorage.setItem('color', '#ffffff'); //setting value
localStorage.getItem('color'); //getting value
localStorage.removeItem('color'); //removing item
localStorage.clear(); //clear all data
```

* sessionStorage:
```
sessionStorage.prop = "val"; //setting value
sessionStorage.length

//methods
sessionStorage.setItem('color', '#ffffff'); //setting value
sessionStorage.getItem('color'); //getting value
sessionStorage.removeItem('color'); //removing item
sessionStorage.clear(); //clear all data
```


## Web SQL
* is not a part of HTML5 specification, but a separate specification for using sql on client side
* 