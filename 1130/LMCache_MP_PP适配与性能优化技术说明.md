# LMCache Multiprocess (MP) 模式下的 Pipeline Parallelism 适配与性能优化技术说明

## 1. 背景与修改总览

### 1.1 目标部署架构与场景特征

本文档梳理当前分支上针对大模型分布式推理接入 `LMCache` Multiprocess (`MP`) 模式所完成的全部代码修改。目标运行环境的核心特征如下：

- 并行拓扑：双节点 32 张 `Ascend 910B3` NPU，采用 `TP = 16, PP = 2`（跨机 Pipeline Parallelism，如 `Node 0` 承载前 41 层、`Node 1` 承载后 37 层），开启 `EP`、投机解码（`MTP = 1`）与 vLLM 原生 `Prefix Caching (APC)`。
- 注意力与权重形态：模型采用 `MLA (Multi-head Latent Attention)` 架构（同一 `PP Stage` 内 16 个 `TP Rank` 的压缩 KV Cache 内容完全一致），同时开启专家权重的 Host Pinned Memory Offload（依赖各 `NUMA` 节点充足的本地空闲物理内存进行高速 `PCIe H2D` 传输）。
- 缓存服务架构：采用 Stage-Local `MPCacheServer` 部署模式，即每个节点独立运行一个本地 `MPCacheServer` 进程（单机配置 `480 GiB` Host Pinned Memory 作为 L1 Cache，`chunk_size = 512`），通过设备 IPC 句柄与本机 16 个 `vLLM Worker` 交互；引擎侧通过 `MultiConnector` 同时挂载 P/D 传输连接器（如 `MooncakeConnectorV1`）与本地缓存连接器（`LMCacheMPConnector`）。

### 1.2 分支演进与全栈 Commit 总表

经过代码解耦与职责拆分，原有跨仓库插件补丁已全部内聚回 `LMCache` 核心层，`LMCache-Ascend` 与 `vllm-ascend` 两个硬件适配仓库保持 0 行自定义业务改动。全栈改动收敛为 `LMCache` 5 笔正交 Commit + `vLLM` 1 笔配套 Commit（共计 6 笔 Commit）：

| 功能域 | 所属仓库 | 分支 Commit (`3e11e108` / `568afb3` 基底) | 上游 `dev` 独立单提分支对照 | 一句话核心修改提炼 | 与 `PP` 的关系分类 |
| --- | :---: | --- | --- | --- | --- |
| 域 1：连接器兼容与 Stage-Local PP 适配 | `LMCache` | Commit 1: `5cfaab3d`<br>`fix(mp): support MultiConnector handshake and STORE block allocation` | `fix/mp-multiconnector-compat` (`2b9b6fe7`) | 兼容 `MultiConnector` 在 `PP > 1` 下的跨连接器握手广播，并在非主加载器场景下为 Writer 补齐初始 `block_ids` | 握手部分属 `PP` 专属适配；块号补齐属 `MultiConnector` 通用修复 |
| 域 1：连接器兼容与 Stage-Local PP 适配 | `LMCache` | Commit 2: `cfe3fe2f`<br>`feat(mp): add stage-local PP adaptation and pinned NPU block IDs` | — | 实现 Stage-Local `PP` 两阶段注册与基于层签名的 `cache_namespace` 隔离、将 `delay_free_blocks` 严格绑定至实际调度的 `STORE` 请求、在 `NpuCacheContext` 中通过 `Pinned Host Memory` 异步下发 `block_ids` | 拓扑注册属 `PP` 专属适配；`block_ids` 锁页与延迟释放属通用缺陷（被 `PP` 放大） |
| 域 2：Host 锁页内存管理 | `LMCache` | Commit 3: `4e2421aa` | `feat/l1-numa-sharded-allocator` (`6646b8fb`, `PR #7039`) | 新增基于各 `NUMA` 节点 `MemFree` 空闲水位的均衡分片锁页内存分配器 `NumaShardedPinnedAllocator`，并在释放时切回原分配 `Device Context` | 多 `NUMA` 硬件通用优化（与 `PP` 无关，双机下两阶段叠加） |
| 域 3：Scheduler 控制面 Lookup 优化 | `LMCache` | Commit 4: `9f6064b9`<br>`perf(mp): optimize scheduler lookup with inline hit replies and bounded step grace` | — | 新增 `lookup_with_result` 单次 RPC 内联返回 L1 命中数、可选的单步有界 `Lookup` 等待超时（`lookup_grace_ms`）与首超时熔断，闭环抢占/取消/部分超时下的服务端读锁释放 | 通用控制面优化（原劣势被跨机 `PP` 流水线空泡急剧放大） |
| 域 3：Scheduler 控制面 Lookup 优化 | `vLLM` | Commit 6: `e5ef1168`<br>`perf(v1): admit incoming ADD requests while waiting on model execution` | — | `EngineCore` 在等待模型前向执行结果期间每 `2 ms` 轮询一次输入队列接纳新 `ADD` 请求，使 `Lookup` RPC 与 NPU 前向计算重叠执行 | 通用调度重叠优化（原劣势被 `PP` 跨步空泡放大） |
| 域 4：Worker 数据面 Retrieve 优化 | `LMCache` | Commit 5: `cae148f2`<br>`perf(mp): add in-step stream-ordered and 16-rank sharded MLA TP retrieve` | — | 实现 `start_load_kv` 步内基于 `Device Stream Event` 的同步加载（绕过 `WAITING_FOR_REMOTE_KVS` 跨步挂起），并将 MLA `Retrieve` 升级为 16 卡分片并行 `PCIe H2D` + 连续平面 `int32` `AllGather` + 向量化 `index_put_` | 步内同步属通用优化（被 `PP` 队列屏障放大）；分片拉取属 MLA `TP` 通用优化 |

---

## 2. 架构专题：哪些修改属于 `PP` 专属，哪些是通用问题被 `PP` 放大？

对外汇报或向上游提交 PR 时，最容易混淆的问题是“这些修改究竟是不是只为跨机 `PP` 特制的”。从底层执行机制出发，上述 6 笔 Commit 中的技术点可以严格划分为以下三类：

```mermaid
flowchart LR
    Root["全栈 6 笔 Commit 技术点分类"] --> CatA["第一类：纯 PP > 1 拓扑与协议适配<br/>(PP = 1 单机不涉及)"]
    Root --> CatB["第二类：通用架构缺陷 (PP = 1 同样存在)<br/>但在跨机 PP = 2 流水线下劣势被成倍放大"]
    Root --> CatC["第三类：硬件拓扑与连接器通用修复<br/>(与 PP 无直接耦合)"]

    CatA --> A1["Stage-Local PP 两阶段注册与就绪校验<br/>(register_pp_kv_cache / get_pp_stage_status)"]
    CatA --> A2["基于层列表与张量布局的 SHA-256<br/>cache_namespace 隔离 (防非对称切分冲突)"]
    CatA --> A3["MultiConnector PP 握手空操作兼容<br/>与多 Server 命中块数 min() 聚合"]

    CatB --> B1["NpuCacheContext.stage_block_ids 锁页下发<br/>单机即引发亲和线程阻塞雪崩，PP 双端同步放大"]
    CatB --> B2["lookup_with_result 单次 RPC + 前向期轮询入队<br/>+ lookup_grace_ms：消除跨机延迟触发的 PP 空微批"]
    CatB --> B3["in_step_sync_retrieve 步内流同步加载<br/>消除 WAITING_FOR_REMOTE_KVS 造成的 PP 断流"]
    CatB --> B4["delay_free_blocks 精确绑定 STORE 与 ZMQ 错误帧"]

    CatC --> C1["NumaShardedPinnedAllocator (PR #7039)<br/>解决单机 8-NUMA 大锁页池挤占专家权重内存与 507899"]
    CatC --> C2["MLA 16 卡分片 PCIe H2D + int32 SDMA AllGather<br/>消除 TP=16 下的 16 倍 PCIe 读放大与 AI-CPU 退化"]
    CatC --> C3["MultiConnector 非主加载器初始 block_ids 恢复"]
```

