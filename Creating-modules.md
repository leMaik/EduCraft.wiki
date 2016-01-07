**Note:** This is pretty advanced. If you have some programming experience, read on. If you are new to programming, you may want to get known to [[the basic API | The API]] first and return later. :wink: 

EduCraft allows you to create modules with signed books. Modules are a way to re-use code, i.e. you could create your own library for EduCraft.

## Creating a module
To create a module, simply write a book of code and sign it. The name of the signed book will be the name of the module.  
Modules may contain any code and will be run once when it is used (see below).

The following module exports a small utility function to build a wall.

```lua
local lib = {}

function lib.wall(type, width, height)
  for i=1,width do
    for j=1,height do
      placeBlock(type)
    end
    moveForward()
  end
end

return lib
```

Note that the module uses `return` to export `lib`, a table with our function. You could add much more functionality to that table. Let's assume that this code is written into a signed book called "library". To use that code, import the module with `require`:

```lua
local lib = require "library"  -- "library" is the name of the signed book (=> the name of the module)
lib.wall("stone", 10, 20)      -- build a 10x20 wall of stone
```

Now, if you put this example code into a different book and run it, the `"library"` module is loaded and a wall is built. Note that you need to have all required books in your inventory while running the code.