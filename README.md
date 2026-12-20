# OpenMausBot pacman repository

Unofficial Arch Linux x86_64 repository for [OpenMausBot](https://github.com/milind-soni/OpenMausBot).

GitHub Actions checks upstream stable releases daily, builds the source with upstream's Electron Builder pacman target, tests installation in Arch Linux, and publishes the resulting package and repository database to the `pacman` GitHub release. Manual builds are available in the Actions tab.

## Installation

Add the following to `/etc/pacman.conf` after the official repositories:

```ini
[openmausbot]
SigLevel = Optional
Server = https://github.com/adttsonaisse/openmausbot-pacman/releases/download/pacman
```

Then install:

```sh
sudo pacman -Syu openmausbot
```

Future updates are installed with `sudo pacman -Syu`. The packages are currently unsigned; the repository uses HTTPS and the database contains package checksums. Only add the repository if you trust its maintainer.

Upstream source is licensed under Apache-2.0. The packaged application includes upstream and third-party license notices.
