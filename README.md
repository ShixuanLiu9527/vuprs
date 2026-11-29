# VUPRS

**Vehicle Underbody Positioning and Recognition System**

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Linux%20%2F%20ARM64%20%28RK3568%29-lightgrey?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/FPGA-Artix--7%20XC7A100T-lightgrey?style=flat-square" alt="FPGA" />
  <img src="https://img.shields.io/badge/Inference-RKNN%20NPU-lightgrey?style=flat-square" alt="NPU" />
  <img src="https://img.shields.io/badge/Interface-PCIe%202.0%20XDMA-lightgrey?style=flat-square" alt="Interface" />
</p>

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="./doc/README_cn.md">简体中文</a>
</p>

VUPRS is an under-vehicle acoustic fault localization and recognition system for high-speed trains. A **16-channel microphone array** picks up the acoustic signal under the vehicle body; an **XC7A100T (Artix-7) FPGA** performs deterministic acquisition, pre-delay, beamforming and FIR filtering; an **RK3568 (ARM64)** SoC estimates the spatial covariance, adapts the beamforming weights, runs **RKNN NPU** fault inference and serves clients over a single TCP port.

- **Heterogeneous platform** - RK3568 (ARM64) + XC7A100T (Artix-7) + AD7606 dual ADC, with 16 analog input channels.
- **Acoustic positioning** - FPGA hardware beamforming and FIR filter bank, plus an FPGA-ARM hybrid beamforming mode.
- **Fault recognition** - feature extraction, RKNN NPU inference and post-processing.
- **High-speed interconnect** - PCIe 2.0 XDMA between FPGA and ARM, measured at 810 / 710 MB/s.
- **Network service** - a single TCP port for JSON control and binary beamforming, scan and inference data.

## System Architecture

<div align="center">
  <img src="doc/images/structure.png" alt="VUPRS system architecture" style="width:800px; height:auto;" />
</div>

- [**FPGA side**](https://github.com/ShixuanLiu9527/vuprs-fpga.git) - multi-channel acquisition and the hardware beamforming chain.
- [**ARM side**](https://github.com/ShixuanLiu9527/vuprs-server.git) - XDMA register and stream access, beamforming adaptation, FIR filtering (FFTW3), fault detection (RKNN NPU) and the TCP service.
- [**Client side**](https://github.com/ShixuanLiu9527/vuprs-client.git) - Qt 6 desktop client for control, BF waveform display, scan heat map, recording and playback.

## Repositories

| Repository | Responsibility | Platform |
| :--- | :--- | :--- |
| this&nbsp;repo | Project home: hardware docs, board manuals, FPGA resources and prebuilt artifacts | - |
| [vuprs&#8209;server](https://github.com/ShixuanLiu9527/vuprs-server.git) | Board-side server: acquisition control, signal processing, fault recognition and TCP service | RK3568&nbsp;(ARM64) |
| [vuprs&#8209;fpga](https://github.com/ShixuanLiu9527/vuprs-fpga.git) | FPGA RTL: acquisition, pre-delay, beamforming and FIR filter bank | XC7A100T&nbsp;(Artix&#8209;7) |
| [vuprs&#8209;client](https://github.com/ShixuanLiu9527/vuprs-client.git) | Desktop client: control, real-time BF/scan display, recording and playback | Windows&nbsp;(Qt&nbsp;6) |

## Documentation

| Document | Content |
| :--- | :--- |
| [Hardware Manual](./doc/hardware_manual.md) | Board resources, interfaces, ADC pinout and design notes (中文) |
| [RK3568 Guide](./doc/rk3568_guide.md) | Firmware flashing, DDR, PCIe, Ethernet and Wi-Fi (中文) |
| [FPGA Guide](./doc/fpga_guide.md) | JTAG connection, Vivado workflow and design diagrams (中文) |
| [Server Build & Usage](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/build_and_usage.md) | Build, deploy and run the board-side server |
| [Network Protocol](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/protocol_cmd.md) | Control commands, error codes and payload layouts |
| [FPGA Tool Manual](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/ug-fpga-tool.md) | Register and memory debug over XDMA |

## Hardware

<div align="center">
  <img src="doc/images/board.png" alt="Heterogeneous high-speed data processing module" style="width:1000px; height:auto;" />
  <br/>
  <em>Heterogeneous high-speed data processing module</em>
</div>

<div align="center">
  <img src="doc/images/real-board.jpg" alt="Assembled VUPRS system" style="width:1000px; height:auto;" />
  <br/>
  <em>Assembled VUPRS system</em>
</div>

Design files: [schematic](./doc/VUPRS-Schematic.pdf) · [PCB](./doc/VUPRS-PCB.pdf) · [microphone array](./doc/VUPRS-Mic-Array.pdf)

---
_Shixuan Liu 2025_
