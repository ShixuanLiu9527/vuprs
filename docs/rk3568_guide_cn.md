# RK3568 使用手册 / RK3568 Guide

[← 返回项目主页](./README_cn.md)

<p align="center">
  <a href="./rk3568_guide.md">English</a> &nbsp;|&nbsp; <b>简体中文</b>
</p>

除了烧录固件, `RK3568` 的操作均在串口终端实现, 请使用 `MobaXterm` 并正确设置并连接串口.

## 1. 烧录固件或更新 `Loader`

**Step 1**: 给板子断电;  
**Step 2**: 使用 `USB` 线连接板子的 `USB3-OTG0` 和主机任意 `USB` 口;  
**Step 3**: 打开 `Rockchip` 烧录工具;  
**Step 4**: 按住板子上的 `Recovery` 按钮, 在该按钮不松开的情况下, 给板子上电;  
**Step 5**: 当烧录工具提示发现一个 `Loader` 设备时, 松开 `Recovery` 按钮, 即可选择烧录 `image`, `boot`, `rootfs`, `U-Boot` 等镜像.

## 2. 修改 `DDR` 最高频率

在 `SDK` 整体编译前, 需要修改芯片设备树, 将原始的最高频率修改为新的最高频率, 这些频率取值不能随意选取, 必须和 `rkbin/bin` 中的几个描述文件对应.  
然后, 在 `rkbin/RKBOOT//RK3568MINIALL.ini` 中将 `Path1` 和 `FlashData` 指向的 `rkbin/bin` 下的对应 `bin` 文件.

## 3. `DDR` 眼图测试

`U-Boot` 中集成了 `Rockchip` 眼图测试工具, 在正确烧录固件后, 请按照以下方式使用这个工具:

**Step 1**: 板子进系统后, 按住键盘 `Ctrl+C` 组合键不放, 然后按下板子上的 `ARM-RESET` 按键, 此时板子会重启, 等待板子重启并停留在 `U-Boot` 界面, 当板子打印 `<INTERRUPT>` 时松开 `Ctrl+C` 组合键, 此时板子已经停留在 `U-Boot`;  
**Step 2**: 在 `U-Boot` 中, 运行 `ddr_dq_eye` 指令, 此时 `RK3568` 会在 `DDR` 的最高频率下测试信号眼图, 并输出结果.

当前 `DDR` 眼图测试结果如下:

| `DDR` 频率 | 最小读取眼宽 | 最小写入眼宽 | 此频率下 `Rockchip` 官方规定的最小眼宽 |
| :--- | :---: | :---: | :--- |
| `1560 MHz` | `52` | `48` | Limitation:  `25` - read, `24` - write |
| `920 MHz` | `71` | `56` | Limitation:  `30` - read, `29` - write |

## 4. `PCIe` 接口测试

与 `FPGA` 通信的 `PCIe` 接口使用的是 `Xilinx XDMA`, 截止到 `2025` 年 `8` 月, `XDMA` 的驱动仍然只支持 `x86-64 bit` 架构的 `CPU`, 因此官方驱动不能直接用于本项目.  
为了在 `RK3568` 上使用 `XDMA`, 这里使用了有关开发者修改后的 `XDMA` 驱动, 其中主要修改了 `long` 等数据类型并增加了一些程序补丁, 使该驱动在 `ARM` 架构下读写与 `x86` 架构下读写结果相同. 驱动来源:

[Saturn](https://github.com/laurencebarker/Saturn.git)

进入 `linuxdriver` 目录即可看到驱动源码.  
拿到驱动后, 在虚拟机下修改 `tools/Makefile` 和 `xdma/Makefile`, 指定 `Linux` 内核源码路径和架构, 交叉编译器等即可 `make` 编译.  
将编译好的驱动拉到板子里, 运行 `tests/.load_driver.sh` 挂载驱动 (请确认 `RK3568` 的设备树中已经开启了 `pcie3x2` 控制器), 然后运行 `tests/.run_test.sh` 测试读写, 运行 `tests/.perform_hwcount.sh` 可以测试读写速度.  
当前 `PCIe` 接口的实测最高读写速度如下 (向下取整):

```text
Host to Card (H2C): 810 MB/s
Card to Host (C2H): 710 MB/s
```

读写速度与传输字节数对应关系如下图所示:

<p align="center">
  <img src="images/PCIeBandwidth.png" alt="板内PCIe实测数据" style="width:500px; height:auto;" />
</p>

该接口理论最大带宽为 `1 GB/s`.

## 5. 千兆以太网测速

请按照以下方式对千兆以太网进行测试.

**Step 1**: 用网线连接板子和主机, 注意网线至少选择 `CAT6` 及以上标准的;  
**Step 2**: 通过 `ipconfig` 和 `ifconfig` 分别检查主机和板子的 `IP` 地址. 注意两个设备的网段必须相同, 如果不同请通过以下命令修改板子的 `IP` 地址配置:

```bash
ifconfig eth0 <IP address> netmask <net mask> up
```

例如:

```bash
ifconfig eth0 169.254.100.138 netmask 255.255.0.0 up
```

完成后验证板子和主机是否可以 `ping` 通, 如果主机与板子在同一子网但是无法 `ping` 通, 可以检查主机防火墙等设置.  
**Step 3**: 在主机侧打开监听程序:

```bash
iperf3 -s
```

**Step 4**: 在板子侧运行测试应用程序:

```bash
iperf3 -c <master IP> -t <total time> -i <info time>
```

例如:

```bash
iperf3 -c 169.254.100.138 -t 600 -i 10
```

代表测试 `600` 秒, 每隔 `10` 秒打印一次测试结果.  
当前以太网接口的实测读写速度如下:

```text
Slave to Master: 970 Mbps
Master to Slave: 970 Mbps
```

<p align="center">
  <img src="images/ethernet_h2c.png" alt="以太网 Slave to Master 测速" width="45%" />
  <img src="images/ethernet_c2h.png" alt="以太网 Master to Slave 测速" width="45%" />
</p>

## 6. 连接 `WIFI`

板子搭载了一个 `RTL8723DU` 模块, 硬件上只连接了 `WIFI` 端口, 请按照以下步骤连接 `WIFI`:

**Step 1**: 确认板子的 `WIFI` 天线是否连接, 如果没有连接天线, 需要使用 `2.4G`, `IPEX-1` 规格的天线连接到板子上的 `WIFI-ANT`;  
**Step 2**: 在系统中使用如下命令扫描存在的 `WIFI`:

```bash
nmcli dev wifi list
```

**Step 3**: 通过以下命令连接存在的 `WIFI`:

```bash
nmcli dev wifi connect <SSID> password <password>
```

例如:

```bash
nmcli dev wifi connect ChinaNet-c6vw password 3141592653
```

这个 `WIFI` 很慢, 主要用来拉取代码.

**断开 `WIFI`**:

```bash
nmcli dev disconnect wlan0
```

---
shixuanliu2025
