# Welcome to the MechMania 25 Wiki!
This wiki should answer any of your questions about the mechanics of the game. If anything is unclear or skipped over, feel free to ask us about it either in person (in 1404 Siebel), through our [Piazza](https://piazza.com/illinois/fall2019/mm25), or through [Discord](https://discord.gg/XcdkEyQ). The access code for Piazza is mechmania2019.

# Game Basics
This game is played on a 12x12 board with Player 1 starting in the top left and Player 2 starting in the bottom right.  

```diff
- NOTE: all grid-based indexing is done as (x,y), with (0,0) representing the bottom-left corner.
- So, the point (11,0) is the bottom-right corner tile of the map.
```

Each player will control 3 mechs (or units) which will battle to the death! Each turn of the game there are 3 rounds which are themselves made up of a movement phase and an attack phase. Your code will specify in what order your mechs will take their actions. Each round two mechs (one from each player) will be first moving and then attacking simultaneously. You will have to plan ahead where you want to go and also where you think your enemy will go!

Read about the lore [here](https://acheng33.github.io/story.html?).

Read more about mech setups [here](https://github.com/HoelzelJon/MechMania-25-Wiki/wiki/Mech-Setups).

Read more about turn and round execution [here](https://github.com/HoelzelJon/MechMania-25-Wiki/wiki/Turn-and-Round-Execution).

# Getting Started

## Requirements
### Pre-Setup
1. First, install Java. To do this, see [this guide](https://docs.oracle.com/en/java/javase/13/install/overview-jdk-installation.html#GUID-8677A77F-231A-40F7-98B9-1FD0B48C346A) for help.
    * Advice for Windows users:
        * Make sure to set the `JAVA_HOME` variable as a SYSTEM environment variable, rather than a user environment variable.
        * Make sure to NOT have `\bin` at the end of your `JAVA_HOME` environment variable.
    * Check that the `JAVA_HOME` environment variable is set correctly.
        * For Windows, you can run `echo %JAVA_HOME%`. You should see a result similar to `C:\Program Files\Java\jdk1.8.0_171`. Note that this does NOT end with `\bin`.
        * For Mac and Linux users, you can run `echo $JAVA_HOME`. You should see a result similar to `/Library/Java/JavaVirtualMachines/jdk1.8.0_45.jdk/Contents/Home`.
        
2. Install Node. To do this, go [here](https://nodejs.org/en/download/) and download the appropriate installer for your operating system.
    * Run the installer with all the defaults.

3. Run `npm install -g mechmania`.  This gets the `mm` command line tools, which are used to run the game, test and submit bots for the tournament.

4. Run `mm download` to download the required files.

5. Check out our starter packs below! They will have more information on how to use the tools. Otherwise, use `mm help` for more information.

## Starter Packs
Once you understand the rules (at least a little bit) and have set up your system, take a look at our starter packs to help you make your bot:

[Python Starter Pack](https://github.com/HoelzelJon/mm25-Python-Starter-Pack)

[Java Starter Pack](https://github.com/HoelzelJon/mm25-Java-Starter-Pack)

[C++ Starter Pack](https://github.com/HoelzelJon/mm25-Cpp-Starter-Pack)

## Find a Bug or Have a Question?
Tell us through the [Piazza](https://piazza.com/illinois/fall2019/mm25)! The access code is `mechmania2019`.

# Submitting Code
## Playing Locally
Run `mm play [directory]`.
* You can get the log file from the game with `--logfile [filename]`
  * then view the game using `--input [filename]`

You can also do `mm play human [directory]` to play manually against your bot!

## Pushing to the competition
Make sure your code doesn't crash before pushing! Your bot will lose a match if it crashes.
* `mm push [directory]` will push your code to the competition
* `mm watch` will let you spectate games you have played with other competitors
