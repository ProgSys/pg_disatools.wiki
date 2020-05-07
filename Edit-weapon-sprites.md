### 1. Extract existing weapon

First using the File Manager extract the file "9203_FILE.SH" from ANM00.DAT (SUBDATA.DAT > START.DAT):

<p align="center">
  <img src="https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/Weapon%20edit%20tutorial/Extract_9203.png"/>
</p>

### 2. Open in Sprite sheet editor

Next import the file into the Sprite Sheet Wditor.
Weapon sprites don't have any animations, they only consist out of a single ID image and colortable. 
Also you may notice the sprites (cutouts) are small and bunch up togeher in the topleft corner. 
These are leftovers, they seem to be completely ignored by the game. The reason is that the actual sprite position and sizes are not defined inside the file, but in each character for every weapons category.
This means if you wish to make HD version of weapons, it would be not enough to just upscale the ID image, but you will also need to change the sprite position and scale inside each character for that weapon category.

Nevertheless the leftovers are usefull. To see the entire sprite sheet in color, select one of them, by clicking or using the dropdown in the bottom left corner. Next toggle "Isolate selection". 

<p align="center">
  <img src="https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/Weapon%20edit%20tutorial/Isolate%20selection.png" height=450 />
</p>

Now you should see the entiere sprite sheet in color.

If you select the different sprites you will see one of the tricks the artists used to create different weapon shapes. The shapes are not different images, but just a different colortable. By setting some colors in the colortable to transparent , you can hide parts of the weapon.

With one of the sprites selected, export the Sprite sheet as a color image using the right click menu. You can use it as a template for your own custom sword.

<p align="center">
  <img src="https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/Weapon%20edit%20tutorial/Export%20as%20color.png" height=450/>
</p>

### 3. Draw your weapon

Now make your edits inside your favorite drawing program. Note you can't have more then 16 colors on default.

Here is my creation:

<p align="center">
  <img src="https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/Weapon%20edit%20tutorial/razer%20blade.png" height=200/>
  <img src="https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/Weapon%20edit%20tutorial/razer%20blade%20marked.png" height=200/>
</p>

As you can see I made a second version with some special colors. I will use them to hide parts of the weapon. 

To import the image, open the right click menu, click "Import sheet as color" and select your image. Afterwards two dialogs will pop up, click "Ok" and "Yes" on both. 

<p align="center">
  <img src="https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/Weapon%20edit%20tutorial/Import_as_color.png"/>
</p>


If your import has strange colors, then make sure you habe a sprite selected with a "Colortable ID" of 0 (or just change it to 0).

### 4. Edit Colortable 

Now you can start editing the colors, for this open the "Colortable view" under "View" > "Colortable view". This view displayed all the colors that can be used by the sprites. The colors are orgenized into sets, each 16 colors in size (a set is highlighted on hover). Each set corresponds to a "Colortable ID", means the first set has a Colortable ID of 0, the second of 1 and so on. To change a color with a colorpicker, you just click on a tile. You can also copy and paste a set.

<p align="center">
  <img src="https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/Weapon%20edit%20tutorial/Paste%20set.png"/>
</p>

Use this tool to adjust the colors as you see fit. In my case, in the first colortable I made the marked the colors transparent to make the sword appear smaller. In the others I just recolored it:
<p align="center">
  <img src="https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/Weapon%20edit%20tutorial/my%20result.png" height=200/>
</p>

### 5. Export

Now just export it as .SH an replace the file using the File Manager.


