# Player units

Player units are stored at a fixed buffer at `0x00619E98` with the size (number of units in party) at `0x0065db10` (277624 bytes later). This layout is also mirrored in the save file as the game simply dumps its memory 1 to 1 into a file. Thus the first character inside a save file starts at `0x0BB8 (3000)` with `PG_DisaPartyCharacter` being its structure.


```c++
struct PG_DisaStartingStats { //8 unsigned chars
    unsigned char hp;
    unsigned char sp;
    unsigned char attack;
    unsigned char defence;
    unsigned char intelligence;
    unsigned char speed;
    unsigned char hit;
    unsigned char resistence;
};

/**
* @brief Simmilar to DisaStats but smaller in size
*/
struct PG_DisaBaseStats { //16 unsigned chars
    unsigned short hp;
    unsigned short sp;
    unsigned short attack;
    unsigned short defence;
    unsigned short intelligence;
    unsigned short speed;
    unsigned short hit;
    unsigned short resistence;
};

struct PG_DisaStats { //32 unsigned chars
    unsigned int hp;
    unsigned int sp;
    unsigned int attack;
    unsigned int defence;
    unsigned int intelligence;
    unsigned int speed;
    unsigned int hit;
    unsigned int resistence;
};

/**
* @brief An equippable item on a character or backpack
*/
struct PG_DisaEquippedItem { //144 unsigned char
    /**
    * @brief Info about a resident inside the item
    */
    struct DisaItemResident {
        unsigned short level;
        unsigned char jobIdentifier; // example 9 == Gladiator
        unsigned char characterClass; //random monster name and character class.
    };


    std::array<DisaItemResident, 16> residentSlots;
    unsigned int unknownValue0x40;
    unsigned int unknownValue0x44;

    PG_DisaStats stats; // are recalculateed
    PG_DisaBaseStats baseStats; //then base stats of the item

    unsigned short id;
    unsigned short level;
    unsigned char unknownFlag1;
    unsigned char rarety;
    unsigned char unknownFlag2;
    unsigned char unknownFlag3;

    unsigned char iconIndex;
    unsigned char maxResidents;
    unsigned char unknownFlag5;
    unsigned char unknownFlag6;
    unsigned char rank;
    unsigned char range;
    unsigned char unknownFlag7;
    unsigned char unknownFlag8;

    unsigned int unknownValue0x88;
    unsigned int unknownValue0x8C;
};

/**
* @brief Unit inside current player party
* The number of units in player party is stored in aUnitsOwned.
* Located at &FP::getData<uint>(0x0061a45c) - 0x171.
*/
struct PG_DisaPartyCharacter { //1720 unsigned char
    constexpr static size_t byteSize = 1720;

    unsigned long long experience; //total number of experiance points the character has
    PG_DisaEquippedItem weapon;
    PG_DisaEquippedItem item1;
    PG_DisaEquippedItem item2;
    PG_DisaEquippedItem item3;

    std::array<char, 33> charName; //shiftJis encoded
    std::array<char, 27> charTitle; //shiftJis encoded

    std::array<unsigned int, 10> unknownData1;

    //ailment resistance
    unsigned short resPoison; //(PSN) character loses hp every turn
    unsigned short resSleep; //(SLP) character loses actions for a set number of turns based off of specialist strength 
    unsigned short resParalyze; //(PAR) character can not move 
    unsigned short resForget; //(F.G.T) character can not use special abilities
    unsigned short resDeprave; //(DPR) character can not gain EXP

    unsigned short resFire; //not fully confirmed, see currentResFire
    unsigned short resWind; //not fully confirmed, see currentResWind
    unsigned short resIce; //not fully confirmed, see currentResIce

    std::array<unsigned int, 26> unknownData2;

    std::array<unsigned int, 96> skillEXP; //total accumulated EXP throwout all levels
    std::array<unsigned short, 96> skillId; //from MAGIC.DAT
    std::array<unsigned char, 96> skillLevel;

    unsigned int currentHP;
    unsigned int currentSP;

    PG_DisaStats activeStats;  //active stats (they will recalculateed, based on equipped items and so on)
    PG_DisaStats stats;  //fixed character stats used to calculate active stats

    //weapon mastery (levels are saved seperatly, see weaponMasteryLevels)
    std::array<unsigned int, 8> weaponMasteryEXP; //fists, swort, spears, bows, guns, axes, staves, unknown (always zero)

    unsigned int mana;
    PG_DisaBaseStats bonusStats; //added to the stats to compute final stats (FUN_004db610)
    std::array<unsigned short, 4> unknownData3; //0x640
    std::array<unsigned char, 8> weaponMasteryLevels; //fists,swort, spears, bows, guns, axes, staves, unknown (always zero)
    std::array<unsigned char, 8> weaponMasteryBaseStats; //fists,swort, spears, bows, guns, axes, staves, unknown (always zero)
    std::array<unsigned short, 2 * 2> unknownData4;

    unsigned int level;
    unsigned short characterId; // found in CHAR_E.DAT
    unsigned short spriteId; // found in CHAR_E.DAT
    unsigned short charDatIndex; // index to entry in CHAR_E.DAT (sometimes used by some functions, but most the time they just search using characterId)
    std::array<unsigned short, 6> unknownData5;

    unsigned char unknownStat1;
    unsigned char activeResFire; //are recalculateed 
    unsigned char activeResWind; //are recalculateed 
    unsigned char activeResIce; //are recalculateed 

    unsigned char jumpingPowerBase; //(Jm) maximum height the character can move to an adjacent panel
    unsigned char jumpingPower;
    unsigned char movementBase; // (MV) determines the number of panels the character can traverse
    unsigned char movement;
    unsigned char counterBase;
    unsigned char counter;
    unsigned char unknownStat2;
    unsigned char unknownStat3;

    unsigned char paletteIndex; // found in CHAR_E.DAT (the color of character)
    unsigned char learnSpeed; // found in CHAR_E.DAT
    std::array<unsigned char, 6> unknownData6;

    unsigned char field_0x68b;
    unsigned char portraitImageId; //index found at FUN_0046dc60
    unsigned char portraitColor;
    unsigned char field_0x68d;
    unsigned short field_0x68e;
    unsigned char field_0x690;
    unsigned char field_0x691;
    unsigned char field_0x692;
    unsigned char field_0x693;
    unsigned int field_0x694;
    unsigned short field_0x698;
    unsigned short field_0x69a;
    unsigned int field_0x69c;
    unsigned int field_0x6a0;
    std::array<unsigned short, 4> field_0x6a4;
    unsigned int field_0x6ac; //string type (the game seems to store what kind of string is in name and title)
    unsigned int field_0x6b0; //use string type? 
    unsigned short field_0x6b4;
    unsigned short field_0x6b6;
};
```

