By default, babylon.js comes with an importer for .babylon files.

You can also create your own importer by providing a specific object to the ```BABYLON.SceneLoader.RegisterPlugin``` function.

This object must have three properties:
* A list of supported file extensions (```extensions```)
* An ```importMesh``` function to import specific meshes
* A ```load``` function to import complete scene

Here is a sample importer object:
```javascript
    BABYLON.SceneLoader.RegisterPlugin({
        extensions: ".babylon",
        importMesh: function (meshesNames, scene, data, rootUrl, then) {
        },
        load: function (scene, data, rootUrl, then) {
        }
    });
```

* ```meshesNames``` is the names of meshes to import
* ```scene``` parameter is the scene to load data into
* ```data``` paramter is the string representation of the file to load
* ```rootUrl``` defines the root URL of your assets
* ```then``` parameter is a callback to call when importation is complete. 