## `machina.off`

***description:*** unsubscribes an event listener from being notified of the specified event.

#### `machina.off( eventName, callback );`

* `eventName` - string argument name from which you are unsubscribing*
* `callback` - reference to the function that was used to subscribe

Example Usage:
```javascript
var callback = function(fsm) {
    // does something with the fsm
};

// to subscribe
machina.on("newfsm", callback);

// to unsubscribe:
machina.off("newfsm", callback);
```