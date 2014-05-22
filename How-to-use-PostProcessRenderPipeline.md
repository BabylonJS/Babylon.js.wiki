# How to use Post Process Render Pipeline

Post Process Renders pipelines allow you to create a chain of post processes and attach it to a camera.
A render pipeline can be managed by enabling and disabling some effects and displaying a specific pass for debugging.


## Base Render Pipeline

![](https://raw.githubusercontent.com/michael-korbas/Babylon.js/Docs/Docs/RenderPipeline/Resources/Architecture.png)

Renders Pipelines are composed of serval classes.

| Class | Description |
|--------|--------|
|**`BABYLON.PostProcessRenderPipelineManager`**| Managing all pipelines, allow you to enable or disable an effect, displaying a pass of post process for debugging.|
|**`BABYLON.PostProcessRenderPipeline`**|Set of effects that can be ordered.|
|**`BABYLON.PostProcessRenderEffect`**|A render effect is a smart postprocess who can manage their own instances itself.|
|**`BABYLON.PostProcessRenderPass`**|A render pass is a render texture that you can use in differents render effects.|

## Reference

### BABYLON.PostProcessRenderPipelineManager

<center>`new BABYLON.PostProcessRenderPipelineManager();`</center><br>


| Method | Description |
|--------|--------|
|**`PostProcessRenderPipelineManager()`**|Create a new instance of PostProcessRenderPipelineManager.|
|**`addPipeline(renderPipeline)`**|Add a new pipeline to an instance of PostProcessRenderPipelineManager.|
|**`attachCamerasToRenderPipeline(renderPipelineName, cameras, unique)`**|Attach a render pipeline to a list(or unique) of cameras|
|**`detachCamerasFromRenderPipeline(renderPipelineName, cameras)`**|Detach a render pipeline from a list(or unique) of cameras|
|**`enableEffectInPipeline(renderPipelineName, renderEffectName, cameras)`**|Enable an effect in a pipeline for a list(or unique) of cameras|
|**`disableEffectInPipeline(renderPipelineName, renderEffectName, cameras)`**|Disable an effect in a pipeline for a list(or unique) of cameras|
|**`enableDisplayOnlyPass(renderPipelineName, passName, cameras)`**|Enable displaying of a specific pass used in a specific render pipeline, for a list(or unique) of cameras|
|**`disableDisplayOnlyPass(renderPipelineName, passName, cameras)`**|Disable displaying of a specific pass used in a specific render pipeline, for a list(or unique) of cameras|
|**`update`**|Update all pipelines.|


### BABYLON.PostProcessRenderPipeline

<center>`new BABYLON.PostProcessRenderPipeline(BABYLON.Engine engine, string name);`</center><br>

| Method | Description |
|--------|--------|
|**`PostProcessRenderPipeline(engine, name)`**|Create a new instance of PostProcessRenderPipeline.|
|**`addEffect(renderEffect)`**|Add a new render effect to the pipeline.|


### BABYLON.PostProcessRenderEffect

<center>`new BABYLON.PostProcessRenderEffect(BABYLON.Engine engine, string name, string postProcessType, number ratio, BABYLON.Texture.SAMPLING_MODE samplingMode, bool singleInstance);`</center><br>

| Method | Description |
|--------|--------|
|**`PostProcessRenderEffect(engine, name, postProcessType, ratio, samplingMode, singleInstance)`**|Create a new instance of PostProcessRenderEffect.|
|**`addPass(renderPass)`**|Add a new pass to the effect.|
|**`addRenderEffectAsPass(renderEffect)`**|Add a render effect as a pass.|
|**`removePass(renderPass)`**|Delete a pass from the effect.|

<br>

| Attribut | Description |
|--------|--------|
|**`parameters`**|Callback used for passing extra parameters on a post process.|

### BABYLON.PostProcessRenderPass

<center>`new BABYLON.PostProcessRenderPass(BABYLON.Scene scene, string name, object size, BABYLON.Mesh[] renderList, function(){} beforeRender, function(){} afterRender)`</center><br>

| Method | Description |
|--------|--------|
|**`PostProcessRenderPass(scene, name, size, renderList, beforeRender, afterRender)`**|Create a new instance of PostProcessRenderPass.|
|**`setRenderList(meshes)`**|Update the renderList.|


## Let's play with Render Pipeline

### Simple Pipeline

```
var canvas = document.getElementById("renderCanvas");
var engine = new BABYLON.Engine(canvas, true);
var scene = new BABYLON.Scene(engine);


var camera = new BABYLON.FreeCamera("Camera", new BABYLON.Vector3(0, 0, -10), scene);
var light0 = new BABYLON.PointLight("Omni0", new BABYLON.Vector3(0, 100, 100), scene);
var sphere = BABYLON.Mesh.CreateSphere("Sphere", 16, 3, scene);

camera.attachControl(canvas);


var postProcessRenderPipelineManager = new BABYLON.PostProcessRenderPipelineManager();

var postProcessStandardPipeline = new BABYLON.PostProcessRenderPipeline(engine, "standardPipeline");

var blackAndWhiteEffect = new BABYLON.PostProcessRenderEffect(engine, "blackAndWhite", BABYLON.BlackAndWhitePostProcess, 1.0);
postProcessStandardPipeline.addEffect(blackAndWhiteEffect);

var horizontalBlurEffect = new BABYLON.PostProcessRenderEffect(engine, "horizontalBlurEffect", BABYLON.BlurPostProcess, 1.0);
horizontalBlurEffect.parameters = function(effect) { 
	effect.setFloat2("screenSize", canvas.width, canvas.height);
    effect.setVector2("direction", new BABYLON.Vector2(1.0, 0.0));
    effect.setFloat("blurWidth", 2.0);
};
postProcessStandardPipeline.addEffect(horizontalBlurEffect);
renderPipelineManager.addPipeline(postProcessStandardPipeline);

postProcessRenderPipelineManager.attachCamerasToRenderPipeline("standardPipeline", camera);

var renderLoop = function () {
	renderPipelineManager.update();
	scene.render();
};

engine.runRenderLoop(renderLoop);
```

http://jsfiddle.net/michael_korbas/nPkND/3/

### Advanced Pipeline
Coming soon...