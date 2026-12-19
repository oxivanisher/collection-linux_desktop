## 2026-12-19
* Bump for nextcloud_client to mask failing and conflicting user unit.
* Bump for keepassxc to force use packages from PPA

## 2026-10.15
* Bump for keepassxc to install from flathub if ppa is not available

## 2026-09-30
* Bump for nas_mounts to support GVFS options

## 2026-08-10
* Fix xml namespace in url_file_handler role

## 2026-08-09
* Add url_file_handler role

## 2026-07-22
* Bump for linting improvements

## 2026-05-08
* Bump for github.com workflow action version upgrade

## 2026-05-07
* Bump howdy role to reduce changes
* Bump keepassxc role to reduce changes
* Bump nextcloud_client role to reduce changes
* Bump signal_desktop role to reduce changes
* Bump sublime role to reduce changes
* Bump vivaldi role to reduce changes
* Bump vscode role to reduce changes

## 2026-04-01 (2)
* Remove redundant become_user: root in all roles

## 2026-04-01
* nas_mounts: fix cifspw credentials file permissions to 0600
* wol: use systemd_service module instead of generic service module

## 2026-03-27
* Bump for optimized loop output

## 2026-02-24
* Bump for gnome_loginscreen_configure to support show users on login screen
* Bump for ubuntu_update_manager for Ansible 2.4 deprication

## 2026-02-23
* Bump for nextcloud_client bugfix
* Bump for keepassxc bugfix

## 2026-01-28
* Bump for vivaldi bugfix (fix repo URL)

## 2025-11-30
* Add Element (Matrix UI) role

## 2025-11-23
* Ansible 2.5 porting in all roles

## 2025-10.05
* Lookup user homes instead of guesstimating

## 2025-10-02
* Bump for deb822 repo dependency python3-debian

## 2025-09-07
* Bump for Kodi role bugfix

## 2025-08-29
* Bump for Kodi role for background images

## 2025-05-29
* Bump for obsidian bugfix
* Bump for prusaslicer bugfix

## 2025-05-24
* Add flatpak_update role to collection

## 2025-05-08
* Bump for desktop app roles to fix check mode
* Bump for obsidian to ensure snapd is installed
* Add prusaslicer role
* Only run gnome_disable_initial_setup role when ansible_facts.distribution == Ubuntu
* Only run gnome_longinscreen_configure when the gdm3 package is installed
* Bump for vscode role to use a deb822 source file again
* Bump for vivaldi role to ensure a deb822 source file
* Handling sources for Linux Mint
* Bump for nextcloud role to install correct filemanager extensions

## 2025-05-02
* Bump for change nas_mount role (might have security implications!)

## 2025-02-22
* Bump for bugfix in gnome_disable_inital_setup role

## 2025-02-08
* Bump for all roles to remove unused tests directory to make linter happy
* Bump for nas_mounts now adding _netdev option
* Everything is now correctly linted

## 2024-12-29
* Bump for nextcloud client role
* Bump for howdy role

## 2024-10-01
* Bump for gnome_loginscreen_configure role

## 2024-09-28
* Bump for fonts role. Attention: Fonts files location changed

## 2024-09-27
* Bump for gnome_loginscreen_configure role. Attention: Variable names changed

## 2024-09-18
* Bump for howdy role

## 2024-09-03
* Add role ubuntu_update_manager

## 2024-08-12
* Bump wold role (only setup WOL for ethernet interfaces)

## 2024-07-18
* Add obsidian role
* Bump spotify role (just adding a readme)

## 2024-06-28
* Adding pipeline badge
* Adding supported minimal version for linter
* Improve readme

## 2024-04-28
* Update kodi role to use flatpak instead of no longer maintained PPA repo on Ubuntu
* Fix variable names for kodi role
