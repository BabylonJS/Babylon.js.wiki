To create the minified version of Babylon.js you can:

1. Download the code and use the following includes (be aware to have the babylon folder at the root of your site. If you want to use your own shaders in this case, you just have to reference them with a "./" at beginning): 
```
<script src="hand.minified-1.1.1.js"></script>
<script src="Babylon/Tools/babylon.math.js"></script>
<script src="Babylon/Tools/babylon.database.js"></script>
<script src="Babylon/Tools/babylon.tools.js"></script>
<script src="Babylon/babylon.engine.js"></script>
<script src="Babylon/babylon.node.js"></script>
<script src="Babylon/Culling/babylon.boundingSphere.js"></script>
<script src="Babylon/Culling/babylon.boundingBox.js"></script>
<script src="Babylon/Culling/babylon.boundingInfo.js"></script>
<script src="Babylon/Lights/babylon.light.js"></script>
<script src="Babylon/Lights/babylon.pointLight.js"></script>
<script src="Babylon/Lights/babylon.spotLight.js"></script>
<script src="Babylon/Lights/babylon.hemisphericLight.js"></script>
<script src="Babylon/Lights/babylon.directionalLight.js"></script>
<script src="Babylon/Lights/Shadows/babylon.shadowGenerator.js"></script>
<script src="Babylon/Collisions/babylon.collider.js"></script>
<script src="Babylon/Cameras/babylon.camera.js"></script>
<script src="Babylon/Cameras/babylon.freeCamera.js"></script>
<script src="Babylon/Cameras/babylon.touchCamera.js"></script>
<script src="Babylon/Cameras/babylon.arcRotateCamera.js"></script>
<script src="Babylon/Cameras/babylon.deviceOrientationCamera.js"></script>
<script src="Babylon/Rendering/babylon.renderingManager.js"></script>
<script src="Babylon/Rendering/babylon.renderingGroup.js"></script>
<script src="Babylon/babylon.scene.js"></script>
<script src="Babylon/Mesh/babylon.vertexBuffer.js"></script>
<script src="Babylon/Mesh/babylon.mesh.js"></script>
<script src="Babylon/Mesh/babylon.subMesh.js"></script>
<script src="Babylon/Materials/textures/babylon.baseTexture.js"></script>
<script src="Babylon/Materials/textures/babylon.texture.js"></script>
<script src="Babylon/Materials/textures/babylon.cubeTexture.js"></script>
<script src="Babylon/Materials/textures/babylon.renderTargetTexture.js"></script>
<script src="Babylon/Materials/textures/babylon.mirrorTexture.js"></script>
<script src="Babylon/Materials/textures/babylon.dynamicTexture.js"></script>
<script src="Babylon/Materials/textures/babylon.videoTexture.js"></script>
<script src="Babylon/Materials/babylon.effect.js"></script>
<script src="Babylon/Materials/babylon.material.js"></script>
<script src="Babylon/Materials/babylon.standardMaterial.js"></script>
<script src="Babylon/Materials/babylon.multiMaterial.js"></script>
<script src="Babylon/Tools/babylon.sceneLoader.js"></script>
<script src="Babylon/Tools/babylon.database.js"></script>
<script src="Babylon/Sprites/babylon.spriteManager.js"></script>
<script src="Babylon/Sprites/babylon.sprite.js"></script>
<script src="Babylon/Layer/babylon.layer.js"></script>
<script src="Babylon/Particles/babylon.particle.js"></script>
<script src="Babylon/Particles/babylon.particleSystem.js"></script>
<script src="Babylon/Animations/babylon.animation.js"></script>
<script src="Babylon/Animations/babylon.animatable.js"></script>
<script src="Babylon/Culling/Octrees/babylon.octree.js"></script>
<script src="Babylon/Culling/Octrees/babylon.octreeBlock.js"></script>
<script src="Babylon/Bones/babylon.bone.js"></script>
<script src="Babylon/Bones/babylon.skeleton.js"></script>
<script src="Babylon/Bones/babylon.skeleton.js"></script>
<script src="Babylon/PostProcess/babylon.postProcess.js"></script>
<script src="Babylon/PostProcess/babylon.postProcessManager.js"></script>
<script src="Babylon/PostProcess/babylon.passPostProcess.js"></script>
<script src="Babylon/PostProcess/babylon.blurPostProcess.js"></script>
<script src="Babylon/PostProcess/babylon.refractionPostProcess.js"></script>
<script src="Babylon/PostProcess/babylon.blackAndWhitePostProcess.js"></script>
<script src="Babylon/PostProcess/babylon.convolutionPostProcess.js"></script>
```
2. Use this command line tool: http://www.babylonjs.com/JSKompactor.zip with the following command line: JSKompactor.exe
```
/i:"Babylon/Tools/babylon.math.js,Babylon/Tools/babylon.tools.js,Babylon/babylon.engine.js,Babylon/babylon.node.js,Babylon/Culling/babylon.boundingSphere.js,Babylon/Culling/babylon.boundingBox.js,Babylon/Culling/babylon.boundingInfo.js,Babylon/Lights/babylon.light.js,Babylon/Lights/babylon.pointLight.js,Babylon/Lights/babylon.spotlight.js,Babylon/Lights/babylon.directionalLight.js,Babylon/Lights//Shadows/babylon.shadowGenerator.js,Babylon/Lights/babylon.hemisphericLight.js,Babylon/Collisions/babylon.collider.js,Babylon/Cameras/babylon.camera.js,Babylon/Cameras/babylon.freeCamera.js,Babylon/Cameras/babylon.touchCamera.js,Babylon/Cameras/babylon.deviceOrientationCamera.js,Babylon/Cameras/babylon.arcRotateCamera.js,Babylon/babylon.scene.js,Babylon/Mesh/babylon.vertexBuffer.js,Babylon/Mesh/babylon.mesh.js,Babylon/Mesh/babylon.subMesh.js,Babylon/Materials/textures/babylon.baseTexture.js,Babylon/Rendering/babylon.renderingGroup.js,Babylon/Rendering/babylon.renderingManager.js,Babylon/Materials/textures/babylon.texture.js,Babylon/Materials/textures/babylon.cubeTexture.js,Babylon/Materials/textures/babylon.renderTargetTexture.js,Babylon/Materials/textures/babylon.mirrorTexture.js,Babylon/Materials/textures/babylon.dynamicTexture.js,Babylon/Materials/textures/babylon.videoTexture.js,Babylon/Materials/babylon.effect.js,Babylon/Materials/babylon.material.js,Babylon/Materials/babylon.standardMaterial.js,Babylon/Materials/babylon.multiMaterial.js,Babylon/Tools/babylon.database.js,Babylon/Tools/babylon.sceneLoader.js,Babylon/Sprites/babylon.spriteManager.js,Babylon/Sprites/babylon.sprite.js,Babylon/Layer/babylon.layer.js,Babylon/Particles/babylon.particle.js,Babylon/Particles/babylon.particleSystem.js,Babylon/Animations/babylon.animation.js,Babylon/Animations/babylon.animatable.js,Babylon/Culling/Octrees/babylon.octree.js,Babylon/Culling/Octrees/babylon.octreeBlock.js,Babylon/Bones/babylon.bone.js,Babylon/Bones/babylon.skeleton.js,Babylon/PostProcess/babylon.postProcess.js,Babylon/PostProcess/babylon.postProcessManager.js,Babylon/PostProcess/babylon.passPostProcess.js,Babylon/PostProcess/babylon.blurPostProcess.js,Babylon/PostProcess/babylon.refractionPostProcess.js,Babylon/PostProcess/babylon.blackAndWhitePostProcess.js,Babylon/PostProcess/babylon.convolutionPostProcess.js" /o:"..\babylon.js" /w:".." /s:"Babylon/Shaders"
```