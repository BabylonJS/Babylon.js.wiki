The first thing you have to do is install the Oculus Driver for Device Orientation API: [Oculus Rift Driver](http://www.babylonjs.com/OculusVR Driver/OculusVR Driver.zip)

###  So how does it work?
This driver simulates Device Orientation events from Oculus Rift data. So every time Oculus Rift raises an orientation change, the driver transforms it into Device Orientation data. In this way, every browser that is compatible with the Device Orientation API can receive these events.

**Warning: For now, this only works with IE11 due to the way Chrome handles Device Orientation Events (IE11 is able to pump more than 200 events per second).**

### Using the BABYLON.OculusCamera camera

To be able to explore your scene using your Oculus Rift, you just have to add only a few lines of code to your babylon.js project. For instance, here is how you can create a ```BABYLON.OculusCamera``` from a ```BABYLON.FreeCamera```:

```javascript
var originCamera = scene.activeCamera;

scene.activeCamera = new BABYLON.OculusCamera("Oculus", originCamera.position, scene);

scene.activeCamera.minZ = originCamera.minZ;
scene.activeCamera.maxZ = originCamera.maxZ;
scene.activeCamera.gravity = originCamera.gravity;
scene.activeCamera.checkCollisions = false;
scene.activeCamera.applyGravity = false;
scene.activeCamera.speed = originCamera.speed;
scene.activeCamera.rotation.copyFrom(originCamera.rotation);
```

### Complete sample
Here is a complete sample that loads the Espilit demo and introduces an Oculus Rift camera:
```javascript
document.addEventListener("DOMContentLoaded", function () {
    onload();
}, false);

var onload = function () {
    var canvas = document.getElementById("renderCanvas");
    var engine = new BABYLON.Engine(canvas, true);
    var scene;

    BABYLON.Engine.ShadersRepository = "/Babylon/Shaders/";

    BABYLON.SceneLoader.Load("/espilit/", "espilit.incremental.babylon", engine, function (newScene) {
        scene = newScene;
        scene.executeWhenReady(function () {
            var originCamera = scene.activeCamera;

            scene.activeCamera = new BABYLON.OculusCamera("Oculus", originCamera.position, scene);
            scene.activeCamera.minZ = originCamera.minZ;
            scene.activeCamera.maxZ = originCamera.maxZ;
            scene.activeCamera.gravity = originCamera.gravity;
            scene.activeCamera.checkCollisions = false;
            scene.activeCamera.applyGravity = false;
            scene.activeCamera.attachControl(canvas);
            scene.activeCamera.speed = originCamera.speed;
            scene.activeCamera.rotation.copyFrom(originCamera.rotation);
        });
    });

    // Launch render loop
    engine.runRenderLoop(function () {
        if (scene) {
            scene.render();
        };
    });
};
```