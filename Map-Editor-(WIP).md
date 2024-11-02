# Development release

(Can be very buggy and unstable! Use with care.)

**Releases**:
### [**Disa Map Editor V0.2.7 alpha**](https://www.dropbox.com/scl/fi/5s6jczy9vfcwrjd1mg2z2/Disa-Map-Editor-v0.2.7-alpha.zip?rlkey=ybhkej2o7bxf0zad7k95pehh6&dl=0)

All feedback is appreciated! Be it here or on [Requiem Discord server](https://discord.gg/kYkEBXdD).

**Known Problems:*
* When importing a new PNG texture and selecting DXT1 or DXT5 compression, the process can take a very long time for a big image. Reason is that my compression algorithm is total garbage.
* Saving new assets can sometimes corrupt the mpp file

## Install/Uninstall

### Install

1. Download zip and unpack it
2. Run `Disa Map Editor.exe`
3. If you are missing Dll's then you might need to also install [Microsoft Visual C++ Redistributable 2022](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170) (Many games install it in the background so you may have it already)
4. On first start up the Map Editor will ask you to open the `dis1_st.exe`
5. You can find it's location in `Steam`->`Right clicking the game tile`->`Manage`->`Browse Local Files`
6. Press confirm, it will modify the exe and unzip all necessary files into the directory


### Uninstall

Sadly the only way right now is to delete everything except `SAVEDATA` and `Verify integrity of game files` in Steam

## Basic rundown on how to create a new campaign

1. In the overview press the **Plus** button in the top toolbar to create a new campaign
* It will ask you for a name. Note, this name will be used to create a **zip file** under `mod\CustomCampaigns` so choose a name as unique as possible to reduce naming conflicts if you plan to share your campaign with others
2. It will first open the **settings** tab, where you can enter all your basic information 
* Here you can also add a **preview** and **background image**, by simply right clicking into the tile and then selecting import image
3. Next navigate to the **Dungeons** tab, via the toolbar buttons at the top center
4. Press the **Plus** button in the top toolbar to create a new map
5. A setup window will open. In it you need to enter a unique name and select one of the starter styles
6. Once the map it added via **Confirm**, click the new tile to open it
7. Press **Edit** in the toolbar to start editing 
* Navigation in the 3D view is done via **WASD**, camera is rotated with the right mouse button 
* Middle mouse button will pan the view, while scroll wheel will zoom
* Selection is performed with the left mouse button. Holding **Shift** allows you to select multiple items
* Pressing **Delete** on your Keyboard will delete your selection
8. That's it for a basic rundown. The different editing modes should be mostly self explanatory, but here are still some tips:
* Don't forget to **save often**. There is no autosave.
* To change textures or add new geometry (model) you need to press the brush icon inside the **assets window** while being in the correct editing mode.
* For now, to share your creations with others they first need to run the map editor once. Then they just need to copy your campaign **zip file** into `mod\CustomCampaigns`. After that they can select your map in game at the portal lady
* Feature requests I recommend to post here. While questions are welcome here or on [Requiem Discord server](https://discord.gg/kYkEBXdD). Please note I sometimes have long streaks where I don't read anything, so if you are unlucky it can take a while before you hear anything back from me. 


