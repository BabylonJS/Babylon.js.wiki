## What you could expect
Now that you can create different meshes everywhere in the scene, we are going to give those meshes some materials, to define how a mesh looks like.

![Elements](http://www.babylonjs.com/tutorials/04 - Materials/04.png)

_Final result_

## How can I do this ?
First, as you are now used to, we create a new basic scene in the “scene_tuto.js” file:
```javascript
function createSceneTuto(engine) {
    var scene = new BABYLON.Scene(engine);
    var light = new BABYLON.PointLight("Omni", new BABYLON.Vector3(0, 100, 100), scene);
    var camera = new BABYLON.ArcRotateCamera("Camera", 0, 0.8, 100, new BABYLON.Vector3.Zero(), scene);

    //Creation of spheres
    var sphere1 = BABYLON.Mesh.CreateSphere("Sphere1", 10.0, 6.0, scene);
    var sphere2 = BABYLON.Mesh.CreateSphere("Sphere2", 2.0, 7.0, scene);
    var sphere3 = BABYLON.Mesh.CreateSphere("Sphere3", 10.0, 8.0, scene);
[…]
    //Positioning the meshes
    sphere1.position.x = -40;
    sphere2.position.x = -30;
```

For now, you only have some grey-lighted meshes. To apply a material on it, you have to create a new material object like this:
```javascript
var materialSphere1 = new BABYLON.StandardMaterial("texture1", scene);
```

And apply this material to the object of your choice, e.g.:
```javascript
sphere1.material = materialSphere1;
```
Or, shortly:
```javascript
sphere1.material = new BABYLON.StandardMaterial("texture1", scene);
```

“I tested my scene, and …nothing changed…”?
Exact, because this material is the default one, you have to customize it as you want. You won’t change the mesh itself, but the material.
So how can I shape my material to give the perfect look to my object?

* **Transparency** (alpha channel)

To apply some alpha to a material, written in percent (%):
```javascript
materialSphere1.alpha = 0.5;
```

* **Diffuse**

The diffuse is the native color of the object when it is lighted. You can specify a solid color with ```diffuseColor``` property or you can use a texture:
```javascript
materialSphere1.diffuseTexture = new BABYLON.Texture("grass.png", scene);
```

Don’t forgot to check the right path of your image (relative or absolute path). About image format support, it can be JPG, PNG, JPEG, BMP,…(every image format available on your browser).
If you want to translate your texture on your mesh, you can use “uOffset” and “vOffset”. And if you want to repeat an image pattern (e.g. grass texture), you can use “uScale” and “vScale”:
```javascript
materialSphere1.diffuseTexture.uScale = 5.0;
materialSphere1.diffuseTexture.vScale = 5.0;
```

![tof](http://www.babylonjs.com/tutorials/04 - Materials/04-1.png)

And if your texture have some alpha, simply specify it:
```javascript
materialSphere1.diffuseTexture.hasAlpha = true;
```

* **Emissive**

The emissive is the color produced by the object. You can specify a solid color with ```emissiveColor``` property or you can use a texture:
```javascript
materialSphere1.emissiveTexture = new BABYLON.Texture("grass.png", scene);
```

* **Ambient**

The ambient can be seen as a second level of diffuse. The produced color is multiplied to the diffuse color. This is especially useful if you want to use light maps baked into textures.. You can specify a solid color with ```ambientColor``` property or you can use a texture:
```javascript
materialSphere1.ambientTexture = new BABYLON.Texture("grass.png", scene);
```
* **Specular**

The specular is the color produced by a light reflecting on a surface. You can specify a solid color with ```specularColor``` property or you can use a texture:
```javascript
materialSphere1.specularTexture = new BABYLON.Texture("grass.png", scene);
```

The size of the reflection is defined by the ```specularPower``` property.

* **Back-Face Culling**

“Back-face culling” determines whether a polygon of a graphical object is visible or not. In short, if active, Babylon engine won’t render hidden face of this material. It’s true by default, but can be swapped to false if you need to.

In this example, a texture have some alpha, and back-face culling need to be turned to false to see the inside face:

![tof](http://www.babylonjs.com/tutorials/04 - Materials/04-2.png)

```javascript
materialSphere1.backFaceCulling = false;
```

* **WireFrame**

You can see your object in Wireframe by writing:
```javascript
materialSphere1.wireframe = true;
 ```

![tof](http://www.babylonjs.com/tutorials/04 - Materials/04-3.png)


## Next step
Great, your scene is better than ever with those materials! Later we will see how to use advanced technics with materials, but for now, we have to learn [how to use cameras](https://github.com/BabylonJS/Babylon.js/wiki/05-Cameras).

Download source code [HERE](http://www.babylonjs.com/tutorials/04 - Materials/04 - Materials.zip)