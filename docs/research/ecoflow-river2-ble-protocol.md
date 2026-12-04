# EcoFlow River 2 over Bluetooth LE with no internet: protocol research

Research for [#3183](https://github.com/open-astro/AlpacaBridge/issues/3183)
(map [#3182](https://github.com/open-astro/AlpacaBridge/issues/3182), draft spec
[#501](https://github.com/open-astro/AlpacaBridge/issues/501)). Done on 2026-12-05 by
reading source code and documents only. Nothing was run against hardware, and no
community code was executed.

The unit in question is the **plain EcoFlow River 2 (256 Wh)**, serial prefix `R601` or
`R603`. Every finding below says which model it was shown on. "Unverified" means no
source read here confirms it for the plain River 2.

## Short answer

Probably yes, but nobody in the sources has shown it on a plain River 2.

- The community code treats the plain River 2 exactly like the River 2 Max and Pro
  (same class, same packets). Its authors state the plain model was **untested** when
  support was added.
- A session needs the unit's serial number (it is in the Bluetooth advertisement) and
  the numeric **user ID of the EcoFlow account the unit is bound to**. Getting that user
  ID needs the EcoFlow cloud once. After that, the code path that connects and reads
  makes no network call.
- Battery level, watts in and out, time remaining, temperatures and charging state are
  pushed by the unit about once per second per message type (measured on a River 2 Pro
  log, not a plain River 2).
- A second, independent project reads the battery percentage of a plain River 2 straight
  from the advertisement, with no connection and no login. That would be enough for a
  SafetyMonitor on its own, but it rests on one author's report.

## Sources

| # | Source | Commit read | Licence | Role |
|---|--------|-------------|---------|------|
| S1 | [rabits/ha-ef-ble](https://github.com/rabits/ha-ef-ble) | `fb709a6e7f9e9740834d0b9cb8ed1ce285dfeff1` (2026-12-01, v1.3.2) | Apache-2.0 | Main implementation (Python). Covers River 2 family. |
| S2 | [rabits/ef-ble-reverse](https://github.com/rabits/ef-ble-reverse) | `9fdc35654c3c89f3382af6a2c81bf568734a678f` (2024-12-14) | Apache-2.0 | Original reverse engineering. Smart Home Panel 2 and Delta Pro Ultra only. |
| S3 | [npike/ha-ecoflow-ble](https://github.com/npike/ha-ecoflow-ble) | `0726ed4b20abfdb1b5da38df06f79fe66d6dbfe3` (2025-02-20) | Apache-2.0 | Battery percent from the advertisement. "Only tested with a River 2". |
| S4 | [kernelorg/esphome-ecoflow-ble](https://github.com/kernelorg/esphome-ecoflow-ble) | `fec74cc2fdd82f2d94e0fbadc24fb32770e65ccb` (2026-11-23) | Apache-2.0 (port of S1), micro-ecc BSD-2-Clause | C++ port of S1 for ESP32. |
| S5 | [xKhronoz/Ecoflow-BLE-NUTd](https://github.com/xKhronoz/Ecoflow-BLE-NUTd) | `f05681dd68944414f4a6630c58f3c0c95598500f` (2026-11-17) | GPL-3.0 | Go port of S1, read-only. |
| S6 | [vwt12eh8/hassio-ecoflow](https://github.com/vwt12eh8/hassio-ecoflow) | README only (archived, last push 2023-05-04) | MIT | Private LAN protocol of first-generation units. |
| S7 | [EcoFlow developer docs](https://developer-eu.ecoflow.com/us/document/introduction) | site build `ef-open-platform_v2.6.7`, read 2026-12-05 | EcoFlow, no reuse licence | Official API. |

S1 file paths below are relative to `custom_components/ef_ble/` at the commit above.
S4 and S5 both say they follow S1 and are not independent evidence for the protocol.

## 1. Protocol version and model coverage

**Plain River 2 is in the code, and was untested by the authors.**

- S1 has one class for the whole River 2 family. The plain River 2 is matched by serial
  prefix `R601` / `R603`; Max is `R611` / `R613`; Pro is `R621` / `R623`. Max and Pro
  subclass the plain class and change only the serial prefixes
  (`eflib/devices/river2.py:36-40`, `:92-101`; `eflib/devices/river2_max.py`;
  `eflib/devices/river2_pro.py`; `eflib/device_mappings.py:155-160`).
- The S1 README lists the family as "River 2 (Pro, Max)" (`README.md:744`). The draft
  spec read that as "Max and Pro only". The code says otherwise.
- The pull request that added the family says: "River 2 Pro tested in #43, Max in #138,
  regular one untested, but there should be no difference"
  ([ha-ef-ble PR 155](https://github.com/rabits/ha-ef-ble/pull/155), merged 2026-02-06).
- No later report from a plain River 2 owner was found. One issue is titled "River 2"
  ([ha-ef-ble issue 218](https://github.com/rabits/ha-ef-ble/issues/218)), but its
  attached log shows the unit matched the River 2 Pro class, so it is a Pro.
- S1 has no test for any River 2 model (`tests/eflib/` has no `test_river2*.py`).
- S2 does not cover the River 2 at all (`README.md:6-8`: Smart Home Panel 2 and Delta
  Pro Ultra).

**Protocol layers, as S1 implements them for the family:**

| Layer | Value | Evidence | Shown on |
|-------|-------|----------|----------|
| Advertisement | Local name `EF-R2*`, manufacturer ID `0xB5B5`, data starts `0x13 'R' '6' '0'` for the plain model | S1 `manifest.json:149-165`, `eflib/devicebase.py:69` | Matcher exists for plain; not confirmed by a scan. |
| Advertisement fields | byte 0 protocol version, bytes 1-16 serial (ASCII), byte 17 status, byte 18 product type, byte 22 capability flags; encryption type = bits 3-5 of byte 22, default 7 when the data is short | S1 `eflib/devicebase.py:580-616` | Generic. |
| GATT | Notify `00000003-0000-1000-8000-00805f9b34fb`, write `00000002-...`; fallback Nordic UART `6e400003-...` / `6e400002-...` | S1 `eflib/connection.py:66-75` | Generic. Which pair the plain River 2 exposes: unverified. |
| Outer frame, encryption type 7 | `5A 5A`, type, `01`, length (LE16), AES-128-CBC body, CRC16 | S1 `eflib/encpacket.py:23-50`, `eflib/frame_assembler.py:31-108` | River 2 Pro and Max (see below). |
| Inner packet | `AA`, version **2**, length (LE16), CRC8, ..., src, dst, cmd_set, cmd_id, payload, CRC16 | S1 `eflib/packet.py:39-140`; `eflib/devices/river2.py:103-105` (`packet_version` returns 2) | Family. |
| Payload | Fixed-layout little-endian binary structs, not protobuf | S1 `eflib/model/base.py`, `eflib/devices/river2.py:21-25` | Family. |

**Which encryption type the plain River 2 advertises is unverified.** S1 reads it from
the advertisement at run time. For the Pro and Max it was type 7 at least when support
landed: at that commit (`2520924`, 2026-02-06) S1 had only the type 7 handshake; type 1
arrived a month later (`91ac738`, 2026-03-09) and type 0 in May (`41084b5`). A scan of
the real unit settles this (read manufacturer data byte 22).

## 2. Session setup: authentication, encryption, key material

All from S1 `eflib/connection.py`. Shown on River 2 Pro and Max; plain unverified.

1. **Pick the handshake** from the advertised encryption type (`:740-760`):
   - Type 0: no encryption.
   - Type 1: AES-128-CBC, key = MD5(serial), IV = MD5(reversed serial) (`:790-795`).
     Needs no secret beyond the serial.
   - Type 7 (everything else): steps 2 and 3.
2. **Key exchange** (`:804-840`): ECDH on curve **secp160r1**. The client sends
   `01 00` + its public key in a `5A5A` frame; the unit answers with its public key.
   IV = MD5(shared secret). Interim key = first 16 bytes of the shared secret.
3. **Session key** (`:843-864`, `:955-985`): the client sends `02`; the unit returns
   16 random bytes and a 2-byte seed, encrypted with the interim key. Session key =
   MD5(16 bytes taken from a fixed **65,280-byte table** at an offset derived from the
   seed, followed by the 16 random bytes). The table is `eflib/keydata.py` in S1 and
   `util/login_key_gen.py` in S2.
4. **Auth status** (`:866-880`, `:921-933`): packet src `0x21`, dst `0x35`, cmd_set
   `0x35`, cmd_id `0x89`, empty payload.
5. **Authentication** (`:882-907`): packet cmd_set `0x35`, cmd_id `0x86`, payload =
   MD5(user ID + serial) as 32 uppercase hex characters. Reply payload `00` is
   success. Other codes (`eflib/exceptions.py:93-102`): `01` need refresh token, `02`
   device internal error, `03` device already bound, `04` need bind first, `05` app
   send data error, `06` wrong key, `07` maximum devices.

**What is needed from the cloud:**

- The **user ID** is a number assigned by EcoFlow to the account. S1 gets it by logging
  in to `https://api.ecoflow.com/auth/login` (regional hosts exist) with the account
  email and password and reading `data.user.userId` (`eflib/login.py:56-121`). It can
  also be typed in by hand (`config_flow.py:438-464`).
- The unit must be **bound to that account in the EcoFlow app** first
  (S1 `README.md:828-830`).
- No EcoFlow developer account or API key is needed for this (S5
  `docs/ble-authentication.md:10`).

**Does it work offline afterwards?** In the code, yes: the login helper is used only by
the setup form (`config_flow.py:739`); the connect path takes the stored user ID
(`__init__.py:87`, `:163`; `eflib/devicebase.py:343-381`) and talks only to the unit.
S1 states "No internet connection required" (`README.md:15`) and its stated purpose is
internet outages (`README.md:926-930`).

Unverified:

- How the unit knows which user ID to accept. The token is checked by the unit, so the
  binding must be stored on it, but no source explains when it is written, or whether
  the unit must have been online for the app's binding to reach it.
- Whether a unit that stays offline for months keeps accepting the same token.
- Whether the plain River 2 uses type 7 or type 1 (see section 1).

**For a C++ implementation:** MD5, AES-128-CBC and ECDH on secp160r1 are all needed for
type 7. S4 does this in C++ with micro-ecc (`components/ecoflow_ble/uECC.c`). Whether
the OpenSSL build on Debian trixie arm64 enables secp160r1 is unverified.

## 3. Telemetry

All from S1 `eflib/devices/river2.py:107-143` and the struct files under `eflib/model/`.
Written for the family; confirmed by users on River 2 Pro and Max; plain unverified.

Five message types, told apart by (src, cmd_set, cmd_id):

| Message | src, cmd_set, cmd_id | Struct file | Useful fields |
|---------|----------------------|-------------|---------------|
| PD heartbeat | `0x02, 0x20, 0x02` | `direct_pd_heartbeat_pack.py` | `soc` (u8 %), `wattsInSum` (u16 W), `wattsOutSum` (u16 W), `remainTime` (i32), `sysVer` (4 bytes), `wifiVer`, `errCode`, `carWatts`, `usb1Watts`, `typec1Watts`, `typec1Temp`, `carTemp`, `sysChgDsgState`, `backupSoc` |
| EMS heartbeat | `0x03, 0x20, 0x02` | `direct_ems_heartbeat_pack.py` | `chgState`, `chgRemainTime` (u32), `dsgRemainTime` (u32), `lcdShowSoc`, `f32LcdShowSoc`, `maxChargeSoc`, `minDsgSoc`, `fanLevel`, `bmsWarningState` |
| BMS heartbeat | `0x03, 0x20, 0x32` | `direct_bms_heartbeat_pack.py` | `f32ShowSoc` (float %), `soc`, `temp` (u8), `maxCellTemp`, `minCellTemp`, `maxMosTemp`, `vol`, `amp`, `cycles`, `soh`, `remainCap`, `fullCap`, `inputWatts`, `outputWatts`, `sysVer`, `errCode` |
| Inverter heartbeat | `0x04, any, 0x02` | `direct_inv_heartbeat_pack.py` (`DirectInvDeltaHeartbeatPack`) | `inputWatts`, `outputWatts`, `outTemp`, `dcInTemp`, `fanState`, `sysVer` |
| MPPT heartbeat | `0x05, 0x20, 0x02` | `mppt_heart.py` (`Mr330MpptHeart`) | `inWatts`, `outWatts`, `mpptTemp`, `chgState`, `cfgChgType`, `carState`, `carTemp`, `swVer`, `cfgAcEnabled` |

Answers per item in the ticket:

| Item | Available | Where | Note |
|------|-----------|-------|------|
| State of charge | Yes | BMS `f32ShowSoc`; also PD `soc`, EMS `lcdShowSoc` | S1 uses the BMS float (`river2.py:53`). |
| Watts in / out | Yes | PD `wattsInSum`, `wattsOutSum` | AC split in the inverter message, DC input in MPPT. |
| Time remaining | Yes | EMS `chgRemainTime`, `dsgRemainTime` | Unit (minutes?) not stated in S1: unverified. |
| Temperatures | Yes | BMS `temp`, cell and MOS min/max; inverter, MPPT, port temps | S1 exposes only BMS `temp`. Scaling of the others unverified. |
| Charging state | Yes, as raw fields | EMS `chgState`, PD `sysChgDsgState`, MPPT `chgState` | S1 does not decode them. Meaning of values unverified. |
| Firmware version | Present as raw fields | PD `sysVer` and `wifiVer`, BMS `sysVer`, inverter `sysVer`, MPPT `swVer` | S1 does not decode or expose them for this family. Byte order and format unverified. |

**Pushed or polled:** pushed. The River 2 class sets no polling timer and sends no
request after authentication (`river2.py` has no `add_timer_task`; compare
`eflib/devices/delta_pro.py:259`, which polls).

**How often:** about once per second per message type. Measured from the debug log
attached to ha-ef-ble issue 218 (a River 2 Pro): 24 BMS, 24 EMS, 25 PD, 17 MPPT and 16
inverter messages in 24 seconds. Plain River 2: unverified.

**Gaps to plan for:**

- The inverter message is withheld while AC output is off; S1 waits 10 s and then
  assumes zero (`eflib/devicebase.py:37-40`; `river2.py:58-59`).
- Structs can arrive shorter than the full layout; S1 truncates the layout to fit
  (`eflib/model/base.py:109-112`, `:151-162`). Firmware differences likely show up here.
- The PD struct was wrong in S1 for five weeks and still mostly worked
  ([ha-ef-ble PR 219](https://github.com/rabits/ha-ef-ble/pull/219)). Field offsets
  near the end of a struct deserve captured frames from the real unit.

### Battery percent in the advertisement (no connection)

S3 reads the battery percentage from manufacturer data **byte 17** (the byte right
after the serial), maps serial prefix `R60` to "River 2", and says it was tested only
with a River 2 (`custom_components/ecoflow-ble/ecoflow_ble/protocol.py:8-27`;
`README.md:20`). It never authenticates.

This conflicts in part with S1, which calls byte 17 "status" and treats its top bit as
an "active" flag (`eflib/devicebase.py:604`, `:611`). Both can be true if the low seven
bits are the percentage. Unverified, and so is whether the unit keeps advertising while
the phone app is connected. One passive scan of the real unit answers both.

## 4. One Bluetooth connection at a time

S1 says so for all EcoFlow devices: "EcoFlow devices support only one BLE connection at
a time. If you want to manage your device via the EcoFlow mobile app, you must
temporarily disable this integration" (`README.md:791-795`).

No source tests this on a plain River 2, and nothing in the code enforces or detects
it: **unverified** for this unit. Users with connection failures on River 2 Pro and Max
routinely report turning the phone's Bluetooth off first
([issue 169](https://github.com/rabits/ha-ef-ble/issues/169),
[issue 380](https://github.com/rabits/ha-ef-ble/issues/380)), which fits the claim but
does not prove it.

## 5. Offline paths other than Bluetooth

None found for the River 2.

- **Official API: cloud only.** EcoFlow's documentation describes HTTP to
  `https://api.ecoflow.com` signed with an access key and secret key, and MQTT to
  `mqtt.ecoflow.com`. The introduction says "the application and the server can
  communicate through HTTP or MQTT protocol; the device and the server can communicate
  through MQTT". The site's script bundle contains no mention of Bluetooth. Of the
  River 2 family it carries a document for the River 2 Pro only (`river2Pro.md`); there
  is none for the plain River 2 (S7).
- **LAN:** S6 uses a private local network protocol, but lists only first-generation
  units (River Max, River Pro, Delta Mini, Delta Max, Delta Pro) and is archived. No
  source shows a River 2 answering on the LAN: unverified, assume no.
- **USB:** no source read here describes a data protocol on the River 2's USB ports:
  unverified, assume no.
- **Announced, not available:** the S1 maintainers report that EcoFlow told them it is
  building a local API, with a LAN "Local Mode" announced for STREAM devices
  ([ha-ef-ble discussion 521](https://github.com/rabits/ha-ef-ble/discussions/521),
  2026-10-01). Second-hand, and nothing in it names the River 2.

## 6. Licences and what may be reused

AlpacaBridge is AGPL-3.0-or-later with a vendor-SDK linking exception (`LICENSE`,
`README.md:116`, `debian/copyright:27`).

| Source | Licence | Reuse in AlpacaBridge |
|--------|---------|-----------------------|
| S1 ha-ef-ble, S2 ef-ble-reverse, S3, S4 | Apache-2.0 | Allowed. Apache-2.0 code can be included in an AGPL-3.0 work. A C++ port of S1's structs, tables and handshake is a derived work: keep the Apache-2.0 licence text and attribution for the ported parts, and mark changed files (Apache-2.0 section 4). Neither S1 nor S2 ships a `NOTICE` file. S4 is a precedent (`LICENSE.ha-ef-ble`). |
| micro-ecc inside S4 | BSD-2-Clause | Allowed with its copyright notice, if secp160r1 is not available from OpenSSL. |
| S5 Ecoflow-BLE-NUTd | GPL-3.0 | Avoid copying. GPL-3.0 code can be combined with AGPL-3.0 code but stays GPL-3.0, which complicates this project's single licence and its linking exception. It adds nothing S1 does not have. |
| S6 | MIT | Allowed, but not relevant to the River 2. |
| S7 EcoFlow docs | No reuse licence | Read for facts only. |

Two risks that the licence table does not cover, for the owner to decide:

1. **The 65,280-byte key table is EcoFlow's, not the community's.** S2 says the
   protocol was recovered from the EcoFlow Android app with JADX and Ghidra
   (`README.md:779-791`). The table is needed for encryption type 7. The Apache-2.0
   licence of S1 and S2 can only cover what their authors own. Shipping the table in
   AlpacaBridge's repository and Debian package is a decision, not a given. Type 1 and
   the advertisement path do not need it.
2. **EcoFlow has asked the S1 project to stop.** S1's README says "According to
   agreement with Ecoflow we can't add new devices after release v1.3.0"
   (`README.md:38-40`), and the maintainers report EcoFlow calls the Bluetooth protocol
   unsafe (discussion 521). Expect firmware to change the protocol, and expect S1 to
   stop being a maintained reference.

## Unverified, in one place

Everything here needs the real plain River 2 (a scan, or a probe session) to settle:

1. That the plain River 2 works with S1's River 2 code at all (authors: untested).
2. Its advertised encryption type (7, 1 or 0) and which GATT characteristic pair it
   exposes.
3. Whether advertisement byte 17 is the battery percentage, and whether the unit still
   advertises while another client is connected.
4. The one-connection limit on this unit.
5. Push rate, struct lengths and field offsets on this unit's firmware.
6. Format of the firmware version fields, units of time remaining, meaning of the
   charging-state values.
7. Whether authentication keeps working when the unit never goes online again, and how
   the unit learns the bound user ID.
8. secp160r1 support in the OpenSSL build on the Raspberry Pi 5 image.
9. No LAN or USB data path (absence of evidence only).

## What this means for the map

- A throwaway probe on the Pi is justified before the spec is trusted: items 1 to 5
  above decide the transport design, and a passive scan alone answers 2 and 3.
- If byte 17 holds up, a SafetyMonitor could work from advertisements only: no user ID,
  no key table, no connection held, no conflict with the phone app. The Switch
  telemetry would still need the full session.
