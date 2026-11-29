# RK3568 Guide

[← Back to home](../README.md)

<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="./rk3568_guide_cn.md">简体中文</a>
</p>

Except for firmware flashing, all `RK3568` operations are performed in the serial terminal. Please use `MobaXterm` and configure and connect the serial port correctly.

## 1. Flashing Firmware or Updating the `Loader`

**Step 1**: Power off the board;  
**Step 2**: Use a `USB` cable to connect the board's `USB3-OTG0` to any `USB` port on the host;  
**Step 3**: Open the `Rockchip` flashing tool;  
**Step 4**: Hold down the `Recovery` button on the board and, without releasing it, power on the board;  
**Step 5**: When the flashing tool reports that a `Loader` device has been found, release the `Recovery` button, and you can then select images such as `image`, `boot`, `rootfs`, `U-Boot` to flash.

## 2. Changing the Maximum `DDR` Frequency

Before building the entire `SDK`, you need to modify the chip device tree, changing the original maximum frequency to the new maximum frequency. These frequency values cannot be chosen arbitrarily; they must correspond to the description files in `rkbin/bin`.  
Then, in `rkbin/RKBOOT//RK3568MINIALL.ini`, point `Path1` and `FlashData` to the corresponding `bin` files under `rkbin/bin`.

## 3. `DDR` Eye Diagram Test

`U-Boot` integrates the `Rockchip` eye diagram test tool. After the firmware has been flashed correctly, use this tool as follows:

**Step 1**: After the board boots into the system, hold down the `Ctrl+C` key combination and then press the `ARM-RESET` button on the board. The board will restart; wait for the board to restart and stay in the `U-Boot` interface. When the board prints `<INTERRUPT>`, release the `Ctrl+C` key combination; the board is now staying in `U-Boot`;  
**Step 2**: In `U-Boot`, run the `ddr_dq_eye` command. The `RK3568` will then test the signal eye diagram at the maximum `DDR` frequency and output the results.

The current `DDR` eye diagram test results are as follows:

| `DDR` frequency | Minimum read eye width | Minimum write eye width | `Rockchip` official minimum eye width at this frequency |
| :--- | :---: | :---: | :--- |
| `1560 MHz` | `52` | `48` | Limitation:  `25` - read, `24` - write |
| `920 MHz` | `71` | `56` | Limitation:  `30` - read, `29` - write |

## 4. `PCIe` Interface Test

The `PCIe` interface used to communicate with the `FPGA` uses `Xilinx XDMA`. As of August `2025`, the `XDMA` driver still only supports `x86-64 bit` CPU architectures, so the official driver cannot be used directly in this project.  
To use `XDMA` on the `RK3568`, a `XDMA` driver modified by the relevant developer is used. The main changes are to data types such as `long` and the addition of some program patches, so that the driver's read and write results under the `ARM` architecture are the same as those under the `x86` architecture. Driver source:

[Saturn](https://github.com/laurencebarker/Saturn.git)

Enter the `linuxdriver` directory to see the driver source code.  
After obtaining the driver, modify `tools/Makefile` and `xdma/Makefile` in the virtual machine, specifying the `Linux` kernel source path, architecture, cross compiler, etc., and then run `make` to build.  
Copy the compiled driver to the board and run `tests/.load_driver.sh` to load the driver (please confirm that the `pcie3x2` controller has been enabled in the `RK3568` device tree), then run `tests/.run_test.sh` to test reads and writes, and run `tests/.perform_hwcount.sh` to test the read and write speed.  
The current measured maximum read and write speeds of the `PCIe` interface are as follows (rounded down):

```text
Host to Card (H2C): 810 MB/s
Card to Host (C2H): 710 MB/s
```

The relationship between read and write speed and the number of transferred bytes is shown in the figure below:

<p align="center">
  <img src="images/PCIeBandwidth.png" alt="Measured on-board PCIe data" style="width:500px; height:auto;" />
</p>

The theoretical maximum bandwidth of this interface is `1 GB/s`.

## 5. Gigabit Ethernet Throughput Test

Please test the Gigabit Ethernet as follows.

**Step 1**: Connect the board and the host with an Ethernet cable; note that the cable must be at least `CAT6` or higher standard;  
**Step 2**: Check the `IP` addresses of the host and the board with `ipconfig` and `ifconfig` respectively. Note that the two devices must be on the same subnet; if they are not, change the board's `IP` address configuration with the following command:

```bash
ifconfig eth0 <IP address> netmask <net mask> up
```

For example:

```bash
ifconfig eth0 169.254.100.138 netmask 255.255.0.0 up
```

Afterwards, verify that the board and the host can `ping` each other. If the host and the board are on the same subnet but cannot `ping` each other, check settings such as the host firewall.  
**Step 3**: Open the listening program on the host side:

```bash
iperf3 -s
```

**Step 4**: Run the test application on the board side:

```bash
iperf3 -c <master IP> -t <total time> -i <info time>
```

For example:

```bash
iperf3 -c 169.254.100.138 -t 600 -i 10
```

This means testing for `600` seconds and printing the test result every `10` seconds.  
The current measured read and write speeds of the Ethernet interface are as follows:

```text
Slave to Master: 970 Mbps
Master to Slave: 970 Mbps
```

<p align="center">
  <img src="images/ethernet_h2c.png" alt="Ethernet Slave to Master throughput test" width="45%" />
  <img src="images/ethernet_c2h.png" alt="Ethernet Master to Slave throughput test" width="45%" />
</p>

## 6. Connecting to `WIFI`

The board carries an `RTL8723DU` module, and only the `WIFI` port is connected in hardware. Please follow the steps below to connect to `WIFI`:

**Step 1**: Confirm whether the board's `WIFI` antenna is connected. If no antenna is connected, use a `2.4G`, `IPEX-1` antenna and connect it to the `WIFI-ANT` on the board;  
**Step 2**: Scan for existing `WIFI` networks in the system with the following command:

```bash
nmcli dev wifi list
```

**Step 3**: Connect to an existing `WIFI` network with the following command:

```bash
nmcli dev wifi connect <SSID> password <password>
```

For example:

```bash
nmcli dev wifi connect ChinaNet-c6vw password 3141592653
```

This `WIFI` connection is very slow and is mainly used for pulling code.

**Disconnecting from `WIFI`**:

```bash
nmcli dev disconnect wlan0
```

---
shixuanliu2025
