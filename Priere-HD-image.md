### Description
This mod replaces the low res Priere art with a HD version.

*Preview:*
![preview](http://images.akamai.steamusercontent.com/ugc/251464760140927993/67EA634A961F8392F7401799789D860F04CB6648/?interpolation=lanczos-none&output-format=jpeg&output-quality=95&fit=inside|1024:577&composite-to%3D%2A%2C%2A%7C1024%3A577&background-color=black)

### Downlaod
https://dl.dropboxusercontent.com/u/33065226/disgaea/mods/priere%20image%20HD/priere%20image%20HD.zip

### Install
1. [Get the 'Unofficial tools for Disgaea PC'](https://github.com/ProgSys/pg_disatools) and start the File Manager.
2. Navigate to 'Steam\SteamApps\common\Disgaea PC'.
3. Make a backup copy of 'SUBDATA.DAT' in case something goes wrong or you want to remove the mod.
4. Open 'SUBDATA.DAT' and decompress START.DAT to any target folder.
5. Afterwards open the decompressed START.DAT and extract ANM00.DAT.
![img](https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/Laharl%20blink%20tutorial/extract%20Laharl.png)
**(just not LAHARL.SH but 4013_FILE.SH)**
6. Open 'ANM00.DAT', replace '4013_FILE.SH' with the given file and hit save.
![img](https://raw.githubusercontent.com/ProgSys/pg_disatools/master/images/HD%20sprite%20tutorial/replace_old.png)
**(again not PLEINAIR.SH but 4013_FILE.SH, I am too lazy to make new images 😀 )**
7. Now everything backwards, open 'START.DAT', replace 'ANM00.DAT' with your new version and save. 
8. At last open 'SUBDATA.DAT', replace 'START.DAT' and save. You **don't** need to compress 'START.DAT' back, the game works fine with decompressed files.

If correctly done it should display the HD version ingame.

### Uninstall
* Version A: Navigate to 'Steam\SteamApps\common\Disgaea PC' and replace 'SUBDATA.DAT' with your backup.
* Version B: In steam ['Verify Integrity of Game Cache'](https://support.steampowered.com/kb_article.php?ref=2037-QEUH-3335&l=english) of 'Disgaea PC' to redownload the original files.
	 
