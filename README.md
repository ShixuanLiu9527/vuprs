<p align="center">
  <img src="docs/images/logo_darkgray.svg" alt="VUPRS logo" width="120" height="120" />
</p>

<h1 align="center">VUPRS</h1>

<p align="center"><strong>Vehicle Underbody Positioning and Recognition System</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Linux%20%2F%20ARM64%20%28RK3568%29-lightgrey?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/FPGA-Artix--7%20XC7A100T-lightgrey?style=flat-square" alt="FPGA" />
  <img src="https://img.shields.io/badge/Inference-RKNN%20NPU-lightgrey?style=flat-square" alt="NPU" />
  <img src="https://img.shields.io/badge/Interface-PCIe%202.0%20XDMA-lightgrey?style=flat-square" alt="Interface" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT License" />
</p>

<p align="center"><b>English</b> &nbsp;|&nbsp; <a href="./docs/README_cn.md">简体中文</a></p>

VUPRS is an under-vehicle acoustic fault localization and recognition system. A **16-channel microphone array** picks up the acoustic signal under the vehicle body; an **XC7A100T (Artix-7) FPGA** performs hardware beamforming; an **RK3568 (ARM64)** SoC estimates the spatial covariance, adapts the beamforming weights, runs **RKNN NPU** fault inference and serves clients over a single TCP port.

- **Heterogeneous platform** - RK3568 (ARM64) + XC7A100T (Artix-7) + AD7606 dual ADC (16 bits).
- **Adaptive beamforming** - ARM-side spatial covariance estimation with beamforming weight adaptation.
- **Fault recognition** - feature extraction, RKNN NPU inference.
- **High-speed interconnect** - PCIe 2.0 XDMA between FPGA and ARM.
- **Network service** - a single TCP port for control and binary data.

<div align="center">
  <img src="docs/images/structure.png" alt="VUPRS system architecture" width="800" />
  <br/>
  <em>System Architecture</em>
</div>

- [**FPGA side**](https://github.com/ShixuanLiu9527/vuprs-fpga.git) - multi-channel acquisition and the hardware beamforming chain.
- [**ARM side**](https://github.com/ShixuanLiu9527/vuprs-server.git) - XDMA register and stream access, beamforming adaptation, FIR filtering (FFTW3), fault detection (RKNN NPU) and the TCP service.
- [**Client side**](https://github.com/ShixuanLiu9527/vuprs-client.git) - Qt 6 desktop client for control, BF waveform display, scan heat map, recording and playback.

## Repositories

| Repository | Responsibility | Platform |
| :--- | :--- | :--- |
| this&nbsp;repo | Project home: hardware docs and board manuals | - |
| [vuprs&#8209;server](https://github.com/ShixuanLiu9527/vuprs-server.git) | Board-side server: acquisition control, signal processing, fault recognition and TCP service | RK3568&nbsp;(ARM64) |
| [vuprs&#8209;fpga](https://github.com/ShixuanLiu9527/vuprs-fpga.git) | FPGA RTL: acquisition, pre-delay, beamforming and FIR filter bank | XC7A100T&nbsp;(Artix&#8209;7) |
| [vuprs&#8209;client](https://github.com/ShixuanLiu9527/vuprs-client.git) | Desktop client: control, real-time BF/scan display, recording and playback | Windows&nbsp;(Qt&nbsp;6) |

## Documentation

| Document | Content |
| :--- | :--- |
| [Hardware Manual](./docs/hardware_manual.md) | Board resources, interfaces, ADC pinout and design notes |
| [RK3568 Guide](./docs/rk3568_guide.md) | Firmware flashing, DDR, PCIe, Ethernet and Wi-Fi |
| [FPGA Guide](./docs/fpga_guide.md) | JTAG connection, Vivado workflow and design diagrams |
| [Server Build & Usage](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/build_and_usage.md) | Build, deploy and run the board-side server |
| [Network Protocol](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/protocol_cmd.md) | Control commands, error codes and payload layouts |
| [FPGA Tool Manual](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/ug-fpga-tool.md) | Register and memory debug over XDMA |

## Hardware

- **Heterogeneous high-speed data processing module**  
  - Design files: [Schematic](./docs/VUPRS-Schematic.pdf) · [PCB](./docs/VUPRS-PCB.pdf) · [MIC-Arr](./docs/VUPRS-Mic-Array.pdf)

<div align="center">
  <img src="docs/images/board.png" alt="Heterogeneous high-speed data processing module PCB assembly" width="44%" />
  <img src="docs/images/pcb.png" alt="Heterogeneous high-speed data processing module PCB layout" width="44%" />
</div>
<p align="center">PCB assembly (left) and layout (right)</p>
<p align="center">
  <img src="docs/images/mic_arr.png" alt="Mic arrays" width="44%" />
</p>
<p align="center">Microphone array</p>

- **VUPRS desktop client**
  - See [VUPRS Client Releases](https://github.com/ShixuanLiu9527/vuprs-client/releases) for software.  

<div align="center">
  <img src="docs/images/real_bf.png" alt="VUPRS client BF waveform with region selection" width="44%" />
  <img src="docs/images/real_scan.png" alt="VUPRS client spatial scan heat map" width="44%" />
</div>
<p align="center">BF waveform with region selection (left) and spatial scan heat map (right)</p>

---

_Shixuan Liu 2025_
