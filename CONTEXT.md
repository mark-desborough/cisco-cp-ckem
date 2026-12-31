# Cisco CP-CKEM / CP-BEKEM Reverse Engineering Context

**Target:** Cisco Unified IP Color Key Expansion Module (`CP-CKEM-C=` / `CP-CKEM-W=`, codename `"Longsword"`)
**Related Target:** Cisco Business Edition Key Expansion Module (`CP-BEKEM=`) & 8800-series KEM (`CP-8800-A-KEM`, `"FOX KEM"`)
**Display:** 480x272 16-bit colour TFT
**Host Phones:** `8961`, `9951`, `9971` (CP-CKEM) | `8851`, `8861`, `8865` (CP-BEKEM / 8800)

## Hardware & USB Comparison
| Property | CP-CKEM-C= (Verified) | CP-8800-A-KEM / BEKEM (Forum dmesg) |
|---|---|---|
| Internal USB Hub | `04b4:6560` Cypress CY7C65640 TetraHub | `05e3:0608` Genesys USB2.0 Hub |
| KEM VID:PID | `0698:e8e9` (`bcdUSB 1.10`, `bcdDevice 1.05`) | `1836:1235` (full-speed via `dwc_otg`) |
| USB Strings | Mfr: `Cisco Systems, Inc.` \| Prod: `Longsword KEM` | Mfr: `FOX` \| Prod: `KEM` \| Serial: `3` |
| Class/Sub/Proto | `255 / 255 / 255` (Vendor Specific) | `255` (Vendor Specific) |
| Power | Self-Powered (`0xc0`), `MaxPower 2mA` (36–60V isolated flyback) | Unknown |
| Platform / FW | MIPS32 big-endian Cisco ASIC (08-0730-03) MCU + Xilinx Spartan FPGA \| `ckem.*` | Linux `3.4.110-rt140-v1.3.5-rc3+` ARMv5 \| `wkem.*` |
| Spine Interface | 8-pin + dummy USB mechanical/shield plug | 4 flat pads + USB socket |

## CP-CKEM-C= Spine Pinout & Isolation Bridge
- **Mechanical Key:** ~1-pad physical gap between the two HV DC pins (`KEM 1` & `KEM 2`).
- **USB Connector:** Mechanical alignment + shield bridge only (no internal contacts; no female USB jack on KEM). Shield extra legs labeled pins `9` & `10` on phone side.
- **Onboard Power:** 36V supplied at boot by phone (gated by PoE/DC power budget) -> 10-pin isolated flyback transformer (`Pulse PG0738NL` or `EE 835-01065F 1542 CN2`, 36–60V input).
- **Soldering Note:** Raised spine pads lift easily with minimal force.

| KEM Pin | Spine Pin | Signal | Spine Bridge |
|---|---|---|---|
| 8 | 1 | USB `5V+` (`VBUS`) | Series small brown caps |
| 7 | 2 | USB `D+` (Green) | Series small white caps |
| 6 | 3 | USB `D-` (White) | Series small white caps |
| 5 | 4 | USB Shield | Direct (no caps) |
| 4 | 5 | USB `GND` (Black) | Series small white caps |
| 3 | 6 | 1-Wire Device ID (suspected) | Series small white caps |
| *(gap)* | *(gap)* | *Physical spacing (~1 pad width)* | — |
| 2 | 7 | `36–60V DC+` | Series large caps (isolated) |
| 1 | 8 | `36–60V DC-` | Series large caps (isolated) |

## CP-CKEM-C= USB Endpoints (`0698:e8e9`, IF 0, Alt 0)
- `0x01` EP1 OUT | Bulk | 64B | interval `0`
- `0x82` EP2 IN | Bulk | 64B | interval `0`
- `0x83` EP3 IN | Interrupt | 64B | interval `5`

## Host Driver (`lkem.ko`) & Extraction Notes
- **Firmware Source:** `cmterm-88xx-sip.14-0-1-0001-135.k3.cop.sgn`
- **Extraction:** `dd` skip ~420B Cisco sig -> `tar -xzvf` -> mount `rootfs88xx.14-0-1-0001-135.sbn` (SquashFS)
- **Driver Path:** `lib/modules/3.0.31/extra/lkem.ko` (`/home/slbuild/master/ip_sl/infra/drivers/bigeasy/lkem/lkem_driver.c`)
- **Supported Aliases:** `usb:v1836p1235d*` and `usb:v0698pE8E9d*`
- **Device FW (`wkem.14-0-1-0001-135.bin`):** SquashFS (`binwalk -e`), Linux `3.4.110-rt140-v1.3.5-rc3+` ARMv5, `g_serial.ko` + `g_kem.ko` (`FOX KEM 201609`)

