**<big><big>Translated by an AI, if you find any errors or issues, please let me know on Telegram at @redraz</big></big>**

# Basics
**Let's start with the basic points that you must know before hacking.**

**The points are clickable - press to learn more**

## Glossary
<details>
<summary>Dictionary of basic terms and abbreviations of the Nintendo Switch 2 scene</summary>
<br>

**Scene** - A community of enthusiasts and developers creating hacks, firmware, and homebrew for the console.

<br>

**Firmware and hacking**

* **OFW** (Official Firmware / Stock) - Official firmware, clean, factory.
* **CFW** (Custom Firmware) - Custom firmware that runs on top of the official one and opens access to homebrew, mods, and game dumps.
* **HOS** (Horizon OS) - The official name of Nintendo's factory firmware, the same for Switch 1 and Switch 2.
* **Atmosphère** - CFW for Nintendo Switch 1.
* **kaiHEN** - CFW for Nintendo Switch 2.
* **Exploit** - A vulnerability through which the system can be hacked.
* **Brick** - The console failing (complete inability to boot the system) due to damage to files in SysNAND during hacking or a software failure.
* **SuperNAG** (NAG / UltraNAG) - Different types of "offers" to update. With SuperNAG, you cannot launch some games used for hacking Switch 2.

**Console memory and partitions**

* **NAND** (NAND / SysNAND / SysMMC) - The console's internal built-in memory, where the official system is originally installed.
* **EmuNAND** (EmuNAND / EmuMMC) - A full virtual copy of the console's internal memory, created on a MicroSD card. Not available on Switch 2.
* **Fuses** - One-time micro-jumpers in the console's processor that are burned with each official firmware update and prevent rolling back to an older OS version.

**Programs and modules**

* **Homebrew** - Amateur programs, emulators, utilities, and dump launchers.
* **HB Menu** (Homebrew Menu) - The main menu with all programs, launched via R+Game.
* **Sysmodule** (System module / kaiHEN plugin) - A system process on the console that always runs in the background.
* **MTP / FTP** - File transfer protocols from a PC/Android to the console via USB cable or Wi-Fi without having to remove the memory card.

**Launching dumps**

* **prod.keys** - Keys required to unpack/install NSP/NSZ files, dumped from Switch 1.
* **Donor** - A game through which HB Menu is launched in kaiHEN; different donors request different system resources, which is important for launching game dumps.
* **NSP / NSZ / XCI** - Game dump packaging formats with updates and DLC, used for Switch 1.
* **NUP** - Game dump packaging format with updates and DLC, used for Switch 2.
* **Game Loader** - A subroutine for launching dumps in NUP format without unpacking, which is very convenient, but games may produce errors/stutter.
* **LayeredFS** - A technology for swapping game files on the fly from the memory card, through which unpacked dumps are launched.

</details>


## Risks
**Think several times before jailbreaking your console right now.**

<details>
<summary>The hack is software-based - it is lost when the console reboots.</summary>
As of December 2026, the hack is a software activation of an exploit that is lost when the console reboots. There is no news about the possibility of a full, hardware-based hack appearing.
</details>

<details>
<summary>Any activation of the hack is a risk of a brick!</summary>
When attempting to hack, the program tries to break the system service fsp-srv to gain full access to the file system. If a background process tries to interact with fsp-srv at that moment, it may receive corrupted data in response and save it to NAND, so any activation of the exploit, successful or not, is a risk of a brick!
</details>

<details>
<summary>If something goes wrong, the console cannot be restored!</summary>
The hack itself is Privileged Userland, which means no access to the Kernel. We don't have the keys, and EmuNAND is not yet possible.<br>
If something happens to the console, irreparable system errors or a brick, it will be almost impossible to fix until there are any tools for it, other than replacing the motherboard.<br>
There is a small chance that the "brick" will be "soft" (Soft Brick) and will be fixed by resetting the console to factory settings. If at the same time you hacked via Civ7, consider yourself born in a shirt, and repeat the hacking procedure again. Other hacking methods are removed by the factory reset.<br>  
</details>

