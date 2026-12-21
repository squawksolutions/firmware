# Squawk Solutions firmware

Firmware for Squawk Solutions' devices, served by GitHub Pages at <https://firmware.squawksolutions.com>.
A device reads its folder's `manifest.json` for the newest release, and its owner installs that
from the device's own web page.

| Folder | Device |
|--------|--------|
| `octet/` | Octet, a desk clock: the time, the date, the weather, the markets and a message |

Each release's image is named for its chip and version, and the manifest gives its MD5. Releases are
built in another repo, so don't edit them here. Everything in this repo is public, commits included.

The `firmware` DNS record must point straight at `squawksolutions.github.io`, not through a proxy: a
bot check in front of the site stops devices from reading it.
