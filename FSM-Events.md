You can easily emit your own custom events anywhere inside your FSM by using the [`emit`](https://github.com/ifandelse/machina.js/wiki/machina.Fsm) method:

```javascript
var fsm = new machina.Fsm({
    states: {
        started: {
            doStuff: function() {
                emit('doingStuff', { foo: 'bar' });
            }
        }
        // more states & handlers, etc.
    }
});
```

However, there are several events built into machina which you can take advantage of:

* `transition` - emitted just before the `_onEnter` of the new state is invoked. The event listener callbacks receive a single argument: an object containing `toState` and `fromState` properties.
* `handling` - emitted just before an input handler is invoked. Event listener callbacks receive a single argument: an object containing `inputType` (the name of the handler) and `args` (the arguments passed to the `handle` call as an array).
* `handled` - emitted just after an input handler completes execution. Event listener callbacks receive a single argument: an object containing `inputType` (the name of the handler) and `args` (the arguments passed to the `handle` call as an array)
* `nohandler` - emitted when the FSM is asked to handle input, but no input handler for the current state matches the input. Event listener callbacks receive a single argument: an object containing `inputType` (the name of the handler) and `args` (the arguments passed to the `handle` call as an array)
* `invalidstate` - emitted when someone tries to `transition` the FSM into a state which does not exist.  Event listener callbacks receive a single argument: an object containing `state` (current state) and `attemptedState` (the state that doesn't exist on the FSM)
* `deferred` - emitted when `deferUntilNextHandler` or `deferUntilTransition` are used to queue up input for later replay.  Event listener callbacks receive a single argument: an object containing `state` (the current state of the FSM) and `queuedArgs`. The `queuedArgs` member is an object which contains the `type` of deferral (which can be `transition` or `handler`), as well as the `args` (arguments as an array) that were passed to the input. If the deferral type is `transition`, the event object will also contain an `untilState` member.