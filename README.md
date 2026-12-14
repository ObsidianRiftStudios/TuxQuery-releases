<p align="center">
  <img src="tuxquery.png" alt="TuxQuery logo" width="280">
</p>

# TuxQuery

![Rust](https://img.shields.io/badge/Written%20in-Rust-orange?logo=rust&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Linux-blue?logo=linux&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-13-A81D33?logo=debian&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-26.04-E95420?logo=ubuntu&logoColor=white)
![Fedora](https://img.shields.io/badge/Fedora-45-51A2DA?logo=fedora&logoColor=white)
![Arch](https://img.shields.io/badge/Arch-rolling-1793D1?logo=archlinux&logoColor=white)
![License](https://img.shields.io/badge/License-Free%20for%20personal%20use-green)
![Downloads](https://img.shields.io/github/downloads/ObsidianRiftStudios/TuxQuery-releases/total?label=Downloads)

**Instant file search for Linux.** TuxQuery keeps an index of every file name on your computer in memory and updates it live as files change, so a search over millions of files takes a few milliseconds.

Made by [Obsidian Rift Studios](mailto:support@obsidianrift.net). Free for personal use.

## Screenshots

![The TuxQuery main window](docs/screenshots/main-window.png)

![Previewing a file in TuxQuery](docs/screenshots/file-preview.png)

![The TuxQuery search menu](docs/screenshots/search-menu.png)

## Download and install

Download the package for your system, and its `.sha256` file, from the [latest release](../../releases/latest).

| Your system | Package | Install with |
|---|---|---|
| Debian 13, Ubuntu 26.04 | `.deb` | `sudo apt install ./tuxquery_*_amd64.deb` |
| Fedora 45, Ultramarine 45 | `.rpm` | `sudo dnf install ./tuxquery-*.x86_64.rpm` |
| Arch, CachyOS, EndeavourOS | `.pkg.tar.zst` | `sudo pacman -U ./tuxquery-*-x86_64.pkg.tar.zst` |

All packages are for 64-bit x86 computers. Run the commands in the folder that holds the download.

To check a download, run this there. Each file it checks should be reported as `OK`:

```sh
sha256sum -c tuxquery*.sha256
```

Then start **TuxQuery** from your application menu, or run `tuxquery` in a terminal. The first scan runs in the background and the search window works while it finishes.

TuxQuery asks you to accept the license agreement ([EULA.txt](EULA.txt)): the `.deb` while installing, the other packages the first time you start it.

- **Requirements:** a graphical desktop (X11 or Wayland) for the search window. The command-line tools work without one.
- **Fedora:** the package needs Fedora 45's system libraries and will not run on older releases.
- **Arch-based systems:** update your system first. A distribution that trails behind Arch, such as Manjaro, may not yet have the libraries the package needs.
- **Network shares on Arch:** pacman does not install optional packages by itself. For SMB shares run `sudo pacman -S --needed polkit cifs-utils smbclient`, and for NFS shares `sudo pacman -S --needed polkit nfs-utils`.
- **Testing:** development has been on Debian 13. The Fedora and Arch packages are new and have had less testing.

To remove TuxQuery: `sudo apt remove tuxquery`, `sudo dnf remove tuxquery` or `sudo pacman -R tuxquery`.

## What it does

**Search**
- Results as you type, even over millions of files
- A rich query syntax: wildcards, `ext:`, `size:`, dates, attributes, regular expressions, match case, whole word, match path and more
- Sort by name, path, size, extension and dates; saved filters, bookmarks, search history and tabs
- Preview pane, thumbnails and media information

**Indexing**
- Indexes all local disks, or only the folders you choose, with exclusion settings
- Live updates through inotify, a cached index for instant startup, a change journal, and live sizes for files that are still being written
- **System-wide mode:** one shared service for every user on the computer, and each user sees only the files they are allowed to open (`sudo tuxquery system on`)
- Network mounts are recognized and handled

**Checks you can trust**
- `tuxquery verify` (or **Tools > Verify Index...**) reads your disks again from scratch and compares them with the index, and lists every file the index has wrong. Help > Verify the index explains the report

**Interfaces**
- Native desktop window with themes, fonts, colors and remappable keyboard shortcuts
- Command line: `tuxquery search`, `status`, `rescan`, `verify`
- Optional web interface (password protected, HTTP or HTTPS)
- Optional ETP/FTP server, and TuxQuery-to-TuxQuery servers so you can search another computer's index
- A small SDK so other programs, such as file managers, can use the index

**Languages:** English, Spanish, French, German, Portuguese, Italian, Russian, Simplified Chinese and Japanese. The translations are machine-drafted and have not yet been reviewed by native speakers, so corrections are welcome.

## Command line

```sh
tuxquery                                       # open the search window
tuxquery search "ext:pdf size:>1mb" -n 20      # search from a terminal
tuxquery verify                                # check the index against the disks
tuxquery autostart on                          # start the daemon at login
sudo tuxquery system on                        # one shared index for all users
tuxquery --version
```

Run `tuxquery` and press **F1** for the built-in help, which covers getting started, the search syntax, shortcuts and troubleshooting.

## Privacy and security

- TuxQuery does not collect or send any data about you or your files. The index stays on your computer
- The web interface, the ETP/FTP server and the TuxQuery server are **off by default**. If you turn them on, you choose the passwords and who can reach them
- Use encryption (TLS) where offered. The ETP/FTP protocol cannot encrypt, so use it only on a network you trust

## License

TuxQuery is **free for personal, non-commercial use**. It is closed-source software: you may not reverse engineer, modify or redistribute it, and commercial use needs written permission from Obsidian Rift Studios. The full terms are in [EULA.txt](EULA.txt). Open-source components used by TuxQuery are listed in the THIRD-PARTY-NOTICES file installed with the program (in `/usr/share/doc/tuxquery/` from the `.deb`, `/usr/share/licenses/tuxquery/` from the other packages).

## Support and commercial licensing

Questions, bug reports, translation corrections and commercial-use requests: **support@obsidianrift.net**

When reporting a problem, please include the output of `tuxquery --version`, or use **Help > About TuxQuery > Copy**.

---

© 2026 Obsidian Rift Studios. TuxQuery and the Obsidian Rift Studios name and logo are trademarks of Obsidian Rift Studios.


© 2026 Obsidian Rift Studios. TuxQuery and the Obsidian Rift Studios name and logo are trademarks of Obsidian Rift Studios.
