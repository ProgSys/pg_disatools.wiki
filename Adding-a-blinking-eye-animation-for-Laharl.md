# Adding a blinking eye animation for Laharl
Laharl doesn't have a blink animation when he is looking forward, he has only one when he is looking sideways. In this tutorial we will fix this!

Don't forget to make a backup of your files if something goes wrong!

## Extract Laharls sprite sheet

You can use the [`File Manager`] (https://github.com/ProgSys/pg_disatools) to extract Laharl sprite sheet. 
It is located inside `SUBDATA.DAT\START.DAT\ANM.DAT`. 

<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/Laharl%20blink%20tutorial/extract%20Laharl.png"/>
</p>

You first open `SUBDATA.DAT` and decompress `START.DAT` into any target folder. Then you open the decompressed `START.DAT` and extract `ANM.DAT`. Now if you open `ANM.DAT` you should find Laharls sprite sheet, with the name `0001_LAHARL.SH`, extract it and open it in the Sprite Sheet Editor.

## Creating new sprites

The opened sprite sheet should look something like this:
<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/Laharl%20blink%20tutorial/controls_overview.png"/>
</p>

The animation we want to edit is animation Nr.2, if you select it in the dropdown menu you should notice, in the Timeline, that it only has the lenght of one and just one keyframe. 
To add our blink animation, we need first to export the keyframe image so we can modify the eyes. For this we select the keyframe to read which Sprite (the ID) it uses. If you know the ID, then you can find the used Sprite in the Sprite view dock (if you have the keyframe selected it should also be highlighted blue) and export it as a color image with the right click menu.

<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/Laharl%20blink%20tutorial/export_sprite.png"/>
</p>

