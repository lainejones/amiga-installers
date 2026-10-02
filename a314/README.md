# A314 installer

An Amiga `Installer` script for **A314** — the Amiga ↔ Raspberry Pi bridge.

The A314 software itself is **not** included here — get it from
**https://github.com/niklasekstrom/a314** (© Niklas Ekström).

Drop `Install_A314` and `Install_A314.info` into the extracted A314 archive
folder (it checks for `DEVS/a314disk.device`) and double-click the icon, or run
`Installer Install_A314` from a Shell there.

It installs the commands to `C:` (protected `+e`), the chosen hardware driver as
`DEVS:a314.device`, `DEVS:Networks/a314eth.device`, and optionally `L:a314fs`,
`DEVS:a314disk.device`, the `DEVS:MountList` entries (appended once, with a
`.bak` of the original) and a Roadshow setup for `a314eth` (replaces
`DEVS:Internet/routes` + `name_resolution`, originals saved as `.bak`). See the
[top-level README](../README.md) for the full list.
