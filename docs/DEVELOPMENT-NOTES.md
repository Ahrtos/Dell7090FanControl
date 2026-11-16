# Development Notes

These notes preserve the practical reverse-engineering and hardware testing behind **Dell7090FanControl**.

They are intentionally more technical than the main README and document the important findings, failed approaches, and hardware-specific behavior discovered during development.

> [!WARNING]
> These results were obtained on a **Dell OptiPlex 7090 Micro** and must not be assumed to apply to other Dell systems.

## Development test system

Primary development hardware:

- Dell OptiPlex 7090 Micro
- Intel Core i7-11700T
- 32 GB DDR4-3200
- Dell BIOS 1.45.0
- Windows 11 25H2
- Dell 180 W power supply
- Intel AX201 Wi-Fi adapter retained

## Why the project was started

On the development system, Dell's stock firmware fan curve reacted very late.

With the chassis closed, CPU/package temperatures could approach roughly 80 °C during heavier use while the system fan remained comparatively slow and only became aggressive near much higher temperatures.

The goal was therefore not to defeat Dell's thermal protection, but to make the existing blower react earlier and more predictably.

## Working low-level interface

The useful interface is exposed through Dell's WMI diagnostics provider:

```text
Namespace: root\dcim\sysman\diagnostics
Class:     LegacyDiags
Method:    Execute
```

The active diagnostics instance on the development machine was:

```text
ACPI\PNP0C14\WMDG_0
```

## Dell SMM signature test

The following call was used to verify working Dell SMM access:

```text
EAX = 0xFEA3
```

Expected result:

```text
EAX = 0x44494147   ("DIAG")
EDX = 0x44454C4C   ("DELL")
```

## SMM calls verified during development

| Call | Purpose |
|---|---|
| `0x00A3` | Read current fan state |
| `0x01A3` | Set fan state |
| `0x02A3` | Read live fan RPM |
| `0x04A3` | Read nominal RPM for a state |
| `0x10A3` | Read temperature sensor |
| `0x30A3` | Disable BIOS/EC automatic fan control |
| `0x31A3` | Return fan control to BIOS/EC |

For fan 0, manual levels are selected through the second byte of EBX:

```text
Level 1: EBX = 0x00000100
Level 2: EBX = 0x00000200
```

## Fan states and observed RPM

Firmware nominal values reported through `0x04A3`:

| State | Nominal RPM |
|---|---:|
| 0 | 0 |
| 1 | 1000 |
| 2 | 4000 |
| 3 | 5600 |

Real observed speeds on the development machine:

| Mode | Observed RPM |
|---|---:|
| Level 1 | ~1138–1149 |
| Level 2 | ~3970–3986 |
| MAX override | ~5560–5800 |

### State 3 is not a usable manual fan level

Although the firmware reports a nominal value of about 5600 RPM for state 3, actually selecting state 3 did **not** produce a stable third manual fan level.

On the development system it fell back to behavior equivalent to the lower manual state instead of holding ~5600 RPM.

Therefore Dell7090FanControl intentionally uses only:

- SMM Level 1
- SMM Level 2
- Dell `FanCtrlOvrd` for MAX

State 3 must not be treated as a normal third manual level unless future hardware testing proves otherwise.

## Persistent MAX override

MAX mode is not implemented through SMM state 3.

It uses Dell Command | Configure:

```text
cctk.exe --FanCtrlOvrd=Enabled
```

To disable it:

```text
cctk.exe --FanCtrlOvrd=Disabled
```

### Critical behavior

On the development OptiPlex 7090 Micro, `FanCtrlOvrd=Enabled` **persists across reboot**.

A reboot must therefore never be treated as a reset mechanism.

Returning fan control to the BIOS with SMM call `0x31A3` also must not be assumed to clear the persistent MAX override.

The application explicitly checks Dell Command | Configure and verifies:

```text
FanCtrlOvrd=Disabled
```

when leaving MAX.

The v1.0 safety logic retries this verification up to three times before treating the transition as failed.

## Safe mode-transition logic

### MAX → Level 1 / Level 2

1. Verify persistent MAX is disabled.
2. Disable BIOS/EC automatic fan control using `0x30A3`.
3. Set SMM Level 1 or Level 2.
4. Verify persistent MAX is disabled again.

### MAX → Dell BIOS Auto

1. Verify persistent MAX is disabled.
2. Return control to BIOS/EC using `0x31A3`.
3. Wait briefly for firmware handoff.
4. Verify persistent MAX is disabled again.

### Entering MAX

1. Return control to BIOS/EC using `0x31A3`.
2. Enable `FanCtrlOvrd` through Dell Command | Configure.
3. Verify the setting is actually enabled.

