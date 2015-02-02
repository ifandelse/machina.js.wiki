## `machina.utils.getLeaklessArgs()`

***description:*** used internally in place of `Array.prototype.slice` on method `arguments`, due to the fact that some runtimes de-optimize slicing arguments due to it being an arguments leak.

For more info, see [Optimization killers - Leaking Arguments](https://github.com/petkaantonov/bluebird/wiki/Optimization-killers#32-leaking-arguments).
