# NVMe 第三关记录 · 丢中断后的提前补扫

第三关的单笔提前恢复，以及 IRQ 先到、补扫先到两类双读顺序已通过实测。实际入口竞争与高并发覆盖仍有限。第四关已完成 0 ms / 100 ms 各三轮正常读对照，结果见[第四关记录](../m4/README.md)。

## 环境与结果

| 项目 | 实验条件 |
|---|---|
| 设备端 | QEMU 10.2.1，控制器 `labnvme`，一次性跳过 QID 1 的 MSI-X 通知 |
| 客体 | Buildroot 2026.08.1，Linux 6.18.7，`CONFIG_BLK_DEV_NVME=y` |
| 启动参数 | `nvme_core.io_timeout=5`，`nvme.lab_early_poll_ms=100` |
| 工作负载 | `/dev/nvme0n1` 上的 4 KiB 直读，fio 3.42，`psync`，每轮一笔 |
| Linux 补丁 | `patches/linux-6.18.7-nvme-early-cq-poll.patch` |

| 第三关轮次 | QID / CID | QEMU 通知 | 客体完成路径 | fio `clat` | fio 结果 |
|---|---|---|---|---:|---|
| 正常 | 1 / 641 | 发送向量 1 | `nvme0q1` IRQ 后完成 | 5.321 ms | `err=0` |
| 丢中断 | 1 / 768 | 跳过向量 1 | 提前补扫取 CQE，块层随后完成 | **103.093 ms** | `err=0` |
| 恢复 | 1 / 769 | 发送向量 1 | `nvme0q1` IRQ 后完成 | 1.248 ms | `err=0` |

第二关原驱动的单笔丢中断样本是 CID 450，`clat=6.150 s`，完成项由超时路径取到。第三关 CID 768 的等待是 **103.093 ms**，约为第二关样本的 **1/60**。两者都是单笔实测。100 ms 是补扫的停滞阈值，完成延迟还包含调度与完成处理时间。

### QEMU trace 实测摘录

```text
pci_nvme_lab_cqe_posted sqid=1 cqid=1 cid=641 status=0x0
pci_nvme_irq_msix raising MSI-X IRQ vector 1
pci_nvme_lab_cqe_posted sqid=1 cqid=1 cid=768 status=0x0
pci_nvme_lab_drop_msix cqid=1 vector=1
pci_nvme_lab_cqe_posted sqid=1 cqid=1 cid=769 status=0x0
pci_nvme_irq_msix raising MSI-X IRQ vector 1
```

### 客体注入轮 trace 与日志实测摘录

```text
sh-121     [000] ...1.   740.467713: tracing_mark_write: M3 drop
fio-134    [000] .....   740.715447: nvme_setup_cmd: nvme0: disk=nvme0n1, qid=1, cmdid=768, nsid=1, flags=0x0, meta=0x0, cmd=(nvme_cmd_read slba=0, len=7, ctrl=0x0, dsmgmt=0, reftag=0)
ksoftirqd/0-14 [000] ..s..   740.817405: nvme_complete_rq: nvme0: disk=nvme0n1, qid=1, cmdid=768, res=0x0, retries=0, flags=0x0, status=0x0
```

```text
nvme nvme0: lab early CQ poll drained QID 1
```

QEMU 对 CID 768 先写成功的 CQE，再跳过通知。客体从 `nvme_setup_cmd` 到 `nvme_complete_rq` 间隔 **101.958 ms**。补扫工作取到 CQE 后，块层可以把后续完成交给软中断，所以最终完成记录出现在 `ksoftirqd/0`。fio 从自己的计时点测到 **103.093 ms**，三轮的 `issued rwts: total=1,0,0,0` 均显示只提交了一笔读。

## 源码定位的十步

以下行号对应打补丁前的 Linux 6.18.7。内核源码目录是 `~/nvme-irq-lab/out-x86/build/linux-6.18.7`，表中的 `pci.c` 和 `nvme.h` 位于 `drivers/nvme/host/`。

