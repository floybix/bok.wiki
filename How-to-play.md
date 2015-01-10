To play Hatto you write a "player" program to control a creature. The player sees the state of the world, such as its own position and the position of its opponent, and responds by moving the joints in its body.

Since creatures have different limbs and joints, a program is specific to one type of creature. So the first decision is, which type of creature will your player be controlling?

You can write a player program in any language as it will be running over the network; see [[Player servers|Player servers]].

# Perception

A player perceives the world every time step as a set of (named) entities. In the simple game these are itself, its opponent and the ground. Each entity has a set of (named) components: the limbs of the creatures, or the single box that is the ground. Finally, each component is represented by one or more Point Of Interest, typically a corner or any part which may hit something.

Data are given in units of metres, kilograms and seconds (MKS). Angles are in radians where 0 is to the right, 2*Pi is left, Pi is up and -Pi is down.

As an example, when two players are using the Nin creature type:

![screenshot of Nin vs Nin](https://raw.githubusercontent.com/floybix/hatto/master/runner/resources/nin_vs_nin.png)

Player A will receive information about the state of the world in the following nested data structure (the values here do not correspond to the screenshot above). The top-level keys include `my-key` and `entities`. The value of `my-key` looks up data on the player itself in `entities`.

```
{:time 3.5333333333333306,
 :my-key :creature-a,
 :entities
 {:creature-b
  {:components
   {:limb-b
    ({:point [0.9 -0.4],
      :position [7.127184 0.014943272],
      :velocity [-2.4927692 6.91216E-11],
      :angular-velocity -1.087027E-5}
     {:point [-0.7 -0.4],
      :position [5.5359125 0.18181577],
      :velocity [-2.4927673 1.7297618E-5],
      :angular-velocity -1.087027E-5}),
    :limb-a
    ({:point [0.9 -0.4],
      :position [6.2907357 1.491396],
      :velocity [-2.493379 -1.2772561E-4],
      :angular-velocity 2.0452065E-4}
     {:point [-0.7 -0.4],
      :position [6.915345 0.018293262],
      :velocity [-2.493078 1.9921572E-8],
      :angular-velocity 2.0452065E-4}),
    :head
    ({:point [0 0],
      :position [6.2738037 0.5066228],
      :velocity [-2.4926844 -3.106834E-9],
      :angular-velocity 5.0022655})}},
  :creature-a
  {:joints
   {:limb-b-rj
    {:joint-angle 3.1225064436541956,
     :joint-speed -0.43642402,
     :motor-on? true,
     :motor-speed 0.0,
     :motor-torque 68.471085},
    :limb-a-rj
    {:joint-angle -2.893493048360554,
     :joint-speed -4.5962996,
     :motor-on? true,
     :motor-speed -5.0,
     :motor-torque -88.58554}},
   :components
   {:limb-b
    ({:point [0.9 -0.4],
      :position [-7.324896 0.01681447],
      :velocity [-2.1040366 0.18560433],
      :angular-velocity -2.6065972}
     {:point [-0.7 -0.4],
      :position [-8.063477 1.4362123],
      :velocity [1.5957617 2.1107867],
      :angular-velocity -2.6065972}),
    :limb-a
    ({:point [0.9 -0.4],
      :position [-7.580242 0.015583873],
      :velocity [1.9236991 0.069373995],
      :angular-velocity 1.5532784}
     {:point [-0.7 -0.4],
      :position [-7.917881 1.5795469],
      :velocity [-0.5055708 -0.45507318],
      :angular-velocity 1.5532784}),
    :head
    ({:point [0 0],
      :position [-7.3811975 0.98277104],
      :velocity [0.4524134 0.39242738],
      :angular-velocity -3.0430212})}},
  :arena
  {:components
   {:ground
    ({:point [-15 0],
      :position [-15.0 0.0],
      :velocity [0.0 0.0],
      :angular-velocity 0.0}
     {:point [15 0],
      :position [15.0 0.0],
      :velocity [0.0 0.0],
      :angular-velocity 0.0})}}}}
```


derived features

# In-bout state

# Example

