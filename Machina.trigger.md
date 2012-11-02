## `machina.trigger`

***description:*** triggers an event on the machina namespace. While you can use this method, it's primarily used internally by machina to trigger the `newfsm` event when an FSM is created.

#### `machina.trigger( eventName [, arg1, arg2, arg'n'...] );`

* `eventName` - string name of the event you are triggering
* `arg1-arg'n'` - you can optionally pass n args to `trigger`, which will be passed into each subscriber callback

Example Usage:
```javascript
// no args, just the event
machina.trigger("customEvent");

// with args
machina.trigger("customEvent", "oh, hai", 123, true);
```