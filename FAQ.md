## Why can't I use my already installed Wine runners from Steam?

Lumoria is designed to work in a fully sandboxed environment. While it is possible to interact with the Steam compatibility tools in the Sandbox by granting extra permissions, it is not worth the headaches to save ~1.2gb worth of storage. We've found in a lot of cases that people have wound up with corrupted Wine Runners. Lutris or Heroic Launcher are good alternatives if you want to maintain one set of Wine Runners.

## Where are files located?

Lumoria uses the **XDG Base Directory Specification**. This means:

In Flatpak / Sandbox:

* `~/.var/app/net.windower.Lumoria/cache`
* `~/.var/app/net.windower.Lumoria/config`
* `~/.var/app/net.windower.Lumoria/data` - This is where game data will default to install.

Outside of Sandbox:
* `~/.cache/lumoria`
* `~/.config/lumoria`
* `~/.local/share/lumoria`
* `~/Games/Lumoria` - This is where game data will default to install

## My file paths look weird while running the Flatpak

This is normal. The Flatpak maps all paths to the sandboxed environment which will end up under `/run/user/<user_id>/doc/<somehash>`. We only have full access to `~/.var/app/net.windower.Lumoria` and when you use **Browse** you are granting permission to Lumoria to use that directory via **XDG Desktop Portals**.

## gamescope-session - Nothing Launches

If you are using Wine Wayland mode while running inside of Gamescope (Gaming Mode) and the game refuses to start, it might be caused due to Steam's overlay not being fully compatible with Wayland. To resolve go to `Manage Prefix` > `Advanced` and add an environment variable with a name of `LD_PRELOAD` and no value.

## Proton - Setting Your Primary Monitor Under Wayland

Under Wayland, sometimes **Final Fantasy XI** will launch on whatever display your mouse is currently active on. To get around this, both the **GE-Proton** and **proton-cachyos** Wine runners support setting the `WAYLANDDRV_PRIMARY_DISPLAY` environment variable. Lumoria can manage this for you by doing the following:

1. Click on **Manage Prefix**.
2. Go to the **Runners** tab.
3. Scroll down and find **Primary Wayland Monitor**.
4. Select one of the options.
5. Launch **Final Fantasy XI** and enjoy your time in **Vana'diel**.

## PlayOnline Viewer Closes After Splash Screen

This is a common issue if you are using the *GE-Proton* or *proton-cachyos* Wine runners under Wayland. To fix this, see [Proton - Setting Your Primary Monitor Under Wayland](#proton---setting-your-primary-monitor-under-wayland).
