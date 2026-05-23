The dialog trigger's data field is a **JSON array without the outer brackets**.
Values are separated by commas. Each value is a **quoted string** (command or dialog text).
 
**Example:**
```
"!p:b", "!c:robtop", "Hello world!", "Second message."
```
 
## Dialog Text
 
Any plain string that doesn't start with `!` (and isn't a texture swap) becomes a dialog message shown to the player.
 
```
"Hello!", "This is a second bubble."
```
 
## Character Setup
 
### `!c:NAME` / `!char:NAME`
Sets the character name shown on the dialog bubble. Applies to all following messages.
```
"!c:robtop", "Hey there!"
```
 
## Placement
 
### `!p:t` / `!p:c` / `!p:b` — also `!place:t/c/b`
Sets where the dialog appears on screen.
 
| Value | Position |
|-------|----------|
| `t`   | Top      |
| `c`   | Center   |
| `b`   | Bottom   |
 
```
"!p:t", "I'm at the top!"
```
 
## Appearance Options
 
These affect the dialog's visual style. All are optional.
 
| Command | Description |
|---------|-------------|
| `!op:VALUE` | Dialog opacity (0–255) |
| `!s:VALUE` | Dialog scale (e.g. `1.5`) |
| `!px:VALUE` | Anchor point X offset |
| `!py:VALUE` | Anchor point Y offset |
| `!anim:VALUE` | Animation type (integer, corresponds to `DialogAnimationType`) |
 
```
"!op:180", "!s:1.2", "!p:b", "I'm big and slightly transparent."
```
 
## Behavior Flags
 
| Command | Description |
|---------|-------------|
| `!no_pause` | Game keeps running while dialog is open |
| `!hide` | Hides the dialog immediately after showing it |
| `!` | Toggles unskippable mode for following messages |
| `!if_idle` | Cancels the entire dialog if the player is moving or in the air |
 
```
"!if_idle", "!no_pause", "You're standing still, so I'll talk."
```
 
## Texture Swap
 
### `original.png->replacement.png`
Replaces a texture for the duration of the dialog. The original is restored when the dialog closes. The original file must exist in the game's search paths.
 
```
"GJ_button_01.png->myCustomButton.png"
```
 
## In-Dialog Actions
 
These strings are processed **when their bubble would be displayed** (not at dialog start). They don't show text — they perform an action and advance automatically.
 
### `!activate:GROUP`
Spawns/activates an object group by ID.
```
"!activate:5"
```
 
### `!toggle:ID`
Toggles a group. Use a whole number to toggle **on**, add `.1` to toggle **off**.
```
"!toggle:10",   "!toggle:10.1"
```
(`.1` makes the decimal part nonzero, which signals "off")
 
### `!close`
Closes the dialog immediately.
 
### `!tap`
Advances to the next dialog bubble (as if the player tapped).
 
### `!exit`
Quits the level (opens the pause menu and exits).
 
## Notification
 
### `!ntfy:MESSAGE//ICON//TIME`
Shows an on-screen notification. `//` separates arguments.
 
| Part | Description |
|------|-------------|
| `MESSAGE` | Text to display |
| `ICON` | *(optional)* Integer icon type, or a sprite frame name |
| `TIME` | *(optional)* Duration in seconds |
 
```
"!ntfy:Checkpoint reached!//1//2.5"
"!ntfy:Look at this!//mySprite.png"
```
 
## Popup Dialog
 
### `!popup:TITLE//BODY//BTN1->GROUP1//BTN2->GROUP2`
Shows a popup with up to two buttons. Each button can optionally activate a group when pressed.
 
| Part | Description |
|------|-------------|
| `TITLE` | Popup title |
| `BODY` | *(optional)* Body text |
| `BTN1->GROUP` | First button label, optionally `->groupID` to activate on press |
| `BTN2->GROUP` | *(optional)* Second button, same format |
 
```
"!popup:Warning//Are you sure?//Yes->10//No->20"
"!popup:Info//Nothing to choose.//OK"
```
 
## Full Example
 
```
"!p:b", "!c:robtop", "!no_pause", "Hey, stop right there!", "!activate:5", "!close"
```
 
1. Dialog appears at the bottom
2. Character is "robtop"
3. Game does not pause
4. Message: *"Hey, stop right there!"*
5. Group 5 is activated
6. Dialog closes