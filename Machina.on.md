## `machina.on`

***description:*** subscribes an event listener to be notified of the specified event.

#### `machina.on( eventName, callback );`

* `eventName` - string argument name to which you are subscribing (note: The only event currently emitted by the `machina` namespace is the `newfsm` event).
* `callback` - reference to the subscriber callback, or an anonymous function.

Example Usage:
```javascript 
    // to subscribe
    var callback = machina.on("newfsm", function(fsm) {
        // does something with the fsm
    });

    // to unsubscribe:
    machina.off("newfsm", callback);
```