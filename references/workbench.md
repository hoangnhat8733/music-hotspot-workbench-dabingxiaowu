# 工作台和日期归档

- `热点监控工作台.html` 可直接在浏览器打开。发布会把历次日报和听众反馈嵌入 HTML。继续编辑时保留「日报归档」。
- `日报归档/YYYY-MM-DD.json` 每个日期一份。同日更新已有日期，其他日期继续保留。日历依据北京时间，平台原帖和榜单分别保留各自的时间。
- 页面右上的「外观」可以改预设、强调色、留白、版式和标题字形。将导出的「工作台风格.json」放到工作台所在目录，可让下一份也沿用。也可以直接请 Codex 改这份设置并重建。页面即时调整依赖浏览器本地保存能力，导出设置可以跨浏览器使用。

风格字段均可省略，`accent` 留空使用预设色。

| 设置 | 取值 |
| --- | --- |
| preset | `xiaowu` 墨黑，`paper` 米纸 |
| accent | 例如 `#FFC200` |
| density | `comfortable` 舒展，`compact` 紧凑 |
| layout | `columns` 并排，`stacked` 纵排 |
| font | `ink` 书写风格，`system` 系统字体 |

改更细的布局时，将 `assets/workbench.html` 复制为工作台同目录的「工作台模板.html」，在副本内改样式。保留一个 `__WORKBENCH_DATA__` 入口及日期、首页、音乐、话题和视频导航。发布与重建会优先使用这份副本。`--template` 可指定本地预览模板。

# 日报字段

取数后运行 `prepare.py` 可获得草稿。所有 URL 都用公开 HTTPS 链接。时间字段使用带时区的 ISO 时间，例如 `2025-01-15T15:18:00+08:00`。榜期只有日期时用 `YYYY-MM-DD`。

- 顶层为 `date`、`updated_at`、`music`、`topics`、`videos`、`sources` 和 `notes`。日期格式 `YYYY-MM-DD`。来源为 `{label,url}` 数组，`notes` 为文本数组。
- `music` 包含 `note`、`groups` 和 `charts`。`groups` 固定 `multi`、`rising`、`bgm` 三个数组。每首填写 `title,artist,ranks,summary,url,playback,action`。`ranks` 是 `{label,rank,url}` 数组。`playback` 用 `verified`（本轮实播）、`earlier`（以前实播）或 `unchecked`（未实播）。在 `summary` 写版本、实播时间或时长。榜单填 `name,url,captured_at,released_at,tracks`，榜位列使用 `{rank,title,artists}`，`artists` 为文本数组。
- `topics` 和 `videos` 均为 `{note,items}`。每项必填 `title,url,reason,published_at,checked_at,likes`。话题另有 `extra`，可写分享或榜单依据，也可留空。视频另填 `author,comments,saves,shares,status`。状态 `new` 为本轮新入选，`reviewed` 为已报作品复核。同一时点的互动数保留平台显示精度，如 `168.6 万`、`3,594`。只有平台明确显示零时填 `0`。
- `selection` 为可选的首页数据，含 `checked_at`、`pick` 和 `watch`。`pick` 放一条拍摄建议，`watch` 放两条观察线索。每条都是 `{title,version,reason,action,sources}`。`sources` 是 `{label,url}` 数组，`action` 是拍法或下次需要复核的信号。
- `audience` 为可选的听众反馈数组。每项使用 `song`、`source` 和可选的 `detail`。`source` 可用 `店里点歌`、`直播留言` 或 `视频评论`。有可核实的数量时填写 `count` 和 `unit`。`audience_notes` 可补充取数范围和核查状态。
- `is_demo` 为可选布尔值。虚构示例把它设为 `true`，页面会显示「虚构演示数据」。
- 数据不足时保留空数组，用 `note` 写本轮情况。展示历史榜单回放时标明其快照日期和未核内容。

从别处收到某天的日报 JSON 时，可以先用 `workbench.py validate --input <日报.json>`，再用 `publish` 导入。更新已有日期前先比较核验时间。改外观时只运行 `rebuild`。
