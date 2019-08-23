This feature allows to use animations on select screen, so you can enjoy character idle animations on select screen.

**Not finished - work in progress, though you can make decent use of it now.**

In order to enable this feature, **bHookAnimatedPortraits** must be enabled.

It is recommended to enable developer mode with bDev_DisplayPos option.

Main file which controls cell animations is inside **cfg** folder - **animatedPortraits.dat**. Can be opened with any text editing software (As always, Notepad++ is recommended).

Please read [Cursor Sounds tutorial](Cursor-Sounds) before going further.
![](https://raw.githubusercontent.com/ermaccer/mugenhook/master/wiki/animport.png)

Similar to cursor sounds, we'll need to get character row and column information. Use the developer mode console to get it.
In order to create a cell animation entry, we need following elements:
* Row
* Column
* Sprite Group for Player 1
* Sprite Group for Player 2
* Maximum frames amount
* Frametime

Optional:

* Select Animation Sprite Group for Player 1
* Select Animation Sprite Group for Player 2
* Select Animation maximum frames amount
* Select Animation frametime

Find an empty line, and enter these values in order. For example, our first Kung Fu Man entry would look like this:

`0 0 0 0 5 80`

Launch the game and you should see that no animation plays, why? (also make sure that you actually placed the face px offset at visible place in system.def)You need to tell mugen which sprite group and index it needs to load on select screen, a file inside ***cfg** folder - ***frameLoader.dat*** controls it.

![](https://raw.githubusercontent.com/ermaccer/mugenhook/master/wiki/frame.png)

NOTE: Sprites from 9000 group are required and should not be deleted.

Add frames you require in following format:
* Sprite Group
* Sprite Index

You can load up to 1000 frames.

Final result:

![](https://raw.githubusercontent.com/ermaccer/mugenhook/master/wiki/frame2.png)



Frametime is a value you should play with often to get best results.

If you want select animations (by enabling them in .ini), your line will require extra values. A complete line would look like this:

`0 0 0 0 5 80 181 181 6 120`

Remember to load select animation frames in frameLoader.dat!

Extra info:
*  Player 1 tick counter/frame timer might interfere with Player 2 slightly or great depending on frametime, be warned.
*  All sprites used in group for animation must be set as Unique, not shared!
*  Sprites appear exactly like in .sff file, no palettes are applied, for best results create a sprite group with fixed images.
*  Animation is played from start to finish then it repeats, no ping-pong style animation provided yet.

