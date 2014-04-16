The first thing you have to do is installing the Oculus Driver for Device Orientation API: [Oculus Rift Driver](http://www.babylonjs.com/OculusVR Driver/OculusVR Driver.zip)

###  So how it works?
This driver simulates Device Orientation events from Oculus Rift data. So every time Oculus Rift raises an orientation change, the driver transforms it to a Device Orientation data. In this way, every browser that is compatible with Device Orientation API can receive these events.

**Warning: For now, this only works with IE11 due to how Chrome handles Device Orientation Events (IE11 is able to pump more than 200 events per second).**

### Using the BABYLON.OculusOrientedCamera camera

To be able to explore your scene using your Oculus Rift, you just have to add only two lines of code to your babylon.js project. For instance, here is how you can create an ```BABYLON.OculusOrientedCamera``` from a ```BABYLON.FreeCamera```:

```javascript
var originCamera = scene.activeCamera;
BABYLON.OculusOrientedCamera.BuildOculusStereoCamera(scene, "Oculus", canvas, originCamera.minZ,
originCamera.maxZ, originCamera.position, { yaw: 3, pitch: 0, roll: 0 }, false, true, true);
```

The ```BABYLON.OculusOrientedCamera.BuildOculusStereoCamera``` function takes the following parameters:
* Scene
* Name
* Near clip distance
* Far clip distance
* Position
* Neutral orientation: It defines the rest orientation)
* Boolean to define if you want to add a FXAA post-process
* Boolean to disable the gravity for this camera
* Boolean to disable collisions for this camera
* Initial Oculus Rift settings. If undefined, Babylon.js will use default values: ```BABYLON.OculusController.CameraSettings_OculusRiftDevKit2013_Metric```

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
            BABYLON.OculusOrientedCamera.BuildOculusStereoCamera(scene, "Oculus", originCamera.minZ,
originCamera.maxZ, originCamera.position, { yaw: 3, pitch: 0, roll: 0 }, true, true, true);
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