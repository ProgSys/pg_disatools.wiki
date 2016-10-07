```c++
struct sh2Header{
 uint16 unknown;
 uint16 number_of_data1; //each 8 byte
 uint16 number_of_data2; //each 12 byte
 uint16 unknown; 
 uint16 unknown; 
 uint16 unknown; 
 uint16 unknown; 
 uint16 unknown; 
 uint16 unknown; 
 uint16 unknown; 
}
```

```c++
struct sh2Address{
 uint32 address01;
 uint32 address01;
 uint32 address01;
 uint32 address01;
}
```