# Bluetooth LE client options for AlpacaBridge

Research for issue [#3184](https://github.com/open-astro/AlpacaBridge/issues/3184), part of map [#3182](https://github.com/open-astro/AlpacaBridge/issues/3182) (EcoFlow River 2 over offline Bluetooth LE, read-only telemetry). Researched 2026-12-05. Reading only: nothing was installed and no hardware or rig was touched.

Evidence markers: **confirmed** (read in the cited source), **unverified** (not confirmed from a primary source here).

## Short answer

AlpacaBridge can be a BLE GATT client by talking to `bluetoothd` over the system D-Bus with the `sd-bus` it already links. This needs no new build or runtime library: `libsystemd-dev` is already a build dependency and BlueZ is a run-time `Recommends`, the way `network-manager` and `polkitd` are today. Every operation in the ticket (scan, connect, discover services, write, notifications, MTU) has a BlueZ D-Bus method or property. The one real cost is that sd-bus signal handling needs a dedicated bus connection and thread; `AcquireNotify` avoids it by handing back a file descriptor. The licence-clean alternatives are a thin C++ wrapper over D-Bus (sdbus-c++, LGPL-2.1) or nothing at all; SimpleBLE is not usable (Business Source License 1.1).

## 1. Can BlueZ be driven over D-Bus with the existing sd-bus?

**Yes, confirmed from the BlueZ docs.** BlueZ (tag 5.82, the version in Debian 13) documents each step:

| Need | BlueZ call | Source |
|---|---|---|
| Find adapter | Objects `/org/bluez/hci0`, interface `org.bluez.Adapter1`; `Powered` is read-write | [org.bluez.Adapter.rst](https://github.com/bluez/bluez/blob/5.82/doc/org.bluez.Adapter.rst) (`Object path`, `Powered` property) |
| Scan | `SetDiscoveryFilter({Transport:"le", Pattern:..., DuplicateData:...})`, `StartDiscovery()`, `StopDiscovery()`. Each client gets one discovery session; the scan stops when all sessions end. `Transport "le"` = LE scan only; `Pattern` matches a device address or name prefix | Adapter.rst, methods section |
| Advertisement data | `Device1` properties `UUIDs`, `ManufacturerData`, `ServiceData`, `AdvertisingData`, `RSSI` | [org.bluez.Device.rst](https://github.com/bluez/bluez/blob/5.82/doc/org.bluez.Device.rst) |
| Connect | `Device1.Connect()`; errors `NotReady`, `Failed`, `InProgress`, `AlreadyConnected`. `Disconnect()` ends the link. | Device.rst, `Connect()` |
| Discover services | After connect BlueZ resolves the GATT database itself and exports `GattService1` and `GattCharacteristic1` objects under `.../dev_XX_XX_XX_XX_XX_XX/serviceNN/charNNNN`. `Device1.ServicesResolved` says when resolution is done. | [GattService.rst](https://github.com/bluez/bluez/blob/5.82/doc/org.bluez.GattService.rst), [GattCharacteristic.rst](https://github.com/bluez/bluez/blob/5.82/doc/org.bluez.GattCharacteristic.rst), Device.rst `ServicesResolved` |
| Walk the tree | Standard `org.freedesktop.DBus.ObjectManager.GetManagedObjects` plus `InterfacesAdded` / `InterfacesRemoved` signals | [D-Bus specification, ObjectManager](https://dbus.freedesktop.org/doc/dbus-specification.html) (the spec text contains `GetManagedObjects`; BlueZ's object paths above rely on it) |
| Write | `GattCharacteristic1.WriteValue(array{byte}, dict options)`, option `type` = `"command"` (write without response), `"request"` (with response) or `"reliable"`; also `offset`. | GattCharacteristic.rst, `WriteValue` |
| Notifications | `StartNotify()` then the `Value` property changes and `PropertiesChanged` is emitted per notification or indication; `StopNotify()`; the `Notifying` property reports state. | GattCharacteristic.rst, `StartNotify`, `Value` |
| Notifications without signals | `AcquireNotify(dict) -> (fd, uint16 mtu)`: BlueZ enables notifications and delivers each one on the returned socket fd; `Value` is then not updated; closing the fd releases it; HUP on disconnect. Works only if `NotifyAcquired` is offered (characteristic has `notify` or `indicate`) and no other client called `StartNotify`. Optional method. | GattCharacteristic.rst, `AcquireNotify` |
| Writes without D-Bus per write | `AcquireWrite(dict) -> (fd, uint16 mtu)`, write-without-response characteristics only; while held, `WriteValue` returns `NotPermitted`. | GattCharacteristic.rst, `AcquireWrite` |
| MTU | There is no MTU call on `Device1` or `Adapter1` (grep of both docs for "mtu" finds nothing). The MTU is the read-only `GattCharacteristic1.MTU` property, and the second return value of `AcquireWrite` / `AcquireNotify`. The doc notes it can only be negotiated once and is symmetric; the acquire fds are closed on reconnect because the MTU is renegotiated. | GattCharacteristic.rst, `MTU` property and acquire notes |

**What the in-tree sd-bus code already does** (so the call shapes exist and are tested):

- Open the system bus: `sd_bus_default_system(&bus_->bus)` at `AlpacaHTTP/src/util/wifi_manager.cpp:991`.
- Method calls, property reads and writes, container reads of `a{sa{sv}}`, `ay`, `ao`: `wifi_manager.cpp:202-340` (`sd_bus_get_property*`, `sd_bus_call_method`, `sd_bus_message_enter_container`, `sd_bus_message_read_array`), property write at line 1187 (`sd_bus_set_property`).
- `sd_bus_call(..., 0, ...)` with timeout 0 (lines 434, 451, 546): sd-bus default method timeout. The default value is **unverified** here; check `sd_bus_call(3)` before relying on it.

**What it does not do, and BLE needs:** no signal match and no receive loop. `AlpacaHTTP/tests/fake_nm_bus.h:52` lists "Signals, D-Bus introspection ... are not modelled", and a grep of `AlpacaHTTP/src/util/*.cpp` finds no `sd_bus_match`, `sd_bus_process` or `sd_bus_wait`. The WiFi manager polls. Reading BLE notifications through `PropertiesChanged` needs:

- `sd_bus_match_signal(bus, &slot, "org.bluez", path, "org.freedesktop.DBus.Properties", "PropertiesChanged", cb, userdata)` ([sd_bus_match_signal(3)](https://www.freedesktop.org/software/systemd/man/latest/sd_bus_match_signal.html): signature confirmed, and the handler is called for each matching message; the message is only borrowed, so `sd_bus_message_ref()` it to keep it).
- Something that pumps the connection: `sd_bus_process()` returns 0 when nothing was pending, then the caller waits with `sd_bus_wait()` or polls `sd_bus_get_fd()` ([sd_bus_process(3)](https://www.freedesktop.org/software/systemd/man/latest/sd_bus_process.html)).
- Thread rule from the same page: only one thread may operate on a given bus object at a time, different threads may use it at different times, separate objects run in parallel. So a notification pump needs its **own** `sd_bus` connection on its own thread, apart from the one `WifiManager` holds.

`AcquireNotify` sidesteps all three: the fd is a plain socket that can be read with `poll()`/`read()` the way serial ports are read today (`docs/decisions/0017-serial-port-ownership.md`). The cost is that it is an optional method and the `NotifyAcquired` property must be present. Whether the River 2 characteristic and BlueZ 5.82 on the rig offer it is **unverified** (needs hardware).

## 2. Alternatives

| Option | Licence | Debian 13 | Maintenance | Verdict |
|---|---|---|---|---|
| **sd-bus directly** (in-tree) | LGPL-2.1+ libsystemd, already linked (`AlpacaHTTP/CMakeLists.txt:331`, `debian/control:18`) | libsystemd 257.13-1~deb13u1 in trixie ([sources.debian.org/src/systemd](https://sources.debian.org/api/src/systemd/)) | Same as the WiFi manager | Recommended baseline |
| **sdbus-c++** (Kistler-Group) | LGPL-2.1 ([GitHub licence](https://github.com/Kistler-Group/sdbus-cpp), `COPYING`) | `sdbus-cpp` 2.1.0-1 in trixie ([sources.debian.org/src/sdbus-cpp](https://sources.debian.org/api/src/sdbus-cpp/)) | Release v2.4.0, last push 2026-11-30 | Fine technically (typed proxies, built-in event loop thread), but adds a new package and a C++ wrapper over the library already in use. Only worth it if hand-written sd-bus message code grows large. Trixie `-dev` package name unverified. |
| **SimpleBLE** | **Business Source License 1.1**, not open source. Production use only if "Non-Commercial"; "deploying it within ... a for-profit organization where it adds business value" is excluded; Change License GPL-3.0 four years after each version's release ([LICENSE.md](https://github.com/simpleble/simpleble/blob/main/LICENSE.md)). | Not in Debian: `sources.debian.org/api/src/simpleble` and `libsimpleble` return 404 | Active (v1.4.0, 2026-11-03). Its Linux backend is BlueZ over libdbus (`simpledbus/CMakeLists.txt` calls `find_package(DBus1 REQUIRED)`), so it is the same transport with a new dependency | Reject. AlpacaBridge is AGPL-3.0-or-later (`LICENSE`, header of `wifi_manager.cpp`); BUSL's use limits are additional restrictions on the user. Whether it is legally combinable is a legal question, **unverified**; it is also not packageable from Debian. |
| **gattlib** (labapart) | Not stated by the GitHub API (`license: None`); README says it supports BlueZ v4 and v5 | Not in Debian (404) | Last push 2024-07-17 | Reject: no clear licence, stale, C library over the same D-Bus API. |
| **Raw L2CAP / ATT socket** (`libbluetooth`, `AF_BLUETOOTH`/`BTPROTO_L2CAP`) | libbluetooth is LGPL-2.1 (BlueZ `COPYING.LIB`); BlueZ daemons are GPL-2.0 (`COPYING`) | `libbluetooth-dev` is built from `bluez` 5.82-1.1 ([debian/control](https://sources.debian.org/data/main/b/bluez/5.82-1.1/debian/control)) | We would own the ATT client: MTU exchange, service discovery, CCCD writes, reconnect, pairing | Reject. It bypasses `bluetoothd`, which already owns the controller and the LE connection. Whether a second ATT client on the same adapter conflicts with a running `bluetoothd` is **unverified** (the `l2cap(7)` man page was not retrievable); we would also need the `CAP_NET_RAW`/`CAP_NET_ADMIN` family of capabilities, which `docs/decisions/0025-daemon-privilege.md` allows only through a decision-record change (see section 3). |

Process-level alternatives (`bluetoothctl`, `gatttool`, `btgatt-client`) need a subprocess, which `docs/decisions/0025-daemon-privilege.md` rule 2 forbids ("Daemon code starts no process") and `AGENTS.md`/`docs/architecture.md:172` repeat ("no subprocesses, no sudo").

## 3. What the service needs at run time

**BlueZ version on the image.** Debian 13 (trixie) ships `bluez` **5.82-1.1** ([sources.debian.org/api/src/bluez](https://sources.debian.org/api/src/bluez/)); sid has 5.88. The 5.82 tag documents every call used above (`AcquireNotify`, `AcquireWrite`, `MTU`, `SetDiscoveryFilter` all present in `doc/org.bluez.GattCharacteristic.rst` and `doc/org.bluez.Adapter.rst` at tag 5.82, checked by grep). The Raspberry Pi 5 image the project ships is built on trixie but whether it **installs** `bluez` today is **unverified**: grep of `debian/` and `docs/` finds no "bluetooth" or "bluez" at all. `debian/control` lists `network-manager, polkitd` under `Recommends` (line `Recommends:`) and the BLE feature should do the same with `bluez`; a hard `Depends` would force Bluetooth onto every board.

**Permissions for the service user.**
- `debian/alpacabridge.service` runs as `alpacabridge` with `NoNewPrivileges=true` and `AmbientCapabilities=CAP_SYS_TIME CAP_NET_ADMIN` (lines 9, 29, 46-47); `PrivateDevices` is deliberately not set.
- BlueZ's shipped D-Bus policy (`src/bluetooth.conf`, identical at tag 5.82 and in the Debian source `5.82-1.1`) has `<policy context="default"><allow send_destination="org.bluez"/></policy>`: any local user may send to `org.bluez`. So the `alpacabridge` user needs **no polkit rule, no extra group and no capability** for the D-Bus calls above. Debian's `bluez.postinst` creates a `bluetooth` group but the policy file does not key on it. Caveat: whether `bluetoothd` itself denies a method for a non-root caller (some methods ask for authorization through agents, e.g. pairing) is **unverified**; telemetry from a non-bonded GATT server should not need pairing, but whether the River 2 requires bonding is a separate research question (map #3182 / #3185 onwards), **unverified** here.
- This lands inside decision 0025: a system D-Bus service already called over sd-bus, with no new privilege. Rule 3 of that record (`docs/decisions/0025-daemon-privilege.md`) is not triggered because no privileged operation is added. Rule 2 (no process) is kept.
- The unit's `ProtectKernelModules` / `RestrictSUIDSGID` lines do not affect D-Bus. `RestrictAddressFamilies` is not set in the unit, so nothing blocks `AF_UNIX` sockets; the fds returned by `AcquireNotify` are Unix sockets (BlueZ docs say "Only sockets are supported"; the family is **unverified**).

**Onboard Bluetooth on the Pi 5 next to WiFi.** The Pi 5 has Bluetooth 5.0 / BLE and dual-band 802.11ac WiFi on one combo chip: the Raspberry Pi launch post names the Infineon CYW43455 ([raspberrypi.com/news/introducing-raspberry-pi-5](https://www.raspberrypi.com/news/introducing-raspberry-pi-5/), as reported by search; the Pi 5 product brief does not name the chip). Radio coexistence between the AP that AlpacaBridge's WiFi manager creates (`docs/wifi-manager-design.md:137` table: `brcmfmac`, hotspot validated on ch36) and BLE scanning on 2.4 GHz is **unverified**; no primary source was read for it. It must be checked on the rig: a 5 GHz AP avoids 2.4 GHz overlap in principle, which is a design reason to prefer a 5 GHz AP when BLE is active, not a measured fact.

**USB dongle fallback.** BlueZ lists adapters as `hci0`, `hci1`... under the adapter object path (`Object path: [variable prefix]/{hci0,hci1,...}` in `org.bluez.Adapter.rst`), so a second controller appears as another `org.bluez.Adapter1` with no code change if the client enumerates adapters through `GetManagedObjects` instead of hard-coding `hci0`. Which dongle chipsets work with the Debian 13 kernel without firmware not shipped in `firmware-*` packages is **unverified**.

## 4. A hardware-free fake

**The existing fake** (`AlpacaHTTP/tests/fake_nm_bus.h`, `fake_nm_bus.cpp`, 1312 lines): it defines every libsystemd function the manager calls at link time (`target_link_options(test_wifi_manager PRIVATE "LINKER:--as-needed")`, `AlpacaHTTP/CMakeLists.txt:650-658`), so the production code runs unchanged and `libsystemd` is never loaded. It models a typed D-Bus value (`DBusValue`), message read rules checked against libsystemd 259, scripted failures by key (`script("GetSettings", {-EIO})`), and leak counters (`live_messages()`, `live_buses()`). Its own header says signals are not modelled (line 52).

**Option A: extend a link-level sd-bus fake to BlueZ.** Reuse `DBusValue`, the message-rule code and the leak ledger, add a model of `Adapter1` / `Device1` / `GattCharacteristic1` and `ObjectManager`. Pro: the whole sd-bus call path is exercised, as in the WiFi tests. Con: the fake must grow signal delivery plus `sd_bus_process` / `sd_bus_wait` / `sd_bus_get_fd` semantics, which is the part the existing fake does not have and the part with the most defects in practice (threading rule above). A test binary cannot hold two fakes of the same C symbols, so the BLE and WiFi tests would stay separate executables.

**Option B (recommended): a narrow seam, decision 0015 style.** Define a small interface (for example `BleGattLink`: `connect`, `resolve_services`, `write(char, bytes)`, `subscribe(char, callback)`, `mtu(char)`, `disconnect`) under `AlpacaCore/include/alpacacore/vendor/<vendor>/`, with a scripted fake and a `Locked...` decorator in `AlpacaCore/tests/` as `docs/decisions/0015-sdk-seams.md` rules 1-2 require. The real implementation is the only code that touches sd-bus and BlueZ. The fake follows rule 4 and 5: stricter than BlueZ where they differ and never blocking unless a test sets a hook. The BlueZ rules worth encoding in the fake come straight from the docs above: `WriteValue` is `NotPermitted` while an acquire fd is held; `StartNotify` is `NotPermitted` while `AcquireNotify` is held; the acquire fds close on reconnect and the MTU must be read again; `Value` is not updated while notify is acquired; `Connect` on a `Connected` device is `AlreadyConnected`; a disconnect delivers a HUP. A thin integration test of the real implementation over a fake bus (Option A, limited to method calls) can come later if wanted.

Why B over A: the cost of the NM fake came from modelling a large property tree and its message rules. For BLE the risk is behaviour over time (notification ordering, a disconnect in the middle of a write), and a seam fake expresses that directly, while link-level faking adds an event-loop emulation. `docs/decisions/0023-outbound-clients-in-vendor-wrappers.md` set the same pattern for the HTTP client (`util::HttpClient` with real, scripted fake, locked decorator).

## 5. Where this puts the transport (inputs for the next ticket)

- sd-bus is linked by **AlpacaHTTP only** today (`AlpacaHTTP/CMakeLists.txt:331` links it to the `alpacahttp` target; a grep of `AlpacaCore/CMakeLists.txt` and `scripts/check_layering.py` finds no systemd reference). A BLE vendor under `AlpacaCore/src/vendors/` would add `libsystemd` to a vendor library: allowed by the layering gate as long as the `alpacacore` target does not link vendor targets (`scripts/check_layering.py` rules L1-L3), the same shape as a vendor needing `libgpiod` (`debian/control` `libgpiod-dev`). That choice, and whether a vendor library may talk to a system bus, is not covered by an existing decision: it belongs in the ticket that decides placement.
- `docs/decisions/0013-designs-to-avoid.md` section 1 rejects a universal `VendorAdapter`; a BLE seam should stay inside the one vendor wrapper, not be a generic transport layer shared by unrelated vendors, until a second BLE device exists.
- Link loss and snapshots: notifications fit `docs/decisions/0010-snapshot-served-state.md` (served from a snapshot) and `docs/decisions/0016-getters-never-wait-on-device-io.md`; link loss follows `docs/decisions/0009-link-loss-and-relink-policy.md`. A BLE disconnect is signalled by `Device1.Connected` going false (and HUP on acquire fds, per the docs).

## Unverified items

1. Whether the production image installs `bluez` today; grep of `debian/` and `docs/` finds no mention.
2. Whether the River 2 characteristic offers `AcquireNotify` (hardware).
3. Whether `bluetoothd` 5.82 refuses any needed method to a non-root, non-`bluetooth`-group caller beyond the D-Bus policy file (needs a rig test).
4. WiFi/BLE coexistence behaviour on the Pi 5 combo chip.
5. USB Bluetooth dongle chipset and firmware support on Debian 13.
6. Whether a raw L2CAP ATT socket conflicts with a running `bluetoothd` (`l2cap(7)` unreachable).
7. Trixie binary package names for sdbus-c++ (`sdbus-cpp` source 2.1.0-1 confirmed, `-dev` name not).
8. Legal combinability of SimpleBLE's BUSL-1.1 with AGPL-3.0-or-later.
9. Default `sd_bus_call` timeout when passed 0.
10. Whether River 2 requires pairing or bonding (outside this ticket).
