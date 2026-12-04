# How clients and ConformU treat a battery SafetyMonitor and a read-only Switch

Research for issue #3185 (map #3182, EcoFlow River 2: a SafetyMonitor on battery level plus a Switch with read-only
telemetry). Reading only: nothing was installed, built, run or connected. The transport of the power station was not
examined.

Pinned sources (all read on 2026-12-05):

| Source | Pin |
| --- | --- |
| This tree | `origin/main` at `ad4bca18362af471188484c9d36dc2d2bad1ff53` |
| ConformU `main` | `bafca31b52008cf324e8806914ff96df51992631`; latest release read: `v4.6.0-rc.1` (2026-10-26) |
| N.I.N.A. `develop` | `db6b9090acdf27af3e5d9548a7c4231e8572fbb3` (github.com/isbeorn/nina) |
| ASCOM interface docs | https://ascom-standards.org/newdocs/safetymonitor.html and https://ascom-standards.org/newdocs/switch.html |

## Short answers

1. **N.I.N.A. and `IsSafe` false.** The first false reading acts: there is no debounce or hysteresis in the client.
   A disconnected or erroring monitor counts as unsafe. Any threshold smoothing must live in the driver.
2. **N.I.N.A. and read-only switches.** `CanWrite` false puts the switch in the "Gauges" section: name, the raw
   `GetSwitchValue` number, and the description in italics. No unit, no min/max, no step is shown, so units go in the
   name or description.
3. **ASCOM switch contract.** A read-only sensor still must answer `MinSwitchValue < MaxSwitchValue`, `SwitchStep > 0`,
   `CanAsync` (false, mandatory) and a name. Writes throw `MethodNotImplemented`; the three async members do too when
   `CanAsync` is false. No unit member exists.
4. **ConformU.** The SafetyMonitor suite reads `IsSafe` once and checks speed only; it does not check the value.
   The Switch suite checks the range, step, `CanWrite`/`CanAsync` consistency and the write-refusal exception.
   One check on ConformU `main` is newer than every report in this tree (see "Risk" below).
5. **In-tree.** Link loss makes `IsSafe` read false without throwing (decision 0009 rule 3). The Gemini hub is the
   precedent for read-only telemetry switches. Decisions 0009, 0016, 0010, 0013, 0004, 0018, 0024 and 0003 bind a
   new driver; the conditional ones are listed below.

## 1. N.I.N.A.

Read from source at the pin above; the N.I.N.A. docs pages for the Safety Monitor tab and the Switch tab are only
two or three sentences and say nothing on sequencer behaviour (https://nighttime-imaging.eu/docs/master/site/tabs/equipment/safetymonitor/ ;
.../switch/). The docs page for the sequencer returned 404, so nothing below comes from N.I.N.A. prose docs.

### What `IsSafe` going false does

- The device is polled every `DevicePollingInterval`, default 2 s (`NINA.Profile/ApplicationSettings.cs:55`;
  `NINA.WPF.Base/ViewModel/Equipment/SafetyMonitor/SafetyMonitorVM.cs:64-68`). A change raises `IsSafeChanged`
  (`SafetyMonitorVM.cs:91-99`).
- A monitor error is read as unsafe: `AscomSafetyMonitor.IsSafe` calls `GetProperty(..., rethrow: false,
  useLastKnownValueOnError: false, errorValue: false)` (`NINA.Equipment/Equipment/MySafetyMonitor/AscomSafetyMonitor.cs:28`).
  So a driver that throws `DriverException` (decision 0009 rule 1, decision 0010 rule 8) is seen as unsafe too.
- Sequencer "Loop while safe" (`SafetyMonitorCondition`): `Check` is `Connected && IsSafe`
  (`NINA.Sequencer/Conditions/SafetyMonitorCondition.cs:94`), and a watchdog runs every 5 s (line 44) and interrupts the
  parent instruction set when unsafe (`InterruptWhenUnsafe`). "Loop while unsafe" is the inverse (line 148).
- "Wait until safe" (`NINA.Sequencer/SequenceItem/SafetyMonitor/WaitUntilSafe.cs:94-100`): loops, re-reading every
  5 s (`WaitInterval`, line 71), until `Connected && IsSafe`. A disconnected monitor does not fail validation.
