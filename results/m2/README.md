# NVMe MSI-X 丢中断注入与驱动恢复

第二关使用 QEMU 10.2.1，在同一次启动中做了三笔 4 KiB 直读，每轮一笔，均读取成功。

| 轮次 | 命令 ID | Linux 发现完成项的方式 | fio clat |
|---|---:|---|---:|
| 正常 | 449 | MSI-X 中断 | 1.715 ms |
| 丢中断 | 450 | 超时后检查完成队列 | 6.150 s |
| 恢复 | 451 | MSI-X 中断 | 1.891 ms |

## 已归档的 QEMU 日志

- [本轮 QEMU 原始 trace](qemu-m2.trace)
- [恢复轮 trace 摘录](qemu-recovery.trace)
- [一次丢 MSI-X 补丁](../../patches/qemu-10.2.1-nvme-msix-drop-once.patch)

本文件保留整理前总 README 的第二关正文。
