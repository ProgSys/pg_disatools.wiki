Sprite sheet of Disgaea PC 2.

```c++
struct sh2Header{
 uint16 unknown;
 uint16 number_of_data1; //each 8 byte
 uint16 number_of_data2; //each 12 byte
 uint16 number_of_data3; //each 12 byte
 uint16 unknown; 
 uint16 unknown; 
 uint16 unknown; 
 uint16 unknown; 
 uint16 unknown; 
 uint16 unknown; 
}
```

```c++
struct sh2Addresses{
 uint32 address01;
 uint32 address02;
 uint32 address03;
 uint32 address04;
 uint32 address05;
 uint32 address06;
 uint32 address07;
 uint32 address08;
 uint32 address09;
 uint32 zero;
}
```