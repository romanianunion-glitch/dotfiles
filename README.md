# Dotfiles

Personal configuration files and independent installers for my **Hyprland** and **KDE Plasma** setups.

> **Status:** Work in progress. Installers and configuration files are being prepared and have not yet been published.

## Repository layout

```text
dotfiles/
├── LICENSE
├── README.md
├── Hyprland/
│   ├── install.sh
│   └── ...
└── KDE/
    ├── install.sh
    └── ...
```

Each environment is self-contained. You can install either setup without removing or overwriting the other.

## Install

The install commands will be documented here once the installers are ready and tested.

## Installer principles

- Detect the current distribution and supported package manager.
- Support Arch Linux and Arch-based distributions, including CachyOS.
- Install only the packages needed by the selected environment.
- Back up existing configuration files before applying this repository's versions.
- Avoid changing the active display manager or enabling unrelated system services.
- Keep Hyprland and KDE Plasma independent.
- Show planned changes and ask before making system-level changes.

## Notes

These are personal configurations. Review the files and installer before running them, and adapt hardware-specific settings to your machine.

## License

This repository is licensed under the MIT License. See [LICENSE](LICENSE).
