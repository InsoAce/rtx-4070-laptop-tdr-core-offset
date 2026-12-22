# RTX 4070 Laptop 游戏黑屏、外屏无信号与 nvlddmkm 超时排查

**在这台机械革命极光 X 上，先打开狂暴模式，再把 GPU 核心频率偏移（Core Clock Offset）最终设为 `-200 MHz`，4K 游戏恢复了稳定。** 如果只记住一步，就记住切换性能模式后要读回偏移值。

本例为 Windows 11、RTX 4070 Laptop GPU 8 GB、外接 4K 160 Hz 显示器。多款游戏出现过画面冻结、外屏无信号、内屏黑屏，声音还持续一阵。有时驱动恢复后游戏闪退，有时必须重启。以下数据来自《白银之城》（Silver Palace，DX12）。

## 先看懂 −200 MHz

| 这台机器的状态 | 核心偏移 | 显存偏移 | 游戏负载下常见核心频率 |
|---|---:|---:|---:|
| 均衡模式默认 | 0 MHz | 0 MHz | 2415 MHz |
| 狂暴模式默认 | +100 MHz | +500 MHz | 2505 MHz |
| 均衡模式手动降频 | −200 MHz | 0 MHz | 2205 MHz |
| **狂暴模式手动降频** | **−200 MHz** | **+500 MHz** | **2205 MHz** |

从 +100 改到 −200，偏移值总共下降 **300 MHz**。如果工具显示的是相对默认频率的偏移，直接填 `-200`。如果它只能在当前值上加减，先确认起点，再按差值调整。实际频率随负载变化，2205 MHz 只是观察值。

表里的显存 +500 MHz 来自这台机器的狂暴预设。只调整核心即可，别照表给其他机器加显存频率。其他机型可以沿用平时的性能模式。

## 怎样做一次能比较的测试

1. **记录起点。** 保存工作，记下原来的性能模式、驱动版本、核心和显存偏移。已有黑屏记录时可以直接拿来对照，避免反复强制关机。
2. **先选模式。** 本例先在机械革命电竞控制台打开狂暴模式，等设置生效。用一个支持这张显卡的调频工具，例如 NVIDIA Inspector 或 MSI Afterburner。若调节项被厂商锁定，跳过这项测试。
3. **只调核心。** 找到 Core Clock 或 Base Clock Offset（MHz），把最终偏移设为 `-200`，点击 Apply。保留原有显存、电压和功耗设置。重新打开调频工具确认读数。首次测试建议手动应用，先观察稳定性和帧率。
4. **回到原来的游戏场景。** 保持分辨率、刷新率、画质和帧率上限一致。对比 30–60 分钟的正常游戏，记录有无闪退、黑屏、花屏以及驱动重置。若再度异常，先停止测试并恢复原值。
5. **检查覆盖。** 切换性能模式、重启或更新驱动后，再看一次偏移。本机还采用了可选的登录任务，每 10 秒读取一次，仅在核心偏移被覆盖时重新应用 −200 MHz。手动设置能保持时可以省略这一步。

**恢复方法**：先停用自己配置的自动应用任务或启动配置，再把核心偏移改回先前记下的数值并应用。若想恢复厂商模式默认值，可重新选择原模式并核对。降频可能影响帧率，本次没有采集 FPS。

## 怎样确认遇到了类似故障

按 `Win + R`，输入 `perfmon /rel` 打开可靠性监视器，查看故障时间附近的详细信息。在事件查看器的「Windows 日志 → 系统」中查找 `nvlddmkm`、`Display` 及事件 153，结合消息里的 TDR 和同一时刻的游戏报告判断。

- **LiveKernelEvent 117 / 0x117** 表示检测到显示驱动超时。Windows 会尝试恢复 GPU。
- **VIDEO_TDR_FAILURE / 0x116** 表示恢复失败等情况导致系统错误检查。屏幕失去信号时，可能看不到蓝屏画面。
- **Kernel-Power 41** 只说明上一次没有正常关机。单凭它无法判定电源故障。

微软文档：[TDR 机制](https://learn.microsoft.com/en-us/windows-hardware/drivers/display/timeout-detection-and-recovery) · [0x116](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x116---video-tdr-failure) · [0x117](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x117---video-tdr-timeout-detected)

有 NVIDIA 驱动命令行工具的用户，可以在终端运行以下命令，每秒记录实际频率、显存、温度和功耗。按 Ctrl+C 停止。偏移值仍需从调频工具确认。

```powershell
nvidia-smi --query-gpu=timestamp,clocks.gr,clocks.mem,utilization.gpu,memory.used,temperature.gpu,power.draw --format=csv -l 1 -f gpu-test.csv
```

## 为什么优先试这个

换线、把外屏降至 4K 60 Hz、重装驱动后仍有复现。一次出错前，显存占用约 6.6 GiB，核心约 2415 MHz。另一次 120 W 计算测试运行了 10 分钟，核心平均约 2266 MHz，校验通过。更高的功耗也可能对应更低的核心频率。

降频后，均衡模式下记录到连续约 64 分钟的 4K 160 Hz 游戏，显存占用最高约 7999 MiB，期间没有 GPU 超时。后来切回狂暴模式并维持核心 −200 MHz，显存频率升到 8501 MHz，游戏仍能稳定运行。在随后约一周的 Windows 日志里没有发现新的 NVIDIA TDR 事件。逐秒监测只覆盖部分时段。

这是单机排查案例。降低核心频率可能增加时序余量，也会改变功耗和电压调度。结果支持优先测试核心偏移，无法据此确认芯片老化、虚焊、显存损坏或排除供电和驱动因素。若默认设置下持续崩溃，建议保留错误时间和对照数据，联系厂商检测。

## English summary

**NVIDIA RTX 4070 Laptop GPU black screen, external monitor signal loss, game freeze or DX12 GPU crash.** On this MECHREVO laptop, select Turbo mode first, then set the **final GPU core clock offset to −200 MHz**. The factory Turbo preset started at +100 MHz, so the change was 300 MHz. Leave memory settings alone. Check the offset again after changing profiles or rebooting.

Compare the same game scene and settings. Check Windows Reliability Monitor for LiveKernelEvent 117 and Event Viewer for nvlddmkm Event ID 153 or VIDEO_TDR_FAILURE 0x116. To revert, disable automatic reapplication and restore your previous offset. This single-machine workaround does not establish a unique hardware cause.

**相关检索词**：机械革命极光 X、游戏本黑屏有声音、4K 外接显示器无信号、显卡掉驱动、游戏卡死闪退、白银之城、显卡核心降频、狂暴模式、nvlddmkm.sys、GPU Crash dump Triggered、TDR timeout、GPU underclock、RTX 4070 Mobile。
