## What you could expect
In this tutorial, we are going to learn how to create basic elements using Babylon JS such as boxes, spheres, and planes.
![Elements](http://www.babylonjs.com/tutorials/02%20-%20Elements/02.png)

_Final result_

## How can I do this ?
Creating an object is easy, but as we build our scene, the code will become more and more complex. So let’s see our new structure.
We keep an HTML5 page, but the JavaScript code will be exported into a new .JS file, to clarify our code. So the entire web page is now shorter, but with 2 new JS file:
```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
    <title>BABYLON - Create simple elements</title>
    
    <script src="../hand.js"></script>
    <script src="../babylon.js"></script>

    <!-- New JS files -->
    <!-- Contain Babylon mechanics -->
    <script type="text/javascript" src="mainTutos.js"></script>
    <!-- Contain our scene -->
    <script type="text/javascript" src="scene_tuto.js"></script>
    <style type="text/css">
        html,body,#canvas {
            width:100%;
            height:100%;
            padding:0;
            margin:0;
            overflow: hidden;
        }
    </style>
</head>
<body>
    <canvas id="canvas"></canvas>
</body>
</html>
```

* **mainTutos.js file**

The first one contains all the Babylon mechanics: loading the engine, testing for WebGL support, scaling the scene to browser size, and obviously loading our scene and rendering it!
This file won’t change a lot in the future as we now have all the basic functions in it.

Here is the result of “mainTutos.js”:
```javascript
window.onload = function(){
    var canvas = document.getElementById("canvas");

    // Check support
    if (!BABYLON.Engine.isSupported()) {
        window.alert('Browser not supported');
    } else {
        // Babylon
        var engine = new BABYLON.Engine(canvas, true);

        //Creating scene (in "scene_tuto.js")
        scene = createSceneTuto(engine);

        scene.activeCamera.attachControl(canvas);


        // Once the scene is loaded, just register a render loop to render it
        engine.runRenderLoop(function () {
            scene.render();
        });

        // Resize
        window.addEventListener("resize", function () {
            engine.resize();
        });
    } 
};
```

* **Scene_tuto.js file**

This file is all about our scene. It is about to become our main JS file, where we are going to create all of our objects, so keep an eye on this file! As we saw in our previous JS file, we are loading a function named “createSceneTuto” to render the scene, so let’s see what’s inside.

As we have learned in the previous tutorial, first, we are creating a basic scene (scene object, camera, light):
```javascript
function createSceneTuto(engine) {
    //Creation of the scene 
    var scene = new BABYLON.Scene(engine);

    //Adding the light to the scene
    var light = new BABYLON.PointLight("Omni", new BABYLON.Vector3(0, 100, 100), scene);

    //Adding an Arc Rotate Camera
    var camera = new BABYLON.ArcRotateCamera("Camera", 0, 0.8, 100, new BABYLON.Vector3.Zero(), scene);
```

Now you can add all the meshes you want! Have a look at the basic elements you can create:

* _Create a box_

```javascript
var box = BABYLON.Mesh.CreateBox("Box", 6.0, scene);
```

Parameters are: name, size of the box, the scene to attach the mesh.

* _Create a sphere_

```javascript
var sphere = BABYLON.Mesh.CreateSphere("Sphere", 10.0, 3.0, scene);
```

Parameters are: name, number of segments (highly detailed or not), size, scene to attach the mesh. Beware to adapt the number of segments to the size of your mesh ;)

* _Create a plane_

```javascript
var plan = BABYLON.Mesh.CreatePlane("Plane", 50.0, scene);
```

Parameters are: name, size, and scene to attach the mesh.

* _Create a cylinder_

```javascript
var cylinder = BABYLON.Mesh.CreateCylinder("cylinder", 3, 3, 3, 6, scene, false);
```

Parameters are: name, height, diameterTop, diameterBottom, tessellation (highly detailed or not), scene, updatable.

* _Create a torus_

```javascript
var torus = BABYLON.Mesh.CreateTorus("torus", 5, 1, 10, scene, false);
```

Parameters are: name, diameter, thickness, tessellation (highly detailed or not), scene, updatable.

* _Create a tiled ground_

```javascript
var precision = {
    "w" : 2,
    "h" : 2
};
var subdivisions = {
    'h' : 8,
    'w' : 8
};
var tiledGround = BABYLON.Mesh.CreateTiledGround("Tiled Ground", -3, -3, 3, 3, subdivisions, precision, scene, false);
```

Parameters are:
* **name**
* **xmin, zmin, xmax, zmax** : extent values of the ground
* **subdivisions** : the number of tiles. (subdivisions.w : in width; subdivisions.h: in height)
* **precision** : the number of subdivisions inside a tile. (precision.w : in width; precision.h: in height)
* **scene, updatable** 

Now you have a scene with 5 new objects in it, but the default position of meshes is vector zero (x=0, y=0, z=0). So how can you move them? Simply by giving them a new 3D point, a “Vector3” (Look at [this video ](http://youtu.be/7DK8aA2qee8)for a vector tutorial).
So if you want to move your box:

```javascript
box.position = new BABYLON.Vector3(-10,0,0);
```

Finally, when the scene is ready, return the scene object to the first JS file to complete the creation of our scene:

```javascript
return scene;
}
```

And that’s it!

## Next step
Keep practicing by moving all your objects around in the scene and see the result. Once you are done, we are going to see how to change their rotation and scale.  [Go to next chapter](https://github.com/BabylonJS/Babylon.js/wiki/03-Rotation-&-Scaling)

[Source code of this sample](http://www.babylonjs.com/tutorials/02%20-%20Elements/02 -Basic objects.zip)