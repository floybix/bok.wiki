You can write a "player" program to control a creature. The player sees the state of the world every time step, such as its own position and the position of its opponent, and responds with actions like moving the joints in its body.

Since creatures have different limbs and joints, a program is specific to one type of creature. So the first decision is, which type of [[creature|Creatures]] will your player be controlling?

Bok [[games|Games]] come in several types with different aims: `sumo`, `altitude`, `energy-race` and `hunt`. Player programs will usually be specific to one of these game types.

You can write a player program in any language as it will be running over the network; see [[Player servers|Player servers]].

# Perception

Bok provides high-level sensory input, ignoring the tasks of object segmentation and visual tracking. A player perceives the world every time step as a set of (named) entities. In the basic `sumo` game these are itself, its opponent and the ground. Each entity has a set of (named) components: the head and limbs of the creatures, or the single block that is the ground. Each component is represented by one or more Point Of Interest, like the ends of limbs or the edges of a platform. Finally, player entities can also perceive their own set of (named) joints. In more detail:

* a **scene** perception consists of
  * metadata (e.g. my entity id, other players' entity ids, game type)
  * **entities**
  * raycast results (see below)
  * player energy levels (for `energy-race` games)
  * player gun info (for `hunt` games)
* **entities** consist of
  * type (`:fixed, :movable, :food, :creature`)
  * **components**
  * **joints** (only in one's self entity)
  * center of mass and velocity
* **components** consist of
  * **points-of-interest**
  * angle
  * angular-velocity
* **points-of-interest** have position and velocity.
* **joints** have
  * joint speed
  * joint angle
  * motor speed
  * motor torque


## The Raycast API

There is another way to receive sensory input: using raycasting. A raycast is an action asking what can be seen at a specific angle from one's eyes (i.e. head position). The result of a raycast is returned in the scene perception on the following time step, and consists of the entity id of whatever entity was seen, if any, and the distance to it. One one raycast angle can be perceived per time step.


## Line of sight filtering

If another player (specifically its head) can not be seen directly, i.e. when some other object is blocking the line of sight, that player can not be perceived and is omitted from the scene.

## Units

Data are given in units of metres, kilograms and seconds (MKS). Angles are in radians where positive is counter-clockwise, and offset from a zero reference angle. The reference angle for all creature limbs is straight down. Angular velocity (and joint speed of revolute joints) is in radians per second.




## Example

Take a scene where two players are both using the `bipoid` creature type:

![bipoid diagram showing body components, points of interest and joints.](https://raw.githubusercontent.com/floybix/hatto/master/runner/resources/bipoid.png)

Player A will receive information about the state of the world in the following nested data structure (the values here do not correspond to the image above). The top-level keys include `my-key` and `entities`. The value of `my-key` looks up data on the player itself in `entities`.

```

```

# Action

A player responds to its perception of the world by taking actions. Usually this involves moving, using its joints. Accordingly, the response data gives the target speed for each joint to move at, or a `nil` value if a joint should relax. Note that a value of 0 means that force should be actively exerted to maintain the joint speed at zero despite contact forces.

Joints have a maximum motor torque, currently 100 N m.

In the example above the player could respond with
```
{:joints {:limb-a-rj 5.0
          :limb-b-rj nil}}
```

# Implementation

How you go about implementing a player program will depend on the language you use. See:

* [[Clojure players]]
* ...


