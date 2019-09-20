# Mech Setups

When setting up a mech, you can choose its health, speed, and attack layout.

## Overview
This is how mechs will be set up.
1. Attack pattern

![](https://github.com/HoelzelJon/MechMania-25-Wiki/blob/master/Mech%20Customization%20WIP.png)

2. Terrain creation

For any tile in the attack pattern with a nonzero attack, you can also add a "terrain creation" toggle on that tile.  If this is set, the bot will build terrain with health equal to that tile's attack, but only when the tile is empty when the attack happens. 

3. Speed


4. Health

## Point System
You have a total of 24 points per bot to allocate.  Costs for things are in the below table:

| Value | Speed Cost | Health Cost | Attack Cost |
| ----- |------------| ----------- | ----------- |
| 1 | 0 | 0 | 1 |
| 2 | 1 | 1 | 3 |
| 3 | 2 | 2 | 6 |
| 4 | 4 | 4 | 10 |
| 5 | 6 | 6 | 15 |
| 6 | 9 | 9 | 21 |
| 7 | 12 | 12 | -- |
| 8 | 16 | 16 | -- |
| 9 | 20 | 20 | -- |
| 10 | -- | -- | -- |

The cost of an attack tile is increased by 2 if it is set as a terrain-creation tile.