Games are of different types which define the players' goal: `sumo`, `altitude`, `energy-race`, `hunt` and `vortex`. They are described below. All these games have a default time limit of 60 seconds (perhaps this could be longer for the last 3).

Although typically these games would be played by 2 players, technically they can support more, and the last surviving player is the winner.

In the screenshots, all entities are labelled and their points-of-interest are marked with white dots.

## sumo

The aim is to push your opponent off the edge. If a player's head falls below a certain level it is out of the game.

Example: game-id `sumo`. A simple flat stage 30m wide.

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/sumo.png)

## altitude

The winner is the player with the highest (head) position when the time limit is reached.

Example: game-id `mayan-altitude`. This is a stepped pyramid with one movable block at the summit.

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/mayan-altitude.png)

Another example: game-id `climbly-altitude`. This arena has large and small blocks, two platforms, a central swing (on rope joints) and a stalactite with hand-holds.

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/climbly-altitude.png)

## energy race

The winner is the player with most energy when the time limit is reached. Players can touch the scattered food particles with their head to eat them and gain energy. Moving joints uses energy.

Example: game-id `energy-race-one`. This arena is a x^4 curve with a sine wave mixed in for foot-holds. Also two high platforms.

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/energy-race-one.png)

## hunt

Winner is the last surviving player. Players are out of the game if hit by bullets. Each player has a gun attached to their head. It does not collide with things, but it has some angle at which it is pointed. There are special actions to rotate the gun and to fire the gun. Guns can be rotated at a maximum of 1.0 radians per second, so aiming can take several time steps. After firing (and at the start of the game), a gun can not be fired again for 2.0 seconds. Currently there is effectively no limit to ammo.

Example: game-id `hunt-one`:

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/hunt-one.png)


## vortex

The aim is to push your opponent into (touching) the vortex object. There is a small suction force towards the vortex. 

Example: game-id `vortex-maze`. Zero gravity! Has enclosing walls around, and four internal barriers.

![game screenshot](https://raw.githubusercontent.com/floybix/bok/master/runner/resources/vortex-maze.png)
