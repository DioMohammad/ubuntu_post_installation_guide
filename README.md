# Ubuntu Post-Installation Guide

This repository is my personal reference for setting up Ubuntu after a fresh installation. It contains the commands, applications, and GNOME extensions that I use or find useful.

**Target system:** Ubuntu 26.04 LTS (Desktop / GNOME)

## Table of Contents

1. [Update, Upgrade and Maintain the System](#1-update-upgrade-and-maintain-the-system)
2. [Install the Full Ubuntu Desktop](#2-install-the-full-ubuntu-desktop)
3. [Enable Multimedia Support](#3-enable-multimedia-support)
4. [Customize GNOME](#4-customize-gnome)
5. [Install Useful Applications](#5-install-useful-applications)
6. [Install Persian Fonts](#6-install-persian-fonts)
7. [Install GNOME Extensions](#7-install-gnome-extensions)

## 1. Update, Upgrade and Maintain the System

Refresh the package index and install available updates:

```bash
sudo apt update && sudo apt upgrade
```

Restart if required:

```bash
sudo reboot
```

### Remove Unused Packages and Clean the APT Cache

```bash
sudo apt autoremove
sudo apt autoclean
```

> Review the list of packages before confirming removal. `autoclean` removes cached packages that can no longer be downloaded.

## 2. Install the Full Ubuntu Desktop

**Optional:** If Ubuntu was installed with the default/minimal application selection, install the standard desktop metapackage with its recommended applications.

Preview the packages that will be installed:

```bash
apt -s install ubuntu-desktop
```

Install the full desktop package:

```bash
sudo apt install ubuntu-desktop
```

> Skip this step if the installed desktop already contains everything you need.

## 3. Enable Multimedia Support

Install additional media codecs and related packages:

```bash
sudo apt install ubuntu-restricted-extras
```

> Some multimedia packages and fonts may require accepting license terms during installation.

## 4. Customize GNOME

### GNOME Tweaks

Additional desktop customization options:

```bash
sudo apt install gnome-tweaks
```

### Extension Manager

Browse, install, update, and configure GNOME Shell extensions:

```bash
sudo apt install gnome-shell-extension-manager
```

### Enable Click-to-Minimize

Minimize an application by clicking its icon in the Ubuntu Dock:

```bash
gsettings set org.gnome.shell.extensions.dash-to-dock click-action 'minimize'
```

Check the current setting:

```bash
gsettings get org.gnome.shell.extensions.dash-to-dock click-action
```

## 5. Install Useful Applications

### VLC

Multimedia player with support for many audio and video formats:

```bash
sudo apt install vlc
```

### LibreOffice

Office suite for documents, spreadsheets, and presentations:

```bash
sudo apt install libreoffice
```

> If a newer version is necessary, check the [LibreOffice PPA](https://launchpad.net/~libreoffice/+archive/ubuntu/ppa).

### LaTeX (TeX Live)

For technical and scientific documents.

Option 1 — smaller installation:

```bash
sudo apt install texlive-latex-recommended texlive-latex-extra texlive-xetex
```

Option 2 — full installation:

```bash
sudo apt install texlive-full
```

> Choose one option. The full installation includes many packages, fonts, and language collections, and requires significantly more disk space and download bandwidth. Additional packages may be needed with the smaller installation depending on the document.

### TeXstudio

LaTeX editor:

```bash
sudo apt install texstudio
```

### Foliate

E-book reader supporting several e-book formats. Thanks to [johnfactotum](https://github.com/johnfactotum/foliate).

```bash
sudo apt install foliate
```

## 6. Install Persian Fonts

Install Persian fonts using the [persian-fonts-linux](https://github.com/fzerorubigd/persian-fonts-linux) project by fzerorubigd.

Download the installation script first:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/fzerorubigd/persian-fonts-linux/master/farsifonts.sh)"
```

## 7. Install GNOME Extensions

Open Extension Manager and search for the following extensions. Install only versions compatible with the installed GNOME Shell version:

```bash
gnome-shell --version
```

| Extension | Description |
| --- | --- |
| [Vitals](https://extensions.gnome.org/extension/1460/vitals/) | Monitor CPU, memory, temperature, fan speed, and other system sensors when available. |
| [Blur My Shell](https://extensions.gnome.org/extension/3193/blur-my-shell/) | Add blur effects to the top panel, dock, and overview. |
| [Clipboard Indicator](https://extensions.gnome.org/extension/779/clipboard-indicator/) | Access clipboard history from the top panel. |
| [Caffeine](https://extensions.gnome.org/extension/517/caffeine/) | Temporarily prevent screen blanking and automatic suspend. |
| [Bing Wallpaper](https://extensions.gnome.org/extension/1262/bing-wallpaper-changer/) | Set the daily Bing image as the desktop wallpaper. |
| [Apps Menu](https://extensions.gnome.org/extension/6/applications-menu/) | Add a category-based applications menu to the top panel. |
| [Simple Break Reminder](https://extensions.gnome.org/extension/6568/simple-break-reminder/) | Receive reminders to take breaks. |