## Experience table
At start up the game computes a look up table for all 9999 levels to know how much experience is needed for a level:
```c++
// Function to initialize the level table
void FUN_0048cc90_GenerateLevelExperienceTable() {
    constexpr int kMaxLevel = 10000;
    std::vector<uint64_t> levelTable(kMaxLevel);

    constexpr float softcapStart = 98.0f;
    constexpr float softcapDivisor = 20.0f;
    constexpr float capModifier = 103.0f;
    constexpr float maxCurveValue = 4.920000076293945f;
    constexpr float curveDivisor = 25.0f;

    auto& levels = FP::getData<std::array<unsigned long long, kMaxLevel>>(0x005E9B28);

    for (int level = 0; level < kMaxLevel; ++level) {
        float fLevel = static_cast<float>(level);
        float growthFactor = fLevel / curveDivisor + 1.f;

        float scaledLevel = fLevel;
        if (fLevel > softcapStart) {
            float over = fLevel - softcapStart;
            scaledLevel = (over / (over / softcapDivisor + 1.f)) + capModifier;
        }

        // Clamp growth factor
        growthFactor = std::min(growthFactor, maxCurveValue);

        // Final experience formula
        float result = (fLevel + 1.f) * (scaledLevel + 1.f) * (2.f + fLevel) * growthFactor * 0.25f;

        levelTable[level] = FUN_00523fc6(result); //convert float to  64-bit (function is very strange)
    }

}
```
This code is not 100% as original as the for loop actually starts at '-1' resulting the game to write a 0 at an invalid memory address (overflow). They are lucky that it doesn't override anything important. The conversion function `FUN_00523fc6` is also very strange as its rounding methods are very unusual, and I was unable to reverse it accurately. For example it transforms the float 274.0f to a 373 uint64.

However this is not all, each character then also has a scaling factor defined in "CHAR.DAT", which is used multiply each value in the look up table.

## Stat computation

Stats (HP, SP, Atk, Def, Int, Spd, Hit, Res) computation for a unit loaded into a level (FUN_004dafc0) is done in two steps. First the base stats are computed, then they are further modified.

Base stats are computed by this formula:
```c++
unsigned int stat = ((semiRandomeNumber % 7 + 47) * baseStat * (level + 1)) / 100
```
Example Laharl's Base Hp stat from CHAR_E.DAT is 18. So his initial HP stat when he is level 10 and any random number would be:
```c++
  (([0-6] + 47) * 18 * (10 + 1)) / 100 = [93, 95, 97, 99, 100, 102, 104]
```
The HP value then is scaled with the level up to a maximum of 400% (FUN_004db610):
```c++
unsigned long long scaleHP = level <= 34 ? 3 * (level - 1) : (level + 65);
scaleHP = min(100 + scaleHP, 400); //max 400%
HP_out = (HP0 * scaleHP)  / 100;
```

## Random number generator

The random number generator is very simple:
```c++
unsigned long long getRandomeNumber() {
   static unsigned long long seed;
   seed *= 877;
   seed += 57377;
   return seed;
}
```



 