## Confirmed Factory Reset (CP-CKEM-C= & Single-LCD 8800)
1. Power cycle -> hold **Page 1** until white + 1s -> release (LEDs red)
2. Hold **Page 2** >= 1s -> release (LEDs amber)
3. Press lines in sequence: **5, 14, 1, 18, 10, 9** -> blue screen + spinner

## Open Questions & Next Steps
- **1-Wire ID (KEM Pin 3):** Probe KEM Pin 3 with a logic analyzer/scope during phone boot to check for 1-Wire (DS24xx/DS28xx) presence/ROM read before the phone unlocks the 36V supply.
- **CP-BEKEM Spine:** Compare the 4 flat pads on `CP-BEKEM` (`1836:1235`)—likely drops the USB lines on the pads (moving USB to the actual USB socket) while keeping `36–60V DC+/-`, `GND`, and `1-Wire ID` on the 4 flat pads.
- **Protocol Mapping:** Inspect `lkem.ko` and `g_kem.ko` to document command framing across EP1 OUT, EP2 IN, and EP3 IN.

## USB Protocol for the CP-CKEM-C=

### Transport & Host Binding
- **Device:** Cisco CP-CKEM (`0698:e8e9`), interface `0` (detach kernel driver if active, `set_configuration()`, claim `0`).
- **Endpoints:** `EP_OUT` (bulk/frame writes), `EP_INTR_IN` (64B event/ACK drain with short timeouts).
- **TX chunking:** Split frames into 640-byte chunks; pace with ~20–50 ms sleeps and drain `EP_INTR_IN`.
- **Sequence:** `u16` big-endian (`1..0xFFFF`, wrap `0 -> 1`), mirrored in ACK traffic.

### Wire Framing
- **Layout:** `>BHHI` + `payload` + `0x20` trailer
  - `0x10` SOF (1B)
  - `seq` (u16 BE)
  - `msg_id` (u16 BE)
  - `len` (u32 BE)
  - `payload` (`len` bytes)
  - `0x20` EOF (1B)

### Message IDs
| ID | Direction | Payload | Role |
| :--- | :--- | :--- | :--- |
| `0x1000` | TX | `01` | Hello / session start (inline) |
| `0x1002` | TX | empty | Version query |
| `0x100A` | TX | empty | Start tasks |
| `0x1011` | TX | `00 00 00 c8 01` | Downstream / HULK power config |
| `0x2003` | TX | `>IIB` + 2600B | Line mask upload (`len`, `0`, `line_idx`) |
| `0x2000` | TX | `>BB` + `00*12` | Line slot enable/style (`line_idx`, `style`, 14B total) |
| `0x2004` | TX | `u8` (0–15) | Brightness |
| `0x3000` | RX/TX | `seq` BE | ACK / completion path (inline) |
| `0x3001` | TX | `00 00` | Wakeup |
| `0x3019` | TX/RX | control | Control/state exchange (inline) |
| `0x5000` | TX (custom) | `>BBHHHHH` + pixels | Planned direct-rect hook (bypassing badge/line limits) |

### Line & Page Model
- **Capacity:** 18 line slots (`0..17`) per page; each slot uses a 2,600-byte mask.
- **Lifecycle:** `0x2003` (upload mask) -> drain -> `0x2000` (apply `style`). Blank lines use `00 * 2600` with `style=0x00`.
- **Limits:** No stock raw-canvas blit; state gates can ACK while skipping queue insertion, and unknown IDs drop.

### Extension Rules
- Preserve `>BHHI ... \x20` framing, 640B chunking, and `seq` ACK alignment so `EP_INTR_IN` stays in sync.
- Keep `init()` (`0x1000` -> `0x3001`) intact before sending `0x2003`/`0x2000` or custom `0x5000` payloads.

## Repo Files
- `README.md`: Full Cisco KEM family matrix
- `cookies.md`: Firmware extraction, `dmesg` trace, USB descriptors, factory reset
- `cp-ckem-spine-pinout.md`: Full spine pinout, capacitor bridge, flyback transformer notes, and PCB photos
- `pictures`: Directory with photos and descriptions on the pins for the cp-ckem-c=
