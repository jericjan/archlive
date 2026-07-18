# My custom archiso

Made a few changes to the default `releng` archiso config. Primarily:
- Japan and China sorted mirrorlist
- Starts into `fish` shell
- Uses `NetworkManager` instead of `systemd-networkd` (nmtui hooray!)
- Includes a `README.md` in `/root/` for basic instructions on a manual install

## How to build ISO
1. Clone this repo
2. Run `sudo mkarchiso -v -w ~/archiso-work .` while inside the same folder as this README.
3. ISO will be in a subfolder `out/`
5. Delete `~/archiso-work` if you'd like
