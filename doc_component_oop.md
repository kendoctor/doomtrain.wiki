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

> ### Builder Pattern

```lua
local Class = require("facto.class")

local Body = Class.create()
function Body:__constructor(color)
    self.color = color
end 

local Wheel = Class.create()

local Engine = Class.create()
function Engine:__constructor(power)
    self.power = power
end 

local Car = Class.create()
function Car:__constructor(body, engine, wheels)
    self.body = body
    self.engine = engine
    self.wheels = wheels or {}
end 

function Car:__tostring()
    return string.format("Car color(%s), engine power(%s) with %d wheels", self.body.color, self.engine.power, #self.wheels)
end 

local CarBuilder = Class.create()

function CarBuilder:__constructor()
    self:reset()
end 

function CarBuilder:reset(body, engine, wheels)
    self.body = nil
    self.engine = nil
    self.wheels = {}
end 

function CarBuilder:addBody(color)
    self.body = Body(color)
    return self
end 

function CarBuilder:addEngine(power)
    self.engine = Engine(power)
    return self
end 

function CarBuilder:addWheel()
    table.insert(self.wheels, Wheel())
    return self
end 

function CarBuilder:getCar()
    if self.body == nil then error("A car should have one body") end 
    if self.engine == nil then error("A car should have one engine") end 
    if #self.wheels < 3 then error("A car should have at least 3 wheels") end 
    local new_car = Car(self.body, self.engine, self.wheels)
    self:reset()
    return new_car
end 

local car = CarBuilder()
    :addBody("white")
    :addEngine("1.34BHP")
    :addWheel()
    :addWheel()
    :addWheel()
    :getCar()
print(car)
```

> ## Prototype Pattern

```lua
local Class = require("facto.class")
local Prototype = Class.create()

function Prototype:clone()
    local class = getmetatable(self)
    return class()
end 

local Chest = Class.extend({}, Prototype)

function Chest:__constructor()
    self.name = "steel-chest"
    self.minable = true
    self.destructible = true
    self.inventory = { "wood", "coal", "iron" }
end 

function Chest:__tostring()
    return string.format("Chest: name(%s), minable(%s), destructible(%s), %d items in inventory", self.name, tostring(self.minable), tostring(self.destructible), #self.inventory)
end 

local Car = Class.extend({}, Prototype)

function Car:__constructor()
    self.color = "white"
    self.speed = 10
    self.inventory = { "ammo", "pistol" }
end

function Car:__tostring()
    return string.format("Car: color(%s), speed(%s), %d items in inventory", self.color, self.speed, #self.inventory)
end 

local chest_prototype = Chest()
local car_prototype = Car()

local cloned_chest = chest_prototype:clone()
local cloned_car = car_prototype:clone()
print(cloned_chest)
print(cloned_car)

```
> Using prototype manager to centralize cloning

```lua
local PrototypeManager = Class.create()

function PrototypeManager:__constructor()
    self.prototypes = {}
    self:setup()
end 

function PrototypeManager:registerPrototype(prototype_name, class)
    if self.prototypes[prototype_name] == nil then 
        self.prototypes[prototype_name] = class()
    end 
end 

function PrototypeManager:getPrototype(prototype_name)
    return self.prototypes[prototype_name]
end 

function PrototypeManager:setup()
    self:registerPrototype("chest", Chest)
    self:registerPrototype("car", Car)
end 

function PrototypeManager:clone(prototype_name)
    local prototype = self:getPrototype(prototype_name)
    if prototype == nil then error("Invalid prototype") end 
    return prototype:clone()
end

local Pm = PrototypeManager()
local car, chest = Pm:clone("car"), Pm:clone("chest")
print(car, chest)

```
> ### Observer Pattern

```lua

local Class = require("facto.class")
local EventDispatcher = Class.create()

EventDispatcher.events = {
    on_player_offline = 1,
    on_player_created = 2,
    on_player_connecting = 3,
    on_player_connected = 4,
    on_player_joined = 5
}

function EventDispatcher:__constructor()
    self.handlers = {}
end 

function EventDispatcher:raise(event, data)
    local handler = self.handlers[event] 
    if handler ~= nil then handler(data) end     
end 

function EventDispatcher:on_event(event, handler)
    self.handlers[event] = handler
end 

local Event = EventDispatcher()

local Player = Class.create()
Player.States = {
    offline = 0,
    connecting = 1,
    connected = 2,
    joined = 3  
}

function Player:__constructor(name, is_admin)
    self.name = name or "anonymous"
    self.is_admin = is_admin or false
    self.state = Player.States.offline
end 

local PlayerManager = Class.create()

function PlayerManager:__constructor()
    self.players = {}
end 

function PlayerManager:createPlayer(name, is_admin)
    if self.players[name] ~= nil then return end
    local player = Player(name, is_admin)
    Event:raise(Event.events.on_player_created, { player = player, name = Event.events.on_player_created } )
    self.players[name] = player
    return player
end 

function PlayerManager:connectPlayer(name)
    local player = self.players[name]
    if player == nil or player.state ~= Player.States.offline then return end 
    player.state = Player.States.connecting
    Event:raise(Event.events.on_player_connecting, { player = player, name = Event.events.on_player_connecting } )
     --- connecting logics
     player.state = Player.States.connected
    Event:raise(Event.events.on_player_connected, { player = player, name = Event.events.on_player_connected } )
end 

function PlayerManager:joinPlayer(name)
    local player = self.players[name]
    if player == nil or player.state ~= Player.States.connected then return end
    player.state = Player.States.joined
    Event:raise(Event.events.on_player_joined, { player = player, name = Event.events.on_player_joined } )
end 

function PlayerManager:exitPlayer(name)
    local player = self.players[name]
    if player == nil or player.state == Player.States.offline then return end
    player.state = Player.States.offline
    Event:raise(Event.events.on_player_offline, { player = player, name = Event.events.on_player_offline } )
end 

local Pm = PlayerManager()
Pm:createPlayer("kendoctor")

Event:on_event(Event.events.on_player_created, function(e) 
    print(e.name, e.player.name)
end)

Event:on_event(Event.events.on_player_connecting, function(e) 
    print(e.name, e.player.name)
end)

Event:on_event(Event.events.on_player_connected, function(e) 
    print(e.name, e.player.name)
end)

Event:on_event(Event.events.on_player_joined, function(e) 
    print(e.name, e.player.name)
end)

Event:on_event(Event.events.on_player_offline, function(e) 
    print(e.name, e.player.name)
end)

Pm:createPlayer("jack")
Pm:connectPlayer("kendoctor")
Pm:connectPlayer("jack")
Pm:joinPlayer("jack")
Pm:exitPlayer("jack")
Pm:exitPlayer("kendoctor")
```


> ## Terms and conception

> **Property Members** - these members could have different values in instances of  Class

- If the property is a function type, it can be considered as a callback, it can be assigned to a new value
- The property could have a default value when the instance created via one class constructor
- The property's value equals to Lua rawget's return 

> **Metatable Members** - these members share same values cross all instances of  Class

- Metatable members could have any type of values which are normally functions.
- Metatable members has some intrinsic members which are used internally for Class, should avoid the same naming.

