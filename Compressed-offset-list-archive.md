A compressed offset list archive stores multiple [IMY] (IMY) files, each of them holds the exact same amount of bytes if decompressed, except the last one. Note, one [IMY] (IMY) file doesn't equal one decompressed file, but multiple [IMY] (IMY) files (it can be several hundreds) make one file, or even serveral.

The archive is very simmilar build as the normal [offset list archive] (Offset list archive), it literally just has one extra value for the amount of bytes a [IMY] (IMY) file holds if decompressed.

## File structure

| Type     | Size   | Description                                                 |
|----------|--------|-------------------------------------------------------------|
| **uInt** | 4 byte | Number of files                                             |
| **uInt** | 4 byte | The amount of bytes a [IMY] (IMY) file holds if decompressed|

* For each file:

| Type     | Size   | Description                                       |
|----------|--------|---------------------------------------------------|
| **uInt** | 4 byte | Pointer to file (file size: nextPointer-currentPointer)|

* For each file:
 * Data of each IMY part, no padding in between