### 2.1 第一类：纯 `PP > 1` 拓扑与协议适配（仅多阶段流水并行涉及）

上游原生 `LMCacheMPConnector` 默认假设整个推理实例只连接单个 `MPCacheServer`（或按 TP 全局切分），在 `PP > 1` 且多节点部署时直接抛出初始化异常。以下三项修改专为打通分布式 `PP` 拓扑而设计：

1. Stage-Local `PP` 拓扑映射与两阶段注册（Commit 2）：在跨机 `PP = 2` 下，设备 IPC 显存句柄无法跨物理机共享，因此每个节点必须运行独立的本机 `MPCacheServer`。修改后，`Worker` 按所在 `pp_rank` 就近注册到本机 Server，且在 MLA 模式下令每个 Stage 内部保持 `kv_world_size = 1`（仅 Stage 首卡 `tp_rank == 0` 负责写入，同 Stage 16 张卡共享读取）；`Scheduler` 则同时连接两台 Server，待每台 Server 确认 16 个 `TP Rank` 全部注册就绪（`get_pp_stage_status`）后再进入服务态，并在每次 `Lookup` 时对各 Stage 返回的命中长度取最小值 `min()`，以及在各 Stage 命中不一致时主动释放超出部分的读锁。
2. 基于层签名的确定性 `cache_namespace` 隔离（Commit 2）：生产环境中常采用非对称 `PP` 层切分（例如 `GLM-5.2` 共 78 层切分为 `41 + 37` 层）。若仅以 `model_name` 作为缓存键前缀，不同切分策略或不同 Stage 的 KV 数据在共享存储或重连时会发生键冲突。通过引入 `PPStageProfile`，将 `(base_model_name, pp_size, pp_rank, tp_size, layer_names, layout_json)` 计算 SHA-256 摘要生成独立的 `cache_namespace`，从协议层杜绝跨阶段或跨切分方案的数据混用。
3. `MultiConnector` 下的 `PP` 握手透传兼容（Commit 1）：vLLM 在 `PP > 1` 且挂载 `MultiConnector` 时，会将兄弟连接器（如负责 P/D 分离传输的 `MooncakeConnectorV1`）的握手元数据广播给所有子连接器调用 `set_xfer_handshake_metadata_pp_aware`。基类默认抛出 `NotImplementedError`，在 `LMCacheMPConnector` 中覆写为空操作即可在不改动兄弟连接器负载的前提下放行启动。

### 2.2 第二类：通用架构缺陷（`PP = 1` 单机同样存在），但在 `PP = 2` 下劣势被显著放大

这类改动本身完全通用（`PP = 1` 单机部署同样直接受益），但由于跨机 `PP = 2` 存在跨网络通信延迟、双阶段串联木桶效应以及流水线微批队列（`batch_queue`）空泡惩罚，原本在单机上看似只有几毫秒至几十毫秒的缺陷，在 `PP = 2` 高并发下会被成倍放大：

| 通用技术问题 | 单机 `PP = 1` 下的原始表现 | 跨机 `PP = 2` 下的放大机制与后果 | 对应通用修复方案 |
| --- | --- | --- | --- |
| 昇腾 `stage_block_ids` 使用 `Pageable Memory` 下发块索引 | 在 CUDA 上小尺寸分页内存 `copy_(non_blocking=True)` 会走驱动内部 staging 缓冲保持异步；但在昇腾 `torch_npu` 上会退化为同步 `Stream Synchronize`，等待整条 NPU 流（含 Worker 前向计算 `200~500 ms`）排空。由于 `MPCacheServer.store` 标记了 `requires_client_affinity=True`，同一实例请求在单线程串行处理，超过 `3 RPS` 单机即出现 ZMQ 队列排队雪崩。 | `PP = 2` 下每条请求需在 `Node 0` 和 `Node 1` 两台 Server 各自阻塞一次，且 `Scheduler` 必须等两端 RPC 全部响应才能推进调度，双端串行积压互相传导，导致 20 RPS 下端到端 TTFT P90 雪崩至 `40.44 s`。 | 在 `NpuCacheContext.stage_block_ids` 中调用 `.pin_memory(device="npu")` 转为锁页内存异步 DMA，单次耗时从 `185~593 ms` 降至 `≤ 0.16 ms`（单机与多机昇腾通用）。 |
| `Lookup` 需两轮 RPC 往返 + `EngineCore` 前向期不消费新请求 + `0 μs` 纯非阻塞轮询 | 单机 `PP = 1` 走本机 Loopback，单次 ZMQ 仅 `0.1~0.2 ms`；但 `LOOKUP` + `QUERY_PREFETCH_STATUS` 仍需跨两个调度步，且 `EngineCore` 等待前向完成期间阻塞在 `shm_broadcast` 队列上不触发新请求 `on_new_request`，前向刚结束时扎堆发 `Lookup` 容易晚于当步 `schedule()`。 | ① 跨机 `PP = 2` 访问远端 `Node 1` 需走物理网卡 TCP，RTT 升至 `0.3~1.5 ms`，两轮往返耗时翻倍，极易错过 `fut.query()` 的 `0 μs` 检查；<br/>② 在 `PP = 2` 的 `step_with_batch_queue` 机制下，只要当步 `check_lookup_result` 因回包在途返回 `None`，调度器就会向流水线塞入 `0-token` 空微批（Pipeline Bubble），白白浪费整拍跨机流水槽位（`40~100 ms`）。 | ① `EngineCore` 前向等待期每 `2 ms` 轮询输入队列提前触发 `Lookup`（`e5ef1168`）；<br/>② `lookup_with_result` 单次 RPC 内联返回 L1 命中数（`9f6064b9`）；<br/>③ 提供可选单步有界等待预算 `lookup_grace_ms` 与首超时熔断（`9f6064b9`）。 |
| 命中缓存后进入 `WAITING_FOR_REMOTE_KVS` 跨步异步等待 | 单机 `PP = 1` 返回 `load_kv_async = True` 会将请求挂起，至少跨越 2 个调度步收集完 Worker `get_finished` 回执后才重新分配计算块，增加额外的调度周期开销，且各 TP 卡无法在步内对齐执行集合通信。 | 在 `PP = 2` 双微批流水线下，请求进出 `WAITING_FOR_REMOTE_KVS` 会频繁打断两阶段流水线的连续满载供给，叠加两阶段延迟使空泡翻倍。 | 新增 `in_step_sync_retrieve`：当步直接排入计算，在 `start_load_kv` 内通过 `fut.wait_on_stream(current_stream)` 由硬件流事件保证“先完成 H2D 再执行 Attention”，消除跨步挂起（`cae148f2`）。 |
| 未区分请求是否实际下发 `STORE` 即一律置 `delay_free_blocks = True` | 单机 `PP = 1` 下，全缓存命中（无需 `STORE`）或中途抢占的请求仍被延迟释放显存块，造成无谓的 HBM 块滞留。 | `PP = 2` 下单步周期更长、在途批次翻倍，显存块滞留会更快挤占高负载下的可用 KV 块水位。 | 仅当 `tracker.store_scheduled == True` 时才启用延迟释放，并通过 `_delay_free_req_ids` 精确对账（`cfe3fe2f`）。 |

