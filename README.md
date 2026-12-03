# <Project Name> · Cross-Platform Full-Stack Showcase

<p align="center">
  <strong><a href="#-english">English</a></strong> · <strong><a href="#-中文">中文</a></strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Status-In%20Progress-blue" alt="Status" />
  <img src="https://img.shields.io/badge/Built%20With-Human%20Architecture%20%2B%20AI%20LLMs-purple" alt="AI + Human" />
  <img src="https://img.shields.io/badge/Clients-Android%20%7C%20iOS%20%7C%20macOS%20%7C%20HarmonyOS%20%7C%20Flutter%20%7C%20MiniProgram-black" alt="Clients" />
  <img src="https://img.shields.io/badge/Backend-Spring%20%2F%20Kotlin-6DB33F" alt="Backend" />
</p>

> A multi-platform full-stack engineering showcase built through **Human Architectural Thinking + AI LLMs**—powering consistent native & cross-platform experiences from a single design language and contract-first architecture.  
> 一个基于 **AI 大模型 + 人工思想架构** 打造的全栈多端工程实践：以统一设计语言与契约优先架构，驱动多端原生与跨端客户端协同交付。

---

## 🎬 Multi-Platform Demos / 多端实机演示

> Real device & desktop recordings demonstrating visual consistency, native interaction feel, and shared core flows across platforms.  
> 以下均为真实客户端运行录屏，展示多端在视觉规范、交互手感与核心链路下的一致性。

▶️ **[Watch the full demo / 观看完整演示](./2026-12-02-v2version.MP4)**

| Platform / 平台 | Tech Stack / 技术栈 | Demo / 演示 |
| :--- | :--- | :--- |
| **Android** | Kotlin · Jetpack Compose | [Demo Video / 演示视频](./2026-12-02-v2version.MP4) |
| **iOS** | Swift · SwiftUI | [Demo Video / 演示视频](./2026-12-02-v2version.MP4) |
| **macOS** | Swift 6 · SwiftUI | [Demo Video / 演示视频](./2026-12-02-v2version.MP4) |
| **HarmonyOS** | ArkTS · ArkUI | [Demo Video / 演示视频](./2026-12-02-v2version.MP4) |
| **Flutter** | Dart · Flutter | [Demo Video / 演示视频](./2026-12-02-v2version.MP4) |
| **Mini Program / 小程序** | WeChat Mini Program | [Demo Video / 演示视频](./2026-12-02-v2version.MP4) |

---

## 🖼️ Screenshots / 界面截图

> Core workbenches of the engineering workflow.  
> 工程闭环中的核心工作台。

### 0. 交付产物 / Deliverables

我一个人为了审核多个app的运行结果，做了一个截图方便观察，ai轮换审核也做， 门禁加了有30多个，harness轮询机制我怕烧我token就先没做

![0. 多端总览](./0.png)

### 1. 总共 8 步流程 / 8-Step Workflow

1-8步流程能满足，图片这个7是避坑指南中的一部分，
ai能力强弱不能决定最终结果，所以这套架构要足够

![1. 总控台](./1.总控台.png)

### 2. 核心原理 / Core Principle

图片这种能看到AI标注是有明显错误，所以需要人工校对，人工可介入和最终裁定

![2. 设计工作台](./2.设计工作台.png)

### 3. 任务拆解 / Task Breakdown

批量完成任务时有谢模型会超出上下文，也不方便我看我自己的哪些任务完成到哪了
所以拆解分片是合适的，当然配套的还有知知执行树，反正AI干活不靠谱只能人工架构

![3. 任务板](./3.任务板.png)

### 4. 测试平台 / Testing Platform

最后只需要关心这里，发布一下后端，发布一下各端
每个端截图看下是否有视觉偏差，静态的好使，动态的描述化确实有点麻烦，一端改几端要自动回归

![4. 自动化工作流](./4.自动化工作流.png)

### 5. 代码展示 / Code Showcase

其实flutter也写了，但是flutter我只写了web,后面还会把kmp也一下

![5. 代码和产物截图](./5.代码和产物截图.png)

---

## 🌐 English

### Overview

Built on a **Human Architecture + AI LLM Execution** paradigm: human engineering judgment defines the system boundaries, design contracts, and quality gates, while AI LLMs accelerate multi-platform implementation and verification across the entire stack.

- **Mobile Clients**: Android (pure Jetpack Compose), iOS (SwiftUI), HarmonyOS (ArkTS / ArkUI), Flutter
- **Desktop Client**: Native macOS app (Swift 6 / SwiftUI)
- **Light App & Web**: WeChat Mini Program, Admin Console, and Engineering Docs
- **Backend**: Modular backend services (Kotlin / Spring ecosystem + managed relational DB migrations)

