# Next Steps

## Immediate Documentation

1. Confirm the project vocabulary in `docs/glossary.md`.
2. Review the draft `InstrumentPort-40` pinout in
   `docs/connector-profiles.md`.
3. Decide whether the first `TMC51x0` board is definitely a `SymbioNode`
   with an on-board `RP2354B` Supervisor.
4. Fork or create `symbiosystem-kicad-libs` before starting any SymbioSystem
   PCB work, and remove active Orb-Weaver naming from library tables, package
   names, environment variables, and generated project templates.
5. Convert the first-use-case notes into a board requirements document for the
   first KiCad project.

## First Hardware Decisions

Open decisions for the first `TMC51x0` board:

- exact STM32 family and package
- whether `RP2354B` is on-board on rev 0
- number of `TMC5130` and `TMC5160` placements
- exact SPI and UART variants to exercise
- motor/load simulation strategy
- which TMC status, fault, step, direction, enable, clock, and diagnostic nets
  route to `InstrumentPort-40`
- analog monitor points, if any
- M2K adapter connector family and cable orientation

## First Repositories To Create Later

Do not create these until the requirements stabilize:

- `symbiosystem-bridge-m2k40`
- `symbiosystem-tmc51x0-node`
- `symbiosystemctl`

## Success Criteria For Rev 0

The first vertical slice succeeds if:

- STM32 firmware can talk to each TMC variant through intended SPI/UART modes
- `RP2354B` can recover, reset, and program the STM32 when present
- M2K can capture the relevant SPI, UART, PWM, and status timing
- captured traces help verify or debug the `TMC51X0` Arduino driver
- a short simulated experiment produces enough useful evidence to judge whether
  agent monitoring is worth expanding
