<div align="center">

# JhyalOS

**A NAS your family can use.**

JhyalOS turns a PC or a Raspberry Pi into a home server for your photos, films and documents.<br>
You run it from a desktop in your browser, in plain words, with no command line needed.

[Website and guide](https://jhyalos.github.io/JhyalOS/) · [Install](https://jhyalos.github.io/JhyalOS/help/install.html) · [Releases](https://github.com/JhyalOS/JhyalOS/releases) · [Report a problem](https://github.com/JhyalOS/JhyalOS/issues/new/choose)

<img src="https://jhyalos.github.io/JhyalOS/help/img/desktop.webp" alt="The JhyalOS desktop: app icons on the left, widgets for health, storage and the system on the right, over a picture of mountains at night" width="860">

</div>

> [!IMPORTANT]
> **There is no release yet.** JhyalOS works in virtual machines and is getting ready for its first test release. Watch this repository (**Watch → Custom → Releases**) to hear when it is out. Until it has been proven on real computers, keep another copy of everything you put on it.

## What it does

- **Keeps your files safe.** Drives are joined into a pool that survives one or two failing, every file is checked for damage, and hourly snapshots let you take back a deleted or changed file. Locked snapshots and a ransomware guard stop anything from wiping them.
- **Shares them with everyone at home.** Folders appear on Windows, Mac and Linux computers, with read, write or no access per person. Anyone can browse, upload and share a link from the web.
- **Runs apps in one click.** 77 tested apps, such as Immich for phone photos, Jellyfin and Plex for films, Paperless for documents and Home Assistant. Each gets its own folder, a memory limit, and a copy taken before every update, so a bad update can be undone.
- **Keeps a copy somewhere else.** Encrypted to Backblaze B2, other S3 storage, or a computer at a friend's house, and folder by folder to another JhyalOS box.
- **Tells you when something is wrong**, on your phone through the free ntfy app, by email or by webhook, in words that say what to do.
- **Works away from home** through Tailscale, with no ports opened on your router.
- **Speaks your language.** English, Nepali, Hindi, Spanish, French, German, Portuguese, Russian, Japanese and Chinese. Each person picks their own.

<table>
<tr>
<td width="50%"><img src="https://jhyalos.github.io/JhyalOS/img/storage.webp" alt="The Storage window: a pool called tank, healthy, with its four drives each marked as working"><br><sub>Storage, in plain words</sub></td>
<td width="50%"><img src="https://jhyalos.github.io/JhyalOS/img/apps.webp" alt="The Apps window listing six installed apps, all running, each with Open, Stop and Manage"><br><sub>Apps, installed in one click</sub></td>
</tr>
<tr>
<td><img src="https://jhyalos.github.io/JhyalOS/img/files.webp" alt="The Files window showing a folder of photos as icons, with details of one picture beside it"><br><sub>Your files, from any browser</sub></td>
<td><img src="https://jhyalos.github.io/JhyalOS/img/activity.webp" alt="The Activity window with graphs for processor, memory and network, and the apps using the most memory"><br><sub>What the NAS is doing, at a glance</sub></td>
</tr>
</table>

## What you need

- **A PC** with an Intel or AMD processor, or **a Raspberry Pi 4 or 5** with 4 GB or more. Boards with an RK3588 are expected to work, on Armbian.
- **A small SSD or SD card** for the system, and **drives for your files**: two or more if they are to protect each other.
- **A network cable** to your router.

## Installing

There are two ways, both described step by step in the **[install guide](https://jhyalos.github.io/JhyalOS/help/install.html)**:

- **The disk image:** a complete system to write to a USB stick or SD card. Its updates can be undone.
- **The install script:** JhyalOS on top of Debian 13 or 64-bit Raspberry Pi OS that you look after yourself.

Each release will have these files:

| Download | For |
|---|---|
| `jhyalos-VERSION-amd64.tar.gz` | The install script, on an Intel or AMD PC running Debian 13 |
| `jhyalos-VERSION-arm64.tar.gz` | The install script, on a Raspberry Pi 4 or 5 (Raspberry Pi OS Lite, 64-bit) or an RK3588 board (Armbian, Debian 13) |
| `SHA256SUMS` | To check a download: `shasum -a 256 -c SHA256SUMS` |

Then open the NAS in a browser and the setup asks a few questions. The **[guide](https://jhyalos.github.io/JhyalOS/help/)** covers everything after that, and every NAS has it built in, working with no internet.

## Help and feedback

- **Something went wrong, or you have an idea:** [open an issue](https://github.com/JhyalOS/JhyalOS/issues/new/choose).
- **Tried it on real hardware?** A [hardware report](https://github.com/JhyalOS/JhyalOS/issues/new?template=hardware.yml) helps most of all, whether it worked or not.
- **Found a security problem:** [report it privately](https://github.com/JhyalOS/JhyalOS/security/advisories/new), not in an issue.

## Licence

JhyalOS is free. Its source code will be published under the [GNU General Public License, version 3](https://www.gnu.org/licenses/gpl-3.0.html), with version 1.0. It comes with no warranty.

<div align="center"><sub><i>Jhyal (झ्याल) is Nepali for window.</i></sub></div>