<details>
<summary>Hacking is a one-way road.</summary>
Any activation of the exploit leaves traces in the system logs, so if you suddenly change your mind and update, you will almost certainly get banned. There haven't been many such daredevils so far, but confirmed bans do exist.<br>
By jailbreaking the console, you lock yourself to the old HOS version - 23.0.1. You lose official online access, access to your purchased eShop games, and even their updates, if you don't have a second Switch 2 from which you can transfer the game update.<br>
Resetting the console to factory settings via the system menu does not remove these logs, so without special tools the console cannot be cleaned.
As of December 2026, there is no way to cleanly wipe the console of the hack.
Perhaps in the future a way to clean system logs will appear, but no one can predict when.
</details>


## Requirements
**Not every console is hackable, and some accessories/cartridges will also be required.**

<details>
<summary>A Switch 2 on firmware HOS 23.0.1 or lower is hackable</summary>
All KaiHEN activators (custom firmware - CFW) are made for the official firmware Horizon OS 23.0.1.
But this doesn't mean that if your firmware is lower, all is lost, since any firmware below 23.0.1 can be updated to the required one using a hacked Switch 1/Linux PC (virtual machine).
</details>

<details>
<summary>A suitable game for hacking is required, already installed, or a cartridge/Mig Switch</summary>
The games for hacking are divided into those that required downloading and/or preparing a save beforehand, before 10.11.26, and those games that can be purchased now.<br>
Unfortunately, the list of games for hacking on a clean console is limited to one game - Civilization VII, but it will suit any newly purchased console if it hasn't been connected to the internet.

<br>

