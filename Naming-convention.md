If you want to contribute to babylon.js (What an *excellent* idea!), you should attempt to align your code with the following naming conventions:
- Private variables are named starting with _ : ```_myVariable```
- Camel casing is used for non static properties/functions/variables: ```var myUuberUsefulVariable```
- Pascal casing must be used for "static" functions: ```BABYLON.Vector3.Project```
- Braces ({}) must be used for every loop even when there is only one line:
```
if (condition) {
    this.doSomething();
}
```
- Braces start on the same line and end on the next one
- Each new file must contain only one class
- Each file must be created from the following template:
```
"use strict";

var BABYLON = BABYLON || {};

(function () {
})();
```
- Each function must end with a semi-colon:
```
var foo = function() {
};