*.TX2 is the format in which almost all Disgaea textures are stored.

They come in five types:

1. [**DXT1**] (https://en.wikipedia.org/wiki/S3_Texture_Compression) (0) - Lossy block compression optimize for the GPU
2. [**DXT5**] (https://en.wikipedia.org/wiki/S3_Texture_Compression) (2) - Lossy block compression, with explicit alpha, optimize for the GPU
3. **BGRA** (3) - Uncompressed image
4. **Colortable BGRA with max 16 entries** (16) - Image has max 16 colors, mostly used for sprites 
5. **Colortable BGRA with max 255 entries** (256) - Image has max 255 colors

## Header

| Type        | Size   | Description      |
|-------------|--------|------------------|
| **uShort**  | 2 byte | image width      |
| **uShort**  | 2 byte | image height     |
| **uShort**  | 2 byte | Image type       |
| **Unknown** | 2 byte |                  |
| **uShort**  | 2 byte | Color table size |
| **Unknown** | 2 byte |                  |
| **uInt**    | 4 byte | is width*height  |