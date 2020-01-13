# WORK IN PROGRESS
In this tutorial we will modify a sword sprite and make Laharl dual wield it:

### Image

First using the File Manager extract the file "9203_FILE.SH" from ANM00.DAT (SUBDATA.DAT > START.DAT):

### Image

Next import the file inside the Sprite sheet editor.
Weapon sprites don't have any animations, they only consist out of a single ID image and colortable. 
Also you may notice the sprites (cutouts) are small and bunch up togeher in the topleft corner. 
These are leftovers, they seem to be completely ignored by the game. The reason is that the actual sprite position and sizes are not defined inside the file, but in each character for every weapons category.
This means if you wish to make HD version of weapons, it would be not enough to just upscale the ID image, but you will also need to change the sprite position and scale inside each character for that weapon category.

Nevertheless the leftovers are usefull. The see the entire sprite sheet in color select one of them, by clicking or using the dropdown in the bottom left corner. Next toggle "Isolate selection". 

### Image

Now you should see the entiere sprite sheet in color.

If you select the different sprites you will see one of the tricks the artists used to create different weapon shapes. The shapes are not different images, but just a different colortable. By setting some colors to transparent in the colortable, you can hide parts of the weapon.

With one of the sprites selected, export the Sprite sheet as a color image using the right click menu. You can use it as a template for your own custom swords.

### Image

Now make your edits inside your favorite drawing program. Note you can't have more then 16 colors on default.

Here is my creation:

### Image

As you can see I made a second version with some special colors. I will use them to hide parts of the weapon. 

To import the image, open the right click menu, click "Import sheet as color" and select your image. Afterwards two dialogs will pop up, click "Ok" and "Yes" on both. 

### Image

To see your import correctly select a sprite which has a color offset of 0 (or just change it to 0).