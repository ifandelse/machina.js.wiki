## `machina.utils.getDefaultOptions()`

***description:*** Called internally by machina as new FSMs are being created.  The object returned provides a set of default values that are extended onto the instance in its constructor function.  You can override this with your own implementation - but be aware that overriding it incorrectly will cause you finite state machines to become infinite kitten-eating machines of fail.

***returns:*** an object containing default values to be copied onto the new FSM instance.

```javascript
// example of what the built-in default options object looks like:
{
    initialState      : "uninitialized",
    eventListeners    : {
        "*" : []
    },
    states            : {},
    eventQueue        : [],
    namespace         : "fsm.0",
    targetReplayState : "",
    state             : undefined,
    priorState        : undefined,
    _priorAction      : "",
    _currentAction    : ""
}
```