In Hatto you write a "player" program to control a creature. The player sees the state of the world, such as its own position and the position of its opponent, and responds with actions like moving the joints in its body.

Since creatures have different limbs and joints, a program is specific to one type of creature. So the first decision is, which type of [[creature|Creatures]] will your player be controlling?

You can write a player program in any language as it will be running over the network; see [[Player servers|Player servers]].

# Perception

In Hatto, we work with high-level sensory input, ignoring the tasks of object segmentation and visual tracking. A player perceives the world every time step as a set of (named) entities. In the simple game these are itself, its opponent and the ground. Each entity has a set of (named) components: the limbs of the creatures, or the single box that is the ground. Each component is represented by one or more Point Of Interest, typically the edges. Finally, entities may also have a set of (named) joints, and an angular velocity. In summary:

* **entities** consist of named components, named joints and entity properties (angular velocity);
* **components** consist of points-of-interest and component properties (angle);
* **points-of-interest** have position and velocity.
* **joints** have joint speed, joint angle, motor speed and motor torque.

Data are given in units of metres, kilograms and seconds (MKS). Angles are in radians where 0 is to the right, pi is left, pi/2 is up and -pi/2 is down. Angular velocity (and joint speed of revolute joints) is in radians per second.

## Example

Take a scene where two players are both using the `legsoid` creature type:

![legsoid diagram showing body components, points of interest and joints.](https://raw.githubusercontent.com/floybix/hatto/master/runner/resources/legsoid.png)

Player A will receive information about the state of the world in the following nested data structure (the values here do not correspond to the image above). The top-level keys include `my-key` and `entities`. The value of `my-key` looks up data on the player itself in `entities`.

```
{:time 2.5666666666666673,
 :my-key :creature-a,
 :entities
 {:creature-b
  {:components
   {:limb-a2
    {:angle -0.5570175012005407,
     :points
     ({:point [1.0 0.0],
       :position [10.270387 0.05634874],
       :velocity [-0.42708933 0.13617718]})},
    :limb-a1
    {:angle -1.1846138318274342,
     :points
     ({:point [1.0 0.0],
       :position [9.421559 0.5850101],
       :velocity [1.1306016 4.7750745]})},
    :limb-b1
    {:angle -0.41479293,
     :points
     ({:point [1.0 0.0],
       :position [9.960137 1.111513],
       :velocity [-4.4889407 3.5752382]})},
    :limb-b2
    {:angle -1.1242425,
     :points
     ({:point [1.0 0.0],
       :position [10.389449 0.20941573],
       :velocity [-8.28328 1.4985988]})},
    :head
    {:angle 0.0,
     :points
     ({:point [0 0],
       :position [9.045213 1.5133812],
       :velocity [-4.495156 3.4216406]})}},
   :joints
   {:limb-a2-rj
    {:joint-angle 0.6275958537897353,
     :joint-speed -10.139971,
     :motor-speed -8.0,
     :motor-torque -45.819378},
    :limb-a1-rj
    {:joint-angle -1.1846138318274342,
     :joint-speed 5.512737,
     :motor-speed 5.0,
     :motor-torque -56.905926},
    :limb-b1-rj
    {:joint-angle -0.41479293,
     :joint-speed 0.12366268,
     :motor-speed 0.0,
     :motor-torque 10.501009},
    :limb-b2-rj
    {:joint-angle -0.70944965,
     :joint-speed -4.459429,
     :motor-speed nil,
     :motor-torque 0.0}},
   :angular-velocity -0.41965486638228033},
  :creature-a
  {:components
   {:limb-a2
    {:angle 3.129914236052919,
     :points
     ({:point [1.0 0.0],
       :position [-8.537948 0.07630302],
       :velocity [0.051252976 0.8159118]})},
    :limb-a1
    {:angle -0.5911255359807726,
     :points
     ({:point [1.0 0.0],
       :position [-7.5375705 0.056422234],
       :velocity [-0.0035108328 -0.038159728]})},
    :limb-b1
    {:angle 1.244840447102682,
     :points
     ({:point [1.0 0.0],
       :position [-7.995316 1.6040775],
       :velocity [2.937356 1.3068984]})},
    :limb-b2
    {:angle -0.03671959,
     :points
     ({:point [1.0 0.0],
       :position [-6.99627 1.56941],
       :velocity [2.7540383 2.1891658]})},
    :head
    {:angle 0.0,
     :points
     ({:point [0 0],
       :position [-8.315682 0.65649927],
       :velocity [1.1223488 1.832921]})}},
   :joints
   {:limb-a2-rj
    {:joint-angle -2.562145535145895,
     :joint-speed 1.025433,
     :motor-speed 5.0,
     :motor-torque 38.425022},
    :limb-a1-rj
    {:joint-angle -0.5911255359807726,
     :joint-speed -1.8413454,
     :motor-speed -10.0,
     :motor-torque -100.00001},
    :limb-b1-rj
    {:joint-angle 1.244840447102682,
     :joint-speed -1.8670558,
     :motor-speed -2.0,
     :motor-torque 28.628557},
    :limb-b2-rj
    {:joint-angle -1.28156024614443,
     :joint-speed 2.5728807,
     :motor-speed 2.0,
     :motor-torque 15.000366}},
   :angular-velocity -0.4817072107039747},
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


