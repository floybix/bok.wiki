All these games have a default time limit of 60 seconds.

In the screenshots below, all entities are labelled and their points-of-interest are marked with white dots.

## sumo

The aim is to push your opponent off the edge. If a player's head falls below a certain level it is out of the game. Last player remaining is the winner.

Example: game-id `sumo`. A simple flat stage 30m wide.

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/sumo.png)

## altitude

The aim is to be at a higher (head) position than your opponent when the time limit is reached.

Example: game-id `altitude-one`. This arena has large and small blocks, two platforms, a central swing (on rope joints) and a stalactite with hand-holds.

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/altitude-one.png)

## energy race

The aim is to have more energy than opponent when the time limit is reached. Touch the scattered food particles with head to eat them and gain energy. Moving joints uses energy.

Example: game-id `energy-race-one`. This arena is a x^4 curve with a sine wave mixed in for foot-holds. Also two high platforms.

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/energy-race-one.png)

## hunt

The aim is to fire a bullet hitting your opponent. Each player has a gun attached to their head. It does not collide with things, but it has some angle at which it is pointed. There are special actions to
rotate the gun and to fire the gun. Guns can be rotated at a maximum of 1.0 radians per second, so it can take several time steps to aim it. After firing, a gun can not be fired again for 2.0 seconds (reload time). Currently there is effectively no limit to ammo.

Example: game-id `hunt-one`:

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/hunt-one.png)


## vortex

The aim is to push your opponent into (touching) the vortex object. There is a small suction force towards the vortex. 

Example: game-id `vortex-maze`. Zero gravity! Has enclosing walls around, and four internal barriers.

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/vortex-maze.png)
