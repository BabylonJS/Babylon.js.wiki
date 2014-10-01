## Create Basic Elements (shapes/meshes)
In this tutorial, we are going to learn how to create basic elements using Babylon.js, such as boxes, spheres, and planes.
![Elements](http://urbanproductions.com/wingy/babylon/misc/tut02pic.jpg)

[**Playground Demo Scene 2 - Seven basic shapes/mesh**](http://www.babylonjs.com/playground/?2)

## How can I do this ?
An easy way to get started using basic elements... is by visiting [**Playground Demo Scene 02**](http://www.babylonjs.com/playground/?2).  You might wish to use the 'Get .zip' choice on its top menu.  The index.html that you will receive in that zip... contains everything you will need to start making basic elements.  Remember that link, as we will talk more about it.

I'm sure you have already read the  [**Babylon.js Primer**](https://github.com/BabylonJS/Babylon.js/wiki/Babylon.js-Primer) and the  [**previous tutorial**](https://github.com/BabylonJS/Babylon.js/wiki/01---Basic-scene), and thus you know how to format scene files.  So, we won't talk about that, here.  We are going to go step by step through [**Playground Demo Scene 02**](http://www.babylonjs.com/playground/?2).  Open that link in a new tab or window, and then come back here, and we'll get started.

Let's look at the createScene function used in Playground Demo 2:

```javascript
var createScene = function () {
    var scene = new BABYLON.Scene(engine);

    var camera = new BABYLON.ArcRotateCamera("Camera", 3 * Math.PI / 2, Math.PI / 8, 50, BABYLON.Vector3.Zero(), scene);

    camera.attachControl(canvas, false);

    var light = new BABYLON.HemisphericLight("hemi", new BABYLON.Vector3(0, 1, 0), scene);

    //Creation of a box
    //(name of the box, size, scene)
    var box = BABYLON.Mesh.CreateBox("box", 6.0, scene);

    //Creation of a sphere 
    //(name of the sphere, segments, diameter, scene) 
    var sphere = BABYLON.Mesh.CreateSphere("sphere", 10.0, 10.0, scene);

    //Creation of a plane
    //(name of the plane, size, scene)
    var plane = BABYLON.Mesh.CreatePlane("plane", 10.0, scene);

    //Creation of a cylinder
    //(name, height, diamTop, diamBottom, tessellation, [optional height subdivs], scene, updatable)
    var cylinder = BABYLON.Mesh.CreateCylinder("cylinder", 3, 3, 3, 6, 1, scene, false);

    // Creation of a torus
    // (name, diameter, thickness, tessellation, scene, updatable)
    var torus = BABYLON.Mesh.CreateTorus("torus", 5, 1, 10, scene, false);

    // Creation of a knot
    // (name, radius, tube, radialSegments, tubularSegments, p, q, scene, updatable)
    var knot = BABYLON.Mesh.CreateTorusKnot("knot", 2, 0.5, 128, 64, 2, 3, scene);

    // Creation of a lines mesh
    var lines = BABYLON.Mesh.CreateLines("lines", [
        new BABYLON.Vector3(-10, 0, 0),
        new BABYLON.Vector3(10, 0, 0),
        new BABYLON.Vector3(0, 0, -10),
        new BABYLON.Vector3(0, 0, 10)
    ], scene);

    // Moving elements
    box.position = new BABYLON.Vector3(-10, 0, 0);   // Using a vector
    sphere.position = new BABYLON.Vector3(0, 10, 0); // Using a vector
    plane.position.z = 10;                            // Using a single coordinate component
    cylinder.position.z = -10;
    torus.position.x = 10;
    knot.position.y = -10;

    return scene;
}
```
Starting with the box, we create 7 different basic elements, and then position them at the end of the function (to keep them from being atop one another).  It's really quite easy, isn't it?  Again, starting with the creation of the box, let's talk about each of the 7 shapes/meshes.  

* **Creation of a Box**
```javascript
var box = BABYLON.Mesh.CreateBox("box", 6.0, scene);
```
Parameters are: name, size of the box, the scene to attach the mesh.

* **Creation of a Sphere**
```javascript
var sphere = BABYLON.Mesh.CreateSphere("sphere", 10.0, 10.0, scene);
```
Parameters are: name, number of segments (highly detailed or not), size, scene to attach the mesh. Beware to adapt the number of segments to the size of your mesh ;)

* **Creation of a Plane**

```javascript
var plane = BABYLON.Mesh.CreatePlane("plane", 10.0, scene);
```

Parameters are: name, size, and scene to attach the mesh.

* **Creation of a Cylinder**

```javascript
var cylinder = BABYLON.Mesh.CreateCylinder("cylinder", 3, 3, 3, 6, 1, scene, false);
```

Parameters are: name, height, diamTop, diamBottom, tessellation, [height subdivs], scene, updatable.  The _height subdivs_ parameter (shown set to 1) is optional.

* **Creation of a Torus**

```javascript
var torus = BABYLON.Mesh.CreateTorus("torus", 5, 1, 10, scene, false);
```

Parameters are: name, diameter, thickness, tessellation (highly detailed or not), scene, updatable.


* **Creation of a Knot**

```javascript
var knot = BABYLON.Mesh.CreateTorusKnot("knot", 2, 0.5, 128, 64, 2, 3, scene);
```
Parameters are: name, radius, tube, radialSegments, tubularSegments, p, q, scene, updatable
You can learn more about torus knots... [**RIGHT HERE**](http://en.wikipedia.org/wiki/Torus_knot).

* **Creation of a Lines Mesh**

```javascript
var lines = BABYLON.Mesh.CreateLines("lines", [
	new BABYLON.Vector3(-10, 0, 0),
	new BABYLON.Vector3(10, 0, 0),
	new BABYLON.Vector3(0, 0, -10),
	new BABYLON.Vector3(0, 0, 10)
], scene);
```
Parameters are: name, [array of comma-separated vectors], scene. 

I could explain how the Lines Mesh constructor works, but I think you can see how it works just by looking at the demo code above.  Notice the [ and ].  Those are the enclosing tokens for an array, yet another kind of Javascript value.  The first vector3 of the array is the starting location for drawing lines.  After that, a comma, and then the next vector3 location... indicating where the line is drawing-to next.  Then, another comma, and another vector3 to a new location.  You can add as many vectors as you wish, but notice that the LAST vector3 does not have a comma following it.  Please make your array of vectors be formatted similarly.  


### More Basic Elements - Grounds
Up to this point, we have been talking about basic elements from our [**Playground Demo Scene 02**](http://www.babylonjs.com/playground/?2), but three important mesh shapes (basic elements) are not included in that demo scene.  They are each ways of making 'ground' in Babylon.js.  Let's take a look: 

* **Creation of a Ground**
```javascript
var ground = BABYLON.Mesh.CreateGround("ground", 6, 6, 2, scene);
```
Parameters are: name, width, depth, subdivs, scene

Our [**Playground Demo Scene 01**](http://www.babylonjs.com/playground/?1) uses a CreateGround constructor... so you can see one in action by using the above link.

* **Creation of a Ground From HeightMap**
```javascript
var ground = BABYLON.Mesh.CreateGroundFromHeightMap("ground", "heightmap.jpg", 200, 200, 250, 0, 10, scene, false);
```
Parameters are: name, heightmapPath, width, depth, subdivs, minheight, maxheight, scene, updatable

HeightMap grounds are easy, but we decided to create a separate tutorial so we could say more about this important Babylon.js feature.  Please see our [**HeightMap Tutorial**](https://github.com/BabylonJS/Babylon.js/wiki/16-Height-map) to learn all about heightMap grounds.

* **Creation of a Tiled Ground**

Thanks to forum user Kostar111 for this handy Tiled Ground constructor.  Here is the basic code needed to create a tiled ground.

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

Parameters are: name, xmin, zmin, xmax, zmax, subdivisions = the number of tiles. (subdivisions.w : in width; subdivisions.h: in height), precision = the number of subdivisions inside a tile. (precision.w : in width; precision.h: in height), scene, updatable.

Kostar111 was also kind enough to give us a fine tutorial about how to use tiled grounds.  [**Click right here**](http://makina-corpus.com/blog/metier/how-to-use-multimaterials-with-a-tiled-ground-in-babylonjs) to view it.  At that link, Kostar111 thoroughly explains how the tiled ground works, and also provides some Babylon.js Playground scenes that nicely demonstrate some of its many uses.

### Wrapping Up

And that’s it!  Now you have seen all of our basic elements, and some ways to use them.  Keep watching this area of the tutorial for new basic elements, as they are being added quite quickly.  Feel free to imagine a few of your own basic element ideas, and present them on the forum.  Help us make our list of basic elements grow, if you can.  

## Next step
We saw that we needed a bit of 'positioning' to keep our basic elements from sitting atop one another in the scene.  Now let's learn more about positions (sometimes called translations) as well as about rotation and scaling.  Ready?  Sure you are!  [**Click here for the next tutorial**](https://github.com/BabylonJS/Babylon.js/wiki/03---Position,-Rotation-&-Scaling).