_Dark Assembly bills_ are stored as a [table file](Table-file) in `SUBDATA.DAT/START.DAT/WISH.DAT`. After extracted it can be opened via the _DisaDataEditor_.

A full dump can be found here: https://docs.google.com/spreadsheets/d/1QuShaZsuQe1cRybufzAFD97f6xQ0JlLXDIvsynusxZc/edit?pli=1&gid=656170108#gid=656170108

You can modify it using a mod, see [Modding](#Modding). 

You can print the current loaded data with `printWish` (`pw`) in [terminal](Open-Terminal).

# File structure

First the number for rows, twice, then each table row.

## Header

| Type        | Size   | Description                                                   |
|-------------|--------|---------------------------------------------------------------|
| **uInt**    | 4 byte | Number of scripts                                             |
| **uInt**    | 4 byte | Number of scripts again                                       |

## Table Row

| Type            | Size     | Name          | Description                                                         |
|-----------------|----------|---------------|---------------------------------------------------------------------|
| **uint16_t**    | 2 byte   | [manaCost](#ManaCost)      | How much you need to pay and  also the net yes level needed to pass |
| **uint8_t**     | 1 byte   | ID            | The ID of the bill                                                  |
| **uint8_t**     | 1 byte   | requiredRank  | The bill is only  listed if `requiredRank <= senate rank` of the proposer|
| **uint8_t**     | 1 byte   | unknown0x04   | Padding. Seams to be never read, is always 0.            |
| **uint8_t**     | 1 byte   | [disposition](#Disposition)   | Added to the attitude of each senator in the vote                   |
| **char**        | 45 byte  | name          | [Shift_JIS](https://en.wikipedia.org/wiki/Shift_JIS) encoded.                                                   |
| **char**        | 113 byte | description   | [Shift_JIS](https://en.wikipedia.org/wiki/Shift_JIS) encoded.                                                   |

# ManaCost

The price of a bill, paid in mana by the character who proposes it. It also sets how big a "yes" win you need.

Each senator's vote counts as much as their level. For a bill to pass, the total **level** of the "yes" senators minus the total level of the "no" senators must be at least the mana cost. A 30-mana bill needs only a narrow win. A 5000-mana bill needs a huge one.

If the total level of all senators attending today is lower than the cost, the bill is greyed out. Even a unanimous "yes" couldn't reach the cost.

## Special cases

So for those four bill, the game computes the cost on the fly. Thus changing the cost in the bill list has no effect.

|Bill | Actual cost|
|-- | --|
|More Expensive Stuff | 10 + 20 × current shop level (10, 30, 50, 70 …)|
|Cheaper Stuff | always 10|
|Stronger Enemies | 50 × (current enemy strength level + 2) (100, 150, 200 …)|
|Weaker Enemies | always 10|

Bills with a cost of 0, such as `Senator List`, `Create New Character` and `Change Name`, don't go to a vote at all. They just open their menu.

# Disposition

How much the senators like or dislike a bill by itself, regardless of who proposes it. Positive values mean they like the idea. Negative values mean they hate it. Most bills use 0, which means neutral. The shipped values range from −100 to +50.

Each senator has a **personal opinion of you** (just like in real life bribes can improve it), which the game shows from "Loathe" to "Love". When a bill comes up, the game adds the bill's disposition to that opinion. The result sets the senator's chance of voting "yes". The chance never goes below about 3% (-50) or above about 97% (+50).

## Examples:

|Bill disposition | Senator's opinion | Chance of "yes"|
|-- | -- | --|
|+50 (e.g. Cheaper Stuff) | neutral | ~97% (maximum)|
|0 (e.g. Eyewear Inventory) | neutral | ~50%|
|−30 (Cave of Ordeal) | neutral | ~20%|
|−50  | neutral | ~3% (minimum)|
|−100 (e.g. Raise Military Funds) | neutral | ~3% (minimum)|
|−100 | very friendly (+80) | ~30%|

# Modding

Inside `mod.json` you can optionally set the `wish` field with a path to a `WISH.DAT` file located in the data folder.

Adding new functions is currently not easy possible, as they are hard coded to the ID.

## Example

```json
{
    "id": "4ef25b89-b684-4b59-8d1c-abf24d80ab82",
    "name": "Better Wish",
    "author": "My Name",
    "description": "My wish",
    "previewImage": "thumbnail_wish.png",
    "namespace": "my_wish",
    "wish": "MY_CUSTOM_WISH.DAT"
}

```


