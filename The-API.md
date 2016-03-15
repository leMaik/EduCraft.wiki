In addition to the things that Lua provides (loops, conditions, variables, ...), EduCraft
provides the following functions. They all work relative to the current position of
the bot.

### Moving the bot

#### `moveForward()`
Moves the bot one block forward. If there is a solid block or an entity in front of the bot, it will not move. The bot will fall down if there are non-solid blocks below it.  
Also, it won't move if the new position would be outside the environment.

#### `turnLeft()`
Turns the bot 90 degrees to the left.

#### `turnRight()`
Turns the bot 90 degrees to the right. If there is a solid block or an entity on that block, the bot will not move. The bot will fall down if there are non-solid blocks below it.  
Also, it won't move if the new position would be outside the environment.

#### `jump()`
Makes the bot jump on the block ahead of it. 

### Placing and destroying blocks

#### `placeBlock(block[, forwardBackward = 0[, upDown = 0]])`
Places a block at the bot's location, moving the bot one block up. If the block would be outside the environment, it is not placed.  
The `block` parameter is a string that determines the block type. See the list below for possible values.
The two parameters `forwardBackward` and `upDown` are optional and can be used to specify where to place the block. For example, `placeBlock("stone", 1, 2)` would place a stone block ahead of the bot, two blocks above the ground. `forwardBackward` must be either 0 or 1, `upDown` must be between -1 and 2 (inclusive).

#### `placeBlockAhead(block)`
Like `placeBlock(block)`, but places the block in front of the bot. This is an alias for `placeBlock(block, 1, 0)`.

#### `destroyBlock([forwardBackward = 1[, upDown = 0]])`
Destroys the block in front of the bot. The two parameters `forwardBackward` and `upDown` work as for `placeBlock`, except that `forwardBackward` defaults to 1.

### Miscellaneous

#### `placeTorch()`
Places a torch at the bot's current location.

#### `plantCrop()`
Plants wheat at the bot's current location. This only works if the bot is standing on farmland.

#### `fellTree()`
Fells the tree in front of the bot, including leaves. Only blocks above or at the bot's height are removed.

#### `shear()`
Shears the sheep in front of the bot, if there is one.

#### `attack()`
Attacks the entity in front of the bot, if there is one. Attack damage is the same as with a diamond sword (:heart:x4).

#### `ifBlockAhead(block, function)`
Checks if the block in front of the bot has the given type (`block` is a string, as in `placeBlock(block)`). If the block has that type, the `function` is invoked.

```lua
-- Destroy the block in front of the bot, if it's a stone block
ifBlockAhead("stone", function()
  destroyBlock()
end)
```

Note that this could be shortened to `ifBlockAhead("stone", destroyBlock)` because functions (i.e. `destroyBlock`) are treated as values in Lua.

#### `wait(delay)`
Waits for the given delay (in milliseconds). E.g. this is handy to wait for falling sand or floating water.

#### `log(message)`
Sends a log message to the player that started the bot.

#### `assert(assertion[, message])`
Displays an error message (the specified message, if any) and stops the program if `assertion` is `false`.  
For example, this can be used to write programs that require a certain height:

```lua
assert(environment.height >= 10, "This environment is too small, minimum height is 10.")
```

### The global `bot` variable
The global variable `bot` contains information about the location of the bot. It is updated whenever the bot moves. Note that this variable may be extended in future versions.

| Property        | Description                                                               |
| --------------- | --------------------------------------------------------------------------|
| `bot.x`         | x-location of the bot, relative to the environment                        |
| `bot.y`         | y-location of the bot, relative to the environment                        |
| `bot.z`         | z-location of the bot, relative to the environment                        |
| `bot.direction` | viewing direction of the bot (`"north"`, `"east"`, `"south"` or `"west"`) |


### The global `environment` variable
The global variable `environment` contains information about the environment the program is running in. Note that this variable may be extended in future versions.

| Property             | Description                                                               |
| -------------------- | --------------------------------------------------------------------------|
| `environment.width`  | the width (east-west) of the environment                                  |
| `environment.length` | the length (north-south) of the environment                               |
| `environment.height` | the height of the environment                                             |
| `environment.mode`   | the mode of the environment, either `"survival"` or `"creative"`          |

### Blocks
| Block         | String value for your code |
| ------------- | -------------------------- |
| Bedrock       | `"bedrock"`                |
| Bricks        | `"bricks"`                 |
| Coal ore      | `"oreCoal"`                |
| Dirt          | `"dirt"`                   |
| Emerald ore   | `"oreEmerald"`             |
| Farmland      | `"farmland"`               |
| Glass         | `"glass"`                  |
| Gold ore      | `"oreGold"`                |
| Grass         | `"grass"`                  |
| Gravel        | `"gravel"`                 |
| Hardened clay | `"clayHardened"`           |
| Iron ore      | `"oreIron"`                |
| Lapis ore     | `"oreLapis"`               |
| Lava          | `"lava"`                   |
| Acacia log    | `"logAcacia"`              |
| Redstone ore  | `"oreRedstone"`            |
| Sand          | `"sand"`                   |
| Sandstone     | `"sandstone"`              |
| Stone         | `"stone"`                  |
| TNT           | `"tnt"`                    |
| White wool    | `"wool"`                   |
