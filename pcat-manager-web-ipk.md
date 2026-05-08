# `pcat-manager-web` IPK Inspection

This page documents how to unpack and inspect the Photonicat `pcat-manager-web` OpenWrt IPK. It also shows the specific `pcat-manager` checks used to verify `/tmp/pcat-manager.sock` and `pmu-fw-version-get`.

## Discover Package Filenames

Use the Photonicat 2 package manifest as the source for current filenames:

```sh
BASE_URL=https://dl.photonicat.com/repos/photonicatwrt/photonicat2
curl -fL -o /tmp/packages-volatile.txt "$BASE_URL/packages-volatile.txt"

WEB_PKG=$(awk '/^pcat-manager-web_.*\.ipk$/ { print; exit }' /tmp/packages-volatile.txt)
MANAGER_PKG=$(awk '/^pcat-manager_.*\.ipk$/ { print; exit }' /tmp/packages-volatile.txt)

printf 'web package: %s\n' "$WEB_PKG"
printf 'manager package: %s\n' "$MANAGER_PKG"
```

Download `pcat-manager-web` and `pcat-manager` from the manifest:

```sh
curl -fL -o /tmp/pcat-manager-web.ipk "$BASE_URL/volatile/$WEB_PKG"
curl -fL -o /tmp/pcat-manager.ipk "$BASE_URL/volatile/$MANAGER_PKG"
```

## Extract The Web Package

The inspected `pcat-manager-web` package is a tar-format IPK containing `debian-binary`, `data.tar.gz`, and `control.tar.gz`.

```sh
mkdir -p /tmp/pcat-manager-web-ipk /tmp/pcat-manager-web-root
tar xf /tmp/pcat-manager-web.ipk -C /tmp/pcat-manager-web-ipk
tar xzf /tmp/pcat-manager-web-ipk/data.tar.gz -C /tmp/pcat-manager-web-root
find /tmp/pcat-manager-web-root/usr/share/pcat-manager-web -maxdepth 2 -type f | sort
```

The Python application is installed under:

```text
/usr/share/pcat-manager-web/
```

Expected files include:

```text
app.pyc
cmd_tool.pyc
opkg-install.pyc
pc_socket_client.pyc
pcat-manager-web-main.pyc
pcat_manager_web.pyc
pcat_util/*.pyc
templates/*.html
static/*
```

The init script is:

```text
/etc/init.d/pcat-manager-web
```

It launches:

```sh
python3 /usr/share/pcat-manager-web/pcat-manager-web-main.pyc
```

## Decompile The Python Bytecode

The inspected package uses Python bytecode. Use `pycdc` to decompile the `.pyc` files:

```sh
git clone --depth=1 https://github.com/zrax/pycdc.git /tmp/pycdc
g++ -std=c++11 -O2 -I/tmp/pycdc -o /tmp/pycdc/pycdc \
  /tmp/pycdc/ASTNode.cpp \
  /tmp/pycdc/ASTree.cpp \
  /tmp/pycdc/bytecode.cpp \
  /tmp/pycdc/data.cpp \
  /tmp/pycdc/pyc_code.cpp \
  /tmp/pycdc/pyc_module.cpp \
  /tmp/pycdc/pyc_numeric.cpp \
  /tmp/pycdc/pyc_object.cpp \
  /tmp/pycdc/pyc_sequence.cpp \
  /tmp/pycdc/pyc_string.cpp \
  /tmp/pycdc/pycdc.cpp \
  /tmp/pycdc/bytes/*.cpp
```

Decompile the main web app and socket client:

```sh
/tmp/pycdc/pycdc \
  /tmp/pcat-manager-web-root/usr/share/pcat-manager-web/pcat_manager_web.pyc \
  > /tmp/pcat_manager_web.py

/tmp/pycdc/pycdc \
  /tmp/pcat-manager-web-root/usr/share/pcat-manager-web/pc_socket_client.pyc \
  > /tmp/pc_socket_client.py
```

`strings` is useful for quick triage even when decompilation is incomplete:

```sh
strings /tmp/pcat-manager-web-root/usr/share/pcat-manager-web/*.pyc \
  /tmp/pcat-manager-web-root/usr/share/pcat-manager-web/pcat_util/*.pyc |
  rg -i 'firmware|fw|mcu|pmu|update|upload|flash|pcat-pmu-updater|ARBDPHC2|RA2E1'
```

The strings/decompile search is evidence for the inspected package, not a general firmware flashing procedure.

## Inspect `pcat-manager` Socket Commands

The web app talks to the local `pcat-manager` daemon over `/tmp/pcat-manager.sock`. Inspect the `pcat-manager` package from the same manifest to verify the socket and command strings:

```sh
mkdir -p /tmp/pcat-manager-ipk /tmp/pcat-manager-root
tar xf /tmp/pcat-manager.ipk -C /tmp/pcat-manager-ipk
tar xzf /tmp/pcat-manager-ipk/data.tar.gz -C /tmp/pcat-manager-root
find /tmp/pcat-manager-root -type f | sort
```

Expected files include:

```text
/etc/init.d/pcat-manager
/etc/pcat-manager.conf
/usr/bin/pcat-manager
```

For quick command discovery:

```sh
strings /tmp/pcat-manager-root/usr/bin/pcat-manager |
  rg -i 'pmu|firmware|fw-version|status|socket|update'
```

Strings found in the inspected packages include `/tmp/pcat-manager.sock`, `pmu-status`, and `pmu-fw-version-get`. The web package's `/update`, `/pkg_upload`, and `/pkg_update` strings are for package upload/install paths. The inspected public IPK did not contain a direct MCU firmware flash path.

## Remote Package Version Check In This IPK

The inspected public manifest listed `pcat-manager-web_2.0.1-27_aarch64_generic.ipk`, while the inspected full OpenWrt image shipped `pcat-manager-web 2.2.1-116`.

In the inspected public IPK, the remote version-check code is for OpenWrt packages, not MCU firmware files.

Bytecode inspection shows:

- `/pkg_versions` calls `pcat_package_version_info()`, which runs `opkg list-installed | grep "pcat-\|quectel-cm"` and parses installed package versions.
- `/pkg_update` calls `remote_pcat_package_version_info()`, which fetches `pcat_config.package_version_url`.
- The inspected `pcat_config.pyc` default is `https://dl.photonicat.com/repos/openwrt/r2304/packages-volatile.txt`.
- `remote_pcat_package_version_info()` parses package filenames split on `_` and keeps names starting with `pcat-` or `quectel-cm`.
- Remote package installation uses `pcat_config.volatile_packages_url` as a base URL and calls `opkg-install.pyc`.

This path discovers and installs IPK package updates. It is separate from the MCU production manifest and MCU update endpoint recovered from the full OpenWrt image. Use [OpenWrt Image Inspection](OpenWrt-Image-Inspection) and [MCU Version Check](MCU-Version-Check) for that path.
