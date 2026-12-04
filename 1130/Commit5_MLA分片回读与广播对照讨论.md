# Commit 5 讨论稿｜MLA 前缀回读该由一张卡广播，还是多张卡分片拼装？

**讨论结论。** 当 GLM-5.2 的历史前缀已被本地 HBM 淘汰、在主机 L1 仍有副本时，最大的首 token 收益来自用外部 KV 恢复前缀、减少重复计算。在此基础上，**每阶段 rank 0 完整回读后广播**和**各 TP rank 分片回读后 AllGather**都已经把主机读流量降为一份。分片的增量价值，是让多张卡分担这一份 H2D；代价是各卡要打包、集合通信、写回其他卡负责的块。因此，判断分片值不值得开，首先应与 rank 0 广播比较。

在双机 TP16/PP2 的 W5 热读中，10 RPS 时，广播到后续 `int32` 分片整栈的 TTFT P90 从 **3.215 s 降到 2.137 s**，完成吞吐均约 **9.56 req/s**。16 RPS 时，P90 从 **8.700 s 降到 5.224 s**，吞吐从 **12.388 升到 13.848 req/s**。这是相同用例的跨版本结果；同日只切换至早期分片路径时，16 RPS 的 P90 反而升到 **9.542 s**。两次结果共同解释了为什么这个提交既要改 PCIe 读法，也要改 NPU 上的拼装方式。[广播组 16 RPS 原件][C16] · [首版分片 16 RPS 原件][D16] · [后续整栈原件][clean5]

## 1. W5 怎样造成“APC 溢出”

这里的 APC 是 vLLM 的自动前缀缓存（Automatic Prefix Caching）。HBM 里的 KV 块会被后来的请求复用或淘汰。**溢出**指一段时间内要反复访问的前缀总量超过可驻留块数，服务仍正常运行。再次访问某个前缀时，本地 APC 覆盖的部分可直接用；余下部分有两种代价：原生 APC 重新做 prefill，接入 LMCache 后可以从主机 L1 恢复其仍然持有的完整 chunk。

| W5 用例 | 实际做法 |
| --- | --- |
| 环境 | 137 为 PP0、12 为 PP1。两台组成一个 GLM-5.2 W4A8 prefill 实例，每台 16 张 910B3，TP16/PP2、层数 41/37，EP、MTP1、APC、Bifrost 专家卸载开启。使用 dummy 权重跑真实服务；启用 LMCache 的组每台有独立的 480 GiB L1。 |
| 数据 | 合成 256 组独立 token ID 前缀。归档 manifest 记载前缀工作集 **1,835,008 token**，即每组 **7,168 token**。每条请求 **8,192 入、1 出**，另有 **1,024 token** 后缀。每个前缀恰好覆盖 14 个 512-token LMCache chunk。 |
| 为什么装不下 | AGY 在这套拓扑记录的 HBM KV 容量为 7,775 个引擎块 × 128 token = **995,200 token**。仅可复用前缀已约为该容量的 **1.84 倍**，尚有后缀和在途请求占块。因此热段同时容许 APC 命中与外部命中，不能把 384 条一律计为完整外部命中。 |
| 冷填 | 启用 LMCache 的脚本先请求清两端 L1，再以 **10 RPS 发 256 条**，每个前缀访问一次。各组均保留 APC。冷填计时单列。 |
| 热读 | 换用同前缀、重新生成后缀且已打乱前缀顺序的 `overflow_warm.jsonl`。先以 **10 RPS** 回放 384 条，再以 **16 RPS** 回放同一份 384 条；两档之间沿用缓存状态。两次各自计时，16 RPS 具有前一次热读的历史。 |
| 指标 | 客户端按固定间隔开环发送流式请求，seed 1732、temperature 0。脚本在发送时起表，收到首个含非空 `choices` 的流式返回时记录 TTFT；P90 取成功请求的第 90 百分位。完成吞吐为成功数除以整段墙钟时间，包含尾部排空。下表每个热读格均为 **384 成功 / 0 失败**。 |

两轮启动回执中的 workload 目录均指回 11 月 27 日原始数据。这里按该批数据的 manifest 取长度；W2/W3 单公共前缀的 7,373 token 是另一套输入。[用例清单][manifest] · [生成逻辑][generator] · [11 月 29 日回放脚本][run29] · [12 月 1 日回放脚本][run1] · [计时实现][client] · [AGY 容量与拓扑记录][agy27]

