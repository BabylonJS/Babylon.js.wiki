## What you could expect
Now that you have learned about the camera types and how to place them into your scene, we will continue our tutorial series with learning about BabylonJS lights.

![Elements](http://www.babylonjs.com/Screenshots/testlight.jpg)

_A pretty sphere with multiple lights_

## How can I do this ?

You are already an expert at creating a basic scene from the previous tutorials, so we will jump right into the meat'n'potatoes of using BabylonJS's fun and powerful lights.  

IDEA: Maybe you could build a light-experimenting laboratory. You could create a large box, give it some dark StandardMaterial with a small amount of .emissiveColor so you can see in there... when you have no lights turned-on.  Set its .backFaceCulling = false so your lights will shine on the walls, floor, and ceiling.  Put your camera(s) inside the box, and start playing with lights... inside your new lighting laboratory.  Create some smaller meshes inside, too.  You might want to try our secret... 
```javascript
var ground = BABYLON.Mesh.CreateGround("gnd", 80, 80, 1, scene);
```
...make IT slightly bigger than your lab. Give IT a StandardMaterial and a small amount of .emissiveColor... and maybe a .diffuseTexture of hardwoodfloor.jpg!  I could go-on ALL DAY!  But let's get back to talking about lights.

Lights are used to produce the diffuse and specular color received by each pixel. This color is then used by materials to determine the final color of every pixel.  Babylon.js allows you to create and register as many lights as you want but know that a single StandardMaterial can only handle 4 simultaneous lights (the first four enabled lights of the scene's lights list).

During this tutorial, I will show you how to use every kind of light that is supported by babylon.js.

## Activating/Deactivating Lights ##

Every light can be activated or deactivated by calling its *setEnabled(true/false)* method.  You can also control the global intensity of any light... using the *intensity* property. It takes a floating point number in the range of 0 to *.  You might want to keep the intensity property values set below 2 for beginner experimenting.

Here we go... with our 4 cool BablylonJS light types:


- **The Point Light**

A point light is a light defined by an unique point in world space. The light is emitted in every direction from this point.  A good example of a point light is the sun.

You can control the color of any light... with the *diffuse* and *specular* properties:

```javascript
var light0 = new BABYLON.PointLight("Omni0", new BABYLON.Vector3(1, 10, 1), scene);
light0.diffuse = new BABYLON.Color3(1, 0, 0);
light0.specular = new BABYLON.Color3(1, 1, 1);
```
![](http://blogs.msdn.com/cfs-file.ashx/__key/communityserver-blogs-components-weblogfiles/00-00-01-44-73-metablogapi/8484.image_5F00_thumb_5F00_53D78E00.png)

_Red diffuse point light with white specular_

- **The Directional Light**

A directional light is defined by a direction (what a surprise!). The light is emitted from everywhere... toward a specific direction, and has an infinite range.  Like a point light, you can control the color of the light with the *diffuse* and *specular* properties:

```javascript
var light0 = new BABYLON.DirectionalLight("Dir0", new BABYLON.Vector3(0, -1, 0), scene);
light0.diffuse = new BABYLON.Color3(1, 0, 0);
light0.specular = new BABYLON.Color3(1, 1, 1);
```

![](http://blogs.msdn.com/cfs-file.ashx/__key/communityserver-blogs-components-weblogfiles/00-00-01-44-73-metablogapi/1563.image_5F00_1ECD8F81.png)

_Red diffuse directional light with white specular_

- **The Spot Light**

A spot light is defined by a position (2nd arg), a direction (3rd arg), an angle (4th arg), and an exponent (5th arg). These values define a cone of light starting from the position, emitting toward the direction. 

The angle defines the size (field of illumination) of the spotlight's conical beam (in radians), and the exponent defines the speed of the decay of the light with distance (the light's 'reach distance' or 'falloff rate').  And just like the other lights, you can control the color of the light with the *diffuse* and *specular* properties:

![](http://blogs.msdn.com/cfs-file.ashx/__key/communityserver-blogs-components-weblogfiles/00-00-01-44-73-metablogapi/7723.image_5F00_thumb_5F00_11F5CA14.png)

 _A simple drawing showing the shape of a spot light_

```javascript
var light0 = new BABYLON.SpotLight("Spot0", new BABYLON.Vector3(0, 30, -10), new BABYLON.Vector3(0, -1, 0), 0.8, 2, scene);
light0.diffuse = new BABYLON.Color3(1, 0, 0);
light0.specular = new BABYLON.Color3(1, 1, 1);
```

![](http://blogs.msdn.com/cfs-file.ashx/__key/communityserver-blogs-components-weblogfiles/00-00-01-44-73-metablogapi/1738.image_5F00_thumb_5F00_18AB6448.png)

_A red diffuse spot light with white specular, a 0.8 radians-wide cone, and an exponent of 2_

- **The Hemispheric Light**

A hemispheric light is an easy way to simulate realistic ambient environment light. A hemispheric light is defined by a direction to the sky (the 2nd arg in the constructor) and by 3 colors: one for the diffuse (the sky color - for pixels/faces facing upward), one for the ground (the color for pixels/faces facing downward), and one for the specular.

NOTE: Above, I used the terms 'upward' and 'downward'.  But keep in mind that the direction to the sky (the 2nd arg in the constructor) can be set to ANY direction.  So my use of 'upward' and 'downward' could be ANY direction as well.  They are dependent upon your choice for that 'direction to the sky'.  BabylonJS lets you operate in a 'topsy-turvy' world, if you so choose.  

Now back to creating the interesting hemispheric light:

```javascript
var light0 = new BABYLON.HemisphericLight("Hemi0", new BABYLON.Vector3(0, 1, 0), scene);
light0.diffuse = new BABYLON.Color3(1, 1, 1);
light0.specular = new BABYLON.Color3(1, 1, 1);
light0.groundColor = new BABYLON.Color3(0, 0, 0);
```

![](http://blogs.msdn.com/cfs-file.ashx/__key/communityserver-blogs-components-weblogfiles/00-00-01-44-73-metablogapi/4760.image_5F00_thumb_5F00_058CC84D.png)

_White/black hemispheric light - upward pixels white (diffuse), downward pixels black (groundColor)_

Currently, we do not have a top-notch demo with source code for all the BabylonJS lights.  But one is being written right this very minute!  Check back soon!

### Extra Information About BabylonJS One-Line Constructors: ###
Here is an example of a BabylonJS One-Line Constructor:
```javascript
var light0 = new BABYLON.SpotLight("Spot0", new BABYLON.Vector3(0, 30, -10), new BABYLON.Vector3(0, -1, 0), 0.8, 2, scene);
```
That ONE-LINE is all it takes to create a spot light.  We want BabylonJS scene item creation... to be as quick and simple as possible.  We also want the scene item to be SEEN/OPERATING with just one line of programming.  The Spot Light is a rather powerful scene item, and it takes quite a few arguments (args) in the constructor... in order for it to appear and operate in ONE LINE of code.  Each 'arg' of the one-line constructor... is setting a 'necessary initial property' on the scene item. By doing that, we KNOW that it will turn-on/operate with JUST that one line.

There are some properties which we set... 'behind-the-scenes'.  One such property is *intensity*.  We 'default' that property to a float 1.0 value.  We set that 'necessary initial property' FOR you.  We also call the light's *setEnabled(true)* method.

I want you to know two important things.  First, ALL properties on a spot light or ANY BabylonJS scene item, can be set AFTER the object has been constructed.  Second, if you so choose, you can null-out the args in the one-line constructor, and then set all the initial necessary properties YOURSELF... property by property.  You have already seen the fast/simple way to construct the spot light scene item.  Below is an example of the slower and less-simple way to construct a spot light.

```javascript
var light0 = new BABYLON.SpotLight("", new BABYLON.Vector3.Zero(), new BABYLON.Vector3.Zero(), 0, 0, scene);
light0.name = "My Slowly and Discretely Constructed Spot Light"
light0.position = new BABYLON.Vector3(0, 30, -10);
light0.direction = new BABYLON.Vector3(0, -1, 0);
light0.angle = 0.8;
light0.exponent = 2;
light0.intensity = 0.5;
light0.diffuse = new BABYLON.Color3(1, 1, 1);
light0.specular = new BABYLON.Color3(1, 1, 1);
light0.setEnabled(1);
```
Using this 'long method' of scene item constructing... is rarely necessary or wanted.  But we thought you should know that you CAN do constructing in this way, if you so choose.  We would never want to put any limits on coders and artists... our friends.

## Next Step ##
With the use of Babylon.js powerful lights, your scene is likely really starting to 'shine'.  And don't forget that you can ANIMATE light positions, directions, colors, and therefore create wonderful 'light shows'.  We'll talk about that soon, or have fun discovering how to do it on your own.  Maybe you could do light property settings inside the scene's render loop function.  Its fun and beautiful!

Guess what!  The NEXT tutorial... is about ANIMATION! [Click this and LET'S GO!](https://github.com/BabylonJS/Babylon.js/wiki/07-Animation)