### 2.3 第三类：与 `PP` 无关的硬件拓扑、注意力架构与连接器通用优化

1. 8-NUMA 大容量锁页内存均衡分配与设备上下文安全释放（Commit 3，`PR #7039`）：完全由多 `NUMA` 服务器架构与昇腾 `CANN` 驱动特性决定。在 8 个 `NUMA` 节点的鲲鹏 + 910B3 服务器上，默认的连续锁页内存池会将 `480 GiB` 集中分配在前几个 `NUMA` 节点上，耗尽其 `MemFree` 空闲水位，迫使内核驱动 `/dev/davinci_manager` 将模型的专家卸载权重跨 `NUMA` 节点远端分配，导致单机 `H2D` 带宽减半、冷算力直接腰斩（从 `3.30 RPS` 跌至 `1.63 RPS`）；同时在多卡环境下释放锁页内存若未切回原分配 `Device Context`，退出时会触发 `aclrtFreeHost failed: 507899`。该修复对单机 `PP = 1` 与多机 `PP > 1` 完全一致。
2. MLA 模型的 16 卡分片 `PCIe H2D` 与 `int32` `AllGather` 拼装（Commit 5）：完全针对 `MLA` 在高 `TP` 度（如 `TP = 16`）下的通用数据面瓶颈。原生实现让同机 16 个 `TP Worker` 各自通过 `PCIe` 从 `MPCacheServer` 重复拉取同一份完整 MLA KV（`16×` 读放大）；而在昇腾 NPU 上，若直接对 `uint8` 字节张量调用 `HCCL all_gather` 或对非连续的 `(kv_c, k_pe)` 切片视图调用 `index_copy_`，算子会回退至极慢的 `AI-CPU` 执行。通过“16 卡各拉 `1/16` 分片跑满 16 条 `PCIe` + 合并连续 2D Plane + `int32` 视图走硬件 `SDMA` `AllGather` + 向量化 `index_put_`”，无论是单机 `TP = 16, PP = 1` 还是双机 `TP = 16, PP = 2` 均可获得同等数量级的吞吐提升。

---

## 3. 按功能域与 Commit 的逐笔深度解析

以下按代码栈依赖顺序，逐笔列出全部 6 个 Commit 的核心提炼、问题根因、设计实现与逐文件修改明细。

---

### 3.1 Commit 1 (`LMCache` `5cfaab3d` / 独立 `dev` 分支 `2b9b6fe7`)：`MultiConnector` 握手兼容与 Writer 块索引恢复

- Commit 标题：`fix(mp): support MultiConnector handshake and STORE block allocation`
- 规模：1 个生产文件，1 个测试文件（`+102 / -0` 行；独立 `dev` 分支 `2b9b6fe7` 含独立单测共 `+234 / -1` 行）
- 核心修改提炼：
  1. 在 `LMCacheMPConnector` 中将 `set_xfer_handshake_metadata_pp_aware` 实现为安全空操作（No-op），解决 `MultiConnector` 在 `PP > 1` 启动阶段向所有子连接器广播 P/D 握手元数据时触发基类异常退出的问题；
  2. 在 `_process_new_requests` 中，当 `MultiConnector` 未选中 LMCache 作为当前请求的加载器而传入空块表时，从 `new_request.block_ids` 恢复初始分配的块号，确保请求计算完成后仍能正常执行 `STORE`。

#### 问题成因与解决机制
在生产部署中，Prefill 实例通常使用 `MultiConnector` 同时挂载 `MooncakeConnectorV1`（用于跨节点 P→D KV 传输）和 `LMCacheMPConnector`（用于本机二级前缀缓存）。此时存在两处兼容性阻断：
1. 启动期握手冲突（`PP > 1` 专属）：`PP > 1` 时，`MultiConnector` 会收集 `MooncakeConnectorV1` 的握手信息并调用每个子连接器的 `set_xfer_handshake_metadata_pp_aware`。由于 `LMCacheMPConnector` 通过自身的 ZMQ RPC 完成注册而非对等握手，继承自基类的默认实现直接报错中断启动。覆写为空操作并且不消费字典内容，即可安全透传给兄弟连接器。
2. 运行期非主加载器丢块（`MultiConnector` 通用）：当某条新请求在 `Lookup` 阶段未命中 LMCache（因而未被 `MultiConnector` 选为异步 Loader）时，`MultiConnector` 在 `update_state_after_alloc` 阶段会向非选中的连接器传入空的 `KVCacheBlocks`，导致 `request_tracker.allocated_block_ids` 为空；待前向计算完成准备将新算出的 KV 写入 LMCache 时，因找不到对应的 GPU 物理块号而漏写或越界。在 `_process_new_requests` 中检查到块表为空时直接从 `SchedulerOutput` 的 `new_request.block_ids` 补齐，即可闭环读写职责分离场景。

#### Commit 内逐文件修改表

| 文件路径 | 行数变化 | 修改的类 / 方法 | 具体修改说明 |
| --- | :---: | --- | --- |
| [lmcache_mp_connector.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/integration/vllm/lmcache_mp_connector.py) | `+20 / -0` | `LMCacheMPConnector.set_xfer_handshake_metadata_pp_aware`<br>`LMCacheMPConnector._process_new_requests` | ① 新增 `set_xfer_handshake_metadata_pp_aware` 返回 `None`，不修改传入的 `metadata`；<br/>② 在遍历 `scheduler_output.scheduled_new_reqs` 时，若 `request_tracker.allocated_block_ids` 为空且 `new_request.block_ids` 非空，调用 `append_block_ids` 补录物理块 ID。 |
| [test_minimal_cpu.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/tests/ks/test_minimal_cpu.py) | `+82 / -0` | 单元测试用例 | 覆盖 `MultiConnector` 下的 `PP` 握手透传不报错、不污染兄弟连接器元数据，以及空块分配后新请求的 `STORE` 块列表恢复验证。 |

---

### 3.2 Commit 2 (`LMCache` `cfe3fe2f`)：Stage-Local `PP` 分布式适配、授权 `STORE` 延迟放块与昇腾 `block_ids` 锁页异步下发

