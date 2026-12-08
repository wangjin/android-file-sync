# 监控面板 CPU/NPU 多核拆分显示

## Goal

资源监控模块在保留 CPU / NPU 总体曲线的基础上，支持按**单个核心**拆分显示实时负载：
CPU 8 核（RK3588）与 NPU 3 核（Core0/1/2）各自看到独立的走势，不再被一个总体数字（CPU 平均、NPU 取 max）掩盖。

## Background / 现状

- 后端 `internal/adb/monitor.go`：
  - `SampleCPU` 跑一次 `top -bn1`，`parseTopCPU` 只产出一个总体百分比（RK3588 是 100*(1-idle/total)，已是核间平均）。
  - `SampleNPULoad` 读 `/sys/kernel/debug/rknpu/load`，节点本身已含 `Core0: x%, Core1: y%, Core2: z%`，但当前 `parseNPULoad` **只取 max**，丢弃各核明细。
- 数据模型 `internal/model/monitor.go`：`MonitorSample{ Ts, CPU *float64, NPU *float64 }`，每指标只有一个标量。
- 事件 `monitor:sample`（`app_monitor.go`）→ 前端 `useMonitor.ts` → `MonitorPanel.tsx` 两条 Sparkline（CPU/NPU）。
- 顶部 module bar 的 monitor tab chip 显示总体读数（`App.tsx` monitor-module-head）。

## Requirements

- R1 — CPU 多核：按核采集每核使用率（0–100），与总体值一起上报。每核使用率必须由**两次采样的差分**得出（单帧读的是累计 jiffies，不是瞬时值）。
- R2 — NPU 多核：解析 `rknpu/load` 的每个 `CoreN` 值并按核上报，同时保留一个总体值（各核平均；当前 max 语义不再作为总体）。
- R3 — 展示：保留 CPU、NPU 的总体大曲线；在总体曲线下方按核排列**迷你 Sparkline 网格**（cpu0…cpu7 / Core0…Core2），每格有核标签 + 当前数值 + 走势图（用户已选定「每核迷你图网格」方案）。
- R4 — 优雅降级：设备不支持某指标 / 节点缺失 / 解析失败时，该指标为 `null`，前端显示 `—`，不得整体崩溃或空白（沿用现有 best-effort 语义）。
- R5 — 兼容：核心数量不固定（不同 SoC）。前端按收到的核数组长度渲染，不写死 8 / 3。
- R6 — 数据保留：每核走势与总体一样，保留最近 `MAX_SAMPLES`（120）帧。
- R7 — 采样开销：CPU 差分需要两次读 `/proc/stat`。必须在**单个 adb shell 命令内**完成（一次连接、内含 sleep），不得额外多跑一次 `top`，避免拖慢 ticker 与增加设备负载。

## Non-Goals

- 不改采样间隔机制、不停用现有 `top` 总体解析作为总体值来源（除非差分方案能同时给出总体；见 design）。
- 不做按进程/线程 CPU、不做 GPU/内存维度。
- 不新增持久化 / 历史导出。

## Acceptance Criteria

- [ ] AC1 — CPU 总体曲线仍存在且数值语义与之前一致（核间平均）。
- [ ] AC2 — CPU 网格出现与设备核数一致的小图（RK3588 = 8），每格数值随负载变化、非恒 0 或恒等值（差分正确）。
- [ ] AC3 — NPU 网格显示各 Core，各自数值不再同步于 max（Core 空闲时显示 ~0，而非被其它核抬高）。
- [ ] AC4 — 总体 NPU 语义改为各核平均；某核缺失时该核为 null，其余核仍显示。
- [ ] AC5 — 非 RK3588 / 无 rknpu 节点的设备：NPU 网格隐藏或整体显示 `—`，CPU 网格仍正常。
- [ ] AC6 — 单次采样 adb 命令数不超过现有（CPU 1 次连接内含 sleep、NPU 1 次），ticker 不被饿死；`go test ./internal/adb` 通过且新增解析有单测覆盖。
- [ ] AC7 — 前端构建通过，无 TypeScript 报错。

## Notes / 待确认

- 每核 CPU 的数据来源倾向 `/proc/stat`（`cpu0..cpuN` 行差分），比解析 `top` 的 per-cpu 块更稳、跨设备通用；具体在 design.md 定稿。
