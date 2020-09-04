# The Event Component

## Installation

## Configuration

## Listen an event 

```lua
--
Event.on(defines.events.on_player_joined_game, function(e) 
    game.print(game.players[e.player_index].name)
end)
```

```lua
Event.on_player_joined_game(function(e)

end)
```

## Raise an event
item_stack :: LuaItemStack: The crafted item
player_index :: uint: The player who did the crafting
recipe :: LuaRecipe: The recipe that resulted in this item being crafted

```lua
Event.raise_event(on_player_crafted_item, { 
    item_stack = {},
    player_index = 1
    recipe = game.recipe_prototypes[recipe_name]
})
-- a shortcut usage 
Event.raise_player_crafted_item({...})
```

## Customized events

```lua

Player.events = {
    "on_level_up",
    "on_energy_phase_changed"
}

Event.register(Player.events)
Event.on(Player.events.on_level_up, function(e) 
    game.print(e.name)
    game.print(e.tick)
    game.print(e.current_level)
end)

Event.raise(Player.events.on_level_up, {
    player = one_player
    previous_level = 1， 
    current_level  = 5,
    total_xp = 1000
})

end)
```

## Event.on_init

```lua
Event.on_init(function(e)

end)
```

## Event.on_load

```lua
Event.on_load(function() 

end)
```

## Advanced usage

```lua

local Seller = Class.create()

Event.register({
    "seller.new_product_stored",
    "seller.product_sold"
})

function Seller:__constructor()
    self.name = "mike"
    self.warehouse = { "chest", "ore", "rail" }
end 

function Seller:storeNewProduct(new_product)
    table.insert(self.warehouse, new_product)
    Event.raise(Event.events.Seller.new_product_stored, { new_product = new_product, seller = self })
end 


function Seller:sell(buyer, product)
    buyer.putIntoInventory(product)
end 

local Buyer = Class.create()
    self.name = "jack"
    self.inventory = {}
end 

function Buyer:putIntoInventory(product)
end 

local mike = Seller()
local jack = Buyer()

Event.on(Event.events.Seller.new_product_stored, function(e) 
    if e.new_product == "ore" then
        e.seller.sell(jack, e.new_product)
    end 
end)

mike:storeNewProduct("brick")
mike:storeNewProduct("ore")



```