Contains the listing of all maps, that can appear in the menu of the teleport lady.

Located at `SUBDATA.DAT > START.DAT`

* 4 byte - contains the number of entrys (original: 154)
* 4 byte - the same number again
 * for every 40 byte long entry:
    * 34 byte - map name coded in [Shift_JIS](https://en.wikipedia.org/wiki/Shift_JIS)
    * 1 byte - zero
    * 1 byte - bonus rank, modifier for the end-of-map bonus
    * 2 byte - map ID, corresponds to the map files `MP{map_ID}.MPP` inside START.DAT
    * 2 byte - script ID, dialog, when does it unlock, background image? ...
* The end is padded with zeros

File spreadsheet dump:
https://docs.google.com/spreadsheets/d/1QuShaZsuQe1cRybufzAFD97f6xQ0JlLXDIvsynusxZc/edit#gid=1400836382
