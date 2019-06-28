# AP-Patching Tutorial
> By: GlaZed_Belmont


Hi, in this tutorial, you will learn how to patch nds roms to make them playable in Twilightmenu++. This guide will guide you through dumping your cart to ap patch the rom.

**What you will need**
* A hacked 3DS with Luma with [Godmode9](https://github.com/d0k3/GodMode9/releases/tag/v1.8.0) (`Godmode9.firm` in `luma/payloads`)  
*  DS or DSi enhanced game cartridges. Click [here](https://i.imgur.com/6xiiUdMl.png) to help identify which type the cart is.
* [DS-Scene Rom Tool](https://mega.nz/#!3cp0EKYA!nagGGknXfE_kLqtdipeVzD0AzBiNlIH_7qOj7FaRyo0)
* (Optional) [xDelta Patcher](https://sourceforge.net/projects/xdelta3-gui/files/latest/download) 
***

__Note that you can skip Section I if you've already dumped your cart to an untrimmed format__

### Section I: Dumping

1. Boot your 3DS console while holding the Start button to boot into Godmode9
> If Godmode9 1.8.0 hangs to a splash screen, has blank screen(s), or its just not booting at all, make a copy of the `Godmode9.firm` and rename this copy to whatever you'd like, so after that, you will have __two__ .firm files in `luma/payloads`

![](https://i.imgur.com/feXDLre.png?1)


2. Navigate over `[C:] GAMECART` and press A on it

![](https://i.imgur.com/9OrCm6U.png?1) 

 **You will most likely be seeing 2 files (`trim.nds` and `.nds`)**

3. Hover your `.nds` __NOT your `.trim.nds`__, if you continue this guide with the trimmed rom, **you will not be able to ap patch your rom due to the software not recognizing it correctly**  and press A on it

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

4. You will now be in DS-Scene. First thing that I'd recommend would be to go and check for updates for the AP Database.

![](https://i.imgur.com/0xcnMdd.png?2)

5. Click `File -> Open File...` and select the rom that you've dumped.

![](https://i.imgur.com/JgOFCVa.png)

***
### Note that the other steps will vary depending if your game has an ap patch available in DS-Scene's database.
***
