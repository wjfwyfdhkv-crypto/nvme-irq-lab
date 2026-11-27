# 第五关：xv6 完成记录定时补收验收

原版源码提交：fa2ddcb7ca87a77af579380a6eafd5aff163b44f
环境：QEMU 10.2.1，riscv64-linux-gnu-gcc 15.2.0。
配置：LAB_DISK_SKIP_ONCE=1，LAB_DISK_POLL=1。

## 实现
- 在磁盘 IRQ ACK 后，一次性跳过 used ring 完成处理。
- CPU 0 时钟中断调用补收，中断与补收共用 vdisk_lock 和完成处理函数。
- 完成处理负责唤醒；描述符链由恢复运行的提交进程释放。

## 已完成验收
- 原版完整自测通过，记录见 baseline.md。
- 观察到同一条 id=0 描述符链的跳过、定时补收和回收记录。
- 修改版启动与 ls 正常。
- 补收开启时，完整 usertests 输出 ALL TESTS PASSED。

## 原始证据
- poll-on.log：首次恢复链路与 ls。
- poll-on-usertests.log：修改版完整自测。

本轮验收范围：一次完成处理跳过后的恢复，以及补收开启时的原有功能回归。
