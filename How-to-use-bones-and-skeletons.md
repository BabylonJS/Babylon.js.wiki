Babylon.js supports bones animations for your meshes.

![Bones](http://www.babylonjs.com/Screenshots/bones.jpg)

### Basics
Basically a skeleton (```BABYLON.Skeleton```) contains a hierarchy of bones (```BABYLON.Bone```). A bone is defined by a name, a parent (can be null) and a transformation matrix.

Here are the constructors:
```
BABYLON.Skeleton = function (name, id, scene)
BABYLON.Bone = function (name, skeleton, parentBone, matrix)
```

To add a new bone to a skeleton just create a new bone and add it to ```skeleton.bones``` array.

A bone can contains [animations](https://github.com/BabylonJS/Babylon.js/wiki/07-Animation) to animate its ```matrix``` property.

A skeleton can be applied to a mesh through the ```mesh.skeleton``` property.

### Loading bones
Skeletons and bones can be loaded from .babylon files (FBX and Blender exporter support bones generation).

Here is a sample of how to load a boned mesh and how to launch skeleton animation:

```Javascript
BABYLON.SceneLoader.ImportMesh("him", "Scenes/Dude/", "Dude.babylon", scene, function (newMeshes, particleSystems, skeletons) {
    var dude = newMeshes[0];
    
    dude.rotation.y = Math.PI;
    dude.position = new BABYLON.Vector3(0, 0, -80);
        
    scene.beginAnimation(skeletons[0], 0, 100, true, 1.0);
});
```

A complete running example can be found [here](http://www.babylonjs.com/index.html?BONES)
