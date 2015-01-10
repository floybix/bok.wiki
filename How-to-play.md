To play Hatto you write a "player" program to control a creature. The player sees the state of the world, such as its own position and the position of its opponent, and responds by moving the joints in its body.

Since creatures have different limbs and joints, a program is specific to one type of creature. So the first decision is, which type of creature will your player be controlling?

You can write a player program in any language as it will be running over the network; see [[Player servers|Player servers]].

# Perception

A player perceives the world every time step as a set of (named) entities, including itself. In the simple game these are the opponent and the ground. Each entity is composed of a set of (named) objects: the limbs of the opponent, and the single box that is the ground. Finally, each object is represented by one or more Point Of Interest, typically a corner or any part which may hit something.

As an example, when the two players are using the Nin creature type:


Each player will receive information about the state of the world in the following nested data structure: (the values here do not correspond to the screenshot above)

* `:time 1.1`
* `:myself`
  * `:limbs`
    * `:limb-b`
      * <pre>{:point [0.9 -0.4],
        :position [-10.156548 2.6907496],
        :velocity [-1.3537929 -10.660763],
        :angular-velocity -1.6435156}</pre>
      * <pre>{:point [-0.7 -0.4],
        :position [-10.414651 4.2697897],
        :velocity [1.241384 -10.236566],
        :angular-velocity -1.6435156}</pre>
    * `:limb-a`
      * <pre>{:point [0.9 -0.4],
        :position [-10.700584 4.227344],
        :velocity [-1.7395151 -13.659187],
        :angular-velocity 3.3564873}
      * <pre>{:point [-0.7 -0.4],
        :position [-9.137594 3.885062],
        :velocity [-0.5906497 -8.413031],
        :angular-velocity 3.3564873}</pre>
    * `:head`
      * <pre>{:point [0 0],
        :position [-9.906968 3.6440675],
        :velocity [0.22556782 -11.062282],
        :angular-velocity -1.6435131}</pre>
  * `:joints`
    * `:limb-b-rj`
      * <pre>{:joint-speed 2.503395E-6,
        :motor-on? true,
        :motor-speed 0.0,
        :motor-torque 0.2015625},
    * `:limb-a-rj`
      * <pre>{:joint-speed -5.0000005,
        :motor-on? true,
        :motor-speed -5.0,
        :motor-torque -0.14866784}</pre>
* `creature-b`
  * `:limb-b`
    * <pre>{:point [0.9 -0.4],
    :position [10.951589 3.2580886],
    :velocity [0.0017499812 -11.05848],
    :angular-velocity 0.08804431}</pre>
    * <pre>{:point [-0.7 -0.4],
    :position [9.3534975 3.3361776],
    :velocity [-0.005125312 -11.199183],
    :angular-velocity 0.08804431}</pre>
  * `:limb-a`
    * <pre>{:point [0.9 -0.4],
      :position [9.182629 3.27821],
      :velocity [-1.1870475 -8.79267],
      :angular-velocity -2.6221018}</pre>
    * <pre>{:point [-0.7 -0.4],
      :position [10.223361 4.4934964],
      :velocity [1.9995575 -11.521577],
      :angular-velocity -2.6221018}</pre>
 * `:head`
   * <pre>{:point [0 0],
     :position [10.071864 3.7016306],
     :velocity [-0.037309434 -11.1358595],
     :angular-velocity 2.3778985}</pre>
* `:arena`
  * `:ground`
    * <pre>{:point [-15 0],
      :position [-15.0 0.0],
      :velocity [0.0 0.0],
      :angular-velocity 0.0}</pre>
    * <pre>{:point [15 0],
      :position [15.0 0.0],
      :velocity [0.0 0.0],
      :angular-velocity 0.0}</pre>



entities

points of interest

joints

data structure

derived features

# In-bout state

# Example

