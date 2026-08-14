# MCU Firmware Observed Behavior

Per-firmware results from testing the `photonicat-pm` driver against real hardware. These are evidence for diagnosing an old firmware, not feature gates: the driver detects capabilities at runtime and never consults a version allowlist.

The driver documentation describes the **current** firmware only. If a feature there does not work on your board, check the running version first:

```sh
cat /sys/kernel/photonicat-pm/pmu_fw_version
```

`RA2E1260702000` is the newest version tested and honors all four gated features. Flashing instructions are on [Home](Home).

## Feature matrix

*Promotes* means the capability reached `enabled-probe`; *—* means not evaluated.

| Firmware version | RTC and scheduled boot | Status LED and beeper control | Charge stop threshold | Power-on mode |
|------------------|------------------------|-------------------------------|-----------------------|---------------|
| `RA2E1250815002` | Promotes; scheduled boot works. | Ignored; the PMU acknowledges state `0x01` whatever is requested. | — | — |
| `RA2E1250918000` | Promotes; scheduled boot works. | Honored. | — | — |
| `RA2E1260306000` | Stays `pending-probe`; scheduled boot blocked. | Honored. | — | — |
| `RA2E1260515000` | Stays `pending-probe`; scheduled boot blocked. | Honored. | — | — |
| `RA2E1260702000` | Promotes; scheduled boot works. | Honored. | Promotes; honored. Values below 50 or above 100 are refused by the PMU, and charging stops once the threshold is reached. | Promotes; honored. Only `enabled` and `disabled` are accepted, and the initial `unconfigured` state cannot be restored. |

`RA2E1260730001` and `RA2E1260813002` are absent because the PMU does not stay on either firmware — see step 5 of [Home](Home) for the rollback behavior.

## RTC reports broken values

On `RA2E1260306000` and `RA2E1260515000` the hardware RTC reports invalid values, so `pmu_rtc_capability` never leaves `pending-probe`. `/dev/rtc0` stays registered for ABI stability, but reads report invalid data and alarm programming fails. The driver promotes the capability only after three consecutive valid, advancing RTC samples, so no firmware version string enables RTC or scheduled boot by itself.

## Status LED and beeper ignored

On `RA2E1250815002` the PMU ignores `STATUS_LED_BEEPER_V2_SET` (`0x9B`). Whatever state the driver requests, the PMU answers `STATUS_LED_BEEPER_V2_SET_ACK` (`0x9C`) with a constant payload of `0x01`: status LED bit set, beeper bit clear. Requesting the LED off and requesting the beeper on are both refused, so neither `status_led` nor `beeper` is controllable.

Because the acknowledged beeper bit is stuck at 0, `beeper` reads 0 while the board still beeps audibly. A 0 there means the PMU reported 0, not that the beeper is silent.

`0x9B` is the only status LED and beeper command in the protocol; there is no earlier variant to fall back to. The driver builds the state byte and parses the acknowledgement exactly as the vendor manager does. Whether the acknowledged byte is a state or a result code is unsettled: the vendor stores it as state bits but logs it as `PMU IO operation status`. Under either reading the requested state is not applied.

## Fan auto-speed reset is missing everywhere

No tested firmware, `RA2E1260702000` included, exposes a trusted API to reset fan control back to PMU auto speed. This is the one limitation that is not version-specific, so the driver README documents it as current behavior along with the power-cycle workarounds.

## Voltage thresholds are refused

`RA2E1260702000` refuses `VOLTAGE_THRESHOLD_SET` (`0x17`) — the LED, startup, charger limit, auto-shutdown and battery-full voltages the vendor manager configures — for every payload tested: the vendor's own 18-byte layout with plausible voltages, the same layout with zeros, a 16-byte variant, and a short 2-byte payload. There is also no command to read these thresholds back, so a firmware that did accept a write could not be verified. The driver keeps the command number in `photonicat-pm.h` for raw `/dev/pcat-pm-ctl` users but never sends it.

## Hardware version strings are not stable

`pmu_hw_version` is reported by the running firmware, not read from a board-independent identifier. The same board reported `NT2421A4` under `RA2E1260515000` and `NT2421A3` under `RA2E1250815002`. Treat it as a firmware-reported string, not as a board revision.
