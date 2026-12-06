# LocalSandbox 完整闭环演示视频

## 文件

- `local-sandbox-loop.mp4`：55 秒，1280×720，24fps，无声终端风格演示（H.264 / avc1，1.8 MB）。
- `render_demo.py`：渲染脚本，从真实运行产物生成视频帧，可重复生成。
- `frame-*.png`：抽帧预览（可删除）。

## 视频内容（8 个分镜）

| 时间 | 场景 | 画面来源 |
|---|---|---|
| 0–3s | 开场：定位与闭环路径 | 标题文案 |
| 3–8s | CLI 入口与命令 | 实际执行的 `bale run` 参数 |
| 8–18s | 工具治理 | `trace-video.jsonl` 中的 `tool_call` 事件 |
| 18–28s | 状态与证据 | `run-video.json` 的 status / iterations / tokens / diff / checkpoints |
| 28–36s | 追踪 | Trace 事件计数 + model/tool 耗时 |
| 36–43s | 报告 | `report-video.md` 实际输出 |
| 43–51s | 恢复 | `app-after.py` 与 `app-before.py` 左右对比 |
| 51–55s | 结尾：可协作取消 / 可恢复 / 可审计 / 可评测 | 文案 |

## 真实运行数据

- 环境：conda `multi-turn-task-agent`，Ollama `qwen3:8b`，**LocalSandbox**（Docker daemon 未启动）。
- 任务：在 `app.py` 的 `greet()` 加一行 docstring，不改 `shipping_cost()`。
- 结果：`status=completed`，6 轮迭代，5 次工具调用，14,071 tokens，125,011 ms，1 个 checkpoint。
- diff：仅新增 `"""Greets a person by name."""`，`shipping_cost()` 未改动。
- 恢复：`bale undo --snapshot 8bec3902ed92 --yes` 回到基线，文件恢复原状。

## 证据文件

- `../demo-state/run-video.json`：RunResult 原始 JSON。
- `../demo-state/trace-video.jsonl`：JSONL Trace span 树。
- `../demo-state/report-video.md`：Markdown 运行报告。
- `../demo-state/sessions-video.db`：SQLite Session。
- `../demo-state/app-after.py` / `app-before.py`：恢复前后文件快照。

## 用法

在作品集案例页中嵌入该 mp4（`<video controls preload="metadata" poster>`，带封面、不自动播放），下方配 2–3 张 `frame-*.png` 静态锚点图。H.264 / avc1 编码，浏览器可直接播放。

## 诚实边界

视频展示的是 **LocalSandbox（非安全边界、非 hermetic）** 下的闭环。golden-v1 的 baseline/candidate 评测是在 Docker + 禁网环境完成的，两者应在作品集里分开标注，不要混为一谈。
