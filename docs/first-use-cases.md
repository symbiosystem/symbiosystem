# First Use Cases

## Use Case 1: TMC51x0 Driver Validation Board

The first board should validate the hardware and software workflow by focusing
on a specific chip family and firmware driver.

### Purpose

- develop and verify a custom Arduino-style `TMC51X0` driver library
- test `TMC5130` and `TMC5160`
- compare SPI and UART control modes
- exercise multiple chip configurations on one Subject
- use M2K captures to verify protocol timing and behavior
- use Supervisor recovery/debug to speed firmware iteration

### Candidate Hardware

- STM32 Subject MCU
- several `TMC5130` and `TMC5160` placements
- SPI bus with at least two chip selects
- one or more UART connections to TMC devices
- step, direction, enable, fault, and diagnostic signals
- optional PWM/timing marker outputs from firmware
- optional analog monitor points for driver current or supply behavior
- `InstrumentPort-40`
- preferably on-board `RP2354B` Supervisor

### Signals To Consider Routing To InstrumentPort-40

- `SPI_SCK`
- `SPI_MOSI`
- `SPI_MISO`
- `SPI_CS0`
- `SPI_CS1`
- TMC UART TX/RX paths
- STM32 firmware timing marker GPIO
- STEP and DIR signals
- EN signals
- FAULT / DIAG outputs
- one or two analog monitor points if useful
- M2K trigger line from the Subject

### Success Criteria

- firmware can configure and command each TMC variant
- SPI and UART transactions can be captured and decoded
- key timing relationships can be measured
- the Supervisor can recover the STM32 after bad firmware
- the M2K evidence catches at least one real firmware or wiring issue, or
  provides confidence that it can do so

## Use Case 2: First Real Behavioral Rig PCB

After the TMC board proves or disproves the workflow, the next board may be a
real science PCB with sensors and actuators.

### Expected Direction

- place the `RP2354B` Supervisor directly on the PCB
- use `InstrumentPort-40` for M2K monitoring and stimulus
- route selected internal nets, not every possible signal
- focus on verifying that experiment firmware claims match physical behavior

### Likely Signals

- SPI with at least two chip selects
- I2C bus
- two PWM signals
- one or two analog monitor points
- actuator enable or current signatures
- sensor interrupt or data-ready lines
- experiment timing markers
- power-good/fault lines if useful

### Question To Answer

Does passive agent monitoring of intimate PCB-level details add enough value
during simulated or real experiments to justify making SymbioSystem more
general?

