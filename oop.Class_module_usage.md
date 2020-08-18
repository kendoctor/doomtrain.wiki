# oop.Class Module Usage

## oop Class definition

1. **Property Members** - these members could have different values in instances of oop Class
    - If the property is a function type, it can be considered as a callback, it can be assigned to a new value
    - The property could have a default value when the instance created via one class constructor
    - The property's value equals to Lua rawget's return 
2. **Metatable Members** - these members share same values cross all instances of oop Class
    - Metatable members could have any type of values which are normally functions.
    - Metatable members has some intrinsic members which are used internally for oop, should avoid the same naming. For example, OneClass.__default_properties, it's for instancing a new object of one oop class with default property members and default values.

>Let's see some examples to make it more clear

## 1. Create a new blank oop class

To create a new Class is very easy.

```lua
    local Class = require("oop.Class")
    local Train = Class.create()
```

Here, we created a blank Train class with no any applicable metatable members except oop intrinsic members and no any property members.

## 2. How to define property members of one oop class

A blank class is nothing to do. We need more coding here. First let's give one object some properties.

### 2.1 Define property members in OneClass.__init

```lua
    function Train:__init(name, color, weight)
        self.name = name
        self.color = color or "white"
        self.weight = weight
        self.kills = 0
    end 

    local comfy_train = Train("comfy", "black", 20)
    assert(comfy_train.name == "comfy")
    assert(comfy_train.color == "black")
    assert(comfy_train.weight == 20)
    assert(comfy_train.kills == 0)
```

### 2.2 Define property members when creating the class

Here, we have a more straight way to define property members, also with default values.

```lua
    local Class = require("oop.Class")
    local Train = Class.create({
        name = "comfy_train",
        color = "purple",
        weight = 20
    })

    -- when instancing a new object, also we could override default values of property members
    local comfy_train = Train({ color = "yellow" })
    assert(comfy_train.name == "comfy")
    assert(comfy_train.color == "yellow")
    assert(comfy_train.weight == 20)
```

>Note: You still could have Train.__init implementation for more extra logics

```lua
    local Class = require("oop.Class")
    local Train = Class.create({
        name = "comfy_train",
        color = "purple",
        weight = 20
    })
    
    -- if nothing to do here, the property members will hold values which defined in class creation.
    -- here, received a table, which holds values passed from object instancing.
    function Train:__init(tbl)        
        self.color = tbl.color or "black"  
        -- tbl could hold extra values for extra logics     
    end 

    -- when instancing a new object, also we could override default values of property members
    local comfy_train = Train({ color = "yellow" })
    assert(comfy_train.name == "comfy_train")
    assert(comfy_train.color == "yellow")
    assert(comfy_train.weight == 20)

```

## 3. Define metatable members for the class

Normally, property members for storing states of one object, metatable members for functionality data processing. Of course metatable member also could be a static value for holding global state.

### 3.1 Define and implement a method for the class

```lua
    function Train:chocho()
        print(self.name.."  chocho!")
    end 

    comfy_train:chocho()
    -- output: "comfy_train chocho!"
```