- Commit 标题：`feat(mp): add stage-local PP adaptation and pinned NPU block IDs`
- 规模：10 个生产文件，3 个设计/部署文档，8 个测试文件（共 `+2784 / -115` 行，其中生产代码约 `+1073 / -100` 行）
- 核心修改提炼：
  1. 建立 Stage-Local `PP` 架构（每个 `PP Stage` 绑定一台本机 `MPCacheServer`），新增 `register_pp_kv_cache` / `get_pp_stage_status` 两阶段全员就绪注册协议与基于层签名的 SHA-256 `cache_namespace`；
  2. 在 `LMCacheMPRequestTracker` 中引入 `store_scheduled` 标记与 `_delay_free_req_ids` 集合，使 vLLM 的异步延迟释放（`delay_free_blocks`）严格限制在实际下发过 `STORE` 的请求上；在 ZMQ 传输层补齐结构化异常错误帧，避免初始化异常时客户端盲等 `300 s` 超时；
  3. 在昇腾平台类 `NpuCacheContext` 中覆写 `stage_block_ids()`，通过 `.pin_memory(device="npu")` 将块索引转为锁页内存后再执行异步 `H2D` 拷贝，彻底消除昇腾 `Pageable Memory` 触发的隐式流同步与服务端队列雪崩。

#### 问题成因与解决机制
1. Stage-Local `PP` 拓扑与命名空间（`PP > 1` 核心适配）：
   - 原版 `ParallelStrategy` 将 `len(server_urls) == 2` 解释为跨两台 Server 切分 `TP`，导致 `kv_world_size` 与读锁份数计算错误。新引入 `pp_stage_local=True` 模式后，各 Stage 在逻辑上作为独立的完整缓存单元（MLA 下 `kv_world_size = 1`，仅阶段首卡 `is_kv_writer = True` 写入，`num_kv_readers = tp_size`）；Worker 自动路由至本机 `server_urls[pp_rank]`，Scheduler 连接全部 Stage Server。
   - 新增 `pp_layout.py`，Worker 注册时上报实际 KV 层名列表与张量布局描述，Server 校验同 Stage 内所有 `TP Rank` 布局一致并生成带 SHA-256 签名的 `cache_namespace`；Scheduler 启动时轮询 `get_pp_stage_status` 直至双端 16 卡全部注册齐备，拿到权威的 `cache_namespace` 作为后续请求的 `model_name` 键空间。
2. 精确绑定 `delay_free_blocks` 与 ZMQ 快速失败（通用可靠性修复）：
   - 原版 `request_finished()` 只要连接器具备写权限（`_can_store == True`）就无条件返回 `delay_free = True`，导致全缓存命中（无需 `STORE`）的请求也在 vLLM 中无故滞留显存块。修改后仅在调度器实际生成了 `STORE` 元数据（`tracker.store_scheduled = True`）时才延迟放块，并通过 `LMCacheMPConnectorMetadata.delay_free_req_ids` 传递给 Worker 在 `get_finished()` 中过滤核销。
   - 原版 `MessageQueueServer` 在执行同步注册 Handler 抛异常时未向客户端回传消息，导致客户端卡死至 `mq_timeout (300 s)`。新增 `b"lmcache.pp.error.v1"` 序列化错误帧后，服务端异常可在毫秒级原样抛回客户端。
3. `NpuCacheContext.stage_block_ids` 锁页异步 `H2D`（通用昇腾关键性能修复）：
   - `MPCacheServer` 在每次 `store` / `retrieve` 时需把几百字节的 `gpu_block_ids` 拷贝至 NPU 预分配缓冲区。基类 `BaseCacheContext.stage_block_ids()` 直接对 `array('q')` 使用 `torch.frombuffer`（普通分页内存）并调用 `copy_(..., non_blocking=True)`。在 `torch_npu` 下，未锁页源指针会强制执行流同步，阻塞持有 `requires_client_affinity=True` 的服务端线程长达 `185 ~ 593 ms`。直接在 `NpuCacheContext` 子类中增加 `.pin_memory(device="npu")`，既对 CUDA/CPU 基类零影响，又无需在 `LMCache-Ascend` 维护跨仓猴子补丁，单机与多机昇腾环境同步受益。

#### Commit 内逐文件修改表

| 文件路径 | 行数变化 | 修改的类 / 方法 | 具体修改说明 |
| --- | :---: | --- | --- |
| [pp_layout.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/pp_layout.py) | `+235 / -0` | `PPStageLocator`, `PPRegistrationInfo`, `PPStageProfile`, `PPStageStatus` | 新增模块：定义 Stage-Local `PP` 注册协议数据结构，并基于模型名、并行度、有序层名与张量布局计算确定性 SHA-256 `cache_namespace`。 |
| [lmcache_driven_transfer.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/modules/lmcache_driven_transfer.py) | `+276 / -50` | `LMCacheDrivenTransferModule.register_pp_kv_cache`<br>`get_pp_stage_status` | 服务端新增 `PP` 阶段注册与状态查询 RPC：校验同 Stage 各 `TP Rank` 拓扑与层结构一致性、支持同槽位重启幂等重注册、管理 `layout_desc_registry` 生命周期。 |
| [vllm_multi_process_adapter.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/integration/vllm/vllm_multi_process_adapter.py) | `+172 / -30` | `ParallelStrategy`<br>`LMCacheMPSchedulerAdapter._initialize_pp_stage_profiles`<br>`LMCacheMPWorkerAdapter` | ① 扩展 `ParallelStrategy` 支持 `pp_stage_local`；<br/>② Scheduler 启动时轮询全部 Stage 就绪状态并绑定各自 `_server_model_names[url] = cache_namespace`；<br/>③ Worker 按 `pp_rank` 选择本机 Server URL 并调用 `register_pp`。 |
| [lmcache_mp_connector.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/integration/vllm/lmcache_mp_connector.py) | `+143 / -19` | `normalize_pp_server_urls`, `build_pp_stage_locators`<br>`request_finished`, `get_finished` | ① 解析并校验 `PP` 模式下的多 `server_urls` 映射；<br/>② 将 `delay_free` 条件收敛为 `tracker.store_scheduled`，并通过 `_delay_free_req_ids` 在 `start_load_kv` 与 `get_finished` 间精确核销。 |
| [lmcache_mp_metadata.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/integration/vllm/lmcache_mp_metadata.py) | `+5 / -0` | `LMCacheMPRequestTracker`<br>`LMCacheMPConnectorMetadata` | 新增 `store_scheduled: bool = False` 与 `delay_free_req_ids: set[str]` 字段。 |
| [worker_transfer.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/transfer_context/worker_transfer.py) | `+54 / -0` | `LMCacheDrivenTransferContext.register_pp` | 客户端封装 `register_pp_kv_cache` 调用并校验服务端返回的 `PPRegistrationAck`。 |
| [base.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/transport/base.py) / [lmcache_driven_service.proto](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/transport/grpc_impl/protos/lmcache_driven_service.proto) | `+93 / -0` | `RequestClient` 协议与 Protobuf 定义 | 在 ZMQ / gRPC 抽象传输接口与 `.proto` 文件中同步声明 `register_pp_kv_cache` 与 `get_pp_stage_status`。 |
| [mq.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/transport/zmq_impl/mq.py) | `+51 / -1` | `MessageQueueServer`, `MessageQueueClient` | 捕获服务端请求处理异常并编码为 `b"lmcache.pp.error.v1"` 错误帧返回，客户端解包后立即抛出带服务端上下文的 `RuntimeError` / `ValueError`。 |
| [cache_context.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/platform/devices/npu/cache_context.py) | `+44 / -0` | `NpuCacheContext.stage_block_ids` | 覆写昇腾块索引下发路径：`torch.frombuffer(flat, dtype=torch.long).pin_memory(device="npu")` 后执行 `copy_(..., non_blocking=True)`。 |
| 设计文档与测试（11 个文件） | `+1711 / -15` | `pp_stage_local.md` 及 8 个测试套件 | 补充架构文档与覆盖注册冲突、ZMQ 错误透传、延迟放块契约及 `NpuCacheContext` 锁页行为的单元测试。 |

