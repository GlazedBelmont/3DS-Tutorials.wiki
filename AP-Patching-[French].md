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

3. Allez sur le fichier `.nds` et __non le ficher `.trim.nds`__, si vous continuez ce guide avec une rom trimmée, **vous serez incapable de patcher votre rom correctement.**  et appuyez sur A.

![](https://i.imgur.com/1MuuiOj.png?1)

4. Appuyez sur A sur `Copy to gm9/out`

![](https://i.imgur.com/DwTEzmF.png)

5. Votre rom sera dans `SD:/gm9/out`

### Section II: Patching

1. Trouvez votre rom dans `SD:/gm9/out`

![](https://i.imgur.com/FnrzBpS.png)

> Si vous planifiez utiliser votre carte SD en meme temps, vouz pouvez deplacer votre rom sur votre ordinateur mais je vais laisser la rom là où elle est.

2. Décompressez le contenu du 7z de DS-Scene (étant donné que les fichiers ne sont pas dans un dossier, je vous conseille d'en faire un nouveau)

![](https://i.imgur.com/Xi8HXzT.png)

3. Allez dans le dossier où vous avez décompressé le contenu et cliquez deux fois sur `DS-Scene Rom Tool.exe`

![](https://i.imgur.com/w1opT2S.png)

4. Vous serez désormais dans DS-Scene **NE METTEZ PAS LA AP DATABASE À JOUR** , cela téléchargera une version obsolète et beaucoup de jeux ne seront plus supportés.

![](https://i.imgur.com/0xcnMdd.png?2)

5. Cliquez `File -> Open File...` et sélectionnez la rom que vous avez dumpée.

![](https://i.imgur.com/JgOFCVa.png)

***
### Veuillez notez que les étapes suivantes varient dépendamment si votre jeu est supporté par DS-Scene.
***

#### Si il est supporté par DS-Scene:
> Il y aura un ![](https://i.imgur.com/PAZJLJ1t.png) sur la fenêtre `AP Patch`.

1. Allez dans la fenêtre `Export`.

![](https://i.imgur.com/wehPJLQm.png)

2. (Facultatif mais très recommandé) Activez `Trim Garbage` et sélectionner `Safe Trim` pour que la rom soit trimmée en plus d'être patchée. 

![](https://i.imgur.com/zBZV8qG.png)

3. **Verifiez que `Apply AP Patch` est activé.**

![](https://i.imgur.com/HuRB3DR.png)

4. Ne touchez pas à `Repack Options` 
>`No repack (.nds|.3ds)` par défaut)

![](https://i.imgur.com/XrXm2gw.png)

5. Cliquez sur `Export Rom`, sélectionnez où vous voulez sauvegarder la rom et cliquez `Save`

6. Votre rom est maintenant AP patchée et obtionnelement trimmée.

***
#### Si il n'est pas supporté par DS-Scene:
> En cliquant sur la fenêtre `AP Patch`, you devriez voir ceci: 

![](https://i.imgur.com/ondhNcgm.png)

1. Téléchargez [xDelta Patcher](https://www.romhacking.net/utilities/598/).


2. Trouver un patch pour votre jeu [ici](https://www.odrive.com/s/8443cc3a-862e-41d7-b064-09378f79f6b3-5965a89a)

Si vous en trouvez un, continuez vers l'étape 3.

Si vous n'en trouvez pas un, soit votre rom n'a pas besoin d'être AP patchée ou aucun patchs n'existe pour votre jeu/région, Pour ces deux options, vous ne pouvez pas continuer ce guide.


3. Ouvrez le `xdeltaUI.exe` , sélectionnez votre patch .xdelta que vous avez eu avec le lien du haut, sélectionnez votre rom et sélectionnez où vous voulez sauvegarder la rom patchée.

> **NE SUPPRIMEZ PAS VOTRE ROM ORIGINALE**

Si vous avez des erreurs, vérifiez quevous utilisez le bon patch pour votre jeu et région. 

4. Si le patching est fini, votre rom est maintenant AP patchée.
***

### Remerciements 

Merci à[RandalHoffman#0687](https://github.com/MechanicalDragon0687) pour m'avoir donné la tâche de faire ce guide.

props to crc gang
***
_~_ ![](https://i.imgur.com/s2O6pJd.png) _GlaZed_Belmont_