## 2. 同一个 W5，用不同基线看收益

| 回读路径与版本 | 10 RPS · TTFT P90 | 10 RPS · 完成 req/s | 16 RPS · TTFT P90 | 16 RPS · 完成 req/s |
| --- | ---: | ---: | ---: | ---: |
| 11/29 原生 APC，HBM 未命中部分重算 | 44,808.56 ms | 4.327 | 59,747.03 ms | 4.223 |
| 11/29 单主卡回读 + 广播，`clean10_lmcache` | 3,306.29 ms | 9.554 | 10,629.14 ms | 11.629 |
| **11/29 单主卡回读 + 广播**，Arm C，`1f274ade`，查询宽限 20 ms | **3,214.54 ms** | **9.562** | **8,700.47 ms** | **12.388** |
| **11/29 首版分片**，Arm D，`0389327a`，同一控制面，`uint8` 集合通信 | **2,303.01 ms** | **9.539** | **9,542.10 ms** | **12.053** |
| **12/01 连续平面 + `int32` 分片**，`clean5_opt`，LMCache `0771fd89` | **2,136.88 ms** | **9.569** | **5,223.56 ms** | **13.848** |

11 月 29 日从各臂 `summary.json` 取 `ttft_p90_ms`、`achieved_rps`；C、D 两组启动回执均确认 20 ms 宽限和相同的事件回收设置。12 月 1 日已合并提交、调整控制面并裁剪早期选项。当前讨论的 12 月 3 日提交为 `cae148f2`，增加了非对齐平面前置回退。本表中 12 月 1 日的跑分属于其前身。[四臂原件目录][arms] · [C 组配置][ccfg] · [D 组配置][dcfg] · [12 月 1 日版本与验收][report1]

**① 广播已经拿到了多少收益？** 10 RPS 下，原生 APC 到同日 Arm C，P90 从 44.81 s 降至 3.21 s，完成吞吐从 4.327 升至 9.562 req/s。这个差值包含外部 KV 命中、步内恢复、单主卡广播和控制面优化。11 月 27 日另一轮 W5 更直接展示了重复读取的代价：原版异步 16 卡全读 P90 **16.224 s**；仅改为步内恢复并保留 16 卡全读的组（还包括当轮交接修改）为 **20.426 s**；在后者之上改成单主卡回读 + 广播后降至 **3.121 s**。该轮 PP0/PP1 的 `worker.start_load_kv` 平均区间也由 **1,275.78 / 1,395.65 ms** 降至 **197.98 / 250.16 ms**。这是 worker 步内调用及等待时间，其中包含服务端排队等开销。[AGY 同轮消融表][agy27] · [11 月 27 日广播热读原件][earlybcast]

**② 广播换成分片，本身带来什么？** 最接近单变量的是 11 月 29 日 Arm C → D，`0389327a` 直接基于 `1f274ade`。10 RPS 的 P90 **下降 911.53 ms（28.4%）**，两臂完成速率均接近发压速率。16 RPS 的 P90 **上升 841.64 ms（9.7%）**，吞吐**下降 2.7%**。首版减少了单主卡的搬运负担，同时引入了每个 rank 的打包、`uint8` AllGather 和分页写回；高压结果把这些新增成本暴露出来。[广播 10 RPS][C10] · [分片 10 RPS][D10] · [广播 16 RPS][C16] · [分片 16 RPS][D16]

**③ 改成 `int32` 后，整栈达到什么水平？** 11 月 29 日广播 Arm C → 12 月 1 日分片整栈，10 RPS 的 P90 **下降 33.5%**，吞吐只增加 **0.007 req/s**；16 RPS 的 P90 **下降 40.0%**，吞吐从 **12.388 → 13.848 req/s（+11.8%）**。部分汇总引用的 **+36.2%** 使用了 **10.17 req/s** 作分母，与 P90 为 8,700.47 ms 的 Arm C 原件不匹配。若改以原生 APC 为分母，10 RPS 下 **44.81 / 2.14 = 20.97 倍**是 P90 延迟比，吞吐比为 **9.569 / 4.327 = 2.21 倍**；16 RPS 下分别为 **11.44 倍、3.28 倍**。这些是前缀溢出下整套方案相对原生 APC 的结果。[原生 APC 10 RPS][A10] · [原生 APC 16 RPS][A16] · [广播原件][C16] · [分片整栈原件][clean5]