#### 实测效果
- `NpuCacheContext.stage_block_ids` 锁页改造后，单次块索引下发耗时由 `185 ~ 593 ms` 降至 `≤ 0.16 ms`；在 4000 条 90% 公共前缀 @ 20 RPS 压测下，端到端 TTFT P90 由队列雪崩态的 `40.44 s` 降至 `5.79 s`（提速 `6.98×`）。

---

### 3.3 Commit 3 (`LMCache` `4e2421aa` / 上游 `PR #7039` 分支 `6646b8fb`)：`NUMA` 感知的均衡分片锁页内存分配器

- Commit 标题：`[Feat][MP] Opt-in NUMA-aware sharded L1 pinned memory allocator`
- 规模：集成栈 `4e2421aa` 共 7 个文件（`+1270 / -4` 行）；基于最新 `origin/dev` 对齐检视意见后的 `6646b8fb` 共 15 个文件（`+1733 / -16` 行）
- 核心修改提炼：
  1. 新增可选开启的 `--l1-numa-sharding`（`NumaShardedPinnedAllocator` + `numa_shard_planner.py`），读取宿主机各 `NUMA` 节点实时 `MemFree` 空闲内存，按水位均衡算法（Water-Filling）将 `480 GiB` L1 锁页内存均匀切分绑定至 8 个 `NUMA` 节点，消除单段大内存池耗尽前序 `NUMA` 节点导致的专家权重跨 `NUMA` 溢出；
  2. 在分片销毁释放时，通过 `torch_dev.synchronize(_owner_dev)` 与 `torch_dev.set_device(_owner_dev)` 显式切回分配该分片时的所属 `Device Context` 再调用 `free_pinned_ptr`，消除昇腾多卡环境下退出时报 `aclrtFreeHost failed: 507899` 的问题；
  3. 在最新单提分支 `6646b8fb` 中，进一步将 `NumaShardedPinnedAllocator` 从继承 `LazyMemoryAllocator` 改为直接继承抽象基类 `MemoryAllocatorInterface`，并通过类属性 `uses_native_pinned_dma: ClassVar[bool] = True` 统一标识原生指针异步 DMA 能力，满足里氏替换原则（LSP）。

#### 问题成因与解决机制
在 8 `NUMA` 节点（单机 `1.5 TiB` RAM + 16 张 910B3）服务器上同时开启 `480 GiB` L1 Cache 与模型专家权重 Host Offload 时，原版 `LazyMemoryAllocator` 分配单一连续虚拟地址段，Linux 页分配与锁页操作会优先填满前几个 `NUMA` 节点，使其 `MemFree` 跌破 `< 55 GiB`。昇腾内核驱动 `/dev/davinci_manager` 在分配专家卸载权重时若发现本卡直连 `NUMA` 节点 `MemFree` 不足，就会跨片溢出到远端 `NUMA` 节点分配，导致推理期专家权重 `H2D` 延迟翻倍、整模冷启动吞吐腰斩。

`numa_shard_planner.py` 自动探测当前进程 `cpuset` 可见的 `NUMA` 节点及各节点 `/sys/devices/system/node/node*/meminfo` 中的真实 `MemFree`，优先在空闲内存充裕的节点上分配并使分配后各节点的剩余 `MemFree` 水位趋于齐平（例如双机 8 个 `NUMA` 节点各分配 `60 GiB` 后，每节点均稳定保留 `116 ~ 240 GiB` 空闲内存），同时对要求单一连续缓冲区的 `GDS / CuFile` 等功能在启动期做显式互斥校验。

#### Commit 内逐文件修改表（以集成栈 `4e2421aa` 为基准，括号内标注 `6646b8fb` 演进项）

| 文件路径 | 行数变化 | 修改的类 / 方法 | 具体修改说明 |
| --- | :---: | --- | --- |
| [numa_shard_planner.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/memory_allocators/numa_shard_planner.py) | `+258 / -0` | `NumaNodeInfo`, `ShardPlan`, `plan_numa_shards` | 新增规划器：探测可见 `NUMA` 节点与 NPU 亲和关系，基于 `MemFree` 计算使各节点剩余空闲内存最均衡的分片大小方案。 |
| [numa_sharded_pinned_allocator.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py) | `+396 / -0` | `NumaShardedPinnedAllocator` | 新增多 `NUMA` 分片锁页分配器：每个分片独立持有 `AddressManager` 并调用 `alloc_pinned_numa_ptr` 绑定节点；分配时轮询分片，释放时按分片归组并在原 `_owner_dev` 上同步销毁。（`6646b8fb` 改为直接实现 `MemoryAllocatorInterface` 并声明 `uses_native_pinned_dma = True`）。 |
| [config.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/distributed/config.py) | `+107 / -1` | `L1MemoryManagerConfig`<br>`validate_l1_numa_sharding_compatibility` | 新增 `--l1-numa-sharding` CLI 参数与 `LMCACHE_L1_NUMA_SHARDING` 环境变量，并校验与非 `lazy` 模式或 `GDS` 等连续缓冲特性的兼容性。 |
| [l1_memory_manager.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/distributed/memory_manager/l1_memory_manager.py) | `+22 / -3` | `L1MemoryManager` | 在启用 `use_numa_sharding` 时构建 `NumaShardedPinnedAllocator`，多段非连续模式下 `get_l1_memory_desc()` 返回 `None`。 |
| [server.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/server.py) / [http_server.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/http_server.py) | `+13 / -0` | `run_cache_server`, `run_http_server` | 服务启动入口调用分片配置合法性校验。（`6646b8fb` 另在 `gpu_ops.py`、`blend/retrieve.py`、`qstore.py` 中用 `uses_native_pinned_dma()` 替换硬编码的 `isinstance(..., LazyMemoryAllocator)`）。 |
| [test_numa_sharded_pinned_allocator.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/tests/v1/memory_allocators/test_numa_sharded_pinned_allocator.py) | `+474 / -0` | 单元测试套件 | 覆盖非均匀 `MemFree` 水位均衡、跨分片批量分配与释放、中途分配失败回滚、互斥参数拦截及销毁时设备上下文切换。 |

