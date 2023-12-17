#### Contents 
##### System Instructions 
[CreateSprite](#CreateSprite)  
[CreateChild](#CreateChild)  
[Wait](#Wait)  
[Jump](#Jump)  
[JumpTimes](#JumpTimes)  
NotifyEvent  
PlaySE  
NoOp  
[Delete](#Delete)  
##### Render Instructions 
SetRenderPriority  
MirrorX  
MirrorY  
[Render_ChangePositionBezier](#Render_ChangePositionBezier)  
[Render_SetRotation](#Render_SetRotation)  
[Render_SetAngle](#Render_SetAngle)  
[Render_ChangeAngle](#Render_ChangeAngle)  
[Render_AddAngle](#Render_AddAngle)  
[Render_SetScale](#Render_SetScale)  
[Render_ChangeScale](#Render_ChangeScale)  
[Render_SetAlpha](#Render_SetAlpha)  
[Render_ChangeAlpha](#Render_ChangeAlpha)  
[Render_SetColorRGB](#Render_SetColorRGB)  
[Render_SetColorHSV](#Render_SetColorHSV)  
[Render_SetBlendType](#Render_SetBlendType)  
[Render_SetTextureFilter](#Render_SetTextureFilter)  
[Render_ScrollTexture](#Render_ScrollTexture)  
##### Move Instructions 
[Move_SetPosition](#Move_SetPosition)  
[Move_AddPosition](#Move_AddPosition)  
[Move_SetPositionAtCenter](#Move_SetPositionAtCenter)  
[Move_SetSpeed](#Move_SetSpeed)  
[Move_SetMaxSpeed](#Move_SetMaxSpeed)  
[Move_SetAngle](#Move_SetAngle)  
[Move_AddAngle](#Move_AddAngle)  
[Move_SetDistanceAtAngle](#Move_SetDistanceAtAngle)  
[Move_MoveAtDistance](#Move_MoveAtDistance)  
[Move_SetAcceleration](#Move_SetAcceleration)  
[Move_SetAccelerationAtAngle](#Move_SetAccelerationAtAngle)  
[Move_ModifySpeedAtAngle](#Move_ModifySpeedAtAngle)  
[Move_SetAngularVelocity](#Move_SetAngularVelocity)  
[Move_SetMoveVector](#Move_SetMoveVector)  
Move_BezierA  
Move_BezierB  
Move_BezierC  
Move_BezierD  
## Usage Tips
### Object Lifetime
Sprites created via script functions `CreateSpriteA1();` and `CreateSpriteA2();`, as well as the `CreateSprite();` instruction require their lifetime to be managed, usually with the script function `Obj_Delete();` or the `Delete();` instruction.  Ensure you are deleting each object you are creating!

_Note:_ `CreateSpriteA1();` _and_ `CreateSpriteA2();` _return their object ID!_
### Overloading
Some functions will feature multiple argument lists and function templates, with behaviors unique to each.  

_Ex:_ `Render_SetScale();` _written as_ `Render_SetScale(2);` _will set a sprite's X, Y, and Z scale to_ `2` _, whereas_ `Render_SetScale(1, 2);` _will instead set its X scale to_ `1` _and its Y scale to_ `2` _._  
### ASYNC
A value specified as `x` in the argument list is an optional parameter and can be omitted.  
This is most commonly the `ASYNC` parameter, found in any instruction that executes over time.  

Using `ASYNC` will delay the next instruction's execution until the current one has completed.  

_Ex:_ `Render_ChangeAngle(ASYNC, LINEAR_1X, 60, 90);` _can instead be written as_ `Render_ChangeAngle(LINEAR_1X, 60, 90);` _if the ASYNC parameter is not desired._
### Random Values
If a value type has an `*` following its value type, this value can be written as a single number or a `rand(min, max)` function.  

_Ex:_ `Render_SetAngle(180);` _will set a sprite's Z angle to 180, and_ `Render_SetAngle(rand(0, 360));` _will instead set the angle to a random value from_ `0` _to_ `360` _each time the instruction is executed._
## System Instructions
### CreateSprite
```
Arguments:
   x) int (image id)
   b) int (sprite id)
   c) int (script id)
```
```
CreateSprite(img, sprite, script);
```
Creates a new sprite from sprite data from the specified IDs.  
### CreateChild
```
Arguments:
   x) int (image id)
   b) int (sprite id)
   c) int (script id)
```
```
CreateChild(img, sprite, script);
```
Creates a new sprite from sprite data from the specified IDs.  

This new sprite shares its movement position, alpha, and color with the sprite that called the script containing this instruction.  
### Wait
```
Arguments:
   a) int (frames)
```
```
Wait(frames);
```
Delays the execution of the next instruction by `a` frames.  
### Jump
```
Arguments:
   a) int (index)
```
```
Jump(index);
```
When reached, immediately jumps to instruction `a` and executes it.  
### JumpTimes
```
Arguments:
   a) int (index)
   b) int (loop count)
```
```
JumpTimes(index, loop_count);
```
Similar to `Jump();`, but will only jump a specified number of times defined by `b`.
### Delete
```
Arguments:
   None
```
```
Delete();
```
Deletes the sprite object.  
## Render Instructions 
### Render_SetRotation
```
Arguments:
   a) float* (z rotation)
```
```
Render_SetRotation(z);
```
```
Arguments:
   a) float* (x rotation)
   b) float* (y rotation)
   c) float* (z rotation)
```
```
Render_SetRotation(x, y, z);
```
Sets continual X/Y/Z axis rotations of a sprite.   
### Render_SetAngle
```
Arguments:
   a) float* (z angle)
```
```
Render_SetAngle(z);
```
```
Arguments:
   a) float* (x angle)
   b) float* (y angle)
   c) float* (z angle)
```
```
Render_SetAngle(x, y, z);
```
Sets X/Y/Z drawing angles of a sprite.  
### Render_ChangeAngle
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation type)
   b) int (interpolation time)
   c) float* (z angle)
```
```
Render_ChangeAngle(ASYNC, ipType, ipTime, z);
```
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation type)
   b) int (interpolation time)
   c) float* (x angle)
   d) float* (y angle)
   e) float* (z angle)
```
```
Render_ChangeAngle(ASYNC, ipType, ipTime, x, y, z);
```
Interpolates a sprite's X/Y/Z drawing angles over `b` frames.  
### Render_AddAngle (Fixed)
```
Arguments:
   a) float* (added z angle)
```
```
Render_AddAngle(z);
```
```
Arguments:
   a) float* (added x angle)
   b) float* (added y angle)
   c) float* (added z angle)
```
```
Render_AddAngle(x, y, z);
```
Adds the specified drawing angles to a sprite. 
### Render_AddAngle (Interpolated)
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation type)
   b) int (interpolation time)
   c) float* (added z angle)
```
```
Render_AddAngle(ASYNC, ipType, ipTime, z);
```
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation type)
   b) int (interpolation time)
   c) float* (added x angle)
   d) float* (added y angle)
   e) float* (added z angle)
```
```
Render_AddAngle(ASYNC, ipType, ipTime, x, y, z);
```
Adds the specified drawing angles to a sprite over `b` frames via interpolation.  
### Render_SetScale
```
Arguments:
   a) float* (xyz scale)
```
```
Render_SetScale(xyz);
```
```
Arguments:
   a) float* (x scale)
   b) float* (y scale)
```
```
Render_SetScale(x, y);
```
```
Arguments:
   a) float* (x scale)
   b) float* (y scale)
   c) float* (z scale)
```
```
Render_SetScale(x, y, z);
```
Sets a sprite's X/Y/Z render scale.  
### Render_ChangeScale
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation type)
   b) int (interpolation time)
   c) float* (xyz scale)
```
```
Render_ChangeScale(ASYNC, ipType, ipTime, xyz);
```
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation type)
   b) int (interpolation time)
   c) float* (x scale)
   d) float* (y scale)
```
```
Render_ChangeScale(ASYNC, ipType, ipTime, x, y);
```
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation type)
   b) int (interpolation time)
   c) float* (x scale)
   d) float* (y scale)
   e) float* (z scale)
```
```
Render_ChangeScale(ASYNC, ipType, ipTime, x, y, z);
```
Interpolates a sprite's X, Y, and Z render scale to the specified values over `b` frames.  
### Render_SetAlpha
```
Arguments:
   a) int (alpha)
```
```
Render_SetAlpha(alpha);
```
Sets a sprite's alpha value.  

_Fully Transparent - 0 ------- 255 - Fully Opaque_
### Render_ChangeAlpha
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation type)
   b) int (interpolation time)
   c) int (alpha)
```
```
Render_ChangeAlpha(ASYNC, ipType, ipTime, alpha);
```
Interpolates a sprite's alpha to `c` over `b` frames.  
### Render_SetColorRGB
```
Arguments:
   a) int (red)
   b) int (green)
   c) int (blue)
```
```
Render_SetColorRGB(red, green, blue);
```
Sets a sprite's RGB color.  
### Render_SetColorHSV
```
Arguments:
   a) int (hue)
   b) int (saturation)
   c) int (value)
```
```
Render_SetColorHSV(hue, saturation, value);
```
Sets a sprite's color via HSV.  
### Render_SetBlendType
```
Arguments:
   a) int (blend-type)
```
```
Render_SetBlendType(blend);
```
Sets a sprite's blending mode.  

For more information about available blend modes, please see: _link_
### Render_SetTextureFilter
```
Arguments:
   a) int (filter-type)
```
```
Render_SetTextureFilter(filter);
```
Sets a sprite's texture filter mode.  

For more information about available filtering modes, please see: _link_
### Render_ScrollTexture
```
Arguments:
   a) float (x_rate)
   a) float (y_rate)
```
```
Render_ScrollTexture(x_rate, y_rate);
```
Adds the specified rates to a sprite's texture `U` or `V` coordinate each frame after this instruction is reached.  

_Note: This scrolling will continue indefinitely or until another instance of this instruction is called._
## Movement Instructions 
### Move_SetPosition
```
Arguments:
   a) float* (x)
   b) float* (y)
```
```
Move_SetPosition(x, y);
```
Sets a sprite's movement position.  
### Move_AddPosition
```
Arguments:
   a) float* (x)
   b) float* (y)
```
```
Move_AddPosition(x, y);
```
Adds the specified X/Y values to a sprite's movement position.  
### Move_SetPositionAtCenter
```
Arguments:
   None
```
```
Move_SetPositionAtCenter();
```
Sets the sprite's move positon to the center of the stage field.

_This center is calculated based on bounds set by the_ `SetStgFrame();` _function._
### Move_SetSpeed
```
Arguments:
   a) float* (speed)
```
```
Move_SetSpeed(speed);
```
Sets a sprite's movement speed.  
### Move_SetMaxSpeed
```
Arguments:
   a) float* (speed)
```
```
Move_SetMaxSpeed(speed);
```
Sets a sprite's maximum movement speed. 
### Move_SetAngle
```
Arguments:
   a) float* (angle) (degrees)
```
```
Move_SetAngle(angle);
```
Sets a sprite's movement angle.  

_Note: Not to be confused with drawing angle._
### Move_AddAngle
```
Arguments:
   a) float* (angle) (degrees)
```
```
Move_AddAngle(angle);
```
Adds the specified value to a sprite's movement angle.  

_Note: Not to be confused with drawing angle._
### Move_SetDistanceAtAngle
```
Arguments:
   a) float* (distance)
   b) float* (angle) (degrees)
```
```
Move_SetDistanceAtAngle(distance, angle);
```
Sets a sprite's position by calculating the following:
```
x = distance * cos(angle);
y = distance * sin(angle);
```

_Note: This will also set the movement angle of the sprite to_ `b` _._
### Move_MoveAtDistance
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation type)
   b) int (interpolation time)
   c) float* (distance)
   d) float* (angle)
```
```
Move_MoveAtDistance(ASYNC, ipType, ipTime, distance, angle);
```
Interpolates a sprite's position to a point determined by `c <angle>` and `d <distance>` over `b` frames.  
### Move_SetAcceleration
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (instruction time)
   b) float* (acceleration)
```
```
Move_SetAcceleration(ASYNC, time, acceleration);
```
For `a` frames, sets a sprite's movement acceleration.  
### Move_SetAccelerationAtAngle
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation time)
   b) float* (acceleration)
   c) float* (angle)
```
```
Move_SetAccelerationAtAngle(ASYNC, time, acceleration, angle);
```
For `a` frames, sets a sprite's movement acceleration.  

Additionally sets a sprite's movement angle.  
### Move_ModifySpeedAtAngle
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (interpolation time)
   b) float* (target speed)
   c) float* (angle)
```
```
Move_ModifySpeedAtAngle(ASYNC, time, speed, angle);
```
For `a` frames, linearly interpolates a sprite's movement speed to `b` over `a` frames.  

Additionally sets a sprite's movement angle.  
### Move_SetAngularVelocity
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (instruction time)
   b) float* (angular velocity)
```
```
Move_SetAngularVelocity(ASYNC, time, angVel);
```
For `a` frames, sets a sprite's movement angular velocity.  
### Move_SetMoveVector
```
Arguments:
   x) ASYNC (asynchronous execution)
   a) int (instruction time)
   b) float* (speed)
   c) float* (angle)
```
```
Move_SetMoveVector(ASYNC, time, speed, angle);
```
For `a` frames, applies an additional movement vector to a sprite.  