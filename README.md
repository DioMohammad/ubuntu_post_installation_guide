# Ubuntu Post-Installation Guide

This repository is my personal reference for setting up Ubuntu after a fresh installation. It contains the commands, applications, and GNOME extensions that I use or find useful.

**Target system:** Ubuntu 26.04 LTS (Desktop / GNOME)

Follow the sections as needed. Optional steps are not required for every installation.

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

If packages are held back because dependency changes are needed, preview a full upgrade before proceeding:

```bash
apt -s full-upgrade
```

If the proposed changes are acceptable:

```bash
sudo apt full-upgrade
```

> Unlike `apt upgrade`, `apt full-upgrade` can remove installed packages to resolve dependency changes. Review its proposed changes before confirming.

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

### Check Automatic Updates

Check the status and schedule of APT's automatic update tasks:

```bash
systemctl list-timers --all 'apt-daily*'
```

Review unattended-upgrade activity:

```bash
sudo tail -n 50 /var/log/unattended-upgrades/unattended-upgrades.log
```

> Automatic security updates are useful, but they consume network bandwidth. Review the current configuration before changing it. Keep security updates enabled unless you have a reliable manual update routine.

### Check the Firewall

```bash
sudo ufw status verbose
```

For a standalone laptop that does not require incoming connections, optionally enable the firewall:

```bash
sudo ufw enable
```

> Before enabling the firewall, allow any required incoming connections, such as SSH or local development services. Do not blindly enable it on a remote system.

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

Restore the default setting if needed:

```bash
gsettings reset org.gnome.shell.extensions.dash-to-dock click-action
```

> These commands require the Ubuntu Dock settings schema. Run them as your normal user, without `sudo`.

### Other Personal Settings

Review these settings after a fresh installation:

- Appearance: light/dark mode, accent color, and dock behavior.
- Mouse & Touchpad: scrolling, tap-to-click, and pointer speed.
- Keyboard: English and Persian input sources and custom shortcuts.
- Displays: resolution, scaling, and refresh rate.
- Power: screen timeout, automatic suspend, and power profile.

Set these according to your preferences in GNOME Settings.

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

> Use the Ubuntu repository by default. If a newer version is necessary, check whether the [LibreOffice PPA](https://launchpad.net/~libreoffice/+archive/ubuntu/ppa) supports your Ubuntu release before adding it. A PPA is not required for a normal installation.

### LaTeX (TeX Live)

For technical and scientific documents, including Persian documents with XeLaTeX.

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

### PDF Arranger (Optional)

Merge, split, rearrange, rotate, and crop PDF pages:

```bash
sudo apt install pdfarranger
```

## 6. Install Persian Fonts

Install Persian fonts using the [persian-fonts-linux](https://github.com/fzerorubigd/persian-fonts-linux) project by fzerorubigd.

Download the installation script first:

```bash
mkdir -p ~/Downloads
cd ~/Downloads
wget -O farsifonts.sh https://raw.githubusercontent.com/fzerorubigd/persian-fonts-linux/master/farsifonts.sh
```

Inspect the downloaded script before running it:

```bash
less farsifonts.sh
```

If the script and its sources are acceptable, run it:

```bash
bash farsifonts.sh
```

Refresh the font cache:

```bash
fc-cache -f
```

> This is a third-party script. Review its actions and font licenses before installation. If `wget` or `less` is missing, install it with `sudo apt install wget less`.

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

List enabled extensions:

```bash
gnome-extensions list --enabled
```

> Extensions may require updates after a GNOME upgrade. If an extension causes problems, disable it using Extension Manager. Clipboard history may retain sensitive copied text; configure its exclusions and history according to your needs.

## References

- [Ubuntu 26.04 LTS Desktop Documentation](https://ubuntu.com/desktop/docs/en/26.04/)
- [Ubuntu Packages](https://packages.ubuntu.com/)
- [GNOME Shell Extensions](https://extensions.gnome.org/)
- [Ubuntu Automatic Updates](https://ubuntu.com/os/docs/latest/how-to/software/updates/automatic-updates/)
