# UPSTREAM｜Longform Fiction

- 上游仓库：[oldwinter/skills](https://github.com/oldwinter/skills)
- 上游目录：`longform-fiction/`
- Skill URL：[longform-fiction/SKILL.md](https://github.com/oldwinter/skills/blob/524937c6aabe0cce30339e95f1c4c6029761c4b8/longform-fiction/SKILL.md)
- 分支：`main`
- 上游目录最近提交：`524937c6aabe0cce30339e95f1c4c6029761c4b8`
- 上游更新时间：`2026-11-28T13:48:14Z`（UTC）
- 许可证：MIT（原始根目录 `LICENSE` 已保留）
- 上游功能文件：4 个；连同原始 LICENSE 共 5 个上游文件
- 本次同步时间：`2026-11-28T17:00:19Z`（UTC）

## 保留文件
- `LICENSE`
- `longform-fiction/SKILL.md`
- `longform-fiction/agents/openai.yaml`
- `longform-fiction/scripts/count_words.py`
- `longform-fiction/tests/test_count_words.py`

## 本次变更
- 更新 `longform-fiction/SKILL.md`：明确字数验收单位、规划文件排除与 include/exclude 行为。
- 更新 `longform-fiction/tests/test_count_words.py`：补充中文、拉丁词、BOM、目录扫描、排除规则和去重场景的测试覆盖。
- `agents/openai.yaml`、`scripts/count_words.py` 和原始 LICENSE 未发生变化，沿用上一轮已核验镜像。

## 完整性说明
固定上游提交的 `longform-fiction/` 目录包含 4 个功能文件，另使用仓库根目录 MIT LICENSE。仅同步本 Skill 的功能依赖；仓库级 README 和其他无关项目文件不纳入镜像。两个变更文件的 Git Blob SHA 与固定上游提交一致。脚本和测试只静态复制，未执行。
