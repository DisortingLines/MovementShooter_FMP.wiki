Here is the sub-directory for all things regarding the player systems, most notably movement.

Note that anything regarding the weapon functionality will not be listed here, but rather within the Weapons sub-category.

# Player Controller

This section will cover the player controller, which manages the player movement.

## Editor

Here are the exposed variables for the Player Controller script. You shouldn't need to modify anything past these.

![](https://imgur.com/XnS08y0.jpg)

### Components
**Rb (Rigidbody)** is gotten within the start method so it isn't necessary to manually assign it.

**Player Cam (Transform)** is referring to a separate prefab, named internally as 'CameraContainer'. Ensure that it is not referring to, or that the camera container is not, a child of the main player object.

**Orientation (Transform)** is an empty, unmodified child of the root player object. ensure the vectors for both transform and scale are zeroed and the scale is set to 1 on all axes.

### Variables
**Move Impulse (float)** is how much force is applied to the player's rigid-body when they try to move. ***Note that this does not affect movement speed, but the acceleration of the player.***

**Walk/Sprint Max Speed (float)** refer to the max speed the player can attain when walking and sprinting respectively. This doesn't clamp the player's movement speed, however.

**Grounded (bool)** refers to whether or not the ground detection function has detected if the player is standing on the ground or not.

**Ground Layer (Layer Mask)** determines which physics layers the ground detection function uses to decide whether to deem the player as grounded.

**Drag (float)**  is used to determine how much resistance the player experiences when moving.

**Max Slope Angle (float)** is the threshold used by the ground detection to determine whether they're in contact with solid ground, or a wall/side of a ground object.

**Slide Force (float)** determines how much force is applied to the rigid-body when initiating a slide.

**Slide Drag (float)** determines how much resistance is applied to a slide, just as the regular Drag variable is used on regular movement. ***This stacks on top of regular drag, so to increase slide distance by lessening friction, set this as a negative value.***

**Jump Force (float)** is how much force is applied to the rigid-body to initiate a jump.

#### Wall Running
**Is Wall Left/Is Wall Right/Is Wallrunning (bool)** are exposed for debugging purposes. These are not to be manually set before or during runtime.

**Wall Layer (Layer Mask)** determines what layer masks can be used to check for suitable walls to run on.

**Wall Jump Force (float)** is how much force the player jumps off of attached walls with, just like the regular jump.

