IMY is a lossles compressed file or chunk of a file. Usually entire archives are compressed by splitting it into multiple fixed size IMY files. It is based on [Run-length encoding] (https://en.wikipedia.org/wiki/Run-length_encoding) but it references different parts of the file.

A IMY file has three parts the header, info bytes and the data.

## Header

| Type        | Size   | Description                          |
|-------------|--------|--------------------------------------|
| **String**  | 4 byte | always IMY (0x00594D49)              |
| **Unknown** | 2 byte |                                      |
| **Unknown** | 2 byte |                                      |
| **uShort**  | 2 byte | offset, used to create look up table |
| **uChar**   | 1 byte | compression Type                     |
| **Unknown** | 1 byte |                                      |
| **Unknown** | 2 byte |                                      |
| **Unknown** | 2 byte |                                      |
| **Unknown** | 4 byte | always 0                             |
| **Unknown** | 4 byte | always 0                             |
| **Unknown** | 4 byte | always 0                             |
| **Unknown** | 4 byte | always 0                             |
| **uShort**  | 2 byte | number of info bytes                 |

Curretly only compression type 8 is known.

## Decompression

To decompress the file you read every *info byte* one by one. Every *info byte* codes a instruction witch needs to be performed on the stored data or the already compressed data. 

### Cases
There are in total 3 cases/instruction based on the *info byte*:
* if (*info byte* & 0xF0), is it bigger or equal 16
 * if ( (*info byte* & 0x80) && (*info byte* & 0x40) ), is *info byte* - 192 >= 0
     * **Case 1:** copy at least one short from the already uncompressed data by looking back *n* shorts
 * else
     * **Case 2:** copy one short from the data by looking back *n* shorts
* else
 *  **Case 3:** Copy at least one short from data and move the data pointer the read amount

Note that the data pointer, witch is initialized with `end of header + number of info bytes`, is only moved in **case 3**.

### Information hold in *info byte*
**Case 1:** 
 * The *info byte* holds two informations:
  * Amout of shorts to copy
      * ![shortstocopy](https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/IMY/IMY-Case1-shortstocopy.jpg)  = `shorts_to_copy = (*info byte* & 0x0F) + 1;`
  * The index for the look up table, witch hold the number of shorts you need to look back
      *  ![indexbits](https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/IMY/IMY-Case1-indexbits.jpg) = `index = (*info byte* & 0x30) >> 4;`
 * Look up table, has four entries:

| Index | Value                |
|-------|----------------------|
| 0     | 2                    |
| 1     | offset (from header) |
| 2     | offset + 2           |
| 3     | offset - 2           |

**Case 2:**
 * The *info byte* just holds the amout of shorts you need to look back to copy the one short:
   * ![lookback](https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/IMY/IMY-Case2-lookback.jpg) = `lookback_bytes = (*info byte*- 16)*2 + 2`

**Case 3:**
 * The *info byte* just holds the amout of shorts you need to copy:
   * `copy_bytes = (*info byte*+1)*2`
