# CS Ranging Baseline + Distance-Zone Classifier — Design

- **Date:** 2026-06-20
- **Status:** Approved (pending written-spec review)
- **Owner:** bhushan017
- **SDK:** nRF Connect SDK v3.2.4 (`C:\ncs\v3.2.4`)
- **Hardware:** 2 × Seeed XIAO nRF54LM20A Sense, board target `xiao_nrf54lm20a/nrf54lm20a/cpuapp`
  (out-of-tree board package at `C:\ncs\Xiao\platform-seeedboards\zephyr`)

## 1. Context

This is **sub-project 1** of a larger effort: a two-node BLE Channel Sounding
motion-aware security tag. The full plan (motion detection, custom GATT service,
arm/disarm state machine, LED states, event logging) is intentionally **decomposed**
into separate specs. This spec covers only the foundational, highest-risk piece:

> Can we get repeatable Bluetooth Channel Sounding distance estimates between the
> two XIAO nRF54LM20A boards, and classify that distance into proximity zones?

Everything else depends on this working first. Per the parent plan's own guidance:
prove CS ranging first, build the application around it later.

The nRF54LM20A SoC supports Channel Sounding (it is on the allow-list of the stock
NCS CS samples: `nrf54lm20dk/nrf54lm20a/cpuapp`). The XIAO uses the same SoC, so CS
is not blocked by hardware. The stock samples target Nordic DKs only and ship no
XIAO overlay, so the porting work is creating board overlays and adapting logging.

## 2. Scope

### In scope
- Two XIAO boards running CS firmware ported to `xiao_nrf54lm20a`:
  - **Board B — Receiver:** BLE Central + CS **Initiator / Ranging Requestor**
    (based on `channel_sounding_ras_initiator`).
  - **Board A — Tag:** BLE Peripheral + CS **Reflector / Ranging Responder**
    (based on `channel_sounding_ras_reflector`).
- Repeatable distance estimates printed over **USB-CDC ACM** serial on the initiator.
- A `cs_proximity` module on the initiator mapping median distance → zone
  (`NEAR` / `MID` / `FAR` / `MISSING`), logged each cycle.
- Bench test results comparing the three distance methods (ifft / phase_slope / rtt).

### Out of scope (future specs)
- IMU / motion detection.
- Custom Security Tag GATT service.
- Arm / disarm / warning / alarm state machine.
- LED state indication, event logging, battery, low-power.
- The **tag making any decision**. For this spec the **reflector firmware is
  unmodified except for its board overlay** (USB-CDC console).

### Definition of done
Both boards flash, connect, complete the CS handshake, and the initiator prints a
stable distance + zone that tracks reality at tape-measured 0.5 / 1 / 2 / 4 m.
Full success criteria in §8.

## 3. Architecture

```text
+------------------------------+        BLE + CS         +------------------------------+
| Board A: Tag                 | <---------------------> | Board B: Receiver            |
| BLE Peripheral               |   Ranging Service (RAS) | BLE Central                  |
| CS Reflector / RRSP          |                         | CS Initiator / RREQ          |
| (stock reflector, unmodified |                         | + cs_proximity classifier    |
|  src; XIAO board overlay)    |                         | + USB-CDC distance/zone logs |
+------------------------------+                         +------------------------------+
```

Role mapping matches the Nordic sample model: the initiator sample is the BLE
Central and GATT Ranging Requestor; the reflector sample exposes the GATT Ranging
Responder Service. Distance estimation runs on the **initiator** side, where the
`cs_de` library computes estimates from the combined local + peer ranging data.

## 4. Repo structure & build (Approach A)

New git repository at `C:\ncs\Xiao\xiao-cs-security-tag\`:

```text
xiao-cs-security-tag/
├── README.md
├── .gitignore                         # ignores build/, *.hex artifacts
├── docs/
│   ├── superpowers/specs/             # this design doc
│   └── cs-test-results.md             # produced during the test phase
├── firmware/
│   ├── receiver_cs_initiator/         # seeded from stock initiator sample
│   │   ├── CMakeLists.txt
│   │   ├── prj.conf                   # stock config + USB-CDC logging
│   │   ├── boards/
│   │   │   └── xiao_nrf54lm20a_nrf54lm20a_cpuapp.overlay
│   │   └── src/
│   │       ├── main.c                 # stock + classifier hook
│   │       ├── cs_proximity.c         # NEW
│   │       └── cs_proximity.h         # NEW
│   └── tag_cs_reflector/              # seeded from stock reflector sample
│       ├── CMakeLists.txt
│       ├── prj.conf                   # stock config + USB-CDC logging
│       ├── boards/
│       │   └── xiao_nrf54lm20a_nrf54lm20a_cpuapp.overlay
│       └── src/                       # unmodified reflector source
└── (build/ dirs are git-ignored)
```

### Build commands
Per app, mirroring how `blinky` already builds:

```sh
west build -b xiao_nrf54lm20a/nrf54lm20a/cpuapp --sysbuild \
  -- -DBOARD_ROOT=C:/ncs/Xiao/platform-seeedboards/zephyr
