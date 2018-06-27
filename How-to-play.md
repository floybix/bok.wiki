You can write a "player" program to control a creature. The player sees the state of the world every time step, such as its own position and the position of its opponent, and responds with actions like moving the joints in its body.

Since creatures have different limbs and joints, a program is specific to one type of creature. So the first decision is, which type of [[creature|Creatures]] will your player be controlling?

Bok [[games|Games]] come in several types with different aims: `sumo`, `altitude`, `energy-race`, `hunt` and `vortex`. Player programs will usually be specific to one of these game types.

You can write a player program in any language as it will be running over the network; see [[Player servers|Player servers]].

# Perception

Bok provides high-level sensory input, ignoring the tasks of object segmentation and visual tracking. A player perceives the world every time step as a set of (named) entities. In the basic `sumo` game these are itself, its opponent and the ground. Each entity has a set of (named) components: the head and limbs of the creatures, or the single block that is the ground. Each component is represented by one or more Point Of Interest, like the ends of limbs or the edges of a platform.

Finally, player entities know the state of their own joints, and can detect any other objects they are touching.

In more detail:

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
  * points-of-interest (each having position and velocity)
  * angle
  * angular-velocity
  * **contacts** (only in one's self entity)
* **contacts** have
  * entity-id (that I am touching)
  * points (depending on the shapes, may be > 1 point for a contact)
  * normal (vector [x y])
  * normal-impulses
  * tangent-impulses
* **joints** have
  * joint speed
  * joint angle
  * motor speed
  * motor torque


## The Raycast API

There is another way to receive sensory input: using raycasting. A raycast is an action asking what can be seen at specific angles from one's eyes (i.e. head position). The result of a raycast is returned in the scene perception on the following time step, and consists of the entity id of whatever entity was seen, if any, and the distance to it. Multiple raycast angles can be perceived per time step.


## Line of sight filtering

If another player (specifically its head) can not be seen directly, i.e. when some other object is blocking the line of sight, that player can not be perceived and is excluded from the perception data.

## Units

Data are given in units of metres, kilograms and seconds (MKS). Angles are in radians where positive is counter-clockwise, and offset from a zero reference angle. The reference angle for all creature limbs is straight down: therefore limb segments with positive angles point right, and negative left. Angular velocity (and joint speed of revolute joints) is in radians per second.

## Example

Take a scene where two players are both using the `bipoid` creature type:

![bipoid diagram showing body components, points of interest and joints.](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/bipoid.png)

Player A will receive information about the state of the world in the following nested data structure (the values here do not correspond to the image above). The top-level keys include `my-key` and `entities`. The value of `my-key` looks up data on the player itself in `entities`.

The data encoding in this example is [EDN (extensible data notation)](https://github.com/edn-format/edn).

```
{:my-key :player-a,
 :other-players #{:player-b},
 :dead-players #{},
 :game-type :sumo,
 :gravity [0.0 -10.0],
 :time 0.0625,
 :guns nil,
 :energy nil,
 :raycast ({:angle 0, :entity :player-b, :distance 19.900501}),
 :entities
 {:ground
  {:type :fixed,
   :components
   {:it
    {:angle 0.0,
     :ang-vel 0.0,
     :points
     ({:point [-15 0], :position [-15.0 0.0], :velocity [0.0 0.0]}
      {:point [15 0], :position [15.0 0.0], :velocity [0.0 0.0]})}},
   :center-of-mass [0.0 0.0],
   :velocity [0.0 0.0],
   :ang-vel 0.0},
  :player-b
  {:type :creature,
   :components
   {:leg-a2
    {:angle -0.15418871,
     :ang-vel -5.085607,
     :points
     ({:point [0.0 -1.0],
       :position [9.902391 0.031419516],
       :velocity [-3.1771407 -0.23443818]})},
    :leg-a1
    {:angle 0.08354569,
     :ang-vel 2.903983,
     :points
     ({:point [0.0 -1.0],
       :position [10.060224 0.96973205],
       :velocity [2.0184147 -0.5037533]})},
    :leg-b1
    {:angle 0.07445006,
     :ang-vel 2.3248622,
     :points
     ({:point [0.0 -1.0],
       :position [10.050722 0.97171587],
       :velocity [1.6142511 -0.5385152]})},
    :leg-b2
    {:angle -0.06972484,
     :ang-vel -2.2389994,
     :points
     ({:point [0.0 -1.0],
       :position [9.977032 0.02376324],
       :velocity [-0.7398797 -0.5470069]})},
    :head
    {:angle 0.08409492,
     :ang-vel 2.61325,
     :points
     ({:point [0 0],
       :position [9.976524 1.967101],
       :velocity [-0.7526537 -0.625]})}},
   :center-of-mass [10.000001 1.1878453],
   :velocity [-1.6429416E-8 -0.625],
   :ang-vel 0.0943025},
  :player-a
  {:joints
   {:leg-a2
    {:joint-angle 0.14607646,
     :joint-speed 4.980435,
     :motor-speed 5.0,
     :motor-torque 27.739393},
    :leg-b1
    {:joint-angle 0.011406634,
     :joint-speed 0.05610621,
     :motor-speed -2.0,
     :motor-torque -24.348429},
    :leg-b2
    {:joint-angle 0.07854703,
     :joint-speed 2.4503949,
     :motor-speed 2.0,
     :motor-torque 0.6542258}},
   :type :creature,
   :components
   {:leg-a2
    {:contacts
     ({:entity :ground,
       :points ([-9.8170185 0.018589973]),
       :normal [0.0 1.0]}),
     :angle 0.31434545,
     :ang-vel 3.9212081,
     :points
     ({:point [0.0 -1.0],
       :position [-9.769466 0.05264336],
       :velocity [3.1470912 0.8341455]})},
    :leg-a1
    {:angle -0.122914776,
     :ang-vel -1.0557128,
     :points
     ({:point [0.0 -1.0],
       :position [-10.084824 0.95402086],
       :velocity [-0.6913108 -0.13369769]})},
    :leg-b1
    {:angle -0.13155907,
     :ang-vel -1.2897222,
     :points
     ({:point [0.0 -1.0],
       :position [-10.092395 0.9581185],
       :velocity [-0.9414109 -0.06341177]})},
    :leg-b2
    {:contacts
     ({:entity :ground,
       :points ([-10.034843 0.0047341883] [-9.93535 0.009763241]),
       :normal [0.0 1.0]}),
     :angle 0.1007812,
     :ang-vel 0.86670524,
     :points
     ({:point [0.0 -1.0],
       :position [-9.985093 0.014498353],
       :velocity [-0.013082266 0.056099948]})},
    :head
    {:angle -0.12420255,
     :ang-vel -1.0241383,
     :points
     ({:point [0 0],
       :position [-9.961657 1.9473605],
       :velocity [0.34373242 -0.23259386]})}},
   :center-of-mass [-10.0 1.1878453],
   :velocity [-6.315095E-9 -0.625],
   :ang-vel -0.1310762}}
}
```

# Action

A player responds to its perception of the world by taking actions. Usually this involves moving, using its joints. Accordingly, the response data gives the target speed for each joint to move at, or a `nil` value if a joint should relax. Speed is in radians per second, and positive is counter-clockwise. Note that a speed value of 0 means that a force should be actively exerted to maintain the joint speed at zero despite contact forces. A second parameter is the maximum torque to use in attaining the target speed. A global limit is also applied to joint motor torques, currently 200 N m.

As an example, a bipoid player could respond with
```clojure
{:joint-motors {:leg-b1 [5.0 200]   ;; [speed max-torque]
                :leg-b2 [-5.0 200]  ;; [speed max-torque]
                :leg-a2 nil}
 :raycast [0.0]                     ;; a list of angles (0 = right, Pi = left)
 :gun {:fire true
       :speed 1.0}
}
```

Alternatively, instead of giving target motor speeds, you can apply a torque directly to the joint.

```clojure
{:joint-torques {:leg-b1 100
                 :leg-b2 -100
                 :leg-a2 0}
}
```

# Implementation

How you go about implementing a player program will depend on the language you use. See:

* [[Clojure players]]
* ...


