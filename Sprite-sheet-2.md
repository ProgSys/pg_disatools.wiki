Sprite sheet of Disgaea PC 2.

Hex Workshop struct:
```c++
#include "standard-types.hsl"
#pragma maxarray(8192); 
#pragma displayname("Disgaea2SpriteSheetArchive/dat ") ;
#pragma fileextensions(".dat") ;

#pragma byteorder(little_endian) 

#pragma enumsize(2)
#pragma enumsign("unsigned")

typedef         BYTE   i8 ;
typedef         UBYTE   ui8 ;

typedef         SHORT   i16 ;
typedef         USHORT   ui16 ;

typedef         __int32   i32 ;
typedef         unsigned __int32   ui32 ;

struct SH2HEADER
{
	i16 unknown0;
	i16 size_data1;
	i16 size_data2;
	i16 size_data3;
	i16 number_of_colorTabels;
	
	i16 number_of_spriteImagesInfos;
	i16 size_data6;
	i16 size_data7;
	i16 size_data8;
	i16 size_data9;
} sh2fileHeader;

struct SH2ADDRESSES
{
	ui32 address_data1;
	ui32 address_data2;
	ui32 address_data3;
	ui32 address_colorTabels;
	ui32 address_spriteImagesInfos;
	ui32 address_data6;
	ui32 address_data7;
	ui32 address_data8;
	ui32 address_data9;
	ui32 zero;

} sh2fileAddresses;

struct SH2DATA1
{
	ui32 id;
	ui16 unknown0;
	ui16 unknown1;
} sh2fileDATA1;

struct SH2DATA2
{
	i16 unknown0;
	i16 unknown1;
	i16 unknown2;
	i16 unknown3;
	ui16 unknown4;
	ui16 unknown5;
} sh2fileDATA2;

struct SH2DATA3
{
	i16 unknown0;
	i16 unknown1;
	i16 unknown2;
	i16 unknown3;
	ui16 unknown4;
	ui16 unknown5;
} sh2fileDATA3;

struct SH2ColorTable
{
	ui32 size;
	ui32 address;
} sh2fileColorTable;

struct SH2SpriteImages
{
	ui16 width;
	ui16 height;
	ui8 unknowna;
	ui8 unknownb;
	i16 unknown2;
	ui32 size;
} sh2fileSpriteImages;

struct SH2DATA6
{
	i16 unknown1;
	i16 unknown2;
	i16 unknown3;
	i16 unknown4;
	i16 unknown5;
	i16 unknown6;
	i16 unknown7;
	i16 unknown8;
} sh2fileDATA6;

struct SH2DATA7
{
	i16 unknown1;
	i16 unknown2;
	i16 unknown3;
	i16 unknown4;
	i16 unknown5;
	i16 unknown6;
	i16 unknown7;
	i16 unknown8;
} sh2fileDATA7;

struct SH2DATA8
{
	i16 unknown1;
	i16 unknown2;
	i16 unknown3;
	i16 unknown4;
	i16 unknown5;
	i16 unknown6;
	i16 unknown7;
	i16 unknown8;
} sh2fileDATA8;

struct SH2DATA9
{
	i16 unknown1;
	i16 unknown2;
} sh2fileDATA9;


//total sh2 file
struct SH2HFILE
{
	sh2fileHeader header;
	sh2fileAddresses adresses;
	sh2fileDATA1 data1[header.size_data1];
	sh2fileDATA2 data2[header.size_data2];
	sh2fileDATA3 data3[header.size_data3];
	sh2fileColorTable colorTables[header.number_of_colorTabels];
	sh2fileSpriteImages spriteImages[header.number_of_spriteImagesInfos];
	sh2fileDATA6 data6[header.size_data6];
	sh2fileDATA7 data7[header.size_data7];
	sh2fileDATA8 data8[header.size_data8];
	sh2fileDATA9 data9[header.size_data9];
} sh2file;

```

After this folows the color table and image data. 
