# Babylon – Basic Scene

## What you could expect
In this tutorial, we are going to create a basic 3D scene, using the last 3D JavaScript engine: Babylon JS.
![Babylon JS 01](https://v8vjsa.bn1.livefilestore.com/y2pdToJ041S9mTuIXViFlFFEzwpiepk2a9oG3sZmSGb0VOARrB9U8MlpKpO_NJ7A88M_ZqwelQeskSAJsTKwqZG-m1Q9O8LsbszBh_aE2efbFs/01.png?psid=1)

_Final result_

## How can I do this ?
You can develop this scene very easily. Be sure to have 2 things before you start:
* A WebGL compatible browser (e.g. “IE 11” on Windows 8)
* [BabylonJS](http://www.babylonjs.com/) source code


### The web part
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

Then add a canvas element to the scene and a bit of CSS. This canvas is an HTML5 element, wich will be used to draw our scene.
* In the -body- part:
```html
<div id="rootDiv">
<canvas id="renderCanvas"></canvas>
</div>
```

* And in the -head- part, we put our CSS to view the canvas in maximum size:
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

### The JavaScript part
Now we have an empty web page, ready to display 3D! Let magic happen by adding the Babylon JavaScript source code in the head section:
```javascript
<script src="babylon.js"></script>
```

Then finally, at the end of our web page, load the engine and create your scene! A scene is composed by:
* The Babylon engine
* A scene object
* A camera
* At least one light
* A render loop, to display your scene continuously 

Loading the engine…
```javascript
<script type="text/javascript">
  var canvas = document.getElementById("renderCanvas");
  var engine = new BABYLON.Engine(canvas, true);
```

And let your imagination run wild as you create incredible scenes like this one:
```javascript
  var scene = new BABYLON.Scene(engine);
  var camera = new BABYLON.ArcRotateCamera("Camera", 1, 0.8, 10, new BABYLON.Vector3(0, 0, 0), scene);
  var light0 = new BABYLON.PointLight("Omni", new BABYLON.Vector3(0, 0, 10), scene);
  var origin = BABYLON.Mesh.CreateSphere("origin", 10, 1.0, scene);
  scene.activeCamera.attachControl(canvas);
  engine.runRenderLoop(function () {
  scene.render();
});
</script>
```

And you are already done!	
Now, you should see your sphere in 3D within your browser. You don’t? Try to download the complete source code [HERE](www.nothing.com).

## Next step
Now you are ready to go further and learn how to create more elements like sphere, boxes, etc.


