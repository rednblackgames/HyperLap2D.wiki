**[Current Export format : 0.1.1]**

HyperLap2D export data into JSON format. This makes easely to render your compositions to any engine!

Exported data are saved into `.dt` format that contains a single JSON object, file is minimized so default values are omitted. The main file is `project.dt` and contains all basic informations about your HyperLap2D project. It is organized as follow:
- `pixelToWorld` : how many pixels should be 1 World Unit
- `originalResolution` : resolution of the original assets
    * `name` : name of the resolution
    * `width` : width in pixels
    * `height` : height in pixels
    * `base` : size used to calculate automatic texture scaling, 0 for width, 1 for height
- `resolutions` : array of supported resolution in the same format of `originalResolution`
- `scenes` : array of object that contains only `sceneName`
- `libraryItems` : array of composites, for library items that can be placed on the scene at runtime with code
- `libraryActions` : array of actions, to create actions at runtime from node graph representation with a single line of code

Example of `project.dt` file
```JSON
{
  "pixelToWorld": 3,
  "originalResolution": {
    "name": "orig",
    "width": 1920,
    "height": 1080
  },
  "scenes": [
    {
      "sceneName": "MainScene"
    },
    {
      "sceneName": "scene2"
    }
  ],
  "libraryItems": {
    "item1": {
      ...
    },
    "item2": {
      ...
    }
  },
  "libraryActions": {
    "action1": {
      ...
    },
    "action2": {
      ...
    }
  }
}
```

## Scenes

Each scene is exported in its own `.dt` file placed in `/scenes` directory. This file contains some basic informations as well as of all placed objects with their position:

- `sceneName` : name of the scene
- `lightsPropertiesVO` : describe ambient light
    * `enable` : boolean, true if scene use lights
    * `ambientColor` : array of 4 float value (in the range 0-1) for RGBA values
    * `lightType` : with type of light should be applied, supported `BRIGHT`, `DIFFUSE`, `DIRECTIONAL`
    * `directionalRays` : rays number for directional light
    * `directionalDegree` : degree of directional light
    * `directionalColor` : array of 4 float value (in the range 0-1) for RGBA values
- `physicsPropertiesVO` : describe ambient physic system
    * `enabled` : boolean, true if scene use physic
    * `gravityX` : x component of gravity force
    * `gravityY` : y component of gravity force
- `verticalGuides` : array of float values that indicate X coordinate of a vetical debug guideline
- `horizontalGuides` : array of float values that indicate X coordinate of a horizontal debug guideline
- `composite` : description of root scene and nested composites

Example of `<scene name>.dt` file
```JSON
{
  "sceneName": "MainScene",
  "composite": {
    ...
  },
  "physicsPropertiesVO": {
      "enabled": true,
      "gravityX":-1,
      "gravityY":-9
  },
  "lightsPropertiesVO": {
    "enabled": true,
    "ambientColor": [
      0.050980393,
      0.050980393,
      0.050980393,
      0.25882354
    ],
    "lightType": "DIRECTIONAL",
    "directionalRays": 300,
    "directionalDegree": -45,
    "directionalColor": [
      0.47843137,
      0.3137255,
      0.3137255,
      1
    ]
  },
  "verticalGuides": [
    358.5,
    0
  ],
  "horizontalGuides": [
    639.56464,
    0
  ]
}
```

### Composite object

It's the main container for any kind of objects that can be attached to the scene, it has a hierarchical recursive structure as follow:

- `sImages` : array of all images
- `sImage9patchs` : array of all 9-patches
- `sLabels` : array of all labels
- `sComposites` : array of composite info objects, each element has:
    * `width` : width in world unit
    * `height` : height in world unit
    * `automaticResize` : true if size should be dynamically calculated
    * `scissorsEnabled` : true if scissor should be applied to this composite
    * `composite` : ... recursive of the main composite object
- `sParticleEffects` : array of all particle effects
- `sLights` : array of all lights
- `sSpineAnimations` : array of all Spine animation
- `sSpriteAnimations` : array of all Sprite animations
- `layers` : array of all layers, each element has:
    * `layerName` : name of the layer
    * `isLocked` : if layer is locked or not
    * `isVisible` : if layer is visible or not

```JSON
{
    "sImages": [
      ...
    ],
    "sImage9patchs": [
      ...
    ],
    "sLabels": [
      ...
    ],
    "sComposites": [
      ...
    ],
    "sParticleEffects": [
      ...
    ],
    "sLights": [
      ...
    ],
    "sSpineAnimations": [
      ...
    ],
    "sSpriteAnimations": [
      ...
    ],
    "layers": [
      {
        "layerName": "Default",
        "isLocked": true,
        "isVisible": true
      },
      {
        "layerName": "Levels",
        "isVisible": true
      }
    ]
}
```  

### Main Item
Any object has different properties based on its type, however every object has a common base that describe core informations:
