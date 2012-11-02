The "top level" machina object provides a namespace for machina's facilities.

* If you are not using machina without an AMD loader, this object will be attached to the window.
* The AMD build returns the `machina` object from the module (and you can do with it what you need from there).
* The node.js build returns the `machina` object as the `module.exports`.

For a breakdown of the members of the `machina` object, please go to the [API Documentation home page](https://github.com/ifandelse/machina.js/wiki/API) and select the item under "The `machina` object" you wish to explore.