# DaynaPORT installer

An Amiga `Installer` script for the **DaynaPORT SCSI / WiFi Ethernet driver**.

The driver itself is **not** included here — get it from
**https://github.com/RobSmithDev/daynaport-amiga** (© Rob Smith).

Drop `Install` and `Install.info` into the extracted driver folder and
double-click the icon, or run `Installer Install` from a Shell there. It needs
Kickstart 2.04+ and:

- picks `scsidayna.device` (68000/010) or `scsidayna020.device` (68020+) and
  installs it as `DEVS:Networks/scsidayna.device`;
- writes `ENVARC:scsidayna.prefs` (+ `ENV:` copy) and the Roadshow interface
  `DEVS:NetInterfaces/scsidayna`; for a static IP also `DEVS:Internet/Routes`
  and `DEVS:Internet/name_resolution`;
- keeps any of those config files that already exist unless you pick *Replace*,
  in which case the old file is saved as `<name>.bak` first.

Your WiFi SSID and key are asked for at install time and stored in plain text in
`ENVARC:scsidayna.prefs`, as the driver requires.
