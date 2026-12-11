# StoryForge

**Local-First Multi-Agent Long-Form Creative Writing & Narrative State Engine**

[![Website](https://img.shields.io/badge/Website-storyforge.page-1f6feb)](https://storyforge.page)
[![Web Studio](https://img.shields.io/badge/Web%20Studio-app.storyforge.page-2da44e)](https://app.storyforge.page)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

> **Language / 语言**: Primary documentation is in English. 简体中文简介见底部。

StoryForge is a local-first AI-assisted creative writing and narrative state management studio designed for fiction authors and interactive storytellers. Rather than acting as a stateless chat wrapper, StoryForge centers around a structured **Campaign runtime** powered by a **Rust + SQLite (WAL) core** that turns every accepted turn into verifiable updates across character knowledge, world bibles, plot quests, variables, and hierarchical chronicles.

---

## Links

- **Official Website**: [https://storyforge.page](https://storyforge.page)
- **Web Studio**: [https://app.storyforge.page](https://app.storyforge.page)
- **Support & Contact**: [support@storyforge.page](mailto:support@storyforge.page)
- **Security Policy**: [SECURITY.md](SECURITY.md)

---

## Core Architecture & Capabilities

- **Rust + SQLite Core**
  - Host-agnostic modular Rust engine paired with an atomic SQLite (WAL) state ledger.
  - Transactional saves with revision CAS barriers separating draft turns from committed canon.
  - Forkable plotlines from any accepted turn and portable v3 Campaign Bundles.
  - Local-first privacy: manuscripts and narrative state stay on your device; API credentials use OS-native keychains (`SecretRef`) with zero plaintext keys stored on disk.

- **3-Mode Adaptive Writing Pipeline**
  - **Continue Mode**: Fast single-pass narrative generation (1–2 LLM calls/turn) with compiled campaign context and asynchronous bookkeeping—ideal for everyday chapters.
  - **Duet Scene**: Focused multi-character choreography for high-tension dialogues and pivotal encounters.
  - **Full Ensemble**: Multi-agent orchestration with Director planning, per-character subagents, and Editor prose synthesis—with role-based model routing (lightweight models for planning/bookkeeping, flagship models for prose).

- **Chronicle A/B/C Hierarchical Memory**
  - Three-tier automated plot memory: turn recaps (**A**) distilled into arc chronicles (**B**) and global story summaries (**C**).
  - Hybrid keyword and semantic retrieval paired with stable prompt-cache epochs to maintain long-range continuity across multi-arc books.

- **Strict POV Isolation & Continuity Diagnostics**
  - Per-character knowledge provenance isolation ensures characters only act on information they have actually witnessed or learned, audited by `QualityGate` to prevent omniscient leaks.
  - Structured Variables, Quests, and World Bible extraction with deterministic regex pipelines and JSON/PNG character card import/export.
  - **Meta Agent Continuity Diagnostics** explains scene outcomes, flags canon contradictions, and proposes previewable state patches before committing changes.

---

## Desktop, Sidecar & Web Studio Runtimes

| Runtime | Highlights |
| :--- | :--- |
| **StoryForge Native Studio** *(Desktop & Mobile)* | Standalone lightweight app built with Tauri v2 and Vue 3 (Windows x64 & Android ARM64), offline-first SQLite ledger, OS-native credential storage (Windows Credential Manager / Android Keystore), four editorial color palettes + night-reading mode, and one-click v3 Campaign Bundle export. |
| **Host-Integrated Sidecar Edition** | Embeds the identical Rust core over stdio JSON-RPC into external AI workspaces, reusing host model providers with zero duplicated API keys, per-role routing, and sandboxed state panels. |
| **StoryForge Web Studio** *(Cloud Browser App)* | Available directly at [app.storyforge.page](https://app.storyforge.page) with multi-protocol BYOK (OpenAI Chat & Responses, Google Gemini, Anthropic Claude), curated starter presets & character cards, SillyTavern card import, and member writing credits. |

---

## Issue Feedback & Community Support

This repository serves as the public hub for **StoryForge** documentation, release announcements, bug tracking, and community feedback.

- **Bug Reports**: Open a [GitHub Issue](https://github.com/OpentoolRadar/storyforge/issues) specifying the runtime (`Native Studio`, `Sidecar`, or `Web Studio`), version/platform, steps to reproduce, and any redacted diagnostic details.
- **Feature Requests & Continuity Feedback**: Share workflow suggestions, narrative pipeline ideas, or multi-language localization improvements via GitHub Issues.
- **Account, Licensing & Direct Support**: Email [support@storyforge.page](mailto:support@storyforge.page).
- **Security Vulnerabilities**: Please do **not** open a public issue; follow the private disclosure instructions in [SECURITY.md](SECURITY.md).

---

## 简体中文简介

**StoryForge** 是一款面向长篇小说作者与互动叙事创作者的**本地优先多智能体创作与叙事状态引擎**，基于 **Rust + SQLite（WAL）核心**构建，提供 **Continue / Duet / Full Ensemble 三模式写作流水线**、**Chronicle A/B/C 三级分层剧情记忆**、**严格角色视角（POV）信息隔离**与可分叉事务存档。支持 **Windows / Android 原生桌面客户端**、**Sidecar 嵌入式运行时**及在线工作台 **[app.storyforge.page](https://app.storyforge.page)**。欢迎通过本仓库 Issues 提交 Bug 反馈与功能建议，或发送邮件至 [support@storyforge.page](mailto:support@storyforge.page)。

---

## License

This repository is licensed under the [MIT License](LICENSE). See [storyforge.page](https://storyforge.page) for full licensing and release details.
