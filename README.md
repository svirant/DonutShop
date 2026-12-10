# DonutShop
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

## Thank you!

  - BIG Thanks goes to Mike Chi of RetroTink for early access to the documentation and most importantly the WebCtl test app that made this possible.
  - The RetroTink Discord for beta testing feedback.
  - Bob @ RetroRGB for always supporting and being an invaluable resource to the community.
  - Huge thanks to @CielFricker249 / "Aru" on the RetroTink Discord for the gameID idea and testing of the Donut Dongle project as well!

## TroubleShooting ##

The 🔵 and 🟢 leds indicate WiFi and usb serial/gameID lookup. This should help diagnose as a first step.

If you are sure of these settings, and it still does not work, try the following to test the usb serial connection:
  - Configure your Arduino Nano ESP32 with the provided "DonutShop_usb-only-test.ino". This is configured to only load "remote profile 8".
    - You can change the 8 to 1 - 9 if needed.
  - Verify that everything is connected with your OTG adapter and has power.
  - Press the reset button on top of the device and within a couple of seconds it should load the remote profile.

    If this works, then there must be a wifi connectivity issue somewhere. 

    Here is a video of the "usb only test" being performed: https://www.youtube.com/watch?v=XP7OSW7X0DQ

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
