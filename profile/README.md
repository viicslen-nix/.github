<div align="center">

# ViicSlen's Nix

**Personal NixOS configuration, split into flakes you can browse and borrow from.**

[![NixOS unstable](https://img.shields.io/badge/NixOS-unstable-5277C3?style=flat-square&logo=nixos&logoColor=white)](https://nixos.org)
[![Home Manager](https://img.shields.io/badge/Home_Manager-modules-41439A?style=flat-square)](https://github.com/nix-community/home-manager)
[![flake-parts](https://img.shields.io/badge/built_with-flake--parts-7EBAE4?style=flat-square&logo=nixos&logoColor=white)](https://flake.parts)

</div>

[**nixos**](https://github.com/viicslen-nix/nixos) is the entry point. Everything else is a subflake it pulls in as an input. It's shaped around my hardware and habits, so borrow from it rather than applying it as-is.

### System

| Repo | What it is |
| --- | --- |
| [nixos](https://github.com/viicslen-nix/nixos) | Hosts, modules and presets for every machine |
| [lib](https://github.com/viicslen-nix/lib) | Shared Nix helpers for `nixos` and its subflakes |
| [packages](https://github.com/viicslen-nix/packages) | Local packages, with tooling that tracks and bumps upstream |
| [home](https://github.com/viicslen-nix/home) | Portable Home Manager shell modules, shared by NixOS and the phone |

### Desktop

| Repo | What it is |
| --- | --- |
| [niri](https://github.com/viicslen-nix/niri) | The niri desktop as one module: compositor, portals, settings, rules and keybinds |
| [dms](https://github.com/viicslen-nix/dms) | DankMaterialShell, its plugins and greeter, as one flake input |
| [hyprland](https://github.com/viicslen-nix/hyprland) | Hyprland configuration |

### Editors & tools

| Repo | What it is |
| --- | --- |
| [nixvim](https://github.com/viicslen-nix/nixvim) | Standalone Neovim built with NixVim |
| [emacs](https://github.com/viicslen-nix/emacs) | Emacs (evil + eglot), mirroring the NixVim setup |
| [zed](https://github.com/viicslen-nix/zed) | The Zed editor, its extensions and a Home Manager module |
| [ai](https://github.com/viicslen-nix/ai) | AI harness configuration: shared config and per-harness modules |

### Other devices

| Repo | What it is |
| --- | --- |
| [android](https://github.com/viicslen-nix/android) | nix-on-droid with the same shell setup as every NixOS machine |
| [rpi5-vtt](https://github.com/viicslen-nix/rpi5-vtt) | Raspberry Pi 5 Wi-Fi access point running Foundry VTT, for tabletop sessions anywhere |
