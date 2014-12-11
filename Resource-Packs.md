A resource pack (in terms of this game) is a .zip file containing a certain set of graphics, sounds, and music for a level. If you look at a World, for example 'Spooked', you will find two files:

1. Spooked.world
2. Spooked.zip

The .world file is level data that you should ONLY modify using the level editor. However, the resource pack is the .zip file accompanying it. From this resource pack, the game loads all the graphics, sounds, and music required to play or edit this level whenever you select the .world file in a world selection screen.

Worlds will NOT load if they do not have a resource pack in the same directory with the same name as the world.

# Basic
Most resource packs have three folders called 'graphics', 'sounds', and 'music'. Strictly speaking, these folders are not required, but it is advised to separate content in this form just to make it easier to browse if changes need to be made.

# Graphics

Below are the filenames and description of each graphics resource.

Note that some resources use a naming scheme of 'basename#' where # can be a number (any number of digits). This is normally used for graphics types (like sprites) where it would otherwise be unwieldy to keep everything in the same image. Numbering schemes always start at 0 and must have **no breaks in the numbering**.

You can look at an existing resource pack for an example to follow along.

## User Interface
* **bonusNumbers.png:** A 160x30 image, with digits 0-9. Each digit is 16x30. These numbers are rendered as the 'countdown' once the last red key is grabbed.
* **scoreNumbers.png:** Same dimensions as _bonusNumbers.png_, but this is for the score in the upper left of the screen. 
* **uibanner.png:** A 640x80 image that is to be displayed at the top of the game to indicate score, countdown, energy, current powerup, number of lives, and current level. The only real reason to modify this is to change the current level image. The locations where the game will draw score, energy, and other information is hardcoded.
* **energy.png:** An 8x11 image that is the energy bar drawn at the top of the screen. This bar is divided into 3 sections by the game: the first 2 columns is drawn at the far left of the energy bar in the UI, the last 2 at the far right, and the middle 4 are repeated until the end of the bar.

## Gameplay
* **solids.png:** An image of any dimensions that are a multiple of 20 (both width and height). Each 20x20 cell contains one tile. Tiles of this type are considered solids in game terms, meaning bonzo can not jump, walk, or fall through them in any way.
* **thrus.png:** Same dimension restrictions as _solids.png_. Each 20x20 cell contains one thru tile. Tiles of this type allow bonzo to walk through, as well as jump through, but he can still stand on them.
* **scenes.png:** Same dimension restrictions as _solids.png_. Each 20x20 cell contains one scene tile. Tiles of this type can not be interacted with in any way and serve only as decoration.
* **goodies.png:** A 300x40 image containing all the collectables in the game, divided into 20x20 cells. The first row is the first frame of animation for the goodie. The second row is the second frame. In most cases, goodies tend not to be animated so the two rows are identical.
* **hazards.png:** An image with a height of 40 pixels by any width that is a multiple of 20. Each 20x20 cell on the first row is the first frame of animation of the hazard, and the next row is the second frame. Hazards do tend to animate.
* **conveyers.png:** An image with a width of 100 and any height that is a multiple of 40. Conveyer belt tiles are 20x20. Each row is one type and direction of tile. Each type consists of five frames of animation. The first five in first row represent the clockwise rotating conveyer, and the next five in the next row represent the same conveyer moving anti-clockwise. There can be as many types of conveyers (rows) as needed, although most levels use only 2 as the original only allowed for 2.
* **collapsing.png:** Same dimension restrictions as _conveyers.png_. Each row consists of 10 frames of animation for one type of collapsible tile. There can be as many types of collapsibles (rows) as needed. Note that the last frame of animation (the last column) is what shows when the collapsible has completely been destroyed. This is normally completely blank to show it 'fell away', but may contain any suitable graphic demonstrating that the platform will no longer support Bonzo.
* **background#.png:** A 640x400 image. There may be up to 256 different backgrounds for one world. Unlike the original game, a background covers the entire size of a level screen, so there is freedom with these graphics to incorporate scenery into a level in ways not possible or otherwise difficult with standard scenery tiles.
* **pattern#.png:** Any image size less than 640 width by 400 height. There may be up to 256 different patterns for one world. A pattern starts at the top-left of the screen, and then is basically patterned out, filling the screen. This makes it easy to make backgrounds where the precision offered by a full background is not warranted. This is the background style the original game used (specifically, it used 64x64 size patterns)
* **sprite#.png** An image that is _either_ 320x40 _or_ 320x80. Each cell is 40x40 and contains one frame of animation for the sprite. If the sprite-sheet has two rows, then the top row is the sprite when moving right, and the bottom row is the sprite moving left. There may be up to 256 sprites per world. A sprite with two animations _only counts as one sprite_.
* **splash.png** A 640x480 image that will appear for the first four seconds a world opens before gameplay begins. This was originally the loading screen but given load times would be too fast to appreciate artwork of said splash screen, it is now merely a formality and decoration (however it is required)
* **explosion.png** A 160x20 image, each 20x20 cell being one frame of an explosion animation. Explosions occur whenever Bonzo touches a hazard that itself explodes. This is generally not too important to modify and can easily be taken whole-cloth from the default resource pack.
* **yums.png** A 320x20 image, each 20x20 cell being one frame of the 'yum' animation. This occurs whenever Bonzo grabs any goodie. Like explosions, it is generally not important to modify this from the default.

# Sounds

All sounds are in .ogg format. *Please Note that due to an unknown issue with the current ogg decoder, files less than around 7K do NOT load*.

* **applause.ogg:** _Currently unused_ Intended for when finishing a level with a high score.
* **bee.ogg:** Plays when bonzo loses health from a sprite. In almost all cases, health draining sprites are bees to distinguish them for the actual killer enemies.
* **bonzoBombDeath.ogg:** Plays when bonzo is killed by a bomb.
* **bonzoElectricDeath.ogg:** Plays when bonzo touches a hazard that uses the 'Electric' death type.
* **bonzoHurt.ogg:** Plays when bonzo takes damage from a fall. This does NOT include losing health to sprites and does not overlap with _bee.ogg_.
* **bonzoStandardDeath.ogg:** Plays when bonzo is killed by a sprite, or if a hazard is indicated to use standard death animation.
* **energyRestore.ogg:** Plays when bonzo grabs an energy restore powerup.
* **explosion.ogg:** Plays when bonzo causes an explosion by walking into an exploding hazard wearing the shield.
* **extraLife.ogg:** _Will be removed_
* **lastBlueKey.ogg:** Plays when bonzo has grabbed the last blue key, indicating the bonus door is open.
* **lastRedKey.ogg:** Plays when bonzo has grabbed the last red key, indicating the exit door is open.
* **levelFinishedScreen.ogg:** Plays during the score tally when a level is properly beaten. Currently, however, an unmodifiable original version called 'scoreTally.ogg' in the .jar plays instead of this.
* **powerupExtraLife.ogg:** Plays when bonzo grabs an extra life powerup.
* **powerupFade.ogg:** Plays when bonzo's powerup starts fading, to alert the player that the powerup will cease functioning soon. Only applies to shield, wing, and multiplier powerups.
* **powerupShield.ogg:** Plays when bonzo grabs the shield powerup.
* **powerupWing.ogg:** Plays when bonzo grabs the wing powerup.
* **tick.ogg:** Plays once each time the bonus timer ticks down after all red keys have been collected, and stops playing when the level ends or the timer reaches zero.
* **yes.ogg:** _Currently unused_ Intended for when the dialog 'Enter Name' for a high score is shown.
* **yum.ogg:** Plays when a generic goodie or key is collected. Generic goodies are typically fruits.

# Music

There is only one file, **music.ogg**. It will play in repeat until the level ends.