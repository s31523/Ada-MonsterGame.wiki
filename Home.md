# Welcome
This Wiki will contain information about the origins of the game, current thoughts
on the game, and future versions/capabilities of the game.

In addition, the Wiki will describe developer setup needs and other helpful
hints to allow anyone looking to contribute or build the code / design to work.

# Setup
The homepage [readme](https://github.com/s31523/Ada-MonsterGame) provides setup details.

# Background
This game was built to explore the Object-Oriented (OO) programming and design paradigm within the Ada2015 language. The idea behind the project
came from a Masters class at Renssalaer Polytechnic Institute (RPI) on OO programming where the class built upon all previous classes work using a
game that involved a player that had to escape and fight monsters. In addition, the game Zork was an inspiration.

The original game design was done to learn the OO techniques and has been used to help teach OO design and techniques in Ada. The original game was built to cover several elements of OO programming and make a very, very basic game play around a text-based game board that uses the console to get player moves and execute them on a turn-based game.


# Miscellaneous Items
Game was developed on Windows. It should work on Linux, with maybe the exception of the ANSI codes to move the screen cursor around.
Note: On Windows, ANSI code MAY not work out-of-the-box. You may need to enable them in the command prompt terminal via a registry setting:
```
[HKEY_CURRENT_USER\Console]
"VirtualTerminalLevel"=dword:00000001

```

