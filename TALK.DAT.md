Conatins scripts, mainly for cutscenes.
Is located at SUBDATA.DAT->START.DAT , START.DAT needs to be [decompressed first](https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/Laharl%20blink%20tutorial/extract%20Laharl.png).


Original work has been done by **Krisan Thyme** by his [Toolpack](https://steamcommunity.com/app/405900/discussions/4/371918937281416805/).

## File structure

# Header

| Type        | Size   | Description                                                   |
|-------------|--------|---------------------------------------------------------------|
| **uInt**    | 4 byte | Number of scripts                                             |
| **uInt**    | 4 byte | Number of scripts again                                       |

For each script (32 byte):

| Type        | Size   | Description                                                   |
|-------------|--------|---------------------------------------------------------------|
| **uInt**    | 4 byte | Start address (The header size is not counted, therefore is first value is 0) |
| **uShort**  | 2 byte | The script id                                                 |
| **uShort**  | 2 byte | Unknown Flag 2                                               |
| **uShort**  | 2 byte | Unknown Flag 3                                               |
| **uShort**  | 2 byte | Unknown Flag 4                                               |
| **uShort**  | 2 byte | Unknown Flag 5                                               |
| **uShort**  | 2 byte | Unknown Flag 6                                               |
| **uShort**  | 2 byte | Unknown Flag 7                                               |
| **uShort**  | 2 byte | Unknown Flag 8                                               |
| **uShort**  | 2 byte | Unknown Flag 9                                               |
| **uShort**  | 2 byte | Unknown Flag 10                                              |
| **uShort**  | 2 byte | Unknown Flag 11                                              |
| **uShort**  | 2 byte | Unknown Flag 12                                              |
| **uShort**  | 2 byte | Unknown Flag 13                                              |
| **uShort**  | 2 byte | Unknown Flag 14                                              |

# Scripts

Each script byte size can be calculated by subtracting the next start address with the current.

There are two types of script languages used, we will call them TALK and PROGRAMM. Both have exclusive commands to there system, but there are commands which both share.

**TALK** 
* Handles all the dialog in the game
* Handles displayed portraits and there position/animation
* Handles opening hardcoded menus like the area select, shop, assembly, etc

**PROGRAMM** 
* Will call TALK scripts


Each command is identified by exacly one byte. Then commands are then followed by x number of arguments. In most cases its just one.

List of shared commands between TALK and PROGRAMM:

| Name   | Hex Value | Arguments                                 | Arguments Size                 | Description              |
|--------|-----------|-------------------------------------------|--------------------------------|--------------------------|
| Call   | 0C        | TALK Id to call, opcode (type of script?) | 2 byte (uShort), 1 byte (Enum) | Runs the TALK script     |
| Script | 0B        | PROGRAMM Id to call                       | 3 byte (uInt)                  | Runs the PROGRAMM script |
| Return | FF        | None                                      |                                | End of script. Must follow by a script call to Id 0.           |
| Set  | 09        |           | 2 byte (uShort) | Sets some value? |
| Clear | 0A        |           | 2 byte (uShort) | Clears a set value? |

Exculusive commands to PROGRAMM:

| Name | Hex Value | Arguments | Arguments Size  | Description      |
|------|-----------|-----------|-----------------|------------------|
|      |           |           |                 |                  |

Exculusive commands to TALK:

| Name      | Hex Value | Arguments                                                                                            | Arguments Size  | Description                                                                                                                                                            |
|-----------|-----------|------------------------------------------------------------------------------------------------------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| PopUp     | 07        | Pop up window style                                                                                  | 2 byte (uShort) |  The style of pop up window.  Must be closed by 'EndPopUp'.                                                                                                            |
| ShowBox   | C9        | Type?                                                                                                | 1 byte          | Will open a box?                                                                                                                                                       |
| Portrait  | 05        | Character portrait Id                                                                                | 2 byte (uShort) | Character portrait to display                                                                                                                                          |
| CharLeft  | 04        |                                                                                                      |                 |                                                                                                                                                                        |
| CharMid   | 0E        |                                                                                                      |                 |                                                                                                                                                                        |
| CharRight | 18        |                                                                                                      |                 |                                                                                                                                                                        |
| NameLabel | 08        |                                                                                                      |                 |                                                                                                                                                                        |
| Voice     | 06        | Id of a sound clip                                                                                   | 2 byte (uShort) | Will play a sound clip, usually character dialog                                                                                                                       |
|           |           |                                                                                                      |                 |                                                                                                                                                                        |
| Dialog    | 01        |                                                                                                      |                 |                                                                                                                                                                        |
| Confirm   | 02        |                                                                                                      |                 |                                                                                                                                                                        |
| EndPopUp  | 03        |                                                                                                      |                 | Defines the end of the Pop Up dialog                                                                                                                                   |
| Select    | 14        | If it is the first select, then it must follow by a number of menu options, else it has no arguments | 1 byte (UChar)  | Defines a conversation selection entry,  a dialog command must follow directly afterwards. If it the first entry then it also must define the number of total entrys.  |
| EndSelect | FD        | None                                                                                                 |                 | Marks the end of conversation selection.                                                                                                                               |