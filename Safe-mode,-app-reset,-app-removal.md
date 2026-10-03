> [!IMPORTANT]
> This **legacy wiki article** is no longer maintained, may contain outdated information and will be phased out.
>
> For current information on Safe Mode and resetting app and display settings, please read the **[How can I reset BetterDisplay if my settings cause a black screen or other problems?](https://betterdisplay.pro/guide/faq/general/reset-app-settings/)** article in the **BetterDisplay Guide**.
>

---

> **[Starting the App in Safe Mode](https://betterdisplay.pro/guide/faq/general/reset-app-settings/#try-safe-mode-first)**
>
> **[Return the App To Its Defaults](https://betterdisplay.pro/guide/interface-reference/settings/application/startup-and-privacy/#return-the-app-to-its-defaults)**
>
> **[Reset Display Settings](https://betterdisplay.pro/guide/interface-reference/settings/displays/overview/#reset-display-settings)**

---

Sometimes you might run into problems. There are times when you just want to start things over...

> [!NOTE] 
> The article reflects app version v3.5.3

If you encounter any issues, you can try the following (in this order):

- Start the app in safe mode
- Simple app reset
- Exhaustive reset

## Safe mode

To start the app in Safe Mode, simply hold the SHIFT key during you launch the app. With safe mode enabled, the app will not connect any virtual screens, will not restore last brightness/color settings and will try to avoid any other configuration changes during startup. 

The app confirms safe mode by showing this dialog:

<div align="center">
<img width="328" alt="Screenshot 2023-03-14 at 12 55 25" src="https://user-images.githubusercontent.com/37590873/224993441-a6e43e6b-0403-4846-8d3d-e7d36c27f7a8.png">
</div>

## Simple app reset

You can simply reset the app settings by opening app `Application` > `Advanced settings & privacy` > `Reset App Settings...`. This should delete all custom settings, remove all virtual screens and reset the app as if it was freshly installed.

<img width="897" alt="Screenshot 2025-04-24 at 17 15 36" src="https://github.com/user-attachments/assets/99f6c7f2-1cdc-4ce5-977c-3f3b464bcea3" />

Or for version 1.x:

<div align="center">
<img width="600" alt="Screenshot 2023-03-14 at 12 53 14" src="https://user-images.githubusercontent.com/37590873/224992992-ada28a2c-62b0-45fb-b810-7ad22a809cf1.png">
</div>

This reset will not remove license files, so you don't have to activate the app again.

## Reset display system settings from the app

The following feature is available in v3.5.3 and later. Requires reboot.

<img width="972" alt="Screenshot 2025-04-20 at 10 46 12" src="https://github.com/user-attachments/assets/64c46353-d095-4c7b-a47b-70c6284b1537" />

## Exhaustive reset (remove the app and reset all display system settings via the Terminal)

You can reset BetterDisplay and all associated settings and system changes and remove all traces of the app in the following manner:

1. Quit the app
2. Open Terminal and run the following command to remove app settings: 

`defaults delete pro.betterdisplay.BetterDisplay`

(or: `defaults delete me.waydabber.BetterDummy` for v1.x)

3. Navigate to your computer's `/Library/Preferences` folder in Finder and remove the file `com.apple.windowserver.displays.plist` - or enter the following command:

`sudo rm /Library/Preferences/com.apple.windowserver.displays.plist`

4. Navigate to your user's `~/Library/Preferences/ByHost` folder in Finder and remove every file that starts with `com.apple.windowserver` - steps 3 and 4 will reset the display layout configuration - or enter the following command:

`rm ~/Library/Preferences/ByHost/com.apple.windowserver*.plist`

5. Navigate to your computer's `/Library/ColorSync/Profiles/Displays` folder and remove all files - this will reset ColorSync data for all previous virtual screens (you might want to preserve profiles of real displays files if they are not an auto-generated one - usually they are so it is easier to just delete everything there). Or enter the following command:

`sudo rm /Library/ColorSync/Profiles/Displays/*`

6. Navigate to your computer's `/Library/Displays/Contents/Resources/Overrides` folder and remove all folders and files - this will remove all custom configuration.

`sudo rm -rf /Library/Displays/Contents/Resources/Overrides/*`

7. Navigate to your user's  `~/Library/Application Support` folder and remove the folder `BetterDisplay` (or for older versions `BetterDummy`) - this will delete all licensing data (if you simply want to reset the app or purchased Pro and want to reinstall the app in the future, skip this step). Make sure you have the license key stored somewhere safe as after this step you'll need to enter this again and activate the app.

`rm -rf ~/Library/Application\ Support/BetterDisplay`

8. On Apple Silicon macs empty the NVRAM (disregard any error messages):

`sudo nvram -c`

9. Move the BetterDisplay app to the Trash and then empty the Trash (if you simply wanted to reset the app, skip this step).
10. Restart your Mac

If any of the folders or files mentioned in one of the steps don't exist on your system, you can skip that step and move on to the next.

### Quick version

Here is a script to quickly do all steps in one go (just copy it to Terminal and enter admin password when prompted):

```
killall BetterDisplay
defaults delete pro.betterdisplay.BetterDisplay
sudo rm /Library/Preferences/com.apple.windowserver.displays.plist
rm ~/Library/Preferences/ByHost/com.apple.windowserver*.plist
sudo rm /Library/ColorSync/Profiles/Displays/*
sudo rm -rf /Library/Displays/Contents/Resources/Overrides/*
rm -rf ~/Library/Application\ Support/BetterDisplay
sudo nvram -c
rm -rf /Applications/BetterDisplay.app
osascript -e 'tell app "System Events" to restart'
```
