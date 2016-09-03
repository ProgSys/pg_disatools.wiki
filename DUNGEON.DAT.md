* 4 byte - contains the number of entrys (original: 154)
* 4 byte - the same number again
 * for every 40 byte long entry:
    * 34 byte - map name
    * 2 byte - bonus rank
    * 2 byte - map ID, corresponds to the map files `MP{map_ID}.MPP` inside START.DAT
    * 2 byte - talk ID, for talk scripts
* The end is padded with zeros
