---
name: afizzy-executable-case-run
description: >-
  Runs an Afizzy / AI Chat Roleplay requirement as executable cases on a real
  device, submits bugs only with the tapd CLI and the agreed description
  template, and delivers the final report as a Cursor canvas. Use when the
  user gives an Afizzy PRD or requirement and asks to write cases, execute
  cases, test on device, file a TAPD bug, or produce the test report. Triggers
  include Afizzy、执行 case、真机测试、按需求测试、提交缺陷、测试报告.
---

# Afizzy 需求执行

用户给出 Afizzy / AI Chat Roleplay 需求并要求写出可执行 case、上真机执行时，按本流程做完。不要只停在用例表，也不要用聊天里的表格代替最终报告。

写用例前先读 `ai-tool-case-design`。提交缺陷时不要用浏览器填表，也不要走 `tapd-bug-submitter`。

## 流程

1. 先读需求原文。用户问「文档有没有写」「在哪一节」时，用可点击的代码引用标出原文行号。
2. 写出可执行 case，并生成 Excel。一条 case 只验证一个结论，包含编号、前置、步骤、预期、优先级、需求依据。Excel 放到 `artifacts/<主题>-<YYYYMMDD>/`，不要覆盖用户下载目录里的默认文件名。
3. 上真机逐条执行。每执行完一条，就在对话里汇报这一条的结果，不要攒到最后。
4. 需要产品取舍、账号或锁屏确认时，先截图再问。不要猜数字密码。用户说自己安装包时，不要代装。
5. 用户要求提交缺陷，或本轮已经授权「仍报错就提交」时，按下面的模板用 `tapd` CLI 提交。未授权不要开单。
6. 全部执行完后，用 canvas 出最终报告，并在对话里给出该文件的链接。

## 执行口径

- 计数、开关或编辑器状态通过，不等于保存通过。涉及保存的 case 必须保存后重新打开，核对长度、首尾和开关。
- 字数超出后不计入超出部分，可以判通过。超出内容如果被存下来，必须回读。超出后没有提示、保存直接报错，判失败。
- 旧客户端按旧上限保存成功才算兼容。把新上限写进去，确认仍按旧逻辑截断或拦截，并且保存成功、不被新上限干扰。
- 需求没要求公开时，保持不公开，不用「开启故事」代替保存。不要清空应用数据。
- 不要改用户自己的角色或人设。测试数据用单独的私人角色。

## 缺陷

工作区未说明时用 `--workspace-id=30178361`。凭据只读 `~/.tapd.json`，不要把 token 写进仓库、规则或对话。

发现版本写 `--custom-field version_report=<版本>`。版本必须是用户指定的已有版本，例如 `1.14.0`。不要用 `versionName` 里的构建号新建版本，例如不要写成 `1.14.0-26120264`。

不要填写迭代，创建和更新都不要传 `--iteration-id`。右侧只提交这五项：发现版本、模块、优先级、处理人、项目。项目写 `--custom-field custom_field_one=<项目名>`，AI Chat Roleplay 填 `AI Chat Roleplay`。

优先级：高 `high`，中 `medium`，低 `low`。处理人用用户当次指定的 TAPD 账号，多个用分号连接。测试人员写王思琪，除非用户另指定。模块按现象填写，Android 客户端用 `Android`。

标题只用 `【Always】`、`【Sometimes】`、`【Once】` 加一句现象。

描述写入文件后用 `--file` 提交。TAPD 会把单个换行并成一段，所以每个加粗标题后面必须空一行。失败和部分通过提交缺陷时，预期结果只写这一条本来要满足的结果。部分通过不能只写已经做到的部分，要写出没满足的那一部分。模板如下，标题文字不要改：

```
**前提条件：**

1.

**SW：**

<已有版本号，例如 1.14.0>

**HW：**

<机型、系统、语言>

**操作步骤：**

1.

**预期结果：**

1.

**实际结果：**

1.

**复现概率：**

Always，x/x（100%）

**Tester：**

王思琪
```

创建：

```bash
tapd bug create --workspace-id=30178361 --title='【Always】…' --priority=high --severity=serious --current-owner='<处理人>' --module=Android --custom-field version_report=<已有版本> --custom-field custom_field_one='AI Chat Roleplay' --file=<描述文件>
```

创建后立刻 `tapd bug show <id> --workspace-id=30178361`，核对发现版本、模块、优先级、处理人和项目。迭代应为空。正文标题被挤成一段时，用 `tapd bug update <id> --workspace-id=30178361 --file=<描述文件>` 改正，不要再开一单。不要补迭代。

截图和脱敏日志用：

```bash
tapd attachment upload --workspace-id=30178361 --type=bug --entry-id=<id> --custom-field=description --file=<文件>
```

不要上传含设备标识或未脱敏请求体的原始日志。`tapd image upload` 不能代替这个附件命令。

## 最终报告

报告是一个 canvas，不是聊天里的 Markdown 表。写到当前工作区的 `canvases/<kebab-name>.canvas.tsx`。参考同目录已有的 `memory-model-v112-20261124-summary.canvas.tsx` 和 `char-limit-20261202-summary.canvas.tsx`。

页面顺序固定：

1. `H1` 标题，副标题写机型、版本、日期。
2. 一条结论 `Callout`。有失败或未完成回读时用 warning。
3. 四个 `Stat`：通过、失败、部分通过或无法测试、已提交缺陷。没有的项写 0，不要省略。
4. `环境` 表。
5. 按基础功能、保存回读、兼容、风险分节，每节一张表，列是用例、内容、结果、记录。结果只用「通过」「失败」「部分通过」「无法测试」，并用对应行色。结果为「失败」或「部分通过」时，记录先写实际现象，句末续上预期，格式固定为「预期：…」。预期只写这一条本来要满足的结果。部分通过只写没满足的那一部分。部分通过如果自动操作没采全，或颜色、手感还要人眼确认，句末再续「需人工复核。」。现象已经看清、只是没完全满足预期的，不写这句。通过、无法测试不补预期，也不写需人工复核。对话里的逐条汇报同样遵守。提交缺陷时同样带上这句预期。
6. 两张并排卡片：已提交缺陷（含 TAPD 链接）和测完后的账号或数据。没有缺陷时只保留数据卡。
7. 证据 `Callout`，指向本轮 Excel 和截图目录。

对话里用该 canvas 的绝对路径做链接，并说明可以在聊天旁边打开。每条 case 的过程汇报仍然留在对话里。
