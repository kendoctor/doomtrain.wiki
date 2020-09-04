# The Gui Component

> Features

1. Factory Pattern Creation
2. HTML css-like style
3. Data binding 
4. HTML form-like data submitting
5. Extend customized Gui type
6. Serialized event handlers 

> ## Installation

> ## Configuration

> ## Create a basic facto Gui


```lua
-- Get game manager which provides services.
Gm = require("facto.gamemanager").getInstance()
-- Get event dispatcher service
Event = Gm.Event
-- Get gui service which is a GuiFactory type
GuiFactory = Gm.GuiFactory

-- Since gui related to players, we need a context which can access players.
Event.on(Event.facto.on_player_joined_game, function(e) 
    local player = game.get_player(e.player_index)
    -- via gui service, create a GuiBuilder
    GuiFactory:createBuilder("button", {}, { caption = "hello world" } )      
        :getGui("topbar", player, GuiFactory.ROOT_TOP)
end)
```

> Equation which is using factorio raw api

```lua
script.on_event(defines.events.on_player_joined_game, function(e)
    local player = game.get_player(e.player_index)
    player.gui.top.add({ name = "topbar", type = "button", caption = "hello world" })
end)
```

> Get previously created gui or check gui existence.

`on_player_joined_game` event is always triggered when game is loaded from save in multiple play,
 but in single player mode, that's not the case. 
 Before create a gui, we need to check whether the gui already exists.

```lua
Event.on(Event.facto.on_player_joined_game, function(e) 
    local player = game.get_player(e.player_index)
    -- Get the previously created gui if exists
    local button = GuiFactory:getGui("topbar", player, GuiFactory.ROOT_TOP) 
    if button == nil then 
        button = GuiFactory:createBuilder("button", {}, { caption = "hello world" } )
            :getGui("topbar", player, GuiFactory.ROOT_TOP)
    end
end)
```

> The shortcut form

```lua
Event.on(Event.facto.on_player_joined_game, function(e) 
    local player = game.get_player(e.player_index)
    -- Get the previously created gui if exists
    local button = GuiFactory:getGui("topbar", player, GuiFactory.ROOT_TOP) or 
        GuiFactory:createBuilder("button", {}, { caption = "hello world" } )
            :getGui("topbar", player, GuiFactory.ROOT_TOP)
    end
end)
```

> Can we make it more simple ? 

The fourth parameter of `GuiFactory:getGui` is callback function which passes factory service object.
The callback needs returning a GuiBuilder object.

```lua
Event.on(Event.facto.on_player_joined_game, function(e) 
    local player = game.get_player(e.player_index)
    -- Get the previously created gui if exists
    local button = GuiFactory:getGui("topbar", player, GuiFactory.ROOT_TOP, function(factory)
        return factory:createBuilder("button", {}, { caption = "hello world" } )
    end)    
end)
```



```lua
    ...
    GuiFactory:getGui("hello_btn", player, GuiFactory.ROOT_TOP) or 
        GuiFactory:createBuilder()
        :add("my_button", "button", { caption = "hello world" })
        :getGui("hello_btn", player, GuiFactory.ROOT_TOP)
    ...
```
Is this still not simple? Ok, let's try another way.

> Get the gui if exists or else create a new one

```lua
    GuiFactory:getGui("hello_btn", player, GuiFactory.ROOT_TOP, function(builder)
        builder
        :add("my_button", "button", { caption = "hello world" })
    end) 
```

It seems there's no benefit from this pattern. Ok, let's see more examples.

```lua
    GuiFactory:getGui("hello_btn", player, GuiFactory.ROOT_TOP, function(builder)
        builder
        :add("my_button", "button", { caption = "hello world" })
        :onclick(function(gui, target){
            game.print(target.name)
            target:setCaption("clicked")            
        })
    end) 
```
## HTML css-like style
```lua
    GuiFactory:getGui("hello_btn", player, GuiFactory.ROOT_TOP, function(builder)
        builder
        :add("my_button", "button", { caption = "hello world" })
        :style(function(styleBuilder)
            styleBuilder:add("button", "color:red;font:default-large")
        end)
        :onclick(function(gui, target){
            game.print(target.name)
            target:setCaption("clicked")            
        })
    end) 
```

## Data binding feature

```lua
  local topbar = GuiFactory:getGui("hello_btn", player, GuiFactory.ROOT_TOP) or 
        GuiFactory:createBuilder(nil, { my_text = "JueJue" } )
        :add("my_text", "text", { caption = "hello world" })
        :add("my_button", "button", { caption = "hello world" })
        :getGui("hello_btn", player, GuiFactory.ROOT_TOP)
```

> When value of the field changed, the binding data also will be updated.

```lua
  local topbar = GuiFactory:getGui("hello_btn", player, GuiFactory.ROOT_TOP) or 
        GuiFactory:createBuilder(nil, { my_text = "JueJue" } )
        :add("my_text", "text", { caption = "hello world" })
        :add("my_button", "button", { caption = "hello world" })
        :onclick(function(gui, target) 
            game.print(gui.data.my_text)
        end)
        :getGui("hello_btn", player, GuiFactory.ROOT_TOP)
```

### HTML form-like data submitting


### Embedded subform for complex data binding


## Data validating

## Extend your own Gui type
