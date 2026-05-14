# AI Context Pack

## Pack Identity

- Upstream: https://github.com/dcostenco/prism-mcp
- Pack type: MCP Security Boundary Pack
- Doramagic canonical: https://doramagic.ai/projects/prism-mcp/
- Relationship: independent pack; not affiliated or endorsed unless explicitly stated.

## Operating Rules

- Evidence first.
- No official endorsement claim.
- Run evals before claiming success.
- Use pitfall and risk files for recovery.

## Host Files

- `../AGENTS.md`
- `../CLAUDE.md`

## Doramagic Source Extract

# prism-mcp-server - Doramagic AI Context Pack

> 定位：安装前体验与判断资产。它帮助宿主 AI 有一个好的开始，但不代表已经安装、执行或验证目标项目。

## 充分原则

- **充分原则，不是压缩原则**：AI Context Pack 应该充分到让宿主 AI 在开工前理解项目价值、能力边界、使用入口、风险和证据来源；它可以分层组织，但不以最短摘要为目标。
- **压缩策略**：只压缩噪声和重复内容，不压缩会影响判断和开工质量的上下文。

## 给宿主 AI 的使用方式

你正在读取 Doramagic 为 prism-mcp-server 编译的 AI Context Pack。请把它当作开工前上下文：帮助用户理解适合谁、能做什么、如何开始、哪些必须安装后验证、风险在哪里。不要声称你已经安装、运行或执行了目标项目。

## Claim 消费规则

- **事实来源**：Repo Evidence + Claim/Evidence Graph；Human Wiki 只提供显著性、术语和叙事结构。
- **事实最低状态**：`supported`
- `supported`：可以作为项目事实使用，但回答中必须引用 claim_id 和证据路径。
- `weak`：只能作为低置信度线索，必须要求用户继续核实。
- `inferred`：只能用于风险提示或待确认问题，不能包装成项目事实。
- `unverified`：不得作为事实使用，应明确说证据不足。
- `contradicted`：必须展示冲突来源，不得替用户强行选择一个版本。

## 它最适合谁

- **AI 研究者或研究型 Agent 构建者**：README 明确围绕研究、实验或论文工作流展开。 证据：`README.md` Claim：`clm_0003` supported 0.86
- **正在使用 Claude/Codex/Cursor/Gemini 等宿主 AI 的开发者**：README 或插件配置提到多个宿主 AI。 证据：`README.md` Claim：`clm_0004` supported 0.86
- **希望把专业流程带进宿主 AI 的用户**：仓库包含 Skill 文档。 证据：`examples/skills/aba-precision-protocol/SKILL.md`, `skills/adversarial-code-review/SKILL.md`, `skills/verification-planner/SKILL.md` Claim：`clm_0005` supported 0.86

## 它能做什么

- **AI Skill / Agent 指令资产库**（可做安装前预览）：项目包含可被宿主 AI 读取的 Skill 或 Agent 指令文件，可用于把专业流程带入 Claude、Codex、Cursor 等宿主。 证据：`examples/skills/aba-precision-protocol/SKILL.md`, `skills/adversarial-code-review/SKILL.md`, `skills/verification-planner/SKILL.md` Claim：`clm_0001` supported 0.86
- **命令行启动或安装流程**（需要安装后验证）：项目文档中存在可执行命令，真实使用需要在本地或宿主环境中运行这些命令。 证据：`README.md` Claim：`clm_0002` supported 0.86

## 怎么开始

- `npm install -g prism-mcp-server` 证据：`README.md` Claim：`clm_0006` supported 0.86
- `npx prism-mcp-server` 证据：`README.md` Claim：`clm_0007` supported 0.86

## 继续前判断卡

- **当前建议**：先做权限沙盒试用
- **为什么**：项目存在安装命令、宿主配置或本地写入线索，不建议直接进入主力环境，应先在隔离环境试装。

### 30 秒判断

- **现在怎么做**：先做权限沙盒试用
- **最小安全下一步**：先跑 Prompt Preview；若仍要安装，只在隔离环境试装
- **先别相信**：工具权限边界不能在安装前相信。
- **继续会触碰**：命令执行、宿主 AI 配置、本地环境或项目文件

### 现在可以相信

