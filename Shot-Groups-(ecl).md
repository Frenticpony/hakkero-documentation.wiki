#### Contents
##### Initialization
[CreateShotDictionary](#CreateShotDictionary)  
[ShotDictionary_Activate](#ShotDictionary_Activate)  
[ShotDictionary_Deactivate](#ShotDictionary_Deactivate)  
[ShotGroup_Initialize](#ShotGroup_Initialize)  
[ShotGroup_SetFireStyle](#ShotGroup_SetFireStyle)  
[ShotGroup_SetFireRadius](#ShotGroup_SetFireRadius)  
[ShotGroup_SetOriginPointOffset](#ShotGroup_SetOriginPointOffset)  
[ShotGroup_SetSpeed](#ShotGroup_SetSpeed)  
[ShotGroup_SetAngle](#ShotGroup_SetAngle)  
[ShotGroup_SetGraphic](#ShotGroup_SetGraphic)  
[ShotGroup_SetDelay](#ShotGroup_SetDelay)  
[ShotGroup_SetShotCount](#ShotGroup_SetShotCount)  
[ShotGroup_SetFireSound](#ShotGroup_SetFireSound)  
[ShotGroup_SetTransformSound](#ShotGroup_SetTransformSound)  
[ShotGroup_Fire](#ShotGroup_Fire) 
##### Transformation Instructions 
[SetShotPattern_Boost](#SetShotPattern_Boost)  
[SetShotPattern_Accelerate](#SetShotPattern_Accelerate)  
[SetShotPattern_AccelerateAtAngle](#SetShotPattern_AccelerateAtAngle)  
[SetShotPattern_ChangeSpeed](#SetShotPattern_ChangeSpeed)  
[SetShotPattern_ChangeSpeedAtAngle](#SetShotPattern_ChangeSpeedAtAngle)  
[SetShotPattern_AngularVelocity](#SetShotPattern_AngularVelocity)   
[SetShotPattern_ChangeMotion](#SetShotPattern_ChangeMotion)  
[SetShotPattern_MotionVector](#SetShotPattern_MotionVector)  
[SetShotPattern_FireAtBorder](#SetShotPattern_FireAtBorder)  
[SetShotPattern_FireAtFrame](#SetShotPattern_FireAtFrame)  
[SetShotPattern_DeleteAndFire](#exi_eton_del)  
[SetShotPattern_Armor](#SetShotPattern_Armor)  
[SetShotPattern_IgnoreAutoDelete](#SetShotPattern_IgnoreAutoDelete)   
[SetShotPattern_ChangeGraphic](#SetShotPattern_ChangeGraphic)   
[SetShotPattern_ChangeBlendType](#SetShotPattern_ChangeBlendType)   
[SetShotPattern_ChangeFilterType](#SetShotPattern_ChangeFilterType)  
[SetShotPattern_Wait](#SetShotPattern_Wait)   
[SetShotPattern_Jump](#SetShotPattern_Jump)  
[SetShotPattern_PlaySE](#SetShotPattern_PlaySE)   
[SetShotPattern_Delete](#SetShotPattern_Delete)  
##### Laser Instructions 
[LaserGroup_Initialize](#LaserGroup_Initialize)  
[LaserGroup_SetType](#LaserGroup_SetType)  
[LaserGroup_SetLength](#LaserGroup_SetLength)  
[LaserGroup_SetRenderWidth](#LaserGroup_SetRenderWidth)  
[LaserGroup_SetIntersectionWidth](#LaserGroup_SetIntersectionWidth)  
[StraightLaserGroup_LinkAngles](#StraightLaserGroup_LinkAngles)  
##### Utility 
[ShotGroup_GetPatternSize](#ShotGroup_GetPatternSize) 
## Initialization
### CreateShotDictionary
```
Arguments:
   a) int (object id)
Return Type:
   int (object id)

CreateShotDictionary();
```
Creates a new shot group storage object assigned to object `a` and returns the new object's ID.  
  
_Important concept (origin point): When a shot group is fired with `ShotGroup_Fire`, their_ **origin point** _will be the movement position of the assigned parent object._
### ShotDictionary_Activate
```
Arguments:
   a) int (object id)

ShotDictionary_Activate(dict);
```
Enables a shot group storage object of ID `a`.  
  
_Storage objects are enabled by default, so this is only necessary if one was previously disabled._
### ShotDictionary_Deactivate
```
Arguments:
   a) int (object id)

ShotDictionary_Deactivate(dict);
```
Disables a shot group storage object of ID `a`.  
  
_Disabled storage objects can be freely edited and accessed, but their shots cannot be fired with `ShotGroup_Fire`._
### ShotGroup_Initialize
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) int (firing pattern type)
   d) int (graphic id)
   e) int (delay time)

ShotGroup_Initialize(dict, group, style, graphic, delay);
```
Initializes a shot group within storage object `a` with the group ID `b` and sets some basic values.  
  
_A full list of patterns for `c` can be found Here._
> to-do: create page
### ShotGroup_SetFireStyle
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) int (firing pattern type)

ShotGroup_SetFireStyle(dict, group, style);
```
Sets the firing pattern type of a shot group.
### ShotGroup_SetFireRadius
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) float (radial offset distance)

ShotGroup_SetFireRadius(dict, group, radius);
```
Sets the individual firing radial offset of a shot group.  
  
_When shots are fired, they will spawn at distance `c` pixels away from their origin point, based on their individual angle._
### ShotGroup_SetOriginPointOffset
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) float (radial offset distance)
   d) float (radial offset angle)

ShotGroup_SetOriginPointOffset(dict, group, distance, angle);
```
Offsets the origin point of a shot group based on a distance and angle from main object.
### ShotGroup_SetSpeed
```
Arguments:
   a) int (object id)
   b) int (group id)
   *c) float (speed)
   *d) float (layer speed)

ShotGroup_SetSpeed(dict, group, speedA, speedB);
```
Sets the firing speeds of a shot group.  Layered shots will fall evenly between these two speeds.

_`NEG` can be used with `*` parameters as a `NO_CHANGE`._
### ShotGroup_SetAngle
```
Arguments:
   a) int (object id)
   b) int (group id)
   *c) float (angle)
   *d) float (layer angle)

ShotGroup_SetAngle(dict, group, angleA, angleB);
```
Sets the firing angle of a shot group.

_`NEG` can be used with `*` parameters as a `NO_CHANGE`._

_The angle of individual shots is dependent on the group's firing pattern type._
### ShotGroup_SetGraphic
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) int (graphic id)

ShotGroup_SetGraphic(dict, group, graphic);
```
Set the shot graphic to be used by a shot group.
### ShotGroup_SetDelay
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) int (delay time)

ShotGroup_SetDelay(dict, group, delay);
```
Sets the amount of delay in frames from the shot's spawn to actual firing and first instruction execution.  
  
_Fog/cloud effect seen when shots are fired.  During this time, the shot's hitbox is disabled.  Common values used in Touhou are 8, 16, and 26._
### ShotGroup_SetShotCount
```
Arguments:
   a) int (object id)
   b) int (group id)
   *c) int (shot count)
   *d) int (layer count)

ShotGroup_SetShotCount(dict, group, countA, countB);
```
Sets the amount of shots to be fired in a shot group.  
  
_Orientation of individual shots are dependent on the group's firing pattern type._
### ShotGroup_SetFireSound
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) int (sound effect id)

ShotGroup_SetFireSound(dict, group, sound);
```
Sets the sound effect id to play when shots are fired.  
  
_Commonly se_tan00 in modern games._
### ShotGroup_SetTransformSound
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) int (sound effect id)

ShotGroup_SetTransformSound(dict, group, sound);
```
Sets the sound effect id to play when various transformation instructions are reached.  
  
_Commonly se_kira00 in modern games._
### ShotGroup_Fire
```
Arguments:
   a) int (object id)
   b) int (group id)

ShotGroup_Fire(dict, group);
```
Fires a shot group.  
## Transformation Instructions
Note: All of the `Set` instructions below can instead be written as `Add` and omit their respective `x` argument to automatically emplace the instruction at the end of the instruction list.  
In addition, `Add` functions will `return` their index slot as an `int` value.  
If an argument has a `*` by its letter identifier, that value can be substituted by `NEG` to treat it as a no-change.
### SetShotPattern_Boost
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)

SetShotPattern_Boost(dict, group, index);
```
Sets a shot's speed to `speed + 5.0f`, then quickly decelerates it back to its original speed (before this instruction was reached) over 16 frames.  
  
_Used extensively when shots are fired in Touhou games._
### SetShotPattern_Accelerate
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (time)
   e) float (acceleration)

SetShotPattern_Accelerate(dict, group, index, async, time, acceleration);
```
For `d` frames, add `e` to a shot's speed.
### SetShotPattern_AccelerateAtAngle
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (time)
   e) float (acceleration)
   *f) float (angle)

SetShotPattern_AccelerateAtAngle(dict, group, index, async, time, acceleration, angle);
```
For `d` frames, add `e` to a shot's speed.  Can optionally change a shot's angle when this instruction is reached.
### SetShotPattern_ChangeSpeed
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (time)
   e) float (speed)

SetShotPattern_ChangeSpeed(dict, group, index, async, time, speed);
```
Over `d` frames, accelerate a shot's speed to `e`.
### SetShotPattern_ChangeSpeedAtAngle
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (time)
   e) float (speed)
   *f) float (angle)

SetShotPattern_ChangeSpeedAtAngle(dict, group, index, async, time, speed, angle);
```
Over `d` frames, accelerate a shot's speed to `e`.  Can optionally change a shot's angle when this instruction is reached.
### SetShotPattern_AngularVelocity
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (time)
   e) float (angular velocity)

SetShotPattern_AngularVelocity(dict, group, index, async, time, angvel);
```
For `d` frames, set the angular velocity of a shot to `e`.
### SetShotPattern_ChangeMotion
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (execution type)
   e) int (time)
   f) int (repeats)
   g) float (speed)
   h) float (angle)

SetShotPattern_ChangeMotion(dict, group, index, async, type, time, repeats, speed, angle);
```
See SetShotPattern_ChangeMotion.  
> to-do: create separate page for this ridiculous instruction
### SetShotPattern_MotionVector
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (time)
   e) float (speed)
   f) float (angle)

SetShotPattern_MotionVector(dict, group, index, async, time, speed, angle);
```
Sets an additional movement vector to a shot for `d` frames.  
### SetShotPattern_ReflectAtBorder
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) int (sides)

SetShotPattern_ReflectAtBorder(dict, group, index, sides);
```
Reflects a shot's angle when reaching a screen edge as defined by `d`.  
Screen edges `d` is defined using a four digit integer value, with each digit representing `true` or `false` for a side.   (Ex. `1110` to reflect when reaching either the left, right, or top of the screen.)  
* 1000: Left  
* 0100: Right  
* 0010: Top  
* 0001: Bottom
### SetShotPattern_FireAtBorder
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) int (group id to fire)
   d) int (sides)
   e) bool (delete)
   f) bool (preserve angle)

SetShotPattern_FireAtBorder(dict, group, index, group_to_fire, sides, delete, preserveAngle);
```
When a shot reaches a screen edge as defined by `d`, calls `ShotGroup_Fire` using shot group `c` with the origin point being at that shot's position.  If `e` is `true`, the original shot is deleted afterwards.  
Screen edges `d` is defined using a four digit integer value, with each digit representing `true` or `false` for a side.   (Ex. `1110` to create shots when reaching either the left, right, or top of the screen.)  
* 1000: Left  
* 0100: Right  
* 0010: Top  
* 0001: Bottom  

When argument `f` (preserve angle) is `true`, the starting angle of the new shot group will be set to the reflection angle of the original shot.  
### SetShotPattern_FireAtFrame
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (group id to fire)
   e) int (repeats)
   f) bool (frames between firing)
   g) bool (preserve angle)

SetShotPattern_FireAtFrame(dict, group, index, async, group_to_fire, repeats, frames, preserveAngle);
```
When this instruction is reached, calls `ShotGroup_Fire` using shot group `d` with the origin point being at the original shot's position.

This behavior will repeat 'e' times with 'f' frames between each loop.  

When argument `g` (preserve angle) is `true`, the starting angle of the new shot group will be set to the angle of the current shot.  
### SetShotPattern_DeleteAndFire
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) int (group id to fire)
   d) bool (preserve angle)

SetShotPattern_DeleteAndFire(dict, group, index, group_to_fire, preserveAngle);
```
Calls `ShotGroup_Fire` using shot group `c`, with the origin point being a shot's current position.  The original shot is then deleted.  

When argument `g` (preserve angle) is `true`, the starting angle of the new shot group will be set to the last angle of the original shot.  
### SetShotPattern_Armor
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (time)

SetShotPattern_Armor(dict, group, index, async, time);
```
For `d` frames, a shot cannot be deleted by bombs.
### SetShotPattern_IgnoreAutoDelete
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (time)

SetShotPattern_IgnoreAutoDelete(dict, group, index, async, time);
```
For `d` frames, a shot will not be deleted when it is outside the screen.
### SetShotPattern_ChangeGraphic
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) bool (asynchronous execution)
   d) int (delay)
   e) int (graphic id)

SetShotPattern_ChangeGraphic(dict, group, index, async, delay, graphic);
```
Sets a shot's graphic to `e`.  Can optionally add a delay effect using `d`.
### SetShotPattern_ChangeBlendType
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) int (blend type)

SetShotPattern_ChangeBlendType(dict, group, index, blend);
```
Sets a shot's blend type to type `c`.
### SetShotPattern_ChangeFilterType
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) int (filtering type)

SetShotPattern_ChangeFilterType(dict, group, index, filter);
```
Sets a shot's texture filtering type to type `c`.
### SetShotPattern_Wait
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) int (wait time)

SetShotPattern_Wait(dict, group, index, time);
```
When reached, delays the execution of the next instruction by `c` frames.
### SetShotPattern_Jump
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) int (target instruction index)

SetShotPattern_Jump(dict, group, index, target_index);
```
When reached, immediately jumps to instruction `c` and executes it.
### SetShotPattern_PlaySE
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)
   c) int (sound effect id)

SetShotPattern_PlaySE(dict, group, index, sound);
```
Plays a sound effect of id `c` defined in sound data.
### SetShotPattern_Delete
```
Arguments:
   a) int (object id)
   b) int (group id)
   x) int (instruction index)

SetShotPattern_Delete(dict, group, index);
```
Immediately deletes a shot.
## Laser Instructions
### LaserGroup_Initialize
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) int (laser type)
   d) int (laser length)
   e) float (laser width)

LaserGroup_Initialize(dict, group, style, length, width);
```
Initializes a laser shot group.

These will fire using the same breakable lasers as the `CreateLaserZ()` series of functions.

_Laser type can be `LASER_STRAIGHT`, `LASER_LOOSE`, or `LASER_CURVE`, and the actual laser length set by `length` will vary based on this type._
### LaserGroup_SetType
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) int (laser type)

LaserGroup_SetType(dict, group, style);
```
Sets the laser type of a laser shot group.

_Laser type can be `LASER_STRAIGHT`, `LASER_LOOSE`, or `LASER_CURVE`._
### LaserGroup_SetLength
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) int (length)

LaserGroup_SetLength(dict, group, length);
```
Sets the laser length of a laser shot group.

_The actual laser length set by `length` will vary based on the laser's type._
### LaserGroup_SetRenderWidth
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) float (width)

LaserGroup_SetRenderWidth(dict, group, width);
```
Sets the render width of a laser shot group.

_This width is visual only and will not affect the laser's collision intersection._
### LaserGroup_SetIntersectionWidth
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) float (width)

LaserGroup_SetIntersectionWidth(dict, group, width);
```
Sets the intersection width of a laser shot group.

_This width is collision intersection only and will not affect the laser's render width._
### StraightLaserGroup_LinkAngles
```
Arguments:
   a) int (object id)
   b) int (group id)
   c) bool (link angles)

StraightLaserGroup_LinkAngles(dict, group, link_angles);
```
If true, the laser firing angle of a straight laser will be linked to the laser object's move angle.

_This is primarily useful for instructions like `AddShotPattern_Orbit()` and `AddShotPattern_FireAtBorder()`, as they update or pass down a move angle._
## Utility
### ShotGroup_GetPatternSize
```
Arguments:
   a) int (object id)
   b) int (group id)
Return Type:
   int (size)
```
Returns the size of an instruction list.
