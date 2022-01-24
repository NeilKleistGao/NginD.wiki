## What is Prefab
If you've ever used Unity3D, you may be familiar with `prefab`. Prefab is a kind of game object which can be designed like a template and loaded in a runtime game. You can pre-define your bullet prefab. When you shoot in your game, you need not create a bullet object by repeating adding all kinds of components, but just instantiate a bullet prefab.

You should put your prefab files in `config/prefabs` like this:
```json
{
  "name": "spin",
  "position": {
    "x": 0,
    "y": 0
  },
  "scale": {
    "x": 2,
    "y": 2
  },
  "rotate": 0,
  "z-order": 0,
  "components": [
    {
      "type": "Sprite",
      "name": "Sprite",
      "filename": "dice.png",
      "shader": "sprite",
      "boundary": {
        "left-bottom": {
          "x": 0,
          "y": 0
        },
        "right-up": {
          "x": 80,
          "y": 64
        }
      },
      "color": "#FFFFFFFF"
    },
    {
      "type": "StateMachine",
      "name": "Spin",
      "driver-script": "spin.lua",
      "classname": "Spin",
      "subscription": [
      ],
      "args": [
        {
          "name": "direction",
          "value": -1
        }
      ]
    }
  ]
}
```

## Create Prefab for Pipes

## Use a Factory to Add Pipes in Your World
