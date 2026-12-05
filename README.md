# Dotfiles

Personal configuration files and independent installers for my **Hyprland**, **KDE Plasma**, and **Kitty** setups.

> **Status:** Work in progress. Installers and configuration files are being prepared and have not yet been published.

## Repository layout

```text
dotfiles/
├── LICENSE
├── README.md
├── Hyprland/
│   ├── install.sh
│   └── ...
├── KDE/
│   ├── install.sh
│   └── ...
└── Kitty/
    ├── install.sh
    └── ...
```

Each folder is self-contained and has its own installer. You can install any setup independently without removing or overwriting the others.

### Hyprland

Contains the Hyprland desktop configuration and its related components, such as Caelestia, Waybar, launchers, and theming.

### KDE

Contains KDE Plasma configuration and related desktop settings.

### Kitty

Contains the terminal environment configuration: **Kitty**, **Zsh**, **Starship**, and the selected Zsh plugins. The folder is named `Kitty`, but its installer handles the complete terminal setup.

## Install

The install commands will be documented here once the installers are ready and tested.

## Installer principles

- Detect the current distribution and supported package manager.
- Support Arch Linux and Arch-based distributions, including CachyOS.
- Install only the packages needed by the selected setup.
- Back up existing configuration files before applying this repository's versions.
- Avoid changing the active display manager or enabling unrelated system services.
- Keep Hyprland, KDE Plasma, and the Kitty terminal setup independent.
- Show planned changes and ask before making system-level changes.

## Notes

These are personal configurations. Review the files and installer before running them, and adapt hardware-specific settings to your machine.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
