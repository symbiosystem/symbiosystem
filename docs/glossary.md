# Glossary

Use these terms consistently unless a later decision record changes them.

## System Terms

| Term | Meaning |
| --- | --- |
| `SymbioSystem` | The whole architecture: Subject, Symbionts, host software, connector profiles, manifests, and logs. |
| `Subject` | The circuit, PCB, firmware, and chips under study. This is the DUT proper, excluding added supervisor/debug instrumentation. |
| `Subject MCU` | The main MCU on the Subject, such as an STM32 running the firmware being developed. |
| `Symbiont` | Any helper subsystem that attaches to a Subject to observe, stimulate, debug, recover, or verify it. |
| `Supervisor` | The `RP2354B` debug/recovery/control MCU. It owns SWD/JTAG, reset, boot, UART bridge, power/safety controls, and board identity when present. |
| `Instrument` | M2K-like analog/digital measurement and stimulus functionality: logic capture, pattern generation, analog input, analog output, triggers, and protocol observation. |
| `Bridge` | An external adapter board between an Instrument and a Subject connector. |
| `Node` | A Subject PCB that includes its own Supervisor and can participate directly in SymbioSystem workflows. |
| `Manifest` | Machine-readable board/capability description, likely named `symbiosystem.yaml`. |
| `Rig Truth Log` | A run artifact containing timing evidence, firmware hashes, reset/fault events, instrument configuration, and agent actions. |

## Connector Terms

| Term | Meaning |
| --- | --- |
| `InstrumentPort-40` | The first 40-pin measurement/stimulus connector profile for M2K-like instruments. |
| `DebugPort-10` | Optional debug/supervisor profile for SWD/JTAG, reset, boot, UART, and `VTREF_SENSE`. |
| `SymbioPort-50` | Future logical combination of `InstrumentPort-40` plus `DebugPort-10`. Not the rev-0 default. |
| `HostPort` | Generic term for a Subject-side connector where a Symbiont attaches. Use a specific profile name when possible. |

## Naming Guidance

`SymbioSystem` is the working umbrella name. Avoid introducing new product names
until the first boards clarify the natural boundaries.

Good near-term names:

- `SymbioBridge M2K40`: external M2K-to-`InstrumentPort-40` adapter
- `TMC51x0 Node`: first STM32 plus TMC driver validation board with Supervisor
- `TMC51x0 Subject`: first board if it excludes the Supervisor
- `InstrumentPort-40`: first measurement connector
- `DebugPort-10`: optional debug connector

