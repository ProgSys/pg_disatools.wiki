# Background music

The game has in total 44 music tracks, including BGM01-33, song001-008 and songJungle.
They are hard coded as an array starting at `0x00531870` (or string search "bgm001.ogg" in disassembler)[^1].

```
struct DisaBGMEntry {
    char[32] name;
    long long start; //where the music loop begins
    long long end; //where the music loop ends (could also be the length)
}
```

The game sadly doesn't use metatags for looping like [LOOPSTART](https://forums.rpgmakerweb.com/index.php?threads/make-looping-bgm-part-1-ogg-vorbis.10987/), instead the values are also hard coded.

[^1]: "My reference."