# MoonArenaPlan 0.2.0 终审自查（2026-11-29）

本次核对 GitHub 默认分支 `main` 上的 `513a01b` 和 Mooncakes 0.2.0。修订后的申报书所列功能均有实现及对应验证。验收结论以组委会公布的结果为准。

## 完成项与验证

| 完成项 | 复现入口 | 实际结果及范围 |
| --- | --- | --- |
| 静态多区缓冲区规划与独立布局核验 | `plan`、`layout`、`verify`，样例 `reuse.json`、`dma_banks.json`、`budget_failure.json` | 复用样例的高水位为 64 字节。双区样例按清单将两个缓冲区放入各自内存区。预算失败样例在交接步同时存活 128 字节，容量为 96 字节。 |
| 串行图生命周期 | `lifetimes examples/graph.json` | 实际得到输入、两个中间或输出缓冲区及一个单步 scratch 的 4 条存活区间。输入大小和执行顺序来自清单。 |
| 已记录调用点轨迹与 C 偏移导出 | `examples/trace_capture`、`trace`、`header`、`examples/c_replay` | C 数组程序记录 12 条事件，导出 3 条闭合存活区间。规划和头文件用于 48 字节数组的独立回放，主机样例的数据保持检查通过。C 头文件提供偏移、大小、对齐宏，内存区及其基址对齐由调用方提供。 |
| 有界精确可行性求解 | `exact examples/exact_alignment_kib.json` | 对同一合成输入，贪心布局高水位为 12 KiB，找到并核验了高水位为 9 KiB 的可行布局。精确模式限 12 个缓冲区、4 个内存区，候选检查上限可设为 1 至 1000000。结果为 `solved`、`infeasible` 或 `limit`，分别对应找到布局、穷举无解和达到搜索限额。 |
| 峰值解释与版本比较 | `explain`、`compare`，样例 `exact_alignment.json` 和 `regression_*.json` | 峰值解释给出当前布局每区最早达到峰值的时间步及活跃缓冲区。版本比较使用两份贪心布局，逐区核对高水位和活跃峰值。样例由 16 KiB 增至 32 KiB，默认未通过，明确允许增长 16384 字节后通过。候选布局超出声明容量时门禁失败。 |

## 本次复核

- 使用 moonc 0.10.16+b1a0e846e 及匹配的 core。重跑 `moon fmt --check`、`moon check --deny-warn`、`moon build --release --deny-warn`、`moon info`。命令均完成，生成接口无差异。
- native、JS、Wasm GC 各运行同一套 53 项测试，均通过。Windows 原生构建时，依赖 `moonbitlang/async` 的 C 文件出现一处 `EINVAL` 宏重定义告警，构建和测试完成。
- 重跑 200 个随机问题和对应的 200 个输入重排，以及 160 个独立枚举对照。可行性结果全部一致，其中 91 个可行、69 个不可行。已有脚本同时验证拒绝路径、版本门禁、轨迹导入与生成头文件后的 C 回放。
- 重编 TFLM 上游贪心规划器，使用固定版本源码与构建适配。三个对照的高水位分别为 64、128、256 字节，范围限于内存规划器算法。[参考来源及许可证](REFERENCES.md)
- 从独立目录安装 Mooncakes 0.2.0，运行精确求解、峰值解释、布局比较和轨迹导入 API，三个后端均通过。下载包中的 19 个 MoonBit 源文件及模块清单与受审仓库逐字节一致。[Mooncakes 0.2.0](https://mooncakes.io/docs/SongYZZZ/moon-arena-plan%400.2.0)
- GitHub 仓库公开，默认分支为 `main`。受审提交包含 13 次非空提交，其中 10 次涉及代码、测试或 CI，提交作者与仓库账号同为 SongYZZZ。工作区无受跟踪构建产物或缓存。[受审提交的 CI](https://github.com/SongYZZZ/moon-arena-plan/actions/runs/41294274723)
- 产品根许可证为 MIT。上游规划器及原 Apache-2.0 声明保留在本地忽略目录，用于对照，不随产品发布。发布基准统计为 2303 行有效 MoonBit，其中实现 1349 行、测试 954 行。[0.2.0 发布验证数据](verification.json)

## 申报与验收边界

[一页申报书](APPLICATION.md)保留所要求的八项信息和三个可复现的场景。项目交付范围以[本仓库 schema 1](../SPEC.md)为准。

内存结论限于调用者声明的静态资源和已记录的串行路径。最小占用优化、框架模型导入、异步 DMA 时序及板卡验证均在本次验收范围外。实验以主机样例和合成清单为输入，第三方采用情况无证据。公开查重结果见[检索记录](NOVELTY.md)。

赛事工程项按用户提供的当期要求和 `osc2026-guide` 核对。官方站点已列出十一月赛，截止日期按官方通知确认。[赛事官网](https://moonbitlang.github.io/Hackathon2026/)
