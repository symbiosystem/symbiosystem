# Agent Guidance

This repository is the fresh planning root for the SymbioSystem project.

## Project Goal

Keep the project grounded in the first concrete use case:

- STM32-based `TMC51x0` test board
- several `TMC5130` / `TMC5160` SPI and UART configurations
- firmware-driver development and verification for the `TMC51X0` Arduino
  library
- `ADALM2000` measurement/stimulus through `InstrumentPort-40`
- `RP2354B` Supervisor, preferably on-board when practical

Do not expand the project into a general instrument platform before this
vertical slice is working.

## Vocabulary

Use the terms in [docs/glossary.md](./docs/glossary.md). In particular:

- `Subject`: the circuit/PCB being studied, excluding helper instrumentation.
- `Supervisor`: the `RP2354B` debug/recovery/control MCU.
- `Instrument`: M2K-like analog/digital measurement and stimulus.
- `Symbiont`: any attached helper instrument or supervisor function.
- `InstrumentPort-40`: first M2K measurement connector profile.
- `DebugPort-10`: optional debug/supervisor connector profile.
- `SymbioPort-50`: future combined profile only.

## Current Architecture Decisions

- Start with `InstrumentPort-40`, not the previous `CTC-50` connector.
- Prefer an on-board `RP2354B` Supervisor on development/science boards when
  board area allows it.
- Keep M2K measurement/stimulus separate from debug/recovery authority.
- Keep the M2K bridge board simple: mostly wiring and protection between the
  native M2K connector and `InstrumentPort-40`.
- Defer custom FPGA instrumentation until the M2K workflow has been tested.
- Defer broad manifests, MCP, OCapN, provenance packaging, and multi-backend
  frameworks until the first board exposes a real need.

## Adjacent Repositories

Historical and supporting repositories may be useful:

- `/home/peter/Repositories/orb-weaver/code-to-copper`
- `/home/peter/Repositories/orb-weaver/ctc-spec`
- `/home/peter/Repositories/orb-weaver/ctc-adapter-m2k`
- `/home/peter/Repositories/orb-weaver/ctc-benchctl`
- `/home/peter/Repositories/orb-weaver/kicad-libs`
- `/home/peter/Repositories/orb-weaver/guix-agent-tools`
- `/home/peter/Repositories/arduino/TMC51X0`

Do not modify those repositories unless explicitly asked.

## Work Style

- Read the docs before proposing new terminology.
- Prefer small decision records and concrete board requirements over abstract
  platform design.
- Keep pinout changes explicit and versioned.
- Use SymbioSystem KiCad library conventions when hardware work starts. These
  may be derived from the older Orb-Weaver libraries, but active board files
  should use SymbioSystem names and paths.
- If creating KiCad projects, use the existing `kicad-libs` and
  `guix-agent-tools` workflows rather than inventing new setup machinery.