### Technical Highlights (High-Level)

1. **Design-to-Code Single Source of Truth**
   - Design tokens (color, spacing, radius, motion, touch targets) are maintained in one canonical source and automatically generated for every client platform to eliminate visual drift.
   - A platform-agnostic component manifest tracks shared UI components, style variants, and unified vector icons while preserving native interaction ergonomics on each OS.

2. **Clean Client Architecture & API Resilience**
   - Strict layered separation (`Common / Contracts / Domain / Network / Storage / UI / Feature`) prevents UI or framework concerns from leaking into domain logic.
   - Network boundaries treat server payloads defensively: nullable wire DTOs are normalized into strongly typed domain models, with unified token refresh handling and clean account-switch cache isolation.

3. **Modular, Contract-First Backend**
   - Business domains are organized as isolated modules with clear data ownership, driven by an OpenAPI contract as the shared source of truth between backend and all clients.
   - Standardized database migration governance and multi-layer security/isolation checks.

4. **Human-Guided AI Engineering & Automated Governance**
   - Deterministic static gates continuously verify architecture boundaries, token freshness, cross-platform component parity, and API contract alignment.
   - Language-agnostic shared behavior fixtures codify critical state machines and edge cases so every client behaves identically.
   - Structured rules and context tooling keep AI-assisted multi-platform delivery fast, predictable, and verifiable.

### Current Progress

- [x] Multi-platform clean foundations, automated design tokens, and shared UI component baseline
- [x] Core authentication & shell navigation flows (Android / iOS / macOS / HarmonyOS / Flutter / Mini Program)
- [x] Automated cross-platform contract & consistency quality gates
- [ ] Ongoing business modules & real-device polish

### Contact

Feel free to open an Issue or reach out to discuss **Human + AI full-stack engineering, multi-platform consistency, or native/cross-platform architecture**.

---

## 🇨🇳 中文

### 项目概览

本项目基于 **AI 大模型 + 人工思想架构** 的工程范式打造：由人工主导系统边界、设计契约与质量门禁，结合 AI 大模型高效驱动全栈多端并行实现与自动化验证。

- **移动端**：Android（纯 Jetpack Compose 架构）、iOS（SwiftUI）、鸿蒙 HarmonyOS（ArkTS / ArkUI）、Flutter
- **桌面端**：macOS 原生客户端（Swift 6 / SwiftUI）
- **轻应用与 Web**：微信小程序、管理后台与工程文档站
- **服务端**：模块化后端服务（Kotlin / Spring 生态 + 关系型数据库迁移治理）

### 技术架构摘要（High-Level）

1. **设计与交互单源驱动（Design-to-Code Single Source）**
   - 颜色、间距、圆角、动效与触控规范由单一真值源统一维护，自动派生至各端代码，消除手写魔法值导致的跨端漂移。
   - 通过平台无关的组件清单统一管理公共组件、多风格变体与跨端图标源，兼顾「视觉契约一致」与「各端原生手感」。

2. **客户端清晰分层与 API 韧性边界（Clean Client Architecture）**
   - 按 `Common / Contracts / Domain / Network / Storage / UI / Feature` 严格分层解耦，防止框架与 IO 污染业务逻辑。
   - 在数据边界隔离 Wire DTO 与领域模型并做防御性归一化，统一处理认证态刷新、错误映射与切换账号缓存隔离。

3. **服务端模块化与契约优先（Contract-First Backend）**
   - 后端按业务域划分模块与数据所有权，以 OpenAPI 契约作为全端协作真值。
   - 采用标准化数据库迁移管理与多层安全隔离约束。

4. **人工架构驱动的 AI 工程闭环与自动化门禁（Human + AI Governance）**
   - 通过确定性静态门禁持续校验架构边界、设计令牌同步、组件跨端一致性与接口契约对齐。
   - 将核心状态机与边界规则沉淀为语言无关的共享行为夹具，保证不同技术栈端上的交互行为一致。
   - 结合规则索引、上下文切片与自动化验证闭环，让 AI 辅助多端交付可控、可复现、可验收。

### 当前进展

- [x] 多端基础架构、统一设计令牌与核心公共组件底座
- [x] 核心认证与主壳导航链路（Android / iOS / macOS / HarmonyOS / Flutter / 小程序）
- [x] 自动化契约校验与跨端一致性门禁体系
- [ ] 更多核心业务模块持续打磨与真机体验优化

### 交流与反馈

欢迎通过 GitHub Issues 或邮件交流 **AI 大模型 + 人工架构协同、多端一致性、原生/跨端架构** 等话题。
