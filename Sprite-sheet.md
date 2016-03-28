A sprite sheet file has 7 parts:

1. Header + 4 data pointers
2. Unknown0
3. Animations + sheet informations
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

#Animations + sheet informations
You can get the beginning and the size from the header.

| Type       | Size   | Description               |
|------------|--------|---------------------------|
| **uShort** | 2 byte | Start keyframe            |
| **uShort** | 2 byte | Number of keyframes       |

After this follows one **uInt** (4 byte) with the number of colortables. (there can be multiple sets?)

Then folow informations about the sprite sheets, for each sheet:

| Type       | Size   | Description          |
|------------|--------|----------------------|
| **uInt**   | 4 byte | Pointer to the image |
| **uShort** | 2 byte | Width                |
| **uShort** | 2 byte | Height               |
| **uShort** | 2 byte | Unknown              |
| **uShort** | 2 byte | Unknown              |

### Keyframes





