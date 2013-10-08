In order to support incremental loading (introduced by v1.5.0), you just have to go to [this page](http://www.babylonjs.com/converter.html).

You can then browse for a _.babylon_ file and the page will return a .zip containing the _.incremental.babylon_ file alongside associated resources (_.babylonmeshdata_ files).

These files can be used just like a standard .babylon scene except that they will allow Babylon.js to load meshes and textures on the fly
