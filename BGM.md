# Background music

The game has in total 44 music tracks, including BGM01-33, song001-008 and songJungle.
They are hardcoded as an array starting at `0x00531870`.

```
struct DisaBGMEntry {
    char[32] name;
    long long start; //where the music loop begins
    long long end; //where the music loop ends (could also be the length)
}
```