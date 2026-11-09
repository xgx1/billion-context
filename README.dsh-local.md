# 本地改动（MyAI 部署 fork）

上游：`ranxianglei/billion-context`（本仓 `upstream` remote）；`origin` = `xgx1/billion-context`。
本 fork 目前只带**两处**本地改动（其余历史移植已被上游吸收，见文末账本）。同步上游时按此清单重放，不要 `-X theirs` 一把推平。

## `BILI_NATIVE_DSH_LANE`：dsh 车道的 lane 可覆盖（多实例隔离）

**为什么**：attach 的兼容判定按 `lane` 匹配，而 dsh 车道的 lane 硬编码为 `"dsh"`。同一台机器上跑两个 dsh 部署（生产 `~/.dsh` 与开发 worktree `~/.dsh-dev`）时，后启动的那个会 attach 到先启动那个的代理；而该代理的生命周期绑在拉起它的 dsh 进程上（父进程 watchdog），于是**任何一个实例重启都会把另一个正在用的模型链路一起带走**——且没有回退路径。

**改了什么**：`src/agent/dsh-native.ts`——新增 `dshLane(env)`（:719），spawn 调用改为 `lane: dshLane(process.env)`（:729）；读 `BILI_NATIVE_DSH_LANE`，未设置/空白时仍是历史值 `"dsh"`。两个实例的启动脚本各导出自己的 lane（生产 `dsh-prod`、dev `dsh-dev`），zone 端口按 lane sticky 分配，生命周期各自归各自。

**配置形状的映射依据**：新增一个 env 键，**没有**新增 config 文件字段。按上游 §3 的 env 分类，这是「per-process spawn channel / host-side posture」（每个部署进程自己导出，不是用户级开关），与相邻的 `BILI_DSH_RETRY_INTERVAL_MS` / `BILI_DSH_RECOVERY_INTERVAL_MS` 同一物种。

**测试**：`tests/dsh-native.test.ts` 的 `dshLane` 用例（未设置/空/空白回落 + 自定义 + 去空格）。

**上游化状态**：未单独提 issue（避免对同一仓库重复发帖）。若上游愿意收，这是一个 3 行改动 + 一条 env 文档，可作为独立 PR。

## 未路由提示不再对本机噪音刷屏 + `BILI_EXTRA_MODEL_PATHS`

**为什么**：dsh 每次重启都会打四条
`bili-native-dsh: request sent DIRECT (uncompressed) — http://127.0.0.1:1933/api/v1/sessions/… is not a recognized model endpoint`。
这些是 dsh↔openviking 记忆接口与 MCP health 的 loopback 调用：(a) 本机流量压缩没有任何收益，(b) 文案却暗示「这个端点可以支持压缩」，误导排查。

**改了什么**：
- `src/agent/native-intercept.ts` 新增 `isLocalOnlyTarget(url)`（:381）：loopback（`127.*`、`localhost`、`::1`）、RFC1918（`10.*`、`192.168.*`、`172.16-31.*`）、`.local` 一律视为「不过网」。接在 #1657 的 POST 门上（:1788）——只有「带请求体的 POST + 目标不是本机」才上报，真·远端自定义 wire 依旧可见。
- 同文件新增 `BILI_EXTRA_MODEL_PATHS`（:296，模块加载时读一次）：逗号分隔的路径子串（不区分大小写），让不落在 `MODEL_API_SUFFIX` 形状里的自定义模型端点也能进 `/bili/` 代理（服务端协议探测不认识时仍然逐字节转发，行为与以前一致）。
- `src/agent/dsh-native.ts` 的提示文案改为给出可操作指引（含 `BILI_EXTRA_MODEL_PATHS`），并说明本机请求不再上报。

**配置形状的映射依据**：同上是 env 键（部署级声明，宿主进程读一次），没有新 config 字段；默认行为完全不变（未设置 = 不扩任何路径）。

**测试**：`tests/native-intercept.test.ts`——`isLocalOnlyTarget` 单元断言（含 `172.32` 越界、非 URL 兜底）、loopback/本机 POST 静默而远端 POST 仍上报的成对断言、`BILI_EXTRA_MODEL_PATHS` 子进程真读环境变量的生效用例。

**上游化状态**：未提 issue。上游 #1657 已经收了「只对 POST 上报」那一半；本机过滤与 `BILI_EXTRA_MODEL_PATHS` 仍在上游之外。

## 已由上游吸收的本地改动（不要再重贴）

| 原先的本地改动 | 上游现状 | 结论 |
|---|---|---|
| `compat.dropFields`（按 provider 删除客户端固定发送的字段，SenseNova 的 `reasoning.summary` 400） | 上游 **#1757** 自己实现：`src/compat-drop.ts`（`parseCompatDropFields` / `resolveCompatDropFields` / `dropCompatFieldsJson` / `applyCompatDropFields`）+ `config.ts` 全局与 per-provider 接线 + `src/server/{handle,relay}.ts` 转发边界 + `tests/compat-drop.test.ts` | 删掉本地版本；配置形状与用法不变（`providers["https://token.sensenova.cn/v1"].compat.dropFields = ["reasoning.summary"]`） |
| 终点释放按字节分类 —— 单行中文答案被误判为退化轮（`releasedMarkupChars` 记账） | 上游 **#1760** 自己实现：`isOrphanMarkupText`（`src/loop/tag-echo-filter.ts`）+ `src/plugin.ts` 三处记账 + `tests/fix-1760-cjk-single-line-visible-turn.test.ts` | 删掉本地版本 |
| launcher spawn 轮询按 registry 认自己的子进程（`discoverInstances` seam） | 上游 **#2954** 自己实现：`listRegistryInstances` + `tests/issue2954-launcher-clobber.test.ts`（复现「指针被别的 lane 覆盖 → 烧完预算 → SIGKILL 健康子进程」） | 删掉本地版本与重复测试 |
