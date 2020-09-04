# Welcome to the Doomtrain WiKi

## section1

some description

* oop.Class module
* list2
* list3

```lua
local train = Class.create()
print(tostring(train))
```

## section2


-- control.lua
--- control initialization stage 
--- these handlers will be registered before on_init, and on_load
--- do i need to serialize them ? since they will be registered both new game or load a save 
Event.on(...)
Event.on(...)
Event.on(...)

token
remove should use token

Event.on(joined, function()
    -- if listen here, every time, player rejoined, where add a new listen
end)