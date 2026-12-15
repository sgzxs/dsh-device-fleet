# dsh-device-fleet：把多台设备变成一个 Agent 可调用的 Fleet

> 面向第一次了解这个插件的人。读完这一页，你应该知道它解决什么问题、现在能做什么、哪些事不要指望它。
> 安装与配对步骤看根 [README](../README.md)；Agent 工具细节看 [AGENT-GUIDE](./AGENT-GUIDE.md)；当前版本与验证状态看 [STATUS](./STATUS.md)。

## 一句话

`dsh-device-fleet` 是 DeepSeek Harness 的多设备联邦插件：把登录同一账号、都安装本插件的设备连成一个 **Fleet**，让 Agent 可以直调另一台设备的工具、把任务委派给另一台设备的 Agent，或在共享 **Room** 里让多台设备协作。

它不是远程桌面，也不是把一台机器的终端暴露到公网。它做的是：**把“另一台设备”变成当前 Agent 可以按权限调用的能力端点。**

## 它解决什么问题

一台设备上的 Agent 通常只能看见本机的文件、命令和会话。真实工作却经常分散在几台机器上：

- 代码在台式机，构建和测试在笔记本；
- 日志在服务器，数据在另一台工作站；
- 一个调查任务需要另一台设备上的 Agent 独立完成；
- 多台设备要围绕同一个任务交换消息、文件和进度；
- 目标设备暂时离线，但任务不能丢。

这个插件把这些需求收进一套统一的 Fleet：

- 设备之间用**邀请码入网**，之后自动发现、直连或经 Relay 连接；
- 每台设备保留自己的 **Tool Policy**，由目标设备决定“允许 / 询问 / 拒绝”；
- 需要人类确认的操作进入**目标设备的审批面板**，Agent 不能自己批准；
- 跨设备调用、委派、Room、文件、审批都有持久化和可观测入口，不靠一次性 RPC 碰运气。

## 现在能做什么

### 1. 组网：把设备加入同一个 Fleet

- 一次性邀请码入网，邀请里带签名的成员名单和创建者信息；
- 局域网 UDP 发现、手动 `fleet_connect`、直连 TCP；
- 跨网络可走 Relay，支持 TLS、mTLS 客户端证书、服务端证书热轮换；
- 多 Relay 候选、延迟探测、断线重连、候选失效清理；
- 多节点 Relay supervisor 与 lease 选主（`relay-cluster.mjs` / `relay-lease.mjs`）；
- 设备列表、在线状态、直连地址、Relay 状态、版本检查。

### 2. 直调：像调用本机工具一样调用另一台设备

Agent 可以先 `fleet_list` 看设备，再 `fleet_tools` 看目标能力，然后：

| 想做的事 | 工具 |
| --- | --- |
| 读目标设备文件 | `fleet_read` |
| 取目标设备文件内容 | `fleet_fetch` |
| 在目标设备跑命令 | `fleet_run` |
| 调用目标设备的任意工具 | `fleet_call` |
| 列目录 / 删文件 | `fleet_file_list` / `fleet_file_delete` |
| 上传 / 下载文件 | `fleet_upload` / `fleet_download` |

特点：

- **无状态**：直调不共享当前会话历史，目标只看到这次请求；
- **目标设备拥有决定权**：目标可以 `allow`、`ask` 或 `deny`，也可以限制 `allowedRoots`、`allowedTools` 和具体 capability；
- **路径受根目录约束**：读、写、列目录都要落在目标允许的根内；
- **文件传输**：单文件上限 2 GiB，512 KiB 分块，SHA-256 校验，支持断点续传和目录递归；
- **离线快速失败**：目标离线时直调立即失败，不忙等；需要排队时用 outbox。

### 3. 委派：让另一台设备的 Agent 独立完成一件事

`fleet_delegate` 会把一个**自包含任务**交给目标设备的 Agent，等它返回最终结果。

适合：

