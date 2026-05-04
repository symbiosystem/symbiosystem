# Connector Profiles

These profiles are drafts. Freeze them only after a real board and adapter are
reviewed against the first use case.

## InstrumentPort-40

`InstrumentPort-40` is the first external measurement/stimulus connector. It is
intended for M2K-like instruments, starting with `ADALM2000`.

Design goals:

- all 16 M2K digital lines available to the Subject connector
- 2 trigger lines
- 2 analog input channels
- 2 analog output channels
- optional M2K user supply pins, treated as instrument resources, not primary
  DUT power
- enough hard ground conductors for a short bench cable
- no SWD/JTAG/reset/boot authority in this connector

### Draft Pinout

Signal names are from the instrument/profile perspective. Board manifests may
assign Subject-specific names to the same pins.

| Pin | Signal | Notes |
| --- | --- | --- |
| `1` | `GND` | return |
| `2` | `AIN0_P` | M2K `1+` |
| `3` | `AIN0_N` | M2K `1-` |
| `4` | `GND` | analog return |
| `5` | `AIN1_P` | M2K `2+` |
| `6` | `AIN1_N` | M2K `2-` |
| `7` | `GND` | analog return |
| `8` | `AOUT0` | M2K `W1` |
| `9` | `AOUT1` | M2K `W2` |
| `10` | `GND` | analog/output return |
| `11` | `VP_AUX` | optional M2K positive supply, not primary DUT power |
| `12` | `VN_AUX` | optional M2K negative supply, not primary DUT power |
| `13` | `GND` | return |
| `14` | `TRIG0` | M2K `T0` |
| `15` | `TRIG1` | M2K `T1` |
| `16` | `GND` | return before digital group |
| `17` | `DIG0` | preferred `I2C_SCL` overlay |
| `18` | `DIG1` | preferred `I2C_SDA` overlay |
| `19` | `GND` | digital return |
| `20` | `DIG2` | preferred `SPI_SCK` overlay |
| `21` | `GND` | return near SPI clock |
| `22` | `DIG3` | preferred `SPI_MOSI` overlay |
| `23` | `DIG4` | preferred `SPI_MISO` overlay |
| `24` | `GND` | digital return |
| `25` | `DIG5` | preferred `SPI_CS0` overlay |
| `26` | `DIG6` | preferred `SPI_CS1` overlay |
| `27` | `GND` | digital return |
| `28` | `DIG7` | UART, PWM, status, or GPIO overlay |
| `29` | `DIG8` | UART, PWM, status, or GPIO overlay |
| `30` | `GND` | digital return |
| `31` | `DIG9` | UART, PWM, status, or GPIO overlay |
| `32` | `DIG10` | UART, PWM, status, or GPIO overlay |
| `33` | `GND` | digital return |
| `34` | `DIG11` | status, fault, timing marker, or GPIO overlay |
| `35` | `DIG12` | status, fault, timing marker, or GPIO overlay |
| `36` | `GND` | digital return |
| `37` | `DIG13` | board-specific digital overlay |
| `38` | `DIG14` | board-specific digital overlay |
| `39` | `DIG15` | board-specific digital overlay |
| `40` | `GND` | end return |

### Preferred Digital Overlays

| Signal | Preferred use |
| --- | --- |
| `DIG0` | `I2C_SCL` |
| `DIG1` | `I2C_SDA` |
| `DIG2` | `SPI_SCK` |
| `DIG3` | `SPI_MOSI` |
| `DIG4` | `SPI_MISO` |
| `DIG5` | `SPI_CS0` |
| `DIG6` | `SPI_CS1` |
| `DIG7`, `DIG8` | first UART pair or status/PWM |
| `DIG9`, `DIG10` | second UART pair or status/PWM |
| `DIG11`, `DIG12` | PWM, step/dir, fault, diagnostic, timing markers |
| `DIG13` through `DIG15` | board-specific extras |

## DebugPort-10

`DebugPort-10` is optional. It is for boards that do not place the Supervisor
on the Subject PCB or that need an external recovery/debug attachment.

| Pin | Signal | Notes |
| --- | --- | --- |
| `1` | `GND` | return |
| `2` | `VTREF_SENSE` | target I/O reference sense |
| `3` | `RESET_N` | Subject reset |
| `4` | `BOOT_SEL_OR_TRST_N` | boot strap in SWD mode, optional `TRST_N` in JTAG mode |
| `5` | `SWDIO_TMS` | SWDIO or JTAG TMS |
| `6` | `SWCLK_TCK` | SWCLK or JTAG TCK |
| `7` | `SWO_TDO` | SWO or JTAG TDO |
| `8` | `TDI` | optional JTAG TDI |
| `9` | `UART_TXD` | Subject transmits to Supervisor |
| `10` | `UART_RXD` | Supervisor transmits to Subject |

For STM32 work, `SWD` is the default profile. Full JTAG is possible but
pin-constrained and should not drive rev-0 decisions.

## SymbioPort-50

`SymbioPort-50` is a future combined profile:

- pins `1` through `40`: `InstrumentPort-40`
- pins `41` through `50`: `DebugPort-10`

Use this only when a board cannot afford an on-board Supervisor and also needs a
single-cable external attachment. It is not the default for rev 0.

