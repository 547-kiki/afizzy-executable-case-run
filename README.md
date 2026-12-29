# Afizzy 需求测试 · afizzy-executable-case-run

面向 Afizzy / AI Chat Roleplay 项目组的测试技能，支持按需查规则、设计用例、执行真机测试、复测和整理报告。完整流程见 [SKILL.md](SKILL.md)。

## 项目组可以直接查什么

| 专题 | 主要检查项 |
| --- | --- |
| [角色与多人故事](references/stories.md) | 单人和故事分步创建、人物与玩家人设、公开审核、开聊与剧情、模型限制、场景媒体、多人角色公共契约 |
| [语音播放与扣费](references/voice.md) | 单人和多人对白分组、说话人、计费样例、首次告知、自动播放、重播、余额不足和失败恢复 |
| [聊天与生成回归](references/chat.md) | 生成链路与读写分离、消息费用、记忆用量与上限、过滤恢复、自动生图和视频、连续聊天、媒体删除、关注 |
| [任务、活动与创作者收益](references/economy.md) | 普通任务、圣诞节盲盒、礼物、礼包、创作者分成、Coins 兑换与人工提现 |

每份清单记录对应版本的历史验收口径。实际测试以本期需求和已确认配置为准，清单本身不表示所有平台都已实测通过。

## 安装和更新

需要私有仓库读取权限。首次安装时按使用环境选一条命令，保留整个 `references/` 目录。

```bash
# Codex
git clone https://github.com/547-kiki/afizzy-executable-case-run.git ~/.agents/skills/afizzy-executable-case-run

# Grok 读取 Cursor 用户技能的环境
git clone https://github.com/547-kiki/afizzy-executable-case-run.git ~/.cursor/skills/afizzy-executable-case-run
```

已通过 Git 克隆的用户在对应仓库内运行 `git pull --ff-only`。手动安装的用户先保留本地更改，再一起更新 SKILL.md 与 references 目录。刷新技能或开始新对话。

用例设计依赖 `ai-tool-case-design`。真机执行按需准备 Android adb 或 `ios-real-device`、测试包、专用账号和可核验的数据。提交缺陷需配置 TAPD CLI 并逐单确认。报告用 Canvas 展示。

## 调用示例

- 使用 afizzy-executable-case-run 解释单人语音和多人故事语音怎么扣费，给出计算样例。
- 按这份多人故事需求生成 Excel 与覆盖核对表，先不执行。
- 用测试设备验证语音自动播放第二组失败后的重试和扣费，逐条记录结果。
- 根据这份 PRD 执行完整测试，汇总未测项、缺陷、账单证据和超过 10 秒的操作。

## 维护方式

新增规则时，先核实生效版本和出处，区分验收预期、实测现象与待确认项。同步更新专题文件、主技能索引及这里的目录。仅分享可复用规则，保留原始测试资料在受控环境。
