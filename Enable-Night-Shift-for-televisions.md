> [!IMPORTANT]
> This **legacy wiki article** is no longer maintained, may contain outdated information and will be phased out.
>
> For current information on this topic, please read the **[Enable Night Shift for a television](https://betterdisplay.pro/guide/tutorials/enable-night-shift-for-televisions/)** article in the **BetterDisplay Guide**.

---

Night Shift automatically shifts the colors of your display to the warmer end of the color spectrum after dark. [More info on the Night Shift feature in macOS](https://support.apple.com/en-us/102191).

> [!NOTE] 
> The article reflects app version v2.2.3

When you use your television as a computer monitor, you might want to enjoy the Night Shift feature of macOS with your television. By default macOS offers this feature for computer monitors only.

Sometimes your computer monitor (typically when connected via HDMI) is erroneously detected as a television by the OS which causes Night Shift to be disabled.

> [!WARNING]
> Night Shift is available for natively connected displays only. Display Link, Sidecar cannot use this feature. With these displays you can enable Metal image adjustments under the display's settings and use the color temperature slider to achieve a similar effect.

### Forcing a display to be recognized as a computer monitor

In order to enable Night Shift for your television, you need to force the display to be detected as a "computer monitor" instead of "television". Follow these steps to achieve this:

1. Go to the display under `Settings` > `Displays`
1. Enable `Edit the system configuration of this display model` setting
1. Open `More system configuration options`
1. Enable the `Edit display role` feature
1. Set the `Edited display role` to `Computer monitor`
1. Click the `Apply` button under the `There are some unapplied system configuration settings` text in the sidebar.
1. Enter your Administrator credentials and reboot your Mac as instructed.

After this, Night Shift should be available for your display. You can check whether the operation was successful by looking at the `Current display role` value in the display role section.

<div align="center">
<img width="900" src="https://github.com/waydabber/BetterDisplay/assets/37590873/3f73616c-7792-49ea-9261-d7922f40d0a2">
</div>