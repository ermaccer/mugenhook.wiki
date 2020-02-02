Variations, or multiple chars in one box is a feature which allows you to specify up to 255 characters (more on that later) on one box, you can scroll through them by pressing START button twice (my input manager does that for both gamepad and keyboard, all as native as it can get). Characters you want to use for variations MUST be specified in select.def, as all characters are required to be cached.

To set them up, you will need 3 things.

- Row
- Column
- Variations amount

Example line:

`0 0 3 12 13 14`

0 - Row
0 - Column
3 - How many variations on this cell
12 13 14 - 3 Variations according to 3rd value

First variation **MUST** be the original character, else the character will get lost.

More example lines:

`0 1 2 16 17`

`0 2 5 18 19 20 21 22`

All requried characters for variations will be hidden on select screen, you don't need to hide them off screen.

255 characters is done by design, there is one unused integer value in character pointer so i decided to split that up for 4 char values, which might be used later on.

Bugs
 - Player 1/2 can sometimes control each other variation, not really game breaking.
 - Multi char selection will display names of last variation, no idea if can be fixed now
 - Animated stances are not compatible with variation characters due to one air file from main character beign loaded.

