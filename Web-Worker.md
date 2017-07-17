*  If you want to perform a processor intensive task without blocking the browser interface.
* Ajax and web socket used to establish a communication channel with the server
* worker object is created using Worker() constructor that runs a named javascript file. it runs another global context which is different from the current global scope. in worker use self instead of window
* Global scope - dedicatedWorkerGlobalScope and sharedWorkerGlobalScope.
* can't directly manipulate the dom from worker, can't use window object properties.
* Data is sent between worker thread and main thread using system of messages.
*  both sides send their messages using the postMessage() method, and respond to messages via the onmessage event handler (the message is contained within the Message event's data attribute.) The data is copied rather than shared.
* Workers may, in turn, spawn new workers, as long as those workers are hosted within the same origin as the parent page.

## Dedicated Worker
* A worker is only accessible by the script that called it.
```
var myWorker = new Worker('worker.js');
var a = 10, b =20;
myWorker.postMessage([a, b]);
myWorker.onmessage = function(evt) {
  console.log(evt.data);
}

//worker.js
onmessage = function(evt) {
  var a = parseInt(evt.data[0]);
  var b = parseInt(evt.data[b]);
  var result = a + b;
  postMessage("Your result from worker is: " + result);
}
```

* Terminating the worker:
1. from main thread: myWorker.terminate();
2. from worker: close()

* run time error can caught by onerror handler of webworker
```
myWorker.onerror = function(err) {
  console.log(err.message, err.filename, err.lineno);
};
```

* import script and libraries in worker file using **importScripts('filename')** eg: importScripts('foo.js')

## Shared web worker
* A shared worker is accessible by multiple script, seven if they are being accessed by different windows, iframes or even workers. 
* In shared worker you have to communicate via a port object— an explicit port is opened that the scripts can use to communicate with the worker.
* The port connection needs to be started either implicitly by use of the onmessage event handler or explicitly with the start() method before any messages can be posted.
* 
