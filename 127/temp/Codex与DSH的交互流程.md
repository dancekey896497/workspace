# Codex 和 DSH 怎么互相交任务与回执

**Codex 决定做什么，`dsh_dispatch.py` 负责把任务交给 DSH，容器里的 DSH 实际执行任务。** DSH 结束这一轮后，本地脚本收结果、写文件。原 Codex 对话读完文件，再决定要不要发下一轮。

完整的脚本清单、skill 本体和两种接手方式的命令见 [协作包说明](codex-dsh-queue/README.md) 与 [压缩包](codex-dsh-queue.zip)。

![Codex 下发任务，dsh_dispatch.py 收到 DSH 的结果和结束信号后写执行结果 JSON。本地任务脚本按需调用 queue_receipt.py 通知原对话，并写 queue.json。原对话读执行结果后决定继续还是收尾。](figures/dsh-files-and-actions.png)

### 1. Codex 怎么知道 DSH 结束了

Codex 在 Windows 上运行 [dsh_dispatch.py](source/dsh_dispatch.py)。它通过 SSH 启动容器里的 `dsh sdk`，由 DSH 的配置加载系统提示，再用 `session/prompt` 发送这次任务的正文。**DSH 的执行结果和本轮结束信号都沿原来的 SSH 连接，直接回到 `dsh_dispatch.py`。** 脚本读取 `turn/end` 等事件，等待 `session/wait` 返回，结束 SDK 调用并保存结果。单独运行时，`dsh_dispatch.py` 随后退出。由 `run_stage.py` 调用时，则是 `run()` 返回给 `run_stage.py`。

DSH 的这一轮结束后，执行结果里可能是成功，也可能是失败或证据不足。Codex 要看实际命令退出码、产物和任务要求。结果 JSON 在运行中也可能已经写了一部分。判断这一轮是否跑完，要看脚本最终退出和最终记录。

### 2. 本地脚本跑完了，谁通知原 Codex 对话

**原对话一直在等时**，调用脚本的终端工具会返回退出状态，Codex 接下来打开执行结果 JSON。也可以让 [wait_stage.py](source/wait_stage.py) 等最终结果文件，读到后把内容返回给这个正在运行的对话。

**原对话先结束，任务在后台继续时**，要给原对话发一次完成通知。实际双机流程里，Windows 上的 **`run_stage.py` 一直等两个 DSH 调用返回**，写完汇总 `result.json` 后，再调用 [queue_receipt.py](source/queue_receipt.py)，把**结果文件路径和原 Codex 对话 ID**交给它。它运行 `codex queue --resume`，把结果路径送进指定对话，并尝试唤醒对话。原对话接手后才去读结果。

`queue.json` 能告诉我们通知是否已经入队。原对话里出现消息才说明已经送达，有新回复或实际命令才说明它已继续工作。2026 年 11 月 24 日的双机试跑中，`--resume` 报主动恢复失败，但开着且联网的桌面对话随后收到了消息并发起下一阶段。**桌面关闭后能否自动唤醒，现有实测没有覆盖。**

如果在后台只运行 `dsh_dispatch.py`，它做完会留下执行结果 JSON 后退出。这个文件不会触发通知。让原对话自动接手的那一步，需要在任务开始时就安排一个持续运行的本地脚本，在收到完成结果后调用 `queue_receipt.py`。

| 文件 | 谁写，谁看 |
| --- | --- |
| **执行结果 JSON**（`dsh-*.json`，双机汇总是 `result.json`） | `dsh_dispatch.py` 写单机的执行结果，`run_stage.py` 写双机汇总。原 Codex 对话读它，查看结果和原件位置。 |
| **`queue.json`** | `queue_receipt.py` 记录通知的入队状态和消息 ID。需要核对消息有没有入队时查看它。 |

### 3. 谁决定回容器，整个循环什么时候结束

**判断由原 Codex 对话做。** 如果本地结果足够，就用这份结果判断。如果还要读容器里的原件或做额外读写，Codex 把要做的动作写成新任务，再运行 `dsh_dispatch.py` 交给 DSH。DSH 做完后仍沿同一套过程回报。

当 Codex 确认本轮目标已完成，或者决定以阻塞状态收尾，就停止派发。**不运行下一次 `dsh_dispatch.py`，这条循环就结束了。** 每次 `dsh_dispatch.py` 只管本次调用。之前已经独立启动的服务或后台作业按各自的生命周期运行。

<details>
<summary>用源码下发任务与预览通知</summary>


随文的 [dsh_dispatch.py](source/dsh_dispatch.py) 来自实际脚本，文件顶部的主机、用户、容器和 DSH 路径换成了示例值。试跑前填成自己的设置，并确认本机的 Python 和 SSH、容器里的 DSH SDK 都可用。模型路由和补丁在 `PROVIDER`、`MODEL` 和 `PROFILE_PATCHES` 中填写。[wait_stage.py](source/wait_stage.py) 和 [queue_receipt.py](source/queue_receipt.py) 是现有源码的副本。

在本文所在目录打开 PowerShell，把任务写入 `task.txt`，然后运行脚本。打印的 `RECEIPT=` 给出本次执行结果 JSON 的路径。

```powershell
python -B .\source\dsh_dispatch.py "<配置中的节点名>" .\task.txt --output-dir .\run
```

脚本结束后，按 `RECEIPT=` 打印的路径打开结果 JSON。想看给原对话发的消息是什么样，可以用下面的命令预览。预览只输出参数。去掉 `--dry-run` 才会入队并写出 `run/queue.json`。

```powershell
python -B .\source\queue_receipt.py `
  --thread "<原 Codex 对话 UUID>" `
  --task-id "<本轮任务编号>" `
  --receipt "<上一步打印的 JSON 路径>" `
  --out ".\run\queue.json" `
  --instruction "读取执行结果，决定继续还是收尾。" `
  --dry-run
```

</details>

<details>
<summary>换成 ZCode、Hugging Face 或其他 Agent</summary>


如果这里的 **silent** 是指**不用打开 DSH 界面，也不用人工搬运消息**，可以。通常叫 **headless（无界面）** 或 **非交互执行**。我们在 DSH 这一侧用的是 **stdio（标准输入和标准输出）**。这三份 Python 文件里，前两个可以由能运行命令的其他 Agent 调用，最后一个负责给 Codex 的原对话发消息。

| 上层换成谁 | 怎么让它调用 DSH | 结果回来后怎么接着做 |
| --- | --- | --- |
| **ZCode** | 让具备终端工具权限的 ZCode 运行同一个 Python 脚本。想把这个操作注册成工具时，也可用本地 MCP 服务包装脚本。 | 当前回合可以读结果文件。需要完全后台接续时，可由本地程序在文件就绪后调用 ZCode 的非交互 CLI，把回执路径作为下一轮输入。若要续接指定会话，按所用版本的 ZCode CLI 接口验证。 |
| **Hugging Face 的 smolagents** | 把运行 Python 脚本封装成一个 Python 工具，或者注册成 MCP 工具。 | 工具可以在当前运行中直接返回摘要和文件路径。跨回合恢复由运行 smolagents 的程序保存上下文，并在结果就绪后发起下一轮。 |
| **Hugging Face 的模型 API** | 在能调用 Hugging Face 模型的本地程序里执行脚本。 | 本地程序把 DSH 回执交给模型作为输入。模型 API 提供推理，会话状态和工具执行由调用方维护。 |

ZCode 的官方文档给出了本地 stdio MCP 服务和非交互 CLI 两种入口。Hugging Face 的 smolagents 支持 Python 工具与 MCP，Inference Providers 则提供模型调用接口。上表是依据接口得出的接法，本文的项目试跑覆盖 Codex 和 DSH。 [ZCode MCP 文档](https://zcode.z.ai/cn/docs/mcp-services) · [ZCode 非交互与会话恢复说明](https://github.com/zai-org/ZCode/blob/main/apps/zcode-cli/docs/usage/13-automation.md) · [Hugging Face smolagents 工具](https://huggingface.co/docs/smolagents/main/en/tutorials/tools) · [Hugging Face 模型推理接口](https://huggingface.co/docs/hub/en/models-inference)

如果走 MCP，ZCode 或 smolagents 调的是本地 MCP 服务提供的工具。这个工具再运行 `dsh_dispatch.py`。换上层 Agent 时，SSH 和 DSH 的代码可以复用，收到本地 JSON 后再调用相应的 Agent 处理下一步。

</details>
