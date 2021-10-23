# How to write JSON files
Now we take `worlds/welcome.json` as an example:

```json
{
    "world-name": "welcome",
    "background-color": "#000000FF",
    "size": {
      "width": 600,
      "height": 800
    },
    "camera": {
      "x": 300,
      "y": 400
    },
    "children": [
      {
        "id": 1,
        "name": "title",
        "position": {
          "x": 300,
          "y": 700
        },
        "scale": {
          "x": 1,
          "y": 1
        },
        "rotate": 0,
        "z-order": 0,
        "components": [
          {
            "type": "Label",
            "name": "Label",
            "font": "manaspc.ttf",
            "size": 36,
            "text": "Flappy Bird",
            "color": "#FFFFFFFF",
            "alignment": 2
          }
        ]
      },
      {
        "id": 2,
        "name": "icon",
        "position": {
          "x": 300,
          "y": 400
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
            "filename": "bird.png",
            "shader": "sprite",
            "boundary": {
              "left-bottom": {
                "x": 0,
                "y": 0
              },
              "right-up": {
                "x": 48,
                "y": 48
              }
            },
            "color": "#FFFFFFFF"
          }
        ]
      }
    ],
    "components": [
    ]
  }
```

You can learn how to organize your world by writing JSON files before the visual editor is supported.

## Basic Properties
There are some basic properties belonging to the world:
```json
"world-name": "welcome",
"background-color": "#000000FF",
"camera": {
  "x": 300,
  "y": 400
}
```

+ `world-name`: The name of this world. you can load a new world by giving a specified name. So make sure each world has a unique name.
+ `background-color`: The background color in this world. It's written in hex RGBA format.
+ `camera`: It describes the initial position of the camera.

## Entity
## Component

# Create 3 worlds we need
## Welcome World
## Game World
## Score World
# Switch different worlds