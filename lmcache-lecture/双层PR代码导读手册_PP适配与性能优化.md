# LMCache 适配双机 PP 与性能优化：PR 代码逐 Commit 导读手册

> **阅读指南**：建议将本手册与 GitHub PR 页面左右分屏对照阅读。
> - **范围纯净**：已剔除所有非 LMCache 相关的原生框架修复（如 `--headless`、EPLB 预热等）、MoE 权重卸载冲突门、Inprocess B 线、效果一般的试验项及客户私有脚本，**100% 聚焦 LMCache 适配双机 PP 的核心修改与有效性能优化**。
> - **统一三段式结构**：每一个 Commit 均严格按 **「① 解决什么问题 → ② 问题背景 → ③ 修改方案（含文件预览与核心代码）」** 展开，表述沿用我们讨论确认的直观逻辑。
> - **特别概念区分**：第二大组（性能优化）不管是 `LOOKUP` 还是 `STORE` 的优化，目的都是为了消除因 CPU 控制面、锁同步或通信等待引入的**「NPU 计算断档与调度站台等待」**——注意这与教科书里经典的「PP 流水线微批次几何空泡（Pipeline Bubble）」不是同一回事。

---

## 一、PR 快速导航总表（共 5 个有效 PR / 15 个 Commit）

| 分组 | 个人 Fork 仓库 | PR 链接 | Commit 数 | 定位说明 |
| --- | --- | --- | :---: | --- |
| **第一组：LMCache 适配双机 PP** | `Dancekey/LMCache` | [LMCache#1](https://github.com/Dancekey/LMCache/pull/1) | 4 | 跨机 Stage-Local PP 拓扑分支、单写选举、独立 Namespace、ZMQ 错误帧、可选 `Borrow` 生命周期与 STORE 延迟放块对账 |
| **第一组：LMCache 适配双机 PP** | `Dancekey/LMCache-Ascend` | [LMCache-Ascend#1](https://github.com/Dancekey/LMCache-Ascend/pull/1) | 2 | 昇腾 NPU 下发块索引（`block_ids`）主机锁页内存（`pin_memory`）异步 DMA 适配与自动挂载钩子 |
| **第二组：LMCache PP 性能优化** | `Dancekey/LMCache` | [LMCache#2](https://github.com/Dancekey/LMCache/pull/2) | 5 | `LOOKUP` 与 `STATUS` 合并一次返回、单端见 `0` 短路放行、PP1 写卡后台流导出 IPC Event、PP0 按批清理、空步唤醒门铃 |
| **第二组：LMCache PP 性能优化** | `Dancekey/vllm` | [vllm#2](https://github.com/Dancekey/vllm/pull/2) | 3 | 配合 LMCache 查询/唤醒的三项引擎侧优化：NPU 前向等待期提前收请求发 `LOOKUP`、步尾 20ms 二次挑选、PP2 纯空步不占槽与查询唤醒 |
| **第二组：LMCache PP 性能优化** | `Dancekey/vllm-ascend` | [vllm-ascend#2](https://github.com/Dancekey/vllm-ascend/pull/2) | 1 | `MultiConnector` 并列挂载 LMCache + Mooncake 时的 `is_idle_pp_step()` 配套空步判定接口（仅 4 行） |

---

## 二、全功能速览与跨仓 Commit 绑定对照表（共 8 个功能单元）

> 凡标有 **🔗 绑定** 的功能单元，表示由多个 Commit（同仓前后衔接或跨仓库上下游调用）共同组成一个闭环功能，建议按表中顺序连起来看：

### 2.1 第一组功能速览：LMCache 适配双机 PP（2 个绑定功能组，覆盖全部 6 笔适配 Commit）

| 功能组编号与名称 | 绑定类型 | 绑定的 Commit 组合（点击直达 GitHub 单笔 Diff） | 这一组绑在一起完成了什么事？ |
| --- | --- | --- | --- |
| **功能组 A-1**<br>双机 Stage-Local PP 拓扑路由、独立 Namespace 与昇腾块索引锁页 | **🔗 跨两仓 4 笔绑定**<br>（`LMCache` + `LMCache-Ascend`） | 1. `LMCache#1` C1 [`af96748a`](https://github.com/Dancekey/LMCache/pull/1/commits/af96748a692f6a6344b6088a493999df24948064)（抽拓扑策略钩子 + `MultiConnector` 补块号）<br>2. `LMCache#1` C2 [`dd050819`](https://github.com/Dancekey/LMCache/pull/1/commits/dd0508190bb06a79ec049697a33a6e8ef017b2b8)（跨机 Stage-Local PP 分支 + 单写选举 + SHA-256 Namespace + 留出设备 Context 钩子）<br>3. `LMCache-Ascend#1` C1 [`8c494547`](https://github.com/Dancekey/LMCache-Ascend/pull/1/commits/8c494547f2887505cd8bb9a524b866fd9f1c6f7f)（实现昇腾 `PinnedNpuCacheContext` 锁页拷贝 `block_ids`）<br>4. `LMCache-Ascend#1` C2 [`ac1e4c73`](https://github.com/Dancekey/LMCache-Ascend/pull/1/commits/ac1e4c73bc3115d3b6b2179da31d9ccb4ebed28e)（挂入 `LMCache#1` C2 留出的注册钩子自动生效） | 从 vLLM 获取 PP 拓扑走跨机 Stage-Local 分支：两边各自以本实例首卡做唯一 STORE 源、16 张卡共享读取，用 SHA-256 编码隔离阶段 Namespace，并在昇腾侧自动给 `block_ids` 开启锁页异步 DMA |
| **功能组 A-2**<br>可选 `Borrow` 流绑定读保护（替代固定 `TTLLock`）与异步 STORE 延迟放块对账 | **🔗 同仓上下游 2 笔绑定**<br>（`LMCache#1`） | 1. `LMCache#1` C3 [`6968ceb8`](https://github.com/Dancekey/LMCache/pull/1/commits/6968ceb8fe833693c170d09d7a8ec1d24465e82a)（**造底座**：实现 `borrow_read` 借用底座 + Connector `_delay_free_req_ids` 延迟放块白名单对账）<br>2. `LMCache#1` C4 [`74d230f3`](https://github.com/Dancekey/LMCache/pull/1/commits/74d230f34e68cacca2b99c6ac241dfd3a875c091)（**接进流**：默认保留 `legacy` TTL 锁；可选 `transfer_borrow` 下 `LOOKUP` 不提前占锁，`RETRIEVE` 时挂载到搬运流用完才放，失源安全重算） | 提供一套与设备实际传输完成事件绑定的可选 `Borrow` 读取生命周期策略（不强制替代默认 `legacy` TTL 锁），并修正通用 MP 异步 STORE 完成上报与显存块回收的对账契约 |

### 2.2 第二组功能速览：围绕 LMCache PP 的性能优化（6 个功能组，覆盖全部 9 笔优化 Commit）

| 功能组编号与名称 | 绑定类型 | 绑定的 Commit 组合（点击直达 GitHub 单笔 Diff） | 优化了什么实测现象？ |
| --- | --- | --- | --- |
| **功能组 B-1**<br>PP 查询快路径（`LOOKUP` 与 `STATUS` 合并一次返回 + 单端见 `0` 立即短路） | **🔗 同仓递进 2 笔绑定**<br>（`LMCache#2`） | 1. `LMCache#2` C1 [`130aecd3`](https://github.com/Dancekey/LMCache/pull/2/commits/130aecd3089c63bfe84771c16db0cdfe3600d2d0)（新增 `lookup_with_result` 把 `LOOKUP` 和 `STATUS` 放一起返回，省去第 2 趟往返，单独成笔方便商榷）<br>2. `LMCache#2` C2 [`7c5b1c55`](https://github.com/Dancekey/LMCache/pull/2/commits/7c5b1c551238e133b4ce1fd365f4696ce1a7eb53)（PP rank 0 或 1 只要有一端返回 `0`，不等对端直接推入本地计算队列） | 解决 `LOOKUP` 卡在 `EngineCore` 发车关键路径上导致请求进不了计算环节的问题：两趟往返压成一趟（中位仅 `5.9ms`，少错失一轮调度发车），零命中时免去对端跨机空等 |
| **功能组 B-2**<br>PP1 写卡后台辅助流异步导出 IPC Event + 非写卡跳 Event | 独立单笔<br>（`LMCache#2`） | `LMCache#2` C3 [`8a01a66d`](https://github.com/Dancekey/LMCache/pull/2/commits/8a01a66dde35b1a67a99223f16c4d8aec263714f) | **消除必现 160ms 卡点**：PP1 写卡（16 号卡）Worker 主线程调 `export_event` 持 GIL 同步干等前序计算完成（累计卡 `11.71s → 0.51s`，写入步 **P90 `160.33ms → 1.97ms`**） |
| **功能组 B-3**<br>PP0 批量写缓存按 Batch 清理一次在途任务 | 独立单笔<br>（`LMCache#2`） | `LMCache#2` C4 [`6362804a`](https://github.com/Dancekey/LMCache/pull/2/commits/6362804acc6d9144ee51cb454c2f6c083c88e635) | 消除 PP0 写卡单 Batch 交多条 STORE 时对 `_inflight_stores` 做 $O(N \times M)$ 重复硬件状态查询（单批提交 P90 降 `0.51ms`） |
| **功能组 B-4**<br>模型前向等待空档并发接纳新请求并提前发 `LOOKUP` | 跨仓调用配合<br>（`vllm#2` 触发 LMCache `eager_prefetch`） | `vllm#2` C1 [`afebc4fd`](https://github.com/Dancekey/vllm/pull/2/commits/afebc4fd0df39e6876f3f3793fc7a246872aabd1) | **消除高并发必现空窗**：NPU 算一步（300~600ms）期间 `EngineCore` 不接纳新请求、等算完才一口气塞队列发 `LOOKUP` 导致 100% 错失下一班车的现象 |
| **功能组 B-5**<br>调度器步尾 20ms 等待内联 `LOOKUP` 回包二次挑选 | **🔗 跨仓依赖 `B-1`**<br>（`vllm#2` 依赖 `LMCache#2` C1） | `vllm#2` C2 [`1c67d158`](https://github.com/Dancekey/vllm/pull/2/commits/1c67d158bf1d96577be17d1220d8478ac9b45298)（直接读取 `LMCache#2` C1 的 `_inline_lookup_urls` 与 `_unacked_lookups`） | 消除本步算力预算未用满时，队头请求因内联 `LOOKUP` 刚差几毫秒在路上就被跳过、发走半空 batch 的现象 |
| **功能组 B-6**<br>PP2 异步调度「纯空步」不占流水槽位 + 查询回包瞬间唤醒 | **🔗 跨三仓 3 笔强绑定**<br>（`LMCache` + `vllm` + `vllm-ascend`） | 1. `LMCache#2` C5 [`a8377082`](https://github.com/Dancekey/LMCache/pull/2/commits/a8377082d7b313b8578fafc5906487b14403a6e6)（LMCache 提供 `set_pp_lookup_wakeup` 门铃与 `is_idle_pp_step`）<br>2. `vllm-ascend#2` C1 [`2e14cc84`](https://github.com/Dancekey/vllm-ascend/pull/2/commits/2e14cc8433dde86ccdebee9ccb9a3734de60b7ce)（兄弟 `MooncakeConnector` 提供 `is_idle_pp_step`）<br>3. `vllm#2` C3 [`cc10be35`](https://github.com/Dancekey/vllm/pull/2/commits/cc10be358aab20cdae184e03275e11691dd339e8)（`EngineCore` 拦截纯空步留出 PP 槽位，等门铃一响 1ms 内重排发车） | 消除查询回包只需 `5.9ms`，但因 PP2 异步调度把 0-token 空步塞进流水槽位或死等几百 ms 旧 batch，导致回包在内存躺 `902ms` 才被消费的现象 |

```mermaid
flowchart TD
  subgraph "第一组：适配 PP 绑定关系"
    A1_1["LMCache#1 C1 (af96748a): 策略钩子"] --> A1_2["LMCache#1 C2 (dd050819): 跨机PP拓扑 + 独立Namespace + Context钩子"]
    ASC_1["LMCache-Ascend#1 C1 (8c494547): PinnedNpuCacheContext"] --> ASC_2["LMCache-Ascend#1 C2 (ac1e4c73): 自动挂载注册钩子"]
    A1_2 <-->|"跨仓绑定 (功能组 A-1)"| ASC_2
    A2_1["LMCache#1 C3 (6968ceb8): Borrow底座 + 延迟放块对账"] -->|"同仓绑定 (功能组 A-2)"| A2_2["LMCache#1 C4 (74d230f3): 流绑定归还Borrow + 失源重算"]
  end
  subgraph "第二组：性能优化跨仓绑定关系"
    B1_1["LMCache#2 C1 (130aecd3): lookup_with_result 合并一次返回"] -->|"递进绑定 (功能组 B-1)"| B1_2["LMCache#2 C2 (7c5b1c55): 单端见0立即短路"]
    B1_1 -.->|"跨仓依赖 (功能组 B-5)"| V2_2["vllm#2 C2 (1c67d158): 步尾20ms等内联LOOKUP"]
    B6_1["LMCache#2 C5 (a8377082): wakeup门铃 + 空步自检"] <-->|"三仓强绑定 (功能组 B-6)"| V2_3["vllm#2 C3 (cc10be35): EngineCore空步留槽等唤醒"]
    VA_1["vllm-ascend#2 C1 (2e14cc84): Mooncake空步自检"] <-->|"三仓强绑定 (功能组 B-6)"| V2_3
  end
```

---
---

# 第一大组详解：LMCache 适配双机 PP（PR1 系列）

---

## 1.1 `Dancekey/LMCache` · [PR #1](https://github.com/Dancekey/LMCache/pull/1)（共 4 个 Commit）

---

### Commit 1/4：并行拓扑扩展钩子抽取与 `MultiConnector` 嵌套块列表保底
- **GitHub 单笔 Diff**：[`af96748a`](https://github.com/Dancekey/LMCache/pull/1/commits/af96748a692f6a6344b6088a493999df24948064)
- 🔗 **所属绑定组**：**【功能组 A-1】**（第 1 步，为下一笔 `dd050819` 走跨机 PP 拓扑分支做准备）

#### ① 解决什么问题？
1. 解除上游初始化时对“多台 LMCache Server + `PP > 1`”的硬编码拦截，留出可定制的并行拓扑构建入口；
2. 修复外层嵌套 `MultiConnector`（同时挂 LMCache + Mooncake）时，新请求没有外部命中导致 LMCache 拿不到 `block_ids`、算完无法执行 `STORE` 的问题。

#### ② 问题背景
- 原版 `LMCacheMPConnector.__init__` 直接把并行拓扑校验写死在构造函数里，一旦检测到 `pp_size > 1` 且配了多台缓存 Server 就直接抛错退出，没法接入跨机双 Server 的 PP2 拓扑分支。
- 同时在 P/D 分离部署下，P 节点外层包了一层 `MultiConnector`；当一条新请求走本地计算而没走 LMCache 外部恢复时，vLLM 在 `update_state_after_alloc` 传给子插件的块列表可能是空的，导致请求算完准备 `STORE` 时找不到对应的显存块号。

#### ③ 修改方案
- **抽取拓扑钩子**：在 `lmcache_mp_connector.py` 中把并行拓扑计算抽成独立的 `build_parallel_strategy(vllm_config, n_servers)` 方法，供下一笔 Commit 干净接入跨机 Stage-Local PP 分支。
- **补录新请求块号**：在 `_process_new_requests()` 中检查若 `request_tracker.allocated_block_ids` 为空且 `new_request.block_ids` 非空，自动从调度下发的新请求里补齐显存块号列表。

##### 📂 改动文件快速预览（除 `tests/` 外共 2 个文件，与 GitHub 左侧目录树同序）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `docs/design/integration/vllm/pp_stage_local.md` | 新增 | 文档 | 说明 Stage-Local PP 几何钩子与 MultiConnector 块列表契约 |
| `lmcache/integration/vllm/lmcache_mp_connector.py` | 修改 | **★核心** | 抽出 `build_parallel_strategy()` 方法；在 `_process_new_requests()` 补录新请求 `block_ids` |

---

### Commit 2/4：跨机 Stage-Local PP 拓扑分支、单写共享读、独立 Namespace 与 ZMQ 错误帧
- **GitHub 单笔 Diff**：[`dd050819`](https://github.com/Dancekey/LMCache/pull/1/commits/dd0508190bb06a79ec049697a33a6e8ef017b2b8)
- 🔗 **所属绑定组**：**【功能组 A-1】**（第 2 步，其中 `device_spec.py` 暴露的注册钩子与 `LMCache-Ascend#1` [`ac1e4c73`](https://github.com/Dancekey/LMCache-Ascend/pull/1/commits/ac1e4c73bc3115d3b6b2179da31d9ccb4ebed28e) 跨仓配对）

#### ① 解决什么问题？
让双机跨网 PP（如机器 A 跑 PP0 前 41 层、机器 B 跑 PP1 后 37 层，各配 1 台本地 LMCache Server）能正确识别各自的阶段拓扑、选出每台唯一的写卡并让本机 16 张卡共享读取、隔离不同层切分的缓存命名空间，并在注册出错时立即返回异常而不傻等超时。

#### ② 问题背景
1. **`ParallelStrategy` 缺乏跨机独立 PP 阶段定义**：原本代码的拓扑中只有“跨机切分 TP”和“单机 1 台 Server 共管所有 PP 阶段”的定义。在跨机双 Server 场景下，原代码一方面把 `kv_world_size` 算成 `2`（PP0 为 `0`、PP1 为 `1`），导致两台只存了本阶段数据的 Server 每次 `LOOKUP` 都因凑不齐 `0` 和 `1` 而永远返回 `0` 命中；另一方面把 `n_servers=2` 误当成把 `TP=16` 切成两半（`16 // 2 = 8`），在 TP+MLA 下错选出 4 张写卡且只发 8 份读锁（实际两台机器各自的 `kv_rank` 都应是 `0`，每台 16 张卡共享同一份 MLA KV）。
2. **阶段布局与命名空间（`Namespace`）隔离**：双机非对称分层（如 41 层 vs 37 层+MTP）或同机测试时，若只传同一个 `model_name` 缺乏张量形状与阶段校验，容易引发同名缓存冲突或挂错层表（注：SHA-256 编码仅在启动注册时计算一次，运行期零算力开销）。
3. **ZMQ 初始化报错盲等 300s 超时**：测试中发现原本 ZMQ 服务端若在注册校验时抛异常，不会给客户端回任何消息帧，导致客户端必须干等 300 秒超时后才报错（这原本是通用 MP 传输层的缺口，在此处一并补齐以保障双机 PP 启动排障）。
4. **Mooncake P→D 握手兼容**：外层 `MultiConnector` 广播 `set_xfer_handshake_metadata_pp_aware` 时，LMCache 若不实现空透传会报错拦截兄弟 Mooncake 插件。

#### ③ 修改方案
1. **走跨机 `pp_stage_local` 拓扑分支**（`vllm_multi_process_adapter.py` + `lmcache_mp_connector.py`）：从 vLLM 获取 `pp_size`，当 `pp_size > 1` 且 `n_servers == pp_size` 时开启 `pp_stage_local=True`——两边各自的 `kv_world_size=1, kv_worker_id=0`；TP+MLA 下各自只选本阶段第一张卡（Rank 0 和 Rank 16）作为唯一 `STORE` 源，本阶段全部 16 张卡在 `RETRIEVE` 时读取同一份共享 KV 并分配足额 16 份读锁。
2. **五层递进表单两阶段注册 + SHA-256 `cache_namespace`**（`pp_layout.py` + `lmcache_driven_transfer.py`）：通过 `PPStageLocator → PPRegistrationInfo → PPStageProfile → PPRegistrationAck / PPStageStatus` 收集模型名、PP/TP size、分层层数与张量 shape 生成唯一 SHA-256 `cache_namespace`，Scheduler 调 `_initialize_pp_stage_profiles` 核验双端 16 卡齐备后按阶段绑定各自 Namespace。
3. **ZMQ 错误帧直返 + 设备 Context 钩子**：在 `mq.py` 为同步注册 RPC 增加 `b"lmcache.pp.error.v1"` 错误帧直返；在 `device_spec.py` 留出 `create_cache_context_for_registration` 钩子供昇腾插件自动启用锁页。

##### 📂 改动文件快速预览（除 `tests/` 外共 12 个文件，与 GitHub 左侧目录树同序）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `docs/design/v1/multiprocess/pp_stage_local.md` | 新增 | 文档 | 两阶段 PP 注册协议、SHA-256 命名空间与 ZMQ 错误帧设计文档 |
| `docs/source/mp/deployment.rst` | 修改 | 文档 | 补充多机 PP 部署参数说明 |
| `lmcache/integration/vllm/lmcache_mp_connector.py` | 修改 | **★核心** | 开启 `pp_stage_local`；按机器就近路由 Worker；实现 `set_xfer_handshake_metadata_pp_aware` 空操作放行 Mooncake |
| `lmcache/integration/vllm/vllm_multi_process_adapter.py` | 修改 | **★核心** | `ParallelStrategy` 实现单 Stage 分片与单写选举；Scheduler 调 `_initialize_pp_stage_profiles` 核验双端 16 卡并绑定各自 Namespace |
| `lmcache/v1/multiprocess/modules/lmcache_driven_transfer.py` | 修改 | **★核心** | 服务端新增 `register_pp_kv_cache`（生成 SHA-256 布局摘要）与 `get_pp_stage_status`（返回阶段就绪快照）两个 RPC Handler |
| `lmcache/v1/multiprocess/pp_layout.py` | 新增 | **★核心** | 定义 `PPStageLocator`、`PPRegistrationInfo`、`PPStageProfile`（算 SHA-256 `cache_namespace`）、`PPStageStatus` 数据结构 |
| `lmcache/v1/multiprocess/transfer_context/worker_transfer.py` | 修改 | 传递胶水 | 新增客户端 `LMCacheDrivenTransferContext.register_pp()`，打包张量句柄发往 `register_pp_kv_cache` |
| `lmcache/v1/multiprocess/transport/base.py` | 修改 | 传递胶水 | 在 `RequestClient` 接口声明 `register_pp_kv_cache` 与 `get_pp_stage_status` 两个 `@rpc_method` |
| `lmcache/v1/multiprocess/transport/grpc_impl/protos/lmcache_driven_service.proto` | 修改 | 协议对齐 | 为 gRPC 协议同步补齐上述两个 PP 注册 RPC 的 protobuf 定义 |
| `lmcache/v1/multiprocess/transport/zmq_impl/mq.py` | 修改 | **★核心** | 为上述两个同步初始化 RPC 增加 `b"lmcache.pp.error.v1"` 错误帧直返与解码，报错立抛不等 300s 超时 |
| `lmcache/v1/platform/base/device_spec.py` | 修改 | 跨仓钩子 | 在 `DeviceSpec` 新增 `create_cache_context_for_registration()` 钩子（供 `LMCache-Ascend#1` C2 覆盖） |
| `lmcache/v1/platform/cache_context.py` | 修改 | 传递胶水 | `create_cache_context()` 收到 `registration_info` 非空时转发调用上面的注册专用工厂钩子 |

---

### Commit 3/4：可选 `Borrow` 内存借用底座与异步 `STORE` 延迟释放白名单对账
- **GitHub 单笔 Diff**：[`6968ceb8`](https://github.com/Dancekey/LMCache/pull/1/commits/6968ceb8fe833693c170d09d7a8ec1d24465e82a)
- 🔗 **所属绑定组**：**【功能组 A-2】**（第 1 步底座，与下一笔 [`74d230f3`](https://github.com/Dancekey/LMCache/pull/1/commits/74d230f34e68cacca2b99c6ac241dfd3a875c091) 上下游绑定）

#### ① 解决什么问题？
1. 为可选替换固定倒计时 `TTLLock` 建造按真实内存对象绑定的显式借用底座（`borrow_read` / `release_borrow`）与 Future 异步回调能力；
2. 修复通用 MP 模式下“没真正下发 `STORE` 的请求也被无差别延迟释放显存块、或 Worker 多报未登记请求导致 vLLM 完成对账报错”的问题。

#### ② 问题背景
1. **设备异步读取期间的生命周期保护需求**：提交 H2D 拷贝后 CPU 函数返回并不代表 NPU 已经读完源内存，若希望源 KV 的保护期严格与实际设备传输完成事件绑定（而不是只靠固定 300s TTL 倒计时），就需要底层 `L1Manager` 支持按 `L1ObjectState` 对象身份签发与归还借条，且 `MessagingFuture` 支持挂载完成回调（`add_done_callback`）。
2. **通用 MP 异步 `STORE` 延迟释放对账缺口**：原版只要开启保存功能，请求结束时不管该请求到底有没有真正下发 `STORE`（例如全命中缓存无需存、恢复失败或中途被抢占跳过），一律无脑返回 `True` 延迟释放显存块，既让没发 `STORE` 的请求白白晚释放显存，又因 Scheduler 与 Worker 缺乏严格的“待延迟释放白名单”对账，容易向 vLLM 上报未授权的 `finished_sending` 触发断言错误。

#### ③ 修改方案
1. **L1 实名借用底座 + Future 回调**：在 `l1_manager.py` 的 `L1ObjectState` 上增加 `active_borrows` 引用计数，实现绑定对象实例的 `borrow_read()` 与 `release_borrow()`；在 `futures.py` 为 `MessagingFuture` 增加线程安全的 `add_done_callback()`。
2. **`_delay_free_req_ids` 白名单对账**（`lmcache_mp_connector.py`）：用 `tracker.store_scheduled` 记录该请求是否真实下发过 `STORE`；只有真实下发过的请求结束时才记入 Scheduler 的 `_delay_free_req_ids` 白名单并随 Metadata 同步给 Worker，`get_finished()` 严格按该白名单交集过滤后再通知 vLLM 回收显存块。

##### 📂 改动文件快速预览（除 `tests/` 外共 6 个文件，与 GitHub 左侧目录树同序）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `lmcache/integration/vllm/lmcache_mp_connector.py` | 修改 | **★核心** | 新增 `_delay_free_req_ids` 白名单：`request_finished()` 仅拦真实下发过 STORE 的请求，等 `get_finished()` 写完对账放行 |
| `lmcache/integration/vllm/lmcache_mp_metadata.py` | 修改 | 传递胶水 | 在 `LMCacheMPRequestTracker` 新增 `store_scheduled` 标记，在 `LMCacheMPConnectorMetadata` 新增 `delay_free_req_ids` 字段 |
| `lmcache/v1/distributed/api.py` | 修改 | 数据定义 | 定义实名借条 `ReadBorrowToken(server_instance_id, sequence)` 与返回包 `BorrowedRead(token, objects)` |
| `lmcache/v1/distributed/l1_manager.py` | 修改 | **★核心** | 在 `L1ObjectState` 新增 `active_borrows` 计数，实现 `borrow_read()` 与 `release_borrow()`，所有淘汰/删除路径遇借用一律跳过 |
| `lmcache/v1/distributed/storage_manager.py` | 修改 | 传递胶水 | 在 `StorageManager` 暴露 `borrow_read()` / `release_borrow()` 转发给底层 `L1Manager` |
| `lmcache/v1/multiprocess/futures.py` | 修改 | 基础设施 | 为 `MessagingFuture` 新增线程安全的 `add_done_callback()` 完成回调机制 |

---

### Commit 4/4：可选 `transfer_borrow` 流序自动归还借条与失源本地重算（默认保留 `legacy` TTL）
- **GitHub 单笔 Diff**：[`74d230f3`](https://github.com/Dancekey/LMCache/pull/1/commits/74d230f34e68cacca2b99c6ac241dfd3a875c091)
- 🔗 **所属绑定组**：**【功能组 A-2】**（第 2 步收口，承接上一笔 [`6968ceb8`](https://github.com/Dancekey/LMCache/pull/1/commits/6968ceb8fe833693c170d09d7a8ec1d24465e82a) 的 `borrow_read`）

#### ① 解决什么问题？
将上一笔实现的 `Borrow` 底座挂载进服务端 NPU H2D 搬运流中，作为**非强制的可选读策略（`KS_LMCACHE_MP_READ_POLICY=transfer_borrow`，默认仍保持原有 `legacy` 300s TTL 锁）**，确保启用时内存块确实被 NPU 搬运完才释放，且若排队期间源 KV 被淘汰能自动退回本地重算而不报错。

#### ② 问题背景
- 原有 `legacy` 模式在 `LOOKUP` 时就提前申请 300s `TTLLock`：正常负载下 300s 窗口完全够用（因此**不应把无超时的 `Borrow` 变成 PP 适配的强制默认项**，调度积压应通过优化调度与查询来解决，而不是单纯靠让内存永不超时来掩盖）；
- 但在极端拥塞对照或需要严格消除“设备异步 H2D 期间源内存释放竞争”的场景下，希望有一种可选策略：`LOOKUP` 阶段只看不占锁，等到真正执行 `RETRIEVE` 搬运时再申请 `Borrow` 并挂入 NPU 搬运流尾回调释放；若 `LOOKUP` 到尚未拉取期间源块已被驱逐，则安全放弃恢复改为本地重算。

#### ③ 修改方案
1. **保留双策略并默认 `legacy`**（`read_policy.py`）：默认使用原有 `legacy` TTL 读锁，PP 注册与基础功能不强绑 `Borrow`；显式指定 `transfer_borrow` 时才走新路径。
2. **`LOOKUP` 无锁提示 + `RETRIEVE` 挂载搬运流释放**（`lookup.py` + `lmcache_driven_transfer.py`）：`transfer_borrow` 下 `LOOKUP` 传 `NO_LOCK`；服务端 `_retrieve_borrowed()` 在 H2D 前调 `borrow_read` 借用，紧跟在同一个 `context.stream` 搬运流末尾挂载 `"release_read_borrow"` 回调，确保 NPU DMA 真正读完这块内存后才释放借条。
3. **`BYPASS_LMCACHE` 失源安全重算**（`lmcache_mp_connector.py`）：若 `borrow_read` 发现源块已被驱逐返回 `False`，Worker 通过 `failed_recving` 上报 vLLM 将请求重置并打上 `BYPASS_LMCACHE` 标记，直接走本机 Prefill 重算，避免死循环重查。

##### 📂 改动文件快速预览（除 `tests/` 外共 11 个文件，与 GitHub 左侧目录树同序）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `lmcache/integration/vllm/lmcache_mp_connector.py` | 修改 | **★核心** | 恢复失败或抢占重入未结清时切入 `BYPASS_LMCACHE` 本地重算；`get_transfer_results()` 上报 `failed_recving` |
| `lmcache/integration/vllm/lmcache_mp_metadata.py` | 修改 | 状态管理 | 新增 `BYPASS_LMCACHE` 状态；部分 APC 恢复失败后清理陈旧外部恢复提示 |
| `lmcache/integration/vllm/vllm_multi_process_adapter.py` | 修改 | **★核心** | Scheduler 接入 `LookupControlRegistry` 管理在途控制消息；Worker 轮询 RETRIEVE 返回 `False` 时记录失败请求 ID |
| `lmcache/v1/distributed/storage_controllers/prefetch_controller.py` | 修改 | 传递胶水 | 新增 `discard_prefetch_result()`，清理已取消的无锁查询结果字典项 |
| `lmcache/v1/distributed/storage_manager.py` | 修改 | 传递胶水 | 新增 `discard_prefetch_result(handle)` 转发给上面的 `PrefetchController` |
| `lmcache/v1/multiprocess/engine_context.py` | 修改 | 配置校验 | 服务端启动读取 `self.read_policy = get_read_policy()`，校验 `transfer_borrow` 仅用于单 L1 纯内存配置 |
| `lmcache/v1/multiprocess/lookup_control_cleanup.py` | 新增 | 边界保护 | 实现 `LookupControlRegistry`：等双端在途 `LOOKUP`/`STATUS` Future 全部返回后才发 `end_session` |
| `lmcache/v1/multiprocess/modules/lmcache_driven_transfer.py` | 修改 | **★最核心** | 新增 `_retrieve_borrowed()`：H2D 前调 `borrow_read`、流末尾挂 `"release_read_borrow"` 回调归还、缺块返回 `False` 触发重算 |
| `lmcache/v1/multiprocess/modules/lookup.py` | 修改 | **★核心** | `transfer_borrow` 模式下将 `LOOKUP` 设为 `PrefetchLockMode.NO_LOCK` |
| `lmcache/v1/multiprocess/pp_layout.py` | 修改 | 协议对齐 | 在 `PPRegistrationInfo` / `Ack` / `Status` 补齐 `read_policy` 字段，确保客户端与服务端策略一致 |
| `lmcache/v1/multiprocess/read_policy.py` | 新增 | 配置定义 | 定义 `"legacy"`（默认）与 `"transfer_borrow"`（可选）读策略常量及 `recompute` 配套校验 |

---

## 1.2 `Dancekey/LMCache-Ascend` · [PR #1](https://github.com/Dancekey/LMCache-Ascend/pull/1)（共 2 个 Commit，合起来完成同一件事）

---

### Commit 1/2：昇腾 NPU 块索引数组（`block_ids`）主机锁页内存（`pin_memory`）适配
- **GitHub 单笔 Diff**：[`8c494547`](https://github.com/Dancekey/LMCache-Ascend/pull/1/commits/8c494547f2887505cd8bb9a524b866fd9f1c6f7f)
- 🔗 **所属绑定组**：**【功能组 A-1】**（昇腾插件侧核心实现，与下一笔 `ac1e4c73` 合起来完成同一件事）

#### ① 解决什么问题？
消除 LMCache Server 往昇腾 NPU 显存通过 H2D 下发 `block_ids` 块索引小数组时，因源端使用普通未锁页内存触发隐式全流同步、把 Server 工作线程卡住数百毫秒导致后续 `STORE` / `RETRIEVE` 请求在 Server 侧严重积压的问题。

#### ② 问题背景
- 在 LMCache MP 模式下，vLLM 下发 NPU 计算指令走的是 Worker 进程的主计算流，而 LMCache Server 处理 `STORE` / `RETRIEVE` 走的是 Server 进程自己的工作线程与独立拷贝流：每次搬运 KV 前，Server 都要先把一张记录显存块编号的小数组 `block_ids` 通过 **H2D** 拷进 NPU 显存，交由 NPU 上的搬运算子按块号去拼装/拆解 KV。
- 不同于 CUDA GPU 对小块未锁页内存会自动走内部锁页中转缓冲异步下发，昇腾 `torch_npu` 一旦发现源张量 `torch.frombuffer(flat)` 是**普通未锁页主机内存（Pageable Memory）**，无法直接走异步 DMA，会强制把整条缓存拷贝流做一次同步等待（`stream.synchronize()`）——而这条流上恰好挂着等前一个请求长 Prefill 算完的事件！结果拷几百字节的 `block_ids` 硬生生把 Server 线程卡死 **185~593 ms**，导致后续请求在 Server 队列里积压（等待高达 `409 ms`）发不到 NPU 上。

#### ③ 修改方案
新增 `PinnedNpuCacheContext.stage_block_ids()`，在 H2D 拷贝前调 `.pin_memory(device="npu")` 从 `torch_npu` 的主机锁页缓存池（小中转池）申请锁页内存：锁页内存可直接通过硬件 DMA 异步访问并由分配器自动保活至流事件完成，无需同步等待前序 Prefill，Server 线程下发耗时从数百毫秒降至 **`≤0.16 ms`**，使缓存存取与 NPU 计算真正并行。

##### 📂 改动文件快速预览（除 `tests/` 外共 5 个文件，与 GitHub 左侧目录树同序）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `docs/mp_mode/customer_pp2_stage_local.md` | 新增 | 文档 | 双机 TP16/PP2 阶段本地缓存与 NPU 块索引锁页说明 |
| `lmcache_ascend/__init__.py` | 修改 | 插件入口 | 在显式环境变量开启时调用 `install_npu_stage_pinning()` |
| `lmcache_ascend/integration/vllm/pp_stage_local.py` | 新增 | 早期兼容 | 原生 PP 合入 `LMCache` 主仓前使用的过渡版显式 Connector（下一笔合入后已无需手动配置） |
| `lmcache_ascend/v1/pp_stage_local_activation.py` | 新增 | 传递胶水 | 提供替换 `NpuDeviceSpec` Context 工厂函数的延迟加载辅助函数 |
| `lmcache_ascend/v1/pp_stage_pinning.py` | 新增 | **★核心** | 实现 `PinnedNpuCacheContext.stage_block_ids()`：`torch.frombuffer(flat, dtype=torch.long).pin_memory(device="npu")` + `non_blocking=True` |

---

### Commit 2/2：按原生 PP 注册元数据自动启用 `PinnedNpuCacheContext`
- **GitHub 单笔 Diff**：[`ac1e4c73`](https://github.com/Dancekey/LMCache-Ascend/pull/1/commits/ac1e4c73bc3115d3b6b2179da31d9ccb4ebed28e)
- 🔗 **所属绑定组**：**【功能组 A-1】**（直接对接 `LMCache#1` Commit 2 [`dd050819`](https://github.com/Dancekey/LMCache/pull/1/commits/dd0508190bb06a79ec049697a33a6e8ef017b2b8) 的 `device_spec.py` 钩子）

#### ① 解决什么问题？
让上一笔实现的 `PinnedNpuCacheContext` 在原生 PP 注册时自动挂载生效，彻底省去手动配环境变量或替换过渡 Connector 类名的繁琐配置。

#### ② 问题背景
Commit 1 刚开发时，`LMCache` 主仓还没有内化原生 PP 注册协议（即 `LMCache#1` C2），当时只能靠显式环境变量或插件自定义 Connector 激活锁页；当主仓合入原生 PP 注册钩子 `select_pp_cache_context_factory` 后，昇腾插件只需挂入该钩子即可无缝自动生效。

#### ③ 修改方案
在 `lmcache_ascend/__init__.py` 导入插件时默认调用 `install_npu_registration_context()`，将 `_create_context_for_registration` 注册到 `NpuDeviceSpec` 上：只要收到 PP 注册请求（`registration_info is not None`），自动返回 `PinnedNpuCacheContext`。

##### 📂 改动文件快速预览（共 2 个文件）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `lmcache_ascend/__init__.py` | 修改 | 插件入口 | 默认调用 `install_npu_registration_context()` 注册钩子 |
| `lmcache_ascend/v1/pp_stage_local_activation.py` | 修改 | **★核心** | 实现 `_create_context_for_registration`：`registration_info` 非空时自动返回 `PinnedNpuCacheContext` |

---
---

# 第二大组详解：围绕 LMCache PP 的性能优化（PR2 系列）

---

## 2.1 `Dancekey/LMCache` · [PR #2](https://github.com/Dancekey/LMCache/pull/2)（共 5 个 Commit）

---

### Commit 1/5：将 `LOOKUP` 与 `STATUS` 合并一次返回（`lookup_with_result`，1-RTT）
- **GitHub 单笔 Diff**：[`130aecd3`](https://github.com/Dancekey/LMCache/pull/2/commits/130aecd3089c63bfe84771c16db0cdfe3600d2d0)
- 🔗 **所属绑定组**：**【功能组 B-1】**（第 1 步主力修改；因改动了查询 RPC 协议交互，单独拆成一笔以便独立评审商榷；同时被 `vllm#2` C2 跨仓依赖）

#### ① 解决什么问题？
把原本纯内存 L1 查一次缓存必须分两趟问答（先发 `LOOKUP` 回空确认，下一轮再发 `STATUS` 拿命中数）合并为**首包一次返回命中块数（1-RTT）**，消除多余的一趟跨机网络往返与被迫多等一轮几百毫秒调度步的延迟。

#### ② 问题背景
- **`LOOKUP` 与 `STORE` 的本质区别（为什么 `LOOKUP` 卡在发车关键路径上）**：`STORE` 在算完后把锁页内存准备好就可以在后台异步处理，vLLM 不需要等 `STORE` 回复就能继续算下一批；但 **`LOOKUP` 发生在请求进 NPU 计算之前**——在 vLLM 的 CPU 总控进程 `EngineCore` 里，`Scheduler.schedule()` 必须拿到 `LOOKUP` 返回的命中词数才能给请求分配显存、填进派工单（`scheduler_output`）发给 NPU Worker。只要 `LOOKUP` 还没回结果返回 `None`，该请求就会被 `continue` 跳过，根本进不了计算环节（NPU 只能跑空单或只算旧请求，产生等待断档）。
- **两趟问答在高并发与双机 PP 下的放大效应**：这一机制问题在整个 **MP Mode 高并发（包括单机 TP 高压）** 下都存在——上游原版为了迁就慢速硬盘异步预取，规定第 1 趟 `lookup` 只返回 `None`、迫使客户端下一轮调度步再发第 2 趟 `query_prefetch_status` 取数字，哪怕纯内存 L1 在第 1 趟几微秒内早已查完，也会害请求白白错过一班几百毫秒的 NPU 计算车次；到了双机跨网 PP 下，还要多跑一趟几毫秒的跨机 TCP 往返，错失发车窗口的概率进一步倍增。

#### ③ 修改方案
- **服务端合并返回**（`lookup.py`）：新增 `lookup_with_result(key, tp_size)` Handler，内部连调 `self.lookup(key, tp_size)` + `return self.query_prefetch_status(key.request_id)`，纯内存 L1 当场在首包直接把整数命中块数捎回（若挂了慢盘尚未就绪返回 `None`，客户端自动无损退回原 `STATUS` 轮询）。
- **客户端能力探测与首包直读**（`vllm_multi_process_adapter.py`）：握手探测到服务端支持 `LOOKUP_RESULT_CAPABILITY` 后直接调用 `lookup_with_result`，`check_lookup_result()` 从首包直接提取整数命中数写入 `per_server[url]`，彻底省掉第 2 轮 RPC（实测双机决定性查询回包中位仅 **`5.9 ms`**）。

##### 📂 改动文件快速预览（除 `tests/` 外仅 5 个文件，与 GitHub 左侧目录树同序）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `lmcache/integration/vllm/vllm_multi_process_adapter.py` | 修改 | **★核心** | 新增 `pp_query_fastpath` 配置；启动时探测 `LOOKUP_RESULT_CAPABILITY`；发请求调 `lookup_with_result`；`check_lookup_result()` 从首包直读整数 `hits` |
| `lmcache/v1/multiprocess/custom_types.py` | 修改 | 常量定义 | 定义能力名常量 `LOOKUP_RESULT_CAPABILITY = "lookup_with_result"` |
| `lmcache/v1/multiprocess/modules/lookup.py` | 修改 | **★核心** | 服务端新增 `lookup_with_result()`：一趟完成提交并返回就绪命中数 |
| `lmcache/v1/multiprocess/server.py` | 修改 | 能力注册 | 服务端启动将 `LOOKUP_RESULT_CAPABILITY` 加入 `experimental_transfer` 对外宣告 |
| `lmcache/v1/multiprocess/transport/base.py` | 修改 | 传递胶水 | 在 `RequestClient` 声明 `lookup_with_result` `@rpc_method` |

---

### Commit 2/5：PP 多阶段查询单端见 `0` 立即短路推入计算队列（Early-Miss Short-Circuit）
- **GitHub 单笔 Diff**：[`7c5b1c55`](https://github.com/Dancekey/LMCache/pull/2/commits/7c5b1c551238e133b4ce1fd365f4696ce1a7eb53)
- 🔗 **所属绑定组**：**【功能组 B-1】**（第 2 步，纯 PP 专属快速放行）

#### ① 解决什么问题？
对于同一个 `LOOKUP` 请求，PP rank 0 或 rank 1 只要有任何一端返回了 `0`（没找到缓存），不管另一端查没查到、回没回包，当场判定命中为 `0` 直接推入本地计算队列，不再死等对端跨机回包试图恢复。

#### ② 问题背景
- **为什么不能“只恢复前半截层（PP0），从中间层接着算”？** 因为 LMCache 里只存了每一层 Attention 的 `K` 和 `V`，**没有存第 40 层传给第 41 层的中间激活值（`hidden_states`）**！如果 PP0 有 KV 但 PP1 返回 `0`，要想让 PP1 算出后 37 层的 KV，PP0 依然必须把这批词从头跑一遍前 40 层神经网络（含 MoE 层）才能产出传给 PP1 的激活矩阵。因此前缀跳过只能对**所有 PP 阶段都命中的公共前缀 `min(PP0, PP1)`** 生效。
- 冷启动预热或无重复前缀请求到来时，本机 PP0 Server 走本地通信 `0.1 ms` 就已经算出命中为 `0`（`min(0, PP1)` 铁定为 `0`），原版却仍要干等远端机器 PP1 跨网线回包后才放行调度。

#### ③ 修改方案
在 `vllm_multi_process_adapter.py` 的 `check_lookup_result()` 中加 8 行短路判断（Short-Circuit Evaluation）：只要任意一端返回最终整数 `0`，立即写入 `self._finished_lookup_results[request_id] = 0` 并 `return 0` 放行请求进入本地计算；尚未返回的远端在途控制 Future 仍留在原账本中按正常请求生命周期收尾，不破坏会话顺序。

##### 📂 改动文件快速预览（除 `tests/` 外仅 1 个文件，8 行核心代码）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `lmcache/integration/vllm/vllm_multi_process_adapter.py` | 修改 | **★核心** | 在 `check_lookup_result()` 首包内联分支与兜底 `STATUS` 分支中，遇到 `hits == 0` 立即写 `_finished_lookup_results[request_id] = 0` 并 `return 0` |

---

### Commit 3/5：【压测必现 160ms 卡点】PP1 写卡后台辅助流异步导出 IPC Event + 非写卡跳过建 Event
- **GitHub 单笔 Diff**：[`8a01a66d`](https://github.com/Dancekey/LMCache/pull/2/commits/8a01a66dde35b1a67a99223f16c4d8aec263714f)
- 🔗 **所属绑定组**：**【功能组 B-2】**（独立闭环皇冠级优化 Commit）

#### ① 解决什么问题？
消除双机高并发压测中 **PP1 写卡（16 号卡）Worker 进程主线程每步在提交 `STORE` 时原地同步阻塞高达 `160.33 ms`（导致整张 NPU 卡无法接下一批计算任务）** 的严重卡顿，同时省去每台另外 15 张非写卡每步白建无用硬件事件的开销。

#### ② 问题背景
- 按理说 `STORE` 在算完后只需往队列异步提交任务，不该卡住 Worker 的模型计算主线程；但双机 20 RPS 压测分段打点抓出了一个必现大坑：**PP1 写卡（16 号卡）的 Worker 主线程每步在 `wait_for_save()` 提交写缓存时，单步同步卡死 P90 高达 `160.332 ms`，整轮压测主线程光在交任务这一下就累计干等了 `11.712 秒`！**
- **根因**：Worker 把显存块交给 LMCache Server 异步拷贝前，要先录一个流事件 `event` 并调昇腾底层 `export_event(event, device)` 导出跨进程 IPC 句柄（相当于给 Server 开一张“等我这步算完你再拷”的凭证）。在昇腾 CANN 上，当前面的模型算子队列还没推进到该事件点时，**`export_event` 会死死攥着 Python GIL 锁原地同步干等硬件流追上来**！导致 Worker 主线程被钉在原地接不了下一步计算，直接制造出巨大的 NPU 空泡；此外每机另外 15 张不做 `STORE` 的只读卡每步也在白调 `create_recorded_event()`。

#### ③ 修改方案
1. **非写卡直接跳过建 Event**（`vllm_multi_process_adapter.py`）：`create_recorded_event(for_store=True)` 检测到当前卡不是 `is_kv_writer` 时直接 `return None`。
2. **后台单线程 + 独立辅助流异步导出（`ExportQueue` & `DeferredHandle`）**（`_ks_store_export.py`）：PP1 写卡主线程调 `exports.submit()` 零等待拿到一张占位欠条 `DeferredHandle` 塞进 ZMQ 队列，立刻回头去跑下一步 NPU 计算（同一 Batch 多条请求共用同一个 `event` 时直接复用同一张欠条只导出 1 次）；后台专用线程在新建的旁路辅助流 `aux_stream` 上先 `event.wait(aux_stream)`（此调用会释放 GIL 锁且不污染主计算流），等硬件追上后再调 `export_event` 填入真字节。
3. **ZMQ 队头驻留保序发送**（`mq.py`）：ZMQ 发送线程遇到还没导出完的 `DeferredHandle` 时，把它暂存在队头 `_ks_store_head` 并挂载完成唤醒回调后立即返回去收包（绝不阻塞收包轮询）；后台一导出完自动唤醒替换成真句柄按严格先后顺序发出。
- **实测效果**：PP1 模型主线程累计同步耗时从 **`11.712 s → 0.508 s`**，写入步 **P90 从 `160.332 ms` 暴降至 `1.968 ms`**！

##### 📂 改动文件快速预览（共 6 个文件，与 GitHub 左侧目录树同序）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `lmcache/_ks_store_export.py` | 新增 | **★最核心** | 实现后台单线程导出队列 `ExportQueue`（在独立辅助流上释放 GIL 等待并导出句柄）与占位凭证 `DeferredHandle` |
| `lmcache/_ks_store_submit_probe.py` | 新增 | 可选探针 | 仅在设置 `KS_STORE_SUBMIT_DIR` 时输出写提交分段耗时的装饰器（默认直接返回原函数，零开销） |
| `lmcache/integration/vllm/lmcache_mp_connector.py` | 修改 | 调用入口 | `wait_for_save()` 调 `create_recorded_event(for_store=True)` 传入写缓存标记 |
| `lmcache/integration/vllm/vllm_multi_process_adapter.py` | 修改 | **★核心** | ① 非 `is_kv_writer` 在 `create_recorded_event(for_store=True)` 直接 `return None`；② 为 PP1 Writer（16 号卡）初始化 `ExportQueue` |
| `lmcache/v1/multiprocess/transfer_context/worker_transfer.py` | 修改 | **★核心** | `submit_store()` 检测到 `_ks_store_exports` 时改调 `exports.submit(event, ...)` 拿 `DeferredHandle` 立即入队 |
| `lmcache/v1/multiprocess/transport/zmq_impl/mq.py` | 修改 | **★核心** | `process_outbound_task()` 遇到未完成的 `DeferredHandle` 先挂队头 `_ks_store_head` 让出轮询，导出完回调唤醒保序发出 |

---

### Commit 4/5：PP0 批量写缓存按 Batch 统一清理一次在途任务表 `_inflight_stores`
- **GitHub 单笔 Diff**：[`6362804a`](https://github.com/Dancekey/LMCache/pull/2/commits/6362804acc6d9144ee51cb454c2f6c083c88e635)
- 🔗 **所属绑定组**：**【功能组 B-3】**（独立单 Commit，局部微调项）

#### ① 解决什么问题？
消除 PP0 写卡（0 号卡）在一个 Batch 内批量提交多条 `STORE` 请求时，每交一条都全表重复扫描一遍在途任务列表询问硬件状态所带来的冗余 CPU 开销。

#### ② 问题背景
高并发下一个 Batch 常同时完成十几到几十条请求需要提交 `STORE`；原版 `batched_submit_store_requests()` 循环逐条调用 `submit_store()` 时，每次都会加锁把 `_inflight_stores` 里的所有旧任务从头到尾调一遍硬件事件 `query()` 清理已完成项——相当于几十毫秒内没变的同一堆旧任务，在同一个 for 循环里被重复扫了 $N$ 遍（$O(N \times M)$ 复杂度）。

#### ③ 修改方案
在 `worker_transfer.py` 中将清理逻辑抽成独立的 `prune_settled_stores()`；`batched_submit_store_requests()` 进入循环前集中调 **1 次** `prune_settled_stores()`，循环体内通过 `prune_inflight=False` 跳过逐条重复扫描（实测单 Batch 提交 P90 降 `0.506 ms`，属局部清理优化，对端到端 P90 影响较小）。

##### 📂 改动文件快速预览（除 `tests/` 外仅 2 个文件）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `lmcache/integration/vllm/vllm_multi_process_adapter.py` | 修改 | **★核心** | `batched_submit_store_requests()` 进循环前集中调 1 次 `prune_settled_stores()`，循环内跳过逐条扫描 |
| `lmcache/v1/multiprocess/transfer_context/worker_transfer.py` | 修改 | **★核心** | 抽出 `prune_settled_stores()`，给 `submit_store()` 增加 `prune_inflight: bool = True` 开关 |

---

### Commit 5/5：暴露 PP 空步判定接口与查询完成唤醒门铃钩子
- **GitHub 单笔 Diff**：[`a8377082`](https://github.com/Dancekey/LMCache/pull/2/commits/a8377082d7b313b8578fafc5906487b14403a6e6)
- 🔗 **所属绑定组**：**【功能组 B-6 三仓强绑定】**（第 1 部分，必须与 `vllm#2` C3 [`cc10be35`](https://github.com/Dancekey/vllm/pull/2/commits/cc10be358aab20cdae184e03275e11691dd339e8) + `vllm-ascend#2` C1 [`2e14cc84`](https://github.com/Dancekey/vllm-ascend/pull/2/commits/2e14cc8433dde86ccdebee9ccb9a3734de60b7ce) 绑在一起看）

#### ① 解决什么问题？
为 vLLM 调度进程（`EngineCore`）装上两个跨仓配合钩子：① 判断当前步 LMCache 是否没有任何实质读写/放块工作（`is_idle_pp_step`）；② 当 ZMQ 后台线程收到 `LOOKUP` 回包瞬间立刻按响门铃叫醒睡着的调度器（`set_pp_lookup_wakeup`）。

#### ② 问题背景
4000 条双机压测慢样本逐条对齐发现：虽然开启 `lookup_with_result` 后跨机查询回包回到客户端网卡中位数只需 **`5.9 ms`**，但因为此时 `EngineCore` 主线程要么往 PP2 流水线塞了空步、要么正阻塞在等前一批几百毫秒的老任务跑完，没人通知它回包到了，导致回包在客户端内存里白白躺了中位数 **`902.1 ms`** 才被下一轮 `schedule()` 读走！（注：此三仓绑定组为最新机制候选，已完成单测验证）。

#### ③ 修改方案
1. 在 `LMCacheMPConnectorMetadata` 新增 `is_idle_pp_step()`：当本步既无读写请求、也无抢占刷新和延迟放块时返回 `True`；
2. 在 `LMCacheMPConnector` / `LMCacheMPSchedulerAdapter` 新增 `set_pp_lookup_wakeup(wakeup: Event)`：每次发出查询 Future 时挂载 `future.add_done_callback(lambda _: wakeup.set())`，ZMQ 子线程一收到回包当场按铃唤醒 `EngineCore` 主线程。

##### 📂 改动文件快速预览（共 3 个文件）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `lmcache/integration/vllm/lmcache_mp_connector.py` | 修改 | 跨仓入口 | 新增 `set_pp_lookup_wakeup(wakeup: Event)` 供 `vllm` 引擎注册唤醒事件 |
| `lmcache/integration/vllm/lmcache_mp_metadata.py` | 修改 | **★核心** | 新增 `is_idle_pp_step()`，判断本步是否无任何读写/刷新/延迟释放工作 |
| `lmcache/integration/vllm/vllm_multi_process_adapter.py` | 修改 | **★核心** | 每次发出 `lookup` 或 `query_prefetch_status` 时给 Future 挂 `add_done_callback(lambda _: wakeup.set())` |

---

## 2.2 `Dancekey/vllm` · [PR #2](https://github.com/Dancekey/vllm/pull/2)（共 3 个 Commit）

---

### Commit 1/3：【高并发必现空窗】趁 NPU 计算上一步的等待空档提前接纳请求并发出 `LOOKUP`
- **GitHub 单笔 Diff**：[`afebc4fd`](https://github.com/Dancekey/vllm/pull/2/commits/afebc4fd0df39e6876f3f3793fc7a246872aabd1)
- 🔗 **所属绑定组**：**【功能组 B-4】**（引擎侧核心主力优化，与 `LMCache#2` C1 `lookup_with_result` 黄金搭档）

#### ① 解决什么问题？
解决 NPU 执行上一步长 Prefill（300~600ms）期间，`EngineCore` 进程死等计算结果、完全不收门外新请求，导致等 NPU 算完才一口气把积压请求塞入队列发 `LOOKUP`、100% 赶不上当步发车的问题。

#### ② 问题背景
- 回看 `EngineCore` 的主循环代码（`_process_input_queue()` → `_process_engine_step()`）：当上一班车正在 32 张 NPU 卡上跑几百毫秒前向计算时，CPU 上的 `EngineCore` 主线程其实闲着没事干，只是卡在共享内存 `mq.dequeue()` 上死等 Worker 算完回话。
- 这几百毫秒期间客户端新发来的请求全部积压在门外 `input_queue` 里没人理；直到 NPU 终于算完的那一瞬间，`EngineCore` 才一口气把积压请求全倒进来触发 `on_new_request` 发出跨机 `LOOKUP`（需 `~5.9 ms`），紧接着**下一微秒立刻调用 `schedule()`**——此时 `5.9 ms` 的跨机查询根本来不及返回，所有新请求全部拿到 `None` 被踢出本班车，眼睁睁多等一整轮几百毫秒！（单机 TP 高并发下同样存在此问题）。

#### ③ 修改方案
- 在共享内存通道 `shm_broadcast.py` 新增非消费轮询 `wait_readable_servicing(on_wait, deadline)`：当 Worker 还没算完、共享内存槽位还不可读时，`EngineCore` 主线程不再傻睡，而是每 `2 ms` 顺手调一次 `_admit_next_generation_request()` 从 `input_queue` 接纳新到的普通生成请求进入 `waiting` 队列并立即触发 LMCache `eager_prefetch` 把 `lookup_with_result` 发出去。
- **效果**：跨机查缓存的 `5.9 ms` 完全藏在了上一班车 NPU 计算的几百毫秒阴影里（计算与查询重叠），NPU 一算完，新请求的命中数早已就绪，当场零等待无缝上车！

##### 📂 改动文件快速预览（共 3 个文件，与 GitHub 左侧目录树同序）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `vllm/distributed/device_communicators/shm_broadcast.py` | 修改 | **★核心** | 新增 `wait_readable_servicing(on_wait, deadline)`：趁 Worker 未算完时每 2ms 回调 `on_wait()` |
| `vllm/v1/engine/core.py` | 修改 | **★核心** | 新增 `_admit_next_generation_request()` 接纳普通 `ADD` 请求入 `waiting` 提前触发 `LOOKUP`，挂到 `on_model_wait` |
| `vllm/v1/executor/multiproc_executor.py` | 修改 | 传递胶水 | 在 `execute_model` / `sample_tokens` 阻塞 `dequeue` 之前先调 `mq.wait_readable_servicing` |

---

### Commit 2/3：调度器步尾可选 20ms 等待内联 `LOOKUP` 回包与二次挑选
- **GitHub 单笔 Diff**：[`1c67d158`](https://github.com/Dancekey/vllm/pull/2/commits/1c67d158bf1d96577be17d1220d8478ac9b45298)
- 🔗 **所属绑定组**：**【功能组 B-5】**（可选开关项，跨仓依赖 `LMCache#2` Commit 1 [`130aecd3`](https://github.com/Dancekey/LMCache/pull/2/commits/130aecd3089c63bfe84771c16db0cdfe3600d2d0) 的内联查询结构）

#### ① 解决什么问题？
当某一步排班首轮挑完后算力预算（`token_budget`）还有剩余，而等待队列队头请求刚发出的内联 `LOOKUP` 恰好在路上只差几毫秒就到时，避免直接发走半空 Batch 浪费当步算力并让该请求多等一整步。

#### ② 问题背景
在引擎刚起步或突发请求刚到达（没有上一步长 Prefill 阴影可借用）时，请求刚进门立刻进了 `schedule()`，此时 `5.9 ms` 的跨机 `lookup_with_result` 还在网线上飞；原版 `schedule()` 扫一遍看到 `None` 就立刻结束排班，哪怕这班车还有很多空座也直接发走。

#### ③ 修改方案
在 `scheduler.py` 增加环境变量可选开关 `KS_LMCACHE_LOOKUP_TAIL_20MS=1`（默认关闭）：首轮排班后若预算未满且队头请求卡在 `pending_this_pass`，调 `_wait_inline_lookup()` 最多等 `20 ms`（一旦收到回包或任一端见 `0` 立即提前结束等待），随后执行一次 `second_pass` 二次挑选把刚拿到结果的请求补进当前 Batch。

##### 📂 改动文件快速预览（仅 1 个文件）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `vllm/v1/core/sched/scheduler.py` | 修改 | **★核心** | 首轮挑完若仍有预算且队头卡在 `pending_this_pass`，最多等 `20ms` 并在回包到达后执行 `second_pass` 补进本步 batch |

---

### Commit 3/3：PP2 异步调度遇到「纯空步」不白占流水槽位 + `LOOKUP` 回包瞬间唤醒发车
- **GitHub 单笔 Diff**：[`cc10be35`](https://github.com/Dancekey/vllm/pull/2/commits/cc10be358aab20cdae184e03275e11691dd339e8)
- 🔗 **所属绑定组**：**【功能组 B-6 三仓强绑定】**（引擎总控端，串联 `LMCache#2` C5 [`a8377082`](https://github.com/Dancekey/LMCache/pull/2/commits/a8377082d7b313b8578fafc5906487b14403a6e6) 与下方 `vllm-ascend#2` C1 [`2e14cc84`](https://github.com/Dancekey/vllm-ascend/pull/2/commits/2e14cc8433dde86ccdebee9ccb9a3734de60b7ce)）

#### ① 解决什么问题？
阻止 PP2 异步调度在“队列里所有请求都正在等跨机 `LOOKUP` 回包”时往宝贵的双槽流水线里塞入 `0-token` 空派工单，并在 `LOOKUP` 回包到达的 1ms 内瞬间唤醒调度器补发实心计算批次。

#### ② 问题背景
开启 PP2 异步调度（`step_with_batch_queue`）时，流水线队列 `batch_queue` 最多只能同时容纳 **2 个在途批次**（对应 PP0 和 PP1 两个阶段）。当场上只有 1 个老批次正在算、而等待队列里的新请求恰好都在等 `5.9 ms` 的跨机 `LOOKUP` 未返回时：
- 原版 `schedule()` 吐出一个 `0-token` 的空 `SchedulerOutput`，要么把它当真批次塞进第 2 个槽位白占坑位，要么直接走到底部阻塞死等前面那个几百毫秒的老批次算完——就算 1ms 后 `LOOKUP` 回包早就到了，`EngineCore` 也醒不过来，导致回包在内存里干躺 **`902 ms`**、PP 流水线空转一截！

#### ③ 修改方案
在 `core.py` 的 `step_with_batch_queue()` 中（通过 `KS_VLLM_PP_EMPTY_STEP_REFILL=1` 启用）：检测到 `_pp_is_empty_step(scheduler_output)` 为纯空步（既无计算词数，子插件 `is_idle_pp_step()` 也确认无 KV 收尾活）时，**绝不下发空单占槽位**，而是留着空闲槽位调 `_wait_for_pp_refill()` 同时监听“新请求进站、最老批次算完、或 `LMCache` 的 `_pp_lookup_wakeup` 门铃响起”——门铃一响当场循环重跑 `schedule()` 把刚查好的请求装车发出！

##### 📂 改动文件快速预览（共 5 个文件，与 GitHub 左侧目录树同序）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `vllm/distributed/device_communicators/shm_broadcast.py` | 修改 | 基础设施 | 新增 `reply_readable()` 非阻塞偷看最老的 Worker 回复是否已就绪可读 |
| `vllm/distributed/kv_transfer/kv_connector/v1/multi_connector.py` | 修改 | 跨仓胶水 | 聚合所有子插件（LMCache + Mooncake）的 `is_idle_pp_step()` 并向下转发注册 `set_pp_lookup_wakeup()` |
| `vllm/v1/core/sched/output.py` | 修改 | 可选打点 | 在 `SchedulerOutput` 增加可选抽样追踪字段 `pp_batch_trace_id: int | None = None` |
| `vllm/v1/engine/core.py` | 修改 | **★最核心** | `step_with_batch_queue()` 检测到 `_pp_is_empty_step()` 纯空步时**不下发 Worker、留空 PP 槽位**，监听 `_pp_lookup_wakeup` 门铃一响立刻重排发车 |
| `vllm/v1/executor/multiproc_executor.py` | 修改 | 传递胶水 | 在 `FutureWrapper` 新增 `poll()` 供 `_wait_for_pp_refill` 非阻塞检查最老在途 batch 是否完成 |

---

## 2.3 `Dancekey/vllm-ascend` · [PR #2](https://github.com/Dancekey/vllm-ascend/pull/2)（仅 1 个配套 Commit）

### Commit 1/1：`MooncakeConnectorMetadata` 空步判定配套接口
- **GitHub 单笔 Diff**：[`2e14cc84`](https://github.com/Dancekey/vllm-ascend/pull/2/commits/2e14cc8433dde86ccdebee9ccb9a3734de60b7ce)
- 🔗 **所属绑定组**：**【功能组 B-6 三仓强绑定】**（第 3 块拼图，配合 `LMCache#2` C5 与 `vllm#2` C3）

#### ① 解决什么问题？
在 P 节点通过 `MultiConnector` 同时挂载 LMCache 和 Mooncake 时，让兄弟插件 `MooncakeConnectorMetadata` 也能回答当前步是否为空闲步，避免 `MultiConnector` 因保守兜底永远判定“非空步”而使上面的空步留槽优化失效。

#### ② 问题背景
在 `vllm#2` C3 中，为了安全起见，外层 `MultiKVConnectorMetadata.is_idle_pp_step()` 要求**每一个子插件都明确返回 `True`** 才敢拦截空步（任何子插件没实现该方法时默认返回 `False`，以防漏掉某个插件需要在 Worker 侧执行的异步发送或释放动作）。由于线上配置同时挂了 LMCache 与 `vllm-ascend` 里的 `MooncakeConnector`，若不给 Mooncake 补上自检接口，空步拦截永远不会触发。

#### ③ 修改方案
在 `mooncake_connector.py` 的 `MooncakeConnectorMetadata` 中新增 4 行 `is_idle_pp_step()` 方法：当 `self.requests`、`self.requests_to_send` 和 `self.reqs_in_batch` 全为空时返回 `True`，打通三仓闭环。

##### 📂 改动文件快速预览（仅 1 个文件，4 行代码）
| 文件路径 | 动作 | 角色 | 这个文件改了什么 |
| --- | :---: | :---: | --- |
| `vllm_ascend/distributed/kv_transfer/kv_p2p/mooncake_connector.py` | 修改 | **★跨仓配套** | 在 `MooncakeConnectorMetadata` 新增 `is_idle_pp_step()`：`return not (self.requests or self.requests_to_send or self.reqs_in_batch)` |
