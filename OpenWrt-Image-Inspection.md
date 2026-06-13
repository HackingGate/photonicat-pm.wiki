# OpenWrt Image Inspection

This page documents how to inspect a full Photonicat 2 OpenWrt image without booting it or changing device state.

The web application source is now open at **[github.com/photonicat/pcat-manager-web](https://github.com/photonicat/pcat-manager-web)**. For code-level details about MCU endpoints, socket protocol, or update flow, read the source directly rather than extracting bytecode from the image.

## Download And Verify The Image

Use the official image directory to discover the current image filename and checksum:

```sh
BASE_URL=https://dl.photonicat.com/images/photonicat2/openwrt
curl -fL -o /tmp/latest_image.txt "$BASE_URL/latest_image.txt"
IMAGE=$(cat /tmp/latest_image.txt)

cd /tmp
curl -fL -O "$BASE_URL/$IMAGE"
curl -fL -O "$BASE_URL/$IMAGE.sha256"
sha256sum -c "$IMAGE.sha256"
```

## Locate The Root Filesystem

Decompress the image and inspect its partitions:

```sh
gzip -cd "/tmp/$IMAGE" > /tmp/photonicat2-openwrt.img
partx -o NR,START,SECTORS,SIZE,TYPE,NAME -g /tmp/photonicat2-openwrt.img
```

In the inspected Photonicat 2 image, partition 2 was the SquashFS root filesystem. Mount the root filesystem read-only using the partition start sector multiplied by 512 as the byte offset:

```sh
START=$(partx -g -o NR,START /tmp/photonicat2-openwrt.img | awk '$1 == 2 { print $2 }')
OFFSET=$((START * 512))

mkdir -p /tmp/photonicat-openwrt-root
sudo mount -t squashfs -o loop,ro,offset="$OFFSET" \
  /tmp/photonicat2-openwrt.img /tmp/photonicat-openwrt-root
```

Unmount when inspection is complete:

```sh
sudo umount /tmp/photonicat-openwrt-root
```

## Inspect Shipped Photonicat Packages

Check the installed package metadata:

```sh
sed -n '1,80p' /tmp/photonicat-openwrt-root/usr/lib/opkg/info/pcat-manager-web.control
sed -n '1,80p' /tmp/photonicat-openwrt-root/usr/lib/opkg/info/pcat-manager.control
sed -n '1,200p' /tmp/photonicat-openwrt-root/usr/lib/opkg/info/pcat-manager-web.list
sed -n '1,120p' /tmp/photonicat-openwrt-root/usr/lib/opkg/info/pcat-manager.list
```

The inspected full image shipped these relevant components:

- `pcat-manager-web 2.2.1-116`
- `pcat-manager 2.0.0-45`
- `/usr/bin/pcat-pmu-updater`

The public package manifest listed `pcat-manager-web_2.0.1-27_aarch64_generic.ipk`; this page uses the full image because it shipped `pcat-manager-web 2.2.1-116` with the MCU update path.

## Inspect PMU Binary Paths

Search the shipped binaries for PMU/MCU command strings:

```sh
strings /tmp/photonicat-openwrt-root/usr/bin/pcat-manager |
  rg -i 'pmu|fw-version|socket|pcat-pm-ctl'

strings /tmp/photonicat-openwrt-root/usr/bin/pcat-pmu-updater |
  rg -i 'ARBDPHC2|RA2E1|pmu-fw-version|force|pcat-pm-ctl'
```

The shipped `pcat-pmu-updater` strings confirm the same wrapper and runtime requirements as the upstream source: `ARBDPHC2`, `RA2E1`, `/dev/pcat-pm-ctl`, `pmu-fw-version-get`, and `force`.

## MCU Web Flow (from source)

The web app's MCU update endpoints and backend logic are visible in the public source at [github.com/photonicat/pcat-manager-web](https://github.com/photonicat/pcat-manager-web). Key source files:

| Source file | MCU-related content |
|---|---|
| `app/pcat_manager_web.py` | `mcu_prod_check`, `mcu_update_start`, `mcu_dev_check` — MCU version/manifest endpoints and update orchestration |
| `app/pc_socket_client.py` | `pmu-fw-version-get`, `query_stm32_version` — socket commands for PMU/MCU queries |
| `app/pcat_config.py` | MCU manifest URL (`latest_img.json`) and base URL configuration |

The browser-facing endpoints:

```text
/api/v1/mcu_dev_check.json
/api/v1/mcu_prod_check.json
/api/v1/mcu_update.json
/api/v1/mcu_update_status.json
```

For an MCU update, the frontend posts `firmware_url` and `sha256` to `/api/v1/mcu_update.json`.

### Production Check

The production check function reads:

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

### Backend Update Path

The `mcu_update_start` function performs this sequence:

1. Read `firmware_url` and optional `sha256` from the request.
2. Download the firmware to a temporary `mcu_firmware.bin`.
3. Verify SHA256 only when a `sha256` value is provided.
4. Run `/usr/bin/pcat-pmu-updater <firmware-path>`.
5. Append `-F` only when the firmware URL contains `192.168.8.28`, `localhost`, or `127.0.0.1`.
6. Query the local MCU version again through `query_stm32_version`.

For manual work, prefer the verified workflow: read the manifest, download the referenced file, verify the manifest checksum, validate the `ARBDPHC2` wrapper, then flash with `pcat-pmu-updater`.

Use [`pcat-manager-web` IPK Inspection](pcat-manager-web-ipk) for package-level unpacking, and [MCU Version Check](MCU-Version-Check) for the vendor web version and remote manifest flow.