- "Unsafe" trigger (`NINA.Sequencer/Trigger/SafetyMonitor/TriggerOnUnsafe.cs:366-409`): on `IsSafeChanged` to false, or
  on a disconnect after the monitor was seen connected (`hasSeenConnected`, lines 36, 90-95), it interrupts the running
  items of the root container, runs the user's "before wait" instructions, waits until safe, then runs the "after wait"
  instructions. N.I.N.A. itself parks or closes nothing; the user's instructions do.
- No debounce, delay or hysteresis is applied in any of these. A battery percentage that flickers around a threshold
  will interrupt the sequence on each flicker.

### How read-only switches show

- On connect the hub scans every id: `CanWrite` true builds an `AscomWritableSwitch`, false builds a read-only
  `AscomSwitch` (`NINA.Equipment/Equipment/MySwitch/Ascom/AscomSwitchHub.cs:46-55`). Only
  `MethodNotImplementedException` is caught there (line 57); any other exception from `CanWrite` is not.
- The read-only constructor reads `GetSwitchName`, `GetSwitchDescription` and `GetSwitchValue` once
  (`Ascom/AscomSwitch.cs:30-32`). A `GetSwitchValue` that throws at connect aborts that scan (read from source, not run).
  The telemetry switch therefore needs a defined value at Connect (the Gemini hub uses a -127 / 0 % "absent" convention,
  `.github/instructions/gemini.instructions.md:89`).
- Each poll re-reads name and value only; the description is read once (`AscomSwitch.cs:47-48`; `SwitchVM.cs:207`).
- The panel: read-only switches go to the "Gauges" group (`LblGauges`, `NINA/View/Equipment/Switch/Generic.xaml:42-85`):
  name, `{Binding Value}` with no format or unit, and the description in italic text. N.I.N.A.'s docs say the same:
  "In this section all readonly switches will be displayed." Minimum, maximum and step are not shown for read-only
  switches. Writable switches pick a boolean template only when min = 0, max = 1 and step = 1
  (`NINA/View/Equipment/Switch/SwitchTemplateSelector.cs:34`).
- The only Switch sequencer item found by file name is `SetSwitchValue` (writable only). No core N.I.N.A. condition
  reads a switch value, so a battery switch is for display; the safety decision must come from the SafetyMonitor.
  A plugin could do more (unverified).

## 2. ASCOM contract (ISwitchV3 and ISafetyMonitorV3)

Source: https://ascom-standards.org/newdocs/switch.html, https://ascom-standards.org/newdocs/safetymonitor.html.
`docs/AlpacaDeviceAPI_v1.yaml` only links to these pages for each member (`/safetymonitor/{device_number}/issafe` at
line 3557, `canwrite` 3610, `switchstep` 3914); it adds no rule of its own.

| Member | Rule for a read-only sensor | Where this tree stands |
| --- | --- | --- |
| `MaxSwitch` | integer count, ids 0..MaxSwitch-1; mandatory | `SwitchDriver::get_max_switch` |
| `CanWrite(id)` | false for "a limit switch or a sensor" | Gemini `gemini_pdh_switch_driver.cpp:331-335` |
| `MinSwitchValue` / `MaxSwitchValue` | float; max must exceed min; a read-only sensor still returns both | Gemini table lines 104-112 |
| `SwitchStep` | float, greater than zero; steps = (max-min)/step + 1; mandatory | Gemini 0.01 for V/A/W/temp |
| `GetSwitchValue` | between min and max in steps; must not throw MethodNotImplemented | read live, cache-served |
| `GetSwitch` | boolean; for a variable switch false at min, true otherwise; may throw InvalidOperation for a temporary unknown state | Gemini `get_switch_value(id) > min` (line 348) |
| `GetSwitchName` / `GetSwitchDescription` | short name; fuller text for a tooltip | Gemini names + "(V, read-only)" suffix |
| `SetSwitch` / `SetSwitchValue` | `MethodNotImplemented` when `CanWrite` is false | Gemini throws `NotImplemented` (0x400, the same Alpaca code) at `gemini_pdh_switch_driver.cpp:560` |
| `CanAsync` | mandatory, must not throw MethodNotImplemented; V3 | false |
| `SetAsync` / `SetAsyncValue` / `StateChangeComplete` | `MethodNotImplemented` when `CanAsync` is false | see Risk |
| `SetSwitchName` | optional | Gemini accepts it even on read-only ids |
| DeviceState | per id `GetSwitch{n}`, `GetSwitchValue{n}`, `StateChangeComplete{n}`, plus `TimeStamp` | `switch_driver.h:44-95` (one base, never per vendor) |

