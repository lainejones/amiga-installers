# amiga-installers

Amiga `Installer` scripts I wrote for a few third-party AmigaOS drivers. **Only the
scripts are here — the drivers themselves come from their own projects** (linked
below). Each script handles the fiddly parts (CPU-aware device selection, backups,
`LIBS:`/`DEVS:` copies, env/prefs) so installing the driver is one step.

| Installer | Installs | Get the software from |
|---|---|---|
| [`daynaport/Install`](daynaport/Install) | DaynaPORT SCSI / WiFi Ethernet driver | https://github.com/RobSmithDev/daynaport-amiga |
| [`a314/Install_A314`](a314/Install_A314) | A314 — Amiga ↔ Raspberry Pi bridge | https://github.com/niklasekstrom/a314 |

## Usage

Drop the script into the extracted driver archive (next to the driver's files),
then from a Shell in that folder run e.g. `Installer Install` (or
`Installer Install_A314`), or double-click its icon on Workbench. Needs the
standard `Installer` (43.3+, bundled with AmigaOS 2.0+).

## License

The installer scripts are MIT (see [LICENSE](LICENSE)). The drivers they install
are separate works under their own licenses — see the upstream projects above.