## 3. 读放大从哪里来，两种优化分别省什么

这个模型在同一 PP 阶段内，各 TP rank 的 Attention 都需要同一份 MLA KV。本阶段只需在主机存一份，但计算前每张卡的分页 HBM 都要补齐。设某阶段本批真正需要从 L1 恢复的唯一载荷为 **Q**。图中数据量只统计主机 → 卡的 KV 载荷。

```mermaid
flowchart TB
    H["本阶段主机 L1 · 唯一 KV 为 Q"]
    H --> A["原版：16 张卡各读完整 Q"]
    A --> AA["主机共发 16Q；每卡已有完整 KV"]
    H --> B["单主卡：本地 rank 0 读完整 Q"]
    B --> BB["主机共发 Q；rank 0 在 TP 组内 broadcast"]
    H --> C["分片：按 chunk 分给各 TP rank"]
    C --> CC["主机共发 Q；有份额的卡并行 H2D"]
    CC --> CG["TP 组内 AllGather，按 block ID 写回其他卡的块"]
    BB --> READY["本阶段每张卡的 Attention 都能读取完整 KV"]
    CG --> READY
    AA --> READY
```

- **16 卡全读 → 任一单份方案。** 主机 H2D 从 16Q 降到 Q，节约 **93.75%**。12 月 2 日实测，8,192 token 完整外部命中时，137 阶段的 Q = **402,800,640 B**，16 卡全读合计约 **6.445 GB**；分片时每卡读一个 chunk，即 **25,175,040 B**。12 阶段层数不同，Q = **372,359,168 B**。两端的 AllGather 各自留在本机 TP 组内。早期“344 MiB”是另一份 7,168-token 回读的近似量；按 344 MiB 换算，16 份为 5,504 MiB，约 **5.38 GiB**。[逐请求字节对照][bytes] · [AGY 早期诊断][agy27]
- **单主卡 → 分片。** 两种路径都从主机读 Q。前者由本阶段的 TP rank 0 独自搬运（双机部署的全局 rank 0 和 16），其余卡等待广播；后者按批内全部请求的 chunk 总数 N，将 rank r 分配到连续区间 `[⌊rN/T⌋, ⌊(r+1)N/T⌋)`，T 为 TP 度。16 个 chunk 可每卡 1 个；只有 1 个 chunk 时，该实现由 rank 15 回读，其余卡仍参加 AllGather。W5 的一个完整外部前缀为 14 个 chunk，单请求独立成批时至多 14 卡有载荷。实际并行度取决于批内命中量。[分片实现][connector] · [短请求设备记录][h2d]
- **主机拷贝和用户时延。** 12 月 2 日的 16 卡锁页内存重放中，固定 1×8192，137 仅 KV 的全读 → 分片为 **31.67 → 2.40 ms**，12 为 **28.93 → 2.17 ms**。同输入真实服务 P90 为 **1,054.5 → 1,018.9 ms（−3.4%）**；同样合计 8,192 token 的 16×512 则为 **4,244.9 → 1,910.7 ms（−55.0%）**。这组基线是 **16 卡分别全读**。它说明节省的 PCIe 字节可逐笔核实，而 TTFT 还取决于排队、成批和计算。[同步重放、设备时间线及 168 对 168 请求][h2d]

## 4. Commit 5 如何把分片变成可用的快路径

```mermaid
flowchart TD
    A["外部前缀命中，调度器把请求排入本步"] --> B["start_load_kv：检查 MLA、TP、DCP、块组"]
    B -->|"分片开启且为单块组"| E["尝试将相邻视图合为二维平面，按行检查连续性和字节数"]
    E -->|"所有平面均可用 int32 视图"| C["各 rank 仅提交自己的 chunk；无份额的卡仍参与集合通信"]
    C --> D["当前流等待缓存进程的 IPC event；TP CPU 组汇总请求失败标记"]
    D -->|"成功请求的块"| F["按 int32 视图打包 → TP AllGather → 各平面 index_put_ 写回对端块"]
    E -->|"布局检查失败"| G["分片提交前：stage writer 读全量，再 broadcast"]
    B -->|"已选单读模式，配置为广播或有多块组"| G
    D -->|"某分片读失败"| X["全组登记该请求的 error_block_ids，按策略重算"]
    F --> Z["同一计算流随后执行 Attention"]
    G --> Z
```

