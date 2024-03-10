Klicke Sie auf die Flagge, um die deutsche Beschreibung zu lesen: 

[🇩🇪](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/wiki/Guides#deutsch-)

# English 🇬🇧 
## Quick Guide (not recommended)
1. **Download:** Get the latest [release version ](https://github.com/Incrementis/IEEE-Player-Character-Voice-Installer-/releases)[of IEEE PCVI](https://github.com/Incrementis/IEEE-Player-Character-Voice-Installer-/releases)

2. **Extract:** Unzip the file.

3. **Sound Files:** Copy the sound files for your desired language (e.g., for German, copy to `IEEE-Player-Character-Voice-Installer-<version>\vox\de_DE`, for English, copy to `IEEE-Player-Character-Voice-Installer-<version>\vox\en_US`). Supported soundsets are listed here  
[BGEE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE/charsnd2DA_SLOTS.pdf), 
[SoD](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/SoD/charsnd2DA_SLOTS.pdf), 
[IWDEE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/IWDEE/charsnd2DA_SLOTS.pdf), 
[BG2EE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE2/charsnd2DA_SLOTS.pdf) 
(or in the detailed guide).


**Editing `Create_and_Distribute.bat`:**
1. **Open:** Use a text editor (e.g. [Notepad++](https://notepad-plus-plus.org/downloads/)) to open `Create_and_Distribute.bat`.

2. **Base Name:** Change `Set soundsetName[0]=!_DEMO` to match the base name of your sound files (e.g., if files start with `myName<postfix>`, replace with `myName`). If you have multiple base names, add more lines like `Set soundsetName[x]=<name>`, ensuring unique and non-overlapping names (max 6 characters).

3. **Language:** Change `Set languages[0]=en_US` to your desired language code (e.g., `de_DE` for German). If offering both English and German, add `Set languages[1]=de_DE` below.

4. **Customization Text:** Change `Set en_US[0]=!_Demo(Complete):Female Robot` to the desired display name in the customization menu (e.g. `Set en_US[0]=MyVoice:Warrior`). Use Set `de_DE[y]` for German names (y is an index number for the array.).
 
5. **Save:** Save changes to `Create_and_Distribute.bat`.


**Building the Mod:**
1. **Run Script:** Double-click Create_and_Distribute.bat to process sound files and generate WeiDU code.

2. **Edit `InitAllSlotNumbers.tpa`:** In relevant language folders (e.g., `IEEE-Player-Character-Voice-Installer-<version>\de_DE`), replace `TODOs` in `InitAllSlotNumbers.tpa` with sound file descriptions according to the comments. Save the file.

3. **Save:** Save changes to `InitAllSlotNumbers.tpa`.
       
4. **Edit `!_moduleNames.tra`:** In the same folders, change `@1=~Mod-Name~` in 
!_moduleNames.tra to your chosen mod name (e.g., `@1=~My_Voice_Collection~`). Save the file.
5. **Save:** Save changes to `!_moduleNames.tra`.

6. **Open:** Open `setup-Your_Mod_Name.tp2` in a text editor.

7. **Information:** Edit the `Information` section with your desired mod details.

8. **Language:** If offering only one language, delete the unused `Languages` area. Keep both if offering multiple languages.

9. **Save:** Save changes to `setup-Your_Mod_Name.tp2`.


**Finalizing the Mod:**
1. **Rename:** Rename `setup-Your_Mod_Name.tp2` to your chosen mod name (e.g. `setup-My_Custom_Voices.tp2`).

2. **Rename Folder:** Rename the `IEEE-Player-Character-Voice-Installer-<version>` folder to your desired mod name.

3. **Rename Executable:** Rename `setup-Your_Mod_Name.exe` to a fitting name (e.g., `setup-My_Custom_Voices.exe`).

4. **Delete Unneeded Files:** Delete the following files:
* `Create_and_Distribute.bat`
* `You can delete this file.txt` in: 
   * ...\vox\en_US\wav
   * ...\vox\en_US\sound
   * ...\vox\de_DE\wav
   * ...\vox\de_DE\sound
* `README.md`
* You can delete every file in the `guide` folder and replace it with your own guide(s) 

**Note:** This quick guide assumes basic familiarity with modding tools and concepts, particularly the WeiDU installer.



## Detailed Guide (recommended)
### What is IEEE PCVI?
_IEEE PCVI_, short for "_Infinity Engine Enhanced Edition Player-Character-Voice-Installer_", is a system designed to install pre-recorded sound files into Infinity Engine games. However, it excludes Planescape Torment Enhanced Edition as its main character already has a unique voice. The games which are supported, are:
* _BGEE_ (Baldur’s Gate Enhanced Edition)
* _SoD_ (Siege of Dragonspear)
* _IWDEE_ (Icewind Dale Enhanced Edition)
* _BG2EE_ (Baldur’s Gate 2 Enhanced Edition)

**Image:** Sound customization menues (BGEE2, BGEE, SoD, IWDEE)
![Missing Figure1](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure1.png)


#### Key Features
* Installs pre-made sound files for player character voices.It is capable of installing WAV and
[OGG sound files](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/issues/6#issuecomment-1979658895). This renames OGG file extensions to WAV file extensions.
* Optionally scans "_dialog.tlk_" with the installed soundset and automatically repairs any incompatible "_strref_" entries, ensuring seamless integration with the selected voice pack.
* Serves as a template for creating custom player character voice sets.
* Requires minimal coding knowledge


#### Supported Soundslots
_IEEE PCVI_ mainly targets soundslots used by the original Infinity Engine games in their selectable voice sets within the character customization menu.

It uses the [unofficial soundset convention](https://www.gibberlings3.net/forums/topic/34560-adding-soundsets-to-the-ees-using-the-ee-soundset-tool/) for advanced sound slots, ensuring compatibility with sound files developed under this standard.

If you are interested installing more voice lines for the player character, an alternative system is the [soundset installation tool](https://github.com/Gibberlings3/EE_soundset_tool).

The supported sound slots as a list for the individual games are marked with postfix and their meaning can be found in the “_**guides**_” folder or online:

| Postfixes  ||
| ---------- |-|
|b           | l_
|c           | i
|d           | j
|a           | k
|8           | 0_
|9           | 1_
|g_          | 2_
|h_          | 3_
|l           | W
|m           | z
|e           | 1
|n           | 2
|o           | 3
|p           | 4
|q           | 5
|r           | 6
|f           | 7
|g           | s
|h           | t
|0           | u
|k_          | v


* [BG:EE (Baldur's Gate:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE/charsnd2DA_SLOTS.pdf)
* [SoD (Siege of Dragonspear)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/SoD/charsnd2DA_SLOTS.pdf)
* [BG2:EE (Baldur's Gate 2:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE2/charsnd2DA_SLOTS.pdf)
* [IWD:EE (Icewind Dale:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/IWDEE/charsnd2DA_SLOTS.pdf)

### How to use IEEE PCVI
#### 1. Download
* Get the [latest version](https://github.com/Incrementis/IEEE-Player-Character-Voice-Installer-/releases) of the installer. (See example in next image below)
* You'll find it as a file named `IEEE-Player-Character-Voice-Installer--<version>.zip`.

![Missing Figure2](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure2.png)


#### 2. Unzip
* Extract the contents of the zip file.
* Inside, you'll find a folder with the same name as the zip file (as an example, see next image below).

![Missing Figure3](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure3.png)

#### 3. Verify Contents
* Open the extracted folder. It should at least contain the files shown in next image below. These are the most important ones as IEEE PCVI would not function properly without them. If there are additional files and folders not shown in next image below, they were most likely added later and should not affect functionality. It should be safe to delete these added files and folders.

![Missing Figure4](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure4.png)

#### 4. Renaming Character Voice Sound Files
To customize voice sound files, you'll need to rename them using a base name and a postfix.

##### 4.1 Base Name
* Choose a unique base name (maximum 6 characters) for each selectable voice in the game's sound customization menu.
* **Example:** `!_DEMO` for the custom character voice.

##### 4.2 Postfix
* Add a postfix to the base name to define specific sound files.
* **Example:** `!_DEMOb` for the sound played when selecting the custom character as party leader.

**Naming Rules:**
Base names cannot be subsets of other base names. Here follows an example:

Basename 1 | Basename 2 | Condition
---------- | ---------- | ---------
!_DEMO     | !_D        | Not Allowed, !_D is a subset of !_DEMO
!_DEMO     | !_DU       | Allowed !_DU is not a subset of !_DEMO

The reason for this restriction is to prevent [duplication](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/issues/1#issuecomment-1774173620) in the game's sound customization menu.

#### 5. Moving and Organizing Sound Files
##### 5.1 Copy Files 
* Once you've renamed your sound files, move them to the appropriate language folder within the  `...\vox` directory.
* **Example:** German files go to `...\vox\de_DE`, English files go to `...\vox\en_US` (see next image below for a visual example).

![Missing Figure5](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure5.png)

##### 5.2 Automatic Distribution
The script handles distributing files to `sound` and `wav` subfolders within each language folder.
* **sound:** Files with official postfixes.
* **wav:** Files with unofficial postfixes.
* **Code:** The script also generates new WeiDU code files for further integration.

Before proceeding, you need to edit the `Create_and_Distribute.bat` file:
1. Use a code editor like [Notepad++](https://notepad-plus-plus.org/downloads/) to open the file.
2. Find the section labeled `INIT Soundset File Names` (see next image below for an example).

![Missing Figure6](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure6.png)

3. Replace `!_DEMO` with your desired base name.
4. For multiple base names, add additional lines following the format `Set soundsetName[x]=<base name>`, where x is the index number (1 for the second name, etc.). Refer to next image below for an example of how the configuration should look with two base names.

![Missing Figure7](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure7.png)

5. Find the section labeled `INIT Languages` (see next image below for an example).

![Missing Figure8](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure8.png)

6. Replace en_US with your desired language code. For example, use de_DE for German. If your custom voices support multiple languages, add new lines below the first one following the same format `Set languages[x]=<language code>` where x is the index number starting from 1 for the second language. 
For example(see next image below), to add German, you would include the line `Set languages[1]=de_DE`.

![Missing Figure9](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure9.png)

7. Refer to the `README.md` file or [online resources](https://github.com/Incrementis/IEEE-Player-Character-Voice-Installer-/blob/main/README.md) for a list of supported languages.

8. Find the section labeled `INIT Soundset Custom Names` (see next image below for an example).

![Missing Figure10](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure10.png)

9. This section explains how to define the names displayed for your custom voices in the character customization menu (see next image below for an example with two voices).

![Missing Figure11](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure11.png)

10. Use the following format to set custom voice names for each language:

`Set <language code>[x]=<custom voice name>`
* `<language code>`: Replace with the appropriate code (e.g., `en_US` for English, `de_DE` for German).
* `x`: The index value representing the voice number in the menu (0 for the first, 1 for the second, etc.).
* `<custom voice name>`: The desired name for the voice in that language.

11. Refer to next image below for an example of how to configure names for two custom voices in both English and German.

![Missing Figure12](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure12.png)

* The index value x starts at 0 and increments by 1 for each voice within a language.
* Ensure the number of voice names matches the number of custom voices you have created.

12. Save changes to `Create_and_Distribute.bat`.


#### 6. Building the Mod
##### 6.1 Generate WeiDU Code and Edit Voice Prompts
1. Double-click `Create_and_Distribute.bat` to process sound files and generate WeiDU code.

2. Depending on your script configuration, you'll find two `.tpa` files(see next image below) in the relevant language folder (e.g., `de_DE` or `en_US`).

![Missing Figure13](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure13.png)

3. Open `InitVoxArrays.tpa` with a code editor like Notepad++. (Next image below shows an example of its content.)

![Missing Figure14](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure14.png)

4. For each line containing `~TODO~`, enter the text you want your custom voice to speak. For example, replace `OUTER_SPRINT ~Texts0~ ~Yes, I will do as you say!~` with your desired phrase.

5. Look for comments starting with `//...` to understand what kind of text is expected for each line. These comments often mention the sound file name (including base name and postfix) and provide context (e.g., "**Selected 1**").

6. If you have sound files for more than one language, repeat steps 3-5 for each generated `InitVoxArrays.tpa` file in the respective language folder.

7. Refer to the provided links ( 
[BGEE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE/charsnd2DA_SLOTS.pdf), 
[SoD](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/SoD/charsnd2DA_SLOTS.pdf), 
[IWDEE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/IWDEE/charsnd2DA_SLOTS.pdf), 
[BG2EE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE2/charsnd2DA_SLOTS.pdf)) 
or the postfix tables in the `guide` folder for more information about sound files.

8. Save changes to `!_moduleNames.tra`.

9. In the same folders, change `@1=~Mod-Name~` in `!_moduleNames.tra` to your chosen mod name (e.g., `@1=~My_Voice_Collection~`). Next image below shows the path and the files content.

![Missing Figure15](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure15.png)

10. Save changes to `!_moduleNames.tra`.

11. Open `setup-Your_Mod_Name.tp2` in a text editor.

12. Edit the `Information` section with your desired mod details(See next image below).

![Missing Figure16](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure16.png)

* _A:_ This is the mod name. A backup is saved here.
* _B:_ Your name and contact details come here
* _C:_ The version number of your mod

13. If offering only one language, delete the unused `Languages` area. 
Keep all the ones you need if offering multiple languages. 
See next image below for language areas(e.g., delete A or B or keep them both).

![Missing Figure17](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure17.png)

14. Save changes to `setup-Your_Mod_Name.tp2`.


#### 7. Finalizing the Mod
1. Rename `setup-Your_Mod_Name.tp2` to your chosen mod name 

2. (e.g. `setup-My_Custom_Voices.tp2`).

3.  Rename the `IEEE-Player-Character-Voice-Installer-<version>` folder to your desired mod name.

4.  Rename `setup-Your_Mod_Name.exe` to a fitting name (e.g., `setup-My_Custom_Voices.exe`).

5.  Delete the following files:
* `Create_and_Distribute.bat`
* `You can delete this file.txt` in: 
  * ...\vox\en_US\wav
  * ...\vox\en_US\sound
  * ...\vox\de_DE\wav
  * ...\vox\de_DE\sound
* `README.md`
* You can delete every file in the guide folder and replace it with your own guide(s) 

#### 8. Testing your Mod
##### 8.1 Installing Your Mod
* Move your entire mod folder (example in next image below) into your main game directory.
* Locate the file named `setup-Your_Mod_Name.exe` inside your copied mod folder (e.g., renamed in next image below to `setup-Demo_SoD.exe`). Copy this file directly into your main game directory and then run it. This will initiate the mod installation.

![Missing Figure18](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure18.png)

##### 8.2 TLK Repair (Optional)
This step is only required if you've manually edited text in `InitVoxArrays.tpa` outside of this guide (e.g., correcting typos). Skip it for your first installation (see example in next image below).

**Image:** _Press „n“ for not to repair_

![Missing Figure19](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure19.png)


##### 8.3 When to Apply TLK Repair
* You finished your mod and distributed it (e.g., on GitHub).
You later realize text needs fixing in `InitVoxArrays.tpa` due to accidental changes.

Applying `TLK Repair` will ONLY repair relevant text in your game's `dialog.tlk` file that matches your mod's sound file names. This prevents accidental changes and keeps `dialog.tlk` lean.

**Note:** Repairing a large `dialog.tlk` can take time. Expect longer times for bigger mods. (E.g., on my machine, repairing a MegaMod-sized `dialog.tlk` with nearly 700,000 entries took 3 minutes 40 seconds. 700,000 entries is seven times the size of BG2EE `dialog.tlk` entries..)

**_My System Specs (for reference):_**

**WeiDU:** Version 24900

**Operating System:** Microsoft Windows 11 Home

**System Manufacturer:** Acer

**Processor:** 12th Gen Intel(R) Core(TM) i7-12700F

**RAM:** 16 GB

**Congratulations!  You've reached the end of this guide.**










***
Click on the flag to read the English description: 

[🇬🇧](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/wiki/Guides#english-)


# Deutsch 🇩🇪
## Kurzanleitung (nicht empfohlen)
1. **Herunterladen:** Holen Sie sich die [neueste Version](https://github.com/Incrementis/IEEE-Player-Character-Voice-Installer-/releases) von IEEE PCVI.

2. **Extrahieren:** Entpacken Sie die Datei.

3. **Sounddateien:** Kopieren Sie die Sounddateien für Ihre gewünschte Sprache (z. B. für Deutsch kopieren Sie nach `IEEE-Player-Character-Voice-Installer-<version>\vox\de_DE`, für Englisch kopieren Sie nach `IEEE-Player-Character-Voice- Installer-<Version>\vox\en_US`). Unterstützte Soundsets sind hier 
[BGEE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE/charsnd2DA_SLOTS.pdf), 
[SoD](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/SoD/charsnd2DA_SLOTS.pdf), 
[IWDEE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/IWDEE/charsnd2DA_SLOTS.pdf), 
[BG2EE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE2/charsnd2DA_SLOTS.pdf) 
(oder in der ausführlichen Anleitung) aufgeführt.


**Bearbeiten von `Create_and_Distribute.bat`:**
1. Öffnen: Verwenden Sie einen Texteditor (e.g. [Notepad++](https://notepad-plus-plus.org/downloads/)), um `Create_and_Distribute.bat` zu öffnen.

2. **Basisname:** Ändern Sie `Set soundsetName[0]=!_DEMO` so, dass es mit dem Basisnamen Ihrer Sounddateien übereinstimmt (z. B. wenn Dateien mit `myName<postfix>` beginnen, ersetzen Sie sie durch `myName`). Wenn Sie mehrere Basisnamen haben, fügen Sie weitere Zeilen hinzu, z. B. `Set soundsetName[x]=<name>`, um sicherzustellen, dass die Namen eindeutig sind und sich nicht überschneiden (maximal 6 Zeichen).

3. **Sprache:** Ändern Sie `language[0]=en_US` auf den gewünschten Sprachcode (z. B. `de_DE` für Deutsch). Wenn Sie sowohl Englisch als auch Deutsch anbieten, fügen Sie unten `Set language[1]=de_DE` hinzu.

4. **Anpassungstext:** Ändern Sie `Set en_US[0]=!_Demo(Complete):Female Robot` auf den gewünschten Anzeigenamen im Anpassungsmenü (z. B. `Set en_US[0]=MyVoice:Warrior`). Verwenden Sie `Set de_DE[y]` für deutsche Namen (y ist eine Indexnummer für das Array.).
 
5. **Speichern:** Änderungen an `Create_and_Distribute.bat` speichern.


**Den Mod bauen:**
1. **Skript ausführen:** Doppelklicken Sie auf `Create_and_Distribute.bat`, um Sounddateien zu verteilen und WeiDU-Code zu generieren.

2. **Bearbeiten Sie `InitAllSlotNumbers.tpa`:** Ersetzen Sie in relevanten Sprachordnern (z. B. `IEEE-Player-Character-Voice-Installer-<version>\de_DE`) `TODOs` in `InitAllSlotNumbers.tpa` durch Sounddateibeschreibungen gemäß den Kommentaren. Speichern Sie die Datei.

3. **Speichern:** Änderungen an `InitAllSlotNumbers.tpa` speichern.
       
4. **Bearbeiten Sie `!_moduleNames.tra`:** Ändern Sie in denselben Ordnern `@1=~Mod-Name~` in `!_moduleNames.tra` zu Ihrem gewählten Mod-Namen (z. B. `@1=~My_Voice_Collection~`). 

5. **Speichern:** Änderungen an `!_moduleNames.tra` speichern.

6. **Öffnen:** Öffnen Sie `setup-Ihr_Mod_Name.tp2` in einem Texteditor.

7. **Informationen:** Bearbeiten Sie den Abschnitt `Information` mit den gewünschten Mod-Details.

8. **Sprache:** Wenn Sie nur eine Sprache anbieten, löschen Sie den nicht verwendeten Bereich `Languages`. Behalten Sie beide bei, wenn Sie mehrere Sprachen anbieten.

9. **Speichern:** Änderungen an `setup-Your_Mod_Name.tp2` speichern.


**Finalisierung des Mods:**
1. **Umbenennen:** Benennen Sie `setup-Ihr_Mod_Name.tp2` in den von Ihnen gewählten Mod-Namen um (z. B. `setup-My_Custom_Voices.tp2`).

2. **Ordner umbenennen:** Benennen Sie den Ordner I`EEE-Player-Character-Voice-Installer-<version>` in den gewünschten Mod-Namen um.

3. **Ausführbare Datei umbenennen:** Benennen Sie `setup-Your_Mod_Name.exe` in einen passenden Namen um (z. B. `setup-My_Custom_Voices.exe`).

4. **Nicht benötigte Dateien löschen** Löschen Sie die folgenden Dateien
* `Create_and_Distribute.bat`
* `You can delete this file.txt` in: 
   * ...\vox\en_US\wav
   * ...\vox\en_US\sound
   * ...\vox\de_DE\wav
   * ...\vox\de_DE\sound
* `README.md`
* Sie können jede Datei im `guide`-Ordner löschen und durch Ihre eigenen guides ersetzen

**Hinweis:** Diese Kurzanleitung setzt grundlegende Vertrautheit mit Modding-Tools und -Konzepten voraus, insbesondere mit dem WeiDU-Installationsprogramm.



## Detaillierte Anleitung (empfohlen)
### Was ist IEEE PCVI?
_IEEE PCVI_, ist die Abkürzung für „_Infinity Engine Enhanced Edition Player-Character-Voice-Installer_“, und ist ein System zur Installation vorab aufgezeichneter Sounddateien in Infinity Engine-Spielen. Allerdings ist die Planescape Torment Enhanced Edition ausgeschlossen, da die Hauptfigur bereits über eine einzigartige Stimme verfügt. Die unterstützten Spiele sind:
* _BGEE_ (Baldur’s Gate Enhanced Edition)
* _SoD_ (Siege of Dragonspear)
* _IWDEE_ (Icewind Dale Enhanced Edition)
* _BG2EE_ (Baldur’s Gate 2 Enhanced Edition)

**Image:** Soundanpassungsmenüs (BGEE2, BGEE, SoD, IWDEE)
![Missing Figure1](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure1.png)


#### Key Features
* Installiert vorgefertigte Sounddateien für die Stimmen der Spielercharaktere.Es ist in der
Lage, WAV- und [OGG-Sounddateien](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/issues/6#issuecomment-1979658895) zu installieren. Dabei werden OGGDateierweiterungen in WAV-Dateierweiterungen umbenannt.
* Scannt (optional) „_dialog.tlk_“ mit dem installierten Soundset und repariert automatisch alle inkompatiblen „_strref_“-Einträge, um eine nahtlose Integration mit dem ausgewählten Sprachpaket sicherzustellen.
* Dient als Template zum Erstellen benutzerdefinierter Stimmensätze für Spielercharaktere.
* Erfordert minimale/kaum Programmierkenntnisse


#### Unterstützte Soundslots
_IEEE PCVI_ zielt hauptsächlich auf Soundslots ab, die von den ursprünglichen Infinity Engine-Spielen in ihren auswählbaren Stimmensätzen im Charakteranpassungsmenü verwendet werden.

Es verwendet die [inoffizielle Soundset-Konvention](https://www.gibberlings3.net/forums/topic/34560-adding-soundsets-to-the-ees-using-the-ee-soundset-tool/) für erweiterte Sound-Slots und gewährleistet so die Kompatibilität mit Sounddateien, die nach diesem Standard entwickelt wurden.

Wenn Sie daran interessiert sind, erweiterte Soundsets für den Spielercharakter zu installieren, ist das [Soundset-Installationstool](https://github.com/Gibberlings3/EE_soundset_tool) ein alternatives System.

Die IEEE PCVI unterstützten Soundslots als Liste für die einzelnen Spiele sind mit Postfix gekennzeichnet und deren Bedeutung finden Sie im Ordner „_guides_“ oder online:

| Postfixes  ||
| ---------- |-|
|b           | l_
|c           | i
|d           | j
|a           | k
|8           | 0_
|9           | 1_
|g_          | 2_
|h_          | 3_
|l           | W
|m           | z
|e           | 1
|n           | 2
|o           | 3
|p           | 4
|q           | 5
|r           | 6
|f           | 7
|g           | s
|h           | t
|0           | u
|k_          | v


* [BG:EE (Baldur's Gate:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE/charsnd2DA_SLOTS.pdf)
* [SoD (Siege of Dragonspear)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/SoD/charsnd2DA_SLOTS.pdf)
* [BG2:EE (Baldur's Gate 2:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE2/charsnd2DA_SLOTS.pdf)
* [IWD:EE (Icewind Dale:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/IWDEE/charsnd2DA_SLOTS.pdf)

### So verwenden Sie IEEE PCVI
#### 1. Herunterladen
* Holen Sie sich [die neueste Version](https://github.com/Incrementis/IEEE-Player-Character-Voice-Installer-/releases) des Installationsprogramms (siehe Beispiel in Bild unten)
* Sie finden es als Datei mit dem Namen `IEEE-Player-Character-Voice-Installer--<version>.zip`.

![Missing Figure2](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure2.png)


#### 2. Entpacken
* Extrahieren Sie den Inhalt der ZIP-Datei.
* Darin finden Sie einen Ordner mit demselben Namen wie die ZIP-Datei (siehe Abb3 als Beispiel).

![Missing Figure3](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure3.png)

#### 3. Inhalt überprüfen
* Öffnen Sie den extrahierten Ordner. Es sollte mindestens die in im unteren Bild gezeigten Dateien enthalten. Dies sind die wichtigsten, da _IEEE PCVI_ ohne sie nicht ordnungsgemäß funktionieren würde. Wenn es zusätzliche Dateien und Ordner gibt, die im unteren Bild nicht angezeigt werden, wurden diese höchstwahrscheinlich später hinzugefügt und sollten die Funktionalität nicht beeinträchtigen. Es sollte sicher sein, diese hinzugefügten Dateien und Ordner zu löschen.

![Missing Figure4](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure4.png)

#### 4. Umbenennen von Charakter-Sprachsounddateien
Um Sprachsounddateien anzupassen, müssen Sie sie mit einem Basisnamen und einem Postfix umbenennen.

##### 4.1 Basisname
* Wählen Sie im Soundanpassungsmenü des Spiels für jede auswählbare Stimme einen eindeutigen Basisnamen (maximal 6 Zeichen).
* **Beispiel:** `!_DEMO` für die benutzerdefinierte Charakterstimme.

##### 4.2 Postfix
* Fügen Sie dem Basisnamen ein Postfix hinzu, um bestimmte Sounddateien zu definieren.
* **Beispiel:** `!_DEMOb` für den Sound, der abgespielt wird, wenn der benutzerdefinierte Charakter als Gruppenanführer ausgewählt wird.

**Benennungsregeln**
Basisnamen können keine Teilmengen anderer Basisnamen sein. Hier folgen Beispiele:

Basename 1 | Basename 2 | Condition
---------- | ---------- | ---------
!_DEMO     | !_D        | Nicht zulässig, !_D ist eine Teilmenge von !_DEMO
!_DEMO     | !_DU       | Zulässig, !_DU ist keine Teilmenge von !_DEMO

Der Grund für diese Einschränkung besteht darin, [Duplikate](https://github.com/Incrementis/IEEE-Audacity-Savefiles-for-Player-Character-/issues/1#issuecomment-1774173620) im Soundanpassungsmenü des Spiels zu verhindern.

#### 5. Sounddateien verschieben und organisieren
##### 5.1 Dateien kopieren 
* Nachdem Sie Ihre Sounddateien umbenannt haben, verschieben Sie sie in den entsprechenden Sprachordner im Verzeichnis `...\vox`.
* **Beispiel:** Deutsche Dateien gehen in den `...\vox\de_DE` Ordner, englische Dateien gehen in den `...\vox\en_US` Ordner(siehe Bild unten für ein visuelles Beispiel).

![Missing Figure5](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure5.png)

##### 5.2 Automatische Verteilung
Das Skript verwaltet die Verteilung von Dateien an `sound `und `wav` Unterordner in jedem Sprachordner.
* **Sound:** Dateien mit offiziellen Postfixes.
* **wav:** Dateien mit inoffiziellen Postfixes.
* **Code:** Das Skript generiert auch neue WeiDU-Codedateien für die weitere Integration.

Bevor Sie fortfahren, müssen Sie die Datei `Create_and_Distribute.bat` bearbeiten:
1. Verwenden Sie einen Code-Editor wie [Notepad++](https://notepad-plus-plus.org/downloads/) , um die Datei zu öffnen.
2. Suchen Sie den Abschnitt mit der Bezeichnung `INIT Soundset File Names` (siehe nächstes Bild für ein Beispiel).

![Missing Figure6](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure6.png)

3. Ersetzen Sie `!_DEMO` durch den gewünschten Basisnamen.

4. Fügen Sie für mehrere Basisnamen zusätzliche Zeilen hinzu, die dem Format folgen `Set soundsetName[x]=<base name>`, wobei x die Indexnummer ist (1 für den zweiten Namen usw.). 
Im unteren Bild finden Sie ein Beispiel dafür, wie die Konfiguration mit zwei Basisnamen aussehen sollte.

![Missing Figure7](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure7.png)

5. Suchen Sie den Abschnitt mit der Bezeichnung `INIT Languages`(siehe Bild unten für ein Beispiel).

![Missing Figure8](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure8.png)

6. Ersetzen Sie `en_US` durch den gewünschten Sprachcode. 
Verwenden Sie beispielsweise `de_DE` für Deutsch. 
Wenn Ihre benutzerdefinierten Stimmen mehrere Sprachen unterstützen, fügen Sie unter der ersten Zeile neue Zeilen im gleichen Format `Set languages[x]=<language code>` hinzu, wobei x die Indexnummer beginnend bei 1 für die zweite Sprache ist.
Um beispielsweise Deutsch hinzuzufügen (siehe Bild unten), würden Sie die Zeile `Set language[1]=de_DE` einfügen.

![Missing Figure9](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure9.png)

7. Eine Liste der unterstützten Sprachen finden Sie in der Datei `README.md` oder in [Online-Ressourcen](https://github.com/Incrementis/IEEE-Player-Character-Voice-Installer-/blob/main/README.md).

8. Suchen Sie den Abschnitt mit der Bezeichnung `Init Soundset Custom Names` (siehe Bild unten für ein Beispiel).

![Missing Figure10](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure10.png)

9. In diesem Abschnitt wird erklärt, wie Sie die Namen definieren, die für Ihre benutzerdefinierten Stimmen im Charakteranpassungsmenü angezeigt werden (siehe Bild unten für ein Beispiel mit zwei Stimmen).

![Missing Figure11](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure11.png)

10. Verwenden Sie das folgende Format, um benutzerdefinierte Stimmennamen für jede Sprache festzulegen:

`Set <language code>[x]=<custom voice name>`
* `<language code>`: Ersetzen Sie ihn durch den entsprechenden Code (z. B. `en_US` für Englisch, `de_DE` für Deutsch).
* `x`: Der Indexwert, der die Stimmennummer im Menü darstellt (0 für die erste, 1 für die zweite usw.).
* `<custom voice name>`: Der gewünschte Name für die Stimme in dieser Sprache.

11. Im nächsten Bild finden Sie ein Beispiel für die Konfiguration von Namen für zwei benutzerdefinierte Stimmen in Englisch und Deutsch.

![Missing Figure12](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure12.png)

* Der Indexwert x beginnt bei 0 und erhöht sich für jede Stimme innerhalb einer Sprache um 1.
* Stellen Sie sicher, dass die Anzahl der Stimmennamen mit der Anzahl der von Ihnen erstellten benutzerdefinierten Stimmen übereinstimmt.

12. Speichern Sie die Änderungen an `Create_and_Distribute.bat`.


#### 6. Die Mod bauen
##### 6.1 Generieren Sie WeiDU-Code und bearbeiten Sie Sprachansagen
1. Doppelklicken Sie auf `Create_and_Distribute.bat`, um Sounddateien in die passende Ordner zu verteilen und WeiDU-Code zu generieren.

2. Abhängig von Ihrer Skriptkonfiguration finden Sie zwei `.tpa`-Dateien (siehe Bild unten) im entsprechenden Sprachordner (z. B. `de_DE` oder `en_US`).

![Missing Figure13](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure13.png)

3. Öffnen Sie `InitVoxArrays.tpa` mit einem Code-Editor wie Notepad++. (Bild unten zeigt ein Beispiel für den Inhalt.)

![Missing Figure14](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure14.png)

4. Geben Sie für jede Zeile, die `~TODO~` enthält, den Text ein, den Ihre benutzerdefinierte Stimme sprechen soll. Ersetzen Sie beispielsweise `OUTER_SPRINT ~Texts0~ ~OK, wie Ihr wollt.~` durch die gewünschte Phrase.

5. Suchen Sie nach Kommentaren, die mit `//...` beginnen, um zu verstehen, welche Art von Text für jede Zeile erwartet wird. In diesen Kommentaren wird häufig der Name der Sounddatei (einschließlich Basisname und Postfix) erwähnt und der Kontext angegeben (z. B. „**Ausgewählt 1**“).

6. Wenn Sie Sounddateien für mehr als eine Sprache haben, wiederholen Sie die Schritte 3–5 für jede generierte `InitVoxArrays.tpa`-Datei im entsprechenden Sprachordner.

7. Weitere Informationen zu Sounddateien finden Sie unter den bereitgestellten Links ( 
[BGEE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE/charsnd2DA_SLOTS.pdf), 
[SoD](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/SoD/charsnd2DA_SLOTS.pdf), 
[IWDEE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/IWDEE/charsnd2DA_SLOTS.pdf), 
[BG2EE](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE2/charsnd2DA_SLOTS.pdf)) 
oder in den Postfix-Tabellen im `guide` Ordner.

8. Änderungen an `!_moduleNames.tra` speichern.

9. Ändern Sie in denselben Ordnern `@1=~Mod-Name~` in `!_moduleNames.tra` zu Ihrem gewählten Mod-Namen (z. B. `@1=~Meine_Stimmen_Kollektion~`). Das untere Bild zeigt den Pfad und den Dateiinhalt.

![Missing Figure15](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure15.png)

10. Änderungen an `!_moduleNames.tra` speichern.

11. Öffnen Sie `setup-Your_Mod_Name.tp2` in einem Texteditor.

12. Bearbeiten Sie den Abschnitt `Informationen` mit den gewünschten Mod-Details.

![Missing Figure16](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure16.png)

* _A:_ Dies ist der Modname. Hier wird ein Backup gespeichert.
* _B:_ Hier tragen Sie Ihren Namen und Ihre Kontaktdaten ein.
* _C:_ Die Versionsnummer deines Mods

13. Wenn Sie nur eine Sprache anbieten, löschen Sie den nicht genutzten Bereich `Languages`. 
Behalten Sie alles, was Sie benötigen, wenn Sie mehrere Sprachen anbieten. 
Siehe Bild unten für Sprachbereiche (z. B. A oder B löschen oder beide beibehalten).

![Missing Figure17](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure17.png)

14. Speichern Sie die Änderungen in setup-Your_Mod_Name.tp2.


#### 7. Finalisierung des Mods
1. Benennen Sie `setup-Your_Mod_Name.tp2` in den von Ihnen gewählten Mod-Namen um (z. B. `setup-My_Custom_Voices.tp2`).

2. Benennen Sie den Ordner `IEEE-Player-Character-Voice-Installer-<version>` in den gewünschten Mod-Namen um.

3. Benennen Sie `setup-Ihr_Mod_Name.exe` in einen passenden Namen um (z. B. `setup-My_Custom_Voices.exe`).

4.  Löschen Sie die folgenden Dateien:
* `Create_and_Distribute.bat`
* `You can delete this file.txt` in: 
  * ...\vox\en_US\wav
  * ...\vox\en_US\sound
  * ...\vox\de_DE\wav
  * ...\vox\de_DE\sound
* `README.md`
* Sie können jede Datei im `guide`-Ordner löschen und durch Ihre eigenen Dokumente ersetzen.

#### 8. Testen Sie Ihre Mod
##### 8.1 Modinstallation
* Verschieben Sie Ihren gesamten Mod-Ordner (Beispiel in Bild unten) in Ihr Hauptspielverzeichnis.
* Suchen Sie die Datei namens `setup-Ihr_Mod_Name.exe` in Ihrem kopierten Mod-Ordner (z. B. in Bild unten umbenannt in `setup-Demo_SoD.exe`). Kopieren Sie diese Datei direkt in Ihr Hauptspielverzeichnis und führen Sie sie dann aus. Dadurch wird die Mod-Installation gestartet.

![Missing Figure18](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure18.png)

##### 8.2 TLK-Reparatur (optional)
Dieser Schritt ist nur erforderlich, wenn Sie Text in `InitVoxArrays.tpa` außerhalb dieser Anleitung manuell bearbeitet haben (z. B. durch das Korrigieren von Tippfehlern, aber mehr dazu später). Überspringen Sie es bei Ihrer ersten Installation (siehe Beispiel in Bild unten).

**Im Bild:** _Drücken Sie „n“, um keine Reparatur durchzuführen_

![Missing Figure19](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/Images/Figure19.png)


##### 8.3 Wann sollte TLK Reperatur angewendet werden?
* Sie haben Ihre Mod fertiggestellt und auf einer Platform hochgeladen(z. B. auf GitHub).
Später stellen Sie fest, dass der Text in `InitVoxArrays.tpa` aufgrund versehentlicher Änderungen korrigiert werden muss.

Durch die Anwendung von `TLK Repair` wird NUR relevanter Text in der Datei `dialog.tlk` Ihres Spiels repariert, der mit den Sounddateinamen Ihres Mods übereinstimmt. Dies verhindert versehentliche Änderungen und hält `dialog.tlk` schlank.

**Anmerkung:** Das Reparieren einer großen dialog.tlk kann einige Zeit dauern. Erwarten Sie längere Zeiten für größere Mods. (Beispielsweise dauerte die Reparatur einer dialog.tlk in MegaMod-Größe mit fast 700.000 Einträgen auf meinem Rechner 3 Minuten und 40 Sekunden. 700.000 Einträge sind siebenmal so groß wie BG2EE-`dialog.tlk`-Einträge.)

**_Meine Systemspezifikationen (als Referenz)::_**

**WeiDU:** Version 24900

**Operating System:** Microsoft Windows 11 Home

**System Manufacturer:** Acer

**Processor:** 12th Gen Intel(R) Core(TM) i7-12700F

**RAM:** 16 GB

**Glückwunsch! Sie haben das Ende dieser Anleitung erreicht.**