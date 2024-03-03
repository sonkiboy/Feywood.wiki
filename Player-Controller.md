Inspector Functions:

**Current Restriction**: This determines how the player is allowed to move
- None: no restrictions, player can move in all directions
- X Only: can only move along the X Axis
- z Only: can only move along the Z Axis
- Restricted Direction: can only move along the stored restricted direction (for example, when pushing/pulling an object, the restricted direction is set to the local direction of the object, and the player can only move forward/backwards along that direction)
- Climbing: Can only move along the LOCAL Y and Z axis (Shouldn't really be used outside of the climbing mechanic)
- No Movement: Cannot move

**Speed**: determines the speed of the player

**Jump Force**: the upward force applied to the player when jumping, higher the number the higher the jump

**Climbing Mask**: used to determine which layers can be climbed on

**Climbing Angle Threshold**: Determines the lowest angle the player can climb on, if the player is climbing on an angle equal to or lower than this then they will stop climbing and return to moving normally

**Is Hidden**: determines if the player is hidden or not
