# Page Visibility API
* This allows you to get events if your application tab is moved away from the user but remains active.

# Web Notification API
* 

# Vibration API
* Adds physical aspect of notification
* Allow user device to vibrate
```
//Make it vibrate for 300ms
window.navigator.vibrate(300);

//But you can define patterns as well... on, off, on times in sequence
window.navigator.vibrate([300,100,300]);
```
* It takes either vibration time value or an array of vibration time and pause time value, means first vibration and then pause then vibration and then pause value and so on.

