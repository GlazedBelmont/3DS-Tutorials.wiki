# Guide sur le AP Patching
> De: GlaZed_Belmont

Bonjour, dans ce tutoriel, vous allez apprendre comment patcher une rom de Nintendo DS pour qu'elles soient jouables dans TWiLightMenu++.Ce guide va vous guider à travers dumper votre cartouche et patcher la rom.

**Ce que vous aurez besoin:**
* Une 3DS hackée sous Luma avec [GodMode9](https://github.com/d0k3/GodMode9/releases/tag/v1.8.0) (`GodMode9.firm` dans `luma/payloads`)  
*  Des cartouches de jeux DS ou DSi Enhanced games. Cliquez [ici](https://i.imgur.com/6xiiUdM.png) pour vous aider à identifier le type de cartouche.
* [DS-Scene Rom Tool](https://mega.nz/#!3cp0EKYA!nagGGknXfE_kLqtdipeVzD0AzBiNlIH_7qOj7FaRyo0)
* (Facultatif) [xDelta Patcher](https://www.romhacking.net/utilities/598/) 
***

**Cliquez [ici](https://docs.google.com/spreadsheets/d/1LRTkXOUXraTMjg1eedz_f7b5jiuyMv2x6e_jY_nyHSc/edit?usp=drivesdk) pour voir si votre jeu nécessite d'être AP Patché**
***

__Veuillez noter que si vous avez déja dumpé votre cartouche dans un format non-trimmé, vous pouvez sauter la Section I.__

### Section I: Dumping

1. Allumez votre console 3DS en maintenant le bouton Start enfoncé pour aller dans GodMode9.
> Si GodMode9 1.8.0 reste a l'écran titre, à des écrans vides ou ne allume pas tout simplement. Faites une copie de `GodMode9.firm` et renommez cette copie en ce que vous voulez, après cela, vous aurez __deux__ fichiers terminant par .firm dans `luma/payloads`.

![](https://i.imgur.com/feXDLre.png?1)


2. Naviguez sur `[C:] GAMECART` et appuyez sur A

![](https://i.imgur.com/9OrCm6U.png?1) 

 **Vous allez voir 2 fichiers (`trim.nds` and `.nds`)**

3. Allez sur le fichier `.nds` __NOT your `.trim.nds`__, if you continue this guide with the trimmed rom, **you will not be able to ap patch your rom due to the software not recognizing it correctly**  and press A on it.

![](https://i.imgur.com/1MuuiOj.png?1)

4. Press A on `Copy to gm9/out`

![](https://i.imgur.com/DwTEzmF.png)

5. Your rom will now be in `SD:/gm9/out`

### Section II: Patching

1. Find your rom in `SD:/gm9/out`

![](https://i.imgur.com/FnrzBpS.png)

> if you planned to use your sd card at the same time, you can move your rom onto your PC but for the sake of simplicity, I'll keep it there.

2. Extract the contents of the 7z of DS-Scene (since the files aren't in a folder, I'd say you make a new folder for them so you dont mix the files with your other stuff.)

![](https://i.imgur.com/Xi8HXzT.png)

3. Go to the folder you've extracted the contents to and double click `DS-Scene Rom Tool.exe`

![](https://i.imgur.com/w1opT2S.png)

4. You will now be in DS-Scene. **DO NOT UPDATE THE AP DATABASE** , that will download an outdated version and some games wont be supported anymore.

![](https://i.imgur.com/0xcnMdd.png?2)

5. Click `File -> Open File...` and select the rom that you've dumped.

![](https://i.imgur.com/JgOFCVa.png)

***
### Note that the other steps will vary depending if your game has an ap patch available in DS-Scene's database.
***

#### If it is supported by DS-Scene:
> There would be a ![](https://i.imgur.com/PAZJLJ1t.png) on the `AP Patch` tab.

1. Move to the `Export` tab.

![](https://i.imgur.com/wehPJLQm.png)

2. (Optional) Enable `Trim Garbage` and then  `Safe Trim` so the rom will be trimmed in size and be AP patched.

![](https://i.imgur.com/zBZV8qG.png)

3. **Make sure `Apply AP Patch` is enabled.**

![](https://i.imgur.com/HuRB3DR.png)

4. Don't change the `Repack Options` 
>`No repack (.nds|.3ds)` by default)

![](https://i.imgur.com/XrXm2gw.png)

5. Click on `Export Rom`, select where you want to save your rom and click `Save`

6. Your rom has been AP patched and optionally trimmed.

***
#### If it isn't supported by DS-Scene:
> By clicking on the `AP Patch` tab, you would see this: 

![](https://i.imgur.com/ondhNcgm.png)

1. Download the [xDelta Patcher](https://www.romhacking.net/utilities/598/).


2. Check if there is a patch for your rom [there](https://www.odrive.com/s/8443cc3a-862e-41d7-b064-09378f79f6b3-5965a89a)

If there is one, continue to step 3.

If there isn't one, then either your rom does not need to be AP patched or no patches have been found for your gamr/region. For both of those options, you cannot continue this guide.


3. Open the `xdeltaUI.exe` , select your .xdelta patch that you got from the odrive, select your rom and select where you want the patched rom to be saved.

> **DO NOT OVERWRITE YOUR ORIGINAL ROM**

If you get any type of errors, please verify that you are using the right patch for your game and region.

4. If the patching succeeds, your rom has been AP patched.
***

### Acknowledgements

Thanks to [RandalHoffman#0687](https://github.com/MechanicalDragon0687) for giving me the task to do this guide.

props to crc gang
***
_~_ ![](https://i.imgur.com/s2O6pJd.png) _GlaZed_Belmont_