- “在 B 上检查这个仓库并给出结论”；
- “让 B 的 Agent 独立调查这个问题，不要改文件”；
- “把一段构建/验证工作放到有环境的机器上”。

委派不是共享会话：目标 Agent 看不到当前会话历史，任务描述必须写全。目标设备可以决定是否允许委派、是否需要本机审批。

### 4. Room：多台设备围绕同一任务协作

Room 是 Fleet 里的共享协作单元：

- 共享消息记录，支持定向发言和 `@` 提及；
- 共享任务板（`room_task_add` / `room_task_update` / `room_task_list`），支持依赖和任务完成后的 handoff；
- 远端设备成员、懒唤醒：只有被寻址的成员才会被唤醒；
- Room authority / mirror：写入由 authority 决定，mirror 可同步、可提权；
- 一次性 Room 邀请、归档/恢复、关闭；
- Room 级和任务级审批授权：Room 关闭或任务 `done` 后授权自动失效；
- 消息、任务、成员、关闭等状态可查询和同步。

适合“多台设备共同完成一个跨机器任务”，而不是一次性借用某个工具。

### 5. 审批：人类在目标设备上做决定

目标设备的 Tool Policy 决定一次调用是：

- `allow` / `auto`：直接执行；
- `ask`：进入目标设备的审批面板，默认 60 秒无响应 fail-closed；
- `deny`：直接拒绝。

审批支持四种作用域：

- `once`：只批这一次；
- `ttl`：一段时间内同一 capability 有效；
- `room`：本 Room 生命周期内有效；
- `task`：任务完成前有效。

关键安全边界：**审批只能由目标设备的用户在本地 UI / HTTP 面板做出**。Agent 可以查看待审批项（`fleet_approvals`），但没有 `fleet_approve` / `fleet_deny` 工具，不能自己批准。

### 6. 离线 outbox：目标不在线也不丢任务

- `fleet_queue_call`：把一次工具调用排入持久化队列；
- `fleet_queue_delegate`：把一次委派排入队列；
- `fleet_outbox` / `fleet_outbox_result` / `fleet_outbox_cancel`：查看、取结果、取消；
- 目标重连或每 30 秒重试，结果持久化。

适合“等 B 开机后自动跑测试”“把文件处理排到目标设备回来时执行”。

### 7. 可观测：调用、轨迹、通知

- Fleet 控制台的「调用」页聚合跨设备调用元数据与结果；
- 委派条目可以按 `sessionId` 查看目标设备记录的 DSH 会话轨迹（只读、有界、脱敏）；
- 轨迹持久化到 JSONL，带 owner 校验：没有归属的会话不能被任意设备读取；
- 通知中心覆盖审批、吊销、轮换分叉等事件，可接 webhook；
- `fleet_status`、`fleet_rotation_status`、`fleet_list` 用于排障。

### 8. 设备身份与生命周期

- 设备有 Ed25519 身份和 X25519 密钥交换，Fleet 有 fleetKey；
- 支持密钥轮换（保留 deviceId）、设备吊销、身份重置（换 deviceId）；
- 轮换链分页、checkpoint 压缩与 M-of-N 签名证书；
- 吊销/重置/分叉选择必须由用户明确确认，Agent 不能自动执行。

注意：checkpoint 是 **head 绑定的 M-of-N 签名证书**，每个设备独立签名、接收方按 roster 验签；**不是 FROST/阈值签名，也不是 BFT 共识**。

## 六个典型场景

### 场景 1：让 B 跑测试，A 看结果

```text
fleet_list
fleet_tools(B)
fleet_run(B, "pnpm test")
```

B 的策略是 `ask` 时，B 的用户会在审批面板看到请求；批准后命令在 B 上执行，结果回到 A。A 不需要 SSH，也不需要把 B 的终端暴露出来。

### 场景 2：跨设备读日志、取构建产物

```text
fleet_read(B, "/path/in/allowed/root/app.log")
fleet_download(B, "/path/in/allowed/root/dist.zip", "D:/tmp/dist.zip")
```

