# MCU Version Check

This page documents how to check the running MCU/PMU firmware version and how the vendor OpenWrt web app checks the remote MCU manifest. It does not flash firmware.

The web application source is now open at **[github.com/photonicat/pcat-manager-web](https://github.com/photonicat/pcat-manager-web)**. The MCU endpoints, socket commands, and manifest logic described below are visible in the source.

## Direct Device Checks

With the kernel driver loaded:

```sh
cat /sys/kernel/photonicat-pm/pmu_hw_version
cat /sys/kernel/photonicat-pm/pmu_fw_version
```

With `pcat-pmu-updater` installed and `/dev/pcat-pm-ctl` available:

```sh
sudo pcat-pmu-updater --pmu-fw-version-get
```

If this updater command hangs, use the sysfs `pmu_fw_version` value only to
record the driver's current view while diagnosing the raw control path. Do not
patch or wrap `pcat-pmu-updater` to bypass the query. The updater owns the MCU
update sequence, and flashing is blocked until `/dev/pcat-pm-ctl` can deliver PMU
replies back to the unmodified updater.

A version string reported by the device identifies the running PMU firmware. It does not prove that a matching downloadable firmware package is installed locally or publicly listed.

## Full OpenWrt Image Evidence

In the inspected full image, package metadata showed:

```text
pcat-manager-web 2.2.1-116
pcat-manager 2.0.0-45
/usr/bin/pcat-pmu-updater
```

Use [OpenWrt Image Inspection](OpenWrt-Image-Inspection) to mount the image read-only and inspect shipped binaries and package metadata.

## Local Version Path

The vendor web app does not query the PMU directly. The architecture is:

```text
pcat-manager-web -> /tmp/pcat-manager.sock -> pcat-manager -> /dev/pcat-pm-ctl -> PMU
```

The web side of this chain is in `app/pc_socket_client.py` (source at [github.com/photonicat/pcat-manager-web](https://github.com/photonicat/pcat-manager-web)):

- `query_stm32_version` — requests the local MCU firmware version
- `pmu-fw-version-get` — PMU firmware version query

Verify the daemon's side:

```sh
strings /tmp/photonicat-openwrt-root/usr/bin/pcat-manager |
  rg -i 'pcat-manager.sock|pmu-fw-version-get|PMU FW Version|pcat-pm-ctl'
```

The relevant daemon strings include:

```text
/tmp/pcat-manager.sock
pmu-fw-version-get
PMU FW Version: %s
/dev/pcat-pm-ctl
```

## Web Frontend MCU Calls

The browser-side MCU API calls (from `app/pcat_manager_web.py` routes in the source):

```text
/api/v1/mcu_dev_check.json
/api/v1/mcu_prod_check.json
/api/v1/mcu_update.json
/api/v1/mcu_update_status.json
```

For an MCU update, the frontend posts `firmware_url` and `sha256` to `/api/v1/mcu_update.json`.

## Backend Production Check

The production check function in `app/pcat_manager_web.py` reads:

```text
https://dl.photonicat.com/firmware/pcat2_mcu/latest_img.json
```

It parses these JSON keys:

```text
version
url
sha256
build_date
```

If the manifest `url` is relative, the backend prefixes it with:

```text
https://dl.photonicat.com/firmware/pcat2_mcu/
```

The response fields returned to the frontend include:

```text
local_version
prod_version
prod_firmware_url
prod_sha256
prod_build_date
update_available
newer_available
same_version
```

The public production manifest contains `sha256sum`; [Check and Download MCU Firmware](Check-and-Download-MCU-Firmware) checks `sha256sum` and `sha256`.

## Backend Update Path

The `mcu_update_start` function in the source shows this update sequence:

1. Read `firmware_url` and optional `sha256` from the request.
2. Download the firmware to a temporary `mcu_firmware.bin`.
3. Verify SHA256 only when a `sha256` value is provided.
4. Run `/usr/bin/pcat-pmu-updater <firmware-path>`.
5. Append `-F` only when the firmware URL contains `192.168.8.28`, `localhost`, or `127.0.0.1`.
6. Query the local MCU version again through `query_stm32_version`.

For manual work, prefer the verified workflow: read the manifest, download the referenced file, verify the manifest checksum, validate the `ARBDPHC2` wrapper, then flash with `pcat-pmu-updater`.
