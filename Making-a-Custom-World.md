The game is provided with a Level Editor. It's not particularly obvious yet how to start it (the downloaded .jar must be run from the command line specifying the Editor program; double clicking launches the normal game). For example:

`java -cp "Monkey Shines_v#.#.#.jar" org.erikaredmark.monkeyshines.editor.LevelEditor`

However, the level editor is only one part of making a world. Granted, it's quite important, but as the original game level editor documentation stated as well, the editor is like the canvas you draw your world to... but you still need a palette. What are the graphics going to be? Will custom sounds be used? Custom Music?

# The 'Palette': Getting your graphics and sounds together
This section details the _Resource Pack_. A resource pack is basically just a .zip file. Contained within are specifically named files of graphics (.png types with RGB color tables and alpha transparency) and .ogg files for sounds and music. It is suggested that you take an existing resource pack and modify it for two reasons:

1. It would be bloody annoying to re-create every single file required (there are a lot) and have to keep looking up the names of the files to make sure you are designing it properly.
2. A LOT of graphics and sounds are re-used from world to world. You are unlikely to change what an explosion looks like (but feel free to) and most sounds are probably going to be re-used as is. Modifying an existing pack ensures that you already have a valid pack, making it easier to modify exactly what you want to and no more.

## The Default Resource Pack
It is **highly suggested** that you look at [[Resource Packs]] for a breakdown of what the resource pack is, what it contains, and the properties of each graphic. The default resource pack is basically a resource pack provided by the level editor that is a subset of the 'Spooked' level with some changes such as placeholder graphics where one should replace with their own. 

## Designing Graphics
This is the part that the Level Editor can **can not** help you with. Designing graphics is tough, whether pixel art or 3D models animated and rendered to a 2D sequence of images. If you want to make your own graphics instead of re-using existing ones, here are some ideas:

* GIMP: This is an open source graphics editor similar to Photoshop. It is intended for 2D design. This is useful for tiles and hazards, where the 20x20 pixels don't afford too much detail.