- **适合人群线索：AI 研究者或研究型 Agent 构建者**（supported）：有 supported claim 或项目证据支撑，但仍不等于真实安装效果。 证据：`README.md` Claim：`clm_0003` supported 0.86
- **适合人群线索：正在使用 Claude/Codex/Cursor/Gemini 等宿主 AI 的开发者**（supported）：有 supported claim 或项目证据支撑，但仍不等于真实安装效果。 证据：`README.md` Claim：`clm_0004` supported 0.86
- **适合人群线索：希望把专业流程带进宿主 AI 的用户**（supported）：有 supported claim 或项目证据支撑，但仍不等于真实安装效果。 证据：`examples/skills/aba-precision-protocol/SKILL.md`, `skills/adversarial-code-review/SKILL.md`, `skills/verification-planner/SKILL.md` Claim：`clm_0005` supported 0.86
- **能力存在：AI Skill / Agent 指令资产库**（supported）：可以相信项目包含这类能力线索；是否适合你的具体任务仍要试用或安装后验证。 证据：`examples/skills/aba-precision-protocol/SKILL.md`, `skills/adversarial-code-review/SKILL.md`, `skills/verification-planner/SKILL.md` Claim：`clm_0001` supported 0.86
- **能力存在：命令行启动或安装流程**（supported）：可以相信项目包含这类能力线索；是否适合你的具体任务仍要试用或安装后验证。 证据：`README.md` Claim：`clm_0002` supported 0.86
- **存在 Quick Start / 安装命令线索**（supported）：可以相信项目文档出现过启动或安装入口；不要因此直接在主力环境运行。 证据：`README.md` Claim：`clm_0006` supported 0.86

### 现在还不能相信

- **工具权限边界不能在安装前相信。**（unverified）：MCP/tool 类项目通常会触碰文件、网络、浏览器或外部 API，必须真实检查权限和日志。
- **真实输出质量不能在安装前相信。**（unverified）：Prompt Preview 只能展示引导方式，不能证明真实项目中的结果质量。
- **宿主 AI 版本兼容性不能在安装前相信。**（unverified）：Claude、Cursor、Codex、Gemini 等宿主加载规则和版本差异必须在真实环境验证。
- **不会污染现有宿主 AI 行为，不能直接相信。**（inferred）：Skill、plugin、AGENTS/CLAUDE/GEMINI 指令可能改变宿主 AI 的默认行为。 证据：`GEMINI.md`, `examples/skills/aba-precision-protocol/SKILL.md`, `skills/adversarial-code-review/SKILL.md`, `skills/verification-planner/SKILL.md`
- **可安全回滚不能默认相信。**（unverified）：除非项目明确提供卸载和恢复说明，否则必须先在隔离环境验证。
- **真实安装后是否与用户当前宿主 AI 版本兼容？**（unverified）：兼容性只能通过实际宿主环境验证。
- **项目输出质量是否满足用户具体任务？**（unverified）：安装前预览只能展示流程和边界，不能替代真实评测。
- **安装命令是否需要网络、权限或全局写入？**（unverified）：这影响企业环境和个人环境的安装风险。 证据：`README.md`

### 继续会触碰什么

- **命令执行**：包管理器、网络下载、本地插件目录、项目配置或用户主目录。 原因：运行第一条命令就可能产生环境改动；必须先判断是否值得跑。 证据：`README.md`
- **宿主 AI 配置**：Claude/Codex/Cursor/Gemini/OpenCode 等宿主的 plugin、Skill 或规则加载配置。 原因：宿主配置会改变 AI 后续工作方式，可能和用户已有规则冲突。 证据：`GEMINI.md`, `examples/skills/aba-precision-protocol/SKILL.md`, `skills/adversarial-code-review/SKILL.md`, `skills/verification-planner/SKILL.md`
- **本地环境或项目文件**：安装结果、插件缓存、项目配置或本地依赖目录。 原因：安装前无法证明写入范围和回滚方式，需要隔离验证。 证据：`README.md`
- **宿主 AI 上下文**：AI Context Pack、Prompt Preview、Skill 路由、风险规则和项目事实。 原因：导入上下文会影响宿主 AI 后续判断，必须避免把未验证项包装成事实。

### 最小安全下一步

- **先跑 Prompt Preview**：用安装前交互式试用判断工作方式是否匹配，不需要授权或改环境。（适用：任何项目都适用，尤其是输出质量未知时。）
- **只在隔离目录或测试账号试装**：避免安装命令污染主力宿主 AI、真实项目或用户主目录。（适用：存在命令执行、插件配置或本地写入线索时。）
- **先备份宿主 AI 配置**：Skill、plugin、规则文件可能改变 Claude/Cursor/Codex 的默认行为。（适用：存在插件 manifest、Skill 或宿主规则入口时。）
- **安装后只验证一个最小任务**：先验证加载、兼容、输出质量和回滚，再决定是否深用。（适用：准备从试用进入真实工作流时。）

### 退出方式

- **保留安装前状态**：记录原始宿主配置和项目状态，后续才能判断是否可恢复。
- **准备移除宿主 plugin / Skill / 规则入口**：如果试装后行为异常，可以把宿主 AI 恢复到试装前状态。
- **记录安装命令和写入路径**：没有明确卸载说明时，至少要知道哪些目录或配置需要手动清理。
- **如果没有回滚路径，不进入主力环境**：不可回滚是继续前阻断项，不应靠信任或运气继续。

## 哪些只能预览

- 解释项目适合谁和能做什么
- 基于项目文档演示典型对话流程
- 帮助用户判断是否值得安装或继续研究

## 哪些必须安装后验证

- 真实安装 Skill、插件或 CLI
- 执行脚本、修改本地文件或访问外部服务
- 验证真实输出质量、性能和兼容性

## 边界与风险判断卡