```

The CS RAS and `cs_de` libraries live in the SDK (`nrf/`) and resolve through the
Zephyr module system — **no SDK source is copied** into this repo.

### Implementation step 0 — de-risk before packaging
Before building the repo apps, do a **throwaway in-place build** of the stock
initiator + reflector samples for the XIAO (board overlay only) to confirm the two
boards range at all. If that fails, stop and debug before investing in the repo.

## 5. Board overlay & config

### Single antenna — already the default
The stock initiator `prj.conf` already configures single-antenna operation:
`CONFIG_BT_RAS_MAX_ANTENNA_PATHS=1`, `CONFIG_BT_CTLR_SDC_CS_MAX_ANTENNA_PATHS=1`,
`CONFIG_BT_CTLR_SDC_CS_NUM_ANTENNAS=1`. The DK's 4-antenna switch
(`cs-antenna-config` node) is optional. **The XIAO overlay simply omits the
antenna-switch node** — no config fight.

### USB-CDC ACM logging (chosen transport)
The board default routes `zephyr,console` to `uart20` (physical pins). For
single-cable convenience we re-route the console to USB-CDC ACM over the native
high-speed USB (`usbhs` / `zephyr_udc0`, already enabled in the board dtsi).

Overlay (both apps), conceptually:

```dts
/ {
    chosen {
        zephyr,console = &cdc_acm_uart0;
    };
};

&zephyr_udc0 {
    cdc_acm_uart0: cdc_acm_uart0 {
        compatible = "zephyr,cdc-acm-uart";
    };
};
```

`prj.conf` additions (both apps): enable the USB device stack + CDC ACM, console
on the CDC UART, and (optionally) wait for DTR so early logs are not lost. Exact
Kconfig symbols to be finalized in the implementation plan against the v3.2.4 USB
stack on this SoC.

**Fallback (see §7, risk 1):** if USB-CDC on the new HS-USB stack is unstable,
switch `zephyr,console` back to `uart20` and read logs via a USB-UART dongle. This
is the board default and carries zero USB-stack risk.

## 6. The `cs_proximity` classifier (only new code)

### Library facts (verified)
`cs_de` does **not** expose a 0–100 confidence. It provides:
- `cs_de_quality_t` — `CS_DE_QUALITY_OK` / `CS_DE_QUALITY_DO_NOT_USE` (per procedure).
- `cs_de_tone_quality_t` — `CS_DE_TONE_QUALITY_OK` / `CS_DE_TONE_QUALITY_BAD` (per AP).
- `cs_de_dist_estimates_t { float ifft, phase_slope, rtt, best; }` in meters.

The stock initiator already gates on both quality flags before storing an estimate,
so the median buffer only ever holds good samples. The classifier therefore needs
**distance + a validity flag**, not a confidence score.

### Median filtering — reuse existing
The stock sample already maintains a 9-sample sliding-window median over
ifft/phase_slope/rtt (`get_distance()` / `median_inplace()`). We **reuse it** rather
than add a separate filter. Window size may be exposed as a tunable later.

### API (`cs_proximity.h`)

```c
typedef enum {
    CS_ZONE_UNKNOWN,
    CS_ZONE_NEAR,
    CS_ZONE_MID,
    CS_ZONE_FAR,
    CS_ZONE_MISSING
} cs_zone_t;

typedef struct {
    uint16_t  distance_cm;   /* chosen, median-filtered estimate, in cm */
    bool      valid;         /* false => no usable CS result this cycle */
    cs_zone_t zone;
} cs_result_t;

/* Default thresholds (tunable). */
#define CS_NEAR_CM            200   /* < 2.0 m  => NEAR */
#define CS_FAR_CM             400   /* >= 4.0 m => FAR; between => MID */
#define CS_RESULT_TIMEOUT_MS  5000  /* no valid estimate in window => MISSING */

