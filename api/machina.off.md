## `machina.off`

***description:*** unsubscribes an event listener from being notified of the specified event.

#### `machina.off( eventName, callback );`

* `eventName` - string argument name from which you are unsubscribing (note: the only event currently emitted by the machina namespace is the `newfsm` event).
* `callback` - reference to the function that was used to subscribe

Example Usage:
```javascript

// to subscribe
var callback = machina.on("newfsm", function(fsm) {
    // does something with the fsm
});

// to unsubscribe:
machina.off("newfsm", callback);
```