- Units: the ASCOM page defines no unit member and no unit text; values are plain floats. Units can only live in the
  name or description, and N.I.N.A. shows no unit (section 1).
- `IsSafe`: "True when the monitored state is safe for use." It must be implemented, must not throw
  PropertyNotImplemented, raises NotConnected when not connected and DriverException for "hardware or communication
  errors". The page gives no rule for "safety cannot be determined", for hysteresis, or for a stale reading. DeviceState
  must return `IsSafe` and `TimeStamp` "if they are known". Connect/Disconnect/Connecting and DeviceState arrived in V3.

## 3. ConformU (source at the pin; `ConformU/Conform/`)

### SafetyMonitor (`SafetyMonitorTester.cs`)

- Reads `IsSafe` once as mandatory, with `TargetTime.Fast` (100 ms, `Globals.cs:40`) (`SafetyMonitorTester.cs:237`).
  The value is logged OK whatever it is; ConformU never asserts safe or unsafe.
- The check that `IsSafe` is false while disconnected "was removed on 16th March 2025 after feedback on ASCOM Talk and
  agreement at a Core Team meeting" (line 173). So ConformU neither requires nor forbids decision 0009's "false on a
  lost link".
- Platform 7 base checks (`DeviceTesterBaseClass.cs:850-1020`): DeviceState must hold only `IsSafe` and `TimeStamp`;
  anything else is an issue, a missing `IsSafe` is INFO. `Connect()`/`Disconnect()` are timed Standard (1 s).
- In-tree evidence: the Remote Alpaca SafetyMonitor report against OmniSim passes, `IsSafe` 0.001 s
  (`AlpacaCore/conformu/Remote Alpaca/OmniSim/OmniSim-safetymonitor-Linux-arm64.txt:37,61`).

### Switch (`SwitchTester.cs`)

- Per id, in order: name (an issue if the switch can neither read nor write and has a name, line 305-318), description,
  min, max (issue if max <= min, line 438), step (issue if <= 0, if >= range, or if the range is not a whole multiple
  of the step: info within 1%, issue beyond, lines 463-513), `CanWrite`, `CanAsync` (issue when `CanWrite` is false and
  `CanAsync` is true, line 567), `GetSwitch`, `GetSwitchValue`, `SetSwitchName` (optional).
- Write refusal: with `CanWrite` false, `SetSwitch`, `SetSwitchValue`, `SetAsync` and `SetAsyncValue` must throw
  MethodNotImplemented, or over Alpaca the NotImplemented code; anything else is an issue
  (`SwitchTester.cs:755-778, 981-1004, 1213-1236, 1421-1444`). Gemini's read-only ids pass this
  (`AlpacaCore/conformu/Gemini/Power & Data Hubs Advanced 3/Linux-arm64.txt:751-758`).
- Every read-only member is timed Fast (100 ms), and the DeviceState read too; the Gemini hub serves 73 properties in 43 ms
  from a cache (`SUPPORTED-DRIVERS.md:701`).
- ConformU has no unit or naming check beyond the above.

### Risk: `StateChangeComplete` when `CanAsync` is false (unverified for a release)

