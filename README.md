# amiga-installers

Amiga `Installer` scripts I wrote for a few third-party AmigaOS drivers. **Only the
scripts (and their Workbench icons) are here — the drivers themselves come from
their own projects** (linked below). Each script asks a few questions, copies the
driver files into place and writes the matching config, so installing the driver
is one step.

| Installer | Installs | Get the software from |
|---|---|---|
| [`daynaport/Install`](daynaport/Install) | DaynaPORT SCSI / WiFi Ethernet driver | https://github.com/RobSmithDev/daynaport-amiga |
| [`a314/Install_A314`](a314/Install_A314) | A314 — Amiga ↔ Raspberry Pi bridge | https://github.com/niklasekstrom/a314 |

## What each script does

**`daynaport/Install`** (needs Kickstart 2.04 / V37 or newer — it checks).
Written for driver release 1.5.

- Installs `scsidayna.device` as `DEVS:Networks/scsidayna.device`, replacing an
  older copy. Release 1.5 has one driver for every CPU; an archive that also has
  `scsidayna020.device` gets a CPU question (the CPU is detected and offered as
  the default).
- Shows the adapter firmware the 1.5 readme lists (BlueSCSI v2026.03.01+,
  ZuluSCSI v2026.03.22+).
- Writes `ENVARC:scsidayna.prefs` from your answers (SCSI device, ID, mode,
  WiFi SSID/key, …) and copies it to `ENV:`. The mode is preselected from the
  SCSI driver you type (`scsi.device` → 1, `gvpscsi.device` → 2). Nothing is
  pre-filled for the WiFi network — you type it in.
- Writes the Roadshow interface file `DEVS:NetInterfaces/scsidayna`
  (DHCP, static IP or ZeroConf).
- Static IP only: writes `DEVS:Internet/Routes` (default gateway) and
  `DEVS:Internet/name_resolution` (DNS). With DHCP these are left alone.
- **Existing config files are kept** unless you choose *Replace*; a replaced file
  is first copied to `<name>.bak` (once — an existing `.bak` is never overwritten).

**`a314/Install_A314`** — written for the `a314-amiga.zip` of A314 release v1.3.

- Copies the A314 commands (Pi, PiStats, A314shd, RemoteWB, …) to `C:` and sets
  their `e` (executable) bit.
- Copies the chosen hardware driver (`a314-cp`, `a314-fe` or `a314-td`) to
  `DEVS:a314.device`, and `a314eth.device` to `DEVS:Networks/`. Stops with a
  clear message if `DEVS:a314.device` is a drawer.
- Optional: `L:a314fs` (Pi filesystem, `PI0:`), `DEVS:a314disk.device`
  (virtual floppies `PD0:`–`PD3:`), `DEVS:a314scsi.device` (hard disk and CD
  images on the Pi) and `DEVS:USBHardware/a314usb.device` (the Pi's USB devices
  through Poseidon; offered by default only when Poseidon is found).
- A314-cp only: writes `DEVS:a314.config` (clockport address + interrupt), or
  keeps the one you have.
- Optional: appends the A314 entries to `DEVS:MountList` — skipped if A314
  entries are already there; the original is first copied to `DEVS:MountList.bak`.
- Optional, at every boot: run `a314scsi.device`, mount `PI0:`, start `A314shd`.
  These go in a `;BEGIN A314` … `;END A314` block in `S:User-Startup`, wrapped
  in `FailAt 21` so a Pi that is not up yet cannot stop the boot; a re-run
  replaces the block (the file is saved once as `S:User-Startup.bak` first).
  Mounting `PI0:` at boot is off by default: Workbench waits for it.
- Optional, Roadshow: writes `DEVS:NetInterfaces/A314Eth`, `DEVS:Internet/routes`
  and `DEVS:Internet/name_resolution` for the Pi's `a314eth` network (Amiga
  192.168.2.2, gateway 192.168.2.1 — the `install-pi.sh` defaults, which you can
  change). Each existing file is kept unless you choose *Replace* (saved once as
  `.bak`). For Miami it shows the settings to enter.
- Driver files (`.device`, `a314fs`, commands) are overwritten without a backup —
  that is the update path. The closing summary lists what was installed and kept.

Both icons start the Installer at the Intermediate level.

## Usage

Drop the script **and its `.info` icon** into the extracted driver archive (next
to the driver's files), then double-click the icon on Workbench, or from a Shell
in that folder run `Installer Install` (or `Installer Install_A314`).

Needs the Commodore `Installer` 43.3 or newer, which ships with AmigaOS 3.1
(and later); on 2.04/3.0 copy a 43.x `Installer` to `C:` first.

## License

The installer scripts are MIT (see [LICENSE](LICENSE)). The drivers they install
are separate works under their own licenses — see the upstream projects above.
