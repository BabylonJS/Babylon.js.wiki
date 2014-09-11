## What you could expect
You have already seen how you can apply some textures on meshes, but here you are going one step further, with more complex textures like mirrors, videos, bump mapping, and multi-texture.

![AdvancedTexturing](http://www.babylonjs.com/tutorials/14 - Advanced Texturing/14.png)

_Final result_

## How can I do this ?

These new types of textures are considered advanced because we are not used to dealing with them, but you’ll see that it is very easy to develop them in JavaScript!

* **Mirror**

Mirror textures are used to simulate “mirrors” (!) which means that babylon.js will compute the reflection and fill the texture with the results. A Mirror texture must be set in the _reflectionTexture_  channel of a _standardMaterial_ :

```javascript
var mirrorMaterial = new BABYLON.StandardMaterial("texture4", scene);
mirrorMaterial.reflectionTexture = new BABYLON.MirrorTexture("mirror", 512, scene, true);
mirrorMaterial.reflectionTexture.mirrorPlane = new BABYLON.Plane(0, -1.0, 0, -10.0);
mirrorMaterial.reflectionTexture.renderList = [sphere1, sphere2];
```

A _mirrorTexture_ is created with a parameter that specifies the size of the rendering buffer (512x512 here, better reflection quality if increased).
Then you have to define the reflection plane and a render list (the list of meshes to render inside the mirror).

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

That’s it, the bump texture disturbs/perturbs the normal to produce a result like this, where you should recognize our normal map:

![finalResult](http://www.babylonjs.com/tutorials/14 - Advanced Texturing/14-2.png)

 
* **Video**

If you want to display a movie in your scene, Babylon engine has a special texture, which works similar to other textures, with a few parameters. These parameters include videos urls (an url array), the size of the video texture (here is 256), the scene, and a final boolean that indicates if you want to use [mipmap](http://en.wikipedia.org/wiki/Mipmap) or not. Here is an example from our Flat2009 demo. This plays a video on the demo's tv screen (ecran = screen).  
```javascript
ecran.material.diffuseTexture = new BABYLON.VideoTexture("video", 
["Scenes/Flat2009/babylonjs.mp4", "Scenes/Flat2009/babylonjs.webm"], 256, scene, true);
```
The _VideoTexture_ object accepts an array of videos (to take into account various codecs).  The first video in the array that can be loaded... is the one used as content source.  Currently, HTML5 supports .mp4, .webm, and .ogv video formats.

The internal video DOM object is accessible via the VideoTexture.video property to allow you to control the status of the video (play/pause/stop).

![video](http://www.babylonjs.com/tutorials/14 - Advanced Texturing/14-3.png)

Even though we are working with advanced material techniques, _VideoTexture_ works in conjunction with a StandardMaterial. Simply put, it needs to have some light. As a handy alternative or video illumination assistant, you may want to set an _emissiveColor_ on the base material of the mesh.
```javascript
ecran.material.emissiveColor = new BABYLON.Color3(1,1,1);
```

You can also change the loop or autoplay parameter with a boolean variable.


* **Multi materials**

Using a dedicated texture, multi materials can be assigned to one single mesh. It can be useful if you want your mesh to look different at diferent locations along its height, or depth, or… E.g. you can see below a map with multi materials texture (sand, rock, and snow).

![multimap](http://blogs.msdn.com/cfs-file.ashx/__key/communityserver-blogs-components-weblogfiles/00-00-01-44-73-metablogapi/0513.image_5F00_thumb_5F00_69C156E1.png)

David Catuhe has provided a comprehensive post about multi materials... on his blog:
[http://blogs.msdn.com/b/eternalcoding/archive/2013/07/10/babylon-js-using-multi-materials.aspx](http://blogs.msdn.com/b/eternalcoding/archive/2013/07/10/babylon-js-using-multi-materials.aspx)

You can also have a look at this article to learn more about textures:
[http://blogs.msdn.com/b/eternalcoding/archive/2013/07/01/babylon-js-unleash-the-standardmaterial-for-your-babylon-js-game.aspx](http://blogs.msdn.com/b/eternalcoding/archive/2013/07/01/babylon-js-unleash-the-standardmaterial-for-your-babylon-js-game.aspx)

## Next step
Now your scene looks like a professional one. But we can go deeper, by learning how you can replace the default background by a wonderful sky, in the next tutorial about [environment](https://github.com/BabylonJS/Babylon.js/wiki/15-Environment).

Download source code [HERE](http://www.babylonjs.com/tutorials/14 - Advanced Texturing/14 - Advanced Texturing.zip)