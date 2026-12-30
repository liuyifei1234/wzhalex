<p align="center">
  <a href="https://github.com/liuyifei1234">
    <img src="./assets/profile-banner.svg" alt="王宗豪 WZH — 把 Agent 做得可评测、可验证、可复现" width="100%" />
  </a>
</p>

# 你好，我是王宗豪 (WZH) 👋

**AI Agent 工程实践者 · 中文 LLM 应用开发 · 全栈探索者**

> 不只做“看起来跑通”的 Demo，而是把每一步做成 **能检查、能复现、能回滚** 的工程闭环。<br/>
> 让评测看见边界，让门禁真的会红，让结果留下证据。

<p align="center">
  <a href="https://github.com/liuyifei1234"><img src="https://img.shields.io/badge/GitHub-liuyifei1234-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://liuyifei1234.github.io/frontend-showcase-wzh/"><img src="https://img.shields.io/badge/Live%20Showcase-WZH.LAB-0891B2?style=for-the-badge&logo=githubpages&logoColor=white" alt="Live Showcase" /></a>
  <img src="https://img.shields.io/badge/Focus-AI%20Agent%20Engineering-6D28D9?style=for-the-badge" alt="AI Agent Engineering" />
  <img src="https://img.shields.io/badge/Scene-Chinese%20LLM%20Applications-0F766E?style=for-the-badge" alt="Chinese LLM Applications" />
</p>

---

### 👋 关于我

我是 **王宗豪 (WZH)**，一名关注 **AI Agent 工程化** 的 AI 全栈开发者。<br/>
我喜欢把复杂技术拆开、跑通、验证，再重新组合成别人也能复用的东西。我的实践主要围绕一个朴素的问题：

**“它说成功了，怎么证明？”**

于是有了这些方向的探索：

- 🎯 **可评测**：用程序化基准、有状态任务和可复现榜单，看清 Agent 的能力边界。
- 🧹 **可治理**：让中文脏数据在进入模型前被规范化、去重、审计，并且能够回滚。
- 🛡️ **可验证**：对“假绿”说不，用变异测试、只读门禁和证据门禁检查每一次“已完成”。
- 🎨 **可体验**：把工程能力做成能直接打开、能交互、能看懂的 3D 前端展台。

