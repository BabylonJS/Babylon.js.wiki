## What you could expect
Today we are going to learn how to manage shadows in Babylon JS. Shadows are now becoming dynamics, and they are now generated depending of a light.

![Shadows](http://www.babylonjs.com/tutorials/17 - Shadows/17.png)

_Final result_

## How can I do this ?

Shadows are easy to generate using the last function of Babylon JS: “ShadowGenerator”. This function is using a Shadow map: a map of your scene generated from the light’s point of view, as you can see here:

![Shadows2](http://www.babylonjs.com/tutorials/17 - Shadows/17-1.png)

So the two parameters of this shadows generator are going to be the size of this map, and the light used for shadow map's computation.
```javascript
var shadowGenerator = new BABYLON.ShadowGenerator(1024, light);
```

Now, you have to define which shadows will be rendered. Here we want the shadow of our torus, but you can “push” any mesh you want:
```javascript 
shadowGenerator.getShadowMap().renderList.push(torus);
```


And finally, you will have to define where shadows will be displayed by setting to true a mesh parameter:
```javascript
ground.receiveShadows = true;
```

**Options**

If you want to go further, you can choose if you want to use the “varianceShadowMap” parameter:
```javascript
shadowGenerator.useVarianceShadowMap = false;
```

It is _True_ by default, because it is useful to decrease the aliasing of the shadow, but if you want to reduce computation time, be free to change it.

At least, remember that this shadow generator can only be used with one light: if you want to generate more than one shadow, then you have to create more than one shadow generator.

## About the light
Only directional ligths can cast shadows:

```
var light = new BABYLON.DirectionalLight("dir01", new BABYLON.Vector3(-1, -2, -1), scene);
```

You must also define a position for your light (because Babylon.js must define a point of view to create the shadow map):

```
light.position = new BABYLON.Vector3(20, 40, 20);
```

Please note that you should have to move the position to define the area where the shadows are seen.

## Next step
Now that you are becoming a real professional about Babylon, maybe it’s time to go deeper in the code to manipulate complex shaders, mesh, or texture. You can also participate to this project by going in our Github page: [https://github.com/BabylonJS/Babylon.js](https://github.com/BabylonJS/Babylon.js)

Download source code [HERE](http://www.babylonjs.com/tutorials/17 - Shadows/17 - Shadows.zip)