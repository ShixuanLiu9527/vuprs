# Hardware Manual

[← Back to home](../README.md)

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="./hardware_manual_cn.md">简体中文</a>
</p>

This document summarizes the hardware resources, communication and debug interfaces, and ADC analog signal input pin definitions of the VUPRS heterogeneous high-speed data processing module.

## 1. Module Hardware Resources

### 1.1 Main Chips

**Main chip models**

| Chip | Model | Description |
| :--- | :--- | :--- |
| Main controller | `RK3568` | Manufactured in `2024`, `C` revision |
| FPGA | `XC7A100T-2FGG484` | —— |
| ADC | `AD760BSTZ` | Maximum sampling frequency `200 kHz` |
| Wireless connectivity | `6223E-UUD` | `RTL8723DU` internally, `2.4GHz` |

**Main memory chip models**:

| Memory | Model | Memory type and capacity |
| :--- | :--- | :--- |
| `RK3568` external `SDRAM` | `K4U6E3S4AA-MGCL` | `LPDDR4X`, `16 GB` |
| `RK3568` external `eMMC` | `KLMBG2JETD-B041` | `eMMC Flash`, `32 GB` |
| `FPGA` external `SDRAM` | `NT5CC128M16IP-DI x2` | `DDR3L`, `512 MB` |
| `FPGA` configuration `Flash` | `W25Q128JVEQ` | `SPI Flash`, `128 MB` |

### 1.2 Communication Interfaces

| Interface type | Host controller | Description |
| :--- | :--- | :--- |
| `USB3.0` | `RK3568` | Two interfaces exposed: `USB3-OTG0` and `USB3-HOST1` |
| `USB2.0` | `RK3568` | Only `USB2-HOST3` is exposed |
| `M.2 NVMe SSD (PCIe 2.0 Lane 1, 2230)` | `RK3568` | Supports `2230` `PCIe` `SSD` modules |
| `Ethernet IEEE 802.3ab` | `RK3568` | Gigabit `RJ45` Ethernet interface |
| `PCIe 3.0 Lane 2` | `RK3568` & `FPGA` | Since the `FPGA` side only supports `PCIe 2.0`, this interface is downgraded to the `PCIe 2.0` standard, with a theoretical maximum bandwidth of `1 GB/s` |

### 1.3 Debug Interfaces

| Interface type | Host controller | Description |
| :--- | :--- | :--- |
| `USB2.0 Debug UART` | `RK3568` | During all boot stages of the `RK3568`, the baud rate of this interface is `115200 Baud` |
| `TYPE-C 3.1 JTAG` | `FPGA` | Used by `VIVADO` to debug the `FPGA` device; uses a `USB`-to-`JTAG` solution |

### 1.4 `ADC` Analog Signal Input Interface

The analog signals of the board are input through the rightmost `PCIe x8` connector; here the `PCIe` connector is used only as a ribbon cable connector.  
This `PCIe x8` connector has `2` columns with `49` pins each. In the hardware design, the `2` pins in each row are shorted together. From top to bottom, these pins correspond to the following connections:

| Pin number | Interface signal name | Current direction | Description |
| :---: | :--- | :---: | :--- |
| `A1`-`B1` | `AGND` | --- | Analog signal ground |
| `A2`-`B2` | `+12V VCCA` | `O` | Analog supply `+12V` |
| `A3`-`B3` | `+12V VCCA` | `O` | Analog supply `+12V` |
| `A4`-`B4` | `AGND` | --- | Analog signal ground |
| `A5`-`B5` | `AGND` | --- | Analog signal ground |
| `A6`-`B6` | `-12V VCCA` | `O` | Analog supply `-12V` |
| `A7`-`B7` | `-12V VCCA` | `O` | Analog supply `-12V` |
| `A8`-`B8` | `AGND` | --- | Analog signal ground |
| `A9`-`B9` | `AGND` | --- | Analog signal ground |
| `A10`-`B10` | `+2V VCCA` | `O` | Analog supply `+2V` |
| `A11`-`B11` | `+2V VCCA` | `O` | Analog supply `+2V` |
| --- | --- | --- | `PCIe` mechanical slot |
| --- | --- | --- | `PCIe` mechanical slot |
| --- | --- | --- | `PCIe` mechanical slot |
| `A12`-`B12` | `AGND` | --- | Analog signal ground |
| `A13`-`B13` | `AGND` | --- | Analog signal ground |
| `A14`-`B14` | `ADC-A channel 8` | `I` | `ADC-A` channel `8` |
| `A15`-`B15` | `AGND` | --- | Analog signal ground |
| `A16`-`B16` | `ADC-A channel 7` | `I` | `ADC-A` channel `7` |
| `A17`-`B17` | `AGND` | --- | Analog signal ground |
| `A18`-`B18` | `ADC-A channel 6` | `I` | `ADC-A` channel `6` |
| `A19`-`B19` | `AGND` | --- | Analog signal ground |
| `A20`-`B20` | `ADC-A channel 5` | `I` | `ADC-A` channel `5` |
| `A21`-`B21` | `AGND` | --- | Analog signal ground |
| `A22`-`B22` | `ADC-A channel 4` | `I` | `ADC-A` channel `4` |
| `A23`-`B23` | `AGND` | --- | Analog signal ground |
| `A24`-`B24` | `ADC-A channel 3` | `I` | `ADC-A` channel `3` |
| `A25`-`B25` | `AGND` | --- | Analog signal ground |
| `A26`-`B26` | `ADC-A channel 2` | `I` | `ADC-A` channel `2` |
| `A27`-`B27` | `AGND` | --- | Analog signal ground |
| `A28`-`B28` | `ADC-A channel 1` | `I` | `ADC-A` channel `1` |
| `A29`-`B29` | `AGND` | --- | Analog signal ground |
| `A30`-`B30` | `AGND` | --- | Analog signal ground |
| `A31`-`B31` | `ADC-B channel 8` | `I` | `ADC-B` channel `8` |
| `A32`-`B32` | `AGND` | --- | Analog signal ground |
| `A33`-`B33` | `ADC-B channel 7` | `I` | `ADC-B` channel `7` |
| `A34`-`B34` | `AGND` | --- | Analog signal ground |
| `A35`-`B35` | `ADC-B channel 6` | `I` | `ADC-B` channel `6` |
| `A36`-`B36` | `AGND` | --- | Analog signal ground |
| `A37`-`B37` | `ADC-B channel 5` | `I` | `ADC-B` channel `5` |
| `A38`-`B38` | `AGND` | --- | Analog signal ground |
| `A39`-`B39` | `ADC-B channel 4` | `I` | `ADC-B` channel `4` |
| `A40`-`B40` | `AGND` | --- | Analog signal ground |
| `A41`-`B41` | `ADC-B channel 3` | `I` | `ADC-B` channel `3` |
| `A42`-`B42` | `AGND` | --- | Analog signal ground |
| `A43`-`B43` | `ADC-B channel 2` | `I` | `ADC-B` channel `2` |
| `A44`-`B44` | `AGND` | --- | Analog signal ground |
| `A45`-`B45` | `ADC-B channel 1` | `I` | `ADC-B` channel `1` |
| `A46`-`B46` | `AGND` | --- | Analog signal ground |
| `A47`-`B47` | `AGND` | --- | Analog signal ground |
| `A48`-`B48` | `DGND` | --- | Digital signal ground, must not be used for the analog system |
| `A49`-`B49` | `Card PRSNT#` | `I` | Microphone array insertion-detect pin, active low |

**Interface notes**

1. `A49`-`B49` is the microphone array insertion-detect pin. When a microphone array signal is plugged into the `PCIe` connector, this pin is pulled low, indicating "inserted", and the white `LED` near the connector on the board lights up.  
2. To implement the insertion-detect function, the microphone array board must short `A48`-`B48` and `A49`-`B49`.  
3. Under no circumstances should the `DGND` of `A48`-`B48` be used for the analog system, as this would destroy the single-point grounding structure of the analog signal; therefore, only `AGND` may be used as ground on the microphone array board.  
4. The `3` power supplies output by this connector have a ripple of about `30mV`, with the dominant ripple frequency ranging from `40 kHz` to `2.5 MHz`. When the `ADC` input signal range is `+/- 10 V`, the quantization voltage per `bit` is `0.3 mV`. It is therefore strongly recommended to filter these `3` power supplies on the microphone array board, using multi-stage `LC` filter networks with `PSRR >= 40 dB` in this frequency range.  

## 2. Hardware Design Documents

- [Schematic - Heterogeneous High-Speed Data Processing Module](./VUPRS-Schematic.pdf)
- [PCB Drawings - Heterogeneous High-Speed Data Processing Module](./VUPRS-PCB.pdf)
- [Schematic - Microphone Array Module](./VUPRS-Mic-Array.pdf)

---
shixuanliu2025
