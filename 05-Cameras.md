## What you could expect
To continue building our scene, let’s see how to manage cameras.

![Elements](http://www.babylonjs.com/tutorials/05 - Cameras/05.png)

_Final result_

## How can I do this ?
Camera management is pretty simple: Babylon.js supports 7 types of cameras.  The first 2 are the most common types, and the other 5 we will call 'specialty cameras'.  So now, let's talk about the two most common babylon.js cameras:

*  **FreeCamera** - This is a 'first person shooter' (FPS) type of camera where you control the camera with the cursors keys and the mouse.  It does not automatically aim at a target.

* **ArcRotateCamera** - This is a type of camera that rotates around a given target pivot. It can be controlled with cursors and mouse, or with touch-screen events.  It requires a third-party file called “hand.js”.  It is included in many of our demos, or it can be downloaded by [**clicking right here**](http://handjs.codeplex.com/releases/view/120821).


You can create as many cameras as you wish, but only one camera can be active at a time (unless you are using multi-viewports, which we will talk about in a different tutorial.) 

Meantime, here is how you construct a babylon.js free camera:
```javascript
// FreeCamera >> You can move around the world with mouse and keyboard
// Parameters : name, position, scene
    var freeCamera = new BABYLON.FreeCamera("FreeCamera", new BABYLON.Vector3(0, 1, -15), scene);
```
The free camera is constructed looking down the +z axis, by default.  The position numbers we used in the constructor above, place it in a useful starting position.  Free cameras have many properties that you can use to adjust your view.  Some of the most commonly used properties are _position_, _rotation_, _speed_, _inertia_, and _fov_.  The free camera is also used as the base camera for many of our specialty cameras, so you will come to 'view' it as an old friend.  Please see the  [FreeCamera  API page](http://www.sokrate.fr/documentation/babylonjs/BABYLON.FreeCamera.html) for more information.

Another common and useful Babylon.js camera... is the ArcRotateCamera.  It is an orbiting camera that can be controlled with cursors and mouse movements, or with touch-screen events. It uses supplemental software called 'hand.js'... which is included in many of our demos, or can be easily downloaded from the website mentioned earlier. Here is how you construct our handy ArcRotateCamera:

```javascript
// ArcRotateCamera >> Camera turning around a 3D point (here Vector zero)
// Parameters : name, alpha, beta, radius, target, scene
   var arcCamera = new BABYLON.ArcRotateCamera("ArcRotateCamera", 1, 0.8, 10, new BABYLON.Vector3(0, 0, 0), scene);
```

ArcRotateCameras are a little strange to use at first, but in no time, you will be using them often and easily.  There are three unique properties on the ArcRotateCamera which are named _alpha_, _beta_, and _radius_.  If you imagine an ArcRotateCamera being a satellite orbiting the Earth, then the _alpha_ is the longitudinal or sideways axis, the _beta_ is the latitudinal or up/down axis, and the _radius_ is the altitude or height (distance) from the Earth's core.  Here is an illustration:
![](http://urbanproductions.com/wingy/babylon/misc/arc01.jpg)

ArcRotateCameras have many properties that you can use to adjust your view.  Some of the most commonly used properties are _alpha_, _beta_, _radius_, _target_, _speed_, _inertia_, and _fov_.  

There is no rotation property on an ArcRotateCamera, but there is a position property.  Because the position of an ArcRotateCamera is relative to its _target_ setting, it is wise to use a handy method called _setPosition()_ to set the camera position.  In the example below, we will construct an ArcRotateCamera with a target of 'Zero()' and no initial alpha, beta, or radius values.  (Careful, zeroed-out ArcRotateCameras aim in strange ways until _setPosition()_ is called).  Then we will use the setPosition() function with a common Vector3 position value... to set our alpha, beta,and radius values all at once, automatically:

```javascript
   //  Create an ArcRotateCamera aimed at 0,0,0, but with no alpha, beta or radius, so be careful.  It will look broken.
   var arcCamera = new BABYLON.ArcRotateCamera("ArcRotateCamera", 0, 0, 0, new BABYLON.Vector3.Zero(), scene);
   // Quick, let's use the setPosition() method... with a common Vector3 position, to make our camera better aimed.
   arcCamera.setPosition(new BABYLON.Vector3(0, 15, -30));
```

When we use that useful _setPosition()_ method, we don't need to concern ourselves with _alpha_, _beta_, and _radius_, right?  We just make sure we have a _target_ property set ( which we did in the constructor with new BABYLON.Vector3.Zero() ), and then use _setPosition()_ to put our camera exactly where we want it to be, in space.  The handy _setPosition()_ method does the rest.  Easy. Later, if you set a new _target_ property, with something like this...

```javascript
   arcCamera.target = new BABYLON.Vector3(-5, 3, 7);
```

...you will likely want to use the _setPosition()_ method once again, to re-aim the camera at the new target:

```javascript
   arcCamera.setPosition(new BABYLON.Vector3(0, 15, -30));
```
ArcRotateCameras are excellent types of cameras to animate.  By default, ArcRotateCameras have no _upperAlphaLimit_ or _lowerAlphaLimit_.  So once you have set your arcCamera as the scene.activeCamera (see further below), you can send your ArcRotateCamera gently orbiting around your target... by putting this simple line of Javascript into the render loop of your scene:

```javascript
   scene.activeCamera.alpha += .01;
```

It's beautiful, it's easy, it's Babylon.js. Please see the  [ArcRotateCamera API page](http://www.sokrate.fr/documentation/babylonjs/BABYLON.ArcRotateCamera.html) for more information.


Both of these basic Babylon.js cameras will automatically handle inputs for you... once you call the “attachControl” function on the canvas. And you can revoke the control by using the “detachControl” function.  Most Babylon.js experts... use a two-step process to activate and attach a camera:

```javascript
// First, set the scene's activeCamera... to be YOUR camera.
   scene.activeCamera = myCamera;
// Then attach the activeCamera to the canvas.
   scene.activeCamera.attachControl(canvas);
```

Work is currently underway to write tutorials that cover the other 5 Babylon.js "specialty cameras".  Check back soon for more information about our ever-advancing lineup of fun and powerful cameras.

## Next step
You have now learned how to use the two most-common cameras found in our webGL framework.  You can control how you see your scene, and how to move around your meshes.  To give your scene a more realistic effect, we are now going to learn [**how to manage lights**](https://github.com/BabylonJS/Babylon.js/wiki/06-Lights). See you soon.

Download source code [**HERE**](http://www.babylonjs.com/tutorials/05 - Cameras/05 - Cameras.zip)