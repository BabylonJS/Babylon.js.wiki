## What you could expect
In this tutorial, we are going to create a basic 3D scene with BabylonJS.
![Babylon JS 01](http://www.babylonjs.com/tutorials/01%20-%20Basic%20scene/01.png)

_Final result_

## How can I do this ?
You can develop this scene very easily in 2 simple steps.

Before you start, be sure to have a WebGL compatible browser (e.g. “IE 11” on Windows 8.1).


### The Web Part
First of all, create a basic HTML5 web page (Visual Studio is your friend):

```html
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml">
 <head>
 <meta http-equiv="Content-Type" content="text/html; charset=utf-8"/>
    <title>Babylon - Basic scene</title>
 </head>
 <body>
 </body>
</html>
```

Then add a canvas element to the scene and a bit of CSS. The canvas is an HTML5 element, which will be used to draw our scene.
* In the ```<body>``` part:
```html
<div id="rootDiv">
  <canvas id="renderCanvas"></canvas>
</div>
```

* And in the ```<head>``` part, we put our CSS to view the canvas in maximum size:
```css
<style>
   html, body, div, canvas {
            width: 100%;
            height: 100%;
            padding: 0;
            margin: 0;
            overflow: hidden;
    }
</style>
```

### The JavaScript Part
Now we have an empty web page, ready to display 3D! Let magic happen by adding the Babylon JavaScript source code in the ```<head>``` section:
```javascript
<script src="babylon.js"></script>
<script src="hand.js"></script>
```
(if you don't already have those files, you can find them here: https://github.com/BabylonJS/Babylon.js, and here: http://handjs.codeplex.com/)

Then finally, at the end of our web page(after```</body>```, load the engine and create your scene! A scene is composed of:
* The Babylon engine
* A scene object
* A camera
* At least one light
* A render loop, to display your scene continuously 

Loading the engine…
```javascript
</body>

<script type="text/javascript">

  // Get the canvas element from our HTML below
  var canvas = document.getElementById("renderCanvas");
  // Load BABYLON 3D engine
  var engine = new BABYLON.Engine(canvas, true);
```

And let your imagination run wild as you create incredible scenes like this one:
```javascript
  var scene = new BABYLON.Scene(engine);
  
  // Creating a camera looking to the zero point (0,0,0), a light, and a sphere of size 1
  var camera = new BABYLON.ArcRotateCamera("Camera", 1, 0.8, 10, new BABYLON.Vector3(0, 0, 0), scene);
  var light0 = new BABYLON.PointLight("Omni", new BABYLON.Vector3(0, 0, 10), scene);
  var origin = BABYLON.Mesh.CreateSphere("origin", 10, 1.0, scene);

  // Attach the camera to the scene
  scene.activeCamera.attachControl(canvas);
  
  // Once the scene is loaded, just register a render loop to render it
  engine.runRenderLoop(function () {
    scene.render();
  });

</script>
</html>
```

And you are already done! Now, you should see your sphere in 3D within your browser.

Don't hesitate to download the complete source code [HERE](http://www.babylonjs.com/tutorials/01%20-%20Basic%20scene/01 - Basic scene.zip).

## Next step
Now you are ready to go further and learn how to create more elements like sphere, boxes, etc.

[02-Basic elements](https://github.com/BabylonJS/Babylon.js/wiki/02-Basic-elements)

