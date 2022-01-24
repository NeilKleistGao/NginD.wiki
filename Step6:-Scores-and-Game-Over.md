## Get One Score!
After we passed a pipe, we can get a score message:
```lua
function Pipe:updateRest(delta)
  local dx = delta * self.speed
  self.pos = self.pos + dx
  self.game_object:setPositionX(self.pos)

  if self.pos <= -30.0 then
    self.passed = true
    self.halt()
  end
end
```

We add a label so that it can show how many scores we have got:
```json
{
      "id": 1,
      "name": "score",
      "position": {
        "x": 288,
        "y": 512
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
      "z-order": 2,
      "components": [
        {
          "type": "Label",
          "name": "Label",
          "font": "manaspc.ttf",
          "size": 12,
          "text": "Score: 0",
          "color": "#FFFFFFFF",
          "alignment": 1
        },
        {
          "type": "StateMachine",
          "name": "ScoreLabel",
          "driver-script": "score_label.lua",
          "classname": "ScoreLabel",
          "subscription": [
            {
              "event-name": "Pass",
              "whitelist": ["__all__"]
            },
            {
              "event-name": "GameOver",
              "whitelist": ["__all__"]
            }
          ]
        }
      ]
    }
```

`score_label.lua`:

```lua
ScoreLabel = class("ScoreLabel")

function ScoreLabel:ctor()
  self.score = 0
  self.label = nil
end

function ScoreLabel:enter()
  self.label = engine.Label.getComponent(self.game_object)
  self.move("Idle")
end

function ScoreLabel:updateIdle()
end

function ScoreLabel:onPass()
  self.score = self.score + 1
  local text = "Score: "..tostring(self.score)
  self.label:setText(text)
end

function ScoreLabel:exit()
end

```

## Good Game, Well Play
When the game is over, we need to show the scores scene, so we add a function to `ScoreLabel`:
```lua
function ScoreLabel:onGameOver()
  print("score: "..tostring(self.score))
  Archive:setInteger("score", self.score)
  Archive:flush()
  if not Archive:getBoolean("training") then
    Game:destroyAndLoadWorld("score")
  end
end
```

And we should read score in the scores scene from the Archive:
```lua
ScoreGetter = class("ScoreGetter")

function ScoreGetter:ctor()
end

function ScoreGetter:enter()
  local label = engine.Label.getComponent(self.game_object)
  local score = Archive:getInteger("score", 0)
  label:setText("Your Score: "..tostring(score))
  self.halt()
end

function ScoreGetter:exit()
end
```