# Work in Progress




# How to extract ROMs from _Ultimate NES Remix_


![](https://i.imgur.com/k8LbKCj.jpg)

Hi, in this tutorial, I'll show you how to extract the games in _Ultimate NES Remix_ and convert them to make them playable on an emulator.

Firstly, here's the list of the games we will be extracting:
- Balloon Fight
- Donkey Kong
- Donkey Kong Jr.
- Dr. Mario
- Excitebike
- Kid Icarus
- Kirby's Adventure
- Mario Bros.
- Metroid
- Punch-Out!!
- Super Mario Bros.
- ~~Super Mario Bros.: The Lost Levels~~
- Super Mario Bros. 2
- Super Mario Bros. 3
- The Legend of Zelda
- Zelda II: The Adventure of Link 

**So, before we start, you will need this:**
- A 3ds console with CFW (Luma)
- Access to an hex editor (HxD or Godmode9)
- A cartridge of Ultimate NES Remix
***

**Section I** : **Dumping the roms**

1) First, open Godmode9 by booting the console while holding the Start button (or the button you've assigned it to)

2) Navigate to `[C:] GAMERCART`, and press A

3) Hover the `.trim.3ds` and press A

4) Press A on `NCSD image options...` and then press A on `Mount image to drive`

5) Press A when asked to enter the path

6) Now, we are inside the gamecart's rom, you will see multiple things including a directory called `content0.game`, press A on that one

7) Press A on the `romfs` directory

8) Press A on the `emu` directory

9) Hover the `rom` directory and press A on it

10) Press A on `Copy to 0:/gm9/out`

**Section II : Editing the roms**

So, let me give you a bit of context before continuing with the guide, the roms we just extracted aren't playable in an emulator currently. Why, you may ask? Because they aren't using the correct header. They have a TNES header, and we need them to be using an INES header.

Normally, this would require quite a lot of research but don't worry, I have converted all the possible roms for you and prepared a list of the bytes you would have to edit.

## DISCLAIMER

**Some roms will not work even if you give them an INES header because they are FDS (Famicom Disk System) roms.**

This includes:
- ICARUS
- METROID
- SMB2 (Lost Levels)
- ZELDA2 (Adventure of Link)

Those are the filenames of the files inside the `rom` folder we just dumped.

***
 
**Section II : Fixing the header**

Oh boy, that's the tricky part.
For the sake of simplicity, I'll be using GM9's hex editor for my examples.

So, here's the list of the INES headers that I've discovered:

