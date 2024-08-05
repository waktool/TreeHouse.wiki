<picture>
  <img src="https://raw.githubusercontent.com/waktool/.github/main/assets/PS99_Secret_Key.png">
</picture>

# Tree House
A Pet Simulator 99 macro for Windows.

## Functionality
This macro automates using your Secret Keys to open the Tree House and select the best item based on priority.

# Installation

## AutoHotKey
Download AutoHotKey 2.0 from https://www.autohotkey.com/ and install it.

## Macro
1. Download the macro's zip file.
2. Unzip the downloaded file.
3. Remove the zip file after extraction.

# Requirements

## Computer Settings

| Setting | Requirement | How To Change |
| --- | --- | --- |
| Scale | 100% | <kbd>Windows</kbd>+<kbd>I</kbd> > `Home` > `Display` |
| Keyboard | QWERTY | <kbd>Windows</kbd>+<kbd>I</kbd> > `Time & language` > `Language & region` |
| Language | English | <kbd>Windows</kbd>+<kbd>I</kbd> > `Time & language` > `Language & region` |

## Roblox Settings

| Setting | Requirement | How To Change |
| --- | --- | --- |
| Camera Mode | Classic | <kbd>Escape</kbd> > `Settings` |
| Movement Mode | Default | <kbd>Escape</kbd> > `Settings` |

## PS99 Settings

| Setting | Requirement | How To Change |
| --- | --- | --- |
| Action Mode | Priority | `Settings icon` > `Action Menu` |
| Vibrations | Off | `Settings icon` > `Action Menu` |

## Pet Simulator

Ensure Zone 15 in World 1 is unlocked.

### Items Required
The following items are essential for the macro.
* Secret Keys

# Using the Macro

## Loading the Macro
1. Navigate to the folder where you extracted the zip file.
2. Double-click the `TreeHouse.ahk` file. This will initiate the macro and display the user interface.

## First-time Use
1. Load Pet Simulator 99.
2. Run the macro (this will alter your fonts, which will only take effect after restarting Roblox).
3. Close the macro (<kbd>F5</kbd> by default).
4. Close Pet Simulator 99.
5. Load Pet Simulator 99.
6. Run the macro again.

> [!NOTE]  
> This macro changes your Roblox font to Times New Roman to improve OCR results. The new font will remain in your Roblox client until you click the `Default Font` button and restart Roblox.

## Regular Use
1. Load Pet Simulator 99.
2. Manually enter the Tree House, select an item, and exit.
3. Run the macro.

> [!NOTE]  
> Do not move the camera. Any rotation will cause the macro to fail.

# Hot Keys
| Key | Function |
| --- | --- |
| <kbd>F5</kbd> | Exit the macro. |
| <kbd>F8</kbd> | Pause the macro. |

> [!NOTE]  
>  These shortcuts are configurable in the `Settings.ini` file.

# User Interface

| Control | Type | Description |
| --- | --- | --- |
| Pause | Button | Pauses the macro |
| Wiki | Button | Displays this wiki |
| Reconnect | Button | Initiates a reconnection |
| Default Font | Button | Reinstates the default Roblox font (requires restarting Roblox to take effect) |

# User Configuration

## Item Prioritisation
Item configuration is completed in the `priority.cfg` file. The order of the items in the list determines their priority from highest (top of the list) to lowest (bottom of the list). All items must remain listed, if any are removed the macro will fail.

## Other Settings
Settings are stored in the `Settings\Settings.ini` file. Any changes made to this file take effect immediately.