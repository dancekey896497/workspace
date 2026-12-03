# LMCache PR #7039 串讲与代码检视导读：可选 NUMA 分片锁页 L1 内存分配器

- **上游 PR**：[LMCache/LMCache#7039](https://github.com/LMCache/LMCache/pull/7039)（单提交 `3a75a0aa`，基于 `dev` `9f359d10`）
- **关联 RFC**：[LMCache/LMCache#6997](https://github.com/LMCache/LMCache/issues/6997)
- **本地完整代码目录**：`E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039`（下文所有源码链接点击即可直达对应文件与精确行号）

---

## 一、一句话总览与改动全景（开场 1 分钟）

本 PR 为独立多进程（MP）模式的 `lmcache server` 新增了一个**默认关闭的可选布尔开关 `--l1-numa-sharding`**（环境变量 `LMCACHE_L1_NUMA_SHARDING`，默认 `False`）。

- **未开启时（默认 `False`）**：分配器选择、单段连续内存描述符 `L1MemoryDesc`、后台渐进锁页、所有 L2 适配器及 P2P 行为与主干 **100% 一致，零开销、零行为变化**。
- **开启后（`True`）**：无需人工配置节点列表或配额参数，LMCache 在启动期自动发现当前进程允许访问的 NUMA 节点，按各节点实时 `MemFree` 进行**整数水位拉平（water-filling）**规划配额，并逐节点切换线程 CPU 亲和性同步分配一段对齐的锁页内存（`device_ops.alloc_pinned_ptr`），对外仍封装在**同一个 `L1MemoryManager`** 下保持轮询分配与全局统一 LRU 淘汰。

### 改动文件清单（共 9 个文件，`+1,670 / -7` 行）

| 分层 | 仓库相对路径 | 行数变化 | 一句话职责 |
| --- | --- | ---: | --- |
| **核心规划器（新增）** | [lmcache/v1/memory_allocators/numa_shard_planner.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_shard_planner.py) | `+271 / -0` | 纯 CPU 逻辑：发现进程可用 NUMA 拓扑，按 `MemFree` 水位拉平计算各节点对齐配额 |
| **分片分配器（新增）** | [lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py) | `+385 / -0` | 逐节点亲和锁页建池、跨片轮询/批量原子分配、异常逆序回滚与可重试 `close()` |
| **L1 管理分流（修改）** | [lmcache/v1/distributed/memory_manager/l1_memory_manager.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/memory_manager/l1_memory_manager.py) | `+21 / -2` | 按开关创建分片分配器；对分片池的 `get_l1_memory_desc()` 返回 `None` |
| **配置与守卫（修改）** | [lmcache/v1/distributed/config.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/config.py) | `+145 / -5` | 注册 CLI 开关、解析环境变量优先级、快速拦截单区域连续内存互斥项 |
| **MP 启动入口（修改）** | [lmcache/v1/multiprocess/http_server.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/multiprocess/http_server.py) · [server.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/multiprocess/server.py) | `+13 / -0` | 在建池前把 MP 层的 `p2p_enabled` 与 `supported_transfer_mode` 传入互斥守卫 |
| **单测与文档（新增/改）** | [test_numa_sharded_pinned_allocator.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/tests/v1/memory_allocators/test_numa_sharded_pinned_allocator.py) · [numa-sharded-l1.md](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/docs/design/v1/memory_allocators/numa-sharded-l1.md) · [configuration.rst](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/docs/source/mp/configuration.rst#L525-L538) | `+835 / -0` | 覆盖拓扑/水位/跨片回滚/重试释放/分片 OFF 零回归单测，以及镜像设计文档和 CLI 文档 |

---

## 二、问题背景与物理根因（为什么要改？）

### 1. 业务部署形态
在 LMCache MP 独立服务架构下，同一台多 NUMA 宿主机（如 8 NUMA 节点、16 卡服务器）上同时运行两类长生命周期进程：
1. **独立 `lmcache server` 进程**：在主机 DRAM 中持有数百 GiB（例如 480 GiB）的锁页 L1 KV 缓存池，且在**推理引擎单独重启时保持 L1 池常驻不释放**；
2. **同机推理引擎 Worker 进程**：各卡 Worker 也会在同机 DRAM 上分配大块锁页 Host Buffer 用于高带宽 H2D/D2H 传输（例如动态专家权重/参数卸载镜像、预取 Staging Buffer 等）。

### 2. 原有实现为什么会引发性能退化？
默认情况下，`L1MemoryManager` 使用 `LazyMemoryAllocator`：先通过 `torch.empty` 预留**一整段连续虚拟地址空间**，再按 64 MB 粒度在后台线程渐进锁页（Pin）。

当 `lmcache server` 先于推理 Worker 锁定 480 GiB 大池（或推理引擎后续单独重启而 L1 池已常驻）时：
- **局部 NUMA 枯竭**：单进程连续大池的物理页往往集中落在少数几个 NUMA 节点上，把这些节点的 `MemFree` 吃干；
- **跨 NUMA 远端落页与内存控制器（IMC）扇入拥挤**：后启动的同机推理 Worker 在本地 NUMA 节点拿不到空闲页，被迫跨 NUMA 分配远端内存，且 16 卡并发 H2D DMA 流量汇聚到剩余少数几个 DDR 内存控制器上争抢带宽；
- **木桶效应放大**：TP/PP 推理每步存在集合通信同步，最慢的几个受挤占 Rank 直接拖慢整步延迟。在我们的分配顺序微基准测试中（8 NUMA / 16 卡主机，先建 `120 × 4 GiB` 锁页池再跑 16 卡每步 ~323 MB H2D），H2D 中位延迟在两台机器上分别劣化至基线的 **2.22×（`12.54 → 27.83 ms`）** 与 **3.96×（`11.12 → 44.03 ms`）**。
- **为什么调整启动顺序不够？** 冷启动虽然可以强行规定“先起推理再起 Cache”，但一旦线上推理引擎单独重启复用常驻 L1 池，480 GiB L1 早已钉死在内存里，问题立刻复发。因此必须从 **L1 池自身的跨 NUMA 均衡分配** 解决。

---

## 三、优化思路与三大架构权衡（检视高频追问点）

> [!IMPORTANT]
> 检视时最容易被问到的三个“为什么这么设计”，核心逻辑如下：

### 权衡 1：为什么在单个 `L1MemoryManager` 下做 `NumaShardedPinnedAllocator`，而不直接配 8 个 `--l1-manager`？
- 如果拆成 8 个独立的 `DramL1Manager`：
  1. **写入策略变味**：主仓默认 `OrderedWritePolicy` 会**先写满第 1 个 60 GiB 池，溢出才写第 2 个池**，运行期 DMA 带宽依然集中在单节点，失去跨 NUMA 轮询打散效果；
  2. **淘汰语义改变**：8 个 `L1Manager` 各自维护独立的局部 LRU 队列，破坏了原本全池统一的全局 LRU 淘汰顺序。
- 做成单个 `NumaShardedPinnedAllocator`：对外仍然是**唯一一个 L1 池**，单次分配跨节点轮询（Round-Robin）打散带宽，淘汰仍由上层同一个 `L1EvictionController` 执行**全局统一 LRU**，缓存命中率语义零变化。

### 权衡 2：为什么要继承 `LazyMemoryAllocator`，但启动期却改为“同步全池 Pin”？
- **继承 `LazyMemoryAllocator` 的原因（零侵入复用异步 DMA 快路径）**：
  主仓 `gpu_ops.py` 等传输路径通过 `isinstance(memory_obj.parent(), LazyMemoryAllocator)` 判断是否走原生异步分块 DMA 拷贝。核对底层 `append_split` 实现后确认：只要把分配出的 `MemoryObj.parent_allocator` 设为 `self`，且每个 `MemoryObj` 完整落在单个锁页分片内部，原生 DMA 路径直接就能零修改工作。同时我们覆写了 `get_underlying_buffer()` 与 `get_address_manager()` 显式抛 `RuntimeError`，防止任何单缓冲区代码误调。
- **启动期同步全池 Pin（`device_ops.alloc_pinned_ptr`）的原因**：
  1. 在昇腾等平台上，几百 GiB 大池若先 `torch.empty` 再分块 `HostRegister` 偶发报注册错误（`507899`），直接调底层 `alloc_pinned_ptr`（CUDA `cudaHostAlloc` / NPU `aclrtMallocHost`）最稳健；
  2. 如果留给后台线程慢慢扩池，扩池期间切当前线程 CPU 亲和性或与推理进程并发抢页仍存在不确定性；在启动期花十余秒一次性按节点水位建好整池，运行期零后台锁竞争（因此在启用分片时 `--l1-init-size-gb` 不生效）。

### 权衡 3：为什么不用复杂参数，而是“单一布尔开关 + 内部无参水位拉平 + 单区域特性快速失败”？
- **无参水位拉平**：宿主机启动时各节点已有占用未必均匀（例如某几个节点已有系统服务占用）。采用整数 `divmod` 水位拉平（water-filling），能自动把**分配后的预计剩余 `MemFree` 拉到同一水平线**：空闲均衡时自动等分；个别节点紧张时自动少分甚至分 `0`，无需运维手算每节点配额。若容器需要限制节点范围，直接用标准 `cpuset.cpus` / `cpuset.mems` 或 `numactl --cpunodebind`，规划器会自动取交集。
- **单区域特性快速失败**：分片池物理上由 $k$ 段不连续虚拟地址组成，无法注册成单块 RDMA MR 或 POSIX SHM。因此 `get_l1_memory_desc()` 诚实返回 `None`，并在启动最早期直接拦截 P2P、`nixl_store` / `mooncake_store(rdma)`、非 `lmcache_driven` 等依赖单块连续内存的配置，毫秒级报出明确原因。

---

## 四、端到端生命周期全景图

```mermaid
flowchart TD
    CLI["CLI 启动: lmcache server --l1-size-gb 480 --eviction-policy LRU --l1-numa-sharding"] --> Parse["config.py: parse_args_to_config() 解析 CLI 优先于 LMCACHE_L1_NUMA_SHARDING"]
    Parse --> PostInit["L1MemoryManagerConfig.__post_init__(): 校验 use_lazy 与后端 is_pin_supported"]
    PostInit --> Guard["validate_l1_numa_sharding_compatibility(): 拦截 P2P / 单区域 L2 / 非 lmcache_driven / GDS"]
    Guard --> Factory["l1_memory_manager.py: create_memory_allocator() 分流"]
    Factory -- "use_numa_sharding == False (默认)" --> Orig["原有 LazyMemoryAllocator (100% 零变化)"]
    Factory -- "use_numa_sharding == True" --> Init["NumaShardedPinnedAllocator.__init__()"]

    subgraph Startup["启动期：拓扑发现 + 水位规划 + 逐节点锁页建池"]
        Init --> Discover["numa_shard_planner.discover_process_numa_nodes()<br/>online ∩ MemTotal>0 ∩ sched_getaffinity ∩ Mems_allowed_list"]
        Discover --> Plan["numa_shard_planner.plan_numa_shards()<br/>64KiB 对齐块整数 divmod 水位拉平"]
        Plan --> Loop["遍历 ShardPlan: 临时 sched_setaffinity(plan.cpus)<br/>-> device_ops.alloc_pinned_ptr() -> 校验 ptr % align == 0<br/>-> TensorMemoryAllocator 封装 (失败逆序回滚)"]
    end

    Loop --> Runtime["运行期：单 L1MemoryManager 统一服务"]
    subgraph RunOps["运行期读写与淘汰"]
        Runtime --> Alloc["allocate() / batched_allocate()<br/>跨分片 _rr_cursor 轮询；单片不够时跨片凑齐，OOM 原子回滚"]
        Runtime --> Free["free() / batched_free()<br/>按 ptr 落点查 _shard_for_ptr() 分组归还"]
        Runtime --> Evict["get_memory_usage() 汇总全片 (used, total)<br/>驱动上层全局单一 LRU 淘汰"]
    end

    RunOps --> Close["关服期：close() 持锁同步设备 + 逆序 free_pinned_ptr (异常分片保留可重试)"]
```

---

## 五、核心对象与方法逐段源码串讲（现场看代码主线）

现场带看代码时，建议按 **「配置守卫 → 工厂分流 → 规划器 → 分片分配器」** 四个模块顺序展开：

---

### 模块 1：配置解析与兼容性守卫
**文件**：
- [lmcache/v1/distributed/config.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/config.py)
- [lmcache/v1/multiprocess/http_server.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/multiprocess/http_server.py#L311-L315)
- [lmcache/v1/multiprocess/server.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/multiprocess/server.py#L392-L396)

#### 1.1 配置字段与环境变量隔离
- **位置**：[_env_l1_numa_sharding](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/config.py#L262-L274)、[L1MemoryManagerConfig](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/config.py#L312-L382)、[parse_args_to_config](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/config.py#L1408-L1413)
- **核心设计**：
  - `L1MemoryManagerConfig.use_numa_sharding` 默认值固定为字面量 `False`，**不在 dataclass 默认值里读环境变量**——防止全仓近百处内部脚本/单测直接 `L1MemoryManagerConfig(...)` 时被机器残留环境变量暗中改写。
  - 环境变量 `LMCACHE_L1_NUMA_SHARDING` **只在 CLI 入口 `parse_args_to_config()`** 中解析，且显式传入 `--l1-numa-sharding` / `--no-l1-numa-sharding` 时覆盖环境变量；若与 `--l1-manager` JSON 混用则直接抛 `ValueError`（[L1328-L1341](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/config.py#L1328-L1341)）。
  - 在 `__post_init__`（[L363-L373](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/config.py#L363-L373)）中，先检查 `use_lazy`（拦截 `--no-l1-use-lazy` / Hugepages / DevDAX），再检查 `current_device_spec.is_pin_supported`（纯 CPU 环境给出准确的“不支持内存锁定”报错）。

#### 1.2 单区域互斥守卫 `validate_l1_numa_sharding_compatibility()`
- **位置**：[_l1_config_memory_tags & validate_l1_numa_sharding_compatibility](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/config.py#L920-L989)、[l1_exposes_single_memory_region](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/config.py#L992-L1011)
- **关键实现细节**：
  ```python
  if not any(c.memory_config.use_numa_sharding for c in config.l1_manager_configs):
      return
  ```
  1. **第 1 行快速退出**：只要没开分片，函数立即 `return`，对不使用该特性的用户做到**零开销、零误伤**。
  2. **按 `MemoryTags` 精准定位 L2 绑定的 L1 池**：遍历 `config.l2_adapter_config.adapters`，若 `requires_single_l1_memory_region(adapter_config)` 非空（如 `nixl_store`、`nixl_store_dynamic`、`mooncake_store` RDMA），按与 `StorageManager` 完全一致的 `get_wanted_l1_memory_tags()` 顺序匹配它实际选中的 L1 池；仅当被选中的池开启了分片时才报错，多池场景下绝不误杀其他池。
  3. **两阶段调用**：配置构造期先拦 L2 适配器与 GDS L1；进入 MP 服务入口 [http_server.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/multiprocess/http_server.py#L311-L315) 和 [server.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/multiprocess/server.py#L392-L396) 后，再把 `p2p_enabled` 和 `supported_transfer_mode` 传入做完整拦截，确保在真正分配几百 GiB 内存前毫秒级报错。

---

### 模块 2：L1 内存管理器分流层
**文件**：[lmcache/v1/distributed/memory_manager/l1_memory_manager.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/memory_manager/l1_memory_manager.py)

这个文件只动了两处，非常干净：
1. **工厂函数 `create_memory_allocator()`**（[L59-L71](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/memory_manager/l1_memory_manager.py#L59-L71)）：当 `config.use_lazy and config.use_numa_sharding` 为真时构造 `NumaShardedPinnedAllocator`，否则原路返回 `LazyMemoryAllocator`。
2. **内存描述符 `get_l1_memory_desc()`**（[L206-L231](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/memory_manager/l1_memory_manager.py#L206-L231)）：新增 `elif isinstance(self._allocator, NumaShardedPinnedAllocator): return None`，完全不碰 `lazy_memory_allocator.py` 原文件，且天然通过 `mypy` 类型窄化。另外第 186 行原有的 `if hasattr(self._allocator, "get_memory_usage"): return self._allocator.get_memory_usage()` 直接复用来汇总多分片使用量。

---

### 模块 3：NUMA 拓扑发现与水位拉平规划器
**文件**：[lmcache/v1/memory_allocators/numa_shard_planner.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_shard_planner.py)

纯算法与 Linux sysfs 解析模块，不依赖任何 GPU/NPU 运行时，包含 **2 个不可变数据类 + 2 个核心函数**：

#### 3.1 核心数据对象
- **`NumaNodeInfo(node_id, cpus, mem_total_bytes)`**（[L28-L33](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_shard_planner.py#L28-L33)）：描述一个当前进程既能绑核又有物理内存的可用 NUMA 节点。
- **`ShardPlan(node_id, size_bytes, cpus)`**（[L37-L42](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_shard_planner.py#L37-L42)）：规划器输出的单节点建池任务单（在哪个节点、绑哪些核、分配多少对齐字节）。

#### 3.2 拓扑发现 `discover_process_numa_nodes()`（[L124-L186](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_shard_planner.py#L124-L186)）
- 对四项条件取严格交集：
  1. `/sys/devices/system/node/online` 在线节点；
  2. `/proc/thread-self/status` 中的 `Mems_allowed_list:`（遵守容器 `cpuset.mems`）；
  3. 节点 `meminfo` 中 `MemTotal > 0`（自动跳过纯 CPU 无内存节点）；
  4. 节点 `cpulist` 与 `os.sched_getaffinity(0)` 的交集非空（遵守容器 `cpuset.cpus` 或 `numactl --cpunodebind`）。
- 若宿主机无 sysfs NUMA 目录（如单节点/非 NUMA 环境），平滑退化为单节点 `node 0`。

#### 3.3 水位拉平算法 `plan_numa_shards()`（[L206-L271](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_shard_planner.py#L206-L271)）
- **规划块粒度**：`effective_align = max(align_bytes, 65536)`（64 KiB 兼顾 4K/64K 页大小，同时让 480 GiB 大池只需算约 786 万个整数块，微秒级完成）。
- **核心不动点迭代（[L255-L271](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_shard_planner.py#L255-L271)）**：
  ```python
  active = list(nodes)
  while True:
      surplus = sum(avail_blocks[n.node_id] for n in active) - need_blocks
      floor_level, rem_surplus = divmod(surplus, len(active))
      next_active = [n for n in active if avail_blocks[n.node_id] > floor_level]
      if len(next_active) == len(active):
          break
      active = next_active
  ```
  - **直观例子**：假设 4 个节点当前 `MemFree` 为 `[180, 180, 10, 10] GiB`（总空闲 380 GiB），请求建池 `need = 240 GiB`：
    - 第 1 轮：总富余 `surplus = 380 - 240 = 140`，4 个节点平均目标剩余水位 `floor_level = 35 GiB`。节点 2、3 当前只有 `10 GiB <= 35 GiB`，根本不够留 35 GiB，于是自动移出 `active`（分得配额 `0`）！
    - 第 2 轮：`active` 只剩节点 0、1（共 360 GiB），`surplus = 360 - 240 = 120`，目标剩余水位 `floor_level = 60 GiB`。节点 0、1 都 `> 60 GiB`，迭代收敛！最终节点 0、1 各分 `180 - 60 = 120 GiB`，分配后四节点剩余空闲变为 `[60, 60, 10, 10] GiB`——**既保护了原本就紧张的节点 2、3，又让宽裕节点分配后水位完全持平**。
- **低 `MemFree` 兜底（[L245-L253](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_shard_planner.py#L245-L253)）**：当宿主机因大量可回收 Page Cache 导致账面 `sum(MemFree) < total_bytes` 时，打印 `WARNING` 并调用 `_split_even` 尝试跨节点均分（由内核在分配时自动回收 Page Cache，绝不越权写 `/proc/sys/vm/drop_caches`）。

---

### 模块 4：多分片锁页分配器核心实现
**文件**：[lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py)

这是整个 PR 最核心的类 `NumaShardedPinnedAllocator(LazyMemoryAllocator)`，内部维护分片描述符 `_Shard` 列表：

```python
@dataclass
class _Shard:
    node_id: int
    ptr: int                        # 底层 alloc_pinned_ptr 返回的锁页基址
    size_bytes: int                 # 分片字节大小
    buffer: torch.Tensor            # 零拷贝封装的 uint8 Tensor 视图
    allocator: TensorMemoryAllocator # 负责片内空闲块切分与合并的子分配器
    released: bool = False          # 关服释放状态标记
```

按生命周期看它的 **5 组关键方法**：

#### 4.1 构造函数 `__init__()`：亲和性引导建池与异常逆序回滚（[L49-L161](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L49-L161)）
1. **原生后端就绪与设备绑定**（[L72-L77](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L72-L77)）：调 `device_ops.ensure_native()`，记录当前设备 `_owner_dev` 并执行 `torch_dev.set_device(self._owner_dev)`。
2. **逐节点切亲和性锁页分配**（[L98-L134](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L98-L134)）：
   - 先保存原线程 `orig_affinity`；对每个 `plan` 调 `os.sched_setaffinity(0, plan.cpus)`，使接下来的 `device_ops.alloc_pinned_ptr(plan.size_bytes, 0)` 按首次接触/本地策略落在目标 NUMA 节点；
   - **拿到非零 `ptr` 的第一时间就 `acquired.append((plan.node_id, ptr))`**，紧接着校验 `ptr % align_bytes == 0`（若未对齐也能纳入回滚释放，绝不泄漏锁页内存）；
   - 用 `ctypes` + `torch.frombuffer` 零拷贝包成 `torch.uint8` Tensor，交给片内 `TensorMemoryAllocator` 管理；`finally` 块保证无论成败都恢复原线程 `orig_affinity`。
3. **半途失败逆序回滚**（[L137-L148](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L137-L148)）：若第 $k$ 个分片 OOM 或对齐失败，捕获 `BaseException` 将 `acquired` 中已拿到的前 $k-1$ 个分片逆序调 `_free_ptr` 释放干净再重抛异常。成功则打印各节点分配前后的 `MemFree` 实测变化日志。

#### 4.2 单块轮询分配 `allocate()`（[L163-L195](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L163-L195)）
- 持 `self._lock` 从 `self._rr_cursor` 开始遍历各分片；命中首个有空间的 `shard.allocator.allocate(...)` 后推进 `_rr_cursor = (idx + 1) % n`，并把 `obj.parent_allocator = self` 指向分片分配器自身（确保下游 DMA 识别为 `LazyMemoryAllocator` 实例）。

#### 4.3 批量跨片原子分配 `batched_allocate()`（[L197-L263](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L197-L263)）
这是运行期最精巧的一段逻辑，分两步走：
1. **单片快路径（[L231-L246](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L231-L246)）**：从 `_rr_cursor` 起找第一个空闲容量 `>= unit_bytes * batch_size` 的分片，一次 `shard.allocator.batched_allocate` 整批拿下并推进轮询游标（常见未满池状态一次命中）。
2. **跨片凑齐与 OOM 原子回滚（[L248-L263](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L248-L263)）**：当没有任何单个分片能独立装下整批请求（但多片合起来够用）时，依次从各片逐块 `allocate` 收集到 `collected`：
   - 凑满 `batch_size` 个对象后立即返回（每个 `MemoryObj` 自身仍在所属单片内连续，完全满足 DMA 要求）；
   - **若遍历完全部分片仍凑不够 `batch_size`**：将 `collected` 中刚取出的临时对象逐一归还原分片（`shard.allocator.free`）再返回 `None`，**绝不产生半批残余泄漏**，随后由上层 `L1MemoryManager` 返回 `OUT_OF_MEMORY` 触发全局 LRU 淘汰。

#### 4.4 归还、水位统计与单缓冲区防御方法（[L265-L350](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L265-L350)）
- **`_shard_for_ptr(ptr)`**（[L381-L385](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L381-L385)）：用 `shard.ptr <= ptr < shard.ptr + shard.size_bytes` 线性匹配（最多 8~16 个分片，几次整数比较即可定位）。`batched_free()` 先按所属分片归组再调各片的 `batched_free`。
- **`get_memory_usage()`**（[L314-L323](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L314-L323)）：汇总全部分片的 `(total - free, total)`，让 `L1EvictionController` 把所有分片当作一个整体判断水位线（例如 80% 触发淘汰）。
- **`get_underlying_buffer()` / `get_address_manager()`**（[L325-L345](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L325-L345)）：显式抛 `RuntimeError`，补齐继承契约。

#### 4.5 关服同步与可重试释放 `close()` & `_free_ptr()`（[L352-L379](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L352-L379)）
- `_free_ptr(ptr)` 在释放前执行 `torch_dev.synchronize(self._owner_dev)` 与 `torch_dev.set_device(self._owner_dev)`，确保等完该设备上的在途异步 DMA 并切回分配设备默认 Context，再调 `device_ops.free_pinned_ptr(ptr)`。
- `close()` 全程持 `self._lock`，置 `self._closed = True` 阻断后续分配，按分配逆序释放各分片；若某一片释放抛异常，记录日志并保留未释放分片在 `self._shards` 中，允许上层重试 `close()`。

---

## 六、质量保障：如何证明“既修好了问题，又绝不影响别人”？

### 1. 对未开启分片用户（Default OFF）的零影响防线
专门在 [test_non_users_default_off_zero_regression](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/tests/v1/memory_allocators/test_numa_sharded_pinned_allocator.py#L398-L511) 中逐一锁死了存量场景：
- 机器残留 `LMCACHE_L1_NUMA_SHARDING=true` 时，Python 代码直接构造 `L1MemoryManagerConfig(...)` 仍保持 `False`；
- 分片 OFF + `mooncake_store(rdma)`、`nixl_store`、P2P、`engine_driven`、GDS L1、纯 CPU 自动退化、手工构造缺省 `argparse.Namespace` 全部正常通过；
- 存量回归套件（`test_l1_single_region`、`test_l1_memory_manager`、`test_gds_l1_config`、`test_eviction_extra_logging`、`test_arc_eviction_policy`）共 **59 项测试全绿**，`mypy` / `ruff` / `isort` / `codespell` / 模块依赖门禁零告警。

### 2. 已验证实测效果与待补项（坦诚透明汇报）
- **早期昇腾 480 GiB 分片原型实测**：8-NUMA 主机 A 上 480 GiB 8 分片建池耗时 **13.58 s**，同机 16 卡 H2D 中位延迟从退化态恢复至 **11.07 ms**（最慢卡中位 **11.17 ms**），逐字节回读一致，`close()` 后全机 `MemFree` 从 `554.8 GiB` 完整恢复至 `1042.3 GiB`；双机 MP 2,048-token 冷存热取及推理引擎单独重启复用常驻 KV 均验证通过。
- **合入前待补闭环（RFC #6997 §6.2）**：待拿到设备窗口后，在当前最新单提交 `3a75a0aa` + 配套插件上补一组严格单变量对照（仅切 `--no-l1-numa-sharding` vs `--l1-numa-sharding`）数据回填至 PR，即可解除 Draft 转正式合入评审。

---

## 七、下午现场共享屏幕带看顺序（10 分钟速查表）

| 顺序 | 耗时 | 点开文件与行号 | 现场讲解重点一句话 |
| --- | --- | --- | --- |
| **Step 1** | 1.5 min | [numa-sharded-l1.md](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/docs/design/v1/memory_allocators/numa-sharded-l1.md#L1-L40) | 对着 ASCII 架构图讲清问题根因（大池吃干局部 NUMA）和单 `L1MemoryManager` 方案 |
| **Step 2** | 2 min | [config.py#L930-L989](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/config.py#L930-L989) · [l1_memory_manager.py#L59-L71](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/distributed/memory_manager/l1_memory_manager.py#L59-L71) | 展示默认 `False` 第 1 行直接返回（不影响别人），开启后如何拦截单区域冲突并分流 |
| **Step 3** | 2.5 min | [numa_shard_planner.py#L124-L271](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_shard_planner.py#L124-L271) | 看四重拓扑交集与 20 行 `divmod` 水位拉平算法（自动跳过紧张节点、拉平剩余空闲） |
| **Step 4** | 3 min | [numa_sharded_pinned_allocator.py#L85-L263](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L85-L263) · [L352-L385](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/lmcache/v1/memory_allocators/numa_sharded_pinned_allocator.py#L352-L385) | 看逐片切 CPU 亲和性锁页 + 异常逆序回滚、跨片 `batched_allocate` 原子回滚、加锁可重试 `close()` |
| **Step 5** | 1 min | [test_numa_sharded_pinned_allocator.py#L398-L511](file:///E:/work/ks/repos/lmcache-l1-numa-sharded-pr7039/tests/v1/memory_allocators/test_numa_sharded_pinned_allocator.py#L398-L511) | 展示专门守护存量用户的零回归测试与全套静态门禁通过结果 |
