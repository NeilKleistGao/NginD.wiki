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

You can specify some arguments so that they can be modified after being loaded when the game has started.

## Create Prefab for Pipes
Now we start to create a prefab for our pipes in the game:
```json
{
  "name": "pipes",
  "position": {
    "x": 0,
    "y": 0
  },
  "scale": {
    "x": 1.8,
    "y": 2.5
  },
  "rotate": 0,
  "z-order": 1,
  "components": [
    {
      "type": "StateMachine",
      "name": "Pipe",
      "driver-script": "pipe.lua",
      "classname": "Pipe",
      "subscription": [
      ]
    }
  ],
  "children": [
    {
      "name": "pipe1",
      "position": {
        "x": 0,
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
          "type": "Sprite",
          "name": "Sprite",
          "filename": "sprites.png",
          "shader": "sprite",
          "boundary": {
            "left-bottom": {
              "x": 303,
              "y": 0
            },
            "right-up": {
              "x": 329,
              "y": 134
            }
          },
          "color": "#FFFFFFFF"
        },
        {
          "type": "RigidBody",
          "name": "RigidBody",
          "init-position": {
            "x": 0,
            "y": 500
          },
          "init-angle": 0,
          "angular-damping": 0,
          "linear-damping": 0,
          "rigid-type": 0,
          "fixed-rotation": true,
          "gravity-scale": 0,
          "friction": 1,
          "density": 0,
          "category": 1,
          "mask": 1,
          "shape": {
            "name": "polygon",
            "data": {
              "length": 1,
              "vertex": [
                {"x":  52, "y": 335}
              ]
            }
          }
        }
      ]
    },
    {
      "name": "pipe2",
      "position": {
        "x": 0,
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
          "type": "Sprite",
          "name": "Sprite",
          "filename": "sprites.png",
          "shader": "sprite",
          "boundary": {
            "left-bottom": {
              "x": 330,
              "y": 0
            },
            "right-up": {
              "x": 356,
              "y": 121
            }
          },
          "color": "#FFFFFFFF"
        },
        {
          "type": "RigidBody",
          "name": "RigidBody",
          "init-position": {
            "x": 0,
            "y": 100
          },
          "init-angle": 0,
          "angular-damping": 0,
          "linear-damping": 0,
          "rigid-type": 0,
          "fixed-rotation": true,
          "gravity-scale": 0,
          "friction": 1,
          "density": 0,
          "category": 1,
          "mask": 1,
          "shape": {
            "name": "polygon",
            "data": {
              "length": 1,
              "vertex": [
                {"x":  52, "y": 302.5}
              ]
            }
          }
        }
      ]
    }
  ]
}
```

This prefab includes two pipes in fact (one at the top and another at the bottom). Each pipe has its sprite and physical components. We use a Lua state machine to control their behaviors simultaneously:
```lua
Pipe = class("Pipe")

function Pipe:ctor()
  self.speed = -150.0
  self.pos = 0.0
  self.passed = false
end

function Pipe:enter()
  self.pos = self.game_object:getPositionX()
  self.move("Move")
end

function Pipe:updateMove(delta)
  local dx = delta * self.speed
  self.pos = self.pos + dx
  self.game_object:setPositionX(self.pos)

  if self.pos <= 80.0 then
    self.notifyAll("Pass", nil)
    self.move("Rest")
  end
end

function Pipe:updateRest(delta)
  local dx = delta * self.speed
  self.pos = self.pos + dx
  self.game_object:setPositionX(self.pos)

  if self.pos <= -30.0 then
    self.passed = true
    self.halt()
  end
end

function Pipe:exit()
  if self.passed then
    local gp = self.game_object:getParent()
    gp:removeChild(self.game_object)
  end
end

```

## Use a Factory to Add Pipes in Your World 
Finally, we need a factory to create those pipes and place them in the game:
```json
"components": [
    {
      "type": "StateMachine",
      "name": "PipesFactory",
      "driver-script": "pipes_factory.lua",
      "classname": "PipesFactory",
      "subscription": [
        {
          "event-name": "Pass",
          "whitelist": ["__all__"]
        }
      ]
    },
    {
      "type": "PhysicsWorld",
      "name": "PhysicsWorld",
      "gravity": {
        "x": 0,
        "y": -5
      }
    }
  ]
```
pipes_factory.lua:
```lua
PipesFactory = class("PipesFactory")

function PipesFactory:ctor()
  self.random = engine.Random()
  self.timer = 0.0
  self.list = {}
  self.head = 0
  self.tail = 0
end

function PipesFactory:enter()
  self.move("Idle")
end

function PipesFactory:updateIdle(delta)
  self.timer = self.timer - delta
  if self.timer <= 0.0 then
    self.move("Generate")
  end
end

function PipesFactory:updateGenerate()
  self.timer = self.timer + 1.5

  local pipe = PrefabFactory:loadPrefab("pipe")
  pipe:setPosition(engine.vec2(360, self.random:getRangeRandomNumber(-50, 50)))
  self.game_object:addChild("pipe", pipe)
  self.list[self.tail] = pipe
  self.tail = self.tail + 1

  self.move("Idle")
end

function PipesFactory:onPass(sender, data)
  self.list[self.head] = nil
  self.head = self.head + 1
end

function PipesFactory:exit()
end

```
