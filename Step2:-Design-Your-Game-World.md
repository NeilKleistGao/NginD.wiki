# How to write JSON files
Now we take `worlds/welcome.json` as an example:

```json
{
    "world-name": "welcome",
    "background-color": "#000000FF",
    "size": {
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
Everything in the game world is an entity object. You can create an entity like this:
```json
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
  ],
  "children": [
  ]
},
```
+ `id` & `name`: You can find entities in the world by given id or name. Generally speaking, id is used by the engine itself (like physics simulation) while names are used by you yourself because they are easy to recognize and remember
+ `position`: Where to put this entity
+ `scale`: How you stretch the entity. You can set them negative to flip the entity
+ `rotate`: How you rotate the entity
+ `z-order`: The z-order is greater, the priority of rendering is lower and it can be displayed on the top
+ `components`: An entity is just an entity and it provides no function. If you want to add some features, you need to use components.
+ `children`: AN entity may have some children entities that inherit some properties from their parent object.

## Component
```json
{
  "type": "Label",
  "name": "Label",
  "font": "manaspc.ttf",
  "size": 36,
  "text": "Welcome to Engine-D!",
  "color": "#FFFFFFFF",
  "alignment": 2
}
```
There are assorted components in the engine, like label or sprite. you can use them to implement some functions.

Nevertheless, each component has totally different variables so it's impossible for me to introduce them all in a chapter.
You can find details in the document. In the later content, we will also introduce some of them when we need to use them.

# Create 3 worlds we need
## Welcome World
We need a background image, a title and a piece of hint information in the welcome world:
```json
{
  "world-name": "welcome",
  "background-color": "#000000FF",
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
      "z-order": 1,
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
      "name": "background",
      "position": {
        "x": 300,
        "y": 400
      },
      "scale": {
        "x": 4.167,
        "y": 3.125
      },
      "rotate": 0,
      "z-order": 0,
      "components": [
        {
          "type": "Sprite",
          "name": "Sprite",
          "filename": "sprites.png",
          "shader": "sprite",
          "boundary": {
            "left-bottom": {
              "x": 0,
              "y": 0
            },
            "right-up": {
              "x": 144,
              "y": 256
            }
          },
          "color": "#FFFFFFFF"
        }
      ]
    },
    {
      "id": 3,
      "name": "info",
      "position": {
        "x": 300,
        "y": 100
      },
      "scale": {
        "x": 1,
        "y": 1
      },
      "rotate": 0,
      "z-order": 1,
      "components": [
        {
          "type": "Label",
          "name": "Label",
          "font": "manaspc.ttf",
          "size": 24,
          "text": "Press Space to Start",
          "color": "#FFFFFFFF",
          "alignment": 2
        }
      ]
    }
  ],
  "components": [
  ]
}
```
Here are two components used in the scene: Sprite and Label.

A Sprite is described like this:

```json
{
  "type": "Sprite",
  "name": "Sprite",
  "filename": "sprites.png",
  "shader": "sprite",
  "boundary": {
    "left-bottom": {
      "x": 0,
      "y": 0
    },
    "right-up": {
      "x": 144,
      "y": 256
    }
  },
  "color": "#FFFFFFFF"
}
```

+ `type`: the type of component
+ `name`: the name of this component
+ `filename`: the texture file
+ `shader`: the shader program's name. the default program is `sprite`
+ `boundary`: a rect object used for clipping in texture
+ `color`: the color mask of this sprite

A Label is described like this:

```json
{
  "type": "Label",
  "name": "Label",
  "font": "manaspc.ttf",
  "size": 24,
  "text": "Press Space to Start",
  "color": "#FFFFFFFF",
  "alignment": 2
}
```
+ `font`: the font file of this label
+ `size`: font size
+ `text`: the text to show
+ `color`: text color
+ `alignment`: the alignment of this label. There are 3 kinds of alignment: 0 stands for align-left, 1 for align-center, and 2 for align-right

## Game World
```json
{
  "world-name": "game",
  "background-color": "#000000FF",
  "camera": {
    "x": 300,
    "y": 400
  },
  "children": [
    {
      "id": 1,
      "name": "score",
      "position": {
        "x": 600,
        "y": 800
      },
      "scale": {
        "x": 1,
        "y": 1
      },
      "anchor": {
        "x": 1,
        "y": 0.5
      },
      "rotate": 0,
      "z-order": 1,
      "components": [
        {
          "type": "Label",
          "name": "Label",
          "font": "manaspc.ttf",
          "size": 18,
          "text": "Score:0",
          "color": "#FFFFFFFF",
          "alignment": 1
        }
      ]
    },
    {
      "id": 2,
      "name": "background",
      "position": {
        "x": 300,
        "y": 400
      },
      "scale": {
        "x": 4.167,
        "y": 3.125
      },
      "rotate": 0,
      "z-order": 0,
      "components": [
        {
          "type": "Sprite",
          "name": "Sprite",
          "filename": "sprites.png",
          "shader": "sprite",
          "boundary": {
            "left-bottom": {
              "x": 0,
              "y": 0
            },
            "right-up": {
              "x": 144,
              "y": 256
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

## Score World
```json
{
    "world-name": "score",
    "background-color": "#000000FF",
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
        "y": 500
      },
      "scale": {
        "x": 1,
        "y": 1
      },
      "rotate": 0,
      "z-order": 1,
      "components": [
        {
          "type": "Label",
          "name": "Label",
          "font": "manaspc.ttf",
          "size": 36,
          "text": "Your Score: 0",
          "color": "#FFFFFFFF",
          "alignment": 2
        }
      ]
    },
    {
      "id": 2,
      "name": "background",
      "position": {
        "x": 300,
        "y": 400
      },
      "scale": {
        "x": 4.167,
        "y": 3.125
      },
      "rotate": 0,
      "z-order": 0,
      "components": [
        {
          "type": "Sprite",
          "name": "Sprite",
          "filename": "sprites.png",
          "shader": "sprite",
          "boundary": {
            "left-bottom": {
              "x": 0,
              "y": 0
            },
            "right-up": {
              "x": 144,
              "y": 256
            }
          },
          "color": "#FFFFFFFF"
        }
      ]
    },
    {
      "id": 3,
      "name": "info",
      "position": {
        "x": 300,
        "y": 100
      },
      "scale": {
        "x": 1,
        "y": 1
      },
      "rotate": 0,
      "z-order": 1,
      "components": [
        {
          "type": "Label",
          "name": "Label",
          "font": "manaspc.ttf",
          "size": 24,
          "text": "Press Space to Continue",
          "color": "#FFFFFFFF",
          "alignment": 2
        }
      ]
    }
  ],
  "components": [
  ]
}
```

# Switch different worlds
Now we need to react to players' behaviors. When players press the space, we should start the game.

We create a state machine in the welcome world and it can receive all keyboard events and respond to them. You can use `sm.sh` to create a state machine in the script folder.

Then edit this Lua script file:
```lua
GameStarter = class("GameStarter")

function GameStarter:ctor()
end

function GameStarter:enter()
    self.move("Idle")
end

function GameStarter:updateIdle()
    if Input:getKeyReleased(KEY_CODE.SPACE) then
        Game:destroyAndLoadWorld("game")
    end
end

function GameStarter:exit()
end
```

You need to attach this script to the welcome world:
```json
"components": [
  {
    "type": "StateMachine",
    "name": "GameStarter",
    "driver-script": "game_starter.lua",
    "classname": "GameStarter",
    "subscription": [
    ]
  }
]
```

Try it in your game!