读取受 B 的 `allowedRoots` 限制；文件传输分块校验，适合日志、构建产物和数据集。

### 场景 3：把独立调查交给另一台设备

```text
fleet_delegate(B, "检查 D:/work/repo 的测试失败原因；只读，不要修改文件；返回根因和证据")
```

B 的 Agent 在自己的环境里执行并返回结论。任务描述要自包含，因为 B 看不到 A 的会话历史。

### 场景 4：多设备 Room 协作

```text
room_create
room_add_remote(roomId, B)
room_task_add(roomId, "在 B 上复现问题", owner=B成员)
room_send(roomId, [B成员], "请开始复现，完成后把日志贴到 Room")
```

适合需要持续对话、共享任务板和明确 handoff 的跨设备工作。

### 场景 5：离线排队

```text
fleet_queue_call({ device: B, tool: "run", parameters: { command: "pnpm build" } })
fleet_outbox()
fleet_outbox_result(id)
```

B 不在线也不会丢；B 回来重连后自动执行，结果可查。

### 场景 6：给远程能力加审批和审计

- 把某个 capability 设为 `ask`；
- 在目标设备的审批面板选择 `once` / `ttl` / `room` / `task`；
- 在「调用」页看谁在什么时候调用了什么、结果如何；
- 需要更严格时收紧 `allowedRoots`、`allowedTools` 或直接 `deny`。

## 快速开始

1. 两台设备安装**完全相同版本**的插件：

```powershell
dsh plugin --profile desktop add dsh-device-fleet@1.20.8
```

2. A 生成邀请码（`fleet_invite`），B 执行 `fleet_join`；
3. B 重载插件，让入网生效；
4. 同一局域网通常会自动发现；否则 A 用 `fleet_status` 查直连地址，B 用 `fleet_connect`；
5. 在两端的 profile 配置 `policy.allowedRoots` 和 `execution.cwd`；
6. A 执行 `fleet_list`，看到 B 在线后从 `fleet_read` 或 `fleet_run` 开始。

插件更新、入网、连接都是热操作：重载插件即可，不需要重启 DSH；只有插件管理器不可用或 profile patch 变更时才需要重启。

## 适合谁

- 有多台开发机/工作站，想让 Agent 跨机器读日志、跑构建、取产物；
- 想把一个独立任务交给另一台设备的 Agent，而不是自己 SSH；
- 需要多设备围绕一个任务协作，且希望有共享消息、任务板和审批；
- 需要“目标设备离线也不丢任务”的排队执行；
- 需要明确的权限边界、人类审批和调用审计。

## 现在的边界

- **不是 P2P 覆盖网络**：连接方式是直连 TCP 或 Relay；没有实现 P2P。
- **两端必须同版本**：插件版本严格匹配，DSH 需同一发布线；升级时两端一起升。
- **审批是目标设备的人类决定**：Agent 不能代批；审批超时默认 fail-closed。
- **路径受目标 roots 限制**：不是拿到设备 id 就能读任意文件。
- **checkpoint 不是 FROST/BFT**：是 M-of-N 签名证书，不要对外宣称阈值签名或共识。
- **当前安全验证是内部审计 + A/B 真机**：第三方独立审计、跨主机 Relay 数据面/多主机演练仍是后续增强项。
- **Relay 部署仍需按文档配置 TLS/mTLS 和 token**：不要把控制端口裸奔到公网。

## 当前状态

- 版本：**1.20.8**（npm `latest` / `dev`）
- 运行时代码与 1.20.7 相同；1.20.8 是文档/CI 补丁
- 核心验证：net 50/50、host 75/75；A/B 1.20.7 真机轨迹、权限拒绝、CSRF、调用详情已通过
- 1.20.8 的 A/B 升级与复验以 [STATUS](./STATUS.md) 为准

一句话总结：**它让 Agent 从“只能操作本机”变成“在权限和人类审批约束下，操作一个多设备 Fleet”。**