| 步骤 | 源码定位 | 复习时要能讲清 |
|---:|---|---|
| 1 | `pci.c:1662`，在 `nvme_timeout()` 里搜索 `timeout, completion polled` | 超时回调先扫 CQ，再检查原请求的块层状态。退出 `MQ_RQ_IN_FLIGHT` 后返回 `BLK_EH_DONE`。读取结果由 CQE 状态和 fio 确认。 |
| 2 | `pci.c:1398`，`nvme_poll_irqdisable()` | 根据队列向量找到 Linux IRQ。调用 `disable_irq()` 等待已在执行的 IRQ handler 退出，再拿 `cq_poll_lock` 扫 CQ，最后解锁并恢复 IRQ。关 IRQ 和加锁分别协调中断入口与软件扫描入口。 |
| 3 | `pci.c:1351`，`nvme_poll_cq()` | 从 CQ 队头连续处理就绪项。看到有效 phase 后用 `dma_rmb()` 排序后续字段读取。每消费一项就推进队头，最后更新 CQ doorbell。 |
| 4 | `pci.c:1281`，`nvme_cqe_pending()` | 用 `cq_head` 找槽位，读取 16 位小端 `status`，取最低位并与 `cq_phase` 比较。`READ_ONCE` 约束这次读取，`dma_rmb()` 负责后续字段的读取顺序。 |
| 5 | `pci.c:1339`，`nvme_update_cq_head()` | 队头每次加一，到 `q_depth` 时回到槽位 0 并异或 1 翻转期望 phase。深度为 4 时，消费完槽位 3 后回到槽位 0，并等待下一轮的标记。 |
| 6 | `pci.c:1178`，`nvme_queue_rq()` | 从 `hctx->driver_data` 找到 NVMe 队列，从 `bd->rq` 取块层请求。准备完成后，在 `sq_lock` 内复制命令到 SQ，并根据批次状态处理 SQ doorbell。 |
| 7 | `pci.c:1142`，`nvme_prep_rq()` | 准备 NVMe 命令和数据缓冲区的 DMA 映射，带完整性元数据时也映射该部分。准备成功后调用 `nvme_start_request()`，随后才回到调用方写 SQ。 |
| 8 | `nvme.h:1151`，`nvme_start_request()`、`block/blk-mq.c:1351`，`blk_mq_start_request()` | 第 1367 行把请求纳入块层超时管理，第 1368 行标记为 `MQ_RQ_IN_FLIGHT`，第 1369 行用 tag 登记请求指针。Linux 在写 SQ 前开始跟踪这笔请求。 |
| 9 | `pci.c:1304`，`nvme_handle_cqe()` | 从 CQE 读 `command_id`。普通 I/O 按当前队列的 tag 表查回 `req`，用 `status` 和 `result` 走块层完成路径。AEN（异步事件通知）走独立分支。 |
| 10 | `pci.c:574`，`nvme_sq_copy_cmd()` 及三个调用处 | 1201 行是单笔提交，1218 行是批量提交，1436 行是 Admin 异步事件提交。这个公共入口可以观察写入 SQ 的命令，补丁按队列类型筛选。 |

两次源码定位细节值得复习。查超时日志时，`linux-*` 同时匹配了 `linux-6.18.7` 和 `linux-headers-6.18.7`，客体编译用的是前者。找 `nvme_start_request()` 时，它是 `nvme.h` 里的 `static inline void` 定义，所以只查 `core.c` 和以 `void` 开头的定义会漏掉。

```bash
lab_kernel="$HOME/nvme-irq-lab/out-x86/build/linux-6.18.7"
grep -n -B 13 -A 4 'timeout, completion polled' \
  "$lab_kernel/drivers/nvme/host/pci.c"
grep -n -F -B 5 -A 8 'nvme_sq_copy_cmd(' \
  "$lab_kernel/drivers/nvme/host/pci.c"
```

`-n` 给出行号，`-B` 和 `-A` 打印匹配前后的上下文。`-F` 将搜索词按字面匹配。定位定义时可以用 `^` 限定行首，找调用处时可以查整个函数名。

## 从源码到实测的四步

### 11. 改驱动并应用补丁

- **观察提交。** 启用的中断型 I/O 队列在命令写进 SQ 时增加 `lab_inflight`。计数从 0 变成 1 时记录时间并排入 `delayed_work`。这发生在 SQ doorbell 之前。
- **观察进度。** `nvme_handle_cqe()` 查到有效请求后更新时间并减少计数。这个计数描述的是驱动仍在等 CQE 的命令，块层的 `MQ_RQ_IN_FLIGHT` 则是每个请求的软件状态。
- **触发补扫。** `nvme_lab_poll_work()` 检查控制器和队列状态、在途计数及上次进度时间。达到阈值后调用原来的 `nvme_poll_irqdisable()`，沿用 CQE 查表和完成逻辑。
- **处理停用。** worker 用 `mutex_trylock()` 与 `shutdown_lock` 协调。队列停用时同步停止延迟工作，然后释放 IRQ。队列重新初始化时重置计数和时间。

在干净的 6.18.7 源码上，先用 `git apply --check` 验证，再用 `git apply` 应用，最后用 `git apply --reverse --check` 检查改动已落地。

### 12. 增量编译并核对镜像

首次 `linux-rebuild` 在 Buildroot 的依赖检查阶段退出。日志指出 WSL 的 `PATH` 含空白字符。随后使用下列命令为这次 make 指定 Linux 工具路径，重编得到带补丁的 `bzImage`。

```bash
lab_dir="$HOME/nvme-irq-lab"
env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin \
  make -C "$lab_dir/buildroot-2026.08.1" \
    O="$lab_dir/out-x86" linux-rebuild
```

`strings "$lab_dir/out-x86/build/linux-6.18.7/vmlinux" | grep -Fx 'nvme.lab_early_poll_ms'` 用于检查参数是否链接进内核。用 `cmp` 对比源码树中 `arch/x86/boot/bzImage` 与 `out-x86/images/bzImage`。两份镜像相同只能说明这两处文件一致，还要结合编译成功和参数字符串确认本次改动。

### 13. 启动客体并确认补扫已启用

从 WSL 启动已修改的 QEMU，使用 Buildroot 输出的内核和根文件系统。下面的复现命令将本次 QEMU 事件写到 `qemu-m3-replay.trace`，内核命令行启用 100 ms 补扫阈值和 5 秒 I/O 超时。

```bash
cd ~/nvme-irq-lab &&
./qemu-build/qemu-system-x86_64 \
  -machine q35,accel=tcg -cpu max -smp 2 -m 1536 -nographic \
  -kernel out-x86/images/bzImage \
  -append 'console=ttyS0 root=/dev/vda rw nvme_core.io_timeout=5 nvme.lab_early_poll_ms=100' \
  -drive file=out-x86/images/rootfs.ext2,format=raw,if=virtio,snapshot=on \
  -drive file=nvme-test.raw,format=raw,if=none,id=nvmedisk \
  -device nvme,id=labnvme,drive=nvmedisk,serial=NVME-LAB-01,max_ioqpairs=1 \
  -nic user,model=virtio-net-pci \
  -trace events=m2.events -D qemu-m3-replay.trace
```

在客体中读取驱动参数。

```bash
cat /sys/module/nvme/parameters/lab_early_poll_ms
```

实际读到 `100`，确认正在运行的内核已经注册该参数并采用 100 ms 阈值。旧镜像也能在 `/proc/cmdline` 中显示传入的字符串，核验功能启用时以驱动的 sysfs 值为准。

### 14. 跑三轮 4 KiB 直读并对齐证据

客体的 tracefs 启用 `nvme/nvme_setup_cmd`、`nvme/nvme_complete_rq` 和 `irq/irq_handler_entry`。正常、丢中断、恢复三轮使用相同 fio 负载，每轮写对应的 trace marker。第二轮前在 QEMU Monitor 执行 `qom-set /machine/peripheral/labnvme lab-drop-msix-once true`，由控制器在触发后自动清除这次注入。

```bash
fio --readonly --name=m3-read4k --filename=/dev/nvme0n1 \
  --ioengine=psync --direct=1 --rw=read --bs=4k --size=4k
```

按 QID 和 CID 对齐 QEMU 完成项日志、客体完成 trace 与 fio 输出。单笔验收要求注入轮有 `drop_msix`、提前补扫日志、`err=0` 和早于超时兜底的完成记录。正常和恢复轮各看到一条 IRQ 路径的成功完成。

## 验收边界

| 项目 | 当前结论 |
|---|---|
| 第三关单笔恢复 | 已验证。CID 768 在一次丢中断后由提前补扫完成，三轮各有一条对应的成功完成记录。 |
| 第三关 IRQ 与补扫并发 | IRQ 先到与补扫先到两类双读顺序已记录；实际入口竞争、高并发及完整边界覆盖仍未验收。 |
| 第四关正常 I/O 开销 | 已完成 0 ms / 100 ms 各三轮正常读对照，见[第四关记录](../m4/README.md)；观测差异不能单独归因于补扫机制。 |

复习时可以从第 1 步开始，每步讲出它回答的问题，并用第 14 步的 trace 找到与之对应的现象。重点复盘两个顺序。一个是块层开始跟踪、写 SQ、通知设备的先后。另一个是观察 CQE phase、读取字段、完成请求、推进 CQ 队头的先后。

## 双读验证 · IRQ 先于补扫

2026-11-16，补扫阈值 100 ms。同一 QID 1 上发起两笔 4 KiB 直读。A 的 CID 为 193，B 的 CID 为 0。两笔命令准备事件相隔 90.086 ms。

### QEMU trace

```text
pci_nvme_lab_cqe_posted sqid=1 cqid=1 cid=193 status=0x0
pci_nvme_lab_drop_msix cqid=1 vector=1
pci_nvme_lab_cqe_posted sqid=1 cqid=1 cid=0 status=0x0
pci_nvme_irq_msix raising MSI-X IRQ vector 1
```

### 客体 trace

```text
B_dd_rc=0
A_dd_rc=0
dd-129 [001] ..... 910.329720: nvme_setup_cmd: nvme0: disk=nvme0n1, qid=1, cmdid=193, nsid=1, flags=0x0, meta=0x0, cmd=(nvme_cmd_read slba=0, len=7, ctrl=0x0, dsmgmt=0, reftag=0)
dd-130 [000] ..... 910.419806: nvme_setup_cmd: nvme0: disk=nvme0n1, qid=1, cmdid=0, nsid=1, flags=0x0, meta=0x0, cmd=(nvme_cmd_read slba=8, len=7, ctrl=0x0, dsmgmt=0, reftag=0)
<idle>-0 [001] d.h1. 910.420486: irq_handler_entry: irq=28 name=nvme0q1
<idle>-0 [001] ..s1. 910.420822: nvme_complete_rq: nvme0: disk=nvme0n1, qid=1, cmdid=193, res=0x0, retries=0, flags=0x0, status=0x0
<idle>-0 [001] .Ns1. 910.421057: nvme_complete_rq: nvme0: disk=nvme0n1, qid=1, cmdid=0, res=0x0, retries=0, flags=0x0, status=0x0
kworker/1:1-35 [001] ..... 910.438166: workqueue_execute_start: work struct 000000001a0973fc: function nvme_lab_poll_work
```

本轮通过。QEMU 写入 A 的完成项后跳过通知，随后 B 的 MSI-X 触发驱动处理同一完成队列里的两条完成项。客体在 IRQ 入口后 0.336 ms 和 0.571 ms 分别记录 A、B 各一次成功完成。补扫工作在 B 完成后 17.109 ms 启动。

## 补扫先于 IRQ 的双读验收及复测

提前补扫配置为 100 ms。A、B 各发起一次 4 KiB 直读，使用同一条完成队列 QID 1。

- **补扫先到（A CID 1，B CID 194）**。QEMU 写入 A 的 CQE 后跳过 MSI-X。来宾的补扫 worker 处理 A，从命令准备到记录完成约 103.356 ms。B 随后提交，由正常 IRQ 处理。
- **IRQ 先到的复测（A CID 2，B CID 195）**。QEMU 同样写入 A 的 CQE 并跳过 MSI-X。B 的 MSI-X 触发 IRQ，驱动在这次 IRQ 中处理了 A、B 两条 CQE。IRQ 退出 2.721 ms 后，补扫回调启动。
- 两轮 A、B 的 `dd` 返回值均为 0，每个 CID 各有一条成功完成记录。验收覆盖两种先后顺序，实际执行窗口重叠仍待观察。
