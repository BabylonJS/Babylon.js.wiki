In order to support incremental loading (introduced by v1.5.0), you just have to go to [this page](http://www.babylonjs.com/converter.html).

You can then browse for a _.babylon_ file and the page will return a zip file containing the _.incremental.babylon_ file alongside associated resources (_.babylonmeshdata_ files).

These files can be used just like a standard _.babylon_ scene except that they will allow **Babylon.js** to load meshes and textures on the fly.

You have to put the _.babylonmeshdata_ files in the same folder as the _.incremental.babylon_ file.

The Espilit demo on the [main site](http://www.babylonjs.com) uses incremental loading if you want an example.
