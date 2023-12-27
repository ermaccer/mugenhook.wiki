MugenHook adds a few new CNS commands.

### Important
Set/AddRoundTime commands (and possibly others in future) do not currently support variable values (eg. value = const(data.life)), only
direct numbers are supported.


## SetBGM
Changes current music track. Any looping info is **ignored**.

**Params:**

value (string) - Which file to play, relative to .exe location 

**Example:**

```ini
[State 0, SetBGM]
type = SetBGM
trigger1 = stagevar(info.name) = "Sc0rpi0n's_H3ll"
trigger1 = time = 1
value = "sound\\MK3\\mk3_the_bank.ogg"
```

### Restoring original BGM

Use `restore` as the value.

**Example:**

```ini
[State 0, SetBGM]
type = SetBGM
trigger1 = time = 1
value = "restore"
```


## SetRoundTime
Sets current round time
**Params:**

value (integer) - New time

**Example:**

```ini
[State 0, SetRoundTime]
type = SetRoundTime
trigger1 = animelem = 2
value = 99
```


## AddRoundTime
Adds or subtracts a specified round time amount
**Params:**

value (integer) - Time to add/subtract

subtract (integer 0 or 1) - subtracts instead of adding

**Example:**

```ini
; subtracts 15 from current time
[State 0, AddRoundTime]
type = AddRoundTime
trigger1 = animelem = 2
value = 15
subtract = 1
```

## SetStage
Changes current stage and reloads BGM. Camera and character positions are not reset, do it manually if required.

**Params:**

value (string) - Which stage to load, relative to .exe location 

**Example:**

```ini
[State 0, SetStage]
type = SetStage
trigger1 = time = 1
value = "stages/Scislak_Busorez.def"
```



## TextDraw

Registers a new text draw component for player object.

All text draws are created for player object! Helpers won't work, ideally place textdraws in Statedef -2 and control them there.
If you need to check helper data, use the built in helper(id) command.

Text can be formatted using C printf,  https://cplusplus.com/reference/cstdio/printf/ for reference.
Everything outside %s should work.

All text draws are reset on each round or match start (unless they are -2 which makes it impossible to notice when they're reset).

**Params:**

| Param | Description |  
|     ---      |     ---      | 
| id (integer) | Text draw component ID for current player object, 0-7 are the valid values|
| font (integer) | Font number from system.def| 
| duration (integer)| Amount of frames the text stays active| 
| red (integer)| Red color amount (0-255)| 
| green (integer)| Green color amount (0-255)| 
| blue (integer)| Blue color amount (0-255)| 
| x (float)| X position| 
| y (float) | Y position| 
| xscale (float)| X scale| 
| yscale (float)| Y scale| 
| align (integer) | Text alignment, values: <ul><li> -1 - right</li><li>0 - center</li><li>1 - left</li></ul>| 
| flags (integer)| Text flags (combine them to add multiple) values: <ul><li> 1 - disable background alpha</li></ul>| 
| argsNum (integer)| Amount of arguments to print with text, max 3. If set to 0, argsTypes and argX params are ignored!| 
| argsTypes (integer)| Specify the type of arguments used, 3 digit number with each digit representing a different type, types: <ul><li> 0 - none</li><li>1 - integer</li><li>2 - float</li></ul> To use a integer and float variable write 120, to use 2 floats and one integer write 221 and so on. Remember to properly set the text formatting!| 
| arg0 (integer or float)| Argument 1 data| 
| arg1 (integer or float)| Argument 2 data| 
| arg2 (integer or float)| Argument 3 data| 
| layerno (integer) | Text draw order, available values 0-8 (read more below) |
| text (string) | String data for the text draw component, 512 character only, \n is supported for new line breaks |

**Text draw layerno:**

| Param | Description |  
|     ---      |     ---      | 
| 0 | Draw before everything |
| 1 | Draw before foreground objects only |
| 2 | Draw on top of any objects |
| 3 | Same as 0, but gets affected by hiding lifebars |
| 4 | Same as 1, but gets affected by hiding lifebars |
| 5 | Same as 2, but gets affected by hiding lifebars |
| 6 | Draws on top of lifebar and before everything else, gets affected by hiding lifebars |
| 7 | Draws on top of lifebar and  before foreground objects gets affected by hiding lifebars |
| 8 | Draw on top of everything else, gets affected by hiding lifebars |

You will most likely want to use either 2, 5 or 8.

**Example:**

```ini
[State 0, TextDraw]
type = TextDraw
trigger1 = 1
trigger1 = TeamSide = 1
id = 5
font = 4
duration = 55
x = 200
y = 140
xscale = 0.5
yscale = 0.5
align = 0
red = 255
green = 125
blue = 255
argsNum = 3
argTypes = 121
arg0 = gametime
arg1 = 45.67
arg2 = 1500
layerno = 2
text = "Gametime %d\nFloat %f\nInteger %d"
```

## DisableTextDraw
Forcefully disables a text draw component

**Params:**

id (integer) - Text draw component ID for current player object, 0-7 are the valid values, if set to -1 all text draws will be disabled

**Example:**

```ini
[State 0, DisableTextDraw]
type = DisableTextDraw
trigger1 = time = 1
id = 1
```