* Hacking without a prepared save is possible only with three games:
  * Available on cartridges (or for Mig Switch)
    * Civilization VII version 1.0.0 - (Civilization 7, don't confuse with 6)
    * Minecraft Bedrock version 26.62 - if you have an account with a friend on the console.
  * If downloaded beforehand
    * SmileBASIC 4 (Demo) - digital release only

* With a prepared save - kaiHEN is already available:
  * Seedsow Lullaby (Demo) - digital release only
  * Jinki Resurrection (Demo) - available on cartridge (or for Mig Switch)
  * Hamidashi Creative (Demo) - digital release only
  
* With a prepared save - there is a vulnerability, but no kaiHEN installers yet:
  * Balatro - available on cartridge (or for Mig Switch)
  * Nora, Princess and Crying Cat HD (Demo) - digital release only
  * Nora, Princess and Crying Cat 2 (Demo) - digital release only

<br>

* If the console has ever been connected to the internet since November 10, 2026 (the release date of HOS 23.5.0), launching Civ7/SmileBASIC 4 will be blocked by a firmware update requirement, the so-called SuperNAG. Without hacking, this "blacklist" cannot be bypassed, so your only option is the Minecraft method, or waiting for new entry points to appear.
* All Civ7 cartridges for Switch 1 come with version 1.0.0, the Switch 2 version comes as a code in a box, so it is useless.
* Minecraft Bedrock requires having a friend on an account added to the console - any friend. If there is no account/friend, this hacking method is not available to you yet.
* Minecraft also requires a strictly specific version (26.62), which cannot be "written" to Mig Switch/Cartridge. You will need either a hacked Switch 1 from which you can transfer the required update to Switch 2, or special software for Linux, but transferring a specific update to Switch 2 is possible.
</details>

<details>
<summary>The last requirement is the simplest - any MicroSD card</summary>
Nintendo "banned" the use of regular MicroSD cards for installing games/updates from eShop, and when you insert such an SD card into the console, you will get an annoying "This MicroSD is not compatible with the console" window every time you close games/start the system.<br>
At the same time, a regular SD card will work without any problems in kaiHEN, you can launch homebrew/games from it and use it as usual, just close the warning window by pressing "Home".

<br>

* With a regular SD card, in addition to the "incompatibility" warning, the console will not display the SD card capacity in the settings, and will not save screenshots/videos to it, continuing to save them to NAND (the console's factory functionality).
* Nevertheless, dumps of even Switch 2 games run and work perfectly from a regular SD card: Bananza and Ocarina work as if from NAND, with no long loading times or stutters.
* New Express MicroSD cards, however, are noticeably better, the console is designed to work with them, and all games, even large ones like Cyberpunk, are guaranteed to work without lag or stutter.
* If you have a decent MicroSD, try it first; if you want more, then buy a MicroSD Express later.

</details>


## Result
**So what is available to you on a hacked console?**

<details>
<summary>Homebrew from Switch 1 will not work</summary>
On a hacked Switch 2, you cannot simply run homebrew from the first one; this applies to everything - emulators, recomps (ports) of games from PC/Xbox, and regular programs (yes, even DBI).<br>
You will have to look for versions specifically for Switch 2, and there are very few of those so far. The Switch 1 scene currently has a real feast, with game ports for every taste, and this whole smorgasbord is so far completely bypassing Switch 2.<br>
If you want to play an excellent port of GTA 5 from PC right now, or NFS Most Wanted, or any other of the cool ports available on Switch 1, you will have to wait. Possibly for a long time.
</details>

<details>
<summary>There are also nuances with launching games for now</summary>
You can launch game dumps from both Switch 1 (NSP/XCI) and Switch 2 (NUP), using a dump loader for this, but it's not that simple<br>

* nx2-flow - The most reliable and stable tool for launching game dumps, aimed at maximum safety and stability. It can launch both dumps directly (NSP/NUP) and after unpacking them to an SD card. Not all dumps launch yet; the author regularly updates the program, adding support for more and more games.
  * To launch Switch 1 games, keys (prod.keys) are required in the /switch folder; it also cannot yet launch or unpack compressed NSZ, so you will have to decompress them on a PC. To launch Switch 1 games, a Switch 1 donor game is required. The game through which the hack is performed will do.
  * To launch Switch 2 games, a suitable donor is also required; for NUP Game Loader the requirements are not as strict, but to launch unpacked LayeredFS games, a donor with a large amount of allocated resources is required, Mario Kart World is considered the best.

* NX2 BreRun/KaiVesper/n-loader - other game loaders for Switch 2, some support Switch 1 games too. There is a chance that one of them can launch a game that nx2-flow couldn't, but all of them are many times worse in quality than nx2-flow, written mostly via neural networks, and with the latest updates of nx2-flow the need for analogs has almost completely disappeared.

 The loaders above launch games via Game Loader, a layer that intercepts system calls and allows substituting them/responds to them itself, reducing the games' requirements for console services, but the loader itself takes up RAM space, which may not be enough for the game. On the other hand, the NUP/NSP file itself launches directly from the SD card, without unpacking.<br>

 Or via LayeredFS, a system that swaps references to donor files on the fly, in RAM, with dump files, itself barely fitting between the system and the game, so the requirements for the donor become maximum. On the other hand, if dumps work, they work like native games on the console. Unpacking a game from NUP to LayeredFS on a regular microSD can take a lot of time, and the game can weigh noticeably more after unpacking.<br>
 These methods work only with files on the SD card/in RAM, without touching NAND, so they are 100% safe.
 
* SeedSwap - stands apart, as it works on a different principle; it literally rewrites data in NAND, changing references from donor files to dump files.<br>
Games launch perfectly, natively, the system allocates resources specifically to the dump, not the donor, so there can be no problems with any game. Everything launches and works, without exception.<br>
Only you are directly changing data in NAND, which is critically unsafe, and at the top of the SeedSwap GitHub page it explicitly says - "may cause a console brick".
</details>

### Conclusion
**If after all of the above you still want to hack your Switch 2 - proceed to the section <big>Preparation for hacking</big> (Not written yet)**