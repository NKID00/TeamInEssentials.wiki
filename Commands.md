### `//help` - display usage

[WIP] `//help`
- List available commands.

[WIP] `//help <command>`
- Display usage of the command.

### `//note` - notes per player

[WIP] `//note [list]`
- List notes.

[WIP] `//note info <index>`
- Display detailed information of the note with the index number.

[WIP] `//note add <new note>`
- Add a new note with an automatically assigned index number.

[WIP] `//note remove <index>`
- Remove the note with the index number.

### `//notice` - global notices

[WIP] `//notice [list]`
- List notices.

[WIP] `//notice info <index>`
- Display detailed information of the notice with the index number.

[WIP] `//notice add <new note>`
- Add a new notice with an automatically assigned index number.

[WIP] `//notice remove <index>`
- Remove the notice with the index number.
  - Players can only remove notices that added by themselves. Operators with permission level 2 or higher are not restricted.

### `//globaloptions` - configure global options

Requires permission level 2 or higher.

[WIP] `//globaloptions`
- List available options.

[WIP] `//globaloptions <option>`
- Get value of the option.

[WIP] `//globaloptions <option> <value>`
- Set value of the option.

### `//options` - configure options per player

[WIP] `//options`
- List available options.

[WIP] `//options <option>`
- Get value of the option.

[WIP] `//options <option> <value>`
- Set value of the option.

### `//task` - global tasks

[WIP] `//task [list]`
- List tasks.

[WIP] `//task info <index>`
- Display detailed information of the task with the index number.

[WIP] `//task add <new note>`
- Add a new task with an automatically assigned index number.

[WIP] `//task remove <index>`
- Remove the task with the index number.
  - Players can only remove tasks that added by themselves. Operators with permission level 2 or higher are not restricted.

[WIP] `//task mark <index> [<state>]`
- Mark the task with the index number as finished or as the state.

### `//tp` - teleport

`//tp <player>`
- Teleport or send a teleport request to the player according to the global options.

### `//tpa` - accept teleport request

`//tpa`
- Accept the teleport request.

### `//tpr` - refuse teleport request

`//tpr`
- Refuse the teleport request.

### `//waypoint` - global waypoints

[WIP] `//waypoint [list]`
- List global waypoints.

[WIP] `//waypoint info <name>`
- Display detailed information of the global waypoint with the name.

[WIP] `//waypoint add`
- Look for the latest shared waypoint in the chat and add it to global waypoints.

[WIP] `//waypoint add <name>`
- Add the player's position as a new global waypoint manually.

[WIP] `//waypoint add <name> [<position>]`
- Add a new global waypoint manually.

[WIP] `//waypoint receive <name>`
- Receive the global waypoint with the name as a shared waypoint in the chat exclusively for the command source player.

[WIP] `//waypoint rename <name> <new name>`
- Rename the global waypoint.

[WIP] `//waypoint remove <name>`
- Remove the global waypoint with the name.
  - Players can only remove waypoints added by themselves. Operators with permission level 2 or higher are not restricted.
