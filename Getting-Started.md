Because supporting packages for individual Linux distributions requires a considerable amount of effort, we have focused our time on delivering a stable Flatpak experience. In the future we may look at expanding builds to other platforms.

## Installing using Flatpak

While the eventual goal is to get on Flathub, we want to work out the rough edges before submission. The testing repository can be installed using the below commands.

***Important***: You need to have [Flathub](https://flathub.org/en/setup) installed on your device first.

```sh
flatpak remote-add --if-not-exists --user lumoria https://lumoria.windower.net/repo/lumoria.flatpakrepo
flatpak install --user -y lumoria net.windower.Lumoria
```

After that, **Lumoria** should show up like most apps under `Games`. 

#### Updating Lumoria

```sh
flatpak update --user -y net.windower.Lumoria
```

#### Manually running from the command line

```sh
flatpak run net.windower.Lumoria
```

### Verifying releases

Flatpak releases are signed with GPG. The public key is bundled in the `.flatpakrepo` file.

Fingerprint: `75DC 1210 5CCA A971 94A6 7D07 9FE9 2A31 9A93 0950`

## Community Maintained Releases

#### Arch Linux / AUR ([@rysas](https://github.com/rysas)):
paru:
```sh
paru -S lumoria
```
yay:
```sh
yay -S lumoria
```

## Building from source

See [Building](https://github.com/Windower/Lumoria/wiki/Building) for instructions.
