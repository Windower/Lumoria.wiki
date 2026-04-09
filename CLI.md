Lumoria has a very minimal CLI to be able to launch prefixes from scripts. Note that you cannot run the game in a headless state. You must  launch these commands from a session that has a display configured.

## Flatpak
```sh
flatpak run net.windower.Lumoria -h
```

## System Package Manager / Built From Source

If you built Lumoria from source or installed a community managed release, you will need to replace `flatpak run net.windower.Lumoria` with `lumoria`.

```sh
lumoria -h
```

## CLI Help Output

```sh
Usage: lumoria <command> [options]

Commands:
  version                    Print version
  help                       Show this help
  list                       List configured prefixes
  launch <prefix-id> [--entrypoint ID] [--exe PATH]
                             Launch a prefix
```

## Launching a prefix from the command line

First, get prefix-id from the list subcommand

```sh
flatpak run net.windower.Lumoria list
```

You should see output similar to the below output. The first thing listed is the `prefix-id`. Ex: `prefix-1`

```
prefix-1	prefix-1	/home/ry/.var/app/net.windower.Lumoria/data/prefixes/prefix-1
  pol	PlayOnline Viewer
  pol-config	PlayOnline Config
  ffxi-config	Final Fantasy XI Config
  ffxi-padconfig	FFXI Gamepad Config
  windower	Windower [default]
  windower4-profile:default	Windower - Profile (Default)
```

By default if you do not specify a specific `entrypoint-id`, you will launch that prefixes default entrypoint.

```sh
flatpak run net.windower.Lumoria launch prefix-1
```

To launch a specific entrypoint you can do so by passing `--entrypoint` to the launch subcommand. For example to launch the Windower default profile you would run:

```sh
flatpak run net.windower.Lumoria launch prefix-1 --entrypoint windower4-profile:default
```
