> [!IMPORTANT]
> **本仓库已停止更新并公开存档 / This repository is archived and no longer maintained.**
>
> **RUI** 已全面迁移至新一代开源项目 **Home Mate**，外部设备接入已统一演进为 Apache-2.0 许可的 **Northbound v2 网关协议**。本仓库仅作历史归档保留，不再接收新功能或维护更新，请移步至以下新仓库：
> - **Home Mate 核心大脑与控制台**：**[yes999zc/home-mate](https://github.com/yes999zc/home-mate)**
> - **官方网关参考实现**：**[Linux](https://github.com/yes999zc/home-mate-gateway-linux)** · **[Android](https://github.com/yes999zc/home-mate-gateway-android)** · **[ESP32-S3](https://github.com/yes999zc/home-mate-gateway-esp32)**
> - **官方网站与文档指引**：**[https://mymate.homes](https://mymate.homes)**
>
> *This repository is archived for historical reference only. Active development and device gateway protocols have moved to **[yes999zc/home-mate](https://github.com/yes999zc/home-mate)** and the official Home Mate gateway repositories. Visit **[https://mymate.homes](https://mymate.homes)** for the latest documentation and releases.*

# rui-plugin-template

Minimal, MIT-licensed starting point for a **RUI device plugin**: one manifest, one
device manifest, one adapter skeleton, and the official contract check. Clone it,
rename it, replace the placeholders with your device's I/O — no fork of the RUI core.

`rui-plugin-template` 是 **RUI 设备插件**的最小 MIT 模板：插件清单 + 设备清单 +
`DeviceAdapter` 骨架 + 官方契约检查。clone 后改成自己的设备即可，**不需要 fork
RUI 核心**。

---

## 中文

### 1. 快速开始

```bash
git clone https://github.com/yes999zc/rui-plugin-template.git
cd rui-plugin-template
python -m venv .venv
. .venv/bin/activate
pip install pytest
```

仓库内容：

| 路径 | 作用 |
|---|---|
| `plugin.yaml` | 插件元数据：id、版本、`rui_compat` 兼容窗口、信任级别、设备清单列表 |
| `devices/example.yaml` | 一个设备型号：transport、capabilities、`runtime.entrypoint`、向导参数 |
| `adapter.py` | `DeviceAdapter` 全部方法的骨架；每个方法有 TODO（做什么/返回什么/对应契约哪段） |
| `tests/test_contract.py` | 一条契约测试：调用官方 checker 跑本仓，断言 exit 0 |
| `LICENSE` | MIT |

### 2. 本地验证

先拿到一份 RUI 核心（本模板与它同目录）：

```bash
git clone https://github.com/yes999zc/rui.git ../house-ear
pip install -e ../house-ear
```

然后跑官方契约工具（三选一）：

```bash
# 已发布 CLI（优先）
rui-adapter-check --adapter .

# 当前核心已有的等价入口（manifest + adapter 冒烟）
rui plug-test . --adapter ./adapter.py:build

# 只验清单、不加载 adapter
rui plug-test .
```

再跑模板自带的契约测试（`rui-adapter-check` 尚未合入时会 **skip** 并打印上面的
替代命令，不会假绿）：

```bash
python -m pytest tests/ -q
```

### 3. 改成自己的设备

1. `plugin.yaml`：改 `id`、`name`、`version`、`maintainer`、`homepage`。`rui_compat`
   保持 dual-window：下界 = 你真正测过的第一个核心版本，上界 = 已测过的下一个 minor
   （本模板写 `>=0.8.1 <0.9.0`）。`trust: trusted` 表示 adapter 在 RUI 进程内运行
   （完整权限），只给自己的代码用。**0.8.x 尚未实现 sidecar runner**：`runtime.mode: sidecar`
   的清单能通过校验，但设备无法被驱动；第三方分发目前只有两条路——由运维审计后以
   `trust: trusted` in-process 运行，或等 sidecar runner。见 core 仓
   [`docs/bridge-developer/compatibility.md`](https://github.com/yes999zc/rui/blob/main/docs/bridge-developer/compatibility.md)。
2. `devices/example.yaml`：改 `id`/`model`/`vendor`/`transport`/`protocol`/
   `capabilities`/`params`；`runtime.entrypoint` 指向你的 `模块:函数`；
   `runtime.listen_port` 是设备回连端口（按你的设备改，不要和同机其它插件撞）；
   `token_env` 只写**环境变量名**，永远不要把 token 写进仓库。
3. `adapter.py`：按 TODO 替换 `probe` / `open` / `close` / `frames` / `play` /
   `stop_playback` / `set_volume` / `read_volume` / `set_led` / `drain_signals` /
   `drain_wakes`。`probe()` 报的 `channels` 必须等于 `mic_channels + ref_channels`，
   能力要与清单一致（否则 RUI 会降级并在契约报告里 WARN）。
4. 重新跑第 2 步；全 PASS/SUCCESS 后再提交。

### 4. 起一个最小 RUI 服务

先写一个**照抄能启动**的最小 `config.yaml`（与仓库同目录；**不要提交真实地址/凭据**）。
`web.auth_token: ""` 只在 loopback 绑定下允许；`system.data_dir` 填任意可写目录：

```yaml
version: 3
system:
  data_dir: "./data"
  log_level: info
web:
  host: 127.0.0.1        # loopback only: empty auth_token is refused on a public bind
  port: 8088
  auth_token: ""
devices:
  - id: example
    adapter: example-speaker   # ← 注册名；两条路线都写 device manifest id（见下）
    host: <your-device-host>   # 你的设备地址/局域网名（inbound 下用于显示/诊断）
    room: Example room
    volume: 60
audio:
  voice:
    kws_enabled: false         # 模板只验 wire；唤醒/VAD/ASR 需要真实模型
    vad_model_path: ""
  capture: {rate: 16000, channels: 1}
  playback: {rate: 16000, channels: 1}
```

```bash
mkdir -p data
```

**关键：`devices[].adapter` 是「注册名」，不是 `plugin.yaml` 的 id。** 它等于：

- 通过 `RUI_PLUGINS_DIR` 扫描时，自动注册所用的 **device manifest `id`**；或
- `RUI_ADAPTER_PLUGINS` 条目的 `name=` 前缀，且本模板要求与 **device manifest `id` 一致**。
  用别的名字（例如 plugin.yaml 的 `example-plugin`）adapter 仍会注册、plane 仍 running，
  但 PlugCatalog 解析不到该 plug：device detail 报
  `status_reason.code="plug_unresolved"`、`plugin_id`/`model_id` 为空、capabilities 的
  `declared=false`（硬件事实回退 global）。

两条路线都用 **`adapter: example-speaker`**：

**路线 A：目录注册（`adapter: example-speaker`）** —— `RUI_PLUGINS_DIR` 指向**本仓的父目录**：

```bash
cd ..
RUI_PLUGINS_DIR="$PWD" RUI_CONFIG=rui-plugin-template/config.yaml rui serve
```

RUI 把 `<root>/rui-plugin-template/` 当 image 式插件：自动导入 `runtime.entrypoint`，
注册名 = `devices/example.yaml` 的 `id`（`example-speaker`）。

**路线 B：显式注册（`adapter: example-speaker`）** —— adapter 与 `plugin.yaml` 同目录：

```bash
PYTHONPATH="$PWD" \
RUI_ADAPTER_PLUGINS="example-speaker=adapter:build" \
RUI_CONFIG=./config.yaml rui serve
```

`name=` 前缀就是 config 里的 `adapter:`；`example-speaker` 同时是 device manifest 的 `id`，
所以 loader 会找到 co-located 的 `plugin.yaml`，PlugCatalog 也能解析
（`plugin_id=example-plugin`、`model_id=example-speaker`）。写成 `example-plugin=…` 时
adapter 仍会注册，但 catalog 报 `plug_unresolved`、能力声明退化为未声明。

起来后验收：

```bash
curl -s http://127.0.0.1:8088/health | python3 -m json.tool
# 期望：device_errors=0、audio_plane=true；路线 B 的 adapter_plugins.registered 含 example-speaker
#      （路线 A 是 image 式目录注册，registered 为空是正常的，看日志 image plug ... registered adapter）
curl -s http://127.0.0.1:8088/api/v2/devices/example | python3 -m json.tool
# 期望：status=ready、ready=true、status_reason.code="ready"、plane.running=true
# 路线 B 还必须：plugin_id="example-plugin"、model_id="example-speaker"、
# capabilities[playback].declared=true（证明 catalog 解析到了 device manifest）
```

> 更完整的可启动样例（含 `/health`、设备接口与 tone 播放）见 core 仓
> [`docs/bridge-developer/quickstart.md`](https://github.com/yes999zc/rui/blob/main/docs/bridge-developer/quickstart.md)
> §3/§4；三条安装路径与注册名规则见同目录 `install-paths.md`。

打开 RUI 控制台，设备应出现并处于 connected；`/api/v1/plugs` 能看到
`example-plugin`。

### 5. 契约检查现在能保证什么

- **manifest 层**：schema/字段/路径/`rui_compat`/capability 词表/`trust` 与
  `runtime.mode` 的一致性（只读，不执行代码）。
- **adapter 冒烟**：懒加载 `entrypoint`，用 fake device 跑 probe、帧、播放、事件轮询、
  幂等 close；不测 ASR/LLM/TTS，也不替代真机验收。
- 真机仍需你自己验：真实采集/播放、掉线重连、音量/LED、设备侧 token 校验。

---

## English

### 1. Quick start

```bash
git clone https://github.com/yes999zc/rui-plugin-template.git
cd rui-plugin-template
python -m venv .venv
. .venv/bin/activate
pip install pytest
```

What you get:

| Path | Purpose |
|---|---|
| `plugin.yaml` | Plugin metadata: id, version, `rui_compat` window, trust level, device files |
| `devices/example.yaml` | One device model: transport, capabilities, `runtime.entrypoint`, wizard params |
| `adapter.py` | The full `DeviceAdapter` surface with a TODO per method |
| `tests/test_contract.py` | One contract check: run the official checker, assert exit 0 |
| `LICENSE` | MIT |

### 2. Validate locally

Check out the RUI core next to this repo, then install it:

```bash
git clone https://github.com/yes999zc/rui.git ../house-ear
pip install -e ../house-ear
```

Run the official contract tooling:

```bash
# Preferred once the CLI ships
rui-adapter-check --adapter .

# Equivalent entry point available in the core today
rui plug-test . --adapter ./adapter.py:build

# Manifest only, no adapter import
rui plug-test .
```

Then run the bundled contract test (it **skips** with those exact commands while
`rui-adapter-check` is still being merged, so a fresh clone is never falsely red):

```bash
python -m pytest tests/ -q
```

### 3. Make it your device

1. `plugin.yaml`: change `id`, `name`, `version`, `maintainer`, `homepage`. Keep
   `rui_compat` as a dual window: lower bound = the first core release you tested,
   upper bound = the next minor you have tested (`>=0.8.1 <0.9.0` here).
   `trust: trusted` means the adapter runs **in-process** with full RUI privileges;
   only use it for code you control. **0.8.x has no sidecar runner**: a manifest with
   `runtime.mode: sidecar` validates, but the device cannot be driven. Third-party
   distribution currently means either an operator-reviewed `trust: trusted` in-process
   install, or waiting for the sidecar runner. See core
   [`docs/bridge-developer/compatibility.md`](https://github.com/yes999zc/rui/blob/main/docs/bridge-developer/compatibility.md).
2. `devices/example.yaml`: change `id`/`model`/`vendor`/`transport`/`protocol`/
   `capabilities`/`params`; point `runtime.entrypoint` at your `module:function`;
   set `runtime.listen_port` to your device's dial-back port; `token_env` is only
   the **name** of an environment variable — never commit a token.
3. `adapter.py`: replace the TODOs in `probe` / `open` / `close` / `frames` / `play` /
   `stop_playback` / `set_volume` / `read_volume` / `set_led` / `drain_signals` /
   `drain_wakes`. `probe().channels` must equal `mic_channels + ref_channels`, and
   the reported capabilities must match the manifest (otherwise RUI degrades and
   the contract report warns).
4. Re-run step 2. Only ship after every check is PASS/WARN/SKIP for the right
   reason.

### 4. Start a minimal RUI service

Write a minimal `config.yaml` that **works as copy-pasted** (same directory as this
repo; never commit real hosts/credentials). `web.auth_token: ""` is accepted on a
loopback bind only; `system.data_dir` is any writable directory:

```yaml
version: 3
system:
  data_dir: "./data"
  log_level: info
web:
  host: 127.0.0.1        # loopback only: empty auth_token is refused on a public bind
  port: 8088
  auth_token: ""
devices:
  - id: example
    adapter: example-speaker   # ← registration name; both routes use the device manifest id (below)
    host: <your-device-host>
    room: Example room
    volume: 60
audio:
  voice:
    kws_enabled: false         # the template exercises the wire only; wake/VAD/ASR need models
    vad_model_path: ""
  capture: {rate: 16000, channels: 1}
  playback: {rate: 16000, channels: 1}
```

```bash
mkdir -p data
```

**Key point: `devices[].adapter` is a registration name, not `plugin.yaml`'s id.**
It is either:

- the **device manifest `id`** the `RUI_PLUGINS_DIR` root scan registers
  automatically, or
- the `name=` prefix of a `RUI_ADAPTER_PLUGINS` entry, which this template
  requires to **equal the device manifest `id`**. Any other name (for example
  plugin.yaml's `example-plugin`) still registers the adapter and keeps the plane
  running, but the PlugCatalog cannot resolve the plug: device detail reports
  `status_reason.code="plug_unresolved"`, empty `plugin_id`/`model_id`, and
  capabilities with `declared=false` (hardware facts fall back to global config).

Both routes use **`adapter: example-speaker`**:

**Route A — directory registration (`adapter: example-speaker`)** — point
`RUI_PLUGINS_DIR` at this repo's **parent directory**:

```bash
cd ..
RUI_PLUGINS_DIR="$PWD" RUI_CONFIG=rui-plugin-template/config.yaml rui serve
```

RUI treats `<root>/rui-plugin-template/` as an image-style plug: it imports
`runtime.entrypoint` and registers it as the device manifest `id` (`example-speaker`).

**Route B — explicit registration (`adapter: example-speaker`)** — adapter and
`plugin.yaml` co-located:

```bash
PYTHONPATH="$PWD" \
RUI_ADAPTER_PLUGINS="example-speaker=adapter:build" \
RUI_CONFIG=./config.yaml rui serve
```

The `name=` prefix is the config's `adapter:`; `example-speaker` is also the device
manifest `id`, so the loader finds the co-located `plugin.yaml` and the PlugCatalog
resolves it (`plugin_id=example-plugin`, `model_id=example-speaker`). Using
`example-plugin=…` still registers the adapter, but the catalog reports
`plug_unresolved` and the declared capabilities are lost.

Verify:

```bash
curl -s http://127.0.0.1:8088/health | python3 -m json.tool
# expect: device_errors=0, audio_plane=true; route B lists example-speaker in adapter_plugins.registered
#         (route A registers as an image-style directory plug, so that list stays empty and the proof
#          is the log line "image plug ... registered adapter")
curl -s http://127.0.0.1:8088/api/v2/devices/example | python3 -m json.tool
# expect: status=ready, ready=true, status_reason.code="ready", plane.running=true
# route B must also show plugin_id="example-plugin", model_id="example-speaker",
# and capabilities[playback].declared=true (proof the catalog resolved the device manifest)
```

> A fuller verified walkthrough (health, device API, tone playback) is in the core
> repo's
> [`docs/bridge-developer/quickstart.md`](https://github.com/yes999zc/rui/blob/main/docs/bridge-developer/quickstart.md)
> §3/§4; install paths and registration-name rules are in `install-paths.md` there.

The device should appear in the RUI console as connected, and `/api/v1/plugs`
should list `example-plugin`.

### 5. What the contract check does — and does not — prove

- **Manifest layer**: schema/fields/path escapes/`rui_compat`/capability vocabulary/
  `trust` vs `runtime.mode` consistency. Read-only; it never executes your code.
- **Adapter smoke**: lazily imports the entry point and runs probe, capture frames,
  playback, event polls and an idempotent close against a fake device. It is not an
  ASR/LLM/TTS test and it does not replace real-device acceptance.
- You still validate on hardware: real capture/playback, reconnect behaviour,
  volume/LED, and device-side token checks.

---

## License

MIT — see [LICENSE](LICENSE). Reference contract: `docs/socket-plug-v1.md` in
<https://github.com/yes999zc/rui>.
