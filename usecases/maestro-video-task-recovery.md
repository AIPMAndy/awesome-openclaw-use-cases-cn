# OpenClaw 查回已有视频任务 — Maestro MCP

- 场景：已经从视频 API 提交一条带字幕的产品演示，网页或上一次执行断开，需要用原任务 ID 找回成片。
- 用户：负责验收与交接的剪辑人员、内容运营或门店物料制作团队。
- 渠道：OpenClaw CLI / Chat。
- 能力：本地 MCP、工具白名单、指定 ID 状态查询。
- 难度：中级。

## 准备

准备已提交任务的 `task_id` 和可读取该任务的 Ace Data Cloud 凭据。先在本地安装 [已验证的 Maestro MCP 版本](https://github.com/AceDataCloud/MaestroMCP/releases/tag/v2026.12.15.0)。将 `ACEDATACLOUD_API_TOKEN` 注入启动 OpenClaw 的进程环境。聊天消息和配置文件使用任务 ID 与环境变量引用即可。

```bash
python3 -m venv .maestro-mcp
.maestro-mcp/bin/python -m pip install mcp-maestro==2026.12.15.0
openclaw mcp set maestro-review '{"command":"/absolute/path/.maestro-mcp/bin/mcp-maestro","env":{"ACEDATACLOUD_API_TOKEN":"${ACEDATACLOUD_API_TOKEN}"},"toolFilter":{"include":["maestro_get_task"]}}'
openclaw mcp probe maestro-review --json
```

把 `command` 改成实际绝对路径。探测结果的 `tools` 应只有 `maestro-review__maestro_get_task`。如果配置由 OpenClaw Gateway 读取，确保 Gateway 进程也能解析该环境变量，改完配置后开启新一轮会话。

## 工作流

1. 从原始提交响应记下 `task_id`，用于查询同一条任务。
2. 在 OpenClaw 对话里发下面的提示词。查询接口返回 `status`、`finished_at` 和任务结果。
3. 任务还在运行时，等待后用同一个 ID 再查。失败时查看错误，把是否重试留给负责人决定。
4. 任务成功后，读取 `response.data.variants[0].output_url`。只有在有实际链接且人工回看了字幕、画幅和内容后才记为可交付。链接缺失时保留任务 ID 供排查。

## 关键 Prompt

```text
请用 maestro-review 的 maestro_get_task 查找这条已有的视频任务：<原 task_id>。
使用 compact=false。回报任务 ID 和状态。还在运行就显示当前进度并结束本轮。
如果成功且有视频链接，返回原始输出链接和供剪辑人员手动验收的三项检查。
如果失败或结果没有视频链接，说明问题并保留原 ID，禁止新建或重提任务。
```

## 踩坑

- 配置里只开放 `maestro_get_task`，让这一轮会话专注于交接，不开放生成或批量任务列表工具。
- 真实生产依赖按量计费的 Ace Data Cloud API。上面案例只查询已有任务。
- 从别人的账号获得任务 ID 不能取得访问权限。交接前确认收件人有对应访问权限，并通过合适的渠道共享输出。

## 验证记录

在 OpenClaw `2026.6.8` 的隔离配置中，`mcp probe` 实测仅暴露一个查回工具。通过同版本的 MCP 包和本机模拟 API 分别实测了运行中、成功和失败，三次请求均使用同一个原任务 ID，创建请求为零。成功时返回模拟视频链接，失败时带回错误。真实账号生成和人工成片验收由使用者在自己的项目执行。

[连接指南](https://docs.acedata.cloud/en/mcp/maestro) · [任务接口](https://docs.acedata.cloud/en/guides/maestro/maestro_tasks)

供稿关系披露：Ace Data Cloud 团队维护 Maestro MCP 并运营相关 API。
