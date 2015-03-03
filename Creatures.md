So far, three creature types have been defined. They are all controlled at revolute joints on limbs. Note that there are no limits to joint rotation angle, and that limbs never collide with any part of the player's own body.

# bipoid

A `bipoid` has two legs, each extending 2m, directly attached to the head. Each leg terminates in a circle which can act like a wheel or foot: it is on a rotating joint, but (as with any joint) it can also be held steady.

Head diameter is 0.5m with a density of 10 kg/m2, and limbs have double the density. Its total mass is 11.5 kg.

![bipoid diagram showing body components, points of interest and joints.](https://raw.githubusercontent.com/floybix/hatto/master/runner/resources/bipoid.png)

# humanoid

A `humanoid` has two legs and two arms, each 1.5m in length. The legs have an additional jointed segment ("feet") of 0.25m. Arms, legs and head are attached to the 1m x 0.5m torso; the head is welded on.

Head diameter is 0.5m. Head, torso and arms have a density of 5 kg/m2, while legs have a density of 20 kg/m2. Its total mass is 11.5 kg.

![humanoid diagram showing body components, points of interest and joints.](https://raw.githubusercontent.com/floybix/hatto/master/runner/resources/humanoid.png)

# wormoid

A `wormoid` has a single limb of 8 equal segments, each 0.75m, with a total length 5.3m. The first segment -- component `seg-1` -- is welded to the head, while the others are attached with revolute joints.

Head diameter is 0.2m, the same as the limb segments, and all have a density of 10 kg/m2. Its total mass is 12.5kg.

![wormoid diagram showing body components, points of interest and joints.](https://raw.githubusercontent.com/floybix/hatto/master/runner/resources/wormoid.png)
