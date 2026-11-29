# FPGA 使用手册 / FPGA Guide

[← 返回项目主页](./README_cn.md)

<p align="center">
  <a href="./fpga_guide.md">English</a> &nbsp;|&nbsp; <b>简体中文</b>
</p>

本文档说明 `FPGA` 的 `JTAG` 连接, `VIVADO` 开发流程, 设计框图与工程辅助资源. RTL 源码见 [vuprs-fpga](https://github.com/ShixuanLiu9527/vuprs-fpga.git).

## 1. 通过 `VIVADO` 连接 `FPGA`

使用 `TYPE-C` 转 `USB` 线连接板子的 `TYPE-C FPGA JTAG` 口和主机任意 `USB` 口, `VIVADO` 即可识别设备.  
板子使用的是 `FT2232` 的 `USB-JTAG` 方案, 因此在使用前需要配置 `FT2232` 的 `EEPROM`, 请使用 [vuprs-fpga/jtag/FIDI_EEPROM_Download_Tool](https://github.com/ShixuanLiu9527/vuprs-fpga/tree/main/jtag/FIDI_EEPROM_Download_Tool) 下的工具进行配置 (使用说明见 [jtag README](https://github.com/ShixuanLiu9527/vuprs-fpga/blob/main/jtag/README.md)).

## 2. `FPGA` 开发通用流程

`FPGA` 的硬件设计流程和其他所有厂家的相同, 只需在 `VIVADO` 中进行即可.

## 3. 设计框图

### 3.1 `FPGA` 系统架构

<div align="center">
  <img src="images/fpga_structure.png" alt="FPGA 系统架构" style="width:1000px; height:auto;" />
</div>

### 3.2 硬件波束形成链路

<div align="center">
  <img src="images/fir_bf.png" alt="硬件波束形成器总览" style="width:1000px; height:auto;" />
  <br/>
  <em>硬件波束形成器总览</em>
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

### 3.3 `FPGA`-`ARM` 协作波束形成架构

<div align="center">
  <img src="images/arm_fpga_structure.png" alt="FPGA-ARM 协作波束形成架构" style="width:600px; height:auto;" />
</div>

## 4. `FPGA` 工程辅助资源

| 资源 | 说明 |
| :--- | :--- |
| [vuprs-fpga/constrs](https://github.com/ShixuanLiu9527/vuprs-fpga/tree/main/constrs) | `VIVADO` 约束文件 (`timing.xdc`, `vuprs_main.xdc`) |
| [vuprs_ddr3_pinout.ucf](https://github.com/ShixuanLiu9527/vuprs-fpga/blob/main/constrs/vuprs_ddr3_pinout.ucf) | `DDR3` 固定引脚配置 |
| [vuprs-fpga/jtag](https://github.com/ShixuanLiu9527/vuprs-fpga/tree/main/jtag) | `FT2232` `EEPROM` 配置工具与 `bin` 文件 |

---
shixuanliu2025
