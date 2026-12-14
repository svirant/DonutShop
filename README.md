# DonutShop / [Deluxe](#donutshop-deluxe)
is an ESP32-S3 + OTG adapter that allows you to manage your RetroTink 4K/CE over WiFi. Other features include TV Control, gameID based profiles over http or HDMI metadata.<br />

<p align="center"><img width="850" src="./images/3.JPG"></p>

See it in action: https://youtu.be/ldbfFbKzjh8

> [!TIP]
> If DIY is not your thing. I have assembled versions available in my [Ko-fi](https://ko-fi.com/donutswdad/shop) shop that include a case.

## Mobile View

<p align="left">
  <img src="./images/16.JPG" width="250" alt="">
  <img src="./images/13.JPG" width="250" alt="">
  <img src="./images/14.JPG" width="250" alt="">
</p>

## Desktop View

<p align="left">Dark Theme<br>
<img src="./images/5.JPG" width="850" alt=""></p>
<p align="left">Glazed Theme<br>
<img src="./images/5c.JPG" width="850" alt=""></p>

<p align="left"><img src="./images/6.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/7.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/9a.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/8.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/9.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/11.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/15.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/12.JPG" width="450" alt=""></p>
<p align="left"><img src="./images/10.JPG" width="450" alt=""></p>

## DonutShop ft. WebCtl

 - Requires RT4K v1.75+ experimental firmware, not the latest 1.9.6 stable firmware.
 - In a nutshell, with WebCtl on DonutShop, you gain:
    - Dashboard of RT4K statuses, ability to change Input/Output/Resolution/Modelines
    - Flash latest experimental firmware over Wi-Fi directly from Github
    - Remote + OSD
    - File Manager with bulk file operations including, cut/copy/paste/delete/download,drag & drop uploads.
      - Search for files, folders, profiles. Available in Profile Pickers as well.
      - Load profiles by double-clicking on the filename, allowing you to quickly try out new profiles.
      - Save live profile to current directory with the option to change name
      - View .html files immediately in-browser. Great for reading various guides found on the SD Card image.
      - Edit & Save .txt files in-browser for immediate changes to various features that use .txt files.
    - RetroTink "kitchen sink" Diagnostics page
    - Profile Automation using gameID or HDMI metadata
    - TV Control with LG webOS TVs

## Parts used

(links help support [RetroRGB!](https://retrorgb.com/))
  - **OTG Adapter:** The following were tested on 4/27/2026. Not all OTG adapters work.
     - [Jadebones USB C to USB OTG](https://amzn.to/4cRdskT)
     - [USB C OTG Adapter, 2 in 1 USB-C to USB](https://a.co/d/07DvAKlc)
     - UK/EU: [IVIVTOR USB-C OTG Cable Adapter](https://amzn.eu/d/05hKqeZZ)
     - IT: [IVIVTOR USB-C OTG Cable Adapter](https://www.amazon.it/dp/B0F8N12YQD) (tested on 8/24/26)
  - **Nano or XIAO ESP32:** pick one based on availability or WiFi performance.
     - [WaveShare Nano ESP32](https://amzn.to/45FE30D) or from [Aliexpress](https://s.click.aliexpress.com/e/_c3cHQg5V)
     - [Arduino Nano ESP32](https://amzn.to/4xXGsQm)
     - [XIAO ESP32-S3](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html) or from [Amazon](https://a.co/d/01UDDdjT)
       - The External antenna of the XIAO has shown to have 10 dBm better WiFi reception. 
  - **3D Printed cases**
     - ```Nano_ESP32.3mf``` files listed above
     - ```XIAO_ESP32.3mf``` 3 types to choose from
  - **USB-A to C cable**
     - [Short USB A to USB C Cable](https://amzn.to/4qvE7cV)

## Game ID devices currently supported

| **Device**    | Supported | Notes |
| ------------- | ------------- |------------- |
|PS1Digital | yes, confirmed first hand | w/ xStation|
|N64Digital | yes, confirmed first hand | w/ Summercart64 or certain EverDrives|
|MakeMHz XboxHD+ | yes, confirmed first hand	 | |
|All RetroGEMs | yes | |
| MemCardPro 2 | yes, for GameCube, PS1, & PS2 | see notes below |
| MiSTer FPGA | yes | see notes below |
| sd2snes+ Link (FXPAK PRO) | yes, confirmed first hand | see notes below |

- MemCardPro gameID detection now also supports **WebUI v2** mode.
   - Use a "gameID Consoles" Address of:
      - ```mcp://IP-ADDRESS``` for WebUI v2
      - ```http://IP-ADDRESS/api/currentState``` for Local WebUI
- MiSTer is now supported in gameID Consoles. **mrext remote** must be installed on your MiSTer.
  - Use a "gameID Consoles" Address of: ```http://mister.local:8182/api/games/playing```
  - Supports Cores by using the core name: ex: "MegaDrive" and/or Games by using Core name and game file name with a | inbetween: ex: "MegaDrive|Streets of Rage 2 (USA)"
  - You do not have to use the exact name as long as it contains enough characters to match.
  - Recommend turning off "Auto Load DV1" if using HDMI DV1 for the time being or else it will override. A RetroTink bug fix will soon allow both to work together.
- sd2snes+ Link (FXPAK PRO) is supported in gameID Consoles.
  - Use a "gameID Consoles" Address of: ```http://IP-ADDRESS/gameid```
  - gameID entries in "gameDB" consist of the rom filename without the path or extension.
    - example: `Super Mario World (USA)`
    - clicking "+" to add an entry will auto-populate the gameID field from an active game.
  - Tested with sd2snes+ Link firmware 0.40 and FXPAK PRO firmware 3.0b37.
  

## HDMI Info Profiles

Load any "HDMI Input" profile based on HDMI SPD/VSIF metadata.
Match on Product Description, Vendor Name, which most HDMI consoles currently have, or Game ID with MakeMHz XboxHD+ and Pixel-FX mods.
<p align="left"><img src="./images/15.JPG" width="850" alt=""></p>


## TV Control

<img src="images/17.JPG" align="right" width="35%" alt="TV Control">

- Currently supports LG webOS TVs over the Network.
- Power On supported by Wake On LAN packet sent when MAC Address provided.
  - On your LG TV, Enable: Settings → All Settings → Connection → Mobile Connection Management → TV On With Mobile → Turn On via Wi-Fi.
  - Also Enable "Quick Start+" for faster network wake-up.
  - Power On / Wake On LAN may not work depending on your home network setup.
- Basic remote controls such as d-pad, input selection, volume control, home, settings.
  - Keyboard navigation supported.
- When enabled in "Settings" → "Options", a "TV" button appears in the upper right top bar.
- Sony Bravia support pending...

<br clear="all">


## LED activity

| **Color**    | Blinking | On | Notes |
| ------------- | ------------- |------------- |------------- |
| 🟠 XIAO| WiFi active, querying gameID addresses. Longer blinks represent an unsuccessful query of gameID address. Usually a powered off console in the list. | WiFi Connected | XIAO has a single ORANGE led for status. Ignore the RED led as it only pertains to the not used battery status. |
| 🟠 Nano| | WiFi not connected | If DonutShop cannot connect to its saved WiFi network during startup, DonutShop_Setup will appear so you can reconnect. |
| 🔵 Nano| WiFi active, querying gameID addresses| Longer blinks represent an unsuccessful query of gameID address. Usually a powered off console in the list.| After initial power, no BLUE light means WiFi not found. |
| 🟢 Nano| 1 second blink is gameID match found and SVS profile being sent to RT4K | |  | 
| 🔴 Nano| | Power| No way to control as it's hardwired in. May just need to cover with tape. |


## DonutShop API

[Current Guide](https://github.com/svirant/DonutShop/blob/main/DonutShop_API.md)

Base URL: http://donutshop.local , http://IP-ADDRESS/, or whatever FQDN assigned by your Router/DHCP/DNS server.
- `GET /api/info` | Device and firmware information
- `GET /api/status` | Current RetroTink and DonutShop status
- `POST /api/command` | Send a RetroTink serial command
  - Body: `{"command": "status"}`
- `GET /api/files/` | List the SD card root
- `GET /api/files/<path>` | List a directory or download a file
-  `PUT /api/files/<path>` | Create or overwrite a file
- `DELETE /api/files/<path>` | Delete a file or empty folder
- `POST /api/files/mkdir` | Create a folder
  - Body: `{"path": "profile/SVS/New Folder"}`
- `POST /api/files/move` | Move or rename a file or folder
  - Body: `{"source": "profile/SVS/Old.rt4", "destination": "profile/SVS/New.rt4"}` 
- Additional info/status fields imminent


## Flashing 

1. Open the [DonutShop Firmware Installer](https://svirant.github.io/DonutShop/install/) in Brave/Chrome/Edge.
2. Once complete, reconnect the USB cable of the device and continue **Setup** below...
3. If you get an error, try the Alternative Flashing steps at the bottom of the page.

## Setup

1. Upon reconnecting the USB cable, your board should **Successfully boot DonutShop** and leave you with an ORANGE led.
2. With your computer or smartphone, join the broadcasted ```DonutShop_Setup``` WiFi to connect it to your home network.
    - You can now also change the default "donutshop" hostname.
    - ONLY "a-z", "0-9", and "-" (hyphen) characters are allowed.
    - mDNS will broadcast *hostname*.local automatically as a bonus.
3. Follow the instructions listed and once complete, you should see a BLUE led (Nano only) indicating it's connected to WiFi and looking for addresses to connect to. If the BLUE led does not show, press the RST button one time.
    - For XIAO, re-connect the usb-c once more and ORANGE led activity should indicate it's connected.
4. You should now be able to visit http://donutshop.local to confirm WiFi connectivity.
    -  If .local mDNS resolution does not work on your Network, check your DHCP server to find the FQDN or IP assigned.
    -  Usually http://donutshop/ or http://IP-ADDRESS/ will work as well.
    -  DonutShop only sets the hostname. Your Router/DHCP/DNS server is responsible for any suffix added. ex: http://donutshop.lan/
5. Disconnect the Nano/XIAO and connect it to the OTG adapter. Connect the OTG assembly to the RetroTink and everything should power on.
6. Reconfirm http connectivity to Donutshop and refresh the page after the RetroTink has fully booted.
7. For all updates you can visit the "Firmware Update" section in Settings to "Check for Updates" and auto update to the latest.
8. There is also a manual update section where you can apply any version's _update .bin file. Updating manually with the _full version will not work.
   
## gameID Consoles Setup

For Consoles, quickest if IP address is used versus Domain address:
  - Ex: http://10.0.1.10/gameid vs http://ps1digital.local/gameid 

If you have multiple consoles on when DonutShop is booting, the console furthest down the list wins. If more than 2 consoles are active when one is powered off, the console that was on prior takes over. (Order is remembered.)<br>

There are a multiple moving parts with this setup, and if you have issues, please use the "DonutShop_usb-only-test.ino". More info in the troublehshooting section at the end.

## Adding gameIDs, Consoles, and other Options

The Web UI allows you to live update the Consoles and gameID table. You no longer have to reflash for changes. You can also now import and export your config if anything were to happen and you need to rebuild.

## WiFi setup

**ONLY** compatible with **2.4GHz** WiFi APs. Configured during initial setup process. If you need to change SSID or password, "DonutShop_Setup" will automatically reappear after not being able to connect.

<!---
## [Advanced] Programming the Arduino Nano ESP32 with custom .ino changes

I recommend the [Official Arduino IDE and guide](https://docs.arduino.cc/software/ide-v2/tutorials/getting-started-ide-v2/) if you're unfamiliar with Arduinos. All .ino files used for programming are listed above. The following Libraries will also need to be added in order to Compile successfully.<br />
- **Add Additional Boards**
  - In the Arduino IDE open up "Settings", find the section "Additional boards manager URLs:"
  - Add in: https://espressif.github.io/arduino-esp32/package_esp32_index.json and select "OK"
1. First, you must have completed the steps shown in the "Flashing" section above at least once before continuing.
2. "Double click" the RST button right after connecting to your PC/Mac to put into "recovery mode". You'll see a GREEN led strobe if successful.
3. Open up Donut_Dongle_gameID.ino in the Arduino IDE to make your custom changes.
4. Under the "Tools" menu, make sure...
- Board - "esp32" -> "Arduino Nano ESP32" is selected. DO NOT select "Arduino ESP32 Boards" -> "Arduino Nano ESP32"
- Port - The listed "Serial" port is chosen, not dfu one.
    - If Donut_Shop is currently running, you should also see a "DonutShop" Network Port that connects via WiFi.
- Core Debug Level - "None"
- Partition Scheme - "With SPIFFS partition (advanced)" is chosen
- Pin Numbering - "By Arduino pin (default)"
- USB Mode - "Debug mode (Hardware CDC)" / **Important that this is selected!**
5. To flash the changes, select "Sketch" -> "Upload"
-->
## Thank you!

  - BIG Thanks goes to Mike Chi of RetroTink for early access to the documentation and most importantly the WebCtl test app that made this possible.
  - The RetroTink Discord for beta testing feedback.
  - Bob @ RetroRGB for always supporting and being an invaluable resource to the community.
  - Huge thanks to @CielFricker249 / "Aru" on the RetroTink Discord for the gameID idea and testing of the Donut Dongle project as well!

## Alternative Flashing Steps

1. Open [ESP Tool](https://espressif.github.io/esptool-js/) in Chrome, Brave, or Edge
2. Connect your XIAO / Nano ESP32 via USB directly to your PC or Mac (not through a usb-hub) and for Nano-based boards, double click the Reset button immediately following to enter **recovery mode** (a GREEN led will strobe when successful). For XIAO, hold down the Reset button while connected the usb-c cable.
3. Clicking **Connect** opens up a selection menu and you should see something like (depending on OS and Nano brand) Nano ESP32, TinyUSB, or USB JTAG.
4. For **XIAO**, select "USB JTAG" and jump to step 8 and then skip step 10.
5. With the **Connect menu** still open, single click the Nano button once more and quickly select the new device named USB JTAG; click **Connect**
    - If it disappears, click the Nano button again for it to return. Be faster this time! ;)
6. If Step 4 is not working, In the **Connect** menu, select "Nano ESP32" or "Tiny USB" and click Connect.
    - Refresh the page and click **Connect** once more. You should now see USB JTAG available for **Connect**
7. Click **Erase Flash** to format your device (required for LittleFS)
8. Download the latest files from the Github Releases section.
9. Set Flash Address to **0x0** and Choose the file ```DonutShop_vX.X.X_full.bin``` or ```DonutShop_vX.X.X_XIAO_full.bin``` depending on board used.
10. Click **Add File**, set the next Flash Address to **0xF70000**, Choose ```nora_recovery.bin``` (XIAO can skip this step)
11. Click **Program**
12. Once complete, reconnect the USB cable of the device and continue **Setup** below...

<br><br>


# DonutShop *Deluxe*
is DonutShop enhanced with... 
- RetroTink 6X compatibility via a HD-15 adapter
- Auto-profiles from RS-232 based Switches
- IR Remote Support
- Scalable Video Switch (SVS) support
- Dedicated "Donut device" compatible port

<br>

<p align="left"><img src="./images/DSD1b.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/DSD2.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/DSD3.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/DSD6.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/DSD5.JPG" width="850" alt=""></p>
<p align="left"><img src="./images/DSD4b.JPG" width="850" alt=""></p>
<br>

> [!TIP]
> If DIY is not your thing. I will have assembled versions available in my [Ko-fi](https://ko-fi.com/donutswdad/shop) shop.

## Layout
<p align="left"><img src="./images/DSD_layout.JPG" width="850" alt=""></p>

| Port    | Notes |
| ---------- | ------ |
| **Port 1**  | Dedicated for RS-232 Switches such as MT-VIKI, TESmart, and Extron.  |
| **Port 2**  | IR Receiver or additional RS-232 Switches selectable via Jumpers.<br>Set both sets of Jumpers to either "SW2" for RS-232 Switch support or "IR" for IR Receiver support. Picture shown above.<br>You must also enable "Remote Support" under Settings → IR Receiver Options |
| **Port 3**  | Dedicated receive only Port for UART / Low voltage serial devices such as all Donut devices and Otaku mods. If you were using the previous generation of HD-15/VGA adapter, you must connect those devices here instead. Will relay remote serial commands in addition to SVS profiles to the RetroTink. |
| **usb-c** | Power or usb-c serial when combined with an OTG adapter. The later is only supported on RT4K Pro/CE and the preferred way to connect to a RetroTink4K. |
| **3.5mm&nbsp;TRRS serial output** | Serial output that connects to the HD-15 adapter. Required for the RT6X. Cable length used to connect to the HD-15 adapter **MUST** be 0.5 meters or less to support the fastest speed of 2,000,000 baud. 1 meter cable length has been shown to work at 1,000,000 baud. Cable MUST be 4-pole/TRRS type to support a SVS connected to the HD-15 port. A standard 3-pole/TRS/Stereo aux cable is compatible as well however will not support auto-profiles from a connected SVS. The additional pole is required to pass serial from the SVS to the DonutShop Deluxe at its slower 9600 baud rate. |

| Baud Rate   | Notes |
| ------------ | ------- |
| 2,000,000 | Translates to about 90KB/s upload and 180KB/s download speeds. Uploads via HD-15 serial are only reliable when used in "ACK" mode which drops the throughput compared to usb-c serial. |
| 1,000,000 | 75KB/s upload and 90KB/s download. |
| <&nbsp;1,000,000 | Various lower baud rates are supported but shouldn't be required. If you are having issues, the culprit is usually the aux cable itself and/or length. |

<br>


## Supported Switches
(current list, but not limited to)
| **Switch**    | Supported | Notes |
| ------------- | ------------- |------------- |
| TESmart&nbsp;16x1&nbsp;HDMI  | yes, confirmed first hand  | [Amazon](https://a.co/d/9XwZDlt) link for reference|
| TESmart 8x1 HDMI  | unconfirmed, but should work, let me know! | |
| MT-VIKI 8 port HDMI | yes, confirmed first hand | [Amazon](https://a.co/d/eHo5uKs) link for reference. **Disable MT-VIKI beeping by pressing the "#" button on it's remote.** |
| Extron RGBHV sw6  | yes, confirmed first hand  | auto-profiles triggered by manual selection or auto-switching |
| Extron SW4 VGA Ars | yes, confirmed by "Nobody" on the RT4K Discord | auto-profiles triggered by manual selection or auto-switching |
| Extron DXP 88 | yes, confirmed first hand | Auto-switching can be enabled in "Options" section of .ino.  Works with Presets. On SW1, Preset 1 is S1_ profile. On SW2, Preset 1 is S101_ profile, etc. <br><br>Power up the switch before connecting the DonutHole. |
| Extron CrossPoint Plus, MVX, etc | yes, confirmed by other users | Auto-switching can be enabled for switches that supports DSVP and are RGBS/HDMI/DVI signal types. By default, works with Presets as shown in the Note above. |
| Extron CrossPoint E-series  | yes, works with Presets and Input changes | Must set ExtronVideoOutputPortSW1 / SW2 variable to output connected to RT4K |

### Switch Setup Instructions
1 - Make sure **"Auto Load SVS"** is **"On"** under the RetroTink Profiles menu.  
2 - Create/copy/save SVS profiles on the SD card in the /profile/SVS/ directory.<br>
3 - Connect your Switch with one of the adapters shown below to **Port 1** and/or **Port 2**
 - Port 1 SVS profiles start at S1: **S1_whatever.rt6 , S2_anything.rt6**, etc for however many inputs your Switch supports.
 - Port 2 SVS profiles start at S101: **S101_anything.rt6 , S102_whatever.rt6**, etc for however many inputs your Switch supports.
 - Use a **.rt4** extension instead for the RetroTink4K.

4 - Settings → Profile Rules → *Switch Offset* allows you to change the number that Port 1 and 2 SVS profiles start at so it doesn't overlap/conflict with the SVS or other Donut devices.
 - "Switch Offset = 300" adds 300 which results in Port 1 starting at S301, and Port 2 starting at S401.
<br>

In summary, the RetroTink checks the **/profile/SVS/** subfolder for profiles named: **S\<input number>_\<user defined>.rt6** for the 6X and **.rt4** for the RT4K. If there’s more than one profile that fits the pattern, the first match is used.

### RS-232 Switch Adapters
<p align="left"><img src="./images/DSD_adapters.JPG" width="850" alt=""></p>

- [TESmart](https://github.com/svirant/DonutDongle/tree/main/Accessories)
- [MT-VIKI / DB-9 / Extron](https://github.com/svirant/DonutDongle/tree/main/Accessories)

<br />

### IR Receiver
Connects to Port 2 with both Jumpers set to "IR". You must also enable "Remote Support" under Settings → IR Receiver Options
<p align="left"><img src="./images/DSD_IR.JPG" width="850" alt=""></p>

## IR Remote Control
When using the optional IR Receiver, the IR reception of the RetroTink can be been greatly enhanced. You can think of it as an IR repeater, but instead talks to the RetroTink via Serial for solid communication. Since DonutShop Deluxe is in the middle, other features can be added such as:

 - SAFE button once + profile button 1 - 12 loads profiles of your choosing. Configured in the Settings → IR Remote Mapping section of WebCtl.
  
 - Normally, if you power on your console before waking the RetroTink, the RetroTink will have not seen the profile change. Using the remote's POWER button, in this configuration, will wake the RetroTink "and" resend the profile after it's finished waking.

 - AUX8 button + Power button power cycles your TV. (TV Control must be configured in Settings → Options)

 - AUX8 pressed twice, manually enter a SVS profile to load with the profile buttons using 1 - 9 and 10,11,12 buttons for 0. Must use 3 digits. Ex: 001 = 1, 010 = 10, etc

 - AUX5 will load the previous profile. Repeated presses will switch back/forth the last 2 profiles. Great for A/B comparisons. Configurable in Settings → IR Remote Mapping.
 
 - SAFE button + AUX5 takes an input source screenshot. (small file)
 
 - SAFE button + AUX6 takes an output scaled screenshot. (large file)

 - SAFE button + AUX5, AUX6, AUX7, AUX8 actions can be customized in Settings → IR Remote Mapping.
 
 - MT-VIKI 8 Port HDMI switch's inputs can be changed. Enabled in Settings → IR Receiver Options.
    - AUX7 + button 1-8 for inputs 1-8 on Port1 (SVS profiles 1 - 8)
    - AUX8 + button 1-8 for inputs 1-8 on Port2 (SVS profiles 101 - 108)

 - TESmart 16x1 HDMI switch's inputs can changed. Enabled in Settings → IR Receiver Options.
    - AUX7 + button 1-12 for inputs 1-12, aux1-4 for inputs 13-16 on Port1 (SVS profiles 1 - 16)
    - AUX8 + button 1-12 for inputs 1-12, aux1-4 for inputs 13-16 on Port2 (SVS profiles 101 - 116)

- **Alternate SVS Profile Banks**: Have you ever wanted to add CRT effects to all your existing SVS profiles? Or have all your profiles output at 480p instead of 1080p? With this feature, you can create up to nine alternate banks of SVS profiles and switch between them using your remote. Automatic profile switching continues to work normally, but loads profiles from the selected bank instead.

  Press **SAFE twice + profile button 1–9** to activate the corresponding bank. For example, instead of `S1_SNES.rt4` loading, `S1001_SNES.rt4` will load when Bank 1 is active.

  Here are some examples of the naming pattern used for each bank:

  - SAFE ×2 + 1 = `S1001_SNES-CRT.rt4`
  - SAFE ×2 + 2 = `S2001_SNES-1080p.rt4`
  - SAFE ×2 + 3 = `S3001_SNES-Zoomed.rt4`
  - SAFE ×2 + 4 = `S4001_SNES.rt4`
  - SAFE ×2 + 5 = `S5001_SNES.rt4`
  - SAFE ×2 + 6 = `S6001_SNES.rt4`
  - SAFE ×2 + 7 = `S7001_SNES.rt4`
  - SAFE ×2 + 8 = `S8001_SNES.rt4`
  - SAFE ×2 + 9 = `S9001_SNES.rt4`

  The first digit represents the bank number, while the last three digits represent the original SVS profile number. For example, with Bank 2 active:

  - `S1_SNES.rt4` → `S2001_SNES-1080p.rt4`
  - `S2_Genesis.rt4` → `S2002_Genesis-1080p.rt4`
  - `S100_NES.rt4` → `S2100_NES-1080p.rt4`

  The descriptive name following the underscore can be anything you like. Only the numbering pattern before the underscore matters. It's up to you to create these alternate banks of profiles on your SD card.

  To deactivate the alternate bank and return to your regular SVS profiles, press **SAFE twice + profile button 10, 11, or 12**.

<br>

## Flashing DonutShop Deluxe
Follow the [guide above](https://github.com/svirant/DonutShop/#flashing) for the standard DonutShop procedure. There will be a "DonutShop Deluxe" checkbox below the XIAO ESP32S3 option. RT6X specific setup instructions below.

### RT6X Setup (HD-15 Serial specific)

0. Recommended to be on at least RT6X Experimental firmware 1.80 or newer to support faster transfers.

1. Connect DonutShop Deluxe to the HD-15 adapter with the included TRRS cable as shown in the pictures above.

2. Upon connecting the usb-c power cable, DonutShop should successfully boot and leave you with an ORANGE led.

3. With your computer or smartphone, join the broadcasted ```DonutShop_Setup``` WiFi to connect it to your home network.
    - You can now also change the default "donutshop" hostname.
    - ONLY "a-z", "0-9", and "-" (hyphen) characters are allowed.
    - mDNS will broadcast *hostname*.local automatically as a bonus.

4. Follow the instructions listed and once complete, manually reset DonutShop Deluxe by reconnecting the usb-c power and ORANGE led activity should indicate it's connected.

5. You should now be able to visit http://donutshop.local to confirm connectivity.
    - If .local mDNS resolution does not work on your Network, check your DHCP server to find the FQDN or IP assigned.
    - Usually http://donutshop/ or http://IP-ADDRESS/ will work as well.
    - DonutShop only sets the hostname. Your Router/DHCP/DNS server is responsible for any suffix added. ex: donutshop.lan

6. From the Top Bar of WebCtl, change the default baud rate of "9600" to "2M" for the best experience.
<p align="center"><img src="./images/baud_select2M.JPG" width="250" alt=""></p>
 
7. For all updates you can visit the "Firmware Update" section in Settings to "Check for Updates" and auto update to the latest.
8. There is also a manual update section where you can apply any version's _update .bin file. Updating manually with the _full version will not work.



## Ordering PCBs
PCBs for this project:
 - [DonutShop Deluxe](https://github.com/svirant/DonutShop/tree/main/Deluxe/DonutShop_Deluxe_gerber.zip)
 - [HD-15 Adapter](https://github.com/svirant/DonutShop/tree/main/Deluxe/HD15_TRRS_Passthrough_gerber.zip)
- (Optional) [TESmart](https://github.com/svirant/DonutDongle/tree/main/Accessories)
- (Optional) [MT-VIKI / Extron / DB9](https://github.com/svirant/DonutDongle/tree/main/Accessories)
 
There are plenty of options for PCB manufacturing but I prefer [JLCPCB](https://jlcpcb.com) (No affiliation). Using the gerber (.zip) files provided, it's easy to place an order. Below are some tips/guidelines:
- 1.6mm Thickness
- For Surface Finish, "HASL(with lead)" is preferred for cost & solderability.
- 4 Layer PCBs are the same cost as 2 Layer for the HD-15 Adapter. Because of that, the inner 2 layers are being used as ground planes for better EMI protection.
- All remaining default options should be fine.

## Assembly

[Interactive HTML BOM](https://svirant.github.io/DonutShop/images/ibom.html)

[<img width="400" src="./images/ibom.png" />](https://svirant.github.io/DonutShop/images/ibom.html)

## PCBs
<p align="left">DonutShop Deluxe<br>
<img src="./images/DSD_pcb.png" width="400" alt=""></p>
<p align="left">HD-15 Adapter<br>
<img src="./images/DSD_HD15-adapter.JPG" width="250" alt=""></p>


## Schematic
<img width="400" src="./images/DSD_schematic.png">

## 3D Printed Parts
[HD-15 / VGA Adapter](https://github.com/svirant/DonutDongle/blob/main/Adapters/VGA_Passthrough_Split_case.3mf)<br>
[DonutShop Deluxe](https://github.com/svirant/DonutShop/tree/main/Deluxe/DonutShop_Deluxe.3mf)


## Bill of Materials (BOM)

### DonutShop Deluxe

| **Qty**    | Designation | Part |  Link  |  Notes |
| ------------- | ------------- |------------- |------------- |------------- |
| 5  | C1 - C5 | 0.1 uf / 100nf 50V X7R 0805 Capacitor| [Digikey](https://www.digikey.com/en/products/detail/yageo/CC0805KRX7R9BB104/302874) | |
| 2  | R1, R2 | 1.5K OHM 1% 1/8W 0805 Resistor | [Digikey](https://www.digikey.com/en/products/detail/yageo/RC0805FR-071K5L/727496) | |
| 1  | U1 | MAX3232 SOP-16 RS-232 Interface IC | [AliExpress](https://www.aliexpress.us/item/3256806732083484.html) | |
| 3  | J9-J11 | PJ-320 3.5mm 3 Pin DIP | [AliExpress](https://www.aliexpress.us/item/3256806524068637.html) | Color: PJ-320B | 
| 1  | J1 | PJ-320A 3.5mm 4 Pin DIP | [AliExpress](https://www.aliexpress.us/item/3256802925347427.html) | | 
| 2  | JP3,JP4 | 2.54mm 1x3 male pin headers | | breakoff to length | 
| 2  | JP3,JP4 | 2.54mm Jumper cap | [AliExpress](https://www.aliexpress.us/item/3256809697921112.html) | Color: 2.54mm pitch closed |
| 1  | U3 | XIAO ESP32-S3 | [SeeedStudio](https://www.seeedstudio.com/XIAO-ESP32S3-p-5627.html) | Pin Header: Un-Soldered |
| 1  | U3 | 1x6, 1x3, 1x2 length 2.54mm male pin headers | | flush cut headers on XIAO side, then solder |
| 1  | | 0.5 meter TRRS cable | [AliExpress](https://www.aliexpress.us/item/3256808836326800.html) | Length: 0.5M |
| 1  | | usb-c cable for power | [AliExpress](https://www.aliexpress.us/item/3256806983355947.html) | |
| 1  | | (optional) IR Receiver | [AliExpress](https://www.aliexpress.us/item/3256807513488026.html) | |

### HD-15 Adapter

| **Qty**    | Part |  Link  |  Notes |
| ------------- | ------------- |------------- |------------- |
| 1 | VGA Male Connector [L717HDE15PD4CH4R-ND] | [Digikey](https://www.digikey.com/en/products/detail/amphenol-cs-commercial-products/L717HDE15PD4CH4R/4886543) | |
| 1 | VGA Female Connector | [AliExpress](https://www.aliexpress.us/item/3256807197056325.html) | (Color: DB15 3.08) |
| 1 | PJ-320A 3.5mm 4 Pin DIP | [AliExpress](https://www.aliexpress.us/item/3256802925347427.html) | same one used above |
| 2 | (optional) #4-40 x 3/4" screw  | [Ebay](https://www.ebay.com/itm/222577369468) | |