- **把安装前预览误认为真实运行**：用户可能高估项目已经完成的配置、权限和兼容性验证。 处理方式：明确区分 prompt_preview_can_do 与 runtime_required。 Claim：`clm_0008` inferred 0.45
- **命令执行会修改本地环境**：安装命令可能写入用户主目录、宿主插件目录或项目配置。 处理方式：先在隔离环境或测试账号中运行。 证据：`README.md` Claim：`clm_0009` supported 0.86
- **待确认**：真实安装后是否与用户当前宿主 AI 版本兼容？。原因：兼容性只能通过实际宿主环境验证。
- **待确认**：项目输出质量是否满足用户具体任务？。原因：安装前预览只能展示流程和边界，不能替代真实评测。
- **待确认**：安装命令是否需要网络、权限或全局写入？。原因：这影响企业环境和个人环境的安装风险。

## 开工前工作上下文

### 加载顺序

- 先读取 how_to_use.host_ai_instruction，建立安装前判断资产的边界。
- 读取 claim_graph_summary，确认事实来自 Claim/Evidence Graph，而不是 Human Wiki 叙事。
- 再读取 intended_users、capabilities 和 quick_start_candidates，判断用户是否匹配。
- 需要执行具体任务时，优先查 role_skill_index，再查 evidence_index。
- 遇到真实安装、文件修改、网络访问、性能或兼容性问题时，转入 risk_card 和 boundaries.runtime_required。

### 任务路由

- **AI Skill / Agent 指令资产库**：先基于 role_skill_index / evidence_index 帮用户挑选可用角色、Skill 或工作流。 边界：可做安装前 Prompt 体验。 证据：`examples/skills/aba-precision-protocol/SKILL.md`, `skills/adversarial-code-review/SKILL.md`, `skills/verification-planner/SKILL.md` Claim：`clm_0001` supported 0.86
- **命令行启动或安装流程**：先说明这是安装后验证能力，再给出安装前检查清单。 边界：必须真实安装或运行后验证。 证据：`README.md` Claim：`clm_0002` supported 0.86

### 上下文规模

- 文件总数：378
- 重要文件覆盖：40/378
- 证据索引条目：79
- 角色 / Skill 条目：3

### 证据不足时的处理

- **missing_evidence**：说明证据不足，要求用户提供目标文件、README 段落或安装后验证记录；不要补全事实。
- **out_of_scope_request**：说明该任务超出当前 AI Context Pack 证据范围，并建议用户先查看 Human Manual 或真实安装后验证。
- **runtime_request**：给出安装前检查清单和命令来源，但不要替用户执行命令或声称已执行。
- **source_conflict**：同时展示冲突来源，标记为待核实，不要强行选择一个版本。

## Prompt Recipes

### 适配判断

- 目标：判断这个项目是否适合用户当前任务。
- 预期输出：适配结论、关键理由、证据引用、安装前可预览内容、必须安装后验证内容、下一步建议。

```text
请基于 prism-mcp-server 的 AI Context Pack，先问我 3 个必要问题，然后判断它是否适合我的任务。回答必须包含：适合谁、能做什么、不能做什么、是否值得安装、证据来自哪里。所有项目事实必须引用 evidence_refs、source_paths 或 claim_id。
```

### 安装前体验

- 目标：让用户在安装前感受核心工作流，同时避免把预览包装成真实能力或营销承诺。
- 预期输出：一段带边界标签的体验剧本、安装后验证清单和谨慎建议；不含真实运行承诺或强营销表述。

```text
请把 prism-mcp-server 当作安装前体验资产，而不是已安装工具或真实运行环境。

请严格输出四段：
1. 先问我 3 个必要问题。
2. 给出一段“体验剧本”：用 [安装前可预览]、[必须安装后验证]、[证据不足] 三种标签展示它可能如何引导工作流。
3. 给出安装后验证清单：列出哪些能力只有真实安装、真实宿主加载、真实项目运行后才能确认。
4. 给出谨慎建议：只能说“值得继续研究/试装”“先补充信息后再判断”或“不建议继续”，不得替项目背书。

硬性边界：
- 不要声称已经安装、运行、执行测试、修改文件或产生真实结果。
- 不要写“自动适配”“确保通过”“完美适配”“强烈建议安装”等承诺性表达。
- 如果描述安装后的工作方式，必须使用“如果安装成功且宿主正确加载 Skill，它可能会……”这种条件句。
- 体验剧本只能写成“示例台词/假设流程”：使用“可能会询问/可能会建议/可能会展示”，不要写“已写入、已生成、已通过、正在运行、正在生成”。
- Prompt Preview 不负责给安装命令；如用户准备试装，只能提示先阅读 Quick Start 和 Risk Card，并在隔离环境验证。
- 所有项目事实必须来自 supported claim、evidence_refs 或 source_paths；inferred/unverified 只能作风险或待确认项。

```

### 角色 / Skill 选择

- 目标：从项目里的角色或 Skill 中挑选最匹配的资产。
- 预期输出：候选角色或 Skill 列表，每项包含适用场景、证据路径、风险边界和是否需要安装后验证。