**步内恢复怎样保证顺序。** `lmcache.mp.in_step_sync_retrieve` 开启且有待加载 token 时，`get_num_new_matched_tokens` 返回 `(need_to_load, False)`，请求在本步获调度。Worker 提交 retrieve，`future.wait_on_stream(current_stream)` 将远端完成事件插入当前流，再排集合通信和 Attention。主机仍可能等待缓存服务返回事件句柄；设备 DMA 完成由流依赖保证。这样可省去 `WAITING_FOR_REMOTE_KVS` 等待后续调度回访的往返，具体省下的步数和毫秒数随批次而变。[调度与 worker 入口][connector] · [Future 的等待语义][future]

**一个 chunk 对应一次主机读取。** 配置需同时满足步内恢复、MLA、TP > 1、DCP = 1，并启用 `lmcache.mp.mla_tp_sharded_retrieve` 或 `lmcache.mp.mla_tp_broadcast_retrieve`。此时 `single_mla_reader` 将缓存侧读者数设为 1，与“每个对象由一个读取者消费”的实际提交相配。广播由 writer 一卡提交全部范围；分片由不同 rank 各自提交不相交的范围。单读锁本身只负责记账，分工由 worker 实现。[读者计数与提交][adapter] · [读取分支][connector]

**为什么合并 plane。** 同层 MLA 每个 token 的压缩 KV（`kv_c`，示例宽 512）与位置编码 Key（`k_pe`，宽 64）在底层存储形如 `[C₀ | PE₀ | C₁ | PE₁ | …]`。单看 C 视图，跨 token 就要跳过 PE；两者合看才是连续字节。代码核对同一 storage、dtype、块数、行 stride 和偏移覆盖，确认每块的一整行恰好无重叠、无空洞后，用 `as_strided` 建立连续的 `[num_blocks, row_elements]` 视图。**零拷贝发生在建视图时**；后面仍要打包发送缓冲、执行集合通信并写回 HBM。[平面合并实现][connector] · [AGY 布局示意][agydiagram]

**为什么用 `int32`。** 在这套 910B3 软件栈的首版 profile 中，AGY 记录到 `uint8` 通信的 `allgatherAicpuKernel` 累计 **706.6 ms**，以及 `int8` 写回的 `ScatterUpdateAiCPU` 累计 **396.2 ms**。跨步长的切片也会引入慢速逐元素写回；各类布局的具体内核要看 trace。每个连续平面的行字节数能被 4 整除时，`view(torch.int32)` 将四个原始字节视作一个通信字，保留 BF16、INT8 等载荷的位模式。所有 rank 以相同大小的缓冲执行 HCCL AllGather，然后按有效 peer 槽和目标 block ID，在**每轮、每个平面**执行 `index_put_(…, accumulate=False)`，每轮每卡最多取 8 个块。AGY 的单层写回微测为 **0.7007 → 0.0669 ms（10.5 倍）**。AGY 将这条整数通信路径称为 HCCL 的硬件 SDMA 快路径。现有记录能定位旧路径的 AI-CPU 慢核，并量出新整栈的时延；**392 GB/s** 是材料中的互联规格，W5 尚缺按实际通信字节和设备时间计算的 HCCS 带宽。[AGY 实验记录][agymem] · [慢核取数脚本][kernels] · [910B3 写回微测][scatter]

**提前回退与失败传播。** 多 block group，或任一平面不满足连续二维且每行字节数为 4 的倍数时，先选定单主卡完整回读 + TP 广播，再提交 H2D。若在分片提交后才发现布局不合格，writer 手里只会有自己的那一片，无法广播出完整 KV。分片读取中发生的请求级失败通过 TP CPU 组 `all_reduce` 汇总，整组登记该请求的失败块，并跳过其拼装，交由配置的 `recompute` 策略处理。成功请求跳过 APC 已覆盖的块、去重目标块，且只写其他 rank 负责的有效行。[前置检查与失败分支][connector] · [包含间隙平面和故障注入的测试][tests]

### 提交内逐文件修改

`cae148f2` · `perf(mp): add in-step stream-ordered and 16-rank sharded MLA TP retrieve`。2026-12-03，共 **+1,360 / −15** 行，其中两个生产文件 **+629 / −15** 行。

