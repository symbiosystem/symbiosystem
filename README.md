# SymbioSystem

SymbioSystem gives software agents practical, recoverable, and measurable
access to custom scientific electronics.

The project starts small. The first target is not a universal instrument or a
general lab-control framework. The first target is a board-level development
workflow for testing one chip family and its firmware driver, using:

- a Subject PCB containing an STM32 and several `TMC5130` / `TMC5160` motor
  driver configurations
- an optional on-board `RP2354B` Supervisor for debug, recovery, UART, reset,
  boot, and safety/control tasks
- an external `ADALM2000` through an `InstrumentPort-40` connector for digital
  protocol observation, timing checks, analog monitor points, and stimulus
- host-side scripts and, later, a `symbiosystem.yaml` manifest that describe
  what can be observed or controlled safely

The working project name is `SymbioSystem` because the Subject and its
instrumentation cooperate as one temporary system. The instrumentation may be
external, on-board, or both. The Subject remains the circuit under study; the
Symbionts are the attached supervisor and instrument functions that help an
agent observe, debug, stimulate, and verify it.

## Immediate Scope

The first useful result should be a complete vertical slice:

1. Design a `TMC51x0` Subject/Node PCB.
2. Verify SPI and UART control paths for `TMC5130` and `TMC5160`.
3. Use the `RP2354B` Supervisor path to recover and program the STM32.
4. Use the M2K through `InstrumentPort-40` to observe SPI, UART, PWM, status,
   and selected analog monitor points.
5. Use the captured evidence to develop and verify the `TMC51X0` Arduino
   library.
6. Run a small simulated science-experiment workflow and decide whether
   passive agent monitoring adds enough value to justify expansion.

## Repository Purpose

This repository is the new starting point for decisions, vocabulary, and early
development planning. Older `code-to-copper` and Orb-Weaver repositories remain
useful as history, but active SymbioSystem hardware and software should be able
to stand on their own without live references to those projects.

Keep this repository focused on:

- architecture and glossary
- first-board requirements
- connector/profile definitions
- manifest examples
- future repository plan
- handoff notes for agent sessions

Avoid adding broad frameworks, FPGA work, provenance systems, or distributed
authorization machinery until the first hardware workflow proves which pieces
matter.

## Important Documents

- [AGENTS.md](./AGENTS.md) - instructions for future Codex sessions
- [NEXT_STEPS.md](./NEXT_STEPS.md) - immediate work queue
- [docs/glossary.md](./docs/glossary.md) - stable vocabulary
- [docs/architecture.md](./docs/architecture.md) - current architecture
- [docs/connector-profiles.md](./docs/connector-profiles.md) - `InstrumentPort-40`, `DebugPort-10`, and future `SymbioPort-50`
- [docs/first-use-cases.md](./docs/first-use-cases.md) - first TMC board and first real rig board
- [docs/repository-plan.md](./docs/repository-plan.md) - repo naming and growth plan
- [docs/repository-migration.md](./docs/repository-migration.md) - migration policy for older repos
- [examples/tmc51x0-node.symbiosystem.yaml](./examples/tmc51x0-node.symbiosystem.yaml) - illustrative manifest sketch

## Current Position

Use `InstrumentPort-40` as the first external measurement connector. Treat
`DebugPort-10` as an optional profile for boards that need off-board debug.
For serious development boards, prefer placing the `RP2354B` Supervisor on the
Subject PCB when board area and cost allow it.

`SymbioPort-50` is reserved as a future logical combination of
`InstrumentPort-40` plus `DebugPort-10`. Do not design the first board around
the 50-pin connector unless the board cannot afford an on-board Supervisor.
