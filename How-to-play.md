To play Hatto you write a "player" program to control a creature. The player sees the state of the world, such as its own position and the position of its opponent, and responds by moving the joints in its body.

Since creatures have different limbs and joints, a program is specific to one type of creature. So the first decision is, which type of creature will your player be controlling?

You can write a player program in any language as it will be running over the network; see [[Player servers|Player servers]].

# Perception

A player perceives the world every time step as a set of (named) entities, including itself. In the simple game these are the opponent and the ground. Each entity in turn is composed of a set of (named) objects: the limbs of the opponent, and the single ground piece.

entities

points of interest

joints

data structure

derived features

# In-bout state

# Example