| 文件 | 增 / 删 | 讨论时值得看的位置 |
| --- | ---: | --- |
| [lmcache_mp_connector.py][connector] | +519 / −9 | `get_num_new_matched_tokens` 决定本步恢复；`start_load_kv` 选路径；`_get_coalesced_kv_planes` 验布局；`_sharded_tp_allgather_retrieve` 负责切分、拼装和错误聚合；`_broadcast_retrieved_blocks_tp` 保留单主卡路径。 |
| [vllm_multi_process_adapter.py][adapter] | +110 / −6 | `ParallelStrategy.num_kv_readers` 计算读者数；`batched_submit_retrieve_requests(sync_on_stream=True)` 提交后插入流依赖，通过 `_sync_retrieve_inflight` 保持 future/event 存活并登记失败。 |
| [test_pp_bubble_opt.py][tests] | +730 / 0 | 覆盖流顺序、单读者、相邻视图与有间隙视图、分片范围、按位写回、单 rank 失败传播，以及前置广播回退。 |
| [test_native_pp_connector.py][fixture] | +1 / 0 | 给已有测试 fixture 补入 `os`，以便加载使用环境变量的 connector。 |

正确性有两个独立读数。AGY 的**单卡写回**微测枚举了全部 65,536 种 16 位模式（含 sNaN），按原始字节核验目标行；它检查的是 `index_put_` 的位保真。12 月 1 日的**整模**比较中，8/8 个样本的文本、top-5 token 集合及排序一致，40 个 logprob 中 20 个逐位相同，最大绝对差 **1.62×10⁻⁵**。同轮 W5 结束时，两侧服务均记录到 4,864 个对象，读锁和写锁计数均为 0。[全比特微测脚本][bits] · [C6 整模读数][report1] · [W5 双端状态][clean5]

## 5. 哪些场景能沿用这个结论

| 场景 | 数据与判断 |
| --- | --- |
| 前缀溢出且主机 L1 有可复用 KV | W5 直接覆盖。12/04 在另一个含 STORE 改动的 A3p 整栈上，热段也实际新增约 **199 万外部命中 token/档**，10 / 16 RPS 的 P90 为 **2.220 / 4.162 s**。该轮每档重置缓存并独立冷填，可用于确认外部回读确实发生，比较广播增量仍用第 2 节。[12/04 计数与结果][dec4] |
| 没有可复用前缀的冷填 | 11/29 W5 冷填 256 条时，APC、广播 Arm C、首版分片 Arm D 的完成吞吐分别为 **3.275、3.233、3.227 req/s**。此时每个前缀首次出现，主要耗时是 prefill 和写入。[同轮原件目录][arms] |
| 前缀已在 HBM，只有新后缀需要持续 STORE | 12/03 的 W3（单公共前缀、4,000 条、20 RPS）中，原生 APC / clean5 的全量 Mean 为 **1,623.39 / 2,025.73 ms**，P90 为 **2,071.53 / 2,501.74 ms**，P90 多约 **430 ms**。限后台 STORE 算子核数、事件管理和元数据打包属于另一路优化，分片回读帮不到零额外命中的请求。[W3 同夜对照][w3] |
| PP1 或另一种 MLA 模型 | 分片逻辑使用本阶段的 TP group，入口无 PP > 1 条件；单机 TP16/PP1 在满足相同 MLA 布局与读者条件时可走同一机制。本文能给出量化收益的 W5 来自 **GLM-5.2、TP16/PP2、dummy 权重**。单机 PP1 的广播对 `int32` 分片同负载 A/B，以及 DeepSeek-V3 的对应数据，仍待实测。[启用条件][connector] |

12 月 1 日还有三项整栈参照。W1 全冷 8K、400 条 @ 20 RPS 的原生 APC / clean5 吞吐为 **3.271 / 3.246 req/s**。W2 单公共前缀、5,000 条 @ 10 RPS 时，clean5 的全量 P90 为 **1,931.67 ms**。混合 prefill + decode 的 128 条请求（每条输出 64 token，8 RPS）中，clean5 的 TPOT P50 / P99 为 **545.32 / 549.01 ms**。三项均可作为整栈运行情况的参照；要量出其中的分片贡献，还需要对应的广播对照。[整栈验证记录][report1]

**讨论中还差的一组关键数字**是同一 `cae148f2`、同一服务配置下，单主卡广播与最终 `int32` 分片在 W5 的直接差值。最有解释力的比较，是两臂都启用步内恢复，固定查询宽限、权重、池和同一组输入，各自独立冷填，再同时看外部命中 token、主机 H2D 字节、TP 拼装时间、P90 和完成吞吐。这样可以量出分片相对广播的净收益，也能检验 PP1 能否复现 PP2 的幅度。

