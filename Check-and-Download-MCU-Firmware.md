# Check and Download MCU Firmware

This page documents the vendor MCU firmware download path and local validation steps for wrapped Photonicat 2 MCU firmware files.

Check the running MCU version first with [MCU Version Check](MCU-Version-Check).

## Use The Vendor Manifest

The vendor OpenWrt MCU production check reads this manifest:

```sh
curl -fL -o /tmp/pcat2-mcu-latest.json \
  https://dl.photonicat.com/firmware/pcat2_mcu/latest_img.json
```

Read the firmware URL from the manifest. Do not derive a download URL from the device version string.

```sh
python3 - /tmp/pcat2-mcu-latest.json <<'PY'
import json
import pathlib
import sys
import urllib.parse

base = "https://dl.photonicat.com/firmware/pcat2_mcu/"
data = json.loads(pathlib.Path(sys.argv[1]).read_text())
firmware = data.get("url", "")
if firmware and not firmware.startswith(("http://", "https://")):
    firmware = urllib.parse.urljoin(base, firmware)

print(f"version={data.get('version', '')}")
print(f"url={firmware}")
print(f"sha256={data.get('sha256sum') or data.get('sha256') or ''}")
print(f"date={data.get('date') or data.get('build_date') or ''}")
PY
```

The full OpenWrt image's `pcat-manager-web` bytecode uses the manifest's `url` field and prefixes relative filenames with:

```text
https://dl.photonicat.com/firmware/pcat2_mcu/
```

Use the manifest endpoint rather than relying on a directory listing. The fixed previous-image URL below is a known public artifact; validate it before flashing.

## Previous Public MCU Image

The previous public MCU image is available at:

```sh
curl -fL -o /tmp/pcat2-mcu-previous-ota.bin \
  https://dl.photonicat.com/firmware/pcat2_mcu/ota.bin
```

Validated on 2026-05-15:

| Field | Value |
| --- | --- |
| URL | `https://dl.photonicat.com/firmware/pcat2_mcu/ota.bin` |
| Version | `RA2E1250918000` |
| File size | `74012` bytes |
| Raw firmware size | `73500` bytes |
| Wrapped firmware CRC32 | `d4fd76d9` |
| SHA256 | `0a823cab6dedc6b983fae75080d93dc0d009b6fba762ed9689cd8f900a6cb0c9` |

This image is older than `RA2E1260306000`. Flashing it over that version is a downgrade and requires the updater's force option.

## Download The Referenced MCU Firmware

After reviewing the manifest, download the referenced file without hardcoding the filename:

```sh
FIRMWARE_URL=$(python3 - /tmp/pcat2-mcu-latest.json <<'PY'
import json
import pathlib
import sys
import urllib.parse

base = "https://dl.photonicat.com/firmware/pcat2_mcu/"
data = json.loads(pathlib.Path(sys.argv[1]).read_text())
firmware = data["url"]
if not firmware.startswith(("http://", "https://")):
    firmware = urllib.parse.urljoin(base, firmware)
print(firmware)
PY
)

curl -fL -o /tmp/pcat2-firmware.bin \
  "$FIRMWARE_URL"
```

Verify the downloaded file against the manifest checksum when one is present:

```sh
EXPECTED_SHA256=$(python3 - /tmp/pcat2-mcu-latest.json <<'PY'
import json
import pathlib
import sys

data = json.loads(pathlib.Path(sys.argv[1]).read_text())
print(data.get("sha256sum") or data.get("sha256") or "")
PY
)

ACTUAL_SHA256=$(sha256sum /tmp/pcat2-firmware.bin | awk '{print $1}')
test -n "$EXPECTED_SHA256"
test "$EXPECTED_SHA256" = "$ACTUAL_SHA256"
```

Also keep the checksum in your notes:

```sh
sha256sum /tmp/pcat2-firmware.bin
```

## Find Local Firmware Artifacts

Image extraction is a research or recovery path, not the normal production download path.

Search extracted images for wrapped firmware files by header magic:

```sh
rg -a -l 'ARBDPHC2' /tmp/extracted-image
```

Search extracted filesystems for PMU version strings:

```sh
rg -a -o 'RA2E1[0-9]{9}' /tmp/extracted-root
```

Identify candidate wrapped firmware files from an extracted filesystem:

```sh
find /tmp/extracted-root -type f -size +512c -exec sh -c '
  for f do
    if head -c 8 "$f" | grep -q "ARBDPHC2"; then
      printf "%s\n" "$f"
    fi
  done
' sh {} +
```

A local version string is not the same thing as a downloadable firmware package. Only a file with the `ARBDPHC2` wrapper is valid input for `pcat-pmu-updater`.

## Firmware File Format

`pcat-pmu-updater` accepts a wrapped firmware file:

| Offset | Size | Meaning |
| --- | ---: | --- |
| `0` | `8` | ASCII magic `ARBDPHC2` |
| `8` | `14` | ASCII firmware version, must start with `RA2E1` |
| `22` | `4` | Little-endian raw firmware size |
| `26` | `4` | Little-endian CRC32 of raw firmware payload |
| `30` | `8` | Little-endian package timestamp |
| `38` | `474` | Padding to 512-byte header |
| `512` | variable | Raw RA2E1 firmware payload |

The upstream packer is:

```text
rockchip_rk3568_pcat_manager/src/pcat-fwgen.py
```

The updater validates the wrapper, strips the first 512 bytes, and sends only the raw firmware payload to the PMU.

## Validate Before Flashing

Use this local validator before flashing:

```sh
python3 - /tmp/pcat2-firmware.bin <<'PY'
import pathlib
import struct
import sys
import zlib

path = pathlib.Path(sys.argv[1])
data = path.read_bytes()

if len(data) < 512:
    raise SystemExit("too small")

if data[:8] != b"ARBDPHC2":
    raise SystemExit("bad magic")

version = data[8:22].decode("ascii", "replace")
if not version.startswith("RA2E1"):
    raise SystemExit(f"bad version: {version}")

raw_size, expected_crc = struct.unpack_from("<II", data, 22)
if raw_size + 512 != len(data):
    raise SystemExit(f"bad size: raw={raw_size} file={len(data)}")

raw = data[512:]
actual_crc = zlib.crc32(raw) & 0xffffffff
if actual_crc != expected_crc:
    raise SystemExit(f"bad crc: expected={expected_crc:08x} actual={actual_crc:08x}")

print(f"path={path}")
print(f"version={version}")
print(f"raw_size={raw_size}")
print(f"crc32={actual_crc:08x}")
PY
```

Only flash if validation succeeds and the version is the intended target.
