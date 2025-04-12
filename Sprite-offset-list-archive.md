An archive that stores all [sprite sheets](Sprite-sheet) of the game. It is constructed very similar to [Offset List Archive](Offset-list-archive), however after the address pointer, that point to each .sh file, there is a list of ids (unsigned short - 2 byte) of equal length. There are no filenames so the id acts as one.

It is possible to add new sprites, for a new character or effect, however the game only allocates a fixed number of memory. Exceeding it will [crash the game](Change-the-amount-of-memory-the-game-should-allocate-when-loading-game-data). Sprites changed or added via the modded version don't have that problem.

## File structure

| Type     | Size   | Description                                       |
|----------|--------|---------------------------------------------------|
| **uInt** | 4 byte | Number of files                                   |

* For each file:

| Type     | Size   | Description                                       |
|----------|--------|---------------------------------------------------|
| **uInt** | 4 byte | Pointer to file (file size: nextPointer-currentPointer)|

* For each file:

| Type       | Size   | Description                                       |
|------------|--------|---------------------------------------------------|
| **uShort** | 2 byte | Id of sprite                                      |
                
* For each file:
* .sh files, no padding in between

## Data Loading

Internally the game has several buckets to load the different archives, with "ANM00.DAT" being permanently loaded into the very first one. Other archives are dynamically loaded into the other free buckets. The game then searches throw the buckets backwards (FUN_004de880) to find the requested sprite by id.