cs_zone_t   cs_classify_distance(uint16_t distance_cm, bool valid);
const char *cs_zone_str(cs_zone_t zone);
```

### Classification rule (`cs_proximity.c`)

```c
cs_zone_t cs_classify_distance(uint16_t cm, bool valid) {
    if (!valid)          return CS_ZONE_MISSING;
    if (cm < CS_NEAR_CM) return CS_ZONE_NEAR;
    if (cm < CS_FAR_CM)  return CS_ZONE_MID;
    return CS_ZONE_FAR;
}
```

### Chosen distance method
Keep logging all three methods (the sample already does). Feed **one** method into
the classifier — **default `ifft`** — selectable via a `#define`. Picking the
empirically best method on this hardware is a deliverable of the test phase (§8).

### Integration point (initiator `main.c` main loop)
Replace the log-only tail of the loop. Change the blocking wait to a timed wait so
absence of ranging yields `MISSING`:

```c
int rc = k_sem_take(&sem_distance_estimate_updated, K_MSEC(CS_RESULT_TIMEOUT_MS));
cs_result_t r = { 0 };
if (rc != 0) {                                   /* no good estimate in window */
    r.valid = false;
    r.zone  = CS_ZONE_MISSING;
} else {
    cs_de_dist_estimates_t d = get_distance(0 /* antenna path */);
    int cm = (int)(d.ifft * 100.0f);             /* chosen method */
    r.valid = isfinite(d.ifft) && cm > 0 && cm < 2000;  /* sanity clamp */
    r.distance_cm = r.valid ? (uint16_t)cm : 0;
    r.zone = cs_classify_distance(r.distance_cm, r.valid);
}
LOG_INF("distance=%u cm zone=%s", r.distance_cm, cs_zone_str(r.zone));
```

## 7. Data flow, known behaviors, and risks

### Data flow
1. Initiator scans for the Ranging Service UUID, connects, encrypts, discovers RAS.
2. CS handshake: capability exchange → config create → security enable → procedure
   params → procedure enable.
3. Per procedure: subevent step data accumulates; peer ranging data is fetched;
   `cs_de_populate_report()` + `cs_de_calc()` produce estimates (gated on quality).
4. Good estimates enter the 9-sample median buffer.
5. Main loop wakes per update (or times out), classifies the median distance, logs
   distance + zone.

### Known baseline behavior kept as-is
On full BLE disconnect the stock initiator calls `sys_reboot()`. This is acceptable
for the spike (board reboots, rescans, reconnects). A clean reconnect loop is
deferred to the state-machine spec. The §6 timeout covers the "connected but
ranging stalled" case as `MISSING`.

### Risks (most likely first)
1. **USB-CDC on the new HS-USB stack — biggest bring-up risk** (bigger than CS).
   Brand-new board; early-boot logs lost until host opens the port. Mitigation:
   enable USBD + CDC ACM, optionally wait for DTR; **fallback to `uart20` + USB-UART
   dongle** (board default, zero USB-stack risk).
2. **Flash fit** — slot0 is 449 K with MCUboot/sysbuild; CS + RAS + CMSIS-DSP FFT +
   USB + logging may be tight. Stock config already trims (mode-3 off, 1 antenna,
   CS-test off). If it overflows: lower log level / disable shell.
3. **Single-antenna accuracy is coarse** (meter-ish, with bias). Expected, not a
   blocker — the 2 m / 4 m zone thresholds are deliberately wide to absorb it.

## 8. Test plan & success criteria

### Bench procedure
Place boards line-of-sight at tape-measured **0.5 / 1 / 2 / 4 / 6 m**, plus
"reflector powered off". For each, record actual distance, the three method
estimates (ifft / phase_slope / rtt), and the classified zone over a ≥60 s window.

### Success criteria
- CS handshake completes (capability → config → security → procedures → estimates)
  on **5 / 5 power cycles**.
- Estimates stream at **≥ 1 Hz for ≥ 60 s** without unexpected connection drops.
- Chosen method lands the **correct zone in ≥ 80 %** of windows; `NEAR` at ≤ 1 m,
  `FAR` at ≥ 6 m.
- Powering off the reflector asserts **`MISSING` within ~`CS_RESULT_TIMEOUT_MS`**.

### Deliverable
`docs/cs-test-results.md` — a table of actual vs ifft vs phase_slope vs rtt vs zone,
used to lock the distance method for later phases.

## 9. Open questions (resolve during implementation)
- Exact v3.2.4 Kconfig symbols for USBD + CDC ACM console on this SoC.
- Whether to expose thresholds / method / window size as Kconfig now or keep as
  `#define` for the spike (default: `#define` for the spike).
- Confirm the reflector `prj.conf` needs only the USB-CDC additions (expected yes).