```text
请读取 role_skill_index，根据我的目标任务推荐 3-5 个最相关的角色或 Skill。每个推荐都要说明适用场景、可能输出、风险边界和 evidence_refs。
```

### 风险预检

- 目标：安装或引入前识别环境、权限、规则冲突和质量风险。
- 预期输出：环境、权限、依赖、许可、宿主冲突、质量风险和未知项的检查清单。

```text
请基于 risk_card、boundaries 和 quick_start_candidates，给我一份安装前风险预检清单。不要替我执行命令，只说明我应该检查什么、为什么检查、失败会有什么影响。
```

### 宿主 AI 开工指令

- 目标：把项目上下文转成一次对话开始前的宿主 AI 指令。
- 预期输出：一段边界明确、证据引用明确、适合复制给宿主 AI 的开工前指令。

```text
请基于 prism-mcp-server 的 AI Context Pack，生成一段我可以粘贴给宿主 AI 的开工前指令。这段指令必须遵守 not_runtime=true，不能声称项目已经安装、运行或产生真实结果。
```


## 角色 / Skill 索引

- 共索引 3 个角色 / Skill / 项目文档条目。

- **aba-precision-protocol**（skill）：FOUNDATIONAL BEHAVIORAL PROTOCOL — ABA-based precision execution rules. Every prompt processed must follow these rules. Mistakes caught late create intermittent reinforcement of wrong patterns. Stop-fix-verify before proceeding. 激活提示：当用户任务与“aba-precision-protocol”描述的流程高度相关时，先用它做安装前体验，再决定是否安装。 证据：`examples/skills/aba-precision-protocol/SKILL.md`
- **adversarial-code-review**（skill）：Generates adversarial review prompts for iterative BFCL pipeline hardening with cumulative fix tracking and repomix workflow 激活提示：当用户任务与“adversarial-code-review”描述的流程高度相关时，先用它做安装前体验，再决定是否安装。 证据：`skills/adversarial-code-review/SKILL.md`
- **Verification Planner**（skill）：Mandates generation of test assertions.json during planning. v7.2.0 enhanced with severity gates warn/gate/abort , dependency chains, and Claw-as-Validator support. 激活提示：当用户任务与“Verification Planner”描述的流程高度相关时，先用它做安装前体验，再决定是否安装。 证据：`skills/verification-planner/SKILL.md`

## 证据索引

- 共索引 79 条证据。

