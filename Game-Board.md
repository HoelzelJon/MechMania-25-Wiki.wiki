# Game Board
The game is played on a 12x12 board indexed as (x, y) where (0, 0) is the bottom left. The map is the same for each game.

In the below representation of that map, "A1", "A2", and "A3" represent the starting positions of Player 1's mechs (with IDs 1, 2, and 3 respectively). "B4", "B5", and "B6" represent the starting positions of Player 2's mechs (with IDs 4, 5, and 6 respectively). Numbers represent terrain objects with that respective health value. Empty cells are blank tiles.

![MM25 Game Board](https://media.discordapp.net/attachments/495686480552001538/624839539965558794/unknown.png?width=622&height=592)

You may notice that initially the two players' mechs are isolated from one another by a line of walls. Make sure you factor this into your strategy!

Also, keep in mind that the board will begin to shrink as the game goes on to encourage mechs to fight. On turns 15, 20, 24, 27, 29, and 30 extremely high health terrain is created on the border of the board, causing collisions which instantly kill any mechs unfortunate enough to be hiding out there.