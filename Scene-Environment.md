## What you could expect
As beautiful as your scene is, you can always see that your world is finished, with a dark-blue background. In this tutorial, we are going to learn how you can create a realistic sky, and apply some fog to give an illusion of depth in your scene.

![Environment](http://www.babylonjs.com/tutorials/15 - Environment/15.png)

_Final result_

## How can I do this ?

* **Fog**

Fog has been simplified to maximum, so it’s becoming very easy to add yours.
First, define the fog mode like this:

```javascript
scene.fogMode = BABYLON.Scene.FOGMODE_EXP;
```

Here is available modes :
- _BABYLON.Scene.FOGMODE_NONE_ > default one, fog is deactivated.
- _BABYLON.Scene.FOGMODE_EXP_ > the fog density is following an exponential function.
- _BABYLON.Scene.FOGMODE_EXP2_ > same that above but faster.
- _BABYLON.Scene.FOGMODE_LINEAR_ > the fog density is following a linear function.

-> If you choose the EXP, or EXP2 mode, then you can define the density option (default is 0.1):
```javascript
scene.fogDensity = 0.01;
```
-> Otherwise, if you choose LINEAR mode, then you can define where fog starts and fog ends:
```javascript
scene.fogStart = 20.0;
scene.fogEnd = 60.0;
```

Finally, whatever the mode, you can specified the color of this fog (default is ‘BABYLON.Color3(0.2, 0.2, 0.3)’):
```javascript
scene.fogColor = new BABYLON.Color3(0.9, 0.9, 0.85);
```


* **Skybox**

To give a perfect illusion of a beautiful sunny sky, we are going to create a simple box, but a special texture.

![Skybox](http://www.babylonjs.com/tutorials/15 - Environment/15-1.png)

First, our box, nothing new, just pay attention to disabled backface culling:
```javascript
var skybox = BABYLON.Mesh.CreateBox("skyBox", 100.0, scene);
var skyboxMaterial = new BABYLON.StandardMaterial("skyBox", scene);
skyboxMaterial.backFaceCulling = false;
skybox.material = skyboxMaterial;
```

Now we must delete all lights reflections on our box (sun don’t reflect on sky!):
```javascript
skyboxMaterial.diffuseColor = new BABYLON.Color3(0, 0, 0);
skyboxMaterial.specularColor = new BABYLON.Color3(0, 0, 0);
```

And finally, we apply our special sky texture on it. This texture must have been prepared to be a skybox, in a dedicated directory, named “skybox” in our example:
```javascript
skyboxMaterial.reflectionTexture = new BABYLON.CubeTexture("skybox/skybox", scene);
skyboxMaterial.reflectionTexture.coordinatesMode = BABYLON.Texture.SKYBOX_MODE;
```

In this skybox directory, we must find 6 sky textures, covering every faces of our box. Each image must be named by the corresponding face: “skybox_nx.png”, “skybox_ny.png”, “skybox_nz.png”, “skybox_px.png”, “skybox_py.png”, “skybox_pz.png”.

![Skybox](http://www.babylonjs.com/tutorials/15 - Environment/15-2.png)

If you want some free samples, point your browser to: http://3delyvisions.co/skf1.htm (look at licenses before use, please.)

## Next step
You should have a beautiful scene now, but except from your 3D models, your world is pretty flat, and that’s a shame for your scene. So in next tutorial, we are going to transform your flat ground into beautiful mountains.

Download source code [HERE](http://www.babylonjs.com/tutorials/15 - Environment/15 - Environment.zip)