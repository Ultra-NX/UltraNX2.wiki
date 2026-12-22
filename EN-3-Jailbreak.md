**<big><big>Translated by an AI, if you find any errors or issues, please let me know on Telegram at @redraz</big></big>**

# Jailbreak
**You already have everything you need for jailbreaking, the only thing left is the main part - to install and launch kaiHEN on the Switch 2, (and not get a brick)**

**The points are clickable - press to learn more**


## Final check
- Before installing the exploit, make sure you have the correct HOS version - 23.0.1; if not, update the console to this version according to the instructions from the ``Preparation`` section (not ready yet)
- Some hacking methods require a local network/wifi - without internet access, so as not to get SuperNAG
- You can use 90DNS if you are risky/bold/reckless enough
- Some installation methods require [Python3](https://www.python.org/downloads/) and [Node.js](https://nodejs.org/en/download) on a PC
- You should create a separate profile on the console for saving the exploit  
This way it triggers more reliably, and you won't overwrite it using different homebrew for launching dumps
- Buttons in the guides are labeled like this: (X) - ex, (+) - plus, (-) - minus, and so on


<br>

# Entry points
**Choose the option that suits you. The choice of option depends on the prepared save, the presence/absence of SuperNAG, and the presence/absence of friends on the account on the console**

**I advise having several prepared entry points if possible**

<br>




## Civilization VII
- The most popular method, since it is the only one that can be used on a bare console, without transferred saves/added friends
- The hack triggers noticeably more often if you have a Civ7 cartridge instead of Mig Switch, and if you have a MicroSD Express instead of a regular one

    - You can use a cartridge/Mig Switch
    - The game is on the "Blacklist" (SuperNAG) - if the console has been connected to the internet after 10.OCT.26, this method is closed for you
        - On an already hacked console, you can clear the "Blacklist" (SuperNAG)

<br>

<details>
<summary>Installing the exploit via a hacked Switch 1</summary>
<br>

1. Download the [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) pack and unpack the contents of the archive to the MicroSD of your Switch 2  
(Or download [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Download the homebrew [Civ-Autoloader-S1](https://github.com/SeanHeuc/Civ-Autoloader/releases/latest/) and put it on the hacked Switch 1, in the /switch folder 
1. Launch the cartridge/Mig Switch with Civilization VII on the Switch 2, go to network play - wireless - RS (Press the right stick) - (+) (plus button)
1. Go to the HB Menu on the hacked Switch 1 via R+Album - open Civ-Autoloader-S1, press "R"
1. The transfer of the save with the exploit should begin, wait for the "Install finished" message, and proceed to "Exploit activation"

<br>

</details>




<details>
<summary>Installing the exploit via ESP32-S3</summary>
<br>

- Requires [Python3](https://www.python.org/downloads/)

<br>


1. Download the [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) pack and unpack the contents of the archive to the MicroSD of your Switch 2.  
(Or download [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Download the archive with the firmware for ESP32-S3 [Civ-Autoloader-esp32](https://github.com/SeanHeuc/Civ-Autoloader/releases/latest/) and unpack it to a convenient location
1. Place your "prod.keys" file into this folder with the firmware for ESP32-S3  
(if you download it from the internet - the Nintendo ninjas will punish you)
1. Connect the ESP32-S3 via USB to the PC
1. Go into the folder with the firmware for ESP32-S3, press shift + RMB on an empty space - open in terminal
1. Enter two commands in sequence

    ```sh
    py -m pip install esptool
    py -3 flash_prebuilt.py --keys ./prod.keys
    ```
    Commands for MAC/Linux
    ```sh
    python3 -m pip install esptool
    python3 flash_prebuilt.py --keys ./prod.keys
    ```
1. Launch the cartridge/Mig Switch with Civilization VII on the Switch 2, having selected a separate profile for the exploit
1. Go to network play - wireless - RS (Press the right stick) - (+) (plus button)
1. With power connected to the ESP32-S3 (you don't have to disconnect it from the PC after flashing above), press the button on the board
1. The transfer of the save with the exploit should begin, wait for the "Install finished" message, and proceed to "Exploit activation"

<br>

</details>




<details>
<summary>Installing the exploit via Linux</summary>
<br>

- A full-fledged Linux with a Wifi module is required. WSL under Windows will not work due to restrictions on low-level Wi-Fi access.
- Requires [Node.js](https://nodejs.org/en/download)

<br>

1. Download the [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) pack and unpack the contents of the archive to the MicroSD of your Switch 2  
(Or download [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. If you don't have a sudo password set - set it with the passwd command in the terminal (the entered characters will be invisible, don't make a mistake, resetting the password will be very difficult)

1. Download the Civ-Autoloader repository, and install the environment

    ```sh
    cd ~
    git clone --recursive "https://github.com/SeanHeuc/Civ-Autoloader"
    cd Civ-Autoloader
    (cd third_party/CivSwitchFS && npm ci)
    (cd packages/userland && npm ci)
    cd packages/installer/linux
    npm install
    ```

1. Place your "prod.keys" file into the folder: ~/Civ-Autoloader/packages/installer/linux/  
(if you download it from the internet - the Nintendo ninjas will punish you)
1. Launch the cartridge/Mig Switch with Civilization VII on the Switch 2, having selected a separate profile for the exploit
1. Go to network play - wireless - RS (Press the right stick) - (+)
1. Enter the commands

    ```sh
    cd ~/Civ-Autoloader/packages/installer/linux
    node index.js --verbose
    ```
1. The transfer of the save with the exploit should begin, wait for the "Install finished" message, and proceed to "Exploit activation"

<br>

</details>

<br>




<details>
<summary>Civ-Autoinstaller exploit activation</summary>
<br>

1. Put the console into "Airplane mode" and perform a hard reboot (hold the Power button)
1. Launch Civilization VII through the profile into which you installed the save with the exploit
1. Press "Load Game", the hacking process will begin:

   - The program will perform 10 "runs" - hacking attempts
   - If none were successful, you will be offered to restart the game and try again - ignore it, hard reboot the console, and try again
   - If you already have 3+ reboots after 10/10 failed attempts and it says "No positive waves run" - something is going wrong, maybe you should keep the console turned off a bit longer between attempts, or spend a bit longer in the game menu before pressing "Load Game"
   - Make sure you put the save with Civ-Autoinstaller into a separate, empty profile only for exploit activation

1. If it says "KaiHEN booted - You can close Civ7 now", congratulations, you have just successfully hacked the Switch 2!  
Close the game, proceed to the Wiki section "Usage"

</details>

<br>





## SmileBASIC 4
- Hacking via SmileBASIC 4 is very inconvenient, it requires mandatory PC involvement every time
- If SB4 works for you - you don't have SuperNAG, and you'd better buy Civ7/Mig Switch
- It is advisable to hack via SB4 if you already have other entry points (games) without a transferred save, and after hacking via SB4 - you can transfer the save with the exploit to these games using JKSV-NS2

    - Digital Only - if you didn't download it beforehand, before 10.OCT.26, this method is closed for you
    - The game is on the "Blacklist" (SuperNAG) - if the console has been connected to the internet after 10.OCT.26, this method is closed for you
    - On an already hacked console, you can clear the "Blacklist" (SuperNAG)

<br>




<details>
<summary>Installing the exploit via a hacked Switch 1</summary>
<br>

- Requires [Python3](https://www.python.org/downloads/)

<br>

1. Download the [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) pack and unpack the contents of the archive to the MicroSD of your Switch 2  
(Or download [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Download the [ns2jb-main](https://github.com/Ultra-NX/Ultra-Resources/releases/download/Switch-2/ns2jb-main.zip) archive and unpack it to a convenient location
1. From the Ultra archive, take the "kaihen" folder and place it into the "ns2jb-main" folder  
(Or from the kaiHEN you downloaded)
1. Download the homebrew [nxhid-kvm.nro](https://github.com/jancrtl/nxhid-kvm/releases/latest/) and put it on the hacked Switch 1, in the /switch folder, also download the [nxhid-kvm-x.x.x.zip](https://github.com/jancrtl/nxhid-kvm/releases/latest/) archive from there, create a folder nxhid-kvm in a convenient location and unpack the archive into it
1. Copy the bootstrap.bas file from the ns2jb folder into the nxhid-kvm folder
1. Launch the game SmileBASIC 4 on the Switch 2, press "Make new program" - (X)
1. Go to the HB Menu on the hacked Switch 1 via R+Game - open NXHID KVM, connect with a type-c - type-c cable to the Switch 2 (into the bottom port)
1. Go into the nxhid-kvm folder, press shift + RMB on an empty space - open in terminal
1. Enter the command, the IPv4 of your Switch 1 is visible in nxhid-kvm.nro

    - If you have Windows
  
        ```sh
        cmd /c "py client/nxhid.py <SWITCH_1_IP> text --delay 0.02 --newline-sequence ENTER,HOME,CTRL+DELETE < bootstrap.bas"
        ```

    - If you have MAC/Linux
  
        ```sh
        python3 client/nxhid.py <SWITCH_1_IP> text --delay 0.02 --newline-sequence ENTER,HOME,CTRL+DELETE < bootstrap.bas
        ```

1. The input of bootstrap.bas should begin, wait until the input stops - press (X)
1. Open <SWITCH_1_IP>:8080 in the browser, specified in the nxhid-kvm.nro program as Web UI
1. In the Web UI there will be a convenient field for inserting commands - TYPE TEXT, enter the command there

    - If you have the full version
  
        ```sh
        SAVE "TXT:NS2",0
        ```

    - If you have the Demo
  
        ```sh
        PRGEDIT 0:C$="":FOR I=0 TO PRGSIZE(0)-1:C$=C$+PRGGET$() :NEXT:SAVEV "TXT:NS2",C$
        ```

1. Confirm by pressing (A). A file save window should pop up; if it didn't appear, and there was only a sound - press the up arrow, and confirm the input again with (A)
1. Close the game, and proceed to "Exploit activation"

<br>

</details>




<details>
<summary>Installing the exploit via ESP32-S3</summary>
<br>

**WORK IN PROGRESS!**

<br>

</details>




<details>
<summary>Installing the exploit via Linux</summary>
<br>

**WORK IN PROGRESS!**

<br>

</details>

<br>




<details>
<summary>ns2jb exploit activation</summary>
<br>

- Requires a local network/wifi - without internet access

<br>

1. Turn off "Airplane mode" and perform a hard reboot (hold the Power button)
1. Launch SmileBASIC 4 through the profile into which you installed bootstrap.bas
1. Go to the HB Menu on the hacked Switch 1 via R+Game - open NXHID KVM, connect with a type-c - type-c cable to the Switch 2 (into the bottom port)
1. Open <SWITCH_1_IP>:8080 in the browser, specified in the nxhid-kvm.nro program as Web UI
1. In the Web UI there will be a convenient field for inserting commands - TYPE TEXT, enter the commands there, confirming each with the (A) button
   - Don't forget to delete the previous command from the input field before sending the next one
   - The IPv4 of your Switch 2 can be viewed in settings - internet on the console
   - After entering "REMOVE" you should get "The Out of memory", if it says something else - you need to re-upload bootstrap.bas

    ```sh
    LOAD "TXT:NS2"
    RUN
    REMOVE NSR,&H60000000,&H3FFFFFFF
    V=START(39380,SWITCH_2_IP)
    ```

1. Go into the ns2jb-main folder, press shift + RMB on an empty space - open in terminal
1. Enter the command, and select the IP of your Switch 2
  
    ```sh
    node hen.cjs --dir ./kaihen/bin/
    ```

1. Now wait. If the hacking process stops at 2/4 or 3/4 - hard reboot the console and start activation again
1. If the process reached 4/4 and completed successfully - congratulations, you have just successfully hacked the Switch 2!  
Close the game, proceed to the Wiki section "Usage"

<br>

</details>

<br>





## Minecraft Bedrock
- Very fast and reliable exploit activation, even with Mig Switch/Regular MicroSD

    - You can use a cartridge/Mig Switch
    - Requires an account with at least 1 friend on the console
        - Or a save installed via JKSV-NX2 on an already hacked Switch 2


<br>




<details>
<summary>Transferring the save with the exploit</summary>
<br>

- Only for a hacked Switch 2
- Game version 1.26.62 is required
   - On both consoles - select the game on the home screen - (+) - Software update - Match user versions nearby - Next - Create/Join a group - Start data exchange

<br>

1. Download the homebrew [JKSV-NS2-X.X.X.nro](https://github.com/Aster145/JKSV-NS2/releases/latest) and place it at the path /switch/JKSV-NS2/ on the MicroSD of your Switch 2  
(Already included in [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/))
1. Download the [MCSwitchFS-kaiHEN.zip](https://github.com/Ultra-NX/Ultra-Resources/releases/download/Switch-2/MCSwitchFS-kaiHEN.zip) archive and place it at the path /JKSV/0100D71004694000/ on the MicroSD of your Switch 2
1. Launch the game Minecraft Bedrock on the Switch 2 to create a save on the profile
1. Close the game, go to HB Menu (R+Game), launch JKSV-NS2
1. Select the profile onto which we want to install the save with the exploit
1. Select the Minecraft Bedrock icon - (A) - MCSwitchFS-kaiHEN.zip - (Y) - hold (A)
1. The save with the exploit is installed, proceed to "Exploit activation"

<br>

</details>

<br>




<details>
<summary>Installing the exploit via a hacked Switch 1</summary>
<br>

- Game version 1.26.62 is required
   - On both consoles - select the game on the home screen - (+) - Software update - Match user versions nearby - Next - Create/Join a group - Start data exchange
- Requires [Node.js](https://nodejs.org/en/download)
- Requires a local network/wifi - without internet access

<br>

- Installing BedROP:

    1. Open the terminal (WIN+X - Terminal), enter the command to log into the NSO account
        - You may need to enable VPN to log in/get the friends list

        ```sh
        npx nxapi@next nso auth
        ```
    1. Next, enter the command to get the friends list. Copy the NSA ID of any friend

        ```sh
        npx nxapi@next nso friends
        ```
    1. Download the homebrew [bedropLND-nx1](https://github.com/xiangpenpendexiaoye/bedropLND-nx1/releases/latest/) and put it on the hacked Switch 1, in the /switch/bedropLND-nx1/ folder
    1. Create a config.ini file on the Switch 1 in the /switch/bedropLND-nx1/ folder with the line "nsa_id=<Friend_NSA_ID>", substitute your friend's ID
    1. On the Switch 1, open the HB Menu via R+Album - launch bedropLND-nx1 homebrew
    1. Launch the cartridge/Mig Switch with Minecraft Bedrock on the Switch 2, press down and select "More options", press (Y) to switch to local play
    1. Press "Start" and select the BedROP world that appears
    1. The transfer of the resource pack with the exploit should begin, wait for it to enter the server, and exit it to the game menu
    1. BedROP installation will occur, close the game and proceed to installing MCSwitchFS-kaiHEN

<br>

- Installing MCSwitchFS-kaiHEN:

    1. Download the [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) pack and unpack the contents of the archive to the MicroSD of your Switch 2
       - Or take the files from the MCSwitchFS-kaiHEN downloaded below
    1. Download the [MCSwitchFS-kaiHEN-vX.X.X.zip](https://github.com/CanadaBry/MCSwitchFS-kaiHEN/releases/latest/) archive and unpack it to a convenient location
    1. Launch the game Minecraft Bedrock on the Switch 2, press "Play". If it gives an error or freezes - restart the game and try again
    1. Enter the command, the IPv4 of your Switch 2 will be written on the screen

        ```sh
        node persist/persist-send.mjs <SWITCH_2_IP>
        ```
    1. The save with the exploit is installed, proceed to "Exploit activation"

<br>

</details>




<details>
<summary>Installing the exploit via Linux</summary>
<br>

- A full-fledged Linux with a Wifi module is required. WSL under Windows will not work due to restrictions on low-level Wi-Fi access.

<br>

**WORK IN PROGRESS!**

<br>

</details>

<br>





<details>
<summary>MCSwitchFS-kaiHEN exploit activation</summary>
<br>

1. Put the console into "Airplane mode" and perform a hard reboot (hold the Power button)
1. Launch Minecraft Bedrock through the profile into which you installed the exploit
1. Press "Play", the hacking process will begin:

   - The program will perform 6 "runs" - hacking attempts
   - If none were successful, and you are offered to restart the game and try again - ignore it, hard reboot the console, and try again

1. If it says "HEN IS RUNNING - Close Minecraft normally", congratulations, you have just successfully hacked the Switch 2!  
Close the game, proceed to the Wiki section "Usage"

<br>

</details>

<br>





## SeedSow Lullaby
- A game on the Artemis engine - fast and reliable hacking

    - Digital Only - if you didn't download it beforehand, before 10.OCT.26, this method is closed for you
    - Hacking is available only with a prepared save:
        - Transferred beforehand via "Nintendo Switch Online"
        - Installed via JKSV-NX2 on an already hacked Switch 2


<br>




<details>
<summary>Transferring the save with the exploit</summary>
<br>

- Only for a hacked Switch 2

<br>

1. Download the homebrew [JKSV-NS2-X.X.X.nro](https://github.com/Aster145/JKSV-NS2/releases/latest) and place it at the path /switch/JKSV-NS2/ on the MicroSD of your Switch 2  
(Already included in [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/))
1. Download the [seedsow-semi-untethered.zip](https://github.com/Ultra-NX/Ultra-Resources/releases/download/Switch-2/seedsow-semi-untethered.zip) archive and place it at the path /JKSV/010042D022AEA000/ (/JKSV/0100EE5021C9E000/ for the full version of the game) on the MicroSD of your Switch 2  
1. Launch the game SeedSow Lullaby on the Switch 2 to create a save on the profile
1. Close the game, go to HB Menu (R+Game), launch JKSV-NS2
1. Select the profile onto which we want to install the save with the exploit
1. Select the SeedSow Lullaby icon - (A) - seedsow-semi-untethered.zip - (Y) - hold (A)
1. The save with the exploit is installed, proceed to "Exploit activation"

<br>

</details>

<br>




<details>
<summary>Installing the exploit via PC</summary>
<br>

1. Download the [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) pack and unpack the contents of the archive to the MicroSD of your Switch 2  
(Or download [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Download the [seedsow-semi-untethered](https://gitlab.com/rushinz/seedsow-semi-untethered) repository - (Code - Download ZIP) and unpack it to a convenient location
1. Launch the game SeedSow Lullaby on the Switch 2, press (Y)
1. Go into the seedsow-semi-untethered-main folder, open the terminal (Shift + RMB - Open in Terminal)
1. Enter the command, the IPv4 of your Switch 2 can be viewed in settings - internet on the console

    ```sh
    node tools/upload-semi-untethered.cjs --host <SWITCH_2_IP>
    ```
1. Close the game, and proceed to "Exploit activation"

<br>

</details>

<br>




<details>
<summary>seedsow-semi-untethered exploit activation</summary>
<br>

1. Put the console into "Airplane mode" and perform a hard reboot (hold the Power button)
1. Launch SeedSow Lullaby through the profile into which you installed the save with the exploit
1. Press (A), the hacking process will begin:

   - The program will perform 10 "runs" - hacking attempts
   - If none were successful, hard reboot the console, and try again
   - Make sure you put the seedsow-semi-untethered save into a separate, empty profile only for exploit activation

1. If it says "KaiHEN booted - You can close seedsow now", congratulations, you have just successfully hacked the Switch 2!  
Close the game, proceed to the Wiki section "Usage"

<br>

</details>

<br>





## Hamidashi Creative
- A game on the Artemis engine - fast and reliable hacking

    - Digital Only - if you didn't download it beforehand, before 10.OCT.26, this method is closed for you
    - Hacking is available only with a prepared save:
        - Transferred beforehand via "Nintendo Switch Online"
        - Installed via JKSV-NX2 on an already hacked Switch 2


<br>




<details>
<summary>Transferring the save with the exploit</summary>
<br>

- Only for a hacked Switch 2

<br>

1. Download the homebrew [JKSV-NS2-X.X.X.nro](https://github.com/Aster145/JKSV-NS2/releases/latest) and place it at the path /switch/JKSV-NS2/ on the MicroSD of your Switch 2  
(Already included in [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/))
1. Download the [hamidashi-semi-untethered.zip](https://github.com/Ultra-NX/Ultra-Resources/releases/download/Switch-2/hamidashi-semi-untethered.zip) archive and place it at the path /JKSV/0100848014154000/ (/JKSV/01006FF014152000/ for the full version of the game) on the MicroSD of your Switch 2  
1. Launch the game Hamidashi Creative on the Switch 2 to create a save on the profile
1. Close the game, go to HB Menu (R+Game), launch JKSV-NS2
1. Select the profile onto which we want to install the save with the exploit
1. Select the Hamidashi Creative icon - (A) - hamidashi-semi-untethered.zip - (Y) - hold (A)
1. The save with the exploit is installed, proceed to "Exploit activation"

<br>

</details>

<br>




<details>
<summary>Installing the exploit via PC</summary>
<br>

1. Download the [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) pack and unpack the contents of the archive to the MicroSD of your Switch 2  
(Or download [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Download the [hamidashi-semi-untethered](https://github.com/leanne-purple/hamidashi-semi-untethered) repository - (Code - Download ZIP) and unpack it to a convenient location
1. Launch the game Hamidashi Creative on the Switch 2, press (Y)
1. Go into the hamidashi-semi-untethered-main folder, open the terminal (Shift + RMB - Open in Terminal)
1. Enter the command, the IPv4 of your Switch 2 can be viewed in settings - internet on the console

    ```sh
    node tools/upload-semi-untethered.cjs --host <SWITCH_2_IP>
    ```
1. Close the game, and proceed to "Exploit activation"

<br>

</details>

<br>




<details>
<summary>hamidashi-semi-untethered exploit activation</summary>
<br>

1. Put the console into "Airplane mode" and perform a hard reboot
1. Launch Hamidashi Creative through the profile into which you installed the save with the exploit
1. Press (A), the hacking process will begin:

   - The program will perform 10 "runs" - hacking attempts
   - If none were successful, hard reboot the console, and try again
   - Make sure you put the hamidashi-semi-untethered save into a separate, empty profile only for exploit activation

1. If it says "KaiHEN booted - You can close hamidashi now", congratulations, you have just successfully hacked the Switch 2!  
Close the game, proceed to the Wiki section "Usage"

<br>

</details>

<br>





## Jinki Resurrection
- A game on the Artemis engine - fast and reliable hacking

    - You can use a cartridge/Mig Switch
    - Hacking is available only with a prepared save:
        - Transferred beforehand via "Nintendo Switch Online"
        - Installed via JKSV-NX2 on an already hacked Switch 2

<br>




<details>
<summary>Transferring the save with the exploit</summary>
<br>

- Only for a hacked Switch 2

<br>

1. Download the homebrew [JKSV-NS2-X.X.X.nro](https://github.com/Aster145/JKSV-NS2/releases/latest) and place it at the path /switch/JKSV-NS2/ on the MicroSD of your Switch 2  
(Already included in [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/))
1. Download the [Jinkies.zip](https://github.com/Ultra-NX/Ultra-Resources/releases/download/Switch-2/Jinkies.zip) archive and place it at the path /JKSV/0100C0501396E000/ on the MicroSD of your Switch 2  
1. Launch the game Jinki Resurrection on the Switch 2 to create a save on the profile
1. Close the game, go to HB Menu (R+Game), launch JKSV-NS2
1. Select the profile onto which we want to install the save with the exploit
1. Select the Jinki Resurrection icon - (A) - Jinkies.zip - (Y) - hold (A)
1. The save with the exploit is installed, proceed to "Exploit activation"

<br>

</details>

<br>




<details>
<summary>Installing the exploit via PC</summary>
<br>

1. Download the [UltraNX2](https://github.com/Ultra-NX/UltraNX2/releases/latest/) pack and unpack the contents of the archive to the MicroSD of your Switch 2  
(Or download [kaiHEN](https://github.com/SeanHeuc/kaihen/releases/latest))
1. Download the [Jinkies](https://github.com/cpypwn/Jinkies) repository - (Code - Download ZIP) and unpack it to a convenient location
1. Launch the game Jinki Resurrection on the Switch 2, press (Y)
1. Go into the Jinkies-main folder, open the terminal (Shift + RMB - Open in Terminal)
1. Enter the command, the IPv4 of your Switch 2 can be viewed in settings - internet on the console

    ```sh
    node tools/upload-semi-untethered.cjs --host <SWITCH_2_IP>
    ```
1. Close the game, and proceed to "Exploit activation"

<br>

</details>

<br>




<details>
<summary>Jinkies exploit activation</summary>
<br>

1. Put the console into "Airplane mode" and perform a hard reboot (hold the Power button)
1. Launch Jinki Resurrection through the profile into which you installed the save with the exploit
1. Press (A), the hacking process will begin:

   - The program will perform 10 "runs" - hacking attempts
   - If none were successful, hard reboot the console, and try again
   - Make sure you put the Jinkies save into a separate, empty profile only for exploit activation

1. If it says "KaiHEN booted - You can close jinki now", congratulations, you have just successfully hacked the Switch 2!  
Close the game, proceed to the Wiki section "Usage"

<br>

</details>

<br>


<br>

### Summary
**If you managed to successfully hack your Switch 2 - proceed to the section <big>Using a Hacked Switch 2</big> (Not written yet)**