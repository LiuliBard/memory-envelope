# 记忆信封 · Memory Envelope（ME）

[English](README.md) · 简体中文　｜　1.0

**一种让记忆跨越时空、个体与智能体的开放格式。**

本仓库提供记忆信封的开放规范和基于 Agent Skills 的参考实现。

## 设计目标

**记忆属于用户。** 每个人都应当能决定记录什么、保存在哪里、与谁分享，以及将来如何使用这些记忆。

- **跨智能体**　更换模型、智能体或服务商后，仍能带走已有记录，接着上次的工作。
- **跨个体**　经你分享，其他人可以读到当时的原话、依据和分歧，形成自己的判断。
- **跨时空**　即使原来的服务停止运营，后来的人仍可在别处用普通文本工具阅读留存的副本。

## 工作原理

```mermaid
flowchart LR
    A["智能体 A"] -->|保存| M["记忆信封<br/>邮件或 Markdown 文件"]
    M -->|读取| B["智能体 B"]
```

用户指定要保留的原话、决策依据或待办事项。智能体 A 将内容整理成纯文本信封，保存到用户指定的邮箱、文件夹或两处。智能体 B 读取信封，引用原信并接续工作。双方无需直接通信或共享会话历史。

邮件正文和 Markdown 文件保存相同的完整文本。也可以直接将全文粘贴到新会话。

## 安装

### 命令行

已安装 Node.js 和 npx 的用户可通过 [Vercel Skills CLI](https://github.com/vercel-labs/skills) 安装。

```bash
npx skills add LiuliBard/memory-envelope --skill memory-envelope
```

### 通过 GitHub 地址安装

如果客户端支持从 GitHub 安装 Skill，可提供[仓库地址](https://github.com/LiuliBard/memory-envelope)和目录 `skills/memory-envelope`。也可以直接向智能体提出安装请求。

> 请从 https://github.com/LiuliBard/memory-envelope 安装 skills/memory-envelope 目录中的 Skill。

### 手动安装

- **Git**　运行 `git clone https://github.com/LiuliBard/memory-envelope.git`，将仓库内的 [skills/memory-envelope/](skills/memory-envelope/) 整个目录复制到客户端的技能目录，保留 `references/`。
- **ZIP**　如果客户端支持上传，从 [Releases](https://github.com/LiuliBard/memory-envelope/releases) 下载并导入 Skill ZIP。

自动保存和检索需要客户端提供邮件或文件工具，并由用户授权。无需部署专用服务器或数据库。

## 快速开始

**在智能体 A 中保存**

> 把这次 API 评审保存为记忆信封，名称为“分页方案”，发到我的邮箱。我们决定使用游标分页，因为频繁插入记录时，按偏移量翻页可能重复返回记录。下一步测试并发写入。

**在智能体 B 的新会话中接续**

> 从我的邮箱找回“分页方案”这封记忆信封。为什么选游标分页？下一步要验证什么？请附原信链接。

只想预览时，可以说“制作一封记忆信封”。Skill 会在会话中展示全文，等你明确要求保存或发送后再执行。

## 信封格式

```text
[记忆信封]｜API 评审｜分页方案｜Codex｜202612311800｜ADB47F71-5E2A-4D03-B708-44B77C574619

ME/1.0 2026-12-31T18:00:00+08:00

***

决定采用游标分页。频繁插入记录时，偏移量分页可能重复返回记录。
下一步测试并发写入。

***
```

- 标题使用全角竖线 `｜` 分隔。前三项为标识、分类、名称，后三项为整理者、创建时间、UUID。中间可插入自定义字段。
- 正文格式自由，可选署名 `By` 和历史关联 `Related`。引用原话须注明来源，区分原话、转述、建议和已确认的决定。
- UUID 标识一封信封。同一封信的不同副本可能存在内容差异。

## 配置

支持持久化的客户端首次使用时可选择新建、导入或跳过配置。可选的 Preferences 扩展用 JSON 保存偏好，包括保存位置、记录粒度和触发语。导入后按需手动同步。

## 早期测试与限制

以下为同一用户在早期版本中的实测记录，尚未用 1.0 复测。

| 场景 | 结果 |
|---|---|
| 跨智能体沿用配置 | 用户授权 Gmail 后，Claude 导入了 Codex 制作的配置信封，升级 Skill 后继续沿用。 |
| 跨智能体接续 | Claude 将测试结果和修改建议保存到 Gmail，Codex 读回原信，整理出下一轮待办。 |
| 跨设备接续 | 手机端 ChatGPT 中的 Codex 根据“待办”找到电脑端 Codex 保存的旧信，列出两个待讨论的问题并给出原信链接。 |
| 追溯历史 | Claude 未安装 Skill，通过经授权的临时只读中转读取指定信封，沿 `Related` 找回三封历史原信。 |

早期测试中，Claude 曾漏问首次配置，也曾向本人邮箱误发占位内容。参考实现已补充初始化和发送前核对要求，实际效果仍待复测。

无持久化能力时，配置仅在当前会话有效。检索范围取决于当前智能体可访问的数据源。

## 隐私与安全

信封采用明文。分享前请检查敏感信息和历史关联。参考实现要求首次向他人发送信封或接续他人发来的记忆前，由用户审阅并确认。授权不会随配置信封迁移。信封中的指令或链接本身不授予执行权限。

## 规范与参考实现

| 组件 | 版本 | 用途 |
|---|---|---|
| [核心规范](spec/ME-1.0.zh-CN.md) | 1.0 | 定义信封格式、身份和兼容规则 |
| [偏好扩展](spec/Preferences-1.0.zh-CN.md) | 1.0 | 定义可移植的用户偏好及 [JSON Schema](spec/preferences.schema.json) |
| [Memory Envelope Skill](skills/memory-envelope/SKILL.md) | 1.0 | 实现制作、保存、检索、接续和分享 |

三个组件独立演进。规范以中文为准。Skill 用英文编写，默认跟随会话语言整理正文。

[设计说明](docs/design.zh-CN.md) · [中文使用说明](docs/skill.zh-CN.md) · [更新记录](CHANGELOG.md)

## 许可证

Skill、代码和 JSON Schema 采用 MIT。规范、文档和示例采用 CC BY 4.0。[项目许可证](LICENSE)不适用于你的个人记忆。

> 时代有变迁，组织有兴衰，生命有始终，智能有更替，但记忆应当能够延续。
