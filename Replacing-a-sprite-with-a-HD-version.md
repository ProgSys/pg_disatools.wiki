In this tutorial we will replace the default combat sprite of Pleinair with a HD version which I drew.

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

#Insert it into the animation