[manifest]: ../output/05_当前环境与实验准备/20261127_0400_137与12_PP空泡与正收益验证/m137/workloads/workload_manifest.json
[generator]: ../workspace/pp_bubble_suite/gen_workloads.py
[run29]: ../workspace/pp_bubble_suite/run_clean10_bench.sh
[run1]: ../workspace/pp_bubble_suite/run_clean5_tonight.sh
[client]: ../workspace/pp_bubble_suite/replay_and_profile.py
[agy27]: ../workspace/results/20261127_PP空泡实测诊断与LMCache正收益突破报告.md
[earlybcast]: ../output/05_当前环境与实验准备/20261127_0400_137与12_PP空泡与正收益验证/m137/runs/group_e_mla_hccs_bcast/bench_overflow_warm/summary.json
[arms]: ../output/05_当前环境与实验准备/20261129_0400_137与12_纯净基线与空泡优化/m137/runs/
[A10]: ../output/05_当前环境与实验准备/20261129_0400_137与12_纯净基线与空泡优化/m137/runs/native_apc/bench/w5_overflow256_warm10/summary.json
[A16]: ../output/05_当前环境与实验准备/20261129_0400_137与12_纯净基线与空泡优化/m137/runs/native_apc/bench/w5_overflow256_warm16/summary.json
[C10]: ../output/05_当前环境与实验准备/20261129_0400_137与12_纯净基线与空泡优化/m137/runs/opt1_control/bench/w5_overflow256_warm10/summary.json
[C16]: ../output/05_当前环境与实验准备/20261129_0400_137与12_纯净基线与空泡优化/m137/runs/opt1_control/bench/w5_overflow256_warm16/summary.json
[D10]: ../output/05_当前环境与实验准备/20261129_0400_137与12_纯净基线与空泡优化/m137/runs/opt2_sharded/bench/w5_overflow256_warm10/summary.json
[D16]: ../output/05_当前环境与实验准备/20261129_0400_137与12_纯净基线与空泡优化/m137/runs/opt2_sharded/bench/w5_overflow256_warm16/summary.json
[ccfg]: ../workspace/drafts/dsh/KS-20261129-0400/stage-06b-arm-c-control-opt/stage-result.json
[dcfg]: ../workspace/drafts/dsh/KS-20261129-0400/stage-07b-arm-d-sharded-retrieve/stage-result.json
[clean5]: ../workspace/results/20261201_0722_clean5_verification/evidence_summary.json
[report1]: ../workspace/results/20261201_0722_clean5_verification/20261201_0722_5Commit真机验证报告.md
[bytes]: ../workspace/drafts/dsh/KS-20261202-0400-H2D/analysis/comparison.json
[h2d]: ../workspace/drafts/dsh/KS-20261202-0400-H2D/final-report.md
[agymem]: ../workspace/memory.md
[agydiagram]: <C:/Users/luv_l/.gemini/antigravity/brain/2f4df809-1607-46aa-b1b0-b2af5210f1e2/mla_coalesce_explainer.html>
[kernels]: <C:/Users/luv_l/.gemini/antigravity/brain/2f4df809-1607-46aa-b1b0-b2af5210f1e2/scratch/inspect_opt2_kernels.py>
[scatter]: <C:/Users/luv_l/.gemini/antigravity/brain/2f4df809-1607-46aa-b1b0-b2af5210f1e2/scratch/bench_npu_scatter.py>
[bits]: <C:/Users/luv_l/.gemini/antigravity/brain/2f4df809-1607-46aa-b1b0-b2af5210f1e2/scratch/verify_int_index_put.py>
[connector]: ../repos/lmcache-agy-latest-20261127/lmcache/integration/vllm/lmcache_mp_connector.py
[adapter]: ../repos/lmcache-agy-latest-20261127/lmcache/integration/vllm/vllm_multi_process_adapter.py
[future]: ../repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/futures.py
[tests]: ../repos/lmcache-agy-latest-20261127/tests/standalone/test_pp_bubble_opt.py
[fixture]: ../repos/lmcache-agy-latest-20261127/tests/unit/test_native_pp_connector.py
[dec4]: ../workspace/results/20261204_0000_137与12/双任务验收报告.md
[w3]: ../workspace/results/20261203_0400_w3_profiling/20261203_W3异步Store劣化毫秒级Profiling与消融报告.md
