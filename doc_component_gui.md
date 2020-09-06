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

> ## Create Gui using GuiFactory service

A service provides functionalities. We can access these services from GameManager which acts as the service container.
GuiFactory is service for gui management.

Since a gui can be a button LuaElement or a frame LuaElement which has lots of children elements,
Due to this possible complexity, we use a builder pattern to create gui.

> The parameters of GuiFactory:createBuilder(type, data, options)

Via GuiFactory:createBuilder, it will get a builder. By this builder we can build a complex gui.

1. type  - Gui type is a key related to a Gui Class which is registered in GuiFactory, or a Gui Class derived from AbstractType
2. data -  data for presentation, editing, collecting via gui fields which can be bond to individual field
3. options - access extra features which are implemented in specific Gui Class via options 

> The parameters of GuiBuilder:getGui(name, player, root)

Via GuiBuilder:getGui, it will finally create all LuaElements and attach to LuaGui's root

1. name - the name of LuaElement which is encapsulated by Gui Class
2. player - which player is the owner of this gui.
3. root - root is constant value which is defined in GuiFactory Class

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

`on_player_joined_game` event is always triggered when game is loaded from save.
 Before creating a gui, we need to check whether the gui already exists.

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

> Create a container gui

If gui is a container type, we can use gui:add method adding a child gui. 

> The parameters of GuiBuilder:add(name, type, options)

1. name - name of the LuaElement
2. type - the unique key of Gui Class for GuiFactory type registration.
3. options - for extra features configuration

```lua
Event.on(Event.facto.on_player_joined_game, function(e) 
    local player = game.get_player(e.player_index)
    -- Get the previously created gui if exists
    local sidebar = GuiFactory:getGui("sidebar", player, GuiFactory.ROOT_LEFT, function(factory)
        return factory:createBuilder("panel", {}, { caption = "hello world" } )
            :add("my_text_field", "text")
            :add("my_button", "button", { caption = "Confirm" } )
    end)    
end)
```

> ## Add event handlers

Comparing to factorio traditional way, event handlers should be added at control initialization stage or on_load stage,
here, we could add event handlers at control runtime.
But, we need to obey some rules for how to define event handler.

> Note: Event handler should have no upvalues or only one upvalue which is **_ENV**.

via GuiBuilder:onclick, we could add handlers which will be invoked when gui elements clicked.

```lua
Event.on(Event.facto.on_player_joined_game, function(e) 
    local player = game.get_player(e.player_index)
    -- Get the previously created gui if exists
    local popup = GuiFactory:getGui("popup", player, GuiFactory.ROOT_SCREEN, function(factory)
        -- panel is a type mapping to frame type LuaElement
        return factory:createBuilder("panel", {}, { caption = "hello world" } )
        :add("my_button", "button", { caption = "Move" } )
        :onclick(function(gui, target, player) 
            game.print(target.name)
            game.print(player.name)
            gui:move(300,300) -- frame which is a child of screen root could use move method.
        end)
    end)    
    popup:center()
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


builder only responsible for object building process, when instance created, the builder's job is done
factory responsible for management instances