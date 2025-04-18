## Installation Instructions

The app is available for Windows and Linux. One was unable to port the app to Android since Qt Webengine is still not available for Android. Qt Webview is deprecated. To see all available installation files, check [DAWN Public Archives](https://archive.dawn.org.in/DAWN/Projects/wikiLYNX/downloads). All project files from DAWN are hosted here.

### Windows 

wikiLYNX Browser is available as an installation for Windows 10 and above. Download the online installer from [here](https://github.com/flamboyantpenguin/wikiLYNX/releases/latest/download/wikiLYNX_win_installer_amd64.exe). You can update wikiLYNX using the MaintenanceTool from Start Menu.

| Platform | Recommended Version  | Autoupdate Support | System Architecture |
| ---------|----------------------|------------------- | --------------------|
| [<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/8/87/Windows_logo_-_2021.svg/240px-Windows_logo_-_2021.svg.png" width=64>](https://github.com/flamboyantpenguin/wikilynx/releases/latest/download/wikiLYNX_win_installer_amd64.exe) | Windows 10 or above | ☑️ | x86_64 |

Please feel free to let me know if you're interested in building wikiLYNX for Windows 7 and 8.1.

### Linux

wikiLYNX is available for Debian, RPM and Arch Linux users. You can download the DEB and RPM files from GitHub releases page or from [DAWN Public Archives](https://archive.pcland.co.in/DAWN/Projects/wikiLYNX). wikiLYNX is available on AUR for Arch Linux users.

| Distribution | Autoupdate Support | Recommended Version     | System Architecture |
| ------------ |------------------- | ------------------------| --------------------|
| [<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/6/66/Openlogo-debianV2.svg/1200px-Openlogo-debianV2.svg.png" width=64>](https://github.com/flamboyantpenguin/wikilynx/wiki/Game-%7C-Installation#debian-ubuntu-zorin-os-etc)  | ☑️ | Debian 11 or above (20.04 LTS or above) | amd64, i386, arm64, armhf |
| [<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/3/3f/Fedora_logo.svg/2048px-Fedora_logo.svg.png" width=64>](https://github.com/flamboyantpenguin/wikilynx/wiki/Game-%7C-Installation#fedora-rpm)     | ☑️ | 39 or above | amd64, arm64 |
| [<img src="https://cdn0.iconfinder.com/data/icons/flat-round-system/512/archlinux-1024.png" width=64>](https://github.com/flamboyantpenguin/wikilynx/wiki/Game-%7C-Installation#arch-linux-aur) | ☑️ | Built from source | amd64, arm64 |
| [<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/7/73/App-image-logo.svg/2048px-App-image-logo.svg.png" width=64>](https://github.com/flamboyantpenguin/wikilynx/wiki/Game-%7C-Installation#appimage)                                                       | ❎ | glibc2.31 or above | amd64, i386, arm64, armhf |

| [<img src="https://flathub.org/api/badge?svg&locale=en&light">](https://flathub.org/apps/in.org.dawn.wikilynx) | 
| -------- | 

#### Debian (Ubuntu, Zorin OS etc) 

Download the respective deb file for your system architecture from [here](https://github.com/flamboyantpenguin/wikiLYNX/releases/latest).

To install, open it with Software in GNOME or Discover in KDE or any other graphical package manager. To install using `apt` in cli, run the command

```bash
sudo apt install ./wikilynx_1.5.6-3_amd64.deb
```

You can also install by adding DAWN APT Repository

```bash
sudo sh -c "curl https://repo.dawn.org.in/.keys/dawn-repo.gpg >> /usr/share/keyrings/dawn-repo.gpg" 
sudo sh -c "echo deb [signed-by=/usr/share/keyrings/dawn-repo.gpg] https://repo.dawn.org.in/apt stable main > /etc/apt/sources.list.d/dawn.list" 
sudo apt update && sudo apt install wikilynx
```

Use `apt modernize-sources` to convert the source to the new `.sources` format

#### Fedora (RPM)

First, download the `.rpm` file from [here](https://github.com/flamboyantpenguin/wikilynx/releases/latest) for your respective distribution. 

To install it, open it with a supported package manager or run the command 

```bash
sudo dnf install ./wikilynx-1.5.6-3.fc<ver>.x86_64.rpm # Replace <ver> with your Fedora version (fc39, fc40 or fc41) 
```

You can also install by adding DAWN RPM repository

Fedora 41

```bash
sudo dnf config-manager addrepo --from-repofile=https://repo.dawn.org.in/rpm/dawn.repo
sudo dnf install wikilynx
```

Fedora 40

```bash
sudo dnf config-manager --add-repo https://repo.dawn.org.in/rpm/dawn.repo
sudo dnf install wikilynx
```

#### Arch Linux (AUR)

Install using `yay` or any other `AUR` helper.

##### yay

```bash
yay -S wikilynx
```

##### makepkg

```bash
git clone https://aur.archlinux.org/packages/wikilynx
cd wikilynx
makepkg -si
```

#### AppImage

After spending a good amount of time meddling, I have managed to deploy wikiLYNX as an AppImage. Since it's compiled in Debian 11 with Qt 5.15.2, it should be supported in most of the systems. All you have to do is download from [GitHub release page](https://github.com/flamboyantpenguin/wikilynx/releases/latest) the file and run it. 

It's available for `amd64`, `i386`, `arm64` and `armhf` for Debian 11 and above. 

> [!IMPORTANT] 
> AppImages for `i386` and `armhf` may not work on `amd64` and `arm64` hosts respectively without some libraries. This means you're adviced to use the right AppImage for the right host architecture 

#### Build from Source

You can also install the app by building from source using cmake.

Prerequisites: Check [Dev | Basics](https://github.com/flamboyantpenguin/wikilynx/wiki/Dev-%7C-Basics#building-from-source--linux) section for more info 

```bash
git clone https://github.com/flamboyantpenguin/wikilynx
cd wikilynx/wikiLYNX
cmake . && make
sudo make install
```

### macOS

Currently, wikiLYNX is not available for macOS. If one's interested in seeing wikiLYNX for macOS, do let me know. 

## Updates

To update wikiLYNX, you can use the Maintenance Tool in Windows or update packages via your respective package managers for Linux. You can access Maintenance Tool from wikiLYNX start menu folder. 

AppImage users have to manually download the latest version from GitHub release page. 
