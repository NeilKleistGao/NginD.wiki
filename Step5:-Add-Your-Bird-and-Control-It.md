## Create A Lovely Bird And Let It Fly
You need to use [Asprite](https://www.aseprite.org/) to create an animation, exporting packed image like this:

![anim.png](https://s2.loli.net/2022/01/24/xmPQi4DTsck8apo.png)

After you finished your animation creation, you can add a bird into your game scene:
```json
{
      "id": 4,
      "name": "bird",
      "position": {
        "x": 100,
        "y": 312
      },
      "scale": {
        "x": 1.2,
        "y": 1.2
      },
      "rotate": 0,
      "z-order": 2,
      "components": [
        {
          "type": "Sprite",
          "name": "Sprite",
          "filename": "anim.png",
          "shader": "sprite",
          "boundary": {
            "left-bottom": {
              "x": 0,
              "y": 0
            },
            "right-up": {
              "x": 26,
              "y": 22
            }
          },
          "color": "#FFFFFFFF"
        },
        {
          "type": "RigidBody",
          "name": "RigidBody",
          "init-position": {
            "x": 100,
            "y": 312
          },
          "init-angle": 0,
          "angular-damping": 0,
          "linear-damping": 0,
          "rigid-type": 2,
          "fixed-rotation": false,
          "gravity-scale": 1,
          "friction": 1,
          "density": 0.01,
          "category": 1,
          "mask": 1,
          "shape": {
            "name": "polygon",
            "data": {
              "length": 1,
              "vertex": [
                {"x":  20, "y": 18}
              ]
            }
          }
        },
        {
          "type": "StateMachine",
          "name": "Bird",
          "driver-script": "bird.lua",
          "classname": "Bird",
          "subscription": [
          ]
        },
        {
          "type": "Animation",
          "name": "Animation",
          "anim-name": "FlappyBird",
          "loop": false,
          "auto-play": false,
          "start": "FlappyBird"
        }
      ],
      "children": []
    }
```

In script `bird.lua`, you can add a state to let it fly when players press the space:
```lua
Bird = class("Bird")

function Bird:ctor()
  self.rigid = nil
  self.anim = nil
end

function Bird:enter()
  self.rigid = engine.RigidBody.getComponent(self.game_object)
  self.anim = engine.AsepriteAnimation.getComponent(self.game_object)
  self.move("Play")
end

function Bird:updatePlay()
  if Input:getKeyReleased(KEY_CODE.SPACE) then
    self:fly()
  end
end

function Bird:fly()
  self.rigid:setVelocity(engine.vec2(0, 20))
  self.anim:play("fly")
end


function Bird:exit()
end

```

## Fail When Bird Dives Into The Ground/Pipes