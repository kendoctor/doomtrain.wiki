# Object-Oriented Programming

> ## Installation

> ## Configuration

> ## Create a class

```lua
local Class = require("facto.class")    
local Dog = Class.create()

function Dog:__constructor(name, age)
    self.name = name or "JueJue"
    self.age = age or 2
end 

function Dog:bark()
    print(string.format("wang wang, i'm %s and %d years old.", self.name, self.age))
end 

Dog():bark()
local black = Dog("Black", 5)
black:bark()

```

> ## Extend a class from another

```lua
local Class = require("facto.class")    
local Vehicle = Class.create()

function Vehicle:__constructor(speed)
    self.speed = speed or 0
end 

function Vehicle:run()
    print(string.format("Running speed is %d", self.speed))
end 

local Car = Class.extend({}, Vehicle)
Car.Directions = {
    Forward = 1,
    Backward = 2,
    Left = 3,
    Right = 4
}

function Car:__constructor(speed, direction)
    self:changeDirection(direction)
    Car.super.__constructor(self, speed)    
    self.direction = self.direction or self.Directions.Forward
end 

function Car:changeDirection(direction)
    if direction ~= nil and direction ~= self.direction then
        for k,v in pairs(self.Directions) do 
            if v == direction then 
                self.direction = direction
                print("direction is changed")
            end             
        end         
    end
end 

function Car:run(direction)
    Car.super.run(self)
    self:changeDirection(direction)
    print(string.format("Running direction is %d", self.direction))
end 

Car():run()
Car(10):run(Car.Directions.Right)
Car(20, Car.Directions.Left):run()
```

> ## Usage in factorio modding 

```lua
local Class = require("facto.class")    
local Player = Class.create()

function Player:__constructor(lua_object)
    self.joined_times = 0
    self.lua_object = lua_object
end 

function Player:incJoinedTimes()
    self.joined_times = self.joined_times + 1
end 

function Player:isValid()
    return self.lua_object and self.lua_object.valid
end 

function Player:isOnline()
    return self:isValid() and self.lua_object.connected
end 

function Player:hasCharacter()
    return self:isOnline() and self.character ~= nil
end 

local players = {}

function get_player(index)
    return players[tostring(index)]
end

script.on_init(function()
    global.players = players
end)

script.on_load(function()
    players = global.players
    for index, player in pairs(players) do 
        Player:__metalize(player)
    end 
end)

script.on_event(defines.events.on_player_created, function(e)
    players[tostring(e.player_index)] = Player(game.get_player(e.player_index))
end)

script.on_event(defines.events.on_player_joined_game, function(e)
    local player = get_player(e.player_index)
    player:incJoinedTimes()
    game.print(player.joined_times)
    game.print("valid "..tostring(player:isValid()))
    game.print("online "..tostring(player:isOnline()))
    game.print("has character "..tostring(player:hasCharacter()))
end)
```

> ## OOP Design Pattern

> ### Singleton Pattern

```lua
local CarFactory = Class.create()
CarFactory.instance = nil

function CarFactory.getInstance()
    if CarFactory.instance == nil then 
        CarFactory.instance = CarFactory()
    end 
    return CarFactory.instance
end 
```

> ### Factory Pattern

```lua
local Class = require("facto.class")
local Car = Class.extend()
local Bus = Class.create()
local Train = Class.create()
local VehicleFactory = Class.create()

function VehicleFactory:__constructor()
    self.registered_classes = {}
    self:setup()
end 

function VehicleFactory:setup()
    self:register("car", Car)
    self:register("bus", Bus)
    self:register("train", Train)
end 

function VehicleFactory:register(key, class)
    self.registered_classes[key] = class
end 

function VehicleFactory:getClass(key)
    return self.registered_classes[key]
end 

function VehicleFactory:create(key)
    local class = self:getClass(key)
    if class == nil then error(string.format("Class not found for key(%s)", key)) end 
    return class()
end 

local f = VehicleFactory()
local c, b, t = f:create("car"), f:create("bus"), f:create("train")
assert(getmetatable(c) == Car)
assert(getmetatable(b) == Bus)
assert(getmetatable(t) == Train)
```

## Terms and conception

> **Property Members** - these members could have different values in instances of  Class

- If the property is a function type, it can be considered as a callback, it can be assigned to a new value
- The property could have a default value when the instance created via one class constructor
- The property's value equals to Lua rawget's return 

> **Metatable Members** - these members share same values cross all instances of  Class

- Metatable members could have any type of values which are normally functions.
- Metatable members has some intrinsic members which are used internally for Class, should avoid the same naming.

