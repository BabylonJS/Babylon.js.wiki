**Babylon.js** uses a JSON file format for describing scenes.

You can find the complete loader code here: https://github.com/BabylonJS/Babylon.js/blob/master/Babylon/Tools/babylon.sceneLoader.js

##  Basic types
.babylon files uses the following convention for basic types:
* **Vector3**: An array of 3 floats ([x, y, z]). Example: [1.1, 2.2, 3.3]
* **Vector4**: An array of 4 floats ([x, y, z, w]). Example: [1.1, 2.2, 3.3, 4.4]
* **Color3**: An array of 3 floats between 0 and 1 ([r, g, b]). Example: [0.2, 0.3, 0.5]
* **Matrix**: An array of 16 floats exposed with row first convention
* **Boolean**: true or false

##  Global structure
The global structure of a .babylon file is the following:

{

    "_autoClear_": boolean,

    "_clearColor_": color3,

    "_ambientColor_": color3,

    "_gravity_": vector3,

    "_cameras_": array of Cameras (see below),

    "_activeCamera_": string,

    "_lights_": array of Lights (see below),

    "_materials_": array of Materials (see below),

    "_meshes_": array of Meshes (see below),

    "_multiMaterials_": array of MultiMaterials (see below),

    "_shadowGenerators_": array of ShadowGenerators (see below),

    "_skeletons_": array of Skeletons (see below)

}

##  Cameras
A camera is defined by the following JSON:

{

    "_name_": string,

    "_id_": string,

    "_position_": vector3,

    "_target_": vector3,

    "_fov_": float,

    "_minZ_": float,

    "_maxZ_": float,
            
    "_speed_": float,

    "_inertia_": float,

    "_checkCollisions_": boolean,

    "_applyGravity_": boolean,

    "_ellipsoid_": vector3

}

##  Lights
A light is defined by the following JSON:

{

    "_name_": string,

    "_id_": string,

    "_type_": int (0 for point light, 1 for directional, 2 for spot and 3 for hemispheric),

    "_position_": vector3,

    "_direction_": vector3,

    "_angle_": float (for spot lights),

    "_exponent_": float (for spot lights),

    "_groundColor_": color3 (for hemispheric lights),

    "_intensity_": float,

    "_diffuse_": color3,

    "_specular_": color3

}

##  Materials
A material is defined by the following JSON:

{

    "_name_": string,

    "_id_": string,

    "_ambient_": color3,

    "_diffuse_": color3,

    "_specular_": color3,

    "_specularPower_": float,

    "_emissive_": color3,

    "_alpha_": float,

    "_backFaceCulling_": boolean,

    "_diffuseTexture_": Texture (see below),

    "_ambientTexture_": Texture (see below),

    "_opacityTexture_": Texture (see below),

    "_reflectionTexture_": Texture (see below),

    "_emissiveTexture_": Texture (see below),

    "_specularTexture_": Texture (see below),

    "_bumpTexture_": Texture (see below),

}

##  Textures
A texture is defined by the following JSON:

{

    "name": string (filename),

    "level": float (between 0 and 1),

    "hasAlpha": boolean,

    "coordinatesMode": int (0 = explicit, 1 spherical, 2 = planar, 3 = cubic, 4 = projection, 5 = skybox),

    "uOffset": float,

    "vOffset": float,

    "uScale": float,

    "vScale": float,
                
    "uAng": float,

    "vAng": float,

    "wAng": float,

    "wrapU": boolean,

    "wrapV": boolean,

    "coordinatesIndex": int,

    "animations": array of Animations (see below, can be omitted)

}

## MultiMaterials 
A multiMaterial is defined by the following JSON:

{

    "name": string,

    "id": string,

    "materials": array of int (which are the indices of refered materials)

}

##  Meshes 
A mesh is defined by the following JSON:

{

    "name": string,

    "id": string,

    "materialId": string,

    "position": vector3,

    "rotation": vector3 (can be omitted),

    "rotationQuaternion": vector4 (can be omitted),

    "scaling": vector3,

    "isVisible": boolean,

    "isEnabled": boolean,

    "checkCollisions": boolean,

    "billboardMode": int (0 = None, 1 = X, 2 = Y, 4 = Z, 7 = All),

    "receiveShadows": boolean,

    "positions": array of floats (3 per vertex),

    "normals": array of floats (3 per vertex),

    "uvs": array of floats (2 per vertex),

    "uvs2": array of floats (2 per vertex) which is the 2nd texture coordinates (can be omitted),

    "colors": array of floats (3 per vertex) which is the per vertex color (can be omitted),

    "matricesIndices": array of ints (4 per vertex) which is the matrices indices for bones (can be omitted),

    "matricesWeights": array of floats (4 per vertex) which is the matrices weights for bones (can be omitted),

    "indices": array of ints (3 per face),

    "subMeshes": array of SubMeshes (see below),

    "animations": array of Animations (see below, can be omitted)
}

## SubMeshes
A subMesh is defined by the following JSON:

{

    "materialIndex": int,

    "verticesStart": int,

    "verticesCount": int,

    "indexStart": int,

    "indexCount": int

}

## Animations
An animation can be defined by the following JSON:

{

    "dataType": int (0 = float, 1 = vector3, 2 = quaternion, 3 = matrix),

    "framePerSecond": int,

    "loopBehavior": int (0 = relative, 1 = cycle, 2 = constant),

    "name": string,

    "property": string,

    "keys": array of AnimationKeys (see below),

    "autoAnimate": boolean,

    "autoAnimateFrom": int,

    "autoAnimateTo": int,

    "autoAnimateLoop": boolean

}

## AnimationKeys
An animationKey is defined by the following JSON:

{

    "frame": int,

    "values": array of float (depending of animated value)

}

## ShadowGenerators
A shadowGenerator is defined by the following JSON:

{

    "useVarianceShadowMap": boolean,

    "mapSize": int (between 64 and 2048, must be a power of 2),

    "lightId": string,

    "renderList": array of string (which are IDs of meshes)
}

## Skeletons
A skeleton is defined by the following JSON:

{

    "name": string,

    "id": string,

    "bones": array of Bones (see below)

}

## Bones
A bone is defined by the following JSON:

{

    "parentBoneIndex": int, 

    "name": string,

    "matrix": matrix,

    "animations": array of Animations (must be of matrix type)

}

##  Example
Here is a simple example of .babylon file:
```
{
    "autoClear": true,
    "clearColor": [
        0,
        0,
        0
    ],
    "ambientColor": [
        0,
        0,
        0
    ],
    "gravity": [
        0,
        -9.81,
        0
    ],
    "cameras": [
        {
            "name": "Camera",
            "id": "Camera",
            "position": [
                7.4811,
                5.3437,
                -6.5076
            ],
            "target": [
                -0.3174,
                0.8953,
                0.3125
            ],
            "fov": 0.8576,
            "minZ": 0.1,
            "maxZ": 100,
            "speed": 1,
            "inertia": 0.9,
            "checkCollisions": false,
            "applyGravity": false,
            "ellipsoid": [
                0.2,
                0.9,
                0.2
            ]
        }
    ],
    "activeCamera": "Camera",
    "lights": [
        {
            "name": "Sun",
            "id": "Sun",
            "type": 1,
            "position": [
                0.926,
                7.3608,
                14.1829
            ],
            "direction": [
                -0.347,
                -0.4916,
                -0.7987
            ],
            "intensity": 1,
            "diffuse": [
                1,
                1,
                1
            ],
            "specular": [
                1,
                1,
                1
            ]
        }
    ],
    "materials": [
        {
            "name": "Material",
            "id": "Material",
            "ambient": [
                0.8,
                0.8,
                0.8
            ],
            "diffuse": [
                0.64,
                0.64,
                0.64
            ],
            "specular": [
                0.5,
                0.5,
                0.5
            ],
            "specularPower": 50,
            "emissive": [
                0,
                0,
                0
            ],
            "alpha": 1,
            "backFaceCulling": true,
            "diffuseTexture": {
                "name": "Metal1.png",
                "level": 1,
                "hasAlpha": 1,
                "coordinatesMode": 0,
                "uOffset": 0,
                "vOffset": 0,
                "uScale": 1,
                "vScale": 1,
                "uAng": 0,
                "vAng": 0,
                "wAng": 0,
                "wrapU": true,
                "wrapV": true,
                "coordinatesIndex": 0
            }
        },
        {
            "name": "Material.001",
            "id": "Material.001",
            "ambient": [
                0.8,
                0.8,
                0.8
            ],
            "diffuse": [
                0.64,
                0.64,
                0.64
            ],
            "specular": [
                0.5,
                0.5,
                0.5
            ],
            "specularPower": 50,
            "emissive": [
                0,
                0,
                0
            ],
            "alpha": 1,
            "backFaceCulling": true,
            "diffuseTexture": {
                "name": "concrete5.png",
                "level": 1,
                "hasAlpha": 1,
                "coordinatesMode": 0,
                "uOffset": 0,
                "vOffset": 0,
                "uScale": 5,
                "vScale": 5,
                "uAng": 0,
                "vAng": 0,
                "wAng": 0,
                "wrapU": true,
                "wrapV": true,
                "coordinatesIndex": 0
            }
        }
    ],
    "meshes": [
        {
            "name": "Plane",
            "id": "Plane",
            "materialId": "Material.001",
            "position": [
                0.0172,
                -2.9787,
                -0.5184
            ],
            "rotation": [
                0,
                0,
                0
            ],
            "scaling": [
                87.1479,
                0.8635,
                87.1479
            ],
            "isVisible": true,
            "isEnabled": true,
            "checkCollisions": false,
            "billboardMode": 0,
            "receiveShadows": true,
            "positions": [
                -1,
                0,
                -1,
                1,
                0,
                -1,
                -1,
                0,
                1,
                1,
                0,
                1
            ],
            "normals": [
                0,
                1,
                0,
                0,
                1,
                0,
                0,
                1,
                0,
                0,
                1,
                0
            ],
            "uvs": [
                0.0001,
                0.0001,
                0.9999,
                0.0001,
                0.0001,
                0.9999,
                0.9999,
                0.9999
            ],
            "indices": [
                0,
                1,
                2,
                1,
                3,
                2
            ],
            "subMeshes": [
                {
                    "materialIndex": 0,
                    "verticesStart": 0,
                    "verticesCount": 4,
                    "indexStart": 0,
                    "indexCount": 6
                }
            ]
        },
        {
            "name": "Cube",
            "id": "Cube",
            "materialId": "Material",
            "position": [
                0,
                0,
                0
            ],
            "rotation": [
                0,
                0,
                0
            ],
            "scaling": [
                1,
                1,
                1
            ],
            "isVisible": true,
            "isEnabled": true,
            "checkCollisions": false,
            "billboardMode": 0,
            "receiveShadows": false,
            "positions": [
                1,
                -1,
                1,
                1,
                -1,
                -1,
                -1,
                -1,
                1,
                1,
                1,
                1,
                -1,
                1,
                1,
                1,
                1,
                -1,
                1,
                1,
                1,
                1,
                -1,
                -1,
                1,
                -1,
                -1,
                1,
                1,
                -1,
                -1,
                -1,
                -1,
                -1,
                -1,
                -1,
                -1,
                1,
                -1,
                -1,
                -1,
                1,
                1,
                1,
                1,
                1,
                -1,
                1,
                -1,
                1,
                1,
                -1,
                -1,
                -1,
                -1,
                1,
                -1,
                1,
                1,
                1,
                1,
                1,
                -1,
                1,
                -1,
                -1,
                1,
                1,
                -1,
                -1,
                1,
                -1,
                -1,
                1,
                1,
                -1,
                -1,
                1,
                1,
                -1,
                1,
                -1,
                -1,
                1,
                -1,
                1,
                1
            ],
            "normals": [
                0.5773,
                -0.5773,
                0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                0.5773,
                0.5773,
                0.5773,
                -0.5773,
                0.5773,
                0.5773,
                0.5773,
                0.5773,
                -0.5773,
                0.5773,
                0.5773,
                0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                0.5773,
                0.5773,
                0.5773,
                0.5773,
                -0.5773,
                0.5773,
                -0.5773,
                0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                -0.5773,
                0.5773,
                0.5773,
                0.5773,
                0.5773,
                0.5773,
                -0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                0.5773,
                -0.5773,
                0.5773,
                -0.5773,
                -0.5773,
                0.5773,
                -0.5773,
                0.5773,
                0.5773
            ],
            "uvs": [
                0.5,
                0.5,
                0.5,
                0,
                0,
                0.5,
                0.5,
                1,
                0,
                1,
                0.5,
                0.5,
                0.5,
                1,
                0,
                0.5,
                0.5,
                0.5,
                0.5,
                1,
                0,
                0.5,
                0.5,
                0.5,
                0.5,
                1,
                1,
                0.5,
                0.5,
                0.5,
                0.5,
                0,
                0,
                0.5,
                0,
                0,
                0,
                0.5,
                0.5,
                1,
                0,
                1,
                0,
                0.5,
                0.5,
                1,
                0,
                1,
                1,
                1,
                1,
                0.5,
                0.5,
                0,
                0,
                0,
                0,
                0.5
            ],
            "indices": [
                0,
                1,
                2,
                3,
                4,
                5,
                0,
                6,
                7,
                8,
                9,
                10,
                11,
                12,
                13,
                14,
                15,
                16,
                1,
                17,
                2,
                4,
                18,
                5,
                19,
                20,
                21,
                22,
                23,
                10,
                12,
                24,
                25,
                26,
                27,
                28
            ],
            "subMeshes": [
                {
                    "materialIndex": 0,
                    "verticesStart": 0,
                    "verticesCount": 29,
                    "indexStart": 0,
                    "indexCount": 36
                }
            ],
            "animations": [
                {
                    "dataType": 1,
                    "framePerSecond": 30,
                    "loopBehavior": 1,
                    "name": "position animation",
                    "property": "position",
                    "keys": [
                        {
                            "frame": 0,
                            "values": [
                                0,
                                0,
                                0.0291
                            ]
                        },
                        {
                            "frame": 1,
                            "values": [
                                0,
                                0,
                                0.0291
                            ]
                        },
                        {
                            "frame": 30,
                            "values": [
                                0,
                                0,
                                10
                            ]
                        },
                        {
                            "frame": 60,
                            "values": [
                                0,
                                0,
                                9.975
                            ]
                        },
                        {
                            "frame": 90,
                            "values": [
                                0,
                                0,
                                0
                            ]
                        },
                        {
                            "frame": 250,
                            "values": [
                                0,
                                0,
                                0
                            ]
                        }
                    ]
                },
                {
                    "dataType": 1,
                    "framePerSecond": 30,
                    "loopBehavior": 1,
                    "name": "rotation animation",
                    "property": "rotation",
                    "keys": [
                        {
                            "frame": 0,
                            "values": [
                                -0.016,
                                0,
                                0
                            ]
                        },
                        {
                            "frame": 30,
                            "values": [
                                -0.016,
                                0,
                                0
                            ]
                        },
                        {
                            "frame": 60,
                            "values": [
                                -6.2832,
                                0,
                                0
                            ]
                        },
                        {
                            "frame": 250,
                            "values": [
                                -6.2832,
                                0,
                                0
                            ]
                        }
                    ]
                }
            ],
            "autoAnimate": true,
            "autoAnimateFrom": 0,
            "autoAnimateTo": 250,
            "autoAnimateLoop": true
        }
    ],
    "multiMaterials": [],
    "shadowGenerators": [
        {
            "useVarianceShadowMap": true,
            "mapSize": 1024,
            "lightId": "Sun",
            "renderList": [
                "Cube"
            ]
        }
    ],
    "skeletons": []
}
```