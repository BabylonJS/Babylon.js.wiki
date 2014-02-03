Babylon.js provides many way to locate and rotate your meshs.

The basic way to define the position of a mesh is the following:
```javascript
mesh.position = new BABYLON.Vector3(x, y, z);
```

The translation is applied **AFTER** the rotation which can be set with euler angles or quaternions:
```javascript
mesh.rotation = new BABYLON.Vector3(x, y, z); // Euler
mesh.rotationQuaternion = new BABYLON.Quaternion(x, y, z, w); // Quaternion
```

The rotation is computed in the object local space. ```rotation``` will be used if ```rotationQuaternion```  property is null (This is the default behavior). ```rotationQuaternion``` is used if both are set.

Furthermore, you also have two others properties to define the rotation in world space:
```javascript
mesh.worldRotation = new BABYLON.Vector3(x, y, z); // Euler
mesh.worldRotationQuaternion = new BABYLON.Quaternion(x, y, z, w); // Quaternion
```

The world rotation will be applied after the local space rotation. ```worldRotation``` will be used if ```worldRotationQuaternion```  property is null (This is the default behavior). ```worldRotationQuaternion``` is used if both are set.

If you want to apply a translation of the local space you have to use the following code:
```javascript
mesh.setPositionWithLocalVector(new BABYLON.Vector3(x, y, z));
```

You can also get the current position of the object but in local space and not in parent space with the following code:
```javascript
var localPosition = mesh.getPositionExpressedInLocalSpace();
```

If you want to add an extra translation expressed in local space you have to use the following code:
```javascript
mesh.locallyTranslate(new BABYLON.Vector3(x, y, z));
```
Each time you call it with the same vector, it will move your mesh whereas setPositionWithLocalVector will move it only the first time. http://jsfiddle.net/gwenaelhagenmuller/35uFf/12/