ConformU commit `28fe4185` (2026-10-31, "Switch - Add tests that SetAsync, SetAsyncValue and StateChangeComplete throw
MethodNotImplementedExceptions when CanAsync is false") adds `CheckAsyncNotImplemented` (`SwitchTester.cs:562, 571,
1544-1590`). It is not in `v4.6.0-rc.1` (grep count 0 at that tag; `main` is 18 commits ahead), and I found no later
release. The tree's Switch drivers, including Gemini (`gemini_pdh_switch_driver.cpp:397-401`), the power-port base
(`util/power_port_switch_driver.h:278-282`), ZWO, Player One and WandererAstro, return `true` from
`StateChangeComplete` while `CanAsync` is false, so they would raise an issue on a ConformU release that carries the
check. The ASCOM page agrees with the new check. A new Switch driver for this map would hit the same issue.
Throwing in `get_state_change_complete` also omits that id's three DeviceState members, because
`switch_driver.h:68-82` reads the three together and drops the id when one throws; that interaction is unverified
against ConformU's DeviceState-versus-GET consistency check.

## 4. In-tree precedents

### Remote Alpaca SafetyMonitor (the only SafetyMonitor driver)

- `AlpacaCore/src/vendors/remotealpaca/remotealpaca_safetymonitor_driver.cpp:117-125`: `IsSafe` is served from the
  polled frame (stale frame still served); a latched fault throws `DriverException` "communications compromised"
  (decision 0009 rule 1); once the link is lost `IsSafe` returns `false` and does not throw; never connected or
  client-disconnected throws `NotConnected`.
- Loss bound: `util::kLinkStalenessBound` = 30 s (`util/link_health.h:28`). Test:
  `AlpacaCore/tests/test_remotealpaca_safetymonitor.cpp:299-331` (two failed polls still serve the last frame, the third
  faults, 30 s after the last good frame it reads false). Header comment `remotealpaca_safetymonitor_driver.h:15-19`
  cites the "#1753 maintainer decision, 2026-11-16": "a dead link never reads safe".
- Rule text: `.github/instructions/ascom-contract.instructions.md:137`, `AGENTS.md:73`, `CONTEXT.md:56`,
  `.github/instructions/remotealpaca.instructions.md:87-100`.
- Base class `safetymonitor_driver.h:29-52`: DeviceState is `IsSafe` + `TimeStamp`, empty while disconnected and after a
  loss found by the read itself. `SUPPORTED-DRIVERS.md:586` says the Remote Alpaca vendor has no hardware evidence.
- Implication for a battery monitor (inference, not a recorded rule): an unreadable or stale battery level maps to
  `false` or `DriverException` (which N.I.N.A. reads as unsafe) and never to a held "safe". Where the threshold sits and
  whether it has hysteresis is not fixed by any source read; decision 0013 rule 6 says the first native SafetyMonitor is
  written for the named device with no shared abstraction.

### Gemini Power & Data Hubs Advanced 3 Switch (read-only telemetry as switches)

- 24 switches; ids 15-23 are read-only telemetry, DC1 is a read-only always-on output
  (`AlpacaCore/src/vendors/gemini/gemini_pdh_switch_driver.cpp:93-112`). Unit goes in the description text, e.g.
  `"Total input voltage (V, read-only)"`, range 0..30, step 0.01. `CanAsync` false, async members throw
  `MethodNotImplemented` (lines 337-364, 391-395).
- Write refusal throws `NotImplemented` (line 560), after the `NotConnected` check for a disconnected driver
  (`ascom-contract.instructions.md:569-571`).
- Reads are served from a cache the reader thread refreshes; a fault throws `DriverException` on every value read, a
  lost link makes `ensure_connected()` answer `NotConnected` (lines 453-480).
- Tests: `AlpacaCore/tests/test_gemini_pdh_switch.cpp:1050-1075` (read-only ids: `CanWrite`/`CanAsync` false,
  range and step, both writes `NotImplemented`, values unchanged). ConformU 4.5.0 on real hardware: 0 errors, 0 issues
  (`SUPPORTED-DRIVERS.md:698-701`; `AlpacaCore/conformu/Gemini/Power & Data Hubs Advanced 3/Linux-arm64.txt`).
- The stated reason for exposing telemetry as switches: "the vendor only shows these in a pop-up window; exposing
  them is what makes them usable in NINA" (`gemini.instructions.md:89`).
- Other read-only ports: iMate DC3, WandererBox DC1/DC2 (`SUPPORTED-DRIVERS.md:714, 761`).

### Base interfaces and instructions

- `AlpacaCore/include/alpacacore/switch_driver.h`: all members above pure virtual; `get_device_state()` is `final`
  (no per-vendor override; `ascom-contract.instructions.md:573-593`). `safetymonitor_driver.h` has only `get_is_safe`.
- `AGENTS.md:120,197`: only the ten ASCOM device types. A power station is therefore a SafetyMonitor and a Switch,
  with no new type.
- Interface versions: Switch 3, SafetyMonitor 3 (`ascom-contract.instructions.md:575-577`; the Remote Alpaca driver
  returns 3). Bumping a version needs a fresh ConformU V4 run on real hardware (`ascom-contract.instructions.md:610-611`).

## 5. Decision records that bind a new SafetyMonitor or Switch driver

Always (a native vendor driver of these types):

| Record | Rule that applies |
| --- | --- |
| 0009 link loss and relink | R1 faulted link: `Connected` stays true, reads throw `DriverException` with the fault text. R2 lost at once on positive evidence, or when a fault stands past `kLinkStalenessBound` (30 s). R3 while lost: `Connected` false, operations `NotConnected`, **SafetyMonitor `IsSafe` returns false without throwing**, DeviceState empty. R4 no autonomous reconnect; only the client's Connect relinks. R5 `get_link_fault()` keeps the last text. |
| 0016 getters never wait on device I/O | R1 no getter takes a lock held across device I/O (`IsSafe` and every switch getter are FAST-timed). R2 lock order `transition_mutex_` then I/O lock then state `mutex_`. R3 `Connected` lock-free; names, `Max*`, `Can*` published at end of connect. |
| 0013 designs to avoid | R6 no shared SafetyMonitor implementation or "safety input" abstraction before a named device needs it; write the driver for the named device, with a catalog descriptor and a fake. The first SafetyMonitor note in section 6 of that record must be updated by the PR. |
| 0004 device catalog | R1 config fields declared once in the vendor's schema/catalog pair; R4 API config rejected on validation failure, persisted config normalised; R5 secrets dropped when sanitised. |
| 0018 persisted UniqueID | R2 the router assigns the stored ID; the driver supplies only `fallback_unique_id()`. |
| 0024 device names | R1 `get_name()` is brand + model, no `(`, `,`, path or state; R4 other detail goes in `get_description()` (no device I/O). |
| 0003 docs drift | R3 every repo path named in instruction files and records resolves. |

If poll-fed (the likely shape for a battery):

| Record | Rule |
| --- | --- |
| 0010 snapshot-served state | R1 getters read the snapshot, never the device; R6 the instruction file states per getter what a stale frame means, and stale alone never refuses; R7 serve the frame through `util::PolledState`; R8 a value only the device supplies and not yet held throws `DriverException`, never `InvalidOperation`. |
| 0005 task clock | R1 waits, sleeps and deadlines read the injected `TaskClock`; R2 tests advance the fake clock, never `sleep_for`. |
| 0006 async operation ownership | R1 a cancellable background body runs in a `util::AsyncOperation` slot, no raw `std::thread` member. |

If the transport is of that kind:

| Record | Applies when |
| --- | --- |
| 0023 outbound clients | HTTP or cloud: R2 only through `util::HttpClient`, R3 body bound, scheme allow-list, timeout on every call |
| 0007 LAN threat model | R5 a URL field accepts only `http`/`https` with a size cap; R8 no credential in a client-facing error or `LastConnectError`; R9 a client-triggerable failure is not logged at WARNING |
| 0017 serial port ownership | serial or USB-serial link (shared open helper, exclusive claim, handshake confirms identity) |
| 0015 SDK seams / 0026 vendored SDK | a vendor SDK is linked or its binaries committed |
| 0025 daemon privilege | R2 daemon code starts no process (relevant to any helper-tool design) |

Read and judged not to apply: 0001, 0002, 0008, 0011, 0012, 0014, 0019, 0020, 0021, 0022, 0027 (telescope, camera,
rotator, GPIO power-port or server-lifecycle topics). 0021 and 0027 would bind only if the power station drove GPIO
ports, which it does not.

## Unverified or not covered

- No ConformU, N.I.N.A. or hardware run; every client behaviour above is from source at the pinned commits. N.I.N.A.
  version-to-commit mapping (which release a user runs) is not established.
- No ASCOM text on "safety undetermined", hysteresis or stale readings; the choice is not constrained by any primary
  source read.
- Whether a ConformU release newer than `v4.6.0-rc.1` carries the `StateChangeComplete` check: none was found, not
  checked beyond the releases list.
- How ConformU judges a DeviceState that omits a switch's members (the throw-in-`StateChangeComplete` case).
- Plugins or other clients (Voyager, SGP, KStars/Ekos, NINA plugins) were not read.
- EcoFlow River 2 interfaces (BLE, cloud API, local) were not examined; which of 0023, 0007, 0017, 0015/0026 apply
  depends on that.
