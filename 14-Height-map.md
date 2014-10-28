## What you could expect
Our goal is to understand height maps, and to learn how to generate realistic grounds..

![HeightMap](http://www.babylonjs.com/tutorials/14 - Height map/14.png)

_Final result_

## How can I do this ?

* **Introduction**

Those mountains are very easy to generate with BabylonJS, with only one function. But before this, we have to create a new material, like we have always do:

```javascript
var groundMaterial = new BABYLON.StandardMaterial("ground", scene);
groundMaterial.diffuseTexture = new BABYLON.Texture("Earth__land.jpg", scene);

var groundPlane = BABYLON.Mesh.CreatePlane("groundPlane", 200.0, scene);
groundPlane.material = groundMaterial;
```

![HeightMap2](http://www.babylonjs.com/tutorials/14 - Height map/14-1.png)

_This flat material applied on a plane_

* **Explanations of a height map**

Understanding height maps is the main difficulty in this tutorial. A height map is simply a greyscale image like the one we are going to use:

![HeightMap3](http://www.babylonjs.com/tutorials/14 - Height map/worldHeightMap.jpg)

This image will now be used to generate our ground, using the different variants of gray of our picture. This image is like the elevation’s data for your ground. Each pixel’s color is interpreted as a distance of displacement or “height” from the “floor” of your mesh. So whiter the pixel is, the steeper your mountain is.

To help you generating those height maps, you can use some software like “Terragen”, or ”Picogen”. 

* **Javascript code**

Now let’s see this powerful function named “CreateGroundFromHeightMap”:
```javascript
var ground = BABYLON.Mesh.CreateGroundFromHeightMap("ground", "worldHeightMap.jpg", 200, 200, 250, 0, 10, scene, false);
```

Many parameters here:
* _Name_
* _Height map picture url_
* Size of this mesh: 
* > _Width_
* > _Height_
* _Number of subdivisions_: increase the complexity of this mesh in order to improve the visual quality of it:

![HeightMap4](http://www.babylonjs.com/tutorials/14 - Height map/14-2.png)

* _Minimum height_ : The lowest level of the mesh
* _Maximum height_ : the highest level of the mesh
* _Scene_: the actual scene
* _Updatable_: say if this mesh can be updated dynamically in the future (Boolean)

Finally, when our new mesh is ready, we only have to apply our material:
```javascript
ground.material = groundMaterial;
```

And we have a beautiful 3D view of the earth!

![HeightMap4](http://www.babylonjs.com/tutorials/14 - Height map/14-3.png)

In my example I have only added one skybox (like we have learned before [here](https://github.com/BabylonJS/Babylon.js/wiki/13-Environment)), and a spotlight to simulate sun activity.

Here is one another example that you can achieve in BabylonJS with height maps:

![HeightMap5](http://www.babylonjs.com/tutorials/14 - Height map/14-4.png)

* **Tips**

When the user is manipulating the camera, it can be awkward if he can see under the ground, or if he zooms-out outside the skybox. So to avoid that kind of situation, we can constrain the camera movement:

```javascript
var camerasBorderFunction = function () {
        //Angle
        if (camera.beta < 0.1)
            camera.beta = 0.1;
        else if (camera.beta > (Math.PI / 2) * 0.9)
            camera.beta = (Math.PI / 2) * 0.9;

  //Zoom
        if (camera.radius > 150)
            camera.radius = 150;

        if (camera.radius < 30)
            camera.radius = 30;
    };

    scene.registerBeforeRender(camerasBorderFunction);
```

You may be interested in visiting [**the playground demo**](http://babylonjs-playground.azurewebsites.net/?14) that goes with this tutorial.

## Next step
Well done, you scene looks good now, and you can imagine a lot of new landscapes! One more important thing you need to know is [how to create shadows](https://github.com/BabylonJS/Babylon.js/wiki/15-Shadows). Shadows will give to your scene a beautiful rendering effect, don't forget it!