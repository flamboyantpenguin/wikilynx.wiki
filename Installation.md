## Installation Instructions

The app is available for Windows and Linux. One was unable to port the app to Android since Qt Webengine is still not available for Android. Qt Webview is deprecated. To see all available installation files, check [DAWN Public Archives](https://archive.pcland.co.in/DAWN/Projects/wikiLYNX). All project files from DAWN are hosted here.

### Windows

wikiLYNX Browser is available as an installation for Windows 10 and above. Download the online installer from [here](https://github.com/flamboyantpenguin/wikiLYNX/releases/latest/download/wikiLYNX_win_installer_amd64.exe). You can update wikiLYNX using the MaintenanceTool from Start Menu.

| Platform                                                                                                                 | Availability | System Architecture |
| -------------------------------------------------------------------------------------------------------------------------|------------- | --------------------|
| [Windows 10/11](https://github.com/flamboyantpenguin/wikiLYNX/releases/latest/download/wikiLYNX_win_installer_amd64.exe) |      ☑️      |  amd64              |
| Windows 8.1                                                                                                              |      ❎      |  NULL               |
| Windows 7                                                                                                                |      ❎      |  NULL               |

Please feel free to let me know if you can help me build wikiLYNX for Windows 7 and 8.1.

### Linux

wikiLYNX is available for Debian, RPM and Arch Linux users. You can download the DEB and RPM files from GitHub releases page or from [DAWN Public Archives](https://archive.pcland.co.in/DAWN/Projects/wikiLYNX). wikiLYNX is available on AUR for Arch Linux users.

| Distribution                                                                                                          | Autoupdate Support | Recommended Version     | System Architecture |
| --------------------------------------------------------------------------------------------------------------------- |------------- | ------------------------| --------------------|
| [Ubuntu (Debian)](https://github.com/flamboyantpenguin/wikiLYNX/releases/latest)  |      ☑️      | 22.04 LTS or above      |  amd64, i386, arm64, armhf    |
| [Fedora (RPM)](https://github.com/flamboyantpenguin/wikiLYNX/releases/latest)     |      ☑️      | 40, 41                      |  amd64, arm64          |
| [Arch Linux (AUR)](https://aur.archlinux.org/packages/wikilynx)                                                       |      ☑️      | Built from source       |  amd64, arm64                |
| [AppImage](https://github.com/flamboyantpenguin/wikilynx/releases/latest/download/wikiLYNX-1.3.0-x86_64.AppImage)                                                       |      ❎      | glibc2.31 or above       |  amd64                |

#### Ubuntu (Debian)

Download the respective deb file for your system architecture from [here](https://github.com/flamboyantpenguin/wikiLYNX/releases/latest).

To install, open it with Software in GNOME or Discover in KDE or any other graphical package manager. To install using `apt` in cli, run the command

```bash
sudo apt install ./wikilynx_1.3.0-1_amd64.deb
```

You can also install by adding DAWN APT Repository

```bash
sudo sh -c "curl https://repo.pcland.co.in/.keys/dawn-pgp.public >> /usr/share/keyrings/dawn-pgp.public" 
sudo sh -c "echo deb [signed-by=/usr/share/keyrings/dawn-pgp.public] https://repo.pcland.co.in/apt stable main > /etc/apt/sources.list.d/dawn.list" 
sudo apt update && sudo apt install wikilynx
```

#### Fedora (RPM)

Download rpm from [here](https://github.com/flamboyantpenguin/wikiLYNX/releases/latest).

To install it, open it with a supported package manager or run the command

```bash
sudo dnf install ./wikilynx-1.3.0-1.fc41.x86_64.rpm
```

You can also install by adding DAWN RPM repository

Fedora 41

```bash
sudo dnf config-manager addrepo --from-repofile=https://repo.pcland.co.in/rpm/dawn.repo
sudo dnf install wikilynx
```

Fedora 40

```bash
sudo dnf config-manager --add-repo https://repo.pcland.co.in/rpm/dawn.repo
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

After spending a good amount of time meddling, I have managed to deploy wikiLYNX as an AppImage. Since it's compiled in Ubuntu 20.04 LTS with Qt 5.15.2, it should be supported in most of the systems. All you have to do is download the file and run it. 

Currently it's available for x86_64 only. Download the latest one from [here](https://github.com/flamboyantpenguin/wikilynx/releases/latest/download/wikiLYNX-1.3.0-x86_64.AppImage)

#### Build from Source

You can also install the app by building from source using cmake.

Prerequisites: cmake, qt6-webengine-dev

```bash
git clone https://github.com/flamboyantpenguin/wikilynx
cd wikilynx/wikiLYNX
cmake . && make
sudo make install
```

### macOS

Currently, wikiLYNX is not available for macOS. One is invited to raise suggestions on how the app can be packaged for macOS users.

## Updates

To update wikiLYNX, you can use the Maintenance Tool in Windows or update packages via your respective package managers for Linux. You can access Maintenance Tool from wikiLYNX start menu folder.
