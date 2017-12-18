## Page Visibility API
* This allows you to get events if your application tab is moved away from the user but remains active.

## Notification API
* The Notifications API allows web pages to control the display of system notifications to the end user. 
* These are outside the top-level browsing context viewport, so, therefore, can be displayed even when the user has switched tabs or moved to a different app. 
* It Involves two things: 1. Grant the current origin permission to display system notifications, 2. Create Notification object

```
1. Checking Notification Permission: Notification.permission //default, granted, denied (readonly values)
2. Getting Permission: 
Notification.requestPermission().then(function(result) {
   console.log(result);
})
3. Creating Notification Object: 
var options = {
  body: theBody,
  icon: theIcon,
  tag: "unique_id"
}
var n = new Notification("Notification TItle", options);
```

## Service Worker
* Act as proxy servers that sit between web applications, and the browser and the network (when available)
* enable the creation of effective offline experiences, intercepting network requests, and taking appropriate action based on whether the network is available, and updated assets reside on the server. 
* They will also allow access to push notifications and background sync APIs.
* A service worker is run in a worker context: it, therefore, has no DOM access and runs on a different thread to the main JavaScript that powers your app, so it is not blocking.
* It is designed to be fully async; as a consequence, APIs such as synchronous XHR and localStorage can't be used inside a service worker.
* Service workers only run over HTTPS, for security reasons.
* It wins over earlier offline exp using AppCache.
* 

## Vibration API
* Adds physical aspect of notification
* Allow user device to vibrate
```
//Make it vibrate for 300ms
window.navigator.vibrate(300);

//But you can define patterns as well... on, off, on times in sequence
window.navigator.vibrate([300,100,300]);
```
* It takes either vibration time value or an array of vibration time and pause time value, means first vibration and then pause then vibration and then pause value and so on.

