Names for randomizer coded in Shift-Jis.

# Format
## Header

| Type     | Size   | Description               |
|----------|--------|---------------------------|
| **uShort** | 2 byte | Number of words, table 1       |
| **uShort** | 2 byte | Number of words, table 2       |
| **uShort** | 2 byte | Number of words, table 3       |
| **uShort** | 2 byte | Number of words, table 4       |

## Offset list
For each word for each table there is a offset saved as **uShort**(2 byte).

## Names
Between the first offset and the next is a name coded in Shift-Jis.