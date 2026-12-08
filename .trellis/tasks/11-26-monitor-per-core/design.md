# 设计：监控面板 CPU/NPU 多核拆分显示

## 边界与数据流

```
设备                        Go 后端                              前端
/proc/stat (×2, 1 shell) → SampleCPUCores → MonitorSample ─┐
rknpu/load (1 shell)     → SampleNPULoads →   (event)      ├→ useMonitor → MonitorPanel
```

一次 `sampleOnce` 仍是 2 个并发 goroutine、2 次 adb 连接（与现状相同，满足 R7/AC6）。

## 1. CPU 采集与解析（internal/adb/monitor.go）

**为什么用 /proc/stat 而不是 top 的 per-CPU 块**：`/proc/stat` 的 `cpu0…cpuN` 行在所有 Android 内核上都存在、格式稳定；`top` 的 per-cpu 输出跨 toybox/procps 差异大且单帧给的是累计值，仍需差分。差分后**总体值顺带得到**（`cpu` 聚合行），无需再跑 `top`——adb 命令数反而减少。

- 新命令：`cat /proc/stat; sleep S; cat /proc/stat`（一条 `c.Shell`，内含 sleep）。
- `S` 由采样间隔推出：`S = clamp(interval/3, 100ms, 1s)`，保证 sleep 不会让 ticker 饿死（`StartMonitor` 把 S 传给 `sampleOnce`）。
- 解析 `parseProcStatDiff(a, b)`:
  - 每行 `cpu(\d*) user nice system idle iowait irq softirq steal guest guest_nice`（列数可变，按出现顺序取）。
  - `total = Σ所有列`，`idleAll = idle + iowait`，`busy = total - idleAll`。
  - 每核/总体使用率 = `100 * Δbusy / Δtotal`（Δtotal=0 时该核记为不可用），结果 `clampPct`。
  - 按 `cpuN` 数字索引对齐两帧；输出 `cores []float64`（升序、从 0 连续）+ `overall float64`（来自 `cpu` 聚合行；无聚合行时用核平均）。
- 失败兜底：`/proc/stat` 不可用时回退现有 `SampleCPU`（top 总体，cores=nil）。`parseTopCPU` 与其单测保留不动。
- 对外 API：`SampleCPUCores(ctx, serial, sleep time.Duration) (overall float64, cores []float64, err error)`；cores 可为 nil 而 overall 有效（兜底路径）。

## 2. NPU 采集与解析

- `SampleNPULoads(ctx, serial) (overall float64, cores []float64, err error)`：同一次 `cat /sys/kernel/debug/rknpu/load`。
- `parseNPULoads(raw)`：
  1. `Core(\d+)\s*:\s*(\d+(?:\.\d+)?)%?` 全部匹配 → `cores[i] = v`（按出现顺序，索引即捕获的 N）；`overall = avg(cores)`。
  2. 无 Core 标签但有百分比（如 `load: 42%`）→ `cores = nil`，`overall = maxInRange`（保持旧语义）。
  3. 单个裸数字 → 同上。
  4. 空/垃圾 → err。
- 旧 `SampleNPULoad`/`parseNPULoad`（max 语义）被新函数取代后删除，相关单测改造为新的按核断言。

## 3. 数据模型（internal/model/monitor.go）

```go
type MonitorSample struct {
    Ts       int64    `json:"ts"`
    CPU      *float64  `json:"cpu"`      // 总体（不变）
    CPUCores []float64 `json:"cpuCores,omitempty"` // 每核 0-100，索引=核号，nil=不可用
    NPU      *float64  `json:"npu"`      // 总体：NPU 语义由 max 改为核平均
    NPUCores []float64 `json:"npuCores,omitempty"`
}
```

- JSON 事件 `monitor:sample` 不变名，只是负载多两个可选数组——Wails 绑定会自动重生成（`frontend/bindings`）。
- `app_monitor.go sampleOnce`：CPU/NPU 两个 goroutine 分别填充标量+数组；解析失败维持 nil 语义（R4）。

## 4. 前端

### useMonitor.ts

```ts
interface MonitorSample {
  ts: number
  cpu: number | null
  cpuCores?: number[] | null
  npu: number | null
  npuCores?: number[] | null
}
```

- `MAX_SAMPLES` 缓冲与核数组无关（整帧入队，R6）。

### MonitorPanel.tsx（用户已选「每核迷你图网格」）

- `MonitorCharts` 结构变为两组：
  - CPU 组：现有大 Sparkline（总体）+ 其下 `.monitor-core-grid`，每格 `MiniSpark{ label: cpuN }`（复用 `buildSegments`，缩小 viewBox 高度，无网格线）。
  - NPU 组：同上，label `CoreN`。
- 核数量取**窗口内出现过的最大数组长度**（后一帧核数短时尾格补 null → 显示 `—`），不写死（R5）。数组全程缺失/为空 → 不渲染该网格（AC5）。
- 每格显示：核标签、最新值、迷你走势；最新值为 null 显示 `—`。
- tab chip 总体读数（App.tsx monitor-module-head）不变，无需改。

### style.css

- 新增 `.monitor-core-grid`（`display:grid; grid-template-columns:repeat(auto-fill,minmax(120px,1fr)); gap` 与现有 `--space-*` token 一致）、`.monitor-core-cell`、`.monitor-core-label/value/chart` 变体；复用 `--signal`/`--amber`、`mono`、现有 `monitor-grid` 配色。
- 布局：`.monitor-body` 内 CPU/NPU 两组各占一半高度，总体大曲线与核网格纵向堆叠；窗口窄时网格自动换行。

## 5. 权衡与兼容

- **总体 NPU 语义变化（max→avg）**：有意修正（max 会在单核任务时高估整体），在 PRD R2 已确认；UI 读数文案不变。
- **差分窗口（sleep S）vs 采样间隔**：S≈interval/3，窗口小噪声略高但响应快；200ms 极限间隔时 cadence≈interval+S，可接受。
- **不保留旧 max API**：无其他调用方（codegraph 确认仅 sampleOnce + 测试），删除避免双语义并存。
- **回滚点**：模型只加字段（前端可选读），单 commit 即可整体回退。

## 6. 测试策略

- `parseProcStatDiff`：合成 A/B 两帧（8 核），断言每核值、总体值、Δtotal=0 分支、缺列容错、核序乱序容错。
- `parseNPULoads`：真机 RK3588 样例（三核不同值 → cores 数组 + avg）、单百分比、裸数字、空/垃圾。
- 现有 procps/toybox `parseTopCPU` 测试保持绿（兜底路径未回归）。
