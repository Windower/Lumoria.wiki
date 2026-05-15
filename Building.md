## Dependencies

Flatpak SDK:

```sh
flatpak remote-add --if-not-exists --user flathub https://dl.flathub.org/repo/flathub.flatpakrepo
flatpak install --user -y flathub org.flatpak.Builder org.gnome.Sdk//50 org.gnome.Platform//50 org.freedesktop.Sdk.Extension.vala//25.08
```

Arch:

```sh
sudo pacman -S --needed \
  base-devel \
  vala \
  meson \
  gtk4 \
  glib2 \
  libadwaita \
  json-glib \
  libxml2 \
  libsoup3 \
  libgee \
  libarchive \
  libmspack \
  vte4 \
  libmanette \
  libportal \
  libportal-gtk4 \
  libgit2-glib
```

## Development

### Flatpak:

**Only build:**
```sh
make flatpak.dev.build
```

**Build and run:**
```
make flatpak.dev.run
```

### Host:

```sh
make host
make host-run
```