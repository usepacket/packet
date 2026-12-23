<p align="center">
  <img src="./packet_banner.png" alt="Packet" width="800" />
</p>

<p align="center">
  <b>ur friendly packet analyzer</b>
  <br />
  see everything your Mac sends and receives.
</p>

<p align="center">
  <a href="https://github.com/usepacket/packet/releases/latest"><img src="https://img.shields.io/github/v/release/usepacket/packet?style=flat-square&label=latest&color=black" alt="Latest Release" /></a>
  <a href="https://github.com/usepacket/packet/releases/latest"><img src="https://img.shields.io/badge/platform-macOS-black?style=flat-square" alt="macOS" /></a>
  <a href="https://usepacket.dev"><img src="https://img.shields.io/badge/site-usepacket.dev-black?style=flat-square" alt="Website" /></a>
</p>

---

<p align="center">
  <img src="./packet_screenshot.png" alt="A captured packet, with its bytes and the app it belongs to" width="800" />
</p>

## Features

- **Live capture** on any network interface, in as many sessions as you like
- **Apps**: see which app a packet belongs to, and everything that app is talking to
- **Filters** you can type or click, like `tcp port:443 -app:Safari`
- **Bytes and conversations**: read what's inside a packet, or follow the whole connection
- **Capture files**: open `.pcap` and `.pcapng`, save as `.pcap`

## Installation

Grab the latest `.dmg` from the [Releases](https://github.com/usepacket/packet/releases/latest) page.

| Chip | Download |
|------|----------|
| Apple Silicon (M1+) | `Packet_x.x.x_aarch64.dmg` |
| Intel | `Packet_x.x.x_x64.dmg` |

macOS doesn't let apps see network traffic by default. Packet sets that up the first time you open it, and asks for your password once.

> [!IMPORTANT]
> Older versions told you to run `sudo chmod o+r /dev/bpf*`. You don't need that anymore. It lets every program on your Mac read your traffic, until you restart.

## Free and paid

| | Free | With a license |
|---|---|---|
| Packets per session | 500 | Unlimited |
| Apps | The first 3 | All of them |
| Filters | Yes | Yes |
| Open and save capture files | No | Yes |

You can get a license at [usepacket.dev](https://usepacket.dev/#pricing). You pay once, and it includes a year of updates.

## Feedback & issues

Found a bug or have an idea? [Open an issue](https://github.com/usepacket/packet/issues), we'd love to hear from you.
