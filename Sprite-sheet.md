A sprite sheet file has 7 parts:

1. Header + 4 data pointers
2. Unknown0
3. Animations + sheet inforamtions
4. Unknown1
5. Keyframes
6. Colortables, each with 16 colors
7. Sprite sheet images

### Header 

| Type       | Size   | Description                |
|------------|--------|----------------------------|
| **uShort** | 2 byte | Number of 'unknown0' ints  |
| **uShort** | 2 byte | Number of animations       |
| **uShort** | 2 byte | Number of colortable sets? |
| **uShort** | 2 byte | Number of sprite sheets    |
| **uShort** | 2 byte | Unknown                    |
| **uShort** | 2 byte | Unknown                    |
| **uShort** | 2 byte | Unknown                    |
| **uShort** | 2 byte | Unknown                    |

The four data pointers:

| Type     | Size   | Description               |
|----------|--------|---------------------------|
| **uInt** | 4 byte | Points to animations      |
| **uInt** | 4 byte | Points to 'unknown1'      |
| **uInt** | 4 byte | Points to the colortables |
| **uInt** | 4 byte | Points to the image data  |



