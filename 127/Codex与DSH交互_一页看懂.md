# Codex 与 DSH 的交互（精简版）

> 一句话：Codex 写任务，Windows 上的脚本通过 SSH 交给容器里的 DSH 执行，结果落成本地 JSON，Codex 读完再决定下一步。

## 先说清楚在哪儿跑

**所有 Python 脚本都在 Windows 上运行，容器里只运行 DSH。**

`dsh_dispatch.py` 在 Windows 上启动一条命令：`ssh 用户@主机 docker exec -i 容器 dsh sdk`。任务从这条连接的输入端写进去，DSH 的执行过程和“本轮结束”信号从输出端原路回来。脚本等到 DSH 说做完了，写好 JSON 就退出。DSH 从不主动联系任何人，远端也不放任何 `.py`。

## 四个脚本

![Codex 下发任务，dsh_dispatch.py 收到 DSH 的结果后写 JSON；run_stage.py 汇总后按需调用 queue_receipt.py 通知原对话](figures/dsh-files-and-actions.png)

| 脚本 | 谁启动 | 做什么 | 留下什么 |
| --- | --- | --- | --- |
| [dsh_dispatch.py](source/dsh_dispatch.py) | `run_stage.py`，也能单独跑 | 一条 SSH 连到一台机器的 DSH，发任务、收结果 | 单机结果 JSON |
| [run_stage.py](codex-dsh-queue/scripts/run_stage.py) | Codex，每个阶段启动一次 | 让每台目标机器各走一次 `dsh_dispatch`，全部返回后汇总 | `begin.json`、`result.json` |
| [queue_receipt.py](source/queue_receipt.py) | `run_stage.py` 在最后调用 | 用 `codex queue --resume` 给原对话发一条“结果在哪”的消息 | `queue.json` |
| [wait_stage.py](source/wait_stage.py)（可选） | 原对话自己 | 原对话还开着时，原地等 `result.json` 出现 | 无 |

`run_stage.py` 的 11-24 实跑原版见 [历史阅读副本](codex-dsh-queue/references/run_stage_20261124.py.txt)。`resource_watch.py`、`host_clearance.py` 用来查设备占用，不在这条链里。

**阶段**就是多步计划里的一步。11-24 那次实跑分三个阶段：先 `npu-smi info`，再 `cat /etc/os-release`，最后 `lscpu`。**每台机器各一次**，指的是 `run_stage.py` 开两个线程，分别给 12 和 137 各开一条 SSH，同时执行同一条命令。两台都回来后写 `result.json`，脚本退出，下一阶段要等 Codex 看完结果再启动。

## 结果怎么回到 Codex

分两种情况，取决于原对话这一轮还在不在。

**原对话还在等。** 靠的是进程退出，不靠轮询。Codex 用终端工具运行脚本，这个工具会一直卡到脚本退出，再把输出和退出码交回给 Codex，Codex 按输出里的路径去读 JSON。命令要是跑太久被转到后台，就再跑一次 `wait_stage.py`：它每秒看一眼文件，读到就退出，又回到“进程退出即通知”。全程模型自己不反复读文件。

**原对话已结束本轮。** 那就得有一个进程替它活着等。启动时用 `Start-Process` 把 `run_stage.py --handoff queue` 单独放到后台；原对话结束后它照样运行，等两条 SSH 返回、写好 `result.json`，再调用 `queue_receipt.py` 把消息塞进原对话。Codex 桌面端收到消息，原对话开始新的一轮，去读文件、做决定。如果后台只跑了 `dsh_dispatch.py`，它写完 JSON 就退出，**不会有任何通知**。

| 文件 | 说明什么 |
| --- | --- |
| `result.json` | 真正的执行结果，Codex 据此判断 |
| `queue.json` | 只说明消息已入队。原对话里出现消息才算送达，有新动作才算接手 |

## 重复通知与漏通知

同一阶段如果两条路都走了，就会**重复**：原对话已经直接读过结果，后台又把同一份结果发来一次。

- 11-24 的历史版没有防护，脚本最后一定入队。那次没出事，是因为原对话只靠消息接手。
- 打包版启动时必须二选一：`--handoff wait` 完全不发通知，`--handoff queue` 只发一次；同一阶段不能重复启动，`queue.json` 也会挡住重发。剩下的缺口是：选了 `queue`，原对话却还开着并自己读了结果。

反过来还有**漏通知**：选了 `wait`，原对话中途结束，就没人通知它，只能回来手动读 `result.json`。

## 三条使用规则

1. 原对话留着等，就用 `wait`，在前台跑。
2. 原对话要先结束，就用 `queue`，放到后台跑；之后别再主动去读这个阶段的结果，等消息。
3. 收到疑似重复的消息，按任务号（如 `work-01-stage-02`）核对，处理过就忽略，不要因此再启动一次下一阶段。

## 实测到哪一步

| | 历史实跑（2026-11-24） | 打包版 [codex-dsh-queue.zip](codex-dsh-queue.zip) |
| --- | --- | --- |
| 做法 | 写死 12/137、三个只读命令，每阶段必定入队一次 | 通用节点和任务，`wait` / `queue` 二选一 |
| 防重复 | 无 | 二选一 + 同阶段不可重提 + `queue.json` 去重 |
| 验证 | 桌面开着时，三个阶段都收到消息并继续；桌面关闭后的唤醒没测 | 只做了本地模拟，没和真实 DSH、桌面对话联跑 |

原始记录在 `output/05_当前环境与实验准备/20261124_双机DSH三阶段回传/`。命令写法和换用其他 Agent 的接法见 [Codex与DSH的交互流程.md](Codex与DSH的交互流程.md)，脚本清单见 [协作包 README](codex-dsh-queue/README.md)。
