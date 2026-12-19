# Hi, I'm Siddhant Khare 👋

📍 **India** | **Senior Software Engineer on [Okta](https://www.okta.com/)'s Emerging Technology team** | 🛠️ **Former [Ona/Gitpod](https://ona.com/) engineer ([acquired by OpenAI](https://siddhantkhare.com/writing/from-internship-to-ona-joining-openai))** | 🔐 **[OpenFGA](https://openfga.dev) Core Maintainer** | 🎤 **International Speaker** | [**siddhantkhare.com**](https://siddhantkhare.com/)

> **I build software for AI agents and the teams that run them.**
>
> I ship developer tools and products, and publish research on inference performance, agent security, and how engineers verify agent work.

## Start here

- **AI engineering** · [Building an Internal Platform for AI Agents](https://siddhantkhare.com/writing/building-an-internal-platform-for-ai-agents)
- **Inference** · [Leave your coding agent for 5 minutes and most of its cache is gone](https://siddhantkhare.com/writing/coding-agent-cache-five-minutes)
- **Agent security** · [Your agent should not inherit your admin token](https://siddhantkhare.com/writing/your-agent-should-not-inherit-your-admin-token)

## 📖 The Agentic Engineering Guide

I wrote a book: [**The Agentic Engineering Guide**](https://agents.siddhantkhare.com) - 10 parts, 33 chapters on the engineering decisions behind AI agent infrastructure. Context engineering, authorization, cost control, evaluation, adoption playbooks.

Free to read online. [PDF & EPUB on Gumroad](https://siddhantkhar5.gumroad.com/l/agentic-engineering-guide). [Source on GitHub](https://github.com/Siddhant-K-code/agentic-engineering-guide).

## Published research

#### [Understanding GPU-Level Bottlenecks in Large Language Model Inference](https://doi.org/10.1007/978-3-032-27448-9_18)

Peer-reviewed conference paper · Springer · ICDEC 2025 proceedings · Published August 2026

My first published research paper, based on [LLMTraceFX](https://github.com/Siddhant-K-code/LLMTraceFX), the open-source GPU inference profiler I built.

I developed the concept and methodology, conducted and validated the study, and wrote the original draft.

**Authors:** Shubhanshu Kushwaha, Mamata Samal, Siddhant Khare.

## Projects and experiments

### Agent Infrastructure & Context Engineering
- 🧬 **[Distill](https://github.com/Siddhant-K-code/distill)** - Deterministic context deduplication for LLMs. Clean context in ~12ms, zero LLM calls.
- 🔍 **[agent-trace](https://github.com/Siddhant-K-code/agent-trace)** - Prior work on capturing and replaying agent tool calls. Coverage depends on the capture adapter. [What traces can miss](https://siddhantkhare.com/writing/a-trace-is-not-evidence-if-you-dont-know-what-it-missed).
- 🧪 **[ContextLab](https://github.com/Siddhant-K-code/ContextLab)** - Open-source LLM context engineering toolkit: analyze, compress, visualize.
- 💾 **[TokenVM](https://github.com/Siddhant-K-code/tokenvm)** - High-performance runtime treating LLM KV cache as virtual memory with page-based eviction.
- 📊 **[KV-Cache Profiler](https://github.com/Siddhant-K-code/kv-cache-profiler)** - Profile LLM GPU memory needs before deployment, not after.
- 🔬 **[LLMTraceFX](https://github.com/Siddhant-K-code/LLMTraceFX)** - GPU-level LLM inference profiler with kernel timing and AI-powered bottleneck detection.
- 🤖 **[Agentflow](https://github.com/Siddhant-K-code/agentflow)** - Kubernetes for AI agents - orchestration runtime, prompt ops, security layer, observability, and cost-aware scheduling.
- 🌐 **[AI Agent Orchestrator](https://github.com/Siddhant-K-code/ai-agent-orchestrator)** - Multi-agent AI system on Cloudflare Workers + Containers.
- 🚨 **[OnCall Agent](https://github.com/Siddhant-K-code/oncall-agent)** - AI-powered on-call triage agent. Pulls alerts, checks deploys, maps dependencies, reads runbooks, and ranks hypotheses by confidence. Built on OpenAI Agents SDK.
- 🔢 **[LLM Parallelism Explorer](https://github.com/Siddhant-K-code/llm-parallelism-explorer-poc)** - Research tool for optimizing parallelism strategies in LLMs (MoE focus).
- 💰 **[CloudArb](https://github.com/Siddhant-K-code/CloudArb)** - GPU arbitrage platform for AI compute optimization.

### Agent Security & Authorization
- 🔐 **[agentic-authz](https://github.com/Siddhant-K-code/agentic-authz)** - Earlier reference implementation for checking MCP tool access with OpenFGA.
- 🔏 **[Agentic Authorization](https://github.com/Siddhant-K-code/agentic-authorization)** - Authorization patterns for autonomous AI agent systems using ReBAC with OpenFGA.
- 🔗 **[A2AS Implementation](https://github.com/Siddhant-K-code/a2as-implementation-poc)** - Proof-of-concept of Agent-to-Agent Security framework.
- 🛡️ **[Sentinel AI](https://github.com/Siddhant-K-code/sentinel-ai)** - Hermetic CLI for security scanning and dead-code detection with LLM-powered triage.
- 🔒 **[actionsec](https://github.com/Siddhant-K-code/actionsec)** - Fast, local-first CLI for GitHub Actions security analysis.

### Developer Tools & MCP Servers
- 🏗️ **[Cloud Architect AI](https://github.com/Siddhant-K-code/cloud-architect-ai)** - AI-powered cloud infrastructure design with architecture diagrams and Terraform code.
- 📝 **[Apple Notes MCP Server](https://github.com/Siddhant-K-code/mcp-apple-notes)** - Interact with Apple Notes via natural language.
- 📸 **[Memory Journal MCP Server](https://github.com/Siddhant-K-code/memory-journal-mcp-server)** - Search and analyze your photo library with AI.
- 🐳 **[Devcontainer MCP Server](https://github.com/Siddhant-K-code/mcp-devcontainer)** - Manage DevContainers using AI prompts.
- 📰 **[Dev.to MCP Server](https://github.com/Siddhant-K-code/mcp-devto-server)** - MCP server for Dev.to.
- 🔧 **[Contextify](https://github.com/Siddhant-K-code/Contextify)** - Lightweight script for LLM context injection from project files.
- 🧹 **[Gitpod Environment Cleanup](https://github.com/Siddhant-K-code/cleanup-gitpod-environments)** - GitHub Action to find & delete stale Gitpod environments.
- 📈 **[Gitpod Runner Analyzer](https://github.com/Siddhant-K-code/gitpod-runner-analyzer)** - Gitpod Flex runner resource analyzer.
- 🐙 **[GitHub Actions Self-Hosted Runner](https://github.com/Siddhant-K-code/gitpod-github-actions-self-hosted-runner)** - Debugging GitHub Actions using Gitpod.
- 🏷️ **[Get GitHub Actions SHA](https://github.com/Siddhant-K-code/get-gha-sha)** - Fetch commit SHA for GitHub Actions tags.
- 🕵️ **[GitHub Venture Scout](https://github.com/Siddhant-K-code/github-venture-scout)** - AI-powered GitHub profile analyzer for identifying investment-worthy projects.
- 🇮🇳 **[Sponsorable GitHub Users in India](https://github.com/Siddhant-K-code/sponsorable-github-users-in-india)** - Top 1,000 sponsorable GitHub developers in India, auto-updated daily.
- ⚡ **[Scalable LS](https://github.com/Siddhant-K-code/scalable-ls)** - List directories with millions of files (Rust).
- 🖼️ **[Image Credential Masker](https://github.com/Siddhant-K-code/image-credential-masker)** - Identifying & obscuring personal/sensitive information in images.
- 💳 **[Stripe Overdue Invoice Cleaner](https://github.com/Siddhant-K-code/stripe-overdue-invoice-cleaner)** - Automatically void overdue Stripe invoices.
- 🌱 **[Greenhouse Data Exporter](https://github.com/Siddhant-K-code/greenhouse-data-exporter)** - Export candidate data from Greenhouse.io to CSV.
- 📜 **[Patent Summarizer](https://github.com/Siddhant-K-code/patent-summarizer)** - Patent summarization using OpenAI.

### Applications
- 🍔 **[Swiggy Party Agent](https://github.com/Siddhant-K-code/swiggy-party-agent)** - AI agent that orders food for your entire team.
- 👁️ **[Gemma Vision](https://github.com/Siddhant-K-code/gemma-vision)** - Local image intelligence CLI powered by gemma4:12b via Ollama.
- 🎬 **[Lipsync Check](https://github.com/Siddhant-K-code/lipsync-check)** - Detects audio-visual desync in video files using Gemma 4 via Ollama.
- 🎵 **[Song Vector Explorer](https://github.com/Siddhant-K-code/song-vector-explorer)** - Explore song lyrics as interactive 3D vector spaces.
- 🗺️ **[SageMap](https://github.com/Siddhant-K-code/SageMap)** - Interactive tool to map and evolve personal beliefs.
- 🏥 **[Radiology Copilot](https://github.com/Siddhant-K-code/radiology-copilot)** - Gemini-powered multimodal radiology assistant.
- 🏛️ **[ArchiFusion](https://github.com/Siddhant-K-code/ArchiFusion)** - Transforms architectural ideas into 3D building models.
- 💊 **[MediSearchAI](https://github.com/Siddhant-K-code/MediSearchAI)** - A smarter way to search for medicines.
- 📄 **[MedBrief](https://github.com/Siddhant-K-code/MedBrief)** - Automated PubMed research paper summarization into narrated videos.
- 📚 **[LangChain x OpenAI: Bring Your Own Data](https://github.com/Siddhant-K-code/OpenAI-bring-your-own-data)** - Train with custom markdown data using LangChain.
- 🖥️ **[GPT-CLI](https://github.com/Siddhant-K-code/GPT-CLI)** - GPT in your terminal.

### Maintainer Roles
- 🔑 **[OpenFGA](https://github.com/openfga)** - Core Maintainer of Google Zanzibar-style fine-grained authorization system (CNCF Incubating). First independent maintainer.
- 🔍 **[GitHub1s](https://github.com/conwnet/github1s)** - Maintainer of one-second code reading for GitHub repositories.

### Legacy / Earlier Work
- 📍 **[Geo-Location Attendance System](https://github.com/Siddhant-K-code/Geo-Location-Attendance-System)** - Geo-based attendance system for college students (Dart/Flutter).
- 🐬 **[MySQL Replica Server](https://github.com/Siddhant-K-code/mysql-replica-server)** - MySQL master-slave replication setup in Docker.
- 💬 **[React Chat Application](https://github.com/Siddhant-K-code/React-Chat-Application)** - Real-time online chat application with rooms.
- 📉 **[GitHub User Analytics](https://github.com/Siddhant-K-code/Github-user-analytics)** - GitHub user analysis with charts using React, Auth0, and FusionCharts.
- 💹 **[Visualize Stock Market](https://github.com/Siddhant-K-code/Visualize-Stock-Market)** - Stock market data visualization.
- 🧫 **[Logistic Regression - Breast Cancer](https://github.com/Siddhant-K-code/Logistic_Regression_with_Breast_Cancer_Data)** - ML classification on breast cancer data.
- 🛒 **[Amazon CLI](https://github.com/Siddhant-K-code/Amazon_CLI)** - Amazon product search from the terminal using scraping.
- 📋 **[Sheets to CSV Converter](https://github.com/Siddhant-K-code/sheets-to-csv-converter)** - xlsx to CSV CLI converter (Go).
- 🗄️ **[S3 Backup Tool](https://github.com/Siddhant-K-code/poc-gocron)** - Scheduled backups with cron syntax (Go).
- ⚙️ **[Slice vs Iterator Benchmarking](https://github.com/Siddhant-K-code/slice-vs-iterator-benchmarking)** - Slices vs Iterators benchmarking in Go v1.23.
- 📦 **[JSON to Table](https://github.com/Siddhant-K-code/JSON-to-Table)** - JSON data to HTML table converter.
- 🔄 **[CRUD TypeScript](https://github.com/Siddhant-K-code/CRUD-TypeScript)** - CRUD REST API using TypeScript, PostgreSQL, and TypeORM.
- 💱 **[Currency Converter](https://github.com/Siddhant-K-code/currency-convert-example)** - Currency converter CLI with MetaCall.
- 🎯 **[S3 Vectors Benchmark](https://github.com/Siddhant-K-code/s3-vectors-benchmark)** - AWS S3 Vectors performance benchmarking at scale.
- 🖌️ **[Satori Image Generator](https://github.com/Siddhant-K-code/satori-example)** - Generate images from HTML/CSS using Satori.
- 📐 **[GitHub Contribution Tracker](https://github.com/Siddhant-K-code/github-contribution-tracker)** - CLI to fetch and format GitHub contributions to any org.
- 🔀 **[Sorting Algorithms Visualizer](https://github.com/Siddhant-K-code/Sorting-Algorithms-Visualizer)** - Visual sorting algorithm comparisons.
- 🔌 **[Logic Gates Simulator](https://github.com/Siddhant-K-code/Logic-Gates-Simulator)** - Interactive logic gates simulator.
- 🧭 **[Pathfinding Algorithms Visualizer](https://github.com/Siddhant-K-code/Pathfinding-Algorithms-Visualizer)** - Pathfinding algorithm visualization.
- 🎨 **[Mandala Maker](https://github.com/Siddhant-K-code/Mandala-Maker)** - Online mandala drawing tool.
- 🧩 **[JavaScript Sudoku Puzzle](https://github.com/Siddhant-K-code/JavaScript-Sudoku-Puzzle-Generator)** - Sudoku puzzle generator & solver.
- ♟️ **[Chess](https://github.com/Siddhant-K-code/Chess)** - Chess in HTML/CSS/JS.
- 🌍 **[Coronavirus Probability Checker](https://github.com/Siddhant-K-code/Coronavirus-Probability-Checker)** - COVID-19 probability checker based on symptom data.
- 🩻 **[COVID-19 Rapid Tester](https://github.com/Siddhant-K-code/COVID-19-RAPID-TESTER)** - COVID-19 detector using chest X-ray analysis.
- 🔔 **[COVID-19 Outbreak Notification](https://github.com/Siddhant-K-code/Coronavirus-Outbreak-Notification-Alert)** - Live notification alerts from official sources.
- 🚀 **[404 Error Page - Astronaut](https://github.com/Siddhant-K-code/404-Error-Page---Astronaut)** - Animated 404 error page.

## What I'm Doing

- **Open Source** - Maintaining OpenFGA, GitHub1s, and shipping agent infrastructure tools.
- **Writing** · [The Agentic Engineering Guide](https://agents.siddhantkhare.com) and field reports on AI engineering, inference, and agent security. [Writing archive](https://siddhantkhare.com/writing)
- **Speaking** - KubeCon India 2025: *Beyond Productivity: Scaling Cloud Dev Environments for Faster Feedback & Sustainable Engineering*. Available for conferences on AI agent security and authorization.
- **Mentoring** - [Book a session on MentorCruise](https://mentorcruise.com/mentor/siddhantkhare/).

## Latest Blog Posts

<!--START_SECTION:feed-->
* [Learnings from self-hosting Muse Glimmer: it kept pace with Sonnet](https://siddhantkhare.com/writing/self-hosting-muse-glimmer)
* [Anthropic's quality target misses 98% of bad agent merges](https://siddhantkhare.com/writing/anthropic-quality-target-misses-bad-agent-merges)
* [What happens after an agent pull request merges](https://siddhantkhare.com/writing/what-happens-after-an-agent-pull-request-merges)
* [What your next coding agent can learn from the last run](https://siddhantkhare.com/writing/what-your-next-coding-agent-can-learn-from-the-last-run)
* [Nine strange things Qwen4 did on one rented GPU](https://siddhantkhare.com/writing/nine-strange-things-qwen4-did)
* [Amazon Ergo found the answer key on PyPI](https://siddhantkhare.com/writing/amazon-ergo-found-the-answer-key-on-pypi)
* [Amazon's trillion-parameter model Ergo has a maths expert](https://siddhantkhare.com/writing/amazon-ergo-has-a-maths-expert)
* [What to check before you merge an agent pull request](https://siddhantkhare.com/writing/what-to-check-before-you-merge-an-agent-pull-request)
* [What agent pull requests carry for their reviewer](https://siddhantkhare.com/writing/what-agent-pull-requests-carry-for-reviewers)
* [A skill that never loads is not a broken skill](https://siddhantkhare.com/writing/a-skill-that-never-loads-is-not-broken)
<!--END_SECTION:feed-->

## Connect

[![Twitter](https://img.shields.io/badge/-@Siddhant__K__code-1DA1F2?style=flat-square&logo=x&logoColor=white)](https://twitter.com/Siddhant_K_code)
[![LinkedIn](https://img.shields.io/badge/-siddhantkhare24-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://linkedin.com/in/siddhantkhare24)
[![YouTube](https://img.shields.io/badge/-@siddhantkhare1659-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://youtube.com/@siddhantkhare1659)
[![Dev.to](https://img.shields.io/badge/-siddhantkcode-0A0A0A?style=flat-square&logo=devdotto&logoColor=white)](https://dev.to/siddhantkcode)
[![Website](https://img.shields.io/badge/-siddhantkhare.com-000000?style=flat-square&logo=safari&logoColor=white)](https://siddhantkhare.com/)
[![GitHub Sponsors](https://img.shields.io/badge/-Sponsor-EA4AAA?style=flat-square&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Siddhant-K-code)
[![Buy Me a Coffee](https://img.shields.io/badge/-Buy%20me%20a%20coffee-FFDD00?style=flat-square&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/siddhantkhare)

---

### Recognition

- **[OpenFGA](https://openfga.dev) Core Maintainer** - First independent maintainer of a CNCF Incubating authorization project
- **KubeCon India 2025 Speaker** - *Beyond Productivity: Scaling Cloud Dev Environments*
- **Former GitHub Intern**
- **Maintainer** - [OpenFGA](https://github.com/openfga), [GitHub1s](https://github.com/conwnet/github1s), [Greenstand](https://github.com/Greenstand), [Indian Open Source Foundation](https://github.com/IndianOpenSourceFoundation)
- **[The Agentic Engineering Guide](https://agents.siddhantkhare.com)** - 33-chapter open source book on AI agent infrastructure ([read online](https://agents.siddhantkhare.com) / [PDF & EPUB](https://siddhantkhar5.gumroad.com/l/agentic-engineering-guide))
- **Interviewed by [New York Times](https://www.nytimes.com/)** (Cade Metz) and **[NPR Here & Now](https://www.wbur.org/hereandnow)** on AI fatigue
- **[Business Insider](https://www.businessinsider.com/ai-fatigue-burnout-software-engineer-essay-siddhant-khare-2026-2)** - Featured essay + [video segment](https://www.businessinsider.com/engineers-are-getting-ai-fatigue-and-you-could-be-next-2026-2)
- **[Futurism](https://futurism.com/artificial-intelligence/ai-burnout-machine)** - *"AI Is a Burnout Machine"*
- **[Techmeme](http://www.techmeme.com/260208/p15)** - Front page feature
- **[Hacker News](https://news.ycombinator.com/item?id=46934404)** - #1, 450+ points, 310+ comments
- **[The Chosun Ilbo](https://www.chosun.com/english/industry-en/2026/02/12/YJMVMG56ORHVJDHMKDQM2QMFCE/)** (South Korea's largest newspaper) - *"AI Fatigue Grows Despite Productivity Gains"*
- **[NDTV Profit](https://www.ndtvprofit.com/technology/ai-backfire-stress-induced-burnout-could-be-tanking-your-work-quality-study-finds-10981522)** - Video segment on AI burnout
- **[Computing UK](https://www.computing.co.uk/feature/2026/when-artificial-intelligence-makes-you-tired)** - Quoted extensively on AI fatigue
- Syndicated across **Yahoo**, **AOL**, **Business Insider Nordic/Africa/Italy**, **NewsBreak**, **daily.dev**, **Lobsters**, and others
- Discussed on **[Precursor Ventures](https://www.linkedin.com/posts/mia-farnham-a3295b68_julia-maltby-wrote-a-great-piece-on-tips-activity-7427803709406920704-uRpi)** podcast by Charles Hudson and Mia Farnham

### Videos

- **[Beyond Productivity: Scaling Cloud Dev Environments](https://youtu.be/sFVQVBVOOV0)** - KubeCon India 2025
- **[AI Agents Are a Security Nightmare (Here's the Fix)](https://youtube.com/watch?v=m1_l13bC2O8)** - Agent authorization deep dive
- **[Building a Medical AI Agent with Gemini 3 Pro](https://youtube.com/watch?v=S6xULjtEZMM)** - End-to-end agent build

### Research Focus

Building at the intersection of LLM efficiency and agent security:
1. **Context Efficiency & Reliability** - Deterministic algorithms for context deduplication and optimization ([Distill](https://github.com/Siddhant-K-code/distill), [ContextLab](https://github.com/Siddhant-K-code/contextlab), [TokenVM](https://github.com/Siddhant-K-code/tokenvm))
2. **Agent Authorization & Audit Trails** - Google Zanzibar-style authorization for agent-tool interactions ([agentic-authz](https://github.com/Siddhant-K-code/agentic-authz), [OpenFGA](https://github.com/openfga))
3. **Adversarial Robustness & Observability** - Detecting and mitigating attacks on agent tool-use pipelines ([Sentinel AI](https://github.com/Siddhant-K-code/sentinel-ai), [agent-trace](https://github.com/Siddhant-K-code/agent-trace), [LLMTraceFX](https://github.com/Siddhant-K-code/LLMTraceFX))
