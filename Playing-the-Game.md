To those unfamiliar with Monkey Shines, it is a basic platformer, focused on exploration and finding all the keys required to exit a world (also, not dying). Worlds are more similar to Castlevania or Metroid than things like Mario: The world is composed of many 'screens', and moving between screens moves between sections of the world. Your character, Bonzo, depending on the design of a level may be travelling and backtracking quite a lot through these sections. The game requires a good sense of direction and some strategy in how you choose to go through a level, as there are many possible paths you can take, and which order they are done in can affect how quickly you can get through the level, or how much score you can accumulate before completing it.

The game is not forgiving: the most common foes will kill Bonzo on contact. Few (almost exclusively bees) will just harm his health. There is no way to actually take out an enemy. Avoiding them is the only option.

Collecting all the red keys in a level opens the exit door somewhere; it's up to you to find it. The current version of the game will just end and go back to main menu when the exit door is found. Eventually this will go to a score screen.

Collecting all the blue keys in a level opens up a bonus door. Once again, you are required to find it yourself. Entering a bonus door goes to a mostly harmless area with lots of fruit.

This is not meant to be a comprehensive guide. Whilst the final product is known (since this is a port) the port itself is not done, and since things may change rapidly for still a good while this guide mostly focuses on the basics.

_Tip: It may help to press the 'Help' button on the main menu. It currently uses the help screen from the original game but is still accurate for this port and can describe gameplay things pretty quickly._

# Finding a level to play

All the original levels from the classic game have been ported as of version 0.3.1, although only Spooked and In The Swing have been proven to be beatable (if you beat one of the others let me know!). Access them from the World Selection screen in the game (click the 'Play' button on the main menu)

1. **Spooked (_Monkey Shines/src/resources/worlds/Spooked_)**: This is the first level of the original game. It has a haunted theme and is one of the easier levels of the game. It has roughly been playtested and is beatable. Note that there are 6 extra-life goodies right at the start. This is because the game is still in play-testing phase. They will be removed from the final game (or you can remove them yourself using the level editor) eventually.

2. **In The Swing(_Monkey Shines/src/resources/worlds/In The Swing_)**: This was the last level of the original game, although it's probably second in terms of difficulty. It has also been playtested to be beatable.

3. **Spaced Out**: A space themed level taking place on the Moon most likely. Probably one of the most challenging levels in the game.

4. **About The House**: A house level with a moderate difficulty all around, and a majour difficulty spike in a few areas.

5. **In The Drink**: A water themed level (no water physics!) with a similar difficulty as About The House, but a smaller world.

6. **Debug World (_extra/debug_worlds/DebugWorld_)**: This is a testing ground for certain game mechanics, and has evolved and been evolving as the first level made with ongoing development. It is mainly intended for playtesting and does not offer a challenge. This is what would be considered an 'addon world' since it isn't part of the 5 main worlds eventually slated for the game, so must be accessed by clicking 'Other' on the World Selection screen and selecting the .world file manually.

# Playing a level

When loading up the game, you will get a main menu. All buttons are functional except the high scores (for now). Click 'Play Game' button (the one with Bonzo holding a baseball bat) to go to the World Selection screen.

# Ending a level

A level ends when you either get to the exit door, lose your lives, or press the 'escape' key. 

# Making a level to play

The provided level editor can be used to create worlds. At this moment in time, it IS _critical_ feature complete. This means that, barring unforeseen bugs, you should be able to make every world from the original game if you so had time. There are a few exploited glitches in a few custom worlds for Monkey Shines (such as hazards that don't kill Bonzo, like the rain in Cory's Storm Keep) that aren't available yet in the engine, but the main, core mechanics do exist to make complete worlds.

There are a few clunky mechanics to the world editor one should be aware of:

1. Defining Hazards: The current interface is very bad. It works, but could be made a lot cleaner and better. You must hit apply changes before selecting another hazard or the settings won't save.

There are other rough edges as well, but the above one is the main one to watch out for.

# Work in Progress

As far as I (Erika Redmark) am concerned, this game is in Alpha. There are a few more tweaks that need to still be made to things like damage amounts, speed, etc... to make it play like the original. There are probably yet-undiscovered bugs. And of course there is a lot more work to do in the main menu system to make this game feel like a real game. Please give any (constructive) feedback to maniacmonkeyinspace@gmail.com

# Original Game Fun Glitch (Windows)

There is a glitch in the **original** windows version of this game, at least on Windows 7 64 bit running under Windows 95 compatibility mode. Any input, even when no focus in on the game, is sent to the game. It is possible to open this newer port of the game at the same time as the original, set window focus to the port, load up in both games two identical levels, and play the port. Input is also sent to the original, causing both to play at once. One will discover they do go out of sync. This port runs at a slightly different speed and uses a custom black-box reverse engineered version of the engine, so it may never play completely parallel. It is nevertheless a pretty neat trick though to see some of the differences in the two engines.

# More information

In the 'nostalgia' folder is a .pdf form of the original level editor documentation from Philip Roy. Whilst most of the information is not applicable to the port (resource packs and the .world file take the place of ResEdit information) it is an interesting and good read to get acquainted with some of the game concepts.