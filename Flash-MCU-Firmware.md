# Flash MCU Firmware

This page documents the MCU firmware flash procedure. Do not start here until `pcat-pmu-updater` is installed and the firmware package has been downloaded and validated.

## Safety Checklist

- Stable AC power is connected.
- The firmware package validates as `ARBDPHC2` and `RA2E1`.
- The target version is intentional.
- `/dev/pcat-pm-ctl` exists.
- `pcat-pmu-updater --pmu-fw-version-get` queries the current firmware successfully.
- No one will unplug power or reboot during the update.

## Query Current Version

```sh
sudo pcat-pmu-updater --pmu-fw-version-get
```

Also record the kernel driver's view:

```sh
cat /sys/kernel/photonicat-pm/pmu_hw_version
cat /sys/kernel/photonicat-pm/pmu_fw_version
```

## Flash A Newer Firmware

```sh
sudo pcat-pmu-updater /tmp/pcat2-firmware.bin
```

## Downgrade Or Reinstall The Same Version

The updater refuses older or same-version firmware by default. Use `--force` only when intentionally downgrading or reinstalling:

```sh
sudo pcat-pmu-updater --force /tmp/pcat2-firmware.bin
```

After a successful flash, the updater prints success and powers off the system. Wait for shutdown to complete, then restore power and boot again.

## Verify After Boot

```sh
cat /sys/kernel/photonicat-pm/pmu_fw_version
sudo pcat-pmu-updater --pmu-fw-version-get
```

## Updater Protocol Reference

The upstream updater source validates the wrapper and CRC, stops `/etc/init.d/pcat-manager` if present, opens `/dev/pcat-pm-ctl`, queries firmware version with PMU command `0x05`, and then sends the update sequence with commands `0xCB`, `0xCD`, `0xD3`, and `0xCF`.

During that sequence it waits for PMU status or acknowledgement commands `0xC9`, `0xD5`, `0xD4`, and `0xD0`. Firmware data is streamed in chunks up to 256 bytes. After a successful finish acknowledgement, the updater powers off the system so the PMU applies the new firmware.

The 30-byte firmware info payload used by the upstream updater is:

```text
bytes 0..12:   ASCII "2025010100cat"
bytes 13..24:  raw firmware size as a zero-padded 12-digit decimal string
bytes 25..29:  ASCII "00000"
```

## Common Failure Points

- `This device is not compatible for PMU firmware update!`: `/proc/device-tree/compatible` did not contain `ariaboard,photonicat2`.
- `Failed to open firmware file`: the path is wrong or not readable.
- `Invalid file header`: the file is not a wrapped Photonicat MCU package.
- `Invalid version`: the version string does not start with `RA2E1`.
- `checksum error`: the file is corrupt or not a valid package.
- Failure opening `/dev/pcat-pm-ctl`: the loaded driver does not expose the raw PMU control device.