#### 实测效果
- 双机各起 `480 GiB` L1 锁页池后，400 条全冷 8K Prefill 吞吐从 `NUMA` 失衡态的 `1.63 RPS` 恢复至 `3.26 ~ 3.30 RPS`（与不开 LMCache 的原生基线 `3.27 RPS` 完全持平）；满载写入 `14,000+` 个对象后发送 `SIGTERM` 退出，双端日志 `0` 条 `507899` / `aclrtFreeHost` 错误。

---

### 3.4 Commit 4 (`LMCache` `9f6064b9`) 与 Commit 6 (`vLLM` `e5ef1168`)：Scheduler 控制面 `Lookup` 协同优化

这两笔分别位于 `LMCache` 与 `vLLM` 的提交共同解决高并发下控制面 `Lookup` 的延迟隐藏与跨机流水线空泡问题，在逻辑上互为补充。

#### 3.4.1 `LMCache` Commit 4 (`9f6064b9`)：单次 RPC 内联返回命中数、单步有界等待与异常锁闭环
- Commit 标题：`perf(mp): optimize scheduler lookup with inline hit replies and bounded step grace`
- 规模：6 个生产文件，3 个测试文件（共 `+1518 / -52` 行，其中生产代码 `+409 / -52` 行；已在 `12-03` 移除旧版复杂的影子状态机，实现大幅精简）
- 核心修改提炼：
  1. 新增 `lookup_with_result` RPC 接口与能力协商（`LOOKUP_RESULT_CAPABILITY`）：当命中数据已在内存 L1 就绪时，首次 RPC 直接返回命中 chunk 数，将原版 `LOOKUP` + `QUERY_PREFETCH_STATUS` 两轮跨机往返压缩为 1 轮往返（Single-RTT）；若遇到慢速 L2 异步预取尚未完成则返回 `None`，无缝回退至原有轮询协议；
  2. 新增可选的单步共享有界等待预算 `lookup_grace_ms`（默认 `0.0` 完全关闭，仅在 `nonblocking_lookup_status=True` 下生效）：允许同一调度步内的请求共享最多几毫秒的回包等待窗口以吸收跨机网卡传输抖动，避免因差几百微秒未回包而向 `PP` 流水线推入 `0-token` 空微批；任一请求超时立即触发当前步熔断（Circuit Breaker），绝不叠加拖慢调度主循环；
  3. 修复多类异常边界下的服务端读锁泄漏：包括多台 `PP` Server 部分响应超时时释放快端已加的读锁、早期取消（Abort）请求在清理本地状态前先排空在途 `Lookup` 并清理服务端残留 `_prefetch_jobs`、以及被抢占（`PREEMPTED`）请求遭遇异步加载失败时稳定转入 `BYPASS_LMCACHE` 本地重算而不死循环重查。

| 文件路径 | 行数变化 | 修改的类 / 方法 | 具体修改说明 |
| --- | :---: | --- | --- |
| [vllm_multi_process_adapter.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/integration/vllm/vllm_multi_process_adapter.py) | `+291 / -35` | `LMCacheMPSchedulerAdapter`<br>`_maybe_wait_lookup_future`, `check_lookup_result`, `abort_lookup_and_free_locks` | ① 启动握手探测 `LOOKUP_RESULT_CAPABILITY`，支持时调用 `lookup_with_result`；<br/>② 实现基于 `step_id` 的单步共享超时预算 `lookup_grace_ms` 与首次超时单步熔断；<br/>③ 消费非内联 ACK 异常、在多服部分超时时主动释放快服读锁，并新增 `abort_lookup_and_free_locks` 处理在途取消。 |
| [lmcache_mp_connector.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/integration/vllm/lmcache_mp_connector.py) | `+73 / -15` | `LMCacheMPConnector`<br>`get_num_new_matched_tokens`, `_get_or_create_request_tracker`, `request_finished` | ① 维护极简递增步号 `_sched_step_id` 传入 `check_lookup_result`（`lookup_grace_ms=0` 时零额外开销）；<br/>② 保护 `PREEMPTED` 状态下的异步加载失败回退 `BYPASS_LMCACHE`；<br/>③ 修正早期取消时的清理顺序，确保先释放服务端读锁再移除本地 Tracker。 |
| [lookup.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/modules/lookup.py) | `+34 / -0` | `LookupModule.lookup_with_result`<br>`LookupModule.end_session` | ① 新增 `lookup_with_result` Handler，若 L1 查询当场完成则直接返回命中块数；<br/>② `end_session` 时弹出未消费的 `_prefetch_jobs` 并释放其持有的读锁与 `l1_owners`。 |
| [server.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/server.py) / [custom_types.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/custom_types.py) / [base.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/v1/multiprocess/transport/base.py) | `+11 / -2` | 协议常量与 RPC 声明 | 定义并注册宣告 `LOOKUP_RESULT_CAPABILITY = "lookup_with_result"`，在 `RequestClient` 中声明对应 RPC 方法。 |
| [test_pp_inline_lookup.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/tests/standalone/test_pp_inline_lookup.py) / [test_pp_bubble_opt.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/tests/standalone/test_pp_bubble_opt.py) | `+1109 / -0` | 单元测试套件 | 验证内联返回与 L2 回退、单步共享预算与首超时熔断、阻塞模式互斥、多服部分超时放锁、抢占失败回退及客户端强断零锁残留。 |

#### 3.4.2 `vLLM` Commit 6 (`e5ef1168`)：`EngineCore` 模型执行等待期轮询输入队列重叠 `Lookup`
- Commit 标题：`perf(v1): admit incoming ADD requests while waiting on model execution`
- 规模：3 个生产文件（`+55 / -0` 行，通过环境变量 `KS_LMCACHE_ADMIT_DURING_MODEL_WAIT=1` 按需开启，默认完全保持原生行为）
- 核心修改提炼：在 `EngineCore` 阻塞等待 Worker 返回前向推理结果的空闲窗口（每步长达 `300 ~ 550 ms`）内，每 `2 ms` 非破坏性地检查一次输入队列，提前按 FIFO 顺序接纳新到达的 `ADD` 请求进入 `waiting` 队列并触发 `on_new_request`，使跨进程/跨机 `Lookup` RPC 完全隐藏在上一批请求的 NPU 计算时间内。

