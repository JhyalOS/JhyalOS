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
- **Has room for more.** A Containers window for your own Docker containers and compose files, and virtual machines for Windows or Linux, whose screens open in the browser.
- **Looks the way you like.** 28 colour themes, light and dark, and 16 wallpapers, from lattices to mountains at every time of day.
- **Speaks your language.** English, Nepali, Hindi, Spanish, French, German, Portuguese, Russian, Japanese and Chinese. Each person picks their own.

## A look around

Each person picks their own theme, light or dark, and their own wallpaper.

<table>
<tr>
<td width="50%"><img src="screenshots/people-blue-night.webp" alt="The People window in the dark Blue night theme: five people with their roles, and the groups family and parents"><br><sub><b>People</b> · Blue night, the theme a new NAS starts with</sub></td>
<td width="50%"><img src="screenshots/storage-mist.webp" alt="The Storage window in the light Mist theme: a healthy pool called tank with its four drives, each marked as working"><br><sub><b>Storage</b> · Mist</sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/files-blue-day.webp" alt="The Files window in the Blue day theme, showing a folder of holiday photos as icons"><br><sub><b>Files</b> · Blue day</sub></td>
<td width="50%"><img src="screenshots/apps-ink-and-paper.webp" alt="The Apps window in the black-and-white Ink and paper theme, listing six running apps"><br><sub><b>Apps</b> · Ink and paper</sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/containers-graphite.webp" alt="The Containers window in the dark Graphite theme, listing running containers with their processor and memory use and ports"><br><sub><b>Containers</b> · Graphite</sub></td>
<td width="50%"><img src="screenshots/vms-slate.webp" alt="The Virtual Machines window in the Slate theme: a running Debian test server, with Open screen and Shut down buttons"><br><sub><b>Virtual Machines</b> · Slate</sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/activity-dusk-blue.webp" alt="The Activity window in the Dusk blue theme, with graphs for processor, memory and network, and the apps using the most memory"><br><sub><b>Activity</b> · Dusk blue</sub></td>
<td width="50%"><img src="screenshots/settings-sage.webp" alt="The Settings window in the green-grey Sage theme, with every setting grouped under illustrated tiles"><br><sub><b>Settings</b> · Sage</sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/appearance-red-dusk.webp" alt="The Appearance window in the dark red Red dusk theme, over red mountains, showing sixteen wallpapers to choose from"><br><sub><b>Appearance</b> · Red dusk, over the red mountains</sub></td>
<td width="50%"><img src="screenshots/shares-rhododendron.webp" alt="The Shares window in the Laliguras theme over the Rhododendron mountains, listing six shared folders"><br><sub><b>Shares</b> · Laliguras, over Rhododendron</sub></td>
</tr>
<tr>
<td width="50%"><img src="screenshots/move-red-dusk.webp" alt="Bring files in, in the Red dusk theme, copying from a USB drive called Holiday"><br><sub><b>Bring files in</b> · Red dusk</sub></td>
<td width="50%"><img src="screenshots/backup-console-red.webp" alt="The Backup settings in the light Simrik theme, with red buttons and icons"><br><sub><b>Backup</b> · Simrik</sub></td>
</tr>
</table>

<p align="center"><img src="screenshots/phone-mist.webp" alt="JhyalOS on a phone, in the Mist theme: a grid of app icons under a line saying everything is working" width="280"><br><sub><b>On a phone</b> · the same NAS, laid out for a small screen</sub></p>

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
- **An app you want that is not in the store:** add it to the [community catalogue](https://github.com/JhyalOS/community-apps) with a pull request, or ask for it there.
- **Want to help test?** [Testing a release](TESTING.md) is a one-hour script: install, copy files in, pull a drive, put it back. Send the result as a [test report](https://github.com/JhyalOS/JhyalOS/issues/new?template=test.yml).
- **Tried it on real hardware?** A [hardware report](https://github.com/JhyalOS/JhyalOS/issues/new?template=hardware.yml) helps most of all, whether it worked or not.
- **Found a security problem:** [report it privately](https://github.com/JhyalOS/JhyalOS/security/advisories/new), not in an issue.

## Licence

JhyalOS is made by Anup Khanal. It is free. Its source code will be published under the [GNU General Public License, version 3](https://www.gnu.org/licenses/gpl-3.0.html), with version 1.0. It comes with no warranty.

The NAS sends nothing about you to anyone: see [Privacy](PRIVACY.md). For using the name and logo, see [The JhyalOS name and logo](TRADEMARK.md).

<div align="center"><sub><i>Jhyal (झ्याल) is Nepali for window.</i></sub></div>