> 🚀 **推荐先逛**：**[WZH.LAB · 三栈前端交互展台](https://liuyifei1234.github.io/frontend-showcase-wzh/)**<br/>
> 在线体验 3D 架构星环、四套可实时切换的设计令牌皮肤，以及三套前端工程的实机界面。

---

### 📊 核心项目速览

| 工程方向 | 代表仓库 | 它解决什么问题 | 关键实践 |
| :--- | :--- | :--- | :--- |
| 🎯 **中文 Agent 评测** | **[zh-agent-bench-wzh](https://github.com/liuyifei1234/zh-agent-bench-wzh)** | 中文场景下，Agent 真的会办公、会检索、会用工具吗？ | A 办公数据 / B 知识检索与拒答 / C 有状态多工具编排；统一榜单、可复现判分 |
| 🧹 **中文数据治理** | **[zhclean-wzh](https://github.com/liuyifei1234/zhclean-wzh)** | 脏数据进入 RAG / Agent 之前，怎样清洗又不改坏？ | 八类业务字段规范化、去重、审计、回滚与 CSV 整表清洗；低置信度原样保留 |
| 🚨 **反假绿审计** | **[xizi-rujin-wzh](https://github.com/liuyifei1234/xizi-rujin-wzh)** | AI 说“测试全过了”，这个“通过”到底可不可信？ | 三问 + 基线检查 + 假断言静态扫描 + 变异测试；可接 Stop 钩子与 GitHub Action |
| 🧱 **交付质量门禁** | **[dsh-eight-step-gate-wzh](https://github.com/liuyifei1234/dsh-eight-step-gate-wzh)** | 如何把“AI 代码能不能上线”变成可执行的红绿判定？ | 六道只读确定性门、四档退出码、反绕过校验与自检；零第三方依赖 |
| 🧠 **Agent 运行时监督** | **[dsh-cvm-main-wzh](https://github.com/liuyifei1234/dsh-cvm-main-wzh)** | 长任务里，Agent 打转、忘约束、没验证就宣称完成怎么办？ | 任务契约 / 打转检测 / 完成前证据 / 单点注入 + 成本软提醒；不改 DSH 内核 |
| 🎨 **三栈前端交互** | **[frontend-showcase-wzh](https://github.com/liuyifei1234/frontend-showcase-wzh)** | 怎样在一个工作区里呈现三套前端架构与统一设计语言？ | Nuxt 4 SSR + React 19 WebGL + Vue 3.5；共享 DTCG 设计令牌与组件库，[在线体验](https://liuyifei1234.github.io/frontend-showcase-wzh/) |
| ⚙️ **Agent 执行内核** | **[bandi-core-wzh](https://github.com/liuyifei1234/bandi-core-wzh)** | 从派单到交付，怎样让 AI 员工的行为有证据、能恢复、可验收？ | `dispatch ⇄ run` 翻译层、交付门禁、两级验收、治理与飞书触达；当前为开发阶段 |
| 📐 **可靠性语义契约** | **[agent-run-semantics-contract-wzh](https://github.com/liuyifei1234/agent-run-semantics-contract-wzh)** | 外部写操作结果未知时，重试怎样避免重复副作用？ | 9 态运行语义、`outcome_unknown` 禁边重入、幂等作用域、预算预留/结算、JCS 哈希审计链 |

> 👉 **推荐 60 秒速览**：打开在线交互作品集 **[WZH.LAB 个人主页](https://liuyifei1234.github.io/)** 或 **[3D 多栈前端交互展台](https://liuyifei1234.github.io/frontend-showcase-wzh/)**，直接体验 3D 架构星环、A/B 实验回放、门禁沙盒与三模型统一评测榜单。

**更多仓库**：[dsh-code-atlas-wzh](https://github.com/liuyifei1234/dsh-code-atlas-wzh) 代码地图 · [dsh-toolbox-wzh](https://github.com/liuyifei1234/dsh-toolbox-wzh) 10 个确定性工具 · [dsh-plugin-marketplace-wzh](https://github.com/liuyifei1234/dsh-plugin-marketplace-wzh) 插件市场 · [stock-tool-wzh](https://github.com/liuyifei1234/stock-tool-wzh) A 股监控 / 选股研究 · [AIGC-workflow-wzh](https://github.com/liuyifei1234/AIGC-workflow-wzh) AI 短视频工作流 POC · [awesome-claude-skills-wzh](https://github.com/liuyifei1234/awesome-claude-skills-wzh) / [awesome-agent-skills-wzh](https://github.com/liuyifei1234/awesome-agent-skills-wzh) 技能索引

---

### 🧭 工程版图

> 下图是按能力分层整理的**关注点地图**，不是部署拓扑；虚线表示主题之间的关联。

```mermaid
flowchart LR
  subgraph L1["🎨 体验层"]
    FE["frontend-showcase-wzh<br/>三栈前端 · 3D 交互展台"]
    STOCK["stock-tool-wzh<br/>A 股监控 / 选股 / 风控研究"]
  end

  subgraph L2["🧪 评测与数据层"]
    BENCH["zh-agent-bench-wzh<br/>中文 Agent 工具调用基准"]
    CLEAN["zhclean-wzh<br/>中文脏数据净化"]
  end

  subgraph L3["🛡️ 质量与运行时层"]
    XIZI["xizi-rujin-wzh<br/>反假绿审计"]
    GATE["dsh-eight-step-gate-wzh<br/>确定性交付门禁"]
    CVM["dsh-cvm-main-wzh<br/>Agent 运行时监督"]
    ATLAS["dsh-code-atlas-wzh<br/>WASM 符号地图"]
  end

  subgraph L4["⚙️ 执行与协议层"]
    BANDI["bandi-core-wzh<br/>AI 员工执行内核"]
    SPEC["agent-run-semantics-contract-wzh<br/>跨语言运行语义契约"]
    TOOLBOX["dsh-toolbox-wzh<br/>10 个确定性工具"]
  end

  CLEAN -.-> BENCH
  XIZI -.-> GATE
  ATLAS -.-> CVM
  CVM -.-> GATE
  TOOLBOX -.-> CVM
  GATE -.-> BANDI
  SPEC -.-> BANDI
  BENCH -.-> FE
```

---

### 🧩 四条工程主线

<table>
  <tr>
    <td width="50%" valign="top">

#### 🎯 01 · 可评测：Agent 评测与中文数据治理
**核心仓**：[`zh-agent-bench-wzh`](https://github.com/liuyifei1234/zh-agent-bench-wzh) · [`zhclean-wzh`](https://github.com/liuyifei1234/zhclean-wzh)

- **评测不是“跑个分”**：A/B/C 三场景将办公计算、知识检索中的“证据不足/不可回答”与有状态写操作分开度量，让 Agent 的能力边界变得可见。
- **数据治理先于模型效果**：八类中文业务字段，以规则为主、置信度分层；没把握就保留原文，宁可漏改，绝不改坏。
- **从样例到闭环**：规范化 → 去重 → 审计 → 应用 / 回滚；单行 JSONL 与整表 CSV 使用同一套口径。

</td>
    <td width="50%" valign="top">

#### 🛡️ 02 · 可验证：反假绿与确定性门禁
**核心仓**：[`xizi-rujin-wzh`](https://github.com/liuyifei1234/xizi-rujin-wzh) · [`dsh-eight-step-gate-wzh`](https://github.com/liuyifei1234/dsh-eight-step-gate-wzh)

- **没红过的绿，都是假绿**：用基线检查、恒真断言扫描和变异测试，检查“测试是否真的抓得住 bug”。
- **让门禁真正能拦**：把上线前检查做成只读、确定性、可复现的红绿判定，并输出清晰退出码。
- **不只会报错**：门禁自带自检与反绕过校验，纯 Node.js，零第三方依赖，便于接入真实工作流。

</td>
  </tr>
  <tr>
    <td width="50%" valign="top">

#### 🧠 03 · 可监督：DSH Agent 运行时与代码地图
**核心仓**：[`dsh-cvm-main-wzh`](https://github.com/liuyifei1234/dsh-cvm-main-wzh) · [`dsh-code-atlas-wzh`](https://github.com/liuyifei1234/dsh-code-atlas-wzh) · [`agent-run-semantics-contract-wzh`](https://github.com/liuyifei1234/agent-run-semantics-contract-wzh)

- **治“跑偏”，不是换模型**：任务契约、打转检测、完成前证据、单点注入与成本提醒，沿 DeepSeek Harness 官方插件接缝工作。
- **先知道该读哪里**：tree-sitter WASM 输出符号索引、仓库地图与每文件一行 `F/R/A/S`；拿不到语法文件时自动正则降级。
- **给可靠性画底线**：把结果未知、幂等、预算和审计写成可检验的跨语言契约，让“重试安全”有据可依。

</td>
    <td width="50%" valign="top">

#### 🎨 04 · 可体验：多栈前端与业务落地
**核心仓**：[`frontend-showcase-wzh`](https://github.com/liuyifei1234/frontend-showcase-wzh) · [`stock-tool-wzh`](https://github.com/liuyifei1234/stock-tool-wzh) · [`AIGC-workflow-wzh`](https://github.com/liuyifei1234/AIGC-workflow-wzh)

- **三栈，一个展台**：Forge（Nuxt 4 SSR）、Pulse（React 19 + WebGL）、Ops Console（Vue 3.5）共享设计令牌、组件库与无障碍约束。
- **业务场景练习**：`stock-tool` 面向 A 股监控、选股与风控研究；`AIGC-workflow` 把 AI 带货/口播沉淀为 SOP、提示词、素材工具与样片工程。
- **把交付做完整**：`bandi-core` 探索 AI 员工从派单、执行、证据、审批到验收的执行内核（开发阶段）。

</td>
  </tr>
</table>

---

### 🎬 三栈前端实机预览

> 点击任意图片，进入 **[WZH.LAB 在线交互展台](https://liuyifei1234.github.io/frontend-showcase-wzh/)**。展台为纯静态前端，演示数据使用确定性 Mock。

| 🔥 Forge · AI Agent 工作台 | 🛰️ Pulse · 3D 实时数据指挥舱 | 💎 Ops Console · 企业运营台 |
| :---: | :---: | :---: |
| [![Forge 3D Agent 工作台](https://liuyifei1234.github.io/frontend-showcase-wzh/assets/agent-workflows.png)](https://liuyifei1234.github.io/frontend-showcase-wzh/) | [![Pulse 3D WebGL 实时拓扑](https://liuyifei1234.github.io/frontend-showcase-wzh/assets/console-live.png)](https://liuyifei1234.github.io/frontend-showcase-wzh/) | [![Ops Console 企业运营中后台](https://liuyifei1234.github.io/frontend-showcase-wzh/assets/admin-dashboard.png)](https://liuyifei1234.github.io/frontend-showcase-wzh/) |

---

### 🛠️ 技术栈矩阵

<p>
  <strong>AI Agent · 评测 · 可靠性</strong><br/>
  <img src="https://img.shields.io/badge/DeepSeek_Harness-Plugins_%26_Runtime-4F46E5?style=flat-square" alt="DeepSeek Harness" />
  <img src="https://img.shields.io/badge/Cordis-Plugin_Architecture-6D28D9?style=flat-square" alt="Cordis" />
  <img src="https://img.shields.io/badge/Agent_Runtime-Contract_%26_Guards-0EA5E9?style=flat-square" alt="Agent Runtime" />
  <img src="https://img.shields.io/badge/Evaluation-Reproducible_Benchmarks-0891B2?style=flat-square" alt="Evaluation" />
  <img src="https://img.shields.io/badge/Quality-Mutation_Testing-E11D48?style=flat-square" alt="Mutation Testing" />
</p>

<p>
  <strong>语言 · 后端 · 数据</strong><br/>
  <img src="https://img.shields.io/badge/Python_3.12%2B-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Java_21%2F25-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
</p>

<p>
  <strong>前端 · 3D · 设计系统</strong><br/>
  <img src="https://img.shields.io/badge/Vue_3.5-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" alt="Vue 3.5" />
  <img src="https://img.shields.io/badge/Nuxt_4-00DC82?style=flat-square&logo=nuxtdotjs&logoColor=white" alt="Nuxt 4" />
  <img src="https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19" />
  <img src="https://img.shields.io/badge/Three.js_%2F_WebGL-000000?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js / WebGL" />
  <img src="https://img.shields.io/badge/DTCG_Design_Tokens-334155?style=flat-square" alt="DTCG Design Tokens" />
  <img src="https://img.shields.io/badge/Reka_UI-111827?style=flat-square" alt="Reka UI" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
</p>

<p>
  <strong>工程化 · 工具链</strong><br/>
  <img src="https://img.shields.io/badge/pnpm-Monorepo-F69220?style=flat-square&logo=pnpm&logoColor=white" alt="pnpm" />
  <img src="https://img.shields.io/badge/GitHub_Actions-CI-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" />
  <img src="https://img.shields.io/badge/pytest-Test_Runner-0A9EDC?style=flat-square&logo=pytest&logoColor=white" alt="pytest" />
  <img src="https://img.shields.io/badge/tree--sitter-WASM-2563EB?style=flat-square" alt="tree-sitter WASM" />
  <img src="https://img.shields.io/badge/CLI-Stdlib_First-334155?style=flat-square" alt="CLI" />
</p>

---

### 🧱 我的工程信条

| ① 可复现 | ② 可证伪 | ③ 可审计 | ④ 可回滚 |
| :--- | :--- | :--- | :--- |
| 同一输入、同一 seed，结论应该能重新跑出来。 | 未经阴性对照验证的“通过”，只是自我安慰。 | 没落到日志、回执或测试输出的结论，不算证据。 | 写操作之前，先想清楚如何验证、撤销与恢复。 |

---

<div align="center">
  <sub>📬 想交流 AI Agent 工程化、DeepSeek Harness 插件或前端交互，欢迎到 <a href="https://github.com/liuyifei1234/wzhalex/issues">主页仓库 Issues</a> 留言。</sub>
  <br/>
  <sub>让每一次“通过”都有证据，让每一个结论都能复现。</sub>
</div>
