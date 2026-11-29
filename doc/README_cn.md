# VUPRS

**Vehicle Underbody Positioning and Recognition System**

高速列车车下声学波束形成故障定位与识别系统

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Linux%20%2F%20ARM64%20%28RK3568%29-lightgrey?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/FPGA-Artix--7%20XC7A100T-lightgrey?style=flat-square" alt="FPGA" />
  <img src="https://img.shields.io/badge/Inference-RKNN%20NPU-lightgrey?style=flat-square" alt="NPU" />
  <img src="https://img.shields.io/badge/Interface-PCIe%202.0%20XDMA-lightgrey?style=flat-square" alt="Interface" />
</p>

<p align="center">
  <a href="../README.md">English</a> &nbsp;|&nbsp; <b>简体中文</b>
</p>

VUPRS 是面向高速列车的车下声学波束形成故障定位与识别系统. 16 路麦克风阵列拾取车下声学信号; **XC7A100T (Artix-7) FPGA** 负责确定性的采集, 预延迟, 波束形成与 FIR 滤波; **RK3568 (ARM64)** 负责空间协方差估计与权重自适应, 运行 **RKNN NPU** 故障推理, 并通过单端口 TCP 服务对外提供数据.

- **异构平台** - RK3568 (ARM64) + XC7A100T (Artix-7) + AD7606 双通道 ADC, 支持 16 路模拟输入.
- **声学定位** - FPGA 硬件波束形成与 FIR 滤波器组, 支持 FPGA-ARM 混合波束形成架构.
- **故障识别** - 特征提取, RKNN NPU 推理与后处理.
- **高速互联** - FPGA 与 ARM 之间采用 PCIe 2.0 XDMA, 实测读写带宽 810 / 710 MB/s.
- **网络服务** - 单端口 TCP, 提供 JSON 控制命令与波束形成, 扫描, 推理二进制数据.

## 系统架构

<div align="center">
  <img src="images/structure.png" alt="VUPRS 系统架构" style="width:1000px; height:auto;" />
</div>

- **FPGA 侧** ([vuprs-fpga](https://github.com/ShixuanLiu9527/vuprs-fpga.git)) - 负责多通道数据采集与硬件波束形成链路.
- **ARM 侧** ([vuprs-server](https://github.com/ShixuanLiu9527/vuprs-server.git)) - 通过 XDMA 与 FPGA 高速交互, 完成波束形成, FIR 滤波 (FFTW3), 故障检测 (RKNN NPU), 并通过 TCP 服务器对外提供命令与数据服务.
- **客户端** ([vuprs-client](https://github.com/ShixuanLiu9527/vuprs-client.git)) - Qt 6 桌面客户端, 支持控制, BF 波形实时显示, 扫描热力图与录制回放.

## 代码仓库

| 仓库 | 职责 | 运行平台 |
| :--- | :--- | :--- |
| [vuprs&#8209;support](https://github.com/ShixuanLiu9527/vuprs-support.git) | 项目主页: 硬件设计文档, 板卡使用手册, FPGA 工程辅助资源与预编译产物 | —— |
| [vuprs&#8209;server](https://github.com/ShixuanLiu9527/vuprs-server.git) | 板端服务器: 采集控制, 信号处理, 故障识别与 TCP 服务 | `RK3568`&nbsp;(`ARM64`) |
| [vuprs&#8209;fpga](https://github.com/ShixuanLiu9527/vuprs-fpga.git) | FPGA 工程与逻辑设计: 采集, 预延迟, 波束形成与 FIR 滤波器组 | `XC7A100T`&nbsp;(Artix&#8209;7) |
| [vuprs&#8209;client](https://github.com/ShixuanLiu9527/vuprs-client.git) | 桌面客户端: 控制, BF/扫描实时显示, 录制与回放 | Windows&nbsp;(Qt&nbsp;6) |

## 文档

| 文档 | 内容 |
| :--- | :--- |
| [硬件手册](./hardware_manual.md) | 板卡资源, 接口定义, ADC 引脚与设计说明 |
| [RK3568 使用手册](./rk3568_guide.md) | 固件烧录, DDR, PCIe, 以太网与 WiFi |
| [FPGA 使用手册](./fpga_guide.md) | JTAG 连接, Vivado 流程与设计框图 |
| [服务器构建与使用](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/build_and_usage.md) | 板端服务器的编译, 部署与运行 |
| [网络通信协议](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/protocol_cmd.md) | 控制命令, 错误码与数据帧格式 |
| [FPGA 调试工具手册](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/ug-fpga-tool.md) | 通过 XDMA 读写寄存器与内存 |

## 硬件

<div align="center">
  <img src="images/board.png" alt="异构高速数据处理模块 PCB" style="width:800px; height:auto;" />
  <br/>
  <em>异构高速数据处理模块 PCB</em>
</div>

<div align="center">
  <img src="images/real-board.jpg" alt="系统硬件实物" style="width:800px; height:auto;" />
  <br/>
  <em>系统硬件实物</em>
</div>

设计文件: [电路原理图](./VUPRS-Schematic.pdf) · [PCB 图纸](./VUPRS-PCB.pdf) · [麦克风阵列](./VUPRS-Mic-Array.pdf)

## 仓库结构

```text
├── doc/            # 手册, 设计图纸, 图片与中文 README
└── misc/           # 预编译产物, FPGA 约束与 FT2232 EEPROM 工具
```

---
_Shixuan Liu 2025_
