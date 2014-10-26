You have already seen how you can apply textures on meshes, but here you are going one step further, with more complex textures like mirrors, videos, bump mapping, and multi-texture.

![AdvancedTexturing](http://www.babylonjs.com/tutorials/14 - Advanced Texturing/14.png)

A picture from our [Advanced Texturing playground demo](http://www.babylonjs.com/playground/#EKFLA).

## How can I do this ?

These new types of textures are considered advanced because we are not used to dealing with them, but you’ll see that it is very easy to create them with JavaScript and Babylon.js!

* **Mirror**

Mirror textures are used to simulate “mirrors” (!) which means that babylon.js will compute the reflection and fill the texture with the results. A mirror texture must be set in the _reflectionTexture_  channel of a _StandardMaterial_ :

```javascript
var mirrorMaterial = new BABYLON.StandardMaterial("texture4", scene);
mirrorMaterial.reflectionTexture = new BABYLON.MirrorTexture("mirror", 512, scene, true);
mirrorMaterial.reflectionTexture.mirrorPlane = new BABYLON.Plane(0, -1.0, 0, -10.0);
mirrorMaterial.reflectionTexture.renderList = [sphere1, sphere2];
```

A _mirrorTexture_ is created with a parameter that specifies the size of the rendering buffer (512x512 here, better reflection quality if increased).
Then you have to define the reflection plane and a render list (the list of meshes to render inside the mirror).

You can also use a [CubeTexture](http://www.sokrate.fr/documentation/babylonjs/BABYLON.CubeTexture.html) as a reflectionTexture on a StandardMaterial.
```javascript
material.reflectionTexture = new BABYLON.CubeTexture("textures/TropicalSunnyDay", scene);
```
Like the CubeTextures used in skyboxes, the textures/TropicalSunnyDay directory must contain 6 textures, covering all 6 directions of the cube.  Each image must be named according to the corresponding CubeTexture face: “TropicalSunnyDay_nx.jpg”, “TropicalSunnyDay_ny.jpg”, “TropicalSunnyDay_nz.jpg”, “TropicalSunnyDay_px.jpg”, “TropicalSunnyDay_py.jpg”, “TropicalSunnyDay_pz.jpg”.

You can see this nice advanced texturing technique... in [this playground scene](http://babylonjs-playground.azurewebsites.net/#IRZYH), and in this [Fresnel](https://github.com/BabylonJS/Babylon.js/wiki/How-to-use-FresnelParameters)-enhanced [playground scene](http://www.babylonjs.com/playground/#SBTYP), as well.


* **Bump Mapping**

Bump mapping is a technique in computer graphics to make a rendered surface look more realistic without modifying surface geometry. This is only a texture modification, so computation is the same but rendering is much better, have a look:

![bumpMap](http://www.babylonjs.com/tutorials/14 - Advanced Texturing/14-1.png)

The bump texture simulates bumps and dents using a map called a normal map.

![normalMap](http://www.babylonjs.com/tutorials/14 - Advanced Texturing/normalMap.jpg)

_A normal map_

And now, let’s code this amazing texture within two lines of JavaScript: first we create a new standard material, and then, simply declare a new bump texture:
```javascript
var bumpMaterial = new BABYLON.StandardMaterial("texture1", scene);
bumpMaterial.bumpTexture = new BABYLON.Texture("normalMap.jpg", scene);
```

That’s it! The bump texture disturbs/perturbs the normal to produce a result like this, where you should recognize our normal map:

![finalResult](http://www.babylonjs.com/tutorials/14 - Advanced Texturing/14-2.png)

_Resulting gorgeous bumpy sphere_
 
* **Video**

If you want to display a video in your scene, the Babylon engine has a special texture for that. This special texture works similar to other textures, with the exception of a few parameters. These parameters include video urls (an url array), the size of the video texture (here is 256), the scene, and a final optional boolean that indicates if you want to use [mipmap](http://en.wikipedia.org/wiki/Mipmap) or not. 

Here is an example from our [Flat2009 demo](http://www.babylonjs.com/?9). This plays a video on the demo's tv screen (ecran = screen).  
```javascript
ecran.material.diffuseTexture = new BABYLON.VideoTexture("video", 
["Scenes/Flat2009/babylonjs.mp4", "Scenes/Flat2009/babylonjs.webm"], 256, scene, true);
```
The [_VideoTexture_ object](http://www.sokrate.fr/documentation/babylonjs/BABYLON.VideoTexture.html) accepts an array of videos (to take into account various codecs).  The first video in the array that can be loaded... is the one used as content source.  Currently, HTML5 supports .mp4, .webm, and .ogv video formats.

The internal [video DOM object](http://www.w3.org/wiki/HTML/Elements/video) is accessible via the VideoTexture.video property... which allows you to control some characteristics and monitor the status of the video (things such as play, pause, stop, loop, autoplay).  See the link above for the full story.

![video](http://www.babylonjs.com/tutorials/14 - Advanced Texturing/14-3.png)

Even though we are working with advanced texturing techniques, _VideoTexture_ works in conjunction with a StandardMaterial. Simply put, it needs to have some light. As a handy alternative or video illumination assistant, you may want to set an _emissiveColor_ on the base material of the mesh.
```javascript
ecran.material.emissiveColor = new BABYLON.Color3(1,1,1);
```

* **Multi Materials**

Using a dedicated texture, multi materials can be assigned to one single mesh. It can be useful if you want your mesh to look different at diferent locations along its width, height, or depth. (such as a cutaway cross-section of the Earth's mantle).

![multimap](http://blogs.msdn.com/cfs-file.ashx/__key/communityserver-blogs-components-weblogfiles/00-00-01-44-73-metablogapi/0513.image_5F00_thumb_5F00_69C156E1.png)

Sometimes it is a bit diffiicult to determine which indices of a mesh should be textured by which of the multiple textures. David Catuhe has provided a comprehensive post about multi materials... on his blog:
[http://blogs.msdn.com/b/eternalcoding/archive/2013/07/10/babylon-js-using-multi-materials.aspx](http://blogs.msdn.com/b/eternalcoding/archive/2013/07/10/babylon-js-using-multi-materials.aspx)

You can also have a look at this article to learn more about textures:
[http://blogs.msdn.com/b/eternalcoding/archive/2013/07/01/babylon-js-unleash-the-standardmaterial-for-your-babylon-js-game.aspx](http://blogs.msdn.com/b/eternalcoding/archive/2013/07/01/babylon-js-unleash-the-standardmaterial-for-your-babylon-js-game.aspx)

You can view and play-with the demo used in this tutorial... [right here](http://www.babylonjs.com/playground/#EKFLA).

You might also be interested in our [Unleash the Standard Material](http://blogs.msdn.com/b/eternalcoding/archive/2013/07/01/babylon-js-unleash-the-standardmaterial-for-your-babylon-js-game.aspx) tutorial, and our [basic materials](https://github.com/BabylonJS/Babylon.js/wiki/04-Materials) tutorial.