# 执行计划：监控面板 CPU/NPU 多核拆分显示

> 顺序执行；每阶段末有验证点。校验命令见文末。

## 阶段 1 — 后端解析与采集（internal/adb/monitor.go + monitor_test.go）

- [ ] 1.1 新增 `parseProcStatDiff(a, b string) (overall float64, cores []float64, ok bool)`：解析两帧 `/proc/stat`，按 `cpuN` 索引对齐，差分算每核与总体（设计 §1）。
- [ ] 1.2 新增 `SampleCPUCores(ctx, serial, sleep)`：单条 `Shell("cat /proc/stat; sleep S; cat /proc/stat")`；失败回退现有 `SampleCPU`（top 总体，cores=nil）。
- [ ] 1.3 新增 `parseNPULoads` / `SampleNPULoads`：按核数组 + 总体取平均（设计 §2）；删除旧 `SampleNPULoad`/`parseNPULoad`（调用方仅 sampleOnce 与测试）。
- [ ] 1.4 单测：`parseProcStatDiff` 合成两帧（含 8 核、Δtotal=0、缺列、乱序）；`parseNPULoads` 用真实 RK3588 样例改造旧测试。
- [ ] 验证：`go vet ./... && go test ./internal/adb`

## 阶段 2 — 数据模型与事件（internal/model/monitor.go, app_monitor.go）

- [ ] 2.1 `MonitorSample` 增加 `CPUCores/NPUCores []float64`（omitempty，设计 §3）。
- [ ] 2.2 `sampleOnce` 接入新 API，并把采样间隔传给 CPU 采样以推导 sleep。
- [ ] 验证：`go build ./...`

## 阶段 3 — 前端绑定与 hook

- [ ] 3.1 重新生成 Wails 绑定（`wails3 generate bindings` 或项目 Taskfile 中对应任务）。
- [ ] 3.2 `useMonitor.ts`：`MonitorSample` 增加可选 `cpuCores/npuCores`。
- [ ] 验证：`npx tsc --noEmit`（frontend 目录）

## 阶段 4 — UI（MonitorPanel.tsx, style.css）

- [ ] 4.1 抽出 `MiniSpark` 复用 `buildSegments`；CPU/NPU 各新增核网格（每格标签+当前值+迷你图）。
- [ ] 4.2 核数按窗口内最大数组长度对齐，缺失补 null；数组全缺 → 不渲染网格（R5/AC5）。
- [ ] 4.3 style.css 新增 `.monitor-core-grid` 等（设计 §4，复用现有 token 与配色）。
- [ ] 验证：`npm run build`（frontend）

## 阶段 5 — 真机验证（RK3588）

- [ ] 5.1 连接设备启动监控：CPU 8 小图数值随负载波动；NPU 三核各自独立、总体=平均。
- [ ] 5.2 拔掉 rknpu 节点设备/异常时 UI 显示 `—` 不崩溃。
- [ ] 5.3 采样 1s 间隔时面板刷新节奏正常（无饿死）。

## 回滚点

- 阶段 1–2 一个 commit（后端），阶段 3–4 一个 commit（前端）。任一阶段失败：`git checkout -- <files>` 回退该阶段，不影响既有总体监控。

## 验证命令汇总

```bash
go vet ./... && go test ./internal/adb
cd frontend && npx tsc --noEmit && npm run build
```
