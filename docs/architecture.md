# Architecture

## Principle

SymbioSystem should begin as a small, concrete development system. It should
grow only after the first board proves which monitoring and recovery features
are actually valuable.

The core architecture separates the circuit under study from the helper
functions that observe, stimulate, recover, and verify it.

```text
host software / agent
  |
  +-- Supervisor path: debug, reset, boot, UART, power, safety
  |
  +-- Instrument path: digital capture, digital stimulus, analog input/output
  |
  v
Subject PCB
```

The Supervisor and Instrument are Symbionts. They may be external, on-board, or
both.

## Planes

### Subject Plane

The Subject plane is the firmware and electronics being developed or tested.

For the first board, the Subject is:

- STM32 MCU
- `TMC5130` and `TMC5160` driver chips
- SPI and UART communication paths
- step, direction, enable, fault, diagnostic, and timing signals
- optional analog monitor points

### Supervisor Plane

The Supervisor plane is the recovery and authority path.

Default implementation:

- `RP2354B`
- SWD/JTAG to the Subject MCU
- reset and boot control
- UART console/trace bridge
- optional power enable and fault monitoring
- board identity
- safe defaults

Place the Supervisor on the Subject PCB when board area and cost allow it.
Use `DebugPort-10` only when the Supervisor must remain external.

### Instrument Plane

The Instrument plane is measurement and stimulus.

Rev-0 implementation:

- `ADALM2000`
- `InstrumentPort-40`
- digital capture and pattern generation
- analog input and output
- trigger lines

The M2K should not be required for recovering or programming the Subject MCU.
It is a measurement and stimulus backend.

### Host Plane

The host plane starts as scripts and manual workflows. Later it may grow into:

- CLI
- Python API
- manifest validation
- capture backends
- rig truth logs
- agent tools

Do not build this framework until the first board gives it real requirements.

## Operating Modes

These modes are useful even before they are enforced by software:

| Mode | Meaning |
| --- | --- |
| `development` | Agent or human may flash firmware, reset the Subject, alter test firmware, and configure instruments. |
| `observe_only` | Instrumentation may read logs and captures but must not change the Subject state. |
| `recovery` | Supervisor may hold reset, assert boot straps, power-cycle, and reflash known-good firmware. |
| `experiment` | Deterministic experiment firmware runs; any agent intervention must be explicit and logged. |

## Non-Goals For Rev 0

- custom FPGA instrument
- general-purpose oscilloscope replacement
- generic lab automation framework
- distributed capability security
- broad scientific provenance packaging
- public connector ecosystem
- support for arbitrary third-party DUTs

