To play Hatto you write a "player" program to control a creature. The player sees the state of the world, such as its own position and the position of its opponent, and responds by moving the joints in its body.

Since creatures have different limbs and joints, a program is specific to one type of creature. So the first decision is, which type of creature will your player be controlling?

You can write a player program in any language as it will be running over the network; see [[Player servers|Player servers]].

# Perception

A player perceives the world every time step as a set of (named) entities. In the simple game these are itself, its opponent and the ground. Each entity has a set of (named) components: the limbs of the creatures, or the single box that is the ground. Each component is represented by one or more Point Of Interest, typically the corners or any part which might hit something. Finally, entities may also have a set of (named) joints, and an angular velocity. In summary:

* **entities** consist of named components, named joints and entity properties (angular velocity);
* **components** consist of points-of-interest and component properties (angle);
* **points-of-interest** have position and velocity.
* **joints** have joint speed, joint angle, motor speed and motor torque.

Data are given in units of metres, kilograms and seconds (MKS). Angles are in radians where 0 is to the right, pi is left, pi/2 is up and -pi/2 is down. Angular velocity (and joint speed of revolute joints) is in radians per second.

## Example

Take a scene where two players are using the Nin creature type:

![screenshot of Nin vs Nin](https://raw.githubusercontent.com/floybix/hatto/master/runner/resources/nin_vs_nin.png)

Player A will receive information about the state of the world in the following nested data structure (the values here do not correspond to the screenshot above). The top-level keys include `my-key` and `entities`. The value of `my-key` looks up data on the player itself in `entities`.

```
{:time 3.299999999999998,
 :my-key :creature-a,
 :entities
 {:creature-b
  {:components
   {:limb-b
    {:angle -0.10460857,
     :points
     ({:point [0.9 -0.4],
       :position [7.708381 0.0148358345],
       :velocity [-2.4883113 5.802576E-10]}
      {:point [-0.7 -0.4],
       :position [6.1171284 0.18188363],
       :velocity [-2.4883163 -4.589374E-5]})},
    :limb-a
    {:angle 1.9718473593341272,
     :points
     ({:point [0.9 -0.4],
       :position [6.8720016 1.4913499],
       :velocity [-2.4866931 3.3341703E-4]}
      {:point [-0.7 -0.4],
       :position [7.4966106 0.018315911],
       :velocity [-2.4874794 -1.1525117E-8]})},
    :head
    {:angle -2.0479027112219654,
     :points
     ({:point [0 0],
       :position [6.8550835 0.50661844],
       :velocity [-2.4885375 1.702574E-8]})}},
   :joints
   {:limb-b-rj
    {:joint-angle -1.9432941754553639,
     :joint-speed 4.993953,
     :motor-speed 0.0,
     :motor-torque 0.0},
    :limb-a-rj
    {:joint-angle 2.2634347597863353,
     :joint-speed 4.994516,
     :motor-speed 5.0,
     :motor-torque 2.2632105}},
   :angular-velocity 2.058352731646092},
  :creature-a
  {:components
   {:limb-b
    {:angle -0.7171003182781774,
     :points
     ({:point [0.9 -0.4],
       :position [-7.068638 0.025467932],
       :velocity [-0.002971992 0.4134117]}
      {:point [-0.7 -0.4],
       :position [-8.274589 1.0769606],
       :velocity [0.23549062 0.68690306]})},
    :limb-a
    {:angle -1.6782787481891077,
     :points
     ({:point [0.9 -0.4],
       :position [-7.945968 0.020349741],
       :velocity [0.0052685738 0.33338633]}
      {:point [-0.7 -0.4],
       :position [-7.7743354 1.6111206],
       :velocity [0.7771057 0.25011063]})},
    :head
    {:angle 2.8781524975989186,
     :points
     ({:point [0 0],
       :position [-7.4572763 0.87190104],
       :velocity [0.47034818 -0.11296391]})}},
   :joints
   {:limb-b-rj
    {:joint-angle -2.6879325,
     :joint-speed -2.751929,
     :motor-speed 0.0,
     :motor-torque 33.26565},
    :limb-a-rj
    {:joint-angle -1.7267545382287182,
     :joint-speed -2.4935172,
     :motor-speed -5.0,
     :motor-torque -33.453617}},
   :angular-velocity -1.437067808100192},
  :arena
  {:components
   {:ground
    {:angle 0.0,
     :points
     ({:point [-15 0], :position [-15.0 0.0], :velocity [0.0 0.0]}
      {:point [15 0], :position [15.0 0.0], :velocity [0.0 0.0]})}},
   :joints {},
   :angular-velocity 0.0}}}
```

# Higher-level features

Using the low-level perception data, we can define some more useful, higher level features. Some typical derived measures at a point, where `eye` is my head point:

``` clojure
(defn point-features
  [point eye]
  (let [{pos :position, vel :velocity} point
        {eye-pos :position, eye-vel :velocity} eye
        rel-pos (v-sub pos eye-pos)
        rel-vel (v-sub vel eye-vel)]
    (assoc point
      :relative-position rel-pos
      :angle-from-me (v-angle rel-pos)
      :distance (v-dist pos eye-pos)
      :relative-velocity rel-vel
      :velocity-angle-to-me (v-angle (v-scale (v-sub rel-vel rel-pos) -1)))))
```

# Action

A player responds to its perception of the world by moving, using its joints. Accordingly, the response data gives the target speed for each joint to move at, or a `nil` value if a joint should relax. Note that a value of 0 means that force should be actively exerted to maintain the joint speed at zero despite contact forces.

Joints have a maximum motor torque, currently 1000 N m.

In the example above the player could respond with
```
{:limb-a-rj 5.0
 :limb-b-rj nil}
```

# Implementation

How you go about implementing a player program will depend on the language you use. See:

* [[Clojure players]]
* ...


