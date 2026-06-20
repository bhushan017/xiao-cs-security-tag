# XIAO nRF54LM20A — BLE Channel Sounding Security Tag

Two-node Bluetooth Channel Sounding (CS) prototype on Seeed XIAO nRF54LM20A Sense
boards. CS distance estimation drives a motion-aware security tag.

- **Board B — Receiver:** BLE Central + CS Initiator / Ranging Requestor.
- **Board A — Tag:** BLE Peripheral + CS Reflector / Ranging Responder.

## Status

Sub-project 1 — **CS ranging baseline + distance-zone classifier**. See
[the design spec](docs/superpowers/specs/2026-06-20-cs-ranging-baseline-design.md).

The larger plan (motion detection, custom GATT service, arm/disarm state machine,
LED states) is decomposed into later specs, each built on top of a proven CS link.

## Build

```sh
west build -b xiao_nrf54lm20a/nrf54lm20a/cpuapp --sysbuild \
  -- -DBOARD_ROOT=C:/ncs/Xiao/platform-seeedboards/zephyr
```

Built against nRF Connect SDK v3.2.4.
