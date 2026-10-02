> [!IMPORTANT]
> This **legacy wiki article** is no longer maintained, may contain outdated information and will be phased out.
>
> For current information on this topic, please read the **[Enable macOS Console logging](https://betterdisplay.pro/guide/integration/macos-console-logging/)** article in the **BetterDisplay Guide**.

---

If you want to debug what BetterDisplay is doing, you can do so by looking at the log entries created by the app.

> [!NOTE] 
> The article reflects app version v2.0.0

## Look at the console

You need to set the following three search criteria in the `Console` app (it's in the `Utilities` folder under `Applications`, included by default in macOS):

- `CATEGORY:` `missing`
- `PROCESS:` `BetterDisplay` (or `BetterDummy` for v1.x)
- `MESSAGE TYPE:` `info`

Then click `Start` and activate `Now`

Make sure that in the menu `Action` -> `Include Info Messages` is enabled.

You should see something like this:

<img width="1039" alt="Screen Shot 2022-03-29 at 16 14 40" src="https://user-images.githubusercontent.com/37590873/160631714-b9986605-15f8-4a5d-a209-c3e4c3dbd49c.png">

## Launch the app in verbose mode

From app version v2.1.3 you can also launch the app from Terminal in verbose mode. Make sure you use an absolute path to launch the app! The log will be sent to the default output (seen in Terminal):

`/Applications/BetterDisplay.app/Contents/MacOS/BetterDisplay -v`

if you want to mix [CLI commands](https://github.com/waydabber/BetterDisplay/wiki/Integration-features,-CLI) and separate output streams, you can use the `-v2e` command line option instead of `-v` to send logs to `stderr` instead of `stdout`.