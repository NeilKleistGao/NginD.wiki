## Use Two Background Image
Now we modify `game.json` so that we have totally two sprites as background:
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
      "name": "background1",
      "position": {
        "x": 300,
        "y": 400
      },
      "scale": {
        "x": 4.3,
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
              "x": 1,
              "y": 0
            },
            "right-up": {
              "x": 143,
              "y": 256
            }
          },
          "color": "#FFFFFFFF"
        }
      ]
    },
    {
      "id": 3,
      "name": "background2",
      "position": {
        "x": 900,
        "y": 400
      },
      "scale": {
        "x": 4.3,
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
              "x": 1,
              "y": 0
            },
            "right-up": {
              "x": 143,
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

## Move Your Sprite
We add a state machine called `Scroller`:
```lua
Scroller = class("Scroller")

function Scroller:ctor()
  self.speed = -20.0
  self.pos = 0.0
end

function Scroller:enter()
  self.pos = self.game_object:getPositionX()
  self.move("Roll")
end

function Scroller:updateRoll(delta)
  local dx = delta * self.speed
  self.pos = self.pos + dx

  if self.pos <= -300.0 then
    self.pos = 900.0
  end

  self.game_object:setPositionX(self.pos)
end

function Scroller:exit()
end
```

Here is the usage of function `setPositionX`:

![Screenshot from 2021-10-30 16-54-34.png](https://i.loli.net/2021/10/30/LhrNWQbPpZudiCU.png)

You can get all document about `EntityObject` [here](https://ngind-doc.netlify.app/classngind_1_1objects_1_1entityobject).
Now understanding how to set and get is enough for us.

Then attach it to both two background objects:
```json
{
  "type": "StateMachine",
  "name": "Scroller",
  "driver-script": "scroller.lua",
  "classname": "Scroller",
  "subscription": [
  ]
}
```

Now run your game, and you can find the background would repeat infinitely!