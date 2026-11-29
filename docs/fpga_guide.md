# FPGA Guide

[← Back to home](../README.md)

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="./fpga_guide_cn.md">简体中文</a>
</p>

This document describes the `FPGA`'s `JTAG` connection, the `VIVADO` development flow, the design block diagrams and project supporting resources. RTL source code is available at [vuprs-fpga](https://github.com/ShixuanLiu9527/vuprs-fpga.git).

## 1. Connecting to the `FPGA` via `VIVADO`

Use a `TYPE-C` to `USB` cable to connect the board's `TYPE-C FPGA JTAG` port to any `USB` port on the host, and `VIVADO` will recognize the device.  
The board uses the `FT2232` `USB-JTAG` solution, so the `FT2232` `EEPROM` must be configured before use. Please use the tool under [vuprs-fpga/jtag/FIDI_EEPROM_Download_Tool](https://github.com/ShixuanLiu9527/vuprs-fpga/tree/main/jtag/FIDI_EEPROM_Download_Tool) for configuration (see the [jtag README](https://github.com/ShixuanLiu9527/vuprs-fpga/blob/main/jtag/README.md) for usage instructions).

## 2. General `FPGA` Development Flow

The `FPGA` hardware design flow is the same as that of all other vendors and only needs to be carried out in `VIVADO`.

## 3. Design Block Diagrams

### 3.1 `FPGA` System Architecture

<div align="center">
  <img src="images/fpga_structure.png" alt="FPGA system architecture" style="width:1000px; height:auto;" />
</div>

### 3.2 Hardware Beamforming Chain

<div align="center">
  <img src="images/fir_bf.png" alt="Hardware beamformer overview" style="width:1000px; height:auto;" />
  <br/>
  <em>Hardware beamformer overview</em>
</div>

<div align="center">
  <img src="images/predelay.png" alt="Pre-delay Unit" style="width:1000px; height:auto;" />
  <br/>
  <em>Pre-delay Unit</em>
</div>

<div align="center">
  <img src="images/fir.png" alt="FIR Filter Bank" style="width:1000px; height:auto;" />
  <br/>
  <em>FIR Filter Bank</em>
</div>

<div align="center">
  <img src="images/fir-pipeline.png" alt="FIR pipeline" style="width:1000px; height:auto;" />
  <br/>
  <em>FIR pipeline</em>
</div>

### 3.3 `FPGA`-`ARM` Cooperative Beamforming Architecture

<div align="center">
  <img src="images/arm_fpga_structure.png" alt="FPGA-ARM cooperative beamforming architecture" style="width:600px; height:auto;" />
</div>

## 4. `FPGA` Project Supporting Resources

| Resource | Description |
| :--- | :--- |
| [vuprs-fpga/constrs](https://github.com/ShixuanLiu9527/vuprs-fpga/tree/main/constrs) | `VIVADO` constraint files (`timing.xdc`, `vuprs_main.xdc`) |
| [vuprs_ddr3_pinout.ucf](https://github.com/ShixuanLiu9527/vuprs-fpga/blob/main/constrs/vuprs_ddr3_pinout.ucf) | `DDR3` fixed pin assignments |
| [vuprs-fpga/jtag](https://github.com/ShixuanLiu9527/vuprs-fpga/tree/main/jtag) | `FT2232` `EEPROM` configuration tool and `bin` files |

---
shixuanliu2025