| 文件路径 | 行数变化 | 修改的类 / 方法 | 具体修改说明 |
| --- | :---: | --- | --- |
| [shm_broadcast.py](file:///C:/Users/luv_l/.gemini/antigravity/brain/e4b3b007-5478-434a-829a-6c0e2fcad9cb/scratch/pr_repos/vllm/vllm/distributed/device_communicators/shm_broadcast.py) | `+23 / -0` | `MessageQueue.wait_readable_servicing` | 在共享内存广播队列阻塞读取前，支持以 `2 ms` 间隔非消费探测就绪状态，并在每次未就绪间隙执行一次外部传入的 `on_wait` 回调。 |
| [core.py](file:///C:/Users/luv_l/.gemini/antigravity/brain/e4b3b007-5478-434a-829a-6c0e2fcad9cb/scratch/pr_repos/vllm/vllm/v1/engine/core.py) | `+29 / -0` | `EngineCore._admit_next_generation_request` | 当开关启用时注册 `on_model_wait` 回调：仅窥探并消费队头的普通生成请求（`ADD`），登记入 `Scheduler` 并立即触发 `KVConnector.on_new_request` 发出异步 `Lookup`；若队头为 `ABORT` 等控制消息则立即停止，严格保持队列因果顺序。 |
| [multiproc_executor.py](file:///C:/Users/luv_l/.gemini/antigravity/brain/e4b3b007-5478-434a-829a-6c0e2fcad9cb/scratch/pr_repos/vllm/vllm/v1/executor/multiproc_executor.py) | `+3 / -0` | `MultiprocExecutor` | 在等待 Worker 输出队列前接入 `wait_readable_servicing(self.on_model_wait, deadline)`。 |

#### 控制面协同实测效果
- 4000 条 90% 公共前缀 @ 20 RPS 逐项单变量消融：
  1. 引入 `lookup_with_result` 单次 RPC 后，TTFT P90 由 `5.79 s` 降至 `3.32 s`（`-42.7%`）；
  2. 叠加 `vLLM` 前向等待期输入队列轮询后，TTFT P90 进一步由 `3.32 s` 降至 `2.77 s`（`-554 ms` / `-16.7%`）；
  3. 叠加 `lookup_grace_ms = 20.0` 后，在 256 前缀 HBM 溢出 @ 16 RPS 高压下 TTFT P90 再降 `-1,928.7 ms`（`-18.1%`），同时在 `out=64` @ 8 RPS 的在线多步 Decode 压测中 `TPOT` P99-P50 极差仅为 `3.69 ms`（`0.67%`），客户端强断 4 路流式请求 5s 后双端残留读/写锁均为 `0`。

---

### 3.5 Commit 5 (`LMCache` `cae148f2`)：Worker 数据面步内流同步加载与 16 卡分片 MLA `PCIe + HCCL` 并行读取

- Commit 标题：`perf(mp): add in-step stream-ordered and 16-rank sharded MLA TP retrieve`
- 规模：2 个生产文件，2 个测试文件（共 `+1360 / -15` 行，其中生产代码 `+629 / -15` 行；含 `12-03` 最新合入的非对齐平面前置回退保护）
- 核心修改提炼：
  1. 新增 `in_step_sync_retrieve`：命中外部缓存的请求不再进入 `WAITING_FOR_REMOTE_KVS` 跨步挂起，而是当步直接进入计算批次，在 `start_load_kv` 中通过 `DeviceMessagingFuture.wait_on_stream(current_stream)` 用设备流事件保证 `H2D` 完成后再执行本步 Attention；
  2. 针对 MLA 各 `TP Rank` KV 完全一致的特性，将每 Stage 读锁缩减为单份（`single_mla_reader = True`），彻底消除原版 16 个 Worker 重复拉取 16 份相同 KV 造成的 `16×` PCIe 带宽放大；
  3. 实现 `mla_tp_sharded_retrieve`：将待读取的唯一 KV chunk 均匀切分给同 Stage 的 16 个 `TP Rank` 并行走 16 条 `PCIe` 拉取 `1/16` 分片，随后将相邻连续的 MLA KV Plane 零拷贝合并为 2D 连续张量，重解释为 `torch.int32` 调用 `tp_group.all_gather`（走昇腾原生硬件 `SDMA` 跑满 `392 GB/s` HCCS 环网，规避 `uint8` 触发的慢速 `AI-CPU` 退化），最后通过向量化 `index_put_` 一次性写入分页显存；对非连续或非 4 字节对齐的特殊布局自动在分片前安全回退至 Stage 首卡拉取 + TP `broadcast`。

#### 问题成因与解决机制
在 `GLM-5.2` / `DeepSeek-V3` 等 MLA 模型（`TP = 16`）发生 HBM 容量溢出、需要高频从主机 L1 Cache 拉取历史前缀（`Retrieve`）时，原版数据面存在三层叠加瓶颈：
1. 跨步调度空泡：原版异步加载将请求置于 `WAITING_FOR_REMOTE_KVS`，至少损失 2 个调度步才能恢复执行，且导致同一步内 16 个 `TP Worker` 无法对齐发起集合通信。改为步内 `wait_on_stream` 后，CPU 主线程无需 `synchronize` 阻塞等待，直接在计算流上建立跨进程 `IPC Event` 依赖，天然支持紧接其后的 `TP` 集合分发。
2. 单卡 PCIe 瓶颈 vs 16 倍重复传输：原版 `num_kv_readers = 16` 让 16 张卡各自走 PCIe 拉取完整的 `344 MiB` KV（单请求总传输膨胀至 `5.5 GiB`，`MPCacheServer` 单批耗时高达 `1.3 ~ 1.4 s`）。若改为只让 `Rank 0` 拉取再广播，虽然消除了重复传输，但其余 15 张卡的 `PCIe` 通道闲置，仍受限于单卡 `PCIe` 带宽。通过按唯一 chunk 轮询分片让 16 张卡各拉 `1/16`，可同时聚合整机 16 条 `PCIe` 带宽，且每个缓存块在服务端仍严格只消费 1 把读锁。
3. 昇腾算子落入慢速 `AI-CPU` 的硬件陷阱：
   - 在昇腾 `HCCL` 中，若直接对 `torch.uint8` 张量调用 `all_gather`，底层会回退至 `allgatherAicpuKernel`（软件核搬运，延迟高一个数量级）；将其按 4 字节对齐重解释为 `torch.int32`（纯按位搬运，对 `BF16`、`FP16`、`INT8` 及任意 `NaN` 比特模式 100% 逐位无损），即可走满硬件 `SDMA` 高速通道。
   - MLA 的 `kv_c` 与 `k_pe` 通常是切分在同一块底层分页显存上的相邻非连续视图，直接逐视图调 `index_copy_` 同样会触发慢速分散写。`_get_coalesced_kv_planes()` 自动检测底层存储指针与 stride 连续性，将其合并为单个连续 2D 平面 `[num_blocks, row_words]` 后调用一次向量化 `index_put_`，在 910B3 上将单层写回耗时从 `0.7007 ms` 压缩至 `0.0669 ms`（加速 `10.5×`）。
   - 完备的异常回退保护（`cae148f2` 关键加固）：在进行 16 卡分片提交前，先校验平面是否满足 `2D contiguous` 且字节数为 4 的整数倍；若不满足，直接在分片前退回“Stage Writer 拉取全量 + `_broadcast_retrieved_blocks_tp` 广播”，并通过 `all_reduce` 同步任一分片卡的加载错误至全组 `error_block_ids`，交由 vLLM 安全触发本地重算。

#### Commit 内逐文件修改表

| 文件路径 | 行数变化 | 修改的类 / 方法 | 具体修改说明 |
| --- | :---: | --- | --- |
| [lmcache_mp_connector.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/integration/vllm/lmcache_mp_connector.py) | `+519 / -9` | `LMCacheMPConnector`<br>`start_load_kv`, `_get_coalesced_kv_planes`, `_sharded_tp_allgather_retrieve`, `_broadcast_retrieved_blocks_tp` | ① 解析 `in_step_sync_retrieve`、`mla_tp_sharded_retrieve`、`mla_tp_broadcast_retrieve` 配置并推导 `single_mla_reader`；<br/>② 步内同步模式下在 `get_num_new_matched_tokens` 返回 `load_kv_async = False`；<br/>③ 实现连续平面合并、前置对齐检查、16 卡不重叠 chunk 分片拉取、`int32 all_gather` 拼装、跨卡错误聚合与 TP 广播回退。 |
| [vllm_multi_process_adapter.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/lmcache/integration/vllm/vllm_multi_process_adapter.py) | `+110 / -6` | `ParallelStrategy`<br>`LMCacheMPWorkerAdapter.batched_submit_retrieve_requests` | ① `ParallelStrategy` 支持 `single_mla_reader`（令 `num_kv_readers = 1`）；<br/>② `batched_submit_retrieve_requests` 新增 `sync_on_stream=True` 分支，调用 `future.wait_on_stream(stream)` 插入设备流依赖，维护 `_sync_retrieve_inflight` 生命周期并即时登记失败块。 |
| [test_pp_bubble_opt.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/tests/standalone/test_pp_bubble_opt.py) / [test_native_pp_connector.py](file:///e:/work/ks/repos/lmcache-agy-latest-20261127/tests/unit/test_native_pp_connector.py) | `+731 / -0` | 单元测试套件 | 验证步内流同步与失败块上报、`single_mla_reader` 单读锁平衡、相邻平面合并与非连续回退、全 `65,536` 种 16 位比特模式（含特殊 `sNaN`）分片 `int32 all_gather` 逐位无损及跨卡错误传播。 |

#### 实测效果
- 在 256 组长前缀超出 HBM 容量触发高频外部缓存读取（384 条 × 8.2K tokens）场景下：
  - `@ 10 RPS`：TTFT P90 从原生 APC 重算的 `44,808.6 ms`（原版 16 路重复拉取为 `16,220 ms`、单卡拉取 + 广播为 `3,214.5 ms`）一路压降至 `2,136.88 ms`（较原生 APC 提速 `20.97×`，吞吐 `4.33 → 9.57 RPS`）；
  - `@ 16 RPS`：原生 APC 排队发散，单主卡广播版 P90 为 `8,700.47 ms`，升级 16 卡分片 `int32 all_gather` 后 P90 进一步降至 `5,223.56 ms`（再降 `-40.0%`，吞吐提升 `+36.2%`），且 8 条 `top-5 logprobs` 输出排序 100% 一致。

---

## 4. 全场景验证结果汇总与当前边界说明

### 4.1 已闭环验证场景总表（`2 Nodes × 16 Ascend 910B3, GLM-5.2 TP16/PP2, 480 GiB L1/Node`）

| 测试场景 | 原生 APC 基线（不接 LMCache） | 接入当前分支修改栈后结果 | 核心结论 |
| --- | --- | --- | --- |
| 400 条全冷 8K Prefill @ 20 RPS（算力与 NUMA 门禁） | 吞吐 `3.271 RPS` | 吞吐 `3.246 ~ 3.302 RPS`（`0` 失败） | `NumaShardedPinnedAllocator` 彻底消除专家权重跨 `NUMA` 溢出，冷算力零折损 |
| 256 前缀 HBM 溢出（384 条）@ 10 RPS（外部 `Retrieve` 主场景） | 吞吐 `4.33 RPS`<br>TTFT P90 `44,808.6 ms` | 吞吐 `9.569 RPS`<br>TTFT P90 `2,136.88 ms` | 步内流同步 + 16 卡分片 `int32 AllGather` 较原生 APC 加速 `20.97×` |
| 256 前缀 HBM 溢出（384 条）@ 16 RPS（高压带宽极限场景） | 队列积压发散 | 吞吐 `13.848 RPS`<br>TTFT P90 `5,223.56 ms` | 较单卡广播版吞吐提升 `+36.2%`、P90 降低 `-40.0%` |
| 5000 条 90% 公共前缀 + 新后缀 @ 10 RPS（常规并发持续 `Store`） | TTFT P50 `1,401.2 ms`<br>TTFT P90 `1,762.9 ms` | TTFT P50 `1,566.6 ms`<br>TTFT P90 `1,931.7 ms` | 零外部命中收益、纯后台异步写入下，P90 差距控制在 `+168.8 ms` 以内 |
| 混合 Prefill + 多步 Decode（`out=64` @ 8 RPS） | — | `TPOT` P50 `545.3 ms` / P99 `549.0 ms` | 在线生成 `TPOT` P99-P50 抖动仅 `3.69 ms`（`0.67%`），控制面无毛刺 |
| 数值精度 / 客户端强断 / 满载 `SIGTERM` 退出 | 基准参考 | `top-5 logprobs` 100% 一致；强断后双端锁 `0/0`；退出 `0` 条 `507899` | 全链路数值无损、锁生命周期与锁页内存释放安全闭环 |

### 4.2 极端纯写无收益场景（`20 RPS` 满负载新后缀持续 `Store`）的已知边界与演进方向

在“90% 公共前缀已全部命中本地 HBM APC（外部缓存零额外命中），同时每秒涌入 `20 RPS` 新后缀持续触发异步 `STORE`”的极端压测下，最新纯净基线测试（去除历史 `VLLM_CUSTOM_SCOPES` 探针干扰后）显示当前分支相比原生 APC 仍高出约 `+402 ms` Mean / `+430 ms` P90（`2025.7 ms` vs `1623.4 ms`）。

通过毫秒级 `Kineto` 硬件轨迹与消融分析，已明确剩余开销并非来自控制面 `Lookup`（`Lookup` 通用固定成本仅占约 `+50 ~ 65 ms`，约 `3%`），而是来自异步 `STORE` 路径上的三项通用工程实现开销在 `20 RPS` 开环批大小膨胀与 `PP = 2` 双阶段串联下的放大：
1. 后台 `STORE` 搬运算子核数未限流：`MPCacheServer` 在后台流执行分页收集算子 `multi_layer_block_transfer_kernel` 时默认占满 Writer 卡全部 `48` 个 `AIV` 向量核，与下一批正在执行的模型前向抢占向量核资源，拖慢同组 15 张卡的每层 `TP16 AllGather`；
2. 跨进程 `IPC Event` 动态创建与销毁：每步按单条请求拆分创建、导入并销毁数十个 `ACL_EVENT_IPC` 句柄，频繁争用 `CANN` 驱动层全局事件表锁；
3. `STORE` 元数据全量 `token_ids` 列表序列化广播：`Scheduler` 每步将整条请求完整 `token_ids` 作为盒装 Python `list[int]` 打包广播给全部 32 个 `Worker` 反序列化。

上述三点均属于不依赖特定工作负载、与 `PP` 解耦的通用 `STORE` 写路径优化空间（限制后台 `STORE` 算子 `AIV` 核数上限、`IPC Event` 池化复用与按 Batch 合并提交、`token_ids` 紧凑二进制序列化），后续可在不改变当前 6 笔核心架构 Commit 语义的基础上作为独立写路径性能优化合入。
