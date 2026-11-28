# NVMe IRQ Lab：丢中断恢复与实物存储路径验证

本项目围绕一个问题展开：设备已经写入完成项，但通知没有被处理时，等待 I/O 的任务如何继续执行？

在 QEMU 中注入一次 NVMe MSI-X 通知丢失，观察原驱动的超时补收；随后给 Linux NVMe 驱动加入可选的提前 CQ 补扫，比较正常读的观测差异。在 xv6 中复现一次确认 IRQ 后漏收完成项，并用定时补收串起完成队列、睡眠唤醒和描述符回收。最后在 ROCK 5B+ 上对同一块 SSD 做 USB 与板载 M.2 只读对照。

## 六关任务与结果

| 关卡 | 要回答的问题 | 已得到的结果 | 记录入口 |
|---|---|---|---|
| M1 平台与正常读 | 构建产物、系统盘、实验盘及正常 I/O 如何连接？ | 平台可运行；本关整理补记引用 M2 正常轮作为正常读佐证，未找回独立 M1 原始日志。 | [第一关补记](results/m1/README.md) |
| M2 一次丢 MSI-X | CQE 已写入但通知被跳过，会怎样？ | 正常 1.715 ms；注入轮 6.150 s 后由超时路径补收；恢复轮 1.891 ms，三笔均成功。 | [第二关](results/m2/README.md) |
| M3 提前 CQ 补扫 | 能否在超时兜底前取到完成项？ | 阈值 100 ms 时，注入单笔 clat=103.093 ms；还记录了 IRQ 先到和补扫先到两类双读顺序。实际入口竞争覆盖仍有限。 | [第三关与源码十步](results/m3/README.md) |
| M4 正常读对照 | 开启补扫后，正常读的观测结果怎样？ | 0/100 ms 各三轮均成功；中位数 IOPS −4.8%、P50 +3.7%、P99 +1.1%；样本和顺序限制使结果不能单独归因于机制开销。 | [第四关](results/m4/README.md) |
| M5 xv6 机制迁移 | 完成项消费如何串起阻塞、唤醒与资源回收？ | 模拟一次 IRQ 确认后漏收；定时补收完成并由提交者回收描述符；修改版完整 usertests 通过。 | [第五关](results/m5/README.md) |
| M6 实物接入对照 | 同一块 SSD 经 USB 和 PCIe 接入时，身份、驱动及数据是否一致？ | USB 使用 uas；M.2 使用 nvme，实际 8.0 GT/s ×2；两边各两轮盘头 64 MiB 直接读取均成功，四次 SHA-256 相同。 | [第六关](results/m6/README.md) |

## 三份实现补丁

- [QEMU 10.2.1 一次性跳过 MSI-X 通知](patches/qemu-10.2.1-nvme-msix-drop-once.patch)
- [Linux 6.18.7 提前 CQ 补扫](patches/linux-6.18.7-nvme-early-cq-poll.patch)
- [xv6 virtio 完成项定时补收](patches/xv6-virtio-completion-poll.patch)

补丁对应不同环境。第三关 Linux 补丁在 QEMU/Linux 6.18.7 中验收；第六关使用板上已有的 Armbian vendor 内核进行实物路径识别与数据对照。

## 环境对应关系

| 实验 | 环境 |
|---|---|
| M1—M4 | WSL 宿主；QEMU 10.2.1 x86_64 TCG；Buildroot 2026.08.1；Linux 6.18.7；fio 3.42 |
| M5 | QEMU RISC-V 10.2.1；riscv64-linux-gnu-gcc 15.2.0；xv6 原版基线提交 fa2ddcb7ca87a77af579380a6eafd5aff163b44f |
| M6 | Radxa ROCK 5B+；Armbian 26.8.3 / Ubuntu 26.04；Linux 6.1.115-vendor-rk35xx，aarch64 |

QEMU 实验中 rootfs.ext2 对应系统盘 /dev/vda，nvme-test.raw 对应实验盘 /dev/nvme0n1。实物实验中系统根目录在 TF 卡 /dev/mmcblk1p1，SSD 单独作为实验盘。

## 第六关跨路径基准

| 字段 | USB 硬盘盒 | 板载 M.2 |
|---|---|---|
| SSD | SAMSUNG MZFLV128HCGR-000MV | 同一块 |
| 序列号 | S244NX1HB08520 | 相同 |
| 设备节点 | /dev/sda | /dev/nvme0n1 |
| 容量（字节） | 128035676160 | 128035676160 |
| LOG-SEC / PHY-SEC（字节） | 512 / 512 | 512 / 512 |
| 驱动与链路 | RTL9210，uas，USB 5000M | nvme，PCIe 8.0 GT/s ×2 |

从整盘字节偏移 0 读取 64 MiB；使用 GNU gnudd、iflag=direct,fullblock、bs=1M、count=64。四轮共同 SHA-256：

    e19e3c5372d9009d01afeffa5d2e49e199c0672b06805ef7fe36bd32e4036157

默认 uutils dd 0.8.0 的直接读取失败；普通读取和 GNU gnudd 9.7 直接读取成功，对照与已知缓冲区对齐问题吻合。失败记录及替代工具的验收均保留在第六关日志中。

## 证据保存与结论范围

- M1：本次整理补记，来源与缺失的独立原始记录均有标注。
- M2：保有 QEMU 原始 trace，以及三笔读的结果说明。
- M3：补丁和 README 中的 trace 摘录、单笔及双读结果已归档；完整连续 trace 未在当前文件清单中出现。
- M4：六轮汇总已归档；[历史终端指标补录](results/m4/terminal-metrics.md)补充此前回传字段，并标明来源。完整原始 fio 文件未在当前清单中出现。
- M5：原版基线记录、修改版实验日志和完整 usertests 日志已归档；原版完整自测日志未单独列出。
- M6：启动、USB、M.2 三份串口会话日志和结果说明已归档。

M3 的两类先后顺序样本保留了证据边界；M4 保留开启组第三轮波动和不能单独归因的说明；M6 的数据一致性结论对应本次所测盘头 64 MiB。详见[六关归档核对记录](results/project-audit-20261128.md)。

## 复习与源码阅读入口

1. 先讲清构建源码、内核镜像、根文件系统、QEMU 设备后端和来宾设备节点的对应关系。
2. 用 M2 的正常—丢通知—恢复三笔读，区分数据完成、CQE 可见、IRQ 通知和软件完成。
3. 阅读 M3 的 nvme_timeout、nvme_poll_irqdisable、nvme_poll_cq、nvme_cqe_pending、nvme_handle_cqe 与提交入口，再解释补扫补丁。
4. 阅读 M5 的 virtio_disk_rw、virtio_disk_intr、定时补收、sleep_prepare / sleep / wakeup 和 free_chain，逐步推演状态与资源归属。
5. 用 M4 练习区分观测差异和因果结论；用 M6 练习从设备身份、总线、驱动、链路和相同字节范围形成证据链。
