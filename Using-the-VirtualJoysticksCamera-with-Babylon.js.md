The VirtualJoysticksCamera will create a babylon.js camera that can move into your games thanks to 2 touch-enabled joysticks drawn on the left & right of the screens. It’s designed to be controlled via your 2 thumbs.
 
It derives from the [FreeCamera](https://github.com/BabylonJS/Babylon.js/blob/master/Babylon/Cameras/babylon.freeCamera.js) to provide a FPS-like experience and instantiate 2 [VirtualJoystick](https://github.com/BabylonJS/Babylon.js/blob/master/Babylon/Tools/babylon.virtualJoystick.js) for you.

**Note:** We’re using the [W3C Pointer Events](http://www.w3.org/TR/pointerevents/) model. To enable touch on all devices & platforms, we’re then using our [Hand.js polyfill](http://handjs.codeplex.com/). Don’t forget to include it in your project, otherwise the virtual joysticks will only work in IE.

### Using the BABYLON.VirtualJoysticksCamera camera

It’s the same concept as all our cameras, 1 line of code to activate all the magic. For instance, here is how to create a virtual joysticks camera at the center of the world:

```javascript 
var VJC = new BABYLON.VirtualJoysticksCamera("VJC", BABYLON.Vector3.Zero(), scene);
```

The camera constructor takes the following parameters:
* Name
* Position
* Scene

### Video

Here is a 1min video demonstrating how it works:

[Virtual Joysticks Camera demo in video](https://www.youtube.com/watch?v=53Piiy71lB0)

![Screenshot of the Virtual Joysticks Camera in action on Espilit](http://david.blob.core.windows.net/babylonjs/VJCBabylon.jpg)

### Complete sample

Here is a complete sample that loads the Espilit demo and switch the default loaded camera included into the scene description by a virtual joysticks one:

```javascript
document.addEventListener("DOMContentLoaded", startGame, false);
function startGame() {
    if (BABYLON.Engine.isSupported()) {
        var canvas = document.getElementById("renderCanvas");
        var engine = new BABYLON.Engine(canvas, true);

        BABYLON.SceneLoader.Load("Espilit/", "Espilit.babylon", engine, function (newScene) {

            var VJC = new BABYLON.VirtualJoysticksCamera("VJC", newScene.activeCamera.position, newScene);
            VJC.rotation = newScene.activeCamera.rotation;
            VJC.checkCollisions = newScene.activeCamera.checkCollisions;
            VJC.applyGravity = newScene.activeCamera.applyGravity;

            // Wait for textures and shaders to be ready
            newScene.executeWhenReady(function () {
                newScene.activeCamera = VJC;
                // Attach camera to canvas inputs
                newScene.activeCamera.attachControl(canvas);
                // Once the scene is loaded, just register a render loop to render it
                engine.runRenderLoop(function () {
                    newScene.render();
                });
            });
        }, function (progress) {
            // To do: give progress feedback to user
        });
    }
}
```

### If you’re switching back, don’t forget to dispose!

If you’re switch back to another camera, don’t forget to call the dispose() function first. Indeed, the VirtualJoysticks are creating a 2D canvas on top of the 3D WebGL canvas to draw the joysticks with cyan & yellow circles. If you’re forgetting the call the dispose() function, the 2D canvas will remain and take the touch events input.

