# Operations Runbook

Hermes 无法回复但仍能远程连到 MacBook 时，先看[定位与恢复](#macbook-上-hermes-失联定位与恢复)。

## 日常健康检查

### ECS 中转机

```bash
systemctl is-active sshd-tunnel.service
ss -lnt 'sport = :<DEDICATED_SSH_PORT> or sport = :<ECS_LOOPBACK_PORT>'
df -h /home/hermesbackup/backups
```

预期：专用 SSH 服务 active，公网专用端口和 ECS 回环转发端口监听正常。

### macOS 宿主机

```bash
pmset -g batt
pmset -g | grep -Ei 'SleepDisabled|sleep'
launchctl print system/com.example.hermes-reverse-tunnel
launchctl print system/com.example.hermes-ubuntu-vm
/Applications/VirtualBox.app/Contents/MacOS/VBoxManage \
  showvminfo hermes-ubuntu --machinereadable | grep '^VMState='
```

预期：使用 AC Power、`SleepDisabled 1`、隧道与 VM LaunchDaemon 正常、VM 为 running。

### Ubuntu 虚拟机

```bash
systemctl is-enabled hermes-gateway.service
systemctl is-active hermes-gateway.service
systemctl is-active mihomo.service
hermes status
hermes config get model
hermes fallback list
free -h
swapon --show
df -h /
systemctl list-timers hermes-weekly-backup.timer --all --no-pager
```

预期：Gateway 与 Mihomo enabled/active，消息平台 configured，主模型与备用链正确，内存和磁盘仍有余量，备份 Timer 有下次运行时间。

### 模型与代理快速验收

代理端点探测不携带业务凭据，不会发起模型推理：

```bash
curl -4 -sS -o /dev/null \
  --proxy http://127.0.0.1:<GUEST_PROXY_PORT> \
  --connect-timeout 10 --max-time 30 \
  -w 'HTTP=%{http_code} CONNECT=%{time_connect}s TLS=%{time_appconnect}s FIRST_BYTE=%{time_starttransfer}s TOTAL=%{time_total}s\n' \
  https://chatgpt.com/backend-api/codex
```

未携带凭据时 `HTTP=403` 表示网络、代理和 TLS 已到达 Codex 端点。`HTTP=000`、curl 退出码 `28` 或 `35` 才表示连接或 TLS 故障。

真实主模型验收：

```bash
HTTP_PROXY=http://127.0.0.1:<MIHOMO_PORT> \
HTTPS_PROXY=http://127.0.0.1:<MIHOMO_PORT> \
NO_PROXY=127.0.0.1,localhost \
timeout 180 hermes -z "仅回复：主模型调用成功"
```

完成配置后还必须在至少一个生产消息渠道发送测试消息。CLI 成功不能替代 Gateway 和渠道验收。

## 受控评估 Ubuntu 地区备用组

该操作会短暂停止 Gateway 并重启 Mihomo，只能在维护窗口执行。当前生产尚未验收“两地区备用组”；Shadowrocket 隧道仍是正式网络路径。

前置条件：

- Ubuntu `127.0.0.1:<GUEST_PROXY_PORT>` 的 Shadowrocket 恢复路径同时通过 Auth 与 Codex。
- 运维账号只拥有 Gateway stop/start 与 Mihomo restart 的精确免密权限；sudoers 已用 `visudo -cf` 校验并做过真实操作测试。
- 已保存生产 `config.yaml` 的 SHA-256。

运行：

```bash
cd "$HOME/.hermes/hermes-agent"
venv/bin/python \
  "$HOME/.local/lib/hermes-tools/mihomo_refresh_fallbacks.py" \
  live-probe \
  --confirm-live \
  --rounds 2 \
  --regions 2 \
  --min-region-nodes 2
```

订阅 URL 只在隐藏提示中输入。通过条件是 2 个地区、每区至少 2 个节点在两轮真实 Auth/Codex 测试中均可用。条件不满足时不安装候选配置；脚本必须恢复生产配置，随后人工确认：

```bash
sha256sum -c /tmp/mihomo-production-before.sha256
systemctl is-active mihomo.service
systemctl is-active hermes-gateway.service
curl -4 -sS -o /dev/null \
  --proxy http://127.0.0.1:<MIHOMO_PORT> \
  --connect-timeout 15 --max-time 30 \
  -w 'HTTP=%{http_code} TOTAL=%{time_total}s\n' \
  https://chatgpt.com/backend-api/codex
```

最后还要执行一次 Hermes 真实 GPT 调用。仅看到 `LIVE_CANDIDATE_VALIDATION=OK` 不代表备用组通过，也不代表候选配置已安装。

## 远程登录

从 ECS 登录 Mac：

```bash
ssh -p <ECS_LOOPBACK_PORT> <MAC_USER>@127.0.0.1
```

从 Mac 登录 Ubuntu VM：

```bash
ssh -p <VM_NAT_SSH_PORT> <VM_USER>@127.0.0.1
```

不要把密码写进命令、脚本或 Shell 历史。密码认证场景由操作者在提示符中手工输入。

## MacBook 上 Hermes 失联：定位与恢复

若阿里云 Workbench 仍能 SSH 到 MacBook，但第二跳到 Ubuntu 返回 `Connection refused`，先查 MacBook 上的 VM 和 NAT 转发。这个错误发生在 SSH 密钥验证前；不要先换密钥、改安全组或重启宿主机。

### 1. 确认三个环境和 VM 的注册归属

- **ECS → MacBook**：在 Workbench 的 ECS Shell 用上文第一跳，连接 ECS 的回环转发端口。第一跳成功只说明 MacBook 和这条隧道可达。
- **MacBook → Ubuntu**：保留第一跳登录的 **Mac 运维账号**，它也是本次确认的 VirtualBox VM 注册账号。不要切到日常桌面账号找 VM；两者的 VirtualBox 注册表可不同。本次桌面账号里只有一条无法访问的 Windows VM 记录，与 Hermes 无关。
- **Ubuntu**：从 MacBook 的运维账号用各自的本地参数进行第二跳。`systemctl` 只在这个 Ubuntu Shell 中运行，不要在 macOS 中运行。

先在 MacBook 运维账号下执行（`hermes-ubuntu` 为本文使用的 VM 名称）：

```bash
VBOX=/Applications/VirtualBox.app/Contents/MacOS/VBoxManage
"$VBOX" list vms
"$VBOX" showvminfo hermes-ubuntu --machinereadable | grep -E '^(CfgFile|VMState)='
```

`CfgFile` 是本机实际 `.vbox` 配置位置；不要根据另一个账号的默认目录猜，也不要公开该路径。已确认使用专用密钥的第二跳可用下列模板：先在当前 MacBook Shell 用私下保存的值设置 `VM_KEY`（该账号下的私钥路径）、`VM_NAT_SSH_PORT` 和 `VM_USER`。

```bash
ssh -i "${VM_KEY:?}" -o BatchMode=yes -o IdentitiesOnly=yes \
  -o StrictHostKeyChecking=yes -o ConnectTimeout=8 -p "${VM_NAT_SSH_PORT:?}" \
  "${VM_USER:?}@127.0.0.1" \
  'hostname; systemctl is-active hermes-gateway.service mihomo.service'
```

保留主机密钥校验；如果出现 host key 变化，先确认指纹，不要绕过校验。仓库不记录真实账号、端口绑定配置、私钥路径或凭据。

### 2. 按 VM 状态恢复

1. `running`：不再启动；如果第二跳仍拒绝连接，检查该 VM 的 NAT SSH 转发和 Ubuntu SSH 服务。
2. `poweroff` / `saved` / `aborted-saved`：先尝试一次正常的后台启动 `"$VBOX" startvm hermes-ubuntu --type headless`。`paused` 则用 `"$VBOX" controlvm hermes-ubuntu resume`。未知状态先看报错，不盲目反复重试。
3. **已知异常：** `VMState="aborted-saved"` 且启动报 `Failed to load unit 'vga' (VERR_SSM_DATA_UNIT_FORMAT_CHANGED)`，说明保存的执行状态无法恢复；仅凭这条错误不能确定由哪次更新、关机或断电触发，也不能判断虚拟硬盘损坏。若必须保留未保存现场，停止操作，比对保存时和当前的 VirtualBox 版本、查看 VM 日志。
4. **仅在用户确认可放弃内存现场后**，在同一 MacBook 运维 Shell 执行下面的恢复命令。它不删除虚拟硬盘、不回滚快照、不重装 Hermes。已经落盘的历史和配置仍在原盘；未保存的编辑、运行中的任务和未落盘数据可能丢失。不要把丢弃保存状态编入无条件重试脚本。

```bash
"$VBOX" discardstate hermes-ubuntu && "$VBOX" startvm hermes-ubuntu --type headless
```

### 3. 验收并判断自启是否生效

1. VirtualBox 报启动成功后，复查 `VMState`，等 Ubuntu 就绪后再试第二跳 SSH；在 Ubuntu 查 Gateway 和代理状态。若服务均已启动但仍不回复，再按渠道、代理或模型错误查日志。
2. 在原先失联的微信或飞书会话发一条短测试消息，收到真实回复才算恢复。需要验证历史时，打开一条已知的旧会话，不把实际会话或日志上传到仓库。
3. **2026-11-30 故障记录：**
   - **现象：** ECS → MacBook 可达，但 MacBook → Ubuntu 的 SSH 返回 `Connection refused`。在 Mac 运维账号下确认 `VMState="aborted-saved"`，尝试正常后台启动一次，报 `Failed to load unit 'vga' (VERR_SSM_DATA_UNIT_FORMAT_CHANGED)`。
   - **可能诱因（未证实）：** 异常断电可能导致下次虚拟机启动或恢复失败，本次可作为排查线索。尚未确认是否确实发生过异常断电，也没有日志或复现实验表明断电造成了本次 `vga` 恢复错误。若再发生，先比对宿主机电源／关机记录、VM 自启项日志和 VirtualBox 启动日志的时间。
   - **本次有效修复：** 经确认不用保留未保存的内存现场，在 Mac 运维账号下执行上文命令：`"$VBOX" discardstate hermes-ubuntu && "$VBOX" startvm hermes-ubuntu --type headless`。仅丢弃保存的运行状态，不删除虚拟硬盘。VirtualBox 确认后台启动成功，使用者随后确认 Hermes 能回复。未修改自启配置，也未做断电重启测试。
4. **自启的三道关：** 分开检查 Mac 开机、VirtualBox 启动、Ubuntu 服务启动。在 Mac 可用 `pmset -g custom` 查询实际电源策略，再检查 VM 启动项的 `launchctl print system/<实际VM启动项标签>` 和日志；确认它使用正确的运维账号，区分没有触发和触发后启动失败。Mac 能 SSH 不证明它本次由通电自动开机，也不证明启动项有执行。本次至少证实即使手动 `startvm`，也会被旧保存状态挡住。Ubuntu 层再查 `systemctl is-enabled` 和 `is-active`。如需实测，安排维护窗口，优先做一次正常重启验收；不要直接拔电，也不要在未确认本地 Gateway 停止时启动云端第二实例。

## 临时使用旧 Mac

需要释放约 5GB 内存时，可以优雅关闭 VM：

```bash
/Applications/VirtualBox.app/Contents/MacOS/VBoxManage \
  controlvm hermes-ubuntu acpipowerbutton
```

确认：

```bash
/Applications/VirtualBox.app/Contents/MacOS/VBoxManage \
  showvminfo hermes-ubuntu --machinereadable | grep '^VMState='
```

VM 关闭期间，微信和飞书机器人不可用。恢复时重新启动 VM，随后检查 Ubuntu Gateway。

## 故障定位顺序

1. **渠道层**：只有微信或飞书异常，检查对应适配器日志和平台连接。
2. **Hermes 层**：两个渠道都异常，检查 Ubuntu Gateway、模型 API 和 DNS。
3. **代理层**：Codex 单独异常，分别检查 Mihomo、Guest 代理端口、Mac 代理隧道和 Mac 客户端。
4. **VM 层**：Ubuntu SSH 不通，检查 VirtualBox 状态和 NAT 规则。
5. **Mac 层**：ECS 回环端口不监听，检查 Mac 电源、网络和反向隧道 LaunchDaemon。
6. **ECS 层**：Workbench 或专用 SSH 端口不通，检查 ECS 服务、安全组和磁盘。

## 故障切回云端

仅在本地节点无法及时恢复时使用：

1. 确认本地 Hermes Gateway 已停止或本地 VM 已关机。
2. 在云端恢复最新备份并检查配置版本。
3. 启动云端 Gateway。
4. 分别测试微信和飞书。
5. 恢复本地后，先停云端 Gateway，再启本地 Gateway。

禁止在未确认本地停止时直接启动云端 Gateway。

## 日志边界

排障命令应优先过滤并脱敏：

- 不输出 `.env`、`auth.json` 或私钥内容
- 不粘贴 WebSocket URL 中的 access key 或 ticket
- 用户 ID、群 ID、IP 和主机指纹只在必要的私密运维环境中查看
- 分享日志前先替换 Token、Authorization Header 与账号标识
