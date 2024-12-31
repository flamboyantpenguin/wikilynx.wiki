wikiLYNX is made using Qt6 WebEngine. As of now the source is compatible for Windows and Linux (should be compatible for macOS as well). You can contribute to the project by adding a PR to this repo. Do follow basic contribution guidelines. You can also open issues here. If you want to contribute to the project but is unsure where to get started, read this section or contact me at [penguin@pcland.co.in](mailto:penguin@pcland.co.in).

### Getting Started

To compile this project, you need to install Qt6 from their online installer or from your respective package managers. This project uses cmake for compilation.

### Building from Source | Windows

#### Install Git

Git for Windows can be installed from [git-scm](https://git-scm.com/downloads/win).

#### Install Qt6

Install Qt6 using their [online installer](https://doc.qt.io/qt-6/qt-online-installation.html). Install the following components.

- Qt WebEngine
- Qt Positioning
- Qt WebChannel
- Qt Desktop (MSVC)
- CMake (You can install cmake manually as well)

I personally prefer Qt Creator for Qt projects since it's easier to edit the ui in Qt Creator.

#### Install MSVC

The app can be compiled using GCC or MSVC. However for Windows, Qt WebEngine won't be supported if you use GCC. If you use MSVC to compile the project along with Windows SDK, the Windows themeing will be applied to the project and it actually looks good :).

To install MSVC, download Visual Studio 2022. You need not install the entire workload for Desktop C++ development. The following components are necessary.

- MSVC
- Windows SDK

#### Install CMake

CMake can be installed via Qt Installer or from [their website](https://cmake.org/download/).

### Building from Source | Linux

#### Installation

You can install Qt6, gcc and cmake from your package manager.

For Ubuntu

```bash
sudo apt install qt6-webengine-dev cmake git libgl1-mesa-dev 
```

For Fedora

```bash
sudo dnf install qt6-qtwebengine-devel cmake git
```

For Arch Linux

```bash
sudo pacman -S qt6-webengine cmake base-devel git
```

### Clone the Repository

To clone the repository, copy the project GitHub URL.

```bash
git clone https://github.com/flamboyantpenguin/wikilynx
```

### Build the project

```bash
cd wikilynx/wikiLYNX
cmake .
cmake --build
```

### Contribute

Use any IDE like Qt Creator to modify the files. Do note the following before you submit a Pull Request.

- Respect everyone
- Follow exisiting project structure
- Follow contribution guidelines
- Check changes before you commit them
- Avoid adding secrets, build files or user configurations to commits

The source files are in wikiLYNX directory.

- wikiLYNX/header contains the necessary C++ header files
- wikiLYNX/ui contains the Qt UI files
- wikiLYNX/assets contains the assets for the game
- wikiLYNX/debian contains debian packaging info