### Application exit

A real application exit:

1. Stops the polling timer.
2. Verifies persistent MAX is disabled.
3. Returns control to Dell BIOS/EC.
4. Verifies MAX is disabled again.

Closing the normal window with **X** does not exit the program; it hides it to the tray.

## Temperature sensor investigation

Temperature values were queried through:

```text
EAX = 0x10A3
EBX = sensor index
```

Observed behavior during load testing:

| Sensor | Example behavior |
|---|---|
| 0 | ~34 → 40 °C under CPU load |
| 1 | ~44 °C, largely unchanged |
| 2 | 0 |
| 3 | ~31 °C |
| 4 | ~32 → 34 °C |
| 5 | ~33 °C |
| 6 | ~33 °C |
| 7 | ~35 °C |
| 8 | 0 |

Sensor 0 was selected because it clearly reacted to CPU load.

It is important to understand that **Dell Sensor 0 is not the same value as HWiNFO CPU Package temperature**.

The default automatic thresholds therefore apply to Dell Sensor 0, not CPU Package temperature.

## Default automatic curve

The tested default hysteresis is:

```text
Level 1 → Level 2 at 55 °C
Level 2 → Level 1 below 45 °C
```

This worked well on the development machine with the case closed.

The wide hysteresis prevents rapid switching back and forth around a single threshold.

## Approaches tested and rejected

Several initially promising approaches were investigated before the working implementation was found.

### BIOS settings

The OptiPlex 7090 Micro BIOS did not expose a usable manual fan-control setting, including in Advanced Mode.

### Dell Optimizer

Dell Optimizer did not expose useful thermal or fan controls on this system.

### Dell Command | Configure fan-level options

Dell Command | Configure supported:

```text
--FanCtrlOvrd
```

but did not provide usable direct fan-level options such as:

```text
--FanSpeed
--FanSpeedLvl
```

on this machine.

### DellFanCmd 2.1.1 / old SMM driver

The older DellFanCmd driver path was tested.

The driver loaded, but RPM reads returned invalid values such as:

```text
4294967295
```

This path was considered unreliable and abandoned.

### DellSetThermalSetting 2.1.1

Attempts to apply the `Cool` thermal profile failed and did not produce usable control.

### SMM state 3

As documented above, state 3 reports a nominal 5600 RPM but does not behave as a stable manual level on the tested machine.

## UI / runtime findings

Early builds exposed an important usability problem: Dell Command | Configure can take several seconds to respond.

Polling `cctk.exe` every second caused visible GUI freezes and was abandoned.

The final design therefore:

- checks persistent MAX once during startup
- caches the known state
- invokes Dell Command | Configure only when required
- keeps WinForms responsive during longer transitions using `Application.DoEvents()`
- shows an in-window busy overlay and marquee progress bar while mode changes are being applied

## Tray and startup behavior

The final v1.0 lifecycle was tested across reboot.

Verified behavior:

- Windows autostart works through a scheduled task
- application starts minimized to tray
- saved automatic fan-control settings are restored
- default/custom thresholds survive restart
- tray icon reflects current fan mode
- application remains running when the main window is closed
- intentional Exit restores BIOS control and clears persistent MAX

Tray colors:

- Green — Level 1
- Orange — Level 2
- Red — MAX
- White — Dell BIOS Auto

## Hardware modification considered

A possible physical cooling modification was also considered during development:

- ~80 mm intake opening in the top cover above the blower
- protective grille

This modification is **not required by Dell7090FanControl** and is outside the scope of the software project.

## Important guidance for future development

Before changing low-level fan behavior:

1. Test on real hardware.
2. Never assume behavior from another Dell model applies to the 7090 Micro.
3. Preserve the persistent-MAX safety checks.
4. Do not enable SMM state 3 as a normal level without reproducible hardware evidence.
5. Keep Dell Sensor 0 clearly distinguished from CPU Package temperature.
6. Verify actual RPM after firmware-level changes.
7. Prefer empirical measurements over undocumented assumptions.

## Current known-good baseline

The first public stable release is:

```text
Dell7090FanControl v1.0
```

Known-good baseline at release:

- Dell OptiPlex 7090 Micro
- Intel Core i7-11700T
- BIOS 1.45.0
- Windows 11 25H2
- Level 1 ~1140 RPM
- Level 2 ~3980 RPM
- MAX ~5560–5800 RPM
- Dell Sensor 0
- Default thresholds 55 °C / 45 °C
- Persistent MAX safety verification enabled
- Tray operation verified
- Windows autostart verified

If future development changes any of these assumptions, update this file together with the README and changelog.
