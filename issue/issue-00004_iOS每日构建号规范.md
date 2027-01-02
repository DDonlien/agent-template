---
uid: "00004"
type: DOC
status: 待验收
importance:
emergency:
updated-time: '2027-01-03T01:30:22+08:00'
updated-by: github.com/DDonlien
created-time: '2027-01-03T00:55:36+08:00'
created-by: github.com/DDonlien
start-time: '2027-01-03T00:55:36+08:00'
closed-time:
created-version:
closed-version:
estimated-workhour:
actual-workhour:
commit-related:
  - 6992c5c4279fe2a320291b272e3fba0d0ba3bba6
parent-issue: []
feishu-record-id:
feishu-record-url:
assignees: [github.com/DDonlien]
tags: [iOS, agent-template]
---

# Description

在 [App 标准模板](../app-agent-template/AGENTS.md#ios-每日构建号)中规定每款 iOS App 的每日构建号。沿用现有项目的计数方式，明确不同渠道如何接续序号，以及哪些操作沿用原号。

App 内显示每日构建号时，月日段固定四位。例如 `27.103.1` 显示为 `27.0103.1`，原始构建号和旧版单段编号保持不变。

## 需求原文

> 那我们所有的 iOS App 本地启动时，build no. 都统一用 yy.MMdd.序号，每天从 1 开始递增
>
> [Codex 对话](codex://threads/01a2c7c8-126c-79f3-be99-932d0be99120)

> 每款 App 各自每天从 1 开始，本地、TF 和正式版共用
>
> [Codex 对话](codex://threads/01a2c7e7-63e8-7e03-a6f6-8fb7b8c4f834)

> 纳入标准的AGETNS.MD
>
> [Codex 对话](codex://threads/01a2c7c8-126c-79f3-be99-932d0be99120)

> TestFlight 里，那我们所有 App 内的构建号显示都统一强制补齐四位吧
>
> AGENTS.MD文档也同步这个规范
>
> [Codex 对话](codex://threads/01a2c7c8-126c-79f3-be99-932d0be99120)

# Comments

## 20270103-013022_Codex_GPT-6.3-ASTRA-MEDIUM-UNKNOWN

**来自 Codex Agent，模型：GPT-6.3-Astra-Medium**

> 6992c5c4279fe2a320291b272e3fba0d0ba3bba6（上次构建号规范提交）

App 标准模板已补充显示规则。已核对六个项目的 `AGENTS.md` 与 App 标准模板的每日构建号规则一致。

> [Codex 对话](codex://threads/01a2c7c8-126c-79f3-be99-932d0be99120)

---

## 20270103-005548_Codex_GPT-6.3-ASTRA-HIGH-UNKNOWN

**来自 Codex Agent，模型：GPT-6.3-Astra-High**

App 模板新增「iOS 每日构建号」，元模板增加直接入口。对照必乐、GitTogether、Intake、myMark 和 iClash 的构建脚本，确认每日编号格式及归档复用规则。已检查两处文档链接、模板版本和 Git 差异。仅修改规范及维护记录，未构建或发布 App。

> [Codex 对话](codex://threads/01a2c7c8-126c-79f3-be99-932d0be99120)
