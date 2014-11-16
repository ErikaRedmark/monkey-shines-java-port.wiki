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

~TODO insert some screenshots of the editor so it is easier to reference different tools.~