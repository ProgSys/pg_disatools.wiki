# Background music

The game has in total 44 music tracks, including BGM01-33, song001-008 and songJungle.
They are hard coded as an array starting at `0x00531870` (or string search "bgm001.ogg" in disassembler).

```
struct DisaBGMEntry {
    char[32] name;
    long long start; //where the music loop begins
    long long end; //where the music loop ends (could also be the length)
}
```

The game sadly doesn't use metatags for looping like [LOOPSTART](https://forums.rpgmakerweb.com/index.php?threads/make-looping-bgm-part-1-ogg-vorbis.10987/), instead the values are also hard coded.

## List of Songs
```
BGM001 - Dark Whisper (instrumental)
BGM002 - Dark Whisper
BGM003 - Welcome to the Dark Castle
BGM004 - Flowerbed
BGM005 - Angel of Sorrow
BGM006 - Angel Smile
BGM007 - Dear Friends
BGM008 - Rise of the Demon
BGM009 - Elegant Demons
BGM010 - Ode to Laharl (instrumental)
BGM011 - Beam to the Future
BGM012 - Go Little Girl!
BGM013 - Footsteps
BGM014 - Dark Adonis
BGM015 - The Anthem of Braves
BGM016 - March of the Planet Earth
BGM017 - Eternal Fear
BGM018 - Great and Wild
BGM019 - RosenQueen Netherworld Branch
BGM020 - AKUMA Drops
BGM021 - Fancy Ball
BGM022 - Hystelic Kingdom
BGM023 - Running Fire
BGM024 - Witch Hunting
BGM025 - Underworld
BGM026 - Battle of Eight Beat
BGM027 - Galaxy Wars
BGM028 - Elegant Dance
BGM029 - Planet X
BGM030 - Disgaea
BGM031 - Fearless Whisper
BGM032 - Dark Statue
BGM033 - How About a Castle?
SONG001 - Flower of Happiness
SONG002 - Ode to Laharl
SONG003 - Etna Boogie
SONG004 - The Tragic Marionette
SONG005 - What a Beautiful Life of Mine
SONG006 - Red Moon
SONG007 - My Comrade
SONG008 - Nightmare Girl
```