Actions are a simple way to add interactions in your scenes. An action is launched when its trigger is fired.

For instance you can specify that when the user clicks (or touches) a mesh, an action is executed.

# How to use it
To use actions you have to attach an `BABYLON.ActionManager` to a mesh or to your scene:
`mesh.actionManager = new BABYLON.ActionManager(scene);`

Once the ActionManager is created, you can start registering actions:
`mesh.actionManager.registerAction(new BABYLON.InterpolateValueAction(BABYLON.ActionManager.OnPickTrigger, light, "diffuse", BABYLON.Color3.Black(), 1000))`

For instance this action will animate the `light.diffuse` property to black in 1000ms when the user will pick the mesh.

You can also chain actions:
`mesh.actionManager.registerAction(new BABYLON.InterpolateValueAction(BABYLON.ActionManager.OnPickTrigger, light, "diffuse", BABYLON.Color3.Black(), 1000))
        .then(new BABYLON.SetValueAction(BABYLON.ActionManager.NoneTrigger, mesh.material, "wireframe", false))`

In this case the first click will animate the `light.diffuse` property, the second click will set `mesh.material` to false. The third one will start again and will animate the `light.diffuse` property and so on...

Finally, you can add condition to your actions. In this case, actions are launched when the trigger is fired if the condition is true:
`
var condition1 = new BABYLON.PredicateCondition(sphere.actionManager, function () {
    return light1.diffuse.equals(BABYLON.Color3.Red());
});
sphere.actionManager.registerAction(new BABYLON.InterpolateValueAction(BABYLON.ActionManager.OnPickTrigger, camera, "alpha", 0, 500, condition1));
`

In this example, the `camera.alpha` property will be animated to 0 in 500ms when the user clicks the sphere only if the `light1.diffuse` property is equal to red.

# Triggers

# Actions

# Conditions
