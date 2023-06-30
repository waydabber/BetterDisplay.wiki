BetterDisplay gives you both HiDPI resolutions when it is unavailable and flexible scaling for your displays (so you are not constrained to the 3-6 default resolution option macOS typically offers by default).

> 💰 Some of the features described in this entry require a [[Pro license|Getting a Pro License]].
> 
> 🆓 Some of the features described in this entry are free for personal use.
> 
> ❓ The article reflects app version v1.4.6 (some screenshots may be from older versions)

Some Macs have issues with custom resolutions. Apple Silicon Macs notoriously don't allow sub-4K resolution displays to have HiDPI ("Retina") resolutions even though some 1440p display would greatly benefit from having a HiDPI "Retina" mode _(Update: the latest app version v1.4.6 enables some HiDPI resolution by default on these displays on Ventura 13.2 or later without any special configuration)_. On other Macs the resolution options for wide displays are too constrained.

BetterDisplay solves the problem by **unlocking your screens making them fully scalable natively while providing a nice HiDPI resolution slider to freely scale the desktop size**. Also available is the option to create a flexible virtual "dummy" displays that support an unprecedented range of Retina resolutions. You can then utilize this dummy display as a mirror source for your display achieving any HiDPI resolution or for other purposes.

## Setting up native smooth scaling

To enable the native smooth scaling feature:

1. Start the app and open the app menu (locate the BetterDisplay icon in the menu bar).
2. Open `Settings` (the gear icon at the bottom of the menu).
3. Navigate to the `Displays` section and select the desired display,
4. Enable the `Edit the default system configuration of this display model` feature under the display you want to make scalable, 
5. Enable the `Enable smooth scaling` option just below it as it appears.
6. If you did this for all the relevant displays, click on the `Apply` button in the red area that appears when the changes are made.
7. Enter your administrator level credentials and then reboot.
8. After reboot, use the resolution sliders in the app menu to scale the desktop.

<div align="center">
<img width="700" alt="Screenshot 2023-06-30 at 17 23 47" src="https://github.com/waydabber/BetterDisplay/assets/37590873/ce44a1ee-2e2c-4efc-9f48-84e9112eccfd">
</div>

The interface looks differently in older (v1.x) app versions:

<div align="center">
<img width="700" alt="config" src="https://user-images.githubusercontent.com/37590873/196440045-cf721f83-3f8b-461b-a123-e50d0ae589fa.png">
</div>

### Notes and troubleshooting...

- The native smooth scaling option can be enabled on a per display basis, so if you want more of your displays to have this feature, **don't forget to scroll down in the app `Settings` > `Displays` tab and make the setting for each of your displays!** :)
- The feature is **compatible with macOS Monterey 12.4+, macOS Ventura** and works on natively connected (USB-C, DisplayPort, HDMI) and built-in displays. The maximum allowed scaled (HiDPI) desktop size can't exceed the native display resolution. You'll also need the latest BetterDisplay version.
- The feature works if the system properly detects the `Native panel pixel resolution`. If this is not correctly shown for your display under `Settings` > `Displays`, please select the `Edit native panel pixel resolution` option and enter the correct values!
- The slider 100% will be the `Default resolution` (on normally LoDPI display this tends to be the native resoltuion - which will mean the slider maxes out at 100%, on HiDPI display half of the native resolution - which will make the resolution slider max out at 200%). If you want to rescale the resolution slider, change the `Default resolution` to an accessible different resolution than it is set.
- The maximum resolution that can be set for low PPI displays corresponds to the `Native panel pixel resolution` which is available only as normal resolution (not HiDPI). Converting the native resolution to HIDPI would not make sense (except for some special use cases like screenshot and accessibility zooming quality improvement) - for this or to achieve a higher-than-native-resolution scaling (for extra screen real estate) you can continue to use dummy mirroring.
- The **maximum horizontal pixel count is constrained on the entry-level M1 configurations to 6K** (on M1 Pro/Max/Ultra to 8K) which might pose an issue to ultra-wide display users trying to go beyond a certain horizontal resolution.
- On some displays (like some Intel iMacs) the native resolution is not reported by the OS (a resolution of 0 x 0 shows up). This causes issues with native smooth scaling. In order to make the feature work, you need to manually set the native panel pixel resolution which is 4096x2304 for a 21.5" 4K Intel iMac and 5120x2880 for 27" Intel 5K iMac. This [issue](https://github.com/waydabber/BetterDisplay/issues/1688) will be fixed in an upcoming update.

<div align="center">
<img width="600" alt="Screenshot 2023-06-30 at 17 23 47" src="https://github.com/waydabber/BetterDisplay/assets/37590873/9d19a1b1-8706-45c3-9003-b494c4e63b37">
</div>

Or in one of the older v1.x versions:

<div align="center">
<img width="600" alt="Screenshot 2023-03-25 at 8 41 42" src="https://user-images.githubusercontent.com/37590873/227704353-3d75bd7f-233b-419d-bb7d-f2c72d12ffe1.png">
</div>

## Scaled HiDPI resolutions with dummy mirroring

An alternative (for some scenarios the only valid) approach is to create a mirrored dummy in order to use custom resolutions. This works for Sidecar and other non-native devices (like DisplayLink) and also enables scaling beyond the native resolution of the display panel on Apple Silicon (for added screen real estate).

You should only this method only if native smooth scaling does not work with your configuration as dummy mirroring has some drawback (see details later).

Follow these steps to do this:

1. Start the app and locate the app menu (you'll see a BetterDisplay icon in the menu bar).
2. In the app menu's Tools section locate the `Create New Dummy` option
3. Click on the `Create and Associate to...` option at the bottom that matches your display.
4. Connect the created dummy and mirror it to the display.

It's that simple. Afterwards you should see your dummy mirrored to your display where you can use the slider to change the resolution quickly.

Please note that the dummy/virtual screen mirroring method is a workaround and have some drawbacks compared to native smooth scaling - there might be sleep issues, color issues (flickering on some setups), mouse cursor related problems on Monterey 12.5 and beyond. Whenever possible, it is advised to use the native smooth scaling method.

To help with mouse cursor related macOS bugs when a virtual screen is mirrored, you can go to `System Settings` > `Accessibility` > `Display` > `Pointer size` and slightly increase the pointer size above normal.

### Notes and troubleshooting for the dummy mirroring method
  
- Due to the finnicky nature of macOS display and mirror management, sometimes setting up the mirror fails or the mirror reverts to work 'the other way around' (namely instead of the dummy being mirrored to the display, the display is being mirrored to the dummy). In this case you should stop the mirroring (select `Mirror Target` > `Stop Mirroring`) and reconfigure the mirror under the dummy in the display list `Mirror Target` > `Display Name`.
- Sometimes the created mirror might not be the main display (the display with the menu bar and the one where windows are located by default) or a created but invisible dummy becomes the main display which makes moving forward difficult. You can easily change any display or mirror set to be main by simply choosing `Settings` > `Set as main` under the display in the app menu.
- If you find that your new dummy or dummy mirror is not located where you actually want it to be relative to your other displays, you can easily move around a display using `Settings` > `Move Next to ...` from the app menu.
- You can configure both mirroring, main status, resolution and everything else in System Settings the old fashioned way as well. If you are not using Pro, you need to use System Settings to set up mirroring.
</details>

## More about HiDPI, scaling, text clarity

For a detailed explanation on how resolutions and resolution scaling works on macOS and why do some people have issues with text clarity, read this entry:

- [[MacOS scaling, HiDPI, LoDPI explanation]]