* Blender: This is an open source 3D modeling and animation program. Whilst it is possible to design Sprites by hand in a 2D program, the multiple frames of animation required can be tedious to do properly. From my understanding, most if not all of the Sprites in the original game were designed in a 3D program (not Blender, it wasn't available back then) and animated, then 8 frames of animation were rendered from the program, and then put together in a sprite sheet (you can use GIMP for that). If you go this route, remember 3D has a much steeper learning curve than 2D. Additionally, the final sprite sheets will be .pngs with an alpha transparency... so the renderer should provide rasterised images with Alpha transparency, not just some background colour.

If that seems intimidating, it's because designing nice, artistic graphics is very difficult. However, don't overlook how important reusing existing graphics are. You can mix and match sprites, tiles, etc... from multiple worlds into one. You can take existing graphics and modify them slightly instead of starting from a blank canvas. For example, you could take the sideways skull from Spooked and pass it through a GIMP filter and make it blue.

Of course, if you happen to be a graphics designer, the above really doesn't apply to you; in the end, whatever tools you use, as long as they produce the right format expected by the game, will work fine for generating graphics.

# The Level Editor: Building your world
After assembling your resource pack (or picking one to re-use), this is your next step. The Level Editor allows you to build new worlds and edit existing ones. When loading up the editor, you will initially be presented with a white screen and an empty window. From here, you can either create a new level, or load an existing one. 

It is at this point, when creating a new level, that you can select a checkbox that asks if you want to use the default resource pack. Doing so allows you to quickly get started designing the level (the resource pack is copied to the new folder for the world so you can always modify it). Otherwise, select the resource pack .zip file you want to use (which will ALSO be copied into the new world folder).

# Saving:
Go to File->Save to save your world. Worlds are always saved to their .world file in the respective folder. I mention this first because save early, save often, don't lose your work. And make backup copies too. Just to be safe.

~TODO insert some screenshots of the editor so it is easier to reference different tools.~

In a default setup, the left side of the screen contains the palette. This is where you select your brush. Your brush is either placing something in the world like tiles and sprites, editing something with special properties in the world (currently only sprites), or deleting things from the world. At any one time, you are editing a single screen of the world. By default, the world loads at screen 1000. To change the current level you are editing, go to Screens->Go To Screen... and find or enter the number of the screen you wish to edit (more information on screens later). At the bottom is the 'Templates' palette, which is a bit more complex and will be discussed much later.

## Level Structure

The first thing to understand is how a world is structured. A Monkey Shines world is composed of several levels, with the starting level being 1000. Levels are numbered according to their position. A level that is directly above 1000 is **1100**. A level that is directly below 1000 is **900**. For horizontal movement, going to the left is a -1, so left of 1000 is **999**. Likewise, right of 1000 would be a +1 for **1001**

Here is the example, along with a few more level numbers to show the pattern:
`
          1100
            |
    999 - 1000 - 1001 - 1002 - 1003
            |                    |
           900 - 901            903
            |
           800
`

There are a few things to note here. The first is that this numbering scheme means that if you go too far horizontally, you may run into the levels above... for example, if 1003 went to 1004 to 1005 and upwards, it could clash with levels you wish to be to the left of 1100, not to the right of 1003. This is **unlikely** to happen as that would be a rather large level, but be aware that at extremes, the numbering system will start to get a little funky.

Keeping this in mind, this will allow you to set up your levels in your custom world the way you want to. As long as there is someway for Bonzo to jump through either the top, left, right, or bottom side of a level, he can transport to the adjacent level. *If there is no adjacent level, Bonzo becomes Pacman*, essentially appearing on the opposite side of the same level. This typically should not occur in real gameplay. For example, in the original game, doing this would white screen and crash the game, so no original levels have this quirk. This pacman behaviour was coded simply so something other than crashing could happen on screen transference.

## Building your World

Designing the world is as simple as creating a level (1000 always exists) and editing it using the supplied palette on the left. From bottom to top (left to right), the tabs are

1.  Sprites: This palette always contains an icon with a pointer finger and a bee signifying 'edit existing sprites'. The rest of the palette shows all the sprites available for the world.
2.  Solids: All the solid blocks for the world. Bonzo cannot pass these tiles in any way.
3.  Thrus: All the 'thru' blocks. Bonzo can jump through them, even walk through them, but they block downwards movement. In other words, Bonzo can stand on these, but they don't otherwise obstruct his movement.
4.  Scenes: All the scenery. Scenery is intended for making a level look nice and has no effect on the gameplay **directly**. However, scenery that looks like solids or thrus can be used for hidden passages or tricking the player.
5.  Hazards: Stuff that kills Bonzo on contact, with exception of harmless hazards. In a new world, this is initialised to all the graphics available for hazards in the world BUT the properties of each type of Hazard default to exploding bombs. See the later *Hazards* section for details on how to define these properties.
6.  Conveyers: These move Bonzo faster in one direction, and slower in the other, when he is standing on them, and even after he jumps off, carrying his momentum (until he lands on a non-conveyer surface again). Conceptually, they act like thrus in all other regards.
7.  Collapsibles: These start breaking apart when Bonzo stands on them, until they are gone. Conceptually, they act like thru tiles when present, and when destroyed they act like scenery. 
8.  Goodies: These are the fun things Bonzo grabs for points and special effects. Goodies can be skinned differently for each world, but all worlds have the same types of goodies. Note there is a majour difference from the original game here: Goodies MAY be placed on tiles; they themselves are not considered a tile. The only tile that you should really not put a goodie on is a solid tile, because, barring glitches, Bonzo cannot ever grab a goodie on a solid tile.
9.  Erasers: There are three erasers: the one with the cut through the solid tile erases tile objects, cut through the bee is the eraser for bees, and finally the cut through the apple erases goodies (since goodies and tiles can occupy the same space, a separate eraser is provided for each)

Most of these are pretty easy to use. Two require a bit more explanation: Hazards and Sprites.

## Defining Hazards
Each hazard graphic for a world represents one 'type' of hazard. All hazards of that type (that graphic) will exhibit the same properties in the game. By default, all hazards are defined as exploding, causing a burn death. To modify this, go to Hazards->Edit Hazards...

This screen shows, on the left, a graphic of each hazard defined in the level. Next to those graphics are icons that give information about the hazard. In order, the icons are:

1.  The death type. This can be one of five images:
    1.  A silhouette of Bonzo against embers and lava. This means Bonzo will be burned by the hazard.
    2.  A lightning bolt. Bonzo will be electrocuted by this hazard.
    3.  A bee stinger. Bonzo will act as if was killed by a bee (large bump on his head) by the hazard.
    4.  A skull and crossbones. This simply means a standard death animation as if he was hit by a sprite.
    5.  A Peace symbol. This hazard is harmless and will not effect Bonzo in any way.

2.  Whether it explodes. This is simple: Either the icon is there (indicating the hazard explodes) or it isn't. This does stack with the harmless hazards, so they can still explode just deal no damage. Hazards that explode do have a slight gameplay effect: If Bonzo has a shield, the hazard explodes but Bonzo is unaffected. Even if the shield goes away, the hazard is still gone and can't hurt him anymore until the screen is reset (when he moves off the current level to another one)

To modify a hazard, click on the one you with to modify, and on the right side an editor will appear. From here, you can indicate the death type, whether the hazard explodes, or a special checkbox indicating a hazard should be harmless. Changes are automatically applied when the dialog is closed.

# Sprites
Sprites are the most complicated component to add to a world. A sprite is essentially an animating whatever that bounces around the level in some fashion. When adding a new sprite, the dialog that appears can be intimidating. First, a high level discussion of what Sprites are and their properties before delving into the sprite editor dialog.