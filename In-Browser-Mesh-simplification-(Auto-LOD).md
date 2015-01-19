## About

Level of Details is a powerful tool that was added to BabylonJS in version 2.0 . The concept is rather simple - When the camera is in a certain distance from the mesh, lowering the amount of faces displayed will increase performance without the user noticing the reduction.

LOD requires the developer to add a few meshes to the original mesh. One of the ways to create those meshes is simplification. Many 3D tools offer various simplification algorithms. It is sometimes called Decimation.

Starting Version 2.0 Babylon offers an In-browser simplification functionality that works asynchronous while trying not to disturb the rendering process. Ths LOD levels will be automatically added to the scene after finishing the calculation.

## Usage - Simplifying a mesh

Any object of the class BABYLON.Mesh has a "simplify" function with the following signature:

```javascript
public simplify(settings: Array<ISimplificationSettings>,
                parallelProcessing: boolean = true,
                type: SimplificationType = SimplificationType.QUADRATIC,
                successCallback?: () => void);
```

### settings

A Simplification-Settings object has two parameters:
quality - a number between 0.0 and 1.0, defining the percentage of the decimation (1 being 100%)
distance - the distance from the object to which this LOD mesh will be added to. 
A simple example for an array of settings would be:

```javascript
[{ quality: 0.9, distance: 25 },
 { quality: 0.3, distance: 50 }]
```

For the typescript users and the "new" lovers exists a SimplificationSettings class. so this can also be done:

```javascript
var settings : Array<ISimplificationSettings> = []; //in JS: var settings = new Array();
settings.push(new BABYLON.SimplificationSettings(0.8, 60));
settings.push(new BABYLON.SimplificationSettings(0.4, 150));
```

### parallel processing
The code is run async. This flag sets the order of processing of each level. If set to true, all will run together. This will use more RAM (for a certain period of time) but will run quicker in general. There is a chance however, that the FPS will be reduces to an unaccepted level due to many parallel calculations between frames. Setting the flag to false will process one setting after the other. This will use only one single simplification object and will use less RAM. it can, however, take a little longer.

### type
To allow further types of simplification to be implemented (will be explained later, for those who are interested) the type of simplification should be stated. There is only one kind at the moment, BABYLON.SimplificationType.QUADRATIC. This is also the default value, if type is undefined.

### success callback
Since this is an asynchronous function (which returns immediately) a callback is required in order to run code after the simplification process is over.

This function will be called after the Auto-LOD process is successfully done. Not sure in which cases you will require that, but just in case you will - this is how you do it :-)

### usage example

```javascript
BABYLON.SceneLoader.ImportMesh("", "./", "DanceMoves.babylon", scene, (newMeshes, particleSystems, skeletons) => {
    newMeshes[1].simplify([{ quality: 0.9, distance: 25 }, { quality: 0.3, distance: 50 }], 
        false, BABYLON.SimplificationType.QUADRATIC, function() {
             alert("LOD finisehd, let's have a beer!");
        });
});
```

Demo - http://www.babylonjs-playground.com/#1ED15P

## Rules, Quirks and thing to pay attention to
Not all meshes can be simplified. Better - all meshes can be simplified, some however, should not be.

An object like a Box (if built in an optimal way, like the BABYLON.Mesh.CreateBox function) has no "extra faces" that can be removed. removing one single face will cause it to... not be a box. 

### A few "rules" to follow 

(and never forget, rules are meant to be broken!) :

1. Try simplifying meshes with more than 500 faces. Less than that will make no sense probably.
2. Best meshes to simplify are complex objects
3. Meshes like a plane will probably lose their shape after simplification. 
4. The lower the quality of the mesh the further the distance should be. This should not be linear - a complex mesh that was simplified to 90% will probably still look almost the same, but at 30% it is very obvious that the mesh was simplified. Lower quality simplification should have a large distance defined.
5. Try simplifying "whole" meshes. A mesh containing many distant objects on one will simplify rather poorly. LOD will work on such meshes poorly as well, since the position of the mesh is not actually the position of all mesh-parts. A good example are the while bar stools in the WCafe example. All are loaded as one single mesh, making them almost impossible to simplify (using this algorithm).

### Quirks

* Quadratic simplification can be calculated using many factors. Position, normals, colors, UV coordinates etc'. The more factor, the slower it will run (more calculations). The decision was made to stay with position only - this means that after simplification the UV coordinates will sometimes be a bit off. It is usually unnoticeable if you follow Rule nr. 4.
* Meshes might change their shape. Very noticeable with a small plane. 
* Meshes might suddenly have "holes" in them. This is due to the fact
* Meshes with submeshes (more than 1) would not be decimated correctly. This is not (yet) available. 

## Developing further simplification algorithms

If you want to add a new simplification algorithm there are a few steps that are required:

1. Create a class that implements the BABYLON.ISimplifier interface (and of course implement the function! :-) )
2. Add the type of simplification to the SimplificationType enum
3. Add the class init in the mesh.simplify function (the inner function "getSimplifier" should contain your type).
4. ???
5. Profit

## Accessing the simplification class directly

You can access the quadratic error decimation directly and play with its features.
You can do that by creating an object of the class QuadraticErrorSimplification

<pre>var decimator = new QuadraticErrorSimplification(meshToDecimate);</pre>

Afterwards you can play with the following object variables:

1. decimationIterations - max number of iterations of the decimation process. The simplification will (usually) stop before the max number of iterations, but it actually all depends on the next variable. Default : 100.
2. aggressiveness - The threshold that decides if a triangle is up for a deletion is decided using this variable. Making it to a low value (2, for example) will cause the decimation to be a little slower but more percise in selecting the triangles. Settings it to a high value (15 for example) will probably cause the decimation to end in 1 or 2 iterations, since a lot of triangles will be chosen for deletion. Anyhow once the quality is reached the process stops. The question - did it choose the better triangles to decimate! Default : 7.
3. syncIterations - the number of synchronous iterations inside the async iterations. Rather hard to explain, but a lower number will hurt the performance less but will make the process take a bit more time. If you need explanations look at the AsyncLoop class in babylon.tools.js or contact @raananw .

After setting the variables you run run the simplify function that will start the entire process:

<pre>simplify(settings, successCallback);</pre>

See the explanation above to understand what each variable is.