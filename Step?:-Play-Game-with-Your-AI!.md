You may be interested in how to play this game by AI! We have added a series of tools to do so.

Firstly, add a `trainer.lua` script to your bird:
```lua
Trainer = class("Trainer")

function Trainer:ctor()
    self.bird = nil
    self.env = nil
end

function Trainer:enter()
    local training = Archive:getBoolean("training") # the training state
    if not training then
        self.halt()
        return
    end

    if _G["env"] ~= nil then
        self.env = _G["env"]
    else
        local alg = engine.QLearning.create(2, 0.6, 0.8, 0)
        self.env = engine.Environment.create(nil, nil, alg, "q_learning.lua", "QLearningHelper")
        _G["env"] = self.env
    end

    self.bird = engine.StateMachine.getComponent(self.game_object, "Bird").this

    local agent = engine.Agent.create(self.game_object) # agent -> your bird
    agent:addAction("Bird", "wait") # do nothing
    agent:addAction("Bird", "fly") # press space
    self.env:setAgent(agent)

    local ob = engine.Observations.create(engine.Game.getInstance():getCurrentWorld()) # Get data from the world
    ob:addObservation("pos", "", "PipesFactory", "getNextPipePosition") # next pipe's position
    ob:addObservation("bird", "bird", "Bird", "getPosition") # bird's position
    ob:addObservation("gg", "bird", "Bird", "isGG") # is game ended
    self.env:setObservations(ob)
    self.move("Training")
end

function Trainer:updateTraining(delta)
    self.env:update()
end

function Trainer:onGameOver()
    self.env:update()
end

function Trainer:exit()
end
```

Then add those necessary functions:
```lua
PipesFactory = class("PipesFactory")
# ...
function PipesFactory:getNextPipePosition()
  if self == nil or self.tail - self.head == 0 then
    print(self.tail - self.head)
    return engine.vec2(360, 0)
  end

  return self.list[self.head]:getPosition()
end
```

```lua
Bird = class("Bird")
# ...
function Bird:getPosition()
  return self.game_object:getPosition()
end

function Bird:isGG()
  return self.gg
end
```

Now the AI will use the `Q Learning` algorithm to learn how to play this game.
If you don't want to replay the game by yourself, you can add this script to your welcome world:
```lua
function GameStarter:updateIdle(delta)
    if Input:getKeyReleased(KEY_CODE.SPACE) then
        Archive:setBoolean("training", false)
        Game:destroyAndLoadWorld("game")
    elseif self.auto and Archive:getBoolean("training") then
        Game:destroyAndLoadWorld("game")
    end
end
```

This algorithm can lead to a very high scores:

![Screenshot from 2022-01-24 12-03-39.png](https://s2.loli.net/2022/01/24/G1kw3mfnJqYRcPC.png)