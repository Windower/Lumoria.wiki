<h1 align="center">
      <img align="center" src="https://github.com/user-attachments/assets/7d95d29d-3169-4734-8e5e-f33f8e06aa10" alt="Lumoria" width="175">
</h1>

## How to install

### Installing using Flatpak

While the eventual goal is to get on Flathub, we want to work out the rough edges before submission. The testing repository can be installed using the below commands.

***Note***: You need to have [Flathub](https://flathub.org/en/setup) installed on your device first.

```sh
flatpak remote-add --if-not-exists --user lumoria https://lumoria.windower.net/repo/lumoria.flatpakrepo
flatpak install --user -y lumoria net.windower.Lumoria
```

#### Verifying releases

Flatpak releases are signed with GPG. The public key is bundled in the `.flatpakrepo` file.

Fingerprint: `75DC 1210 5CCA A971 94A6 7D07 9FE9 2A31 9A93 0950`

### Building from source

See [Building](https://github.com/Windower/Lumoria/wiki/Building) in the wiki for instructions.

