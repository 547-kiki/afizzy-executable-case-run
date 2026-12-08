# Afizzy Executable Case Run

一个用于 Afizzy / AI Chat Roleplay 的 Cursor Skill。用户给出需求后，写出可执行 case，在真机上逐条执行，并交付 canvas 测试报告。

适用写出 case、真机测试、按需求测试、提交 TAPD 缺陷和产出测试报告。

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

写用例前会读取 `ai-tool-case-design`。缺陷只在用户要求提交时，用 `tapd` CLI 按约定模板创建。最终报告是 canvas，不是聊天里的表格。
