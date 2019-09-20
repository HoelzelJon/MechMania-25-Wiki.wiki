# Turn Execution

Each turn is made up of 3 rounds, each of which have a movement phase and an attack phase. Each player has control over which of their mechs act each round, and how the mech moves and attacks in that round. In a player's decision, the priority indicates which round a mech should act in (priorities should be between 1 and 3, with 1 being the first round of the turn). One player cannot have more than one of their mechs act in the same round. If any of a player's bots have been destroyed, there will still be 3 rounds, but not all of them will have one of that player's mechs doing things.

Within a round, the following things happen:
1. Movement

A mech takes a list of steps in the movement phase of the round. The length of this list of steps must equal the mech's speed. Each element of this list can be any of (UP, DOWN, LEFT, RIGHT, STAY), where STAY indicates that the mech should not move for that step.

A unit can 

2. Attacks