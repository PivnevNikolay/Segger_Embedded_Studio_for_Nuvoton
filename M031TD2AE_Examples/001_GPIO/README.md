# General Purpose I/O (GPIO)

Based on the Nuvoton *M031/M032 Series Technical Reference Manual*, Rev. 2.02, September 29, 2020, section 6.5 (GPIO), pp. 372-392.

## Contents

- [Overview](#overview)
- [GPIO Features](#gpio-features)
- [De-bounce Function Setting Table](#de-bounce-function-setting-table)
- [Register Map](#register-map)
- [Mode Control](#mode-control)
- [Digital Input Path Disable Control](#digital-input-path-disable-control)
- [Data Output Value](#data-output-value)
- [Data Output Write Mask](#data-output-write-mask)
- [Pin Value](#pin-value)
- [De-bounce Enable Control Register](#de-bounce-enable-control-register)
- [Interrupt Type Control](#interrupt-type-control)
- [Interrupt Enable Control Register](#interrupt-enable-control-register)
- [Interrupt Source Flag](#interrupt-source-flag)
- [Interrupt De-bounce Control Register](#interrupt-de-bounce-control-register)
- [Pin Data Input/Output Register](#pin-data-inputoutput-register)

## Overview

The M031/M032 series supports up to 111 GPIO pins across ports `PA` through `PH`. Pin availability and alternate peripheral functions depend on the device configuration. Each GPIO pin has its own mode and data control bits.

## GPIO Features

- Each pin can be configured independently as a high-impedance input, push-pull output, open-drain output, or quasi-bidirectional I/O.
- Quasi-bidirectional mode allows a pin to be read and driven without changing its mode. Set the corresponding `DOUT[n]` bit to `1` before reading the pin. The internal pull-up is available in this mode.
- Separate registers hold the input pin state and the output latch value.
- Each pin can be configured as an edge-triggered or level-triggered interrupt source. Enabling the pin interrupt also enables its wake-up function.
- The digital input has a Schmitt trigger. The GPIO digital input path can be disabled for analog use.
- `CIOINI` (`CONFIG0[10]`) selects the GPIO mode after reset. `0` selects quasi-bidirectional mode and `1` selects high-impedance input mode.

The user configuration block begins at `0x0030_0000` and contains three 32-bit words, `CONFIG0`, `CONFIG1`, and `CONFIG2`. It stores boot settings such as flash security, boot selection, brown-out voltage, and the data flash base address. The chip loads these settings at power-on. The block can be updated via ISP, and changes take effect after a reset.

## De-bounce Function Setting Table

*TRM Table 6.5-1, pp. 376-377.*

| System Status | DBEN | DBCLKSRC | Description |
| --- | :---: | :---: | --- |
| Normal Mode / Idle Mode | `0` | `0` | No de-bounce function |
| Normal Mode / Idle Mode | `0` | `1` | No de-bounce function |
| Normal Mode / Idle Mode | `1` | `0` | De-bounce function using HCLK |
| Normal Mode / Idle Mode | `1` | `1` | De-bounce function using LIRC (38.4 kHz) |
| Power Down Mode | `0` | `0` | No de-bounce function |
| Power Down Mode | `0` | `1` | No de-bounce function |
| Power Down Mode | `1` | `0` | No de-bounce function |
| Power Down Mode | `1` | `1` | De-bounce function using LIRC (38.4 kHz) |

## Register Map

*Source: pp. 378-380.*

**GPIO base address** `GPIO_BA = 0x4000_4000`

`R` = read only, `W` = write only, `R/W` = read/write.

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PA_MODE` | `GPIO_BA+0x000` | `R/W` | PA I/O Mode Control | `0xXXXX_XXXX` |
| `PA_DINOFF` | `GPIO_BA+0x004` | `R/W` | PA Digital Input Path Disable Control | `0x0000_0000` |
| `PA_DOUT` | `GPIO_BA+0x008` | `R/W` | PA Data Output Value | `0x0000_FFFF` |
| `PA_DATMSK` | `GPIO_BA+0x00C` | `R/W` | PA Data Output Write Mask | `0x0000_0000` |
| `PA_PIN` | `GPIO_BA+0x010` | `R` | PA Pin Value | `0x0000_XXXX` |
| `PA_DBEN` | `GPIO_BA+0x014` | `R/W` | PA De-bounce Enable Control Register | `0x0000_0000` |
| `PA_INTTYPE` | `GPIO_BA+0x018` | `R/W` | PA Interrupt Trigger Type Control | `0x0000_0000` |
| `PA_INTEN` | `GPIO_BA+0x01C` | `R/W` | PA Interrupt Enable Control Register | `0x0000_0000` |
| `PA_INTSRC` | `GPIO_BA+0x020` | `R/W` | PA Interrupt Source Flag | `0x0000_XXXX` |
| `PB_MODE` | `GPIO_BA+0x040` | `R/W` | PB I/O Mode Control | `0xXXXX_XXXX` |
| `PB_DINOFF` | `GPIO_BA+0x044` | `R/W` | PB Digital Input Path Disable Control | `0x0000_0000` |
| `PB_DOUT` | `GPIO_BA+0x048` | `R/W` | PB Data Output Value | `0x0000_FFFF` |
| `PB_DATMSK` | `GPIO_BA+0x04C` | `R/W` | PB Data Output Write Mask | `0x0000_0000` |
| `PB_PIN` | `GPIO_BA+0x050` | `R` | PB Pin Value | `0x0000_XXXX` |
| `PB_DBEN` | `GPIO_BA+0x054` | `R/W` | PB De-bounce Enable Control Register | `0x0000_0000` |
| `PB_INTTYPE` | `GPIO_BA+0x058` | `R/W` | PB Interrupt Trigger Type Control | `0x0000_0000` |
| `PB_INTEN` | `GPIO_BA+0x05C` | `R/W` | PB Interrupt Enable Control Register | `0x0000_0000` |
| `PB_INTSRC` | `GPIO_BA+0x060` | `R/W` | PB Interrupt Source Flag | `0x0000_XXXX` |
| `PC_MODE` | `GPIO_BA+0x080` | `R/W` | PC I/O Mode Control | `0xXXXX_XXXX` |
| `PC_DINOFF` | `GPIO_BA+0x084` | `R/W` | PC Digital Input Path Disable Control | `0x0000_0000` |
| `PC_DOUT` | `GPIO_BA+0x088` | `R/W` | PC Data Output Value | `0x0000_7FFF` |
| `PC_DATMSK` | `GPIO_BA+0x08C` | `R/W` | PC Data Output Write Mask | `0x0000_0000` |
| `PC_PIN` | `GPIO_BA+0x090` | `R` | PC Pin Value | `0x0000_XXXX` |
| `PC_DBEN` | `GPIO_BA+0x094` | `R/W` | PC De-bounce Enable Control Register | `0x0000_0000` |
| `PC_INTTYPE` | `GPIO_BA+0x098` | `R/W` | PC Interrupt Trigger Type Control | `0x0000_0000` |
| `PC_INTEN` | `GPIO_BA+0x09C` | `R/W` | PC Interrupt Enable Control Register | `0x0000_0000` |
| `PC_INTSRC` | `GPIO_BA+0x0A0` | `R/W` | PC Interrupt Source Flag | `0x0000_XXXX` |
| `PD_MODE` | `GPIO_BA+0x0C0` | `R/W` | PD I/O Mode Control | `0xXXXX_XXXX` |
| `PD_DINOFF` | `GPIO_BA+0x0C4` | `R/W` | PD Digital Input Path Disable Control | `0x0000_0000` |
| `PD_DOUT` | `GPIO_BA+0x0C8` | `R/W` | PD Data Output Value | `0x0000_FFFF` |
| `PD_DATMSK` | `GPIO_BA+0x0CC` | `R/W` | PD Data Output Write Mask | `0x0000_0000` |
| `PD_PIN` | `GPIO_BA+0x0D0` | `R` | PD Pin Value | `0x0000_XXXX` |
| `PD_DBEN` | `GPIO_BA+0x0D4` | `R/W` | PD De-bounce Enable Control Register | `0x0000_0000` |
| `PD_INTTYPE` | `GPIO_BA+0x0D8` | `R/W` | PD Interrupt Trigger Type Control | `0x0000_0000` |
| `PD_INTEN` | `GPIO_BA+0x0DC` | `R/W` | PD Interrupt Enable Control Register | `0x0000_0000` |
| `PD_INTSRC` | `GPIO_BA+0x0E0` | `R/W` | PD Interrupt Source Flag | `0x0000_XXXX` |
| `PE_MODE` | `GPIO_BA+0x100` | `R/W` | PE I/O Mode Control | `0xXXXX_XXXX` |
| `PE_DINOFF` | `GPIO_BA+0x104` | `R/W` | PE Digital Input Path Disable Control | `0x0000_0000` |
| `PE_DOUT` | `GPIO_BA+0x108` | `R/W` | PE Data Output Value | `0x0000_FFFF` |
| `PE_DATMSK` | `GPIO_BA+0x10C` | `R/W` | PE Data Output Write Mask | `0x0000_0000` |
| `PE_PIN` | `GPIO_BA+0x110` | `R` | PE Pin Value | `0x0000_XXXX` |
| `PE_DBEN` | `GPIO_BA+0x114` | `R/W` | PE De-bounce Enable Control Register | `0x0000_0000` |
| `PE_INTTYPE` | `GPIO_BA+0x118` | `R/W` | PE Interrupt Trigger Type Control | `0x0000_0000` |
| `PE_INTEN` | `GPIO_BA+0x11C` | `R/W` | PE Interrupt Enable Control Register | `0x0000_0000` |
| `PE_INTSRC` | `GPIO_BA+0x120` | `R/W` | PE Interrupt Source Flag | `0x0000_XXXX` |
| `PF_MODE` | `GPIO_BA+0x140` | `R/W` | PF I/O Mode Control | `0xXXXX_XXXX` |
| `PF_DINOFF` | `GPIO_BA+0x144` | `R/W` | PF Digital Input Path Disable Control | `0x0000_0000` |
| `PF_DOUT` | `GPIO_BA+0x148` | `R/W` | PF Data Output Value | `0x0000_CFFF` |
| `PF_DATMSK` | `GPIO_BA+0x14C` | `R/W` | PF Data Output Write Mask | `0x0000_0000` |
| `PF_PIN` | `GPIO_BA+0x150` | `R` | PF Pin Value | `0x0000_XXXX` |
| `PF_DBEN` | `GPIO_BA+0x154` | `R/W` | PF De-bounce Enable Control Register | `0x0000_0000` |
| `PF_INTTYPE` | `GPIO_BA+0x158` | `R/W` | PF Interrupt Trigger Type Control | `0x0000_0000` |
| `PF_INTEN` | `GPIO_BA+0x15C` | `R/W` | PF Interrupt Enable Control Register | `0x0000_0000` |
| `PF_INTSRC` | `GPIO_BA+0x160` | `R/W` | PF Interrupt Source Flag | `0x0000_XXXX` |
| `PG_MODE` | `GPIO_BA+0x180` | `R/W` | PG I/O Mode Control | `0xXXXX_XXXX` |
| `PG_DINOFF` | `GPIO_BA+0x184` | `R/W` | PG Digital Input Path Disable Control | `0x0000_0000` |
| `PG_DOUT` | `GPIO_BA+0x188` | `R/W` | PG Data Output Value | `0x0000_FE1C` |
| `PG_DATMSK` | `GPIO_BA+0x18C` | `R/W` | PG Data Output Write Mask | `0x0000_0000` |
| `PG_PIN` | `GPIO_BA+0x190` | `R` | PG Pin Value | `0x0000_XXXX` |
| `PG_DBEN` | `GPIO_BA+0x194` | `R/W` | PG De-bounce Enable Control Register | `0x0000_0000` |
| `PG_INTTYPE` | `GPIO_BA+0x198` | `R/W` | PG Interrupt Trigger Type Control | `0x0000_0000` |
| `PG_INTEN` | `GPIO_BA+0x19C` | `R/W` | PG Interrupt Enable Control Register | `0x0000_0000` |
| `PG_INTSRC` | `GPIO_BA+0x1A0` | `R/W` | PG Interrupt Source Flag | `0x0000_XXXX` |
| `PH_MODE` | `GPIO_BA+0x1C0` | `R/W` | PH I/O Mode Control | `0xXXXX_XXXX` |
| `PH_DINOFF` | `GPIO_BA+0x1C4` | `R/W` | PH Digital Input Path Disable Control | `0x0000_0000` |
| `PH_DOUT` | `GPIO_BA+0x1C8` | `R/W` | PH Data Output Value | `0x0000_0FF0` |
| `PH_DATMSK` | `GPIO_BA+0x1CC` | `R/W` | PH Data Output Write Mask | `0x0000_0000` |
| `PH_PIN` | `GPIO_BA+0x1D0` | `R` | PH Pin Value | `0x0000_XXXX` |
| `PH_DBEN` | `GPIO_BA+0x1D4` | `R/W` | PH De-bounce Enable Control Register | `0x0000_0000` |
| `PH_INTTYPE` | `GPIO_BA+0x1D8` | `R/W` | PH Interrupt Trigger Type Control | `0x0000_0000` |
| `PH_INTEN` | `GPIO_BA+0x1DC` | `R/W` | PH Interrupt Enable Control Register | `0x0000_0000` |
| `PH_INTSRC` | `GPIO_BA+0x1E0` | `R/W` | PH Interrupt Source Flag | `0x0000_XXXX` |
| `GPIO_DBCTL` | `GPIO_BA+0x440` | `R/W` | Interrupt De-bounce Control Register | `0x0000_0020` |
| `PAn_PDIO`<br>`n=0,1..15` | `GPIO_BA+0x800+(0x04 * n)` | `R/W` | GPIO PA.n Pin Data Input/Output Register | `0x0000_000X` |
| `PBn_PDIO`<br>`n=0,1..15` | `GPIO_BA+0x840+(0x04 * n)` | `R/W` | GPIO PB.n Pin Data Input/Output Register | `0x0000_000X` |
| `PCn_PDIO`<br>`n=0,1..14` | `GPIO_BA+0x880+(0x04 * n)` | `R/W` | GPIO PC.n Pin Data Input/Output Register | `0x0000_000X` |
| `PDn_PDIO`<br>`n=0,1..15` | `GPIO_BA+0x8C0+(0x04 * n)` | `R/W` | GPIO PD.n Pin Data Input/Output Register | `0x0000_000X` |
| `PEn_PDIO`<br>`n=0,1..15` | `GPIO_BA+0x900+(0x04 * n)` | `R/W` | GPIO PE.n Pin Data Input/Output Register | `0x0000_000X` |
| `PFn_PDIO`<br>`n=0,1..11,14,15` | `GPIO_BA+0x940+(0x04 * n)` | `R/W` | GPIO PF.n Pin Data Input/Output Register | `0x0000_000X` |
| `PGn_PDIO`<br>`n=2,3,4,9,10..15` | `GPIO_BA+0x980+(0x04 * n)` | `R/W` | GPIO PG.n Pin Data Input/Output Register | `0x0000_000X` |
| `PHn_PDIO`<br>`n=4,5..11` | `GPIO_BA+0x9C0+(0x04 * n)` | `R/W` | GPIO PH.n Pin Data Input/Output Register | `0x0000_000X` |

## Mode Control

Port A-H I/O Mode Control (`Px_MODE`)

*Source: p. 381.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PA_MODE` | `GPIO_BA+0x000` | `R/W` | PA I/O Mode Control | `0xXXXX_XXXX` |
| `PB_MODE` | `GPIO_BA+0x040` | `R/W` | PB I/O Mode Control | `0xXXXX_XXXX` |
| `PC_MODE` | `GPIO_BA+0x080` | `R/W` | PC I/O Mode Control | `0xXXXX_XXXX` |
| `PD_MODE` | `GPIO_BA+0x0C0` | `R/W` | PD I/O Mode Control | `0xXXXX_XXXX` |
| `PE_MODE` | `GPIO_BA+0x100` | `R/W` | PE I/O Mode Control | `0xXXXX_XXXX` |
| `PF_MODE` | `GPIO_BA+0x140` | `R/W` | PF I/O Mode Control | `0xXXXX_XXXX` |
| `PG_MODE` | `GPIO_BA+0x180` | `R/W` | PG I/O Mode Control | `0xXXXX_XXXX` |
| `PH_MODE` | `GPIO_BA+0x1C0` | `R/W` | PH I/O Mode Control | `0xXXXX_XXXX` |

| 31:30 | 29:28 | 27:26 | 25:24 |
| :---: | :---: | :---: | :---: |
| `MODE15` | `MODE14` | `MODE13` | `MODE12` |
| 23:22 | 21:20 | 19:18 | 17:16 |
| `MODE11` | `MODE10` | `MODE9` | `MODE8` |
| 15:14 | 13:12 | 11:10 | 9:8 |
| `MODE7` | `MODE6` | `MODE5` | `MODE4` |
| 7:6 | 5:4 | 3:2 | 1:0 |
| `MODE3` | `MODE2` | `MODE1` | `MODE0` |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[2n+1:2n]` | `MODEn` | **Port A-H I/O Pin[n] Mode Control** |
| `n=0,1..15` |  | Determine each I/O mode of Px.n pins. |
|  |  | 00 = Px.n is in Input mode. |
|  |  | 01 = Px.n is in Push-pull Output mode. |
|  |  | 10 = Px.n is in Open-drain Output mode. |
|  |  | 11 = Px.n is in Quasi-bidirectional mode. |
|  |  | Note 1: The initial value of this field is defined by CIOINI (CONFIG0 [10]). |
|  |  | If CIOINI is set to 0, the default value is 0xFFFF_FFFF and all pins will be quasi-bidirectional mode after chip powered on. |
|  |  | If CIOINI is set to 1, the default value is 0x0000_0000 and all pins will be input mode after chip powered on. |
|  |  | Note 2: |
|  |  | The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |

## Digital Input Path Disable Control

Port A-H Digital Input Path Disable Control (`Px_DINOFF`)

*Source: p. 382.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PA_DINOFF` | `GPIO_BA+0x004` | `R/W` | PA Digital Input Path Disable Control | `0x0000_0000` |
| `PB_DINOFF` | `GPIO_BA+0x044` | `R/W` | PB Digital Input Path Disable Control | `0x0000_0000` |
| `PC_DINOFF` | `GPIO_BA+0x084` | `R/W` | PC Digital Input Path Disable Control | `0x0000_0000` |
| `PD_DINOFF` | `GPIO_BA+0x0C4` | `R/W` | PD Digital Input Path Disable Control | `0x0000_0000` |
| `PE_DINOFF` | `GPIO_BA+0x104` | `R/W` | PE Digital Input Path Disable Control | `0x0000_0000` |
| `PF_DINOFF` | `GPIO_BA+0x144` | `R/W` | PF Digital Input Path Disable Control | `0x0000_0000` |
| `PG_DINOFF` | `GPIO_BA+0x184` | `R/W` | PG Digital Input Path Disable Control | `0x0000_0000` |
| `PH_DINOFF` | `GPIO_BA+0x1C4` | `R/W` | PH Digital Input Path Disable Control | `0x0000_0000` |

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `DINOFF` | `DINOFF` | `DINOFF` | `DINOFF` | `DINOFF` | `DINOFF` | `DINOFF` | `DINOFF` |
| 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
| `DINOFF` | `DINOFF` | `DINOFF` | `DINOFF` | `DINOFF` | `DINOFF` | `DINOFF` | `DINOFF` |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[n+16]` | `DINOFF[n]` | **Port A-H Pin[n] Digital Input Path Disable Bit** |
| `n=0,1..15` |  | Each of these bits is used to control if the digital input path of corresponding Px.n pin is disabled. If input is analog signal, users can disable Px.n digital input path to avoid input current leakage. |
|  |  | 0 = Px.n digital input path Enabled. |
|  |  | 1 = Px.n digital input path Disabled (digital input tied to low). |
|  |  | Note: |
|  |  | The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |
| `[15:0]` | Reserved | Reserved. |

## Data Output Value

Port A-H Data Output Value (`Px_DOUT`)

*Source: p. 383.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PA_DOUT` | `GPIO_BA+0x008` | `R/W` | PA Data Output Value | `0x0000_FFFF` |
| `PB_DOUT` | `GPIO_BA+0x048` | `R/W` | PB Data Output Value | `0x0000_FFFF` |
| `PC_DOUT` | `GPIO_BA+0x088` | `R/W` | PC Data Output Value | `0x0000_7FFF` |
| `PD_DOUT` | `GPIO_BA+0x0C8` | `R/W` | PD Data Output Value | `0x0000_FFFF` |
| `PE_DOUT` | `GPIO_BA+0x108` | `R/W` | PE Data Output Value | `0x0000_FFFF` |
| `PF_DOUT` | `GPIO_BA+0x148` | `R/W` | PF Data Output Value | `0x0000_CFFF` |
| `PG_DOUT` | `GPIO_BA+0x188` | `R/W` | PG Data Output Value | `0x0000_FE1C` |
| `PH_DOUT` | `GPIO_BA+0x1C8` | `R/W` | PH Data Output Value | `0x0000_0FF0` |

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| `DOUT` | `DOUT` | `DOUT` | `DOUT` | `DOUT` | `DOUT` | `DOUT` | `DOUT` |
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| `DOUT` | `DOUT` | `DOUT` | `DOUT` | `DOUT` | `DOUT` | `DOUT` | `DOUT` |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[31:16]` | Reserved | Reserved. |
| `[n]` | `DOUT[n]` | **Port A-H Pin[n] Output Value** |
| `n=0,1..15` |  | Each of these bits controls the status of a Px.n pin when the Px.n is configured as Push-pull output, Open-drain output or Quasi-bidirectional mode. |
|  |  | 0 = Px.n will drive Low if the Px.n pin is configured as Push-pull output, Open-drain output or Quasi-bidirectional mode. |
|  |  | 1 = Px.n will drive High if the Px.n pin is configured as Push-pull output or Quasi-bidirectional mode. |
|  |  | Note: |
|  |  | The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |

## Data Output Write Mask

Port A-H Data Output Write Mask (`Px_DATMSK`)

*Source: p. 384.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PA_DATMSK` | `GPIO_BA+0x00C` | `R/W` | PA Data Output Write Mask | `0x0000_0000` |
| `PB_DATMSK` | `GPIO_BA+0x04C` | `R/W` | PB Data Output Write Mask | `0x0000_0000` |
| `PC_DATMSK` | `GPIO_BA+0x08C` | `R/W` | PC Data Output Write Mask | `0x0000_0000` |
| `PD_DATMSK` | `GPIO_BA+0x0CC` | `R/W` | PD Data Output Write Mask | `0x0000_0000` |
| `PE_DATMSK` | `GPIO_BA+0x10C` | `R/W` | PE Data Output Write Mask | `0x0000_0000` |
| `PF_DATMSK` | `GPIO_BA+0x14C` | `R/W` | PF Data Output Write Mask | `0x0000_0000` |
| `PG_DATMSK` | `GPIO_BA+0x18C` | `R/W` | PG Data Output Write Mask | `0x0000_0000` |
| `PH_DATMSK` | `GPIO_BA+0x1CC` | `R/W` | PH Data Output Write Mask | `0x0000_0000` |

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| `DATMSK` | `DATMSK` | `DATMSK` | `DATMSK` | `DATMSK` | `DATMSK` | `DATMSK` | `DATMSK` |
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| `DATMSK` | `DATMSK` | `DATMSK` | `DATMSK` | `DATMSK` | `DATMSK` | `DATMSK` | `DATMSK` |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[31:8]` | Reserved | Reserved. |
| `[n]` | `DATMSK[n]` | **Port A-H Pin[n] Data Output Write Mask** |
| `n=0,1..15` |  | These bits are used to protect the corresponding DOUT (Px_DOUT[n]) bit. When the DATMSK (Px_DATMSK[n]) bit is set to 1, the corresponding DOUT (Px_DOUT[n]) bit is protected. If the write signal is masked, writing data to the protect bit is ignored. |
|  |  | 0 = Corresponding DOUT (Px_DOUT[n]) bit can be updated. |
|  |  | 1 = Corresponding DOUT (Px_DOUT[n]) bit protected. |
|  |  | Note 1: This function only protects the corresponding DOUT (Px_DOUT[n]) bit, and will not protect the corresponding PDIO (Pxn_PDIO[0]) bit. |
|  |  | Note 2: |
|  |  | The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |

> The bit map marks `[31:16]` as Reserved. The field table lists `[31:8]` as Reserved and defines `DATMSK[n]` for `n=0,1..15`, which overlaps bits `[15:8]`. Both are transcribed as printed on p. 384.

## Pin Value

Port A-H Pin Value (`Px_PIN`)

*Source: p. 385.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PA_PIN` | `GPIO_BA+0x010` | `R` | PA Pin Value | `0x0000_XXXX` |
| `PB_PIN` | `GPIO_BA+0x050` | `R` | PB Pin Value | `0x0000_XXXX` |
| `PC_PIN` | `GPIO_BA+0x090` | `R` | PC Pin Value | `0x0000_XXXX` |
| `PD_PIN` | `GPIO_BA+0x0D0` | `R` | PD Pin Value | `0x0000_XXXX` |
| `PE_PIN` | `GPIO_BA+0x110` | `R` | PE Pin Value | `0x0000_XXXX` |
| `PF_PIN` | `GPIO_BA+0x150` | `R` | PF Pin Value | `0x0000_XXXX` |
| `PG_PIN` | `GPIO_BA+0x190` | `R` | PG Pin Value | `0x0000_XXXX` |
| `PH_PIN` | `GPIO_BA+0x1D0` | `R` | PH Pin Value | `0x0000_XXXX` |

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| `PIN` | `PIN` | `PIN` | `PIN` | `PIN` | `PIN` | `PIN` | `PIN` |
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| `PIN` | `PIN` | `PIN` | `PIN` | `PIN` | `PIN` | `PIN` | `PIN` |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[31:16]` | Reserved | Reserved. |
| `[n]` | `PIN[n]` | **Port A-H Pin[n] Pin Value** |
| `n=0,1..15` |  | Each bit of the register reflects the actual status of the respective Px.n pin. If the bit is 1, it indicates the corresponding pin status is high; else the pin status is low. |
|  |  | Note: |
|  |  | The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |

## De-bounce Enable Control Register

Port A-H De-bounce Enable Control Register (`Px_DBEN`)

*Source: p. 386.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PA_DBEN` | `GPIO_BA+0x014` | `R/W` | PA De-bounce Enable Control Register | `0x0000_0000` |
| `PB_DBEN` | `GPIO_BA+0x054` | `R/W` | PB De-bounce Enable Control Register | `0x0000_0000` |
| `PC_DBEN` | `GPIO_BA+0x094` | `R/W` | PC De-bounce Enable Control Register | `0x0000_0000` |
| `PD_DBEN` | `GPIO_BA+0x0D4` | `R/W` | PD De-bounce Enable Control Register | `0x0000_0000` |
| `PE_DBEN` | `GPIO_BA+0x114` | `R/W` | PE De-bounce Enable Control Register | `0x0000_0000` |
| `PF_DBEN` | `GPIO_BA+0x154` | `R/W` | PF De-bounce Enable Control Register | `0x0000_0000` |
| `PG_DBEN` | `GPIO_BA+0x194` | `R/W` | PG De-bounce Enable Control Register | `0x0000_0000` |
| `PH_DBEN` | `GPIO_BA+0x1D4` | `R/W` | PH De-bounce Enable Control Register | `0x0000_0000` |

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| `DBEN` | `DBEN` | `DBEN` | `DBEN` | `DBEN` | `DBEN` | `DBEN` | `DBEN` |
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| `DBEN` | `DBEN` | `DBEN` | `DBEN` | `DBEN` | `DBEN` | `DBEN` | `DBEN` |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[31:16]` | Reserved | Reserved. |
| `[n]` | `DBEN[n]` | **Port A-H Pin[n] Input Signal De-bounce Enable Bit** |
| `n=0,1..15` |  | The DBEN[n] bit is used to enable the de-bounce function for each corresponding bit. If the input signal pulse width cannot be sampled by continuous two de-bounce sample cycle, the input signal transition is seen as the signal bounce and will not trigger the interrupt. The de-bounce clock source is controlled by DBCLKSRC (GPIO_DBCTL [4]), one de-bounce sample cycle period is controlled by DBCLKSEL (GPIO_DBCTL [3:0]). |
|  |  | 0 = Px.n de-bounce function Disabled. |
|  |  | 1 = Px.n de-bounce function Enabled. |
|  |  | The de-bounce function is valid only for edge triggered interrupt. If the interrupt mode is level triggered, the de-bounce enable bit is ignored. |
|  |  | Note: |
|  |  | The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |

## Interrupt Type Control

Port A-H Interrupt Type Control (`Px_INTTYPE`)

*Source: p. 387.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PA_INTTYPE` | `GPIO_BA+0x018` | `R/W` | PA Interrupt Trigger Type Control | `0x0000_0000` |
| `PB_INTTYPE` | `GPIO_BA+0x058` | `R/W` | PB Interrupt Trigger Type Control | `0x0000_0000` |
| `PC_INTTYPE` | `GPIO_BA+0x098` | `R/W` | PC Interrupt Trigger Type Control | `0x0000_0000` |
| `PD_INTTYPE` | `GPIO_BA+0x0D8` | `R/W` | PD Interrupt Trigger Type Control | `0x0000_0000` |
| `PE_INTTYPE` | `GPIO_BA+0x118` | `R/W` | PE Interrupt Trigger Type Control | `0x0000_0000` |
| `PF_INTTYPE` | `GPIO_BA+0x158` | `R/W` | PF Interrupt Trigger Type Control | `0x0000_0000` |
| `PG_INTTYPE` | `GPIO_BA+0x198` | `R/W` | PG Interrupt Trigger Type Control | `0x0000_0000` |
| `PH_INTTYPE` | `GPIO_BA+0x1D8` | `R/W` | PH Interrupt Trigger Type Control | `0x0000_0000` |

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| `TYPE` | `TYPE` | `TYPE` | `TYPE` | `TYPE` | `TYPE` | `TYPE` | `TYPE` |
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| `TYPE` | `TYPE` | `TYPE` | `TYPE` | `TYPE` | `TYPE` | `TYPE` | `TYPE` |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[31:16]` | Reserved | Reserved. |
| `[n]` | `TYPE[n]` | **Port A-H Pin[n] Edge or Level Detection Interrupt Trigger Type Control** |
| `n=0,1..15` |  | TYPE (Px_INTTYPE[n]) bit is used to control the triggered interrupt is by level trigger or by edge trigger. If the interrupt is by edge trigger, the trigger source can be controlled by de-bounce. If the interrupt is by level trigger, the input source is sampled by one HCLK clock and generates the interrupt. |
|  |  | 0 = Edge trigger interrupt. |
|  |  | 1 = Level trigger interrupt. |
|  |  | If the pin is set as the level trigger interrupt, only one level can be set on the registers RHIEN (Px_INTEN[n+16])/FLIEN (Px_INTEN[n]). If both levels to trigger interrupt are set, the setting is ignored and no interrupt will occur. |
|  |  | The de-bounce function is valid only for edge triggered interrupt. If the interrupt mode is level triggered, the de-bounce enable bit is ignored. |
|  |  | Note: |
|  |  | The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |

## Interrupt Enable Control Register

Port A-H Interrupt Enable Control Register (`Px_INTEN`)

*Source: pp. 388-389.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PA_INTEN` | `GPIO_BA+0x01C` | `R/W` | PA Interrupt Enable Control Register | `0x0000_0000` |
| `PB_INTEN` | `GPIO_BA+0x05C` | `R/W` | PB Interrupt Enable Control Register | `0x0000_0000` |
| `PC_INTEN` | `GPIO_BA+0x09C` | `R/W` | PC Interrupt Enable Control Register | `0x0000_0000` |
| `PD_INTEN` | `GPIO_BA+0x0DC` | `R/W` | PD Interrupt Enable Control Register | `0x0000_0000` |
| `PE_INTEN` | `GPIO_BA+0x11C` | `R/W` | PE Interrupt Enable Control Register | `0x0000_0000` |
| `PF_INTEN` | `GPIO_BA+0x15C` | `R/W` | PF Interrupt Enable Control Register | `0x0000_0000` |
| `PG_INTEN` | `GPIO_BA+0x19C` | `R/W` | PG Interrupt Enable Control Register | `0x0000_0000` |
| `PH_INTEN` | `GPIO_BA+0x1DC` | `R/W` | PH Interrupt Enable Control Register | `0x0000_0000` |

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `RHIEN` | `RHIEN` | `RHIEN` | `RHIEN` | `RHIEN` | `RHIEN` | `RHIEN` | `RHIEN` |
| 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
| `RHIEN` | `RHIEN` | `RHIEN` | `RHIEN` | `RHIEN` | `RHIEN` | `RHIEN` | `RHIEN` |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| `FLIEN` | `FLIEN` | `FLIEN` | `FLIEN` | `FLIEN` | `FLIEN` | `FLIEN` | `FLIEN` |
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| `FLIEN` | `FLIEN` | `FLIEN` | `FLIEN` | `FLIEN` | `FLIEN` | `FLIEN` | `FLIEN` |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[n+16]` | `RHIEN[n]` | **Port A-H Pin[n] Rising Edge or High Level Interrupt Trigger Type Enable Bit** |
| `n=0,1..15` |  | The RHIEN (Px_INTEN[n+16]) bit is used to enable the interrupt for each of the corresponding input Px.n pin. Set bit to 1 also enable the pin wake-up function. |
|  |  | When setting the RHIEN (Px_INTEN[n+16]) bit to 1 : |
|  |  | If the interrupt is level trigger (TYPE (Px_INTTYPE[n]) bit is set to 1), the input Px.n pin will generate the interrupt while this pin state is at high level. |
|  |  | If the interrupt is edge trigger (TYPE (Px_INTTYPE[n]) bit is set to 0), the input Px.n pin will generate the interrupt while this pin state changed from low to high. |
|  |  | 0 = Px.n level high or low to high interrupt Disabled. |
|  |  | 1 = Px.n level high or low to high interrupt Enabled. |
|  |  | Note: |
|  |  | The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |
| `[n]` | `FLIEN[n]` | **Port A-H Pin[n] Falling Edge or Low Level Interrupt Trigger Type Enable Bit** |
| `n=0,1..15` |  | The FLIEN (Px_INTEN[n]) bit is used to enable the interrupt for each of the corresponding input Px.n pin. Set bit to 1 also enable the pin wake-up function. |
|  |  | When setting the FLIEN (Px_INTEN[n]) bit to 1 : |
|  |  | If the interrupt is level trigger (TYPE (Px_INTTYPE[n]) bit is set to 1), the input Px.n pin will generate the interrupt while this pin state is at low level. |
|  |  | If the interrupt is edge trigger(TYPE (Px_INTTYPE[n]) bit is set to 0), the input Px.n pin will generate the interrupt while this pin state changed from high to low. |
|  |  | 0 = Px.n level low or high to low interrupt Disabled. |
|  |  | 1 = Px.n level low or high to low interrupt Enabled. |
|  |  | Note: |
|  |  | The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |

## Interrupt Source Flag

Port A-H Interrupt Source Flag (`Px_INTSRC`)

*Source: p. 390.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PA_INTSRC` | `GPIO_BA+0x020` | `R/W` | PA Interrupt Source Flag | `0x0000_XXXX` |
| `PB_INTSRC` | `GPIO_BA+0x060` | `R/W` | PB Interrupt Source Flag | `0x0000_XXXX` |
| `PC_INTSRC` | `GPIO_BA+0x0A0` | `R/W` | PC Interrupt Source Flag | `0x0000_XXXX` |
| `PD_INTSRC` | `GPIO_BA+0x0E0` | `R/W` | PD Interrupt Source Flag | `0x0000_XXXX` |
| `PE_INTSRC` | `GPIO_BA+0x120` | `R/W` | PE Interrupt Source Flag | `0x0000_XXXX` |
| `PF_INTSRC` | `GPIO_BA+0x160` | `R/W` | PF Interrupt Source Flag | `0x0000_XXXX` |
| `PG_INTSRC` | `GPIO_BA+0x1A0` | `R/W` | PG Interrupt Source Flag | `0x0000_XXXX` |
| `PH_INTSRC` | `GPIO_BA+0x1E0` | `R/W` | PH Interrupt Source Flag | `0x0000_XXXX` |

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| `INTSRC` | `INTSRC` | `INTSRC` | `INTSRC` | `INTSRC` | `INTSRC` | `INTSRC` | `INTSRC` |
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| `INTSRC` | `INTSRC` | `INTSRC` | `INTSRC` | `INTSRC` | `INTSRC` | `INTSRC` | `INTSRC` |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[31:16]` | Reserved | Reserved. |
| `[n]` | `INTSRC[n]` | **Port A-H Pin[n] Interrupt Source Flag** |
| `n=0,1..15` |  | Write Operation : |
|  |  | 0 = No action. |
|  |  | 1 = Clear the corresponding pending interrupt. |
|  |  | Read Operation : |
|  |  | 0 = No interrupt at Px.n. |
|  |  | 1 = Px.n generates an interrupt. |
|  |  | Note: |
|  |  | The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |

## Interrupt De-bounce Control Register

Interrupt De-bounce Control Register (`GPIO_DBCTL`)

*Source: p. 391.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `GPIO_DBCTL` | `GPIO_BA+0x440` | `R/W` | Interrupt De-bounce Control Register | `0x0000_0020` |

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Reserved | Reserved | `ICLKON` | `DBCLKSRC` | `DBCLKSEL` | `DBCLKSEL` | `DBCLKSEL` | `DBCLKSEL` |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[31:6]` | Reserved | Reserved. |
| `[5]` | `ICLKON` | **Interrupt Clock on Mode** |
|  |  | 0 = Edge detection circuit is active only if I/O pin corresponding RHIEN (Px_INTEN[n+16])/FLIEN (Px_INTEN[n]) bit is set to 1. |
|  |  | 1 = All I/O pins edge detection circuit is always active after reset. |
|  |  | Note: It is recommended to disable this bit to save system power if no special application concern. |
| `[4]` | `DBCLKSRC` | **De-bounce Counter Clock Source Selection** |
|  |  | 0 = De-bounce counter clock source is the HCLK. |
|  |  | 1 = De-bounce counter clock source is the 38.4 kHz internal low speed RC oscillator (LIRC). |
| `[3:0]` | `DBCLKSEL` | **De-bounce Sampling Cycle Selection** |
|  |  | 0000 = Sample interrupt input once per 1 clocks. |
|  |  | 0001 = Sample interrupt input once per 2 clocks. |
|  |  | 0010 = Sample interrupt input once per 4 clocks. |
|  |  | 0011 = Sample interrupt input once per 8 clocks. |
|  |  | 0100 = Sample interrupt input once per 16 clocks. |
|  |  | 0101 = Sample interrupt input once per 32 clocks. |
|  |  | 0110 = Sample interrupt input once per 64 clocks. |
|  |  | 0111 = Sample interrupt input once per 128 clocks. |
|  |  | 1000 = Sample interrupt input once per 256 clocks. |
|  |  | 1001 = Sample interrupt input once per 2\*256 clocks. |
|  |  | 1010 = Sample interrupt input once per 4\*256 clocks. |
|  |  | 1011 = Sample interrupt input once per 8\*256 clocks. |
|  |  | 1100 = Sample interrupt input once per 16\*256 clocks. |
|  |  | 1101 = Sample interrupt input once per 32\*256 clocks. |
|  |  | 1110 = Sample interrupt input once per 64\*256 clocks. |
|  |  | 1111 = Sample interrupt input once per 128\*256 clocks. |

## Pin Data Input/Output Register

GPIO Px.n Pin Data Input/Output Register (`Pxn_PDIO`)

*Source: p. 392.*

| Register | Offset | R/W | Description | Reset Value |
| --- | --- | :---: | --- | --- |
| `PAn_PDIO`<br>`n=0,1..15` | `GPIO_BA+0x800+(0x04 * n)` | `R/W` | GPIO PA.n Pin Data Input/Output Register | `0x0000_000X` |
| `PBn_PDIO`<br>`n=0,1..15` | `GPIO_BA+0x840+(0x04 * n)` | `R/W` | GPIO PB.n Pin Data Input/Output Register | `0x0000_000X` |
| `PCn_PDIO`<br>`n=0,1..14` | `GPIO_BA+0x880+(0x04 * n)` | `R/W` | GPIO PC.n Pin Data Input/Output Register | `0x0000_000X` |
| `PDn_PDIO`<br>`n=0,1..15` | `GPIO_BA+0x8C0+(0x04 * n)` | `R/W` | GPIO PD.n Pin Data Input/Output Register | `0x0000_000X` |
| `PEn_PDIO`<br>`n=0,1..15` | `GPIO_BA+0x900+(0x04 * n)` | `R/W` | GPIO PE.n Pin Data Input/Output Register | `0x0000_000X` |
| `PFn_PDIO`<br>`n=0,1..11,14,15` | `GPIO_BA+0x940+(0x04 * n)` | `R/W` | GPIO PF.n Pin Data Input/Output Register | `0x0000_000X` |
| `PGn_PDIO`<br>`n=2,3,4,9..15` | `GPIO_BA+0x980+(0x04 * n)` | `R/W` | GPIO PG.n Pin Data Input/Output Register | `0x0000_000X` |
| `PHn_PDIO`<br>`n=4,5..11` | `GPIO_BA+0x9C0+(0x04 * n)` | `R/W` | GPIO PH.n Pin Data Input/Output Register | `0x0000_000X` |

| 31 | 30 | 29 | 28 | 27 | 26 | 25 | 24 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 23 | 22 | 21 | 20 | 19 | 18 | 17 | 16 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 15 | 14 | 13 | 12 | 11 | 10 | 9 | 8 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved |
| 7 | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
| Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | Reserved | `PDIO` |

| Bits | Field | Descriptions |
| :---: | :---: | --- |
| `[31:1]` | Reserved | Reserved. |
| `[0]` | `PDIO` | **GPIO Px.n Pin Data Input/Output** |
|  |  | Writing this bit can control one GPIO pin output value. |
|  |  | 0 = Corresponding GPIO pin set to low. |
|  |  | 1 = Corresponding GPIO pin set to high. Read this register to get GPIO pin status. For example, writing PA0_PDIO will reflect the written value to bit DOUT (Px_DOUT[0]), reading PA0_PDIO will return the value of PIN (PA_PIN[0]). |
|  |  | Note 1: The writing operation will not be affected by register DATMSK (Px_DATMSK[n]). |
|  |  | Note 2: The `PC.15/PF.12~13/PG.0~1,5~8/PH.0~3,12~15` pin is ignored. |
