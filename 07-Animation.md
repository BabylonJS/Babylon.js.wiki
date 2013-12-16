## What you could expect
Your scene is beginning to look great, but it is very static. To put dynamic in it, we are going to learn how to move your meshes as you decide.

![Elements](http://www.babylonjs.com/tutorials/07 - Animation/07.png)

_Final result_

## How can I do this ?

There is two different ways of doing animations in your scene. The first possibility is to define a collection of keys and saying your object situation at each key. The second one is for more complex animations, when you change animation code at run time.

**1 - Basic animation**

The animation is based on objects called Animation (!!). An Animation is defined by various properties and a collection of keys. Every key represents the value of the Animation at a given time.
To achieve our today’s scene, we begin by creating our environment:

```javascript
function createSceneTuto(engine) {
    //Basic scene
    //As usual: [scene, light, camera]
    
    //Creation of sphere
    var box1 = BABYLON.Mesh.CreateBox("Box1", 10.0, scene);
    box1.position.x = -20;
```

Our goal: move this “box1”. First, create our Animation object:

```javascript
var animationBox = new BABYLON.Animation(
"tutoAnimation",
"scaling.x",
30,
BABYLON.Animation.ANIMATIONTYPE_FLOAT,
BABYLON.Animation.ANIMATIONLOOPMODE_CYCLE);
```

Many information are in the parameters:

1. Name of this animation, nothing more.

1. The property concerned. This can be any mesh property, depending of what you want to change. Here we want to scale an object on X axis, so it will be “scaling.x”.

1. Frame per second requested: highest FPS possible in this animation

1. Type of this change. Here you say what kind of value will be modified: is it a float (e.g. a translation), a vector (e.g. a direction), or a quaternion. Exact values are:

  * _BABYLON.Animation.ANIMATIONTYPE_FLOAT_
  * _BABYLON.Animation.ANIMATIONTYPE_VECTOR3_
  * _BABYLON.Animation.ANIMATIONTYPE_QUATERNION_

5.Finally, you have to advise what kind of behavior this animation will take at their upper limit:

* Use previous values and increment it: _BABYLON.Animation.ANIMATIONLOOPMODE_RELATIVE_
* Restart from initial value: _BABYLON.Animation.ANIMATIONLOOPMODE_CYCLE_
* Keep their final value: _BABYLON.Animation.ANIMATIONLOOPMODE_CONSTANT_

Now that we have our Animation object, it is time to say how those values will be modified. In our case, we want to scale our box, but not in a linear way: it must be faster when it became larger, and slower when it became thinner. So:

```javascript
// An array with all animation keys
var keys = [];  

   //At the animation key 0, the value of scaling is "1"
    keys.push({
        frame: 0,
        value: 1
    });

    //At the animation key 20, the value of scaling is "0.2"
    keys.push({
        frame: 20,
        value: 0.2
    });

    //At the animation key 100, the value of scaling is "1"
    keys.push({
        frame: 100,
        value: 1
    });
```

Next, two important step:
* Adding the animation array to the animation object:

```javascript
animationBox.setKeys(keys);
```
* Link this animation to our box:

```javascript
box1.animations.push(animationBox);
```

Finally, you can launch your animation in one line of code, at any time in your application:
```javascript
scene.beginAnimation(box, 0, 100, true);
```
You can also choose to only play a part of the animation (here from 0 to 100), and choose to loop this animation (here is true).

And you are done! Don't hesitate to combine many animation for one object by pushing different transformation ;)

**2 - Controlling animations**

Each animation has a property called ```currentFrame``` that indicates the current animation key.

You can also define the functions used to interpolate between keys. By default these functions are the following:

```
BABYLON.Animation.prototype.floatInterpolateFunction = function (startValue, endValue, gradient) {
    return startValue + (endValue - startValue) * gradient;
};

BABYLON.Animation.prototype.quaternionInterpolateFunction = function (startValue, endValue, gradient) {
    return BABYLON.Quaternion.Slerp(startValue, endValue, gradient);
};

BABYLON.Animation.prototype.vector3InterpolateFunction = function (startValue, endValue, gradient) {
    return BABYLON.Vector3.Lerp(startValue, endValue, gradient);
};
```

**3 - Complex animation**

The complex animation let you choose everything at each frame of the animation (each tick). The code computed at run time must be located in this function:
```javascript
scene.registerBeforeRender(function () {
	//Your code here
});
```

This function can be very useful for complex animation like games, where characters have to move depending on many parameters.

Don’t hesitate to combine those two types of animations: if well done it’s very powerful.


## Next step
Your scene is now becoming dynamic, and all your meshes can move in all directions! Feel free to try different animations on different objects, then go back to learn all about [Sprites](https://github.com/BabylonJS/Babylon.js/wiki/08-Sprites).

Download source code [HERE](http://www.babylonjs.com/tutorials/07 - Animation/07 - Animation.zip)