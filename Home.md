# ITurtle API Documentation

---

## Wrapper Methods
These are pretty self-explanitory, but it's still important to be explicit on what's new. The goal was to try to make sure these methods held the same vanilla functionality while also allowing new iterable functionality. All of the methods listed below retain the same name and parameter setup as their vanilla ComputerCraft counterpart, with the key difference that they now include an optional `count` parameter to allow for repetition of the same method.

The main exception to the parity are the return values you are given. Since each method is now capable of being called multiple times with a single function call, instead of returning a `boolean` and `string` to convey a single success, you are now given two `number` values to indicate **failure count** and **total count** of calls made. This would be the only change needed between vanilla CC code and ITurtle, otherwise any vanilla CC turtle program will work solely within the ITurtle module.

Note: ITurtle wraps the entire vanilla turtle library, including any default methods not listed below, so reference to `turtle` should not be needed (with the one exception listed above).

---

[⮥](#iturtle-api-documentation)
<a name="forward"></a>
`forward([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Move the turtle forward by a certain number of blocks.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.
   
---

[⮥](#iturtle-api-documentation)
<a name="back"></a>
`back([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Move the turtle backwards by a certain number of blocks.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="up"></a>
`up([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Move the turtle up by a certain number of blocks.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="down"></a>
`down([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Move the turtle down by a certain number of blocks.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="turnLeft"></a>
`turnLeft([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rotate the turtle left in increments of 90 degrees.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of turns you would like the turtle to make.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="turnRight"></a>
`turnRight([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rotate the turtle right in increments of 90 degrees.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of turns you would like the turtle to make.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="dig"></a>
`dig([side [, count [, end_step]]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Attempt to break a number of blocks in a line in front of the turtle.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This requires a turtle tool capable of breaking the block. Diamond  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pickaxes (mining turtles) can break any vanilla block, but other tools  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(such as axes) are more limited.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `side? : string` The specific tool to use, should be `"left"` or `"right"`.  
Follows vanilla default behavior.
2. `count? : number` The number of blocks you would like the turtle to break.  
Default value is `1`.
3. `end_step? : boolean` Whether you want the turtle to take a final step after  
breaking the last block. Default is `false`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="digUp"></a>
`digUp([side [, count [, end_step]]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Attempt to break a number of blocks in a line above the turtle.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This requires a turtle tool capable of breaking the block. Diamond  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pickaxes (mining turtles) can break any vanilla block, but other tools  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(such as axes) are more limited.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `side? : string` The specific tool to use, should be `"left"` or `"right"`.  
Follows vanilla default behavior.
2. `count? : number` The number of blocks you would like the turtle to break.  
Default value is `1`.
3. `end_step? : boolean` Whether you want the turtle to take a final step after  
breaking the last block. Default is `false`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="digDown"></a>
`digDown([side [, count [, end_step]]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Attempt to break a number of blocks in a line below the turtle.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This requires a turtle tool capable of breaking the block. Diamond  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;pickaxes (mining turtles) can break any vanilla block, but other tools  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;(such as axes) are more limited.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `side? : string` The specific tool to use, should be `"left"` or `"right"`.  
Follows vanilla default behavior.
2. `count? : number` The number of blocks you would like the turtle to break.  
Default value is `1`.
3. `end_step? : boolean` Whether you want the turtle to take a final step after  
breaking the last block. Default is `false`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="attack"></a>
`attack([side [, count]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Attack the entity in front of the turtle a certain number of times.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `side? : string` The specific tool to use, should be `"left"` or `"right"`.  
Follows vanilla default behavior.
2. `count? : number` The number of times you would like the turtle to attack.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="attackUp"></a>
`attackUp([side [, count]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Attack the entity above the turtle a certain number of times.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `side? : string` The specific tool to use, should be `"left"` or `"right"`.  
Follows vanilla default behavior.
2. `count? : number` The number of times you would like the turtle to attack.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="attackDown"></a>
`attackDown([side [, count]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Attack the entity below the turtle a certain number of times.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `side? : string` The specific tool to use, should be `"left"` or `"right"`.  
Follows vanilla default behavior.
2. `count? : number` The number of times you would like the turtle to attack.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

&nbsp;  
&nbsp;  


## New Methods

The remaining methods are all unique methods added to the ITurtle module.

This section covers a small list of extra, commonly used turtle maneuvers, as well as a few other miscellaneous QoL methods added. The latter section will cover the more complex looping methods to give developers a flexible system to compose specific looped instructions with.

---

[⮥](#iturtle-api-documentation)
<a name="turnAroundLeft"></a>
`turnAroundLeft([count [, dig]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rotates the turtle left 90 degrees, moves forward for `count` steps, then  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rotates left again. If given a `count` of `0`, the turtle will simply rotate 180  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;degrees.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
2. `dig? : boolean` Whether the turtle should attempt to dig blocks in its way.  
Default is `false`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="turnAroundRight"></a>
`turnAroundRight([count [, dig]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rotates the turtle right 90 degrees, moves forward for `count` steps, then  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rotates right again. If given a `count` of `0`, the turtle will simply rotate 180  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;degrees.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
2. `dig? : boolean` Whether the turtle should attempt to dig blocks in its way.  
Default is `false`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="shiftLeft"></a>
`shiftLeft([count [, dig]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rotates the turtle left 90 degrees, moves forward for `count` steps, then  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rotates back to the right to face the same direction it started with.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
2. `dig? : boolean` Whether the turtle should attempt to dig blocks in its way.  
Default is `false`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="shiftRight"></a>
`shiftRight([count [, dig]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rotates the turtle right 90 degrees, moves forward for `count` steps, then  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;rotates back to the left to face the same direction it started with.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
2. `dig? : boolean` Whether the turtle should attempt to dig blocks in its way.  
Default is `false`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation)
<a name="registerDirection"></a>
`registerDirection(direction)`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Allows the user to register the turtle's current facing direction. The turtle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;calibrates the orientation of its compass relative to the `direction` given,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;registering all four directions at once.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `direction : string` The cardinal direction to register.  
Should be `"north"`, `"south"`, `"east"`, or `"west"`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Notes**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Any change to the turtle's rotation outside of the ITurtle API will cause its  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;compass to become desynced (be careful when picking it up and placing it  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;back down!). You can use the shell interface as a convenient way to  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;ensure your turtle's compass remains calibrated.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data will persist between loading. Saves to a file named `.iturtle.dat` in  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the root directory.

---

[⮥](#iturtle-api-documentation)
<a name="unregisterDirection"></a>
`unregisterDirection()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Allows the user to unregister the turtle's current facing direction, disabling  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;its internal compass entirely.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Notes**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;As of version 1.1, this will no longer delete `.iturtle.dat`.

---

[⮥](#iturtle-api-documentation)
<a name="setDirection"></a>
`setDirection(direction)`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rotates the robot to face the cardinal direction provided. Resulting  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;direction is based off of how `registerDirection` was calibrated.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `direction : string` The cardinal direction to rotate to.  
Should be `"north"`, `"south"`, `"east"`, or `"west"`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `bool | nil` Whether the turtle ended up facing the direction requested.

---

[⮥](#iturtle-api-documentation)
<a name="getDirection"></a>
`getDirection()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns which cardnial direction the turtle is facing. Resulting direction  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;is based off of how `registerDirection` was calibrated.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `string | nil` The cardinal direction the turtle is currently facing.

---

[⮥](#iturtle-api-documentation)
<a name="blockData"></a>
`blockData()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves the table of information acquired by `inspect` directly without the  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`boolean` success result. Will always return a `table`, even if it's an empty  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;one. Helpful for on the fly condition checks.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `table` Information about the block scanned, if any.

---

[⮥](#iturtle-api-documentation)
<a name="blockDataUp"></a>
`blockDataUp()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves the table of information acquired by `inspectUp` directly without  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the `boolean` success result. Will always return a `table`, even if it's an  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;empty one. Helpful for on the fly condition checks. 
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `table` Information about the block scanned, if any.

---

[⮥](#iturtle-api-documentation)
<a name="blockDataDown"></a>
`blockDataDown()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves the table of information acquired by `inspectDown` directly  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;without the `boolean` success result. Will always return a `table`, even  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if it's an empty one. Helpful for on the fly condition checks. 
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `table` Information about the block scanned, if any.

&nbsp;  
&nbsp;  

## Navigation Methods

New in version 1.1, ITurtle now provides a few, very simple out-of-box navigation methods for instructing  your turtles to specific points in the world with ease. It also provides a new location bookmarking system to give developers a way to save coordinates to a string, allowing it to be easily referenced later.

Most of the functions listed will require GPS data, so wireless modems will also be required to use them, as well as a registered (and correctly calibrated) compass. See `registerDirection` above regarding that.

Keep in mind, these are **not** pathfinding methods! They are simply a shorthand way to be able to move your turtle from one spot to another, they will do very little to adapt to their surroundings outside of deferring axes.

---

[⮥](#iturtle-api-documentation)
<a name="navigatePath"></a>
`navigatePath([end_block [, path_block [, vert_block]]])`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Navigate a path pre-determined by the environment. The turtle will  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;continue to moving forward, checking the block below it until one of the  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;following conditions occur:  

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. The block detected has a `facing` property (and also matches  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`path_block`, if provided) in which the turtle turns to face the same  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;direction and continues moving forward. Only works horizontally.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;NOTE: Does the opposite with glazed terracotta to coincide with  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;its texture, since it's reversed.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. The block detected matches the same as `vert_block`, in which the  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;turtle will begin to travel upward until it detects a block above it. Then,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;it will continue to move forward.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. If it's traveling forward and there is no block detected beneath it, the  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;turtle will begin to travel downward until it detects a block below it.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Then, it continues forward.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. If the block detected is the same as `end_block`, the turtle will stop and  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the function will end.  
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `end_block? : string` The block to detect to end the navigation.  
Default value is `"minecraft:chiseled_stone_bricks"`.
2. `path_block? : function` The block to dictate when a path turns.  
Default value is any block with the `facing` property.
3. `vert_block? : number` The block to dictate when the path goes up.  
Default value is `"minecraft:soul_sand"`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `boolean` Whether the navigation was successful or not.
2. `string | nil` The reason as to why the navigation was unsuccessful.  
Can be: `compass`, `fuel`, or `nil`.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Notes**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Unlike the other navigation methods, this method is unable to calculate  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;how much fuel is needed to get to its destination, so take caution with your  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;fuel supply.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Also, since the turtle must run a block check every time it moves, it will  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;travel roughly ~12% slower than normal, but the innate complexity this  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;method provides should outweigh that.

---

[⮥](#iturtle-api-documentation)
<a name="navigateLocal"></a>
`navigateLocal([x [, y [, z [, order]]]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Will navigate the turtle a number of steps in each direction, relative to its  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;current rotation. Equivalent to the command `/tp ^x ^y ^z`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `x? : number` The distance to move sideways. Negative for left.  
Default value is `0`.
2. `y? : number` The distance to move vertically. Negative for down.  
Default value is `0`.
3. `z? : number` The distance to move forwards. Negative for back.  
Default value is `0`.
4. `order? : string` The initial order of axes to traverse. eg: `"xzy"` or `"yz"`  
By default, will try to find the shortest axis each move.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `boolean` Whether the navigation was successful or not.
2. `string | nil` The reason as to why the navigation was unsuccessful.  
Can be: `fuel` or `nil`.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Notes**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This method will immediately end if the turtle does not have enough fuel  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to reach its destination.

---

[⮥](#iturtle-api-documentation)
<a name="navigateToPoint"></a>
`navigateToPoint(x, y, z [, order])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Will navigate the turtle a specific coordinate in the world according to the  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;turtle's gps data and compass. Best used when data is aligned with  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Minecraft's default coordinates and directions.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `x : number` The global x coordinate to move to.  
1. `y : number` The global y coordinate to move to.  
1. `z : number` The global z coordinate to move to.  
1. `order? : string` The initial order of axes to traverse. eg: `"xzy"` or `"yz"`  
By default, will try to find the shortest axis each move.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `boolean` Whether the navigation was successful or not.
2. `string | nil` The reason as to why the navigation was unsuccessful.  
Can be: `compass`, `gps`, `fuel`, or `nil`.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Notes**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This method will immediately end if the turtle does not have enough fuel  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to reach its destination.

---

[⮥](#iturtle-api-documentation)
<a name="navigateToLocation"></a>
`navigateToLocation(label [, order])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Identical to `navigateToPoint`, but will navigate the turtle a saved location  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;found in its database under the `label` passed.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `label : string` The label of the saved location.  
2. `order? : string` The initial order of axes to traverse. eg: `"xzy"` or `"yz"`  
By default, will try to find the shortest axis each move.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `boolean` Whether the navigation was successful or not.
2. `string | nil` The reason as to why the navigation was unsuccessful.  
Can be: `compass`, `gps`, `fuel`, or `nil`.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Notes**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This method will immediately end if the turtle does not have enough fuel  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;to reach its destination.

---

[⮥](#iturtle-api-documentation)
<a name="registerLocation"></a>
`registerLocation(label [, x, y, z])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Saves a coordinate to a label to easily reference with `navigateToLocation`.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If no coordinates are provided, will try to use the turtle's current location  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;using its GPS data.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `label : string` The label you want to save the location to.  
2. `x? : number` The x coordinate to save. Must provide all or no axes.
3. `y? : number` The y coordinate to save. Must provide all or no axes.
4. `z? : number` The z coordinate to save. Must provide all or no axes.


&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Notes**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Data will persist between loading. Saves to a file named `.iturtle.dat` in  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the root directory.

---

[⮥](#iturtle-api-documentation)
<a name="unregisterLocation"></a>
`unregisterLocation(label)`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Deletes a saved location from the turtle's database.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `label : string` The label you want to delete.

---

[⮥](#iturtle-api-documentation)
<a name="getLocation"></a>
`getLocation(label)`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves the coordinates previously saved to a location label.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `label : string` The label of the saved location.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The x coordinate of the location.
2. `number | nil` The y coordinate of the location.
3. `number | nil` The z coordinate of the location.

---

[⮥](#iturtle-api-documentation)
<a name="getAllLocations"></a>
`getAllLocations()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves the table containing every saved location in the turtle's database.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `table` The table of all saved locations.

---

&nbsp;  
&nbsp;  

## Loop Methods

These are powerful functions that try to give a more plug and play feel to programming looping instructions for turtles. They offer a variety of ways to handle repeating entire functions.

NOTE: If any function passed as a parameter returns a **truthy** value, it will immediately end the loop it's in. This allows developers much more agency on ending loops early if they need to for whatever reason.

---

[⮥](#iturtle-api-documentation)
<a name="loop"></a>
`loop(fn [, stagingFn [, count]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Loops a function. If a `stagingFn` function is provided, it will run in between  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;each call of `fn` but not after the final `fn` call.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `fn : function` The function you want repeated.
2. `stagingFn? : function` The function you want to run in between each  
execution of `fn`.
3. `count? : number` The number of loops you would like to make.  
Default value is `infinity`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number` The number of what iteration the loop ended on.
2. `any | nil` The truthy value that caused the loop to stop early.

---

[⮥](#iturtle-api-documentation)
<a name="loopSwap"></a>
`loopSwap(fn [, stagingFn [, count]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Works identical to `loop`, with the exception that any left or right  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;instructions are swapped every iteration. This enables setups that  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;require a zigzag instruction set where you need the turtle to mirror  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;instructions in the opposite horizontal direction.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `fn : function` The function you want repeated.
2. `stagingFn? : function` The function you want to run in between each  
execution of `fn`.
3. `count? : number` The number of loops you would like to make.  
Default value is `infinity`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number` The number of what iteration the loop ended on.
2. `any | nil` The truthy value that caused the loop to stop early.

---

[⮥](#iturtle-api-documentation)
<a name="loopUntil"></a>
`loopUntil(fn [, stagingFn [, timeout]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A version of `loop` that instead of counting loops, the loop will end after a  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;certain alotted time has passed. Once the timer is up, the loop will finish  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;its currently running function and then end.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `fn : function` The function you want repeated.
2. `stagingFn? : function` The function you want to run in between each  
execution of `fn`.
3. `timeout? : number` The number of seconds you would like the loop to run  
for. Rounds to the nearest `0.05` seconds. Default value is `infinity`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number` The number of what iteration the loop ended on.
2. `any | nil` The truthy value that caused the loop to stop early.

---

[⮥](#iturtle-api-documentation)
<a name="loopSwapUntil"></a>
`loopSwapUntil(fn [, stagingFn [, timeout]])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Identical to `loopUntil`, but provides the same functionality as `loopSwap`  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;where every left and right instruction are reversed every iteration to provide  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;support for zigzag setups.

  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `fn : function` The function you want repeated.
2. `stagingFn? : function` The function you want to run in between each  
execution of `fn`.
3. `timeout? : number` The number of seconds you would like the loop to run  
for. Rounds to the nearest `0.05` seconds. Default value is `infinity`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number` The number of what iteration the loop ended on.
2. `any | nil` The truthy value that caused the loop to stop early.

---

[⮥](#iturtle-api-documentation)
<a name="loopTimedOut"></a>
`loopTimedOut([idx])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns whether or not a `loopUntil` or `loopSwapUntil` timeout has  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;triggered. The `idx` indicates which timer on the timeout stack to reference.  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Helpful for ending loops before they finish their current iteration.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Note: The timeout stack only tracks active timers. A timer becomes  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;inactive and gets popped off the stack once the loop it resides in ends,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;*not when the timer times out.*
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `idx? : number` The index of the timer you would like to check. Defaults to  
the last timer on the timeout stack.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `bool | nil` Whether the timer has run out, if one exists.

---

[⮥](#iturtle-api-documentation)
<a name="loopTimeLeft"></a>
`loopTimeLeft([id])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Works similarly to `loopTimedOut`, but returns the amount of time left  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;remaining in the loop instead.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `idx? : number` The index of the timer you would like to check. Defaults to  
the last timer on the timeout stack.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of time remaining in the timer, if one exists.

&nbsp;