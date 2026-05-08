# OpenWrt Image Inspection

This page documents how to inspect a full Photonicat 2 OpenWrt image without booting it or changing device state.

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

The public package manifest inspected on the IPK workflow page listed `pcat-manager-web_2.0.1-27_aarch64_generic.ipk`; this page uses the full image because it shipped `pcat-manager-web 2.2.1-116`.

## Inspect Web And PMU Paths

Search the shipped web app and binaries for PMU/MCU paths:

```sh
rg -a -n --no-messages \
  'mcu|MCU|stm32|firmware|pmu-fw-version-get|pcat-pmu-updater|latest_img|pcat2_mcu' \
  /tmp/photonicat-openwrt-root/usr/share/pcat-manager-web

strings /tmp/photonicat-openwrt-root/usr/bin/pcat-manager |
  rg -i 'pmu|fw-version|socket|pcat-pm-ctl'

strings /tmp/photonicat-openwrt-root/usr/bin/pcat-pmu-updater |
  rg -i 'ARBDPHC2|RA2E1|pmu-fw-version|force|pcat-pm-ctl'
```

The shipped `pcat-pmu-updater` strings confirm the same wrapper and runtime requirements as the upstream source: `ARBDPHC2`, `RA2E1`, `/dev/pcat-pm-ctl`, `pmu-fw-version-get`, and `force`.

## Reverse-Engineer The MCU Web Flow

The full image ships Python bytecode and HTML templates. Start with strings and template searches:

```sh
WEB_ROOT=/tmp/photonicat-openwrt-root/usr/share/pcat-manager-web

strings "$WEB_ROOT/pcat_manager_web.pyc" |
  rg -n 'latest_img|pcat2_mcu|mcu_prod_check|mcu_update|pcat-pmu-updater|firmware_url|sha256|192\.168\.8\.28|localhost|127\.0\.0\.1'

strings "$WEB_ROOT/pc_socket_client.pyc" |
  rg -n 'stm32_firmware_version|query_stm32_version|pmu-fw-version-get|pcat-manager.sock'

sed -n '760,1040p' "$WEB_ROOT/templates/ed1042cf-3b0b-4a51-a222-08af0e0cee67.html" |
  rg -n 'mcu_dev_check|mcu_prod_check|mcu_update|mcu_update_status|firmware_url|sha256'
```

The inspected image shows:

- The browser calls `/api/v1/mcu_dev_check.json`, `/api/v1/mcu_prod_check.json`, `/api/v1/mcu_update.json`, and `/api/v1/mcu_update_status.json`.
- `pcat_manager_web.pyc` fetches `https://dl.photonicat.com/firmware/pcat2_mcu/latest_img.json` for the production MCU check.
- Relative manifest `url` values are prefixed with `https://dl.photonicat.com/firmware/pcat2_mcu/`.
- The update backend downloads the selected firmware URL, optionally verifies a posted SHA256 value, and runs `/usr/bin/pcat-pmu-updater <firmware-path>`.
- `-F` is appended only for development URLs containing `192.168.8.28`, `localhost`, or `127.0.0.1`.

If your local Python uses the same `.pyc` magic as the image, this short script prints the backend constants without a third-party decompiler:

```sh
python3 - <<'PY'
import marshal
import types
from pathlib import Path

path = Path("/tmp/photonicat-openwrt-root/usr/share/pcat-manager-web/pcat_manager_web.pyc")
code = marshal.loads(path.read_bytes()[16:])

def walk(co):
    if co.co_name in {"mcu_prod_check", "mcu_update_start"}:
        print(f"## {co.co_name}")
        print("names:", ", ".join(co.co_names))
        for const in co.co_consts:
            if isinstance(const, str) and any(
                key in const
                for key in ("latest_img", "pcat2_mcu", "firmware_url", "sha256", "pcat-pmu-updater")
            ):
                print(const)
    for const in co.co_consts:
        if isinstance(const, types.CodeType):
            walk(const)

walk(code)
PY
```

Use [`pcat-manager-web` IPK Inspection](pcat-manager-web-ipk) for package-level unpacking, and [MCU Version Check](MCU-Version-Check) for the vendor web version and remote manifest flow.
