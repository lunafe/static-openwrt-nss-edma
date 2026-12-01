# 自用 LYW-30M / Kingsun QX-R200 OpenWrt NSS 源码

### 说明

- 源码来自 [Jioyzen/openwrt-nss-edma(12de8bd) - GitHub](https://github.com/Jioyzen/openwrt-nss-edma/tree/12de8bd408fdce11d04277c30a60489087f25187)，十分感谢该作者的工作
- 自用源码，仅供参考修改，只在本人的机器上测试过，本人有且仅有一台设备，无法保证其它同型号硬件是否完全抑制，因此可能存在兼容问题，若要继续开发务必使用上游源码
- 本源码去掉了会打包到镜像中的关于其它机型的判断逻辑，其它机型务必使用官方源码
- 由于 ath11k 和 NSS 驱动在 256m 内存上运行非常吃力，本源码无后续更新同步上游源码计划，因此删除了 Git 历史加快拉取速度和节省硬盘空间
- DTS 中提供一个将 rootfs 分区扩展至 119MiB 后的定义（已注释掉），适用于刷了合并分区 MIBIB 的设备，由于高通无线驱动开销极大，开机后系统可用 RAM 已不足 50M，扩展储存意义不大

## 广信 青想 QX-R200 (Kingsun QX-R200) 刷机方法

- 没有计划对官方固件进行漏洞研究，目前只提供拆机刷机的方法
- 刷机可能会损坏你的设备，请务必谨慎操作，务必明白每一个步骤的意义
- 网络上能找到其他刷机教程，你可以参考它
- 根据网上流出的中国联通 VS010 的 DTS 文件，其硬件布局与广信 QX-R200 似乎完全一致，理论上本固件同样适用于中国联通 VS010，但本人没有对应设备，无法进行测试
- 本教程假设你有一定的路由器刷机经验而编写

### 准备工具

1. 刷机目标路由器设备（含电源），带有线网卡电脑1台，RJ45网线一条，PH1/PH2Φ2-5mm 螺丝刀，拆机撬棒、撬片
1. TTL 转串口设备及连接线，可以是 COM 口，也可以是转 USB 的（如CH340），根据你的需求选择，并在电脑上能正常驱动
1. 支持串口通信的终端软件（如 PuTTY），TFTP 服务端软件（如 Tftpd32）
1. 编译好的固件文件（请自行编译或在本仓库的 Releases 中下载，从 Releases 中下载请解压缩得到三个文件：`openwrt-qualcommax-ipq50xx-kingsun_qx-r200-squashfs-factory.ubi`、`openwrt-qualcommax-ipq50xx-kingsun_qx-r200-squashfs-sysupgrade.bin`、`openwrt-qualcommax-ipq50xx-kingsun_qx-r200.manifest`）

>如果你完全明白刷机的原理，或者已经是刷机老手了，一定有自己的一套工具可以代替

### 拆机接线

1. 将路由器断电，取下底部的橡胶脚垫，使用螺丝刀拧下脚垫下方的 4 枚螺丝，然后使用拆机撬棒或撬片划开四周卡扣，去开路由器顶盖
1. 找到位于路由器主板左上角的 TTL 接口，连接 TTL。TTL 各个接口在电路板上从左到右标记为 ◉ ◉ ◉ ▣ ，分别为 VCC GND TXD RXD，其中 RXD 为方形标记，最靠近网线接口；VCC 电压为 3.3v。
1. 将路由器 LAN3 和电脑网卡通过网线连接。

### 备份

1. 路由器通电进入正常的官方系统，路由器 IP 地址设置为 192.168.2.1（官方固件默认地址）；你的电脑 IP 设置为 192.168.2.9，也可以记下 DHCP 获得到的地址，下面替换即可
1. 启动完成后，电脑上打开终端软件，选择 TTL 对应的端口，波特率设置为 115200，开启终端命令界面
1. 命令界面按回车进入 SHELL，直接就是 ROOT 
1. 输入命令 `cat /proc/mtd` 你应该能看到返回的 MTD 分块表情况，应该和本文后面附的 [文本1](#文本1---cat-procmtd-输出内容) 一致
1. 输入命令 `cd /var/tmp` 进入临时目录
1. 打开 TFTP 服务端，设置允许写入（Tftpd32 在 Settings -> TFTP 选项卡 -> TFTP Security，设置为 None 或 Standard 均可）
1. 回到 TTL 终端，输入命令（注意将 192.168.2.9 替换为你的电脑 IP 地址）`for i in 0 1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 16 17; do cat /dev/mtd$i | gzip -c - > mtd$i.img.gz && tftp -p -r mtd$i.img.gz 192.168.2.9 mtd$i.img.gz && rm -f mtd$i.img.gz; done` 此命令将所有分区备传输到你的电脑，执行完成需要大概2分钟时间。
	- 官方固件中的 mtd18 ～ mtd23 是通过挂载 `rootfs` 镜像所获得的分区，只要备份好 `rootfs` 无需备份这些分区。
	- 如果你需要自行编译固件，可以直接在系统开机时将 `firmware` 中的 `bdwlan.b10` 和 `bdwlan.b60` 复制到电脑以便准备编译所需的 `board-2.bin`。
1. 此时在 TFTP 服务端文件夹中能找到 mtd0.img.gz 至 mtd17.img.gz 共 18 个文件，保管好这些文件以备今后不时之需，本教程后续不再需要这些文件。

### 刷机

1. 在 TTL 终端输入命令 `reboot` ，设备会重启，在重启过程中不断按 Enter，直到看见 `IPQ5018# ` 开头的命令行，此时进入了 U-Boot 的中断
1. 设置电脑 IP 地址为 192.168.1.9 官方 U-Boot 不支持 DHCP，电脑 IP 地址只能手动指定；设置前请确保网线连接的是路由器的 LAN3 口，其它接口在此 U-Boot 环境下无法使用。
1. 将文件 `openwrt-qualcommax-ipq50xx-kingsun_qx-r200-squashfs-factory.ubi` 放进 TFTP 服务端目录
1. 在 TTL 终端输入命令 `setenv serverip 192.168.1.9`
1. 在 TTL 终端输入命令 `tftpboot openwrt-qualcommax-ipq50xx-kingsun_qx-r200-squashfs-factory.ubi`，等待传输完成。
1. 在 TTL 终端输入命令 `flash rootfs` 将刚才传输的数据写入 NAND `rootfs` 对应的区块
1. 如果有需要的话，你可以用上面的方法同时刷 U-Boot（`0:APPSBL` 区块）或 区块表（`0:MIBIB`），但请注意，这两个分块刷机风险较高，一旦损坏只能通过编程器修复。本仓库提供的固件不支持自适应分区，合并区块表后需要你自行编译对应的固件来刷机。
1. 在 TTL 终端输入命令 `reset` 路由器会重启进入刷好的 OpenWrt 系统
1. 至此刷机流程结束，将路由器断电，断开 TTL 连线，然后将路由器外壳拼装回去，就可以正常使用了

#### 文本1 - cat /proc/mtd 输出内容
```text
dev:    size   erasesize  name
mtd0: 00080000 00020000 "0:SBL1"
mtd1: 00080000 00020000 "0:MIBIB"
mtd2: 00040000 00020000 "0:BOOTCONFIG"
mtd3: 00040000 00020000 "0:BOOTCONFIG1"
mtd4: 00100000 00020000 "0:QSEE"
mtd5: 00100000 00020000 "0:QSEE_1"
mtd6: 00040000 00020000 "0:DEVCFG"
mtd7: 00040000 00020000 "0:DEVCFG_1"
mtd8: 00040000 00020000 "0:CDT"
mtd9: 00040000 00020000 "0:CDT_1"
mtd10: 00080000 00020000 "0:APPSBLENV"
mtd11: 00140000 00020000 "0:APPSBL"
mtd12: 00140000 00020000 "0:APPSBL_1"
mtd13: 00100000 00020000 "0:ART"
mtd14: 00080000 00020000 "0:TRAINING"
mtd15: 02840000 00020000 "rootfs"
mtd16: 02840000 00020000 "rootfs_1"
mtd17: 023c0000 00020000 "plugins"
mtd18: 003ee7ac 0001f000 "kernel"
mtd19: 00369000 0001f000 "wifi_fw"
mtd20: 00004800 0001f000 "bt_fw"
mtd21: 00d52000 0001f000 "ubi_rootfs"
mtd22: 00a4b000 0001f000 "rootfs_data"
mtd23: 01fba000 0001f000 "eos-apps"
```