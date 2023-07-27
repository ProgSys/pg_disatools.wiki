*.TX2 is the format in which almost all Disgaea textures are stored.

They come in five types:
1. [**DXT1**] (https://en.wikipedia.org/wiki/S3_Texture_Compression) (0) - Lossy block compression optimize for the GPU
1. [**DXT4**] (https://en.wikipedia.org/wiki/S3_Texture_Compression) (1) - Lossy block compression optimize for the GPU, with not pre-multiplied alpha
2. [**DXT5**] (https://en.wikipedia.org/wiki/S3_Texture_Compression) (2) - Lossy block compression, with explicit alpha, optimize for the GPU
3. **BGRA** (3) - Uncompressed image
4. **Color table BGRA with max 16 entries** (16) - Max 16 colors, mostly used for sprites 
5. **Color table BGRA with max 255 entries** (256) - Max 255 colors

## Header

| Type        | Size   | Description      |
|-------------|--------|------------------|
| **uShort**  | 2 byte | image width      |
| **uShort**  | 2 byte | image height     |
| **uShort**  | 2 byte | Image type       |
| **uChar**   | 1 byte | Power of width   |
| **uChar**   | 1 byte | Power of height  |
| **uShort**  | 2 byte | Color table size |
| **uShort**  | 2 byte | Number of color tabels                 |
| **uInt**    | 4 byte | is always 65536 (00 00 01 00)? |

If color table size is bigger zero, then BGRA colors follow the header. Note, even if color table 16/255 is used there can be less or even more colors be stored.