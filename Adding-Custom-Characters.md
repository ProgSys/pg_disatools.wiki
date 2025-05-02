**Right now only possible with the Pre-Release Version:**

https://www.dropbox.com/scl/fi/ovzpj1f8vxkokdfjc3d2s/Disgaea-Tools-v1.0.3-alpha-prerelease.zip?rlkey=zf5z5zqzyjkqytimtju0ievz6&dl=0

## Known-Problems

* Pretty-Prinny will crash the game

## Requirements

* Pre-Release Version
* Run Map Editor setup at least once

## Adding a new character

To create a new character you need to create a .zip file inside `mod\CustomCharacters` with the following file structure.

| Name           | Description                                       |
|----------------|---------------------------------------------------|
| character.json | Declares and defines custom characters            |
| sprites        | Folder with custom sprites (*.SH)                 |
| img            | Folder with custom images, like portraits (*.TX2) |


The json file is where you declare all the resources and define new characters. You can find a full [example](#example-json) below.

## Example Json

```json
{
	"name": "My Amazing Character Mod",
	"author": "My Name",
	"description": "Elum Epsum texto maxo",
	
	"sprites": [
		{
			"identifier" : "gaiaSprite",
			"file" : "GAIA.sh"
		}
	],
	"faces": [
		{
			"identifier" : "gaiaFace",
			"fileHD" : "GAIAFace.tx2"
		}
	],
	
	"characters": [
		{
			"identifier" : "gaia",
			"spriteIdentifier": "gaiaSprite",
			"faceIdentifier": "gaiaFace",
			"recruitGroupName": "gaia",
			
			"name": "Gaia",
			"title": "Lovebringer",
			"type": 3,
			"unknownValue0x3d": 1,
			"gender": 2,
			"unknownValue0x40": 3,
			"paletteIndex": 0,
			"learnSpeed": 12,
			"jumpPower": 20,
			"weaponMasteryBaseStats": [15,15,20,15,10,20,15,0],
			"stats": {
				"hp": 10,
				"sp":10,
				"attack":10,
				"defence":10,
				"intelligence":10,
				"speed":10,
				"hit":10,
				"resistence":10
			},
			
			"immunity":0,  
			"unknownValue0x58":100, 
			"unknownValue0x60":20, 
			"throwingRange":5, 
			"helpID": 2,
			"baseStats": {
				"hp": 16,
				"sp": 10,
				"attack":11,
				"defence":7,
				"intelligence":10,
				"speed":12,
				"hit":11,
				"resistence":10
			},
			"movement": 6, 
			"movementType": 0, 
			"experienceScale": 5,
			"unknownValue0x77": 1,
			"unknownValue0x79": 10, 
			"unknownValue0x7b": 10, 
			"unknownValue0x7d": 10, 
			"unknownValue0x7f": 0, 
			"unknownValue0x81": 0, 
			"unknownValue0x83": 10, 
			"counter": 1
		},
		{
			"identifier" : "gaia2",
			"deriveFrom": "gaia",
			"spriteIdentifier": "gaiaSprite",
			"faceIdentifier": "gaiaFace",
			"recruitGroupName": "gaia",
			
			"name": "Gaia 2",
			"paletteIndex": 1
		}
	
	]
}
```