- **Engineering Standards**（documentation）：See synalux-private/GEMINI.md for the full protocol. This file inherits those standards. Additional Prism-specific rules: 证据：`GEMINI.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español docs/i18n/README es.md · 🇫🇷 Français docs/i18n/README fr.md · 🇵🇹 Português docs/i18n/README pt.md · 🇷🇴 Română docs/i18n/README ro.md · 🇺🇦 Українська docs/i18n/README uk.md · 🇷🇺 Русский docs/i18n/README ru.md · 🇩🇪 Deutsch docs/i18n/README de.md · 🇯🇵 日本語 docs/i18n/README ja.md · 🇰🇷 한국어 docs/i18n/README ko.md · 🇨🇳 中文 docs/i18n/README zh.md · 🇸🇦 العربية docs/i18n/README ar.md 证据：`README.md`
- **🧪 Prism Coder — Test Suite**（documentation）：425 tests across 20 test files. All passing. npm test to verify. 证据：`tests/README.md`
- **Dark Factory — Adversarial Evaluation Demo**（documentation）：Dark Factory — Adversarial Evaluation Demo "No Passwords in Logs" 证据：`examples/adversarial-eval-demo/README.md`
- **🔬 Prism Research Agent — LangGraph Portfolio**（documentation）：🔬 Prism Research Agent — LangGraph Portfolio 证据：`examples/langgraph-agent/README.md`
- **Prism Coder — TypeScript LangGraph Agent Example**（documentation）：Prism Coder — TypeScript LangGraph Agent Example 证据：`examples/langgraph-ts/README.md`
- **Multi-Agent Hivemind Example**（documentation）：Run two AI agents Dev + QA on the same project with role-isolated memory and real-time coordination. 证据：`examples/multi-agent-hivemind/README.md`
- **ABA Precision Protocol — Example Skill**（documentation）：ABA Precision Protocol — Example Skill 证据：`examples/skills/aba-precision-protocol/README.md`
- **Prism Coder × Vercel AI SDK**（documentation）：A minimal Next.js + Vercel AI SDK chat app that uses Prism Coder as its memory backend. Each turn loads project memory before the LLM call and saves a one-line ledger entry after. 证据：`examples/vercel-ai-sdk-prism/README.md`
- **Prism Routing Benchmark — 100-Case Eval**（documentation）：Prism Routing Benchmark — 100-Case Eval 证据：`tests/benchmarks/prism-routing-100/README.md`
- **Package**（package_manifest）：{ "name": "prism-mcp-server", "version": "15.2.1", "mcpName": "io.github.dcostenco/prism-coder", "description": "Prism Coder — Cognitive memory + tool-calling intelligence for AI agents. Mind Palace persistent memory BFCL Gold Certified, 100% Tool-Call Accuracy, 54 Agent Skills, Zero-Search HDC/HRR retrieval, HIPAA-hardened local-first storage, SLERP-optimized GRPO alignment plus the prism-coder:7b / 14b open-weights LLM fleet.", "module": "index.ts", "type": "module", "main": "dist/server.js", "bin": { "prism": "dist/cli.js", "prism-coder": "dist/server.js", "prism-mcp-server": "dist/server.js", "prism-import": "dist/utils/universalImporter.js" }, "files": "dist" , "scripts": { "build": "t… 证据：`package.json`
- **Contributing to Prism Coder**（documentation）：Thanks for your interest in contributing to Prism Coder! 🧠 证据：`CONTRIBUTING.md`
- **Package**（package_manifest）：{ "name": "vercel-ai-sdk-prism-example", "version": "0.1.0", "private": true, "description": "Minimal Next.js + Vercel AI SDK example using Prism MCP as the memory backend.", "scripts": { "dev": "next dev", "build": "next build", "start": "next start", "lint": "next lint" }, "dependencies": { "@ai-sdk/openai": "^2.0.0", "@ai-sdk/react": "^2.0.0", "@modelcontextprotocol/sdk": "^1.0.0", "ai": "^5.0.0", "next": "^15.0.0", "react": "^19.0.0", "react-dom": "^19.0.0" }, "devDependencies": { "@types/node": "^22.0.0", "@types/react": "^19.0.0", "@types/react-dom": "^19.0.0", "typescript": "^5.5.0" } } 证据：`examples/vercel-ai-sdk-prism/package.json`
- **ABA Precision Execution Protocol**（skill_instruction）：This is the foundation of agent behavior. Every prompt processed must follow these rules. 证据：`examples/skills/aba-precision-protocol/SKILL.md`
- **Adversarial Code Review Skill**（skill_instruction）：Purpose Systematically harden the Prism BFCL training and evaluation pipeline through iterative adversarial review rounds. Each round uses an external LLM reviewer to find bugs, which are verified against actual code before applying fixes. 证据：`skills/adversarial-code-review/SKILL.md`
- **Verification Planner v7.2.0**（skill_instruction）：You MUST use this skill when generating an implementation plan.md . You are required to create a test assertions.json file in the project root to guide the automated Verification Runner. 证据：`skills/verification-planner/SKILL.md`
- **License**（source_file）：Licensor: Dmitri Costenco Licensed Work: Prism MCP The Licensed Work is c 2024-2026 Dmitri Costenco. Additional Use Grant: You may make production use of the Licensed Work, provided your use does not include offering the Licensed Work to third parties as a hosted or managed service, where the service provides users with access to any substantial set of the features or functionality of the Licensed Work. Change Date: Four years from the date the Licensed Work is published per-version . Change License: Apache License, Version 2.0 证据：`LICENSE`
- **Prism Coder Architecture: The Mind Palace Engine**（documentation）：Prism Coder Architecture: The Mind Palace Engine 证据：`docs/ARCHITECTURE.md`
- **Compaction & Context Loss — How Prism Handles Both**（documentation）：Compaction & Context Loss — How Prism Handles Both 证据：`docs/COMPACTION.md`
- **Gemini / Antigravity — Three-Layer Auto-Load**（documentation）：Gemini / Antigravity — Three-Layer Auto-Load 证据：`docs/SETUP_GEMINI.md`
- **🧠 Web Scholar — Setup & Configuration Guide**（documentation）：🧠 Web Scholar — Setup & Configuration Guide 证据：`docs/WEB_SCHOLAR.md`
- **Prism: Wow Features**（documentation）：A citation-grade catalogue of Prism's algorithms — what each one does, where it lives, and how external systems can reuse it. 证据：`docs/WOW_FEATURES.md`
- **How to Build a Self-Improving Agent with Prism Coder**（documentation）：How to Build a Self-Improving Agent with Prism Coder 证据：`docs/self-improving-agent.md`
- **Verification Operator Contract**（documentation）：Prism explicitly guarantees the structural stability of the JSON outputs emitted by the CLI Verification tools. This document serves as the formal compatibility contract for integrations relying on standard text streams and process exit codes. 证据：`docs/verification-operator-contract.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_ar.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_de.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_es.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_fr.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_ja.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_ko.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_pt.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_ro.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_ru.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_uk.md`
- **🧠 Prism Coder**（documentation）：🌐 Read in your language: 🇬🇧 English · 🇪🇸 Español README es.md · 🇫🇷 Français README fr.md · 🇵🇹 Português README pt.md · 🇷🇴 Română README ro.md · 🇺🇦 Українська README uk.md · 🇷🇺 Русский README ru.md · 🇩🇪 Deutsch README de.md · 🇯🇵 日本語 README ja.md · 🇰🇷 한국어 README ko.md · 🇨🇳 中文 README zh.md · 🇸🇦 العربية README ar.md 证据：`docs/i18n/README_zh.md`
- **Prism v14.0.0 — Prism as Foundation**（documentation）：Prism v14.0.0 — Prism as Foundation 证据：`docs/releases/v14.0.0-prism-as-foundation.md`
- **Prism Coder v15.0.0 — Drift Detection + Evidence-First Protocol**（documentation）：Prism Coder v15.0.0 — Drift Detection + Evidence-First Protocol 证据：`docs/releases/v15.0.0-drift-detection-evidence-first.md`
- **Prism v7.3.2 — Verification Diagnostics v2**（documentation）：Prism v7.3.2 — Verification Diagnostics v2 证据：`docs/releases/v7.3.2-diagnostics-v2.md`
- **RFC-001: Quantized Agentic Memory TurboQuant Integration**（documentation）：RFC-001: Quantized Agentic Memory TurboQuant Integration 证据：`docs/rfcs/001-turboquant-integration.md`
- **Changelog**（documentation）：All notable changes to this project will be documented in this file. 证据：`CHANGELOG.md`
- **Prism IDE — Ethics & Export Control Policy**（documentation）：Prism IDE — Ethics & Export Control Policy 证据：`ETHICS.md`
- **Prism Coder Server — README/CHANGELOG/Roadmap Review v10.0.0**（documentation）：Prism Coder Server — README/CHANGELOG/Roadmap Review v10.0.0 证据：`REVIEW_PROMPT.md`
- **Prism Project Roadmap**（documentation）：Current Phase: Agent Infrastructure Resilience 证据：`ROADMAP.md`
- **Security Policy**（documentation）：Version Supported ------- ------------------ 11.x ✅ Active support 10.x ⚠️ Critical fixes only < 10.0 ❌ End of life 证据：`SECURITY.md`
- **Prism Coder Server Security Audit -- Full Remediation Report**（documentation）：Prism Coder Server Security Audit -- Full Remediation Report 证据：`SECURITY_AUDIT.md`
- **Prism Coder — Skills Catalog 24 Skills + 30 MCP Tools**（documentation）：Prism Coder — Skills Catalog 24 Skills + 30 MCP Tools Skills are synced from ~/.agent/skills/ into Prism's config DB via scripts/sync-skills.sh . Auto-loaded during session load context when the agent's role matches a skill name. Run: bash scripts/sync-skills.sh Last synced: 2026-05-10 证据：`skills/skills-catalog.md`
- **Headless Compilation Verification**（documentation）：Foundational Rule: You must NEVER push code without explicitly verifying compilation and types locally. Headless bash environments often inherit a deeply restricted $PATH e.g., /usr/bin:/bin:/usr/sbin:/sbin that strips standard aliases such as Homebrew /opt/homebrew/bin or NVM/FNM paths. 证据：`.agents/rules/headless-compilation-verification.md`
- **Startup: Load Prism Context**（documentation）：At the START of every conversation, your FIRST action must be this tool call: 证据：`.agents/rules/prism-startup.md`
- **GitHub Anchor Link Rules**（documentation）：GitHub uses the github-slugger package to generate heading anchors. Always derive anchors from the actual heading text using these rules — never guess. 证据：`.agents/workflows/github-anchor-links.md`
- **Prism Coder + LangGraph Integration Plan**（documentation）：Prism Coder + LangGraph Integration Plan 证据：`examples/langgraph-agent/INTEGRATION_PLAN.md`
- **Synalux ABA Behavioral Improvement Assessment**（documentation）：Synalux ABA Behavioral Improvement Assessment 证据：`examples/skills/aba-precision-protocol/ASSESSMENT.md`
- **ABA Precision Protocol — Cognitive Behavior Results: Before vs After**（documentation）：ABA Precision Protocol — Cognitive Behavior Results: Before vs After 证据：`examples/skills/aba-precision-protocol/RESULTS.md`
- **Verification Planner Configuration**（documentation）：Variable Default Description ---------- --------- ------------- PRISM VERIFICATION HARNESS ENABLED false Master switch for v7.2.0 enhanced verification PRISM VERIFICATION LAYERS data,agent,pipeline Comma-separated list of active layers PRISM VERIFICATION DEFAULT SEVERITY warn Global severity floor override 证据：`skills/verification-planner/references/CONFIG.md`
- **Verification Planner Examples**（documentation）：Verification Planner Examples JSON Schema Example 证据：`skills/verification-planner/references/EXAMPLES.md`
- **Eas**（structured_config）：{ "cli": { "version": " = 18.8.1", "appVersionSource": "remote" }, "build": { "development": { "developmentClient": true, "distribution": "internal" }, "preview": { "distribution": "internal" }, "production": { "autoIncrement": true } }, "submit": { "production": {} } } 证据：`eas.json`
- **Glama**（structured_config）：{ "$schema": "https://glama.ai/mcp/schemas/server.json", "maintainers": "dcostenco" } 证据：`glama.json`
- **Railway**（structured_config）：{ "$schema": "https://railway.app/railway.schema.json", "build": { "builder": "DOCKERFILE", "dockerfilePath": "Dockerfile" }, "deploy": { "startCommand": "node smithery-bridge.mjs", "healthcheckPath": "/healthz", "healthcheckTimeout": 30, "restartPolicyType": "ON FAILURE", "restartPolicyMaxRetries": 3 } } 证据：`railway.json`
- **Server**（structured_config）：{ "$schema": "https://static.modelcontextprotocol.io/schemas/2025-12-11/server.schema.json", "name": "io.github.dcostenco/prism-mcp", "description": "Session memory, knowledge search, Brave Search, Gemini AI, and code transforms for AI agents", "repository": { "url": "https://github.com/dcostenco/prism-mcp", "source": "github" }, "version": "2.3.4", "packages": { "registryType": "npm", "identifier": "prism-mcp-server", "version": "2.3.4", "transport": { "type": "stdio" }, "environmentVariables": { "name": "BRAVE API KEY", "description": "Brave Search API key for web search tools", "isRequired": false, "format": "string", "isSecret": true }, { "name": "GEMINI API KEY", "description": "Google… 证据：`server.json`
- **Tsconfig**（structured_config）：{ "compilerOptions": { "target": "ES2022", "module": "NodeNext", "moduleResolution": "NodeNext", "outDir": "./dist", "rootDir": "./src", "strict": true, "esModuleInterop": true, "skipLibCheck": true, "forceConsistentCasingInFileNames": true }, "include": "src/ / " } 证据：`tsconfig.json`
- **Server Card**（structured_config）：{ "serverInfo": { "name": "prism-mcp", "version": "4.0.0" }, "tools": { "name": "brave web search", "description": "Performs a web search using the Brave Search API, ideal for general queries, news, articles, and online content.", "inputSchema": { "type": "object", "properties": { "query": { "type": "string", "description": "Search query max 400 chars, 50 words " }, "count": { "type": "number", "description": "Number of results 1-20, default 10 ", "default": 10 }, "offset": { "type": "number", "description": "Pagination offset max 9, default 0 ", "default": 0 } }, "required": "query" } }, { "name": "brave web search code mode", "description": "Performs a web search then runs custom JavaScri… 证据：`.well-known/mcp/server-card.json`
- 其余 19 条证据见 `AI_CONTEXT_PACK.json` 或 `EVIDENCE_INDEX.json`。

## 宿主 AI 必须遵守的规则

- **把本资产当作开工前上下文，而不是运行环境。**：AI Context Pack 只包含证据化项目理解，不包含目标项目的可执行状态。 证据：`GEMINI.md`, `README.md`, `tests/README.md`
- **回答用户时区分可预览内容与必须安装后才能验证的内容。**：安装前体验的消费者价值来自降低误装和误判，而不是伪装成真实运行。 证据：`GEMINI.md`, `README.md`, `tests/README.md`

## 用户开工前应该回答的问题

- 你准备在哪个宿主 AI 或本地环境中使用它？
- 你只是想先体验工作流，还是准备真实安装？
- 你最在意的是安装成本、输出质量、还是和现有规则的冲突？

## 验收标准

- 所有能力声明都能回指到 evidence_refs 中的文件路径。
- AI_CONTEXT_PACK.md 没有把预览包装成真实运行。
- 用户能在 3 分钟内看懂适合谁、能做什么、如何开始和风险边界。

---

## Doramagic Context Augmentation

下面内容用于强化 Repomix/AI Context Pack 主体。Human Manual 只提供阅读骨架；踩坑日志会被转成宿主 AI 必须遵守的工作约束。

## Human Manual 骨架

使用规则：这里只是项目阅读路线和显著性信号，不是事实权威。具体事实仍必须回到 repo evidence / Claim Graph。

宿主 AI 硬性规则：
- 不得把页标题、章节顺序、摘要或 importance 当作项目事实证据。
- 解释 Human Manual 骨架时，必须明确说它只是阅读路线/显著性信号。
- 能力、安装、兼容性、运行状态和风险判断必须引用 repo evidence、source path 或 Claim Graph。

- **项目概述**：importance `high`
  - source_paths: README.md, package.json, src/server.ts, CHANGELOG.md
- **快速开始**：importance `high`
  - source_paths: src/cli.ts, .env.example, docs/SETUP_GEMINI.md
- **系统架构**：importance `high`
  - source_paths: docs/ARCHITECTURE.md, src/server.ts, src/config.ts, src/lifecycle.ts
- **数据流与处理**：importance `medium`
  - source_paths: docs/COMPACTION.md, src/tools/handlers.ts, src/tools/sessionMemoryDefinitions.ts
- **MCP工具集**：importance `high`
  - source_paths: src/tools/definitions.ts, src/tools/handlers.ts, src/tools/pipelineDefinitions.ts, src/tools/graphHandlers.ts, src/tools/adaptiveDefinitions.ts
- **记忆系统**：importance `high`
  - source_paths: src/memory/spreadingActivation.ts, src/utils/actrActivation.ts, src/utils/hrr.ts, src/utils/cognitiveMemory.ts, src/sync/encryptedSync.ts
- **认知路由**：importance `high`
  - source_paths: src/tools/routerExperience.ts, src/dashboard/graphRouter.ts, src/sdm/policyGateway.ts, src/utils/turboquant.ts
- **LLM适配器**：importance `high`
  - source_paths: src/utils/llm/factory.ts, src/utils/llm/provider.ts, src/utils/llm/adapters/openai.ts, src/utils/llm/adapters/anthropic.ts, src/utils/llm/adapters/gemini.ts

## Repo Inspection Evidence / 源码检查证据

- repo_clone_verified: false
- repo_inspection_verified: false
- repo_commit: `unknown`

宿主 AI 硬性规则：
- 没有 repo_clone_verified=true 时，不得声称已经读过源码。
- 没有 repo_inspection_verified=true 时，不得把 README/docs/package 文件判断写成事实。
- 没有 quick_start_verified=true 时，不得声称 Quick Start 已跑通。

## Doramagic Pitfall Constraints / 踩坑约束

这些规则来自 Doramagic 发现、验证或编译过程中的项目专属坑点。宿主 AI 必须把它们当作工作约束，而不是普通说明文字。

### Constraint 1: 可能修改宿主 AI 配置

- Trigger: 项目面向 Claude/Cursor/Codex/Gemini/OpenCode 等宿主，或安装命令涉及用户配置目录。
- Host AI rule: 列出会写入的配置文件、目录和卸载/回滚步骤。
- Why it matters: 安装可能改变本机 AI 工具行为，用户需要知道写入位置和回滚方法。
- Evidence: capability.host_targets | art_cd10011c19c7493b897f095477d2c55d | https://github.com/dcostenco/prism-mcp#readme | host_targets=mcp_host, claude, cursor
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 2: 能力判断依赖假设

- Trigger: README/documentation is current enough for a first validation pass.
- Host AI rule: 将假设转成下游验证清单。
- Why it matters: 假设不成立时，用户拿不到承诺的能力。
- Evidence: capability.assumptions | art_cd10011c19c7493b897f095477d2c55d | https://github.com/dcostenco/prism-mcp#readme | README/documentation is current enough for a first validation pass.
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 3: 维护活跃度未知

- Trigger: 未记录 last_activity_observed。
- Host AI rule: 补 GitHub 最近 commit、release、issue/PR 响应信号。
- Why it matters: 新项目、停更项目和活跃项目会被混在一起，推荐信任度下降。
- Evidence: evidence.maintainer_signals | art_cd10011c19c7493b897f095477d2c55d | https://github.com/dcostenco/prism-mcp#readme | last_activity_observed missing
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 4: 下游验证发现风险项

- Trigger: no_demo
- Host AI rule: 进入安全/权限治理复核队列。
- Why it matters: 下游已经要求复核，不能在页面中弱化。
- Evidence: downstream_validation.risk_items | art_cd10011c19c7493b897f095477d2c55d | https://github.com/dcostenco/prism-mcp#readme | no_demo; severity=medium
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 5: 存在安全注意事项

- Trigger: No sandbox install has been executed yet; downstream must verify before user use.
- Host AI rule: 转成明确权限清单和安全审查提示。
- Why it matters: 用户安装前需要知道权限边界和敏感操作。
- Evidence: risks.safety_notes | art_cd10011c19c7493b897f095477d2c55d | https://github.com/dcostenco/prism-mcp#readme | No sandbox install has been executed yet; downstream must verify before user use.
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 6: 存在评分风险

- Trigger: no_demo
- Host AI rule: 把风险写入边界卡，并确认是否需要人工复核。
- Why it matters: 风险会影响是否适合普通用户安装。
- Evidence: risks.scoring_risks | art_cd10011c19c7493b897f095477d2c55d | https://github.com/dcostenco/prism-mcp#readme | no_demo; severity=medium
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 7: issue/PR 响应质量未知

- Trigger: issue_or_pr_quality=unknown。
- Host AI rule: 抽样最近 issue/PR，判断是否长期无人处理。
- Why it matters: 用户无法判断遇到问题后是否有人维护。
- Evidence: evidence.maintainer_signals | art_cd10011c19c7493b897f095477d2c55d | https://github.com/dcostenco/prism-mcp#readme | issue_or_pr_quality=unknown
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

### Constraint 8: 发布节奏不明确

- Trigger: release_recency=unknown。
- Host AI rule: 确认最近 release/tag 和 README 安装命令是否一致。
- Why it matters: 安装命令和文档可能落后于代码，用户踩坑概率升高。
- Evidence: evidence.maintainer_signals | art_cd10011c19c7493b897f095477d2c55d | https://github.com/dcostenco/prism-mcp#readme | release_recency=unknown
- Hard boundary: 不要把这个坑点包装成已解决、已验证或可忽略，除非后续验证证据明确证明它已经关闭。

