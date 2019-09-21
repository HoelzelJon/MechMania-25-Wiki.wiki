# Turn Execution
The following is a description of how the game engine executes a turn.

1. First, some terminology. As stated in the Game Basics section of the main wiki, each time your bots send data to the game engine, a _turn_ is taken. Every turn there are 3 _rounds_. In each round, one mech from each competitor first moves in the _move phase_ and then attacks during the _attack phase_. The move phase operates in _steps_, moving each mech one position at a time.

2. The priorities which your bot specifies in its decision each turn are used to decide which of your mechs activate in which of the 3 rounds. Priorities should be between 1 and 3, with 1 being the first round of the turn. Priorities must be unique -- one player cannot have two mechs participating in the same round. If any of a player's bots have been destroyed, there will still be 3 rounds, but not all of them will have one of that player's mechs doing things.

3. A mech has a list of steps in the movement phase of the round. The length of this list of steps must equal the mech's speed. Each element of this list can be any of (UP, DOWN, LEFT, RIGHT, STAY), where STAY indicates that the mech should not move for that step.

4. The board will begin to shrink as the game goes on to encourage mechs to fight. On turns 15, 20, 24, 27, 29, and 30 extremely high health terrain is created on the border of the board, causing collisions which instantly kill any mechs unfortunate enough to be hiding out there.

# Round Execution
During each movement step and in the attack phase the mechs act simultaneously. This can cause some interesting interactions for collisions and attacking which are described below:

## Collisions
1. In the event of any collision (with the exception of the board-shrinking-insta-gib mentioned above), all involved mechs and terrain take 1 damage.

2. During a movement step of the move phase, if two mechs attempt to move onto the same position, they both take collision damage and are repelled, leaving the sought-after position empty. 

3. If, instead, one mech attempts to move onto a position where another mech is standing still (either because of a STAY movement step or because of mismatched priorities), both mechs take collision damage but only the moving one is repelled back to its original location.

4. Mechs also are repelled by and take collision damage from attempting to move onto a position that is off the board or where a wall is present.

5. Collisions can ripple as mechs are repelled back to where they were if another mech had attempted to move there. These new collisions are processed according to the rules above until there are no more collisions detected.

6. If a mech is involved in a collision, it stops moving for the rest of the current movement phase. It will still attack during the attack phase if the bot decision commanded it to.

## Attack Rules
1. Remember, friendly fire happens in this game!

2. If two mechs attack the same position, both deal damage there.

3. If a mech uses a terrain creation attack at a location, terrain is only created there if no mech or terrain is already present at that location.

For more information about attack patterns and attack directions, see the [Mech Setups page](https://github.com/HoelzelJon/MechMania-25-Wiki/wiki/Mech-Setups).