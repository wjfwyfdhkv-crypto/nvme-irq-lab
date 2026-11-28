# 第六关：ROCK 5B+ 实物验证

## 首次串口启动与系统基线

实际采集日期：2026-11-28。

- 板卡：设备树报告 Radxa ROCK 5B+。
- 串口：COM14，3.3V TTL，1500000 bps，8N1，无流控。
- 启动结果：串口看到启动输出，成功以 root 登录。
- 系统：Armbian 26.8.3 resolute，基于 Ubuntu 26.04。
- 架构：aarch64（ARM64）。
- 内核：6.1.115-vendor-rk35xx。
- 根文件系统：/dev/mmcblk1p1，ext4。
- 根分区所在磁盘：mmcblk1，容量约 14.8 GiB。
- 基线采集时，lsblk 未显示 USB 或 NVMe 实验盘。

时间说明：主板时钟尚未校准，采集时显示
2026-11-17T08:26:48+00:00；实际采集日期以电脑日期为准。

原始串口记录：boot-20261128-203703.log。

下一阶段：同一块 NVMe SSD 分别通过 USB 硬盘盒和板载 M.2
接入，记录设备枚举、驱动绑定与只读 I/O 结果。

## USB 接入与只读校验（2026-11-28）

- SSD：SAMSUNG MZFLV128HCGR-000MV。
- SSD 序列号：S244NX1HB08520。
- 设备节点：/dev/sda；TRAN=usb。
- 精确容量：128035676160 字节。
- LOG-SEC=512，PHY-SEC=512，单位均为字节。
- USB 硬盘盒：UGREEN，RTL9210，ID 0bda:9210。
- 绑定驱动：uas；USB 链路速率：5000M（5 Gbit/s）。
- 系统根目录仍在 /dev/mmcblk1p1。

### dd 异常排查

默认 dd 为 uutils coreutils 0.8.0。
两轮直接读取均报 Invalid input，返回码为 1；
所得 e3b0c442… 是空数据哈希，不能作为校验通过的证据。

设备 dma_alignment=511。普通读取 1 MiB 成功；
GNU gnudd 9.7 直接读取 1 MiB 也成功。
结果与 uutils 上游已知的直接 I/O 缓冲区对齐问题吻合：
https://github.com/uutils/coreutils/issues/12085

### GNU dd 验收结果

使用 gnudd，iflag=direct,fullblock，bs=1M，count=64。
从整盘字节偏移 0 开始，两轮均读满 64 MiB，
均显示 64+0 records in/out，read_pipeline_rc=0。

两轮 SHA-256 相同：
e19e3c5372d9009d01afeffa5d2e49e199c0672b06805ef7fe36bd32e4036157

结论：所测前 64 MiB 在 USB 路径下重复读取一致。
后续 M.2 直连使用同一块 SSD、相同字节范围进行比较。

截至本次 USB 验收的完整串口日志：usb-session-20261128.log。

## M.2 直连与 USB 对照（2026-11-28）

同一块 SSD：SAMSUNG MZFLV128HCGR-000MV。
序列号：S244NX1HB08520。

| 检查项 | USB 硬盘盒 | 板载 M.2 |
|---|---|---|
| 设备节点 | /dev/sda | /dev/nvme0n1 |
| TRAN | usb | nvme |
| 存储驱动 | uas | nvme |
| 容量（字节） | 128035676160 | 128035676160 |
| LOG-SEC（字节） | 512 | 512 |
| PHY-SEC（字节） | 512 | 512 |

M.2 控制器 PCI 地址：0000:01:00.0。
实际链路：current_link_speed=8.0 GT/s PCIe，
current_link_width=2，即 PCIe 3.0 ×2。
系统根目录仍为 /dev/mmcblk1p1，ext4。

### 跨路径只读校验

两条路径均使用 GNU gnudd，iflag=direct,fullblock，
bs=1M，count=64，从整盘字节偏移 0 开始读取。

每条路径各两轮，四轮均读满 64 MiB，
均显示 64+0 records in/out，read_pipeline_rc=0。
四轮 SHA-256 完全一致：

e19e3c5372d9009d01afeffa5d2e49e199c0672b06805ef7fe36bd32e4036157

结论：本次所测前 64 MiB 的重复读取及 USB/M.2
跨路径数据一致性校验通过。

M.2 原始串口会话日志：pcie-session-20261128.log。
