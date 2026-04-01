## gamescope-session - Nothing Launches

If you are using Wine Wayland mode while running inside of Gamescope (Gaming Mode) and the game refuses to start, it might be caused due to Steam's overlay not being fully compatible with Wayland. To resolve go to `Manage Prefix` > `Advanced` and add an environment variable with a name of `LD_PRELOAD` and no value.  