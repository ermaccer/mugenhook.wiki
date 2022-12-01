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
value = "stages//Scislak_Busorez.def"
```
