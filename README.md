# 音乐热点工作台 · 大冰的小屋

把公开音乐榜单、话题、可复拍视频和听众反馈汇总到一个本地 HTML。首页按日期显示一条「今天拍」和两条「继续观察」，并展示选题依据和来源链接。

## 打开演示

在仓库根目录执行以下命令。需要 Python 3.9 或更新版本以及现代浏览器。Windows 可把 `python3` 换成 `py -3`。

```sh
python3 scripts/workbench.py publish --workspace demo-output --input examples/2025-01-14.json
python3 scripts/workbench.py publish --workspace demo-output --input examples/2025-01-15.json
```

在浏览器打开 `demo-output/热点监控工作台.html`，用右上角日期切换两份日报。演示可离线生成，所有歌曲、榜位、互动和听众反馈均为虚构，来源链接使用 `example.com`。

## 生成自己的日报

```sh
python3 scripts/hotspots.py collect --music-support --bilibili-candidates --output output/取数.json
python3 scripts/prepare.py --input output/取数.json --output output/日报草稿.json
python3 scripts/workbench.py validate --input output/日报草稿.json
python3 scripts/workbench.py publish --workspace output --input output/日报草稿.json
```

字段和示例见[工作台说明](references/workbench.md)。发布前核实草稿中的榜期、版本和原帖，再填写首页的 `selection`。听众反馈可录入 `audience`。重新采集时使用新的取数文件名和草稿文件名。同日期发布会更新那一天的归档。

在 Codex 中，也可以将 `music-hotspot-workbench` 放进用户或项目的 Skills 目录，然后使用 `$music-hotspot-workbench` 运行。入口和选取原则见 [SKILL.md](SKILL.md)。

## 本地数据

公开行情采集使用来源站点的公开页面和接口。工作台接受手动整理的听众反馈，发布时会把日报和反馈一并嵌入生成的 HTML。分享演示时可以从虚构示例生成 HTML。建议把自己的输出目录放在 Git 忽略的 `output/` 中。
