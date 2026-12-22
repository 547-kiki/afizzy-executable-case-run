# Afizzy Executable Case Run

一个用于 Afizzy / AI Chat Roleplay 的 Cursor Skill。用户给出需求后，写出可执行 case，在真机上逐条执行，并交付 canvas 测试报告。

适用写出 case、真机测试、按需求测试、Fizz 扣费核对、内心想法、提交 TAPD 缺陷和产出测试报告。

## 安装

将仓库克隆到 Cursor Skills 目录：

```bash
git clone https://github.com/547-kiki/afizzy-executable-case-run.git ~/.cursor/skills/afizzy-executable-case-run
```

重启或刷新 Cursor 后，可通过 `/afizzy-executable-case-run` 调用。

## 使用

```text
/afizzy-executable-case-run 根据这份需求写出可执行 case，上真机执行，并给出报告。
```

写用例前会读取 `ai-tool-case-design`。写完第一版后按原文重新筛查，Excel 增加 `覆盖核对`。能合并的 case 可以一起测，但仍按原编号分别记结果。失败或部分通过先给缺陷草稿，用户明确同意这一张之后，才用 `tapd` CLI 按约定模板提交。最终报告是 canvas，不是聊天里的表格。
