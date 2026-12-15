# JEAuditFlow 8.7.0

JEAuditFlow is a local-first audit workbench for **Automotive SPICE 4.0** assessments: scope planning, evidence parsing, item-by-item review, AI candidate findings, assessor confirmation, baselines, closure gating and report export.

JEAuditFlow 是面向 Automotive SPICE 4.0 评估的本地优先审核工作台，覆盖范围规划、证据解析、逐条评审、AI 候选、评估师确认、基线、关闭门禁与报告导出。

## Release packages · 发布包

All packages are attached to the [JEAuditFlow v8.7.0 release](../../releases/tag/JEAuditFlow-v8.7.0) with SHA-256 checksums in `SHA256SUMS.txt`.

| Package | Contents |
| --- | --- |
| `JEAuditFlow-8.7.0-Backend.zip` | Node.js local service (`server.mjs`) and service overlay |
| `JEAuditFlow-8.7.0-Web-Client.zip` | Static web workbench served by the backend or opened standalone |
| `JEAuditFlow-8.7.0-Database.zip` | MySQL schema targeting database `jeauditflow_870` |
| `JEAuditFlow-8.7.0-Browser-Extension.zip` | Manifest V3 browser extension (Edge / Chrome, load unpacked) |

## What's new in 8.7.0 · 8.7.0 新增

- **Document recognition parser rewritten** — pure-JS parsing of DOCX, binary `.doc`/`.docm` and Helix HTML exports. Requirements unify into one entry per ID with per-entry embedded images, table attachments and requirement-type inference; a 76 MB `.doc` yields 400+ atomic entries and traceability HTML yields 500+.
  文档识别解析器重写：DOCX、二进制 .doc/.docm 与 Helix HTML 纯 JS 解析；需求按 ID 合并为单条目，支持条目级内嵌图片、表格附件与需求类型推断。
- **Document studio** — review recognized entries before they enter scope & evidence. 文档工作室：识别条目进入范围与资料前集中复核。
- **Archived assessment reports panel** — "已归档评估报告（初次审核依据）" with online preview and download as the initial audit baseline. 已归档评估报告面板支持在线预览与下载，作为初次审核依据。
- **Report templates aligned with assessment results** — every report (Trace Word/Excel, TUV Audit Issue Record, MBEAL Assessment Findings, TUV Issue Ledger and the PPTX decks) now lists **all assessor finding records** together with their **corrective action (整改措施)** and **closure state (关闭状态)**; AI candidates remain confined to the candidate appendix. 全部报告模板输出与软件评估 findings 及评估员填写结论一致。
- **CEP Jira import tooling** — normalized findings CSV/JSON plus assessor records JSONL for round-trip with Jira. CEP Jira 导入工具链。
- **JiraFlow 2.1.0** bridge. JiraFlow 2.1.0 桥接。

## Core workflow · 核心流程

Project overview → Plan assessment → Scope & evidence → Document studio → Item-by-item review (Tree/Grid) → Record consolidation → AI review → Version & baseline → Closure → Reports.

- **Assessor authority** — AI output is a candidate finding only; formal findings, ratings, closure and baselines require assessor confirmation. AI 输出仅为候选，正式结论必须由评估师确认。
- **Evidence roles** — Direct / Corroborating / Index-only distinctions are preserved end to end. 证据角色（直接/佐证/仅索引）全链路保留。
- **Local first** — projects, identities and evidence stay in the local workspace; no external writes to Jira/Feishu/Meego. 本地优先，不对外部系统写入。

## Browser extension · 浏览器插件

1. Download `JEAuditFlow-8.7.0-Browser-Extension.zip` and unzip it.
2. Open `edge://extensions` (or `chrome://extensions`), enable **Developer mode**, choose **Load unpacked** and select the unzipped `JEAuditFlow-8.7.0-Browser-Extension` directory.
3. The toolbar popup opens the landing page and shows active projects; the extension shares the 8.4-line extension ID, so it upgrades an installed 8.4.0 copy in place.

The package contains no user evidence, credentials, API keys, or server-side MySQL data. 插件包不含任何用户证据、凭据、API 密钥或服务端数据。
