A sprite sheet file has 7 parts:

1. Header + 4 data pointers
2. Unknown0
3. Animations + sprite sheets informations
4. Unknown1
5. Keyframes
6. Color tables, each with 16 colors
7. Sprite sheet images

### Header 

| Type       | Size   | Description                     |
|------------|--------|---------------------------------|
| **uShort** | 2 byte | Number of 'unknown0' ints       |
| **uShort** | 2 byte | Number of animations            |
| **uShort** | 2 byte | Number of colortable sets?      |
| **uShort** | 2 byte | Number of sprite sheets         |
| **uShort** | 2 byte | Number of 'unknown1' each 8 byte|
| **uShort** | 2 byte | Number of keyframes             |
| **uShort** | 2 byte | Unknown                         |
| **uShort** | 2 byte | Unknown                         |

The four data pointers:

| Type     | Size   | Description               |
|----------|--------|---------------------------|
| **uInt** | 4 byte | Points to 'unknown1'      |
| **uInt** | 4 byte | Points to keyframes       |
| **uInt** | 4 byte | Points to the color tables|
| **uInt** | 4 byte | Points to the image data  |

### Animations + sheet informations
You can get the beginning and the size from the header. For each animation:

| Type       | Size   | Description               |
|------------|--------|---------------------------|
| **uShort** | 2 byte | Start keyframe index      |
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

For each keyframe:

| Type       | Size   | Description                                                              |
|------------|--------|--------------------------------------------------------------------------|
| **uShort** | 2 byte | External sheet ID, if not 0 then the keyframe references a outside file  |
| **uChar**  | 1 byte | Sprite sheet index                                                       |
| **uChar**  | 1 byte | Color table index                                                        |
| **Short**  | 2 byte | Offset X (or center pointX)                                              |
| **Short**  | 2 byte | Offset Y (or center pointY)                                              |
| **uShort** | 2 byte | X                                                                        |
| **uShort** | 2 byte | Y                                                                        |
| **uShort** | 2 byte | Width                                                                    |
| **uShort** | 2 byte | Height                                                                   |
| **Short**  | 2 byte | Scale X (0 - 100)                                                        |
| **Short**  | 2 byte | Scale Y (0 - 100)                                                        |
| **Short**  | 2 byte | Rotation X ???                                                           |
| **Short**  | 2 byte | Rotation Y ???                                                           |
| **Short**  | 2 byte | Rotation Z ???                                                           |
| **uShort** | 2 byte | Mirror ???                                                               |

<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/Sprite%20sheet/keyframe_examples.png"/>
</p>
> Left, 'scale X' was set from 100 to 50. Right, 'colortable index' was set from 0 to 1 (this color table is used for the character portrait).

### Color tables
Each color table has 16 BGRA pixels.

### Image data
Each byte holds two indexes for a color table = two pixels.

```c++
const char c = reader.readChar();
unsigned char index1 = c & 0x0F;
unsigned char index2 = (c >> 4) & 0x0F;
``` 
<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/Sprite%20sheet/laharl_sprite_sheet04_build.png"/>
</p>
> Laharl's fourth sprite sheet out of 8. Left, the image IDs 0-15. Right, color image build with two separate color tables, one for the character and one for the portrait.

