<p align="center">
  <img src="images/logo.svg" alt="VUPRS 标志" width="120" height="120" />
</p>

<h1 align="center">VUPRS</h1>

<p align="center"><strong>Vehicle Underbody Positioning and Recognition System</strong></p>

<p align="center">高速列车车下声学波束形成故障定位与识别系统</p>

<p align="center">
  <img src="https://img.shields.io/badge/Platform-Linux%20%2F%20ARM64%20%28RK3568%29-lightgrey?style=flat-square" alt="Platform" />
  <img src="https://img.shields.io/badge/FPGA-Artix--7%20XC7A100T-lightgrey?style=flat-square" alt="FPGA" />
  <img src="https://img.shields.io/badge/Inference-RKNN%20NPU-lightgrey?style=flat-square" alt="NPU" />
  <img src="https://img.shields.io/badge/Interface-PCIe%202.0%20XDMA-lightgrey?style=flat-square" alt="Interface" />
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT License" />
</p>

<p align="center"><a href="../README.md">English</a> &nbsp;|&nbsp; <b>简体中文</b></p>

VUPRS 是面向高速列车的车下声学波束形成故障定位与识别系统. 16 路麦克风阵列拾取车下声学信号; **XC7A100T (Artix-7) FPGA** 负责确定性的采集, 预延迟与波束形成; **RK3568 (ARM64)** 负责空间协方差估计与权重自适应, 运行 **RKNN NPU** 故障推理, 并通过单端口 TCP 服务对外提供数据.

- **异构平台** - RK3568 (ARM64) + XC7A100T (Artix-7) + AD7606 双通道 ADC (16 bit).
- **声学定位** - FPGA 硬件波束形成, 支持 FPGA-ARM 混合波束形成架构.
- **自适应波束形成** - ARM 侧估计空间协方差, 支持 MVDR / DCRCB 自适应权重 (以及 CBF), 量化后写入 FPGA FIR 滤波器组.
- **故障识别** - 特征提取, RKNN NPU 推理.
- **高速互联** - FPGA 与 ARM 之间采用 PCIe 2.0 XDMA.
- **网络服务** - 单端口 TCP, 提供控制命令与二进制数据.

## 系统架构

<div align="center">
  <img src="images/structure.png" alt="VUPRS 系统架构" width="1000" />
  <br/>
  <em>系统架构</em>
</div>

- **FPGA 侧** ([vuprs-fpga](https://github.com/ShixuanLiu9527/vuprs-fpga.git)) - 负责多通道数据采集与硬件波束形成链路.
- **ARM 侧** ([vuprs-server](https://github.com/ShixuanLiu9527/vuprs-server.git)) - 通过 XDMA 与 FPGA 高速交互, 完成波束形成, FIR 滤波 (FFTW3), 故障检测 (RKNN NPU), 并通过 TCP 服务器对外提供命令与数据服务.
- **客户端** ([vuprs-client](https://github.com/ShixuanLiu9527/vuprs-client.git)) - Qt 6 桌面客户端, 支持控制, BF 波形实时显示, 扫描热力图与录制回放.

## 代码仓库

| 仓库 | 职责 | 运行平台 |
| :--- | :--- | :--- |
| [vuprs](https://github.com/ShixuanLiu9527/vuprs.git) | 项目主页: 硬件设计文档与板卡使用手册 | - |
| [vuprs&#8209;server](https://github.com/ShixuanLiu9527/vuprs-server.git) | 板端服务器: 采集控制, 信号处理, 故障识别与 TCP 服务 | `RK3568`&nbsp;(`ARM64`) |
| [vuprs&#8209;fpga](https://github.com/ShixuanLiu9527/vuprs-fpga.git) | FPGA 工程与逻辑设计: 采集, 预延迟, 波束形成与 FIR 滤波器组 | `XC7A100T`&nbsp;(Artix&#8209;7) |
| [vuprs&#8209;client](https://github.com/ShixuanLiu9527/vuprs-client.git) | 桌面客户端: 控制, BF/扫描实时显示, 录制与回放 | Windows&nbsp;(Qt&nbsp;6) |

## 文档

| 文档 | 内容 |
| :--- | :--- |
| [硬件手册](./hardware_manual_cn.md) | 板卡资源, 接口定义, ADC 引脚与设计说明 |
| [RK3568 使用手册](./rk3568_guide_cn.md) | 固件烧录, DDR, PCIe, 以太网与 WiFi |
| [FPGA 使用手册](./fpga_guide_cn.md) | JTAG 连接, Vivado 流程与设计框图 |
| [服务器构建与使用](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/build_and_usage_cn.md) | 板端服务器的编译, 部署与运行 |
| [网络通信协议](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/protocol_cmd_cn.md) | 控制命令, 错误码与数据帧格式 |
| [FPGA 调试工具手册](https://github.com/ShixuanLiu9527/vuprs-server/blob/main/docs/ug-fpga-tool_cn.md) | 通过 XDMA 读写寄存器与内存 |

## 硬件

<div align="center">
  <img src="images/board.png" alt="异构高速数据处理模块 PCB 贴片图" width="44%" />
  <img src="images/pcb.png" alt="异构高速数据处理模块 PCB 布局图" width="44%" />
  <br/>
  <em>异构高速数据处理模块: PCB 贴片图 (左) 与 PCB 布局图 (右)</em>
</div>

<div align="center">
  <img src="images/real_bf.png" alt="VUPRS 上位机 BF 波形与时间段选择" width="44%" />
  <img src="images/real_scan.png" alt="VUPRS 上位机空间扫描热力图" width="44%" />
  <br/>
  <em>VUPRS 上位机: BF 波形与时间段选择 (左) 和空间扫描热力图 (右)</em>
</div>

设计文件: [电路原理图](./VUPRS-Schematic.pdf) · [PCB 图纸](./VUPRS-PCB.pdf) · [麦克风阵列](./VUPRS-Mic-Array.pdf)

## 仓库结构

```text
├── docs/           # 手册, 设计图纸, 图片与中文 README
└── LICENSE         # MIT License
```

## 许可证

本项目采用 [MIT License](../LICENSE) 许可协议.

---

_Shixuan Liu 2025_
