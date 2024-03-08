# ITurtle API Documentation

---

## Wrapper Methods
These are pretty self-explanitory, but it's still important to be explicit on what's new. The goal was to try to make sure these methods held the same vanilla functionality while also allowing new iterable functionality.

All of the methods listed below retain the same name and parameter setup as their vanilla ComputerCraft counterpart, with the key difference that they now include an optional `count` parameter to allow for repetition of the same method.

The main exception to the parity are the return values you are given. Since each method is now capable of being called multiple times with a single function call, instead of returning a `boolean` and `string` to convey a single success, you are now given two `number` values to indicate **failure count** and **total count** of calls made.

This would be the only change needed between vanilla CC code and ITurtle, otherwise any vanilla CC turtle program will work solely within the ITurtle module.

Note: ITurtle wraps the entire vanilla turtle library, including any default methods not listed below, so reference to `turtle` should not be needed (with the one exception listed above).

---

[⮥](#iturtle-api-documentation) <a name="forward"></a>`forward([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Move the turtle forward by a certain number of blocks.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.
   
---

[⮥](#iturtle-api-documentation) <a name="back"></a>`back([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Move the turtle backwards by a certain number of blocks.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation) <a name="up"></a>`up([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Move the turtle up by a certain number of blocks.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation) <a name="down"></a>`down([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Move the turtle down by a certain number of blocks.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of steps you would like the turtle to take.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation) <a name="turnLeft"></a>`turnLeft([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rotate the turtle left in increments of 90 degrees.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of turns you would like the turtle to make.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation) <a name="turnRight"></a>`turnRight([count])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rotate the turtle right in increments of 90 degrees.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `count? : number` The number of turns you would like the turtle to make.  
Default value is `1`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of failed executions the turtle had.
2. `number | nil` The total amount of executions called.

---

[⮥](#iturtle-api-documentation) <a name="dig"></a>`dig([side [, count [, end_step]]])`
  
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

[⮥](#iturtle-api-documentation) <a name="digUp"></a>`digUp([side [, count [, end_step]]])`
  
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

[⮥](#iturtle-api-documentation) <a name="digDown"></a>`digDown([side [, count [, end_step]]])`
  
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

[⮥](#iturtle-api-documentation) <a name="attack"></a>`attack([side [, count]])`
  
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

[⮥](#iturtle-api-documentation) <a name="attackUp"></a>`attackUp([side [, count]])`
  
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

[⮥](#iturtle-api-documentation) <a name="attackDown"></a>`attackDown([side [, count]])`
  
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

This section covers a small list of extra, commonly used turtle maneuvers, as well as a few other miscellaneous QoL methods added.

The latter section will cover the more complex looping methods to give developers a flexible system to compose specific looped instructions with.

---

[⮥](#iturtle-api-documentation) <a name="turnAroundLeft"></a>`turnAroundLeft([count [, dig]])`
  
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

[⮥](#iturtle-api-documentation) <a name="turnAroundRight"></a>`turnAroundRight([count [, dig]])`
  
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

[⮥](#iturtle-api-documentation) <a name="shiftLeft"></a>`shiftLeft([count [, dig]])`
  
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

[⮥](#iturtle-api-documentation) <a name="shiftRight"></a>`shiftRight([count [, dig]])`
  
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

[⮥](#iturtle-api-documentation) <a name="registerDirection"></a>`registerDirection(direction)`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Allows the user to register the turtle's current facing direction. The turtle  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;calibrates the orientation of its compass relative to the `direction` given,  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;registering all four directions at once.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `direction : string` The cardinal direction to register.  
Should be `"north"`, `"south"`, `"east"`, or `"west"`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Notes**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Only needs to be called once per turtle. Data will persist between  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;loading. Creates a small file named `.iturtle.dat` saved to the root.

---

[⮥](#iturtle-api-documentation) <a name="unregisterDirection"></a>`unregisterDirection()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Allows the user to unregister the turtle's current facing direction, disabling  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;its internal compass entirely.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Notes**
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;This will delete any `.iturtle.dat` file currently in existence.

---

[⮥](#iturtle-api-documentation) <a name="setDirection"></a>`setDirection(direction)`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rotates the robot to face the cardinal direction provided. Resulting  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;direction is based off of how `registerDirection` was calibrated.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `direction : string` The cardinal direction to rotate to.  
Should be `"north"`, `"south"`, `"east"`, or `"west"`.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `bool | nil` Whether the turtle ended up facing the direction requested.

---

[⮥](#iturtle-api-documentation) <a name="getDirection"></a>`getDirection()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Returns which cardnial direction the turtle is facing. Resulting direction  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;is based off of how `registerDirection` was calibrated.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `string | nil` The cardinal direction the turtle is currently facing.

---

[⮥](#iturtle-api-documentation) <a name="blockData"></a>`blockData()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves the table of information acquired by `inspect` directly without the  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;`boolean` success result. Will always return a `table`, even if it's an empty  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;one. Helpful for on the fly condition checks.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `table` Information about the block scanned, if any.

---

[⮥](#iturtle-api-documentation) <a name="blockDataUp"></a>`blockDataUp()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves the table of information acquired by `inspectUp` directly without  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;the `boolean` success result. Will always return a `table`, even if it's an  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;empty one. Helpful for on the fly condition checks. 
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `table` Information about the block scanned, if any.

---

[⮥](#iturtle-api-documentation) <a name="blockDataDown"></a>`blockDataDown()`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Retrieves the table of information acquired by `inspectDown` directly  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;without the `boolean` success result. Will always return a `table`, even  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;if it's an empty one. Helpful for on the fly condition checks. 
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `table` Information about the block scanned, if any.

&nbsp;  
&nbsp;  

## Loop Methods

These are powerful functions that try to give a more plug and play feel to programming looping instructions for turtles. They offer a variety of ways to handle repeating entire functions.

NOTE: If any function passed as a parameter returns a **truthy** value, it will immediately end the loop it's in. This allows developers much more agency on ending loops early if they need to for whatever reason.

---

[⮥](#iturtle-api-documentation) <a name="loop"></a>`loop(fn [, stagingFn [, count]])`
  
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

---

[⮥](#iturtle-api-documentation) <a name="loopSwap"></a>`loopSwap(fn [, stagingFn [, count]])`
  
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

---

[⮥](#iturtle-api-documentation) <a name="loopUntil"></a>`loopUntil(fn [, stagingFn [, timeout]])`
  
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

---

[⮥](#iturtle-api-documentation) <a name="loopSwapUntil"></a>`loopSwapUntil(fn [, stagingFn [, timeout]])`
  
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

---

[⮥](#iturtle-api-documentation) <a name="loopTimedOut"></a>`loopTimedOut([idx])`
  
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

[⮥](#iturtle-api-documentation) <a name="loopTimeLeft"></a>`loopTimeLeft([id])`
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Works similarly to `loopTimedOut`, but returns the amount of time left  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;remaining in the loop instead.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Parameters**

1. `idx? : number` The index of the timer you would like to check. Defaults to  
the last timer on the timeout stack.
  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;**Returns**

1. `number | nil` The amount of time remaining in the timer, if one exists.

&nbsp;