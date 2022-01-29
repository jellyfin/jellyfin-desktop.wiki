### How to install on Linux (Works with Ubuntu and Debian)

**Download the package.**
You can download the package from [https://github.com/jellyfin/jellyfin-media-player/releases](https://github.com/jellyfin/jellyfin-media-player/releases).

For instance, you can run:
```bash
version=$(curl --head https://github.com/jellyfin/jellyfin-media-player/releases/latest | tr -d '\r' | grep '^location' | sed 's/.*\/v//g')
wget "https://github.com/jellyfin/jellyfin-media-player/releases/download/v$version/jellyfin-media-player_$version-1_amd64-$(grep VERSION_CODENAME /etc/os-release | cut -d= -f2).deb" -O jmp.deb
```

**Install the package. (Includes dependencies)**
```bash
sudo apt install ./jmp.deb
```

**Delete the installation package.**
```bash
rm jmp.deb`
``` 

### Other Options
 - (Flatpak)[https://flathub.org/apps/details/com.github.iwalton3.jellyfin-media-player] - Works on all distributions 
 - [Arch Linux AUR](https://aur.archlinux.org/packages/jellyfin-media-player/) (Community Maintained)
 - [OpenSUSE](https://build.opensuse.org/package/show/home:playablepliable/jellyfin-media-player) (Community Maintained)
 - [Gentoo](https://packages.gentoo.org/packages/media-video/jellyfin-media-player) (Community Maintained)
 - [NixOS](https://search.nixos.org/packages?channel=21.11&show=jellyfin-media-player&from=0&size=50&sort=relevance&type=packages&query=jellyfin-media-player) (Community Maintained)
 
