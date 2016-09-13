In this tutorial we will replace the default combat sprite of Pleinair with a HD version.

<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/HD%20sprite%20tutorial/result.png"/>
</p>

Use the [`File Manager`] (https://github.com/ProgSys/pg_disatools) to extract the *.SH file you want to edit. The main *.SH files are located at `SUBDATA.DAT\START.DAT\ANM.DAT`. 

NOTE: `START.DAT` is compressed you can uncompress it using the right click drop down menu. You don't need to compress it back the game can handle the file being uncompressed.

#Importing HD sprite
There is no space in the existing sheets and also we want to use more colors, so at first we create a new sprite sheet with the size 512x512 and 32 colors:

<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/HD%20sprite%20tutorial/new%20sprite%20sheet.png"/>
</p>

Next navigate to the new empty sprite sheet, using the arrows and create a new sprite (![img](https://dl.dropboxusercontent.com/u/33065226/disgaea/Disgaea%20Tools%20v0.6.1%20alpha/resources/materials/icons/newcutout.png)) and select it. 
Now we will need to set the color table offset (![img](https://dl.dropboxusercontent.com/u/33065226/disgaea/Disgaea%20Tools%20v0.6.1%20alpha/resources/materials/icons/colortable.png)), which also defines the starting offset where the 32 colors will be insert, when we import the new sprite. If you open the color table view you will notice that the colors 32+ are empty, so set the color table offset to 2 (2*16 = 32!) and press enter to lock it in. After this right click the sprite and select import as color and select your sprite you want to import. Press 'Yes' in both message boxes and you should see the sprite:

<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/HD%20sprite%20tutorial/import%20HD%20sprite.png"/>
</p>
>NOTE: Your sprite will need to have less or equal then 32 colors.

#Insert the sprite into an  animation
You can change any animation you want, but in this case we will changed the combat idle animation Nr. 16/38.

At first create a new layer above or below the old sprite and add a new keyframe into it. Make it start at 0 and end it, where the animation ends. You can do it via click & drop or just set it below.
Set the sprite ID (![icon](https://dl.dropboxusercontent.com/u/33065226/disgaea/Disgaea%20Tools%20v0.6.1%20alpha/resources/materials/icons/spriteid.png)) to the ID of the sprite that we insert in the last step and the color table offset (![icon](https://dl.dropboxusercontent.com/u/33065226/disgaea/Disgaea%20Tools%20v0.6.1%20alpha/resources/materials/icons/colortable.png)) to 2. You will most likely need to reduce the scale (![icon](https://dl.dropboxusercontent.com/u/33065226/disgaea/Disgaea%20Tools%20v0.6.1%20alpha/resources/materials/icons/scale.png)) and adjust the other values. Try to overlap it with the old sprite as best as possible. 

<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/HD%20sprite%20tutorial/insert%20keyframe.png"/>
</p>
Now you are done! Before exporting the .SH file you can hide the old layer by clicking the eye icon (![icon](https://dl.dropboxusercontent.com/u/33065226/disgaea/Disgaea%20Tools%20v0.6.1%20alpha/resources/materials/icons/openeye.png)), hidden layers will not be exported. Also don't forget to save.

Use the File Manager to import your new .SH back to enjoy your work ingame.
<p align="center">
  <img src="https://dl.dropboxusercontent.com/u/33065226/disgaea/wiki/HD%20sprite%20tutorial/replace_old.png"/>
</p>