The arrow controller detaches the arrow from the bow, turns off kinematic behaviour and applies the previously determined initial velocity.

The critical aspect of controlling the arrow's behaviour is in the FixedUpdate. A drag force is applied based on the square of the arrow's velocity. The drag force is always applied behind the arrow's centre of gravity, this makes the drag force a stabilising force, encouraging the arrow to point in the direction of travel.

The actual values for csa (cross-sectional area) and cd (drag coefficient) are somewhat arbitrary due to the complications of real world arrow flight, not least from the modal response of the arrow shaft to the launch loads. However, for the purposes of this work, I would suggest minor tuning of cd.csa be used to get the exact range you want, after you have selected the draw weight of the bow. From online research the current set up is reasonably representative of a modern longbow (not a medieval war bow).

For collision detection, it is worth being aware that frame render steps are not aligned with the physics system, so you may gain or lose a frame. Changing the size of the collider on the arrow is an easy way to help ensure the arrow actually gets stuck in the target. FYI I discovered that heavily scaled primitives seemed to not be calculated correctly for collision detection so try to avoid that.

This study does not include object destruction or projectile pooling, but these should of course be considered for any serious application.