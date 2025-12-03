# 🔍 AutoGen CodeReviewerCouncil
**Powered by AutoGen + OpenAI GPT-4.1**


🌐 **[View Live Application](https://ai-code-reviewer-council.vercel.app/)**

> **Transform your code review process with AI. Enter any GitHub pull request and get instant, expert-level feedback from a council of AI agents — security, performance, style, and architecture — all synthesized into one actionable verdict.** ⚡

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![Next.js](https://img.shields.io/badge/Next.js-15-black.svg)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB.svg)](https://react.dev/)
[![AutoGen](https://img.shields.io/badge/AutoGen-Multi_Agent-purple.svg)](https://microsoft.github.io/autogen/)
[![OpenAI](https://img.shields.io/badge/OpenAI-GPT_4.1-412991.svg)](https://openai.com/)

---

## ✨ What It Does

CodeReviewerCouncil is an intelligent code review platform that uses a **multi-agent AI council** to deliver comprehensive pull request analysis:

1. **🔒 Security Agent** — Scans for vulnerabilities, secrets, injection risks, and auth issues
2. **⚡ Performance Agent** — Identifies bottlenecks, complexity issues, and optimization opportunities
3. **📝 Style Agent** — Checks code quality, naming conventions, and maintainability
4. **🏛️ Architecture Agent** — Reviews structure, patterns, and SOLID principles
5. **🎯 Consensus Agent** — Synthesizes all findings into a unified verdict

All in a beautiful, single-page interface with live progress updates and no page reloads.

---

## 🎯 Core Features

### 🤖 **AI-Powered Multi-Agent Review**
- **Real OpenAI Integration** — GPT-4.1-mini for intelligent, nuanced analysis
- **Multi-Agent Architecture** — 5 specialized agents, each an expert in their domain
- **Structured Findings** — Severity levels, file locations, and line numbers
- **Consensus Verdict** — Unified decision: Approve, Changes Requested, or Block

### 📊 **Rich Visualizations**
- **Live Progress Indicators** — Watch each agent complete their analysis in real-time
- **Stats Summary Cards** — Quick overview of critical issues, warnings, and suggestions
- **Tabbed Agent Views** — Explore findings from each specialist agent
- **Verdict Badge** — Clear visual indicator of the overall recommendation

### 🎨 **Modern UI/UX**
- **Single-Page Architecture** — Smooth state-driven transitions, no reloads
- **Dark/Light Mode** — Beautiful themes with system preference support
- **Mobile-First Design** — Responsive with 44px+ touch targets
- **Hero Video Background** — Stunning visual entrance

### 📱 **Full Feature Set**

| Feature | Description |
|---------|-------------|
| 🎯 **Consensus Verdict** | Clear approve/changes_requested/block recommendation |
| 📈 **Quick Stats Cards** | Critical, warnings, suggestions at a glance |
| 🔍 **Agent Findings** | Detailed per-agent analysis with severity |
| 📋 **Copy Summary** | One-click clipboard copy |
| 📤 **Share Results** | Native mobile sharing support |
| 📄 **Export Markdown** | Download professional review report |
| 🔐 **GitHub OAuth** | Sign in with GitHub for personalized experience |
| 📜 **Review History** | View and compare past analyses |
| 🔄 **API Status Banner** | Real-time service connectivity status |
| 🎬 **Live Progress** | Animated agents working in real-time |
| 🌓 **Theme Toggle** | Dark/light mode with smooth transitions |
| 📱 **Mobile Bottom Nav** | Thumb-friendly navigation on mobile |

---

## 🏗️ Tech Stack

### **Frontend** ⚛️

| Technology | Purpose |
|------------|---------|
| **Next.js 15** | React 19.2 with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling with custom design system |
| **shadcn/ui** | Beautiful, accessible component library |
| **Lucide Icons** | Modern, consistent icon set |
| **next-themes** | Dark/light mode management |

### **Backend** 🐍

| Technology | Purpose |
|------------|---------|
| **FastAPI** | High-performance Python API |
| **AutoGen Pattern** | Multi-agent AI orchestration |
| **OpenAI GPT-4.1** | Intelligent code analysis |
| **Pydantic v2** | Data validation and serialization |

### **Data & Cache** 💾

| Technology | Purpose |
|------------|---------|
| **Supabase** | PostgreSQL persistence (schema: `codereviewercouncil`) |
| **Upstash Redis** | Job queue & caching (prefix: `codereviewercouncil`) |

### **External APIs** 🔌

| API | Purpose |
|-----|---------|
| **GitHub REST API** | PR metadata, diffs, and OAuth |
| **OpenAI API** | GPT-4.1-mini for agent intelligence |

### **Deployment** 🚀

| Platform | Service |
|----------|---------|
| **Vercel** | Frontend hosting |
| **Railway** | Backend API |

---

## 🔄 How It Works

```
┌─────────────────────────────────────────────────────────────┐
│                    USER INPUT                               │
│          Repository Owner + Repo Name + PR Number           │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                    GITHUB API                               │
│           Fetch PR metadata, files, and diff                │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│               AI COUNCIL WORKFLOW                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Security   │  │ Performance  │  │    Style     │      │
│  │    Agent     │  │    Agent     │  │    Agent     │      │
│  │   (GPT-4.1)  │  │   (GPT-4.1)  │  │   (GPT-4.1)  │      │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘      │
│         │                 │                 │               │
│         └─────────────────┼─────────────────┘               │
│                           │                                 │
│                  ┌────────▼────────┐                        │
│                  │  Architecture   │                        │
│                  │     Agent       │                        │
│                  │    (GPT-4.1)    │                        │
│                  └────────┬────────┘                        │
│                           │                                 │
│                  ┌────────▼────────┐                        │
│                  │   Consensus     │                        │
│                  │     Agent       │                        │
│                  │    (GPT-4.1)    │                        │
│                  └────────┬────────┘                        │
└───────────────────────────┼─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                       OUTPUT                                │
│  • Verdict: approve | changes_requested | block             │
│  • Security Findings (severity, message, file, line)        │
│  • Performance Findings                                     │
│  • Style Findings                                           │
│  • Architecture Findings                                    │
│  • Consensus Summary & Key Highlights                       │
└─────────────────────────────────────────────────────────────┘
```

---

## 📖 User Guide

### Getting Started

1. **Enter Repository Details** — Owner (e.g., `facebook`), Repo (e.g., `react`), PR number
2. **View PR Preview** — See PR title, author, and description before review
3. **Run Council Review** — Watch the AI agents analyze in real-time
4. **Explore Results** — View findings by agent, copy, share, or export

### Understanding Your Results

| Section | What It Shows |
|---------|---------------|
| **Verdict** | Overall recommendation: Approve, Changes Requested, or Block |
| **Stats Cards** | Quick counts: Critical, Warnings, Suggestions, Total |
| **Security Findings** | Vulnerabilities, secrets, auth issues |
| **Performance Findings** | Bottlenecks, complexity, optimization opportunities |
| **Style Findings** | Code quality, naming, documentation |
| **Architecture Findings** | Structure, patterns, SOLID violations |
| **Key Highlights** | Top 3-5 most important findings |

### Pro Tips

- **Try public PRs** — Any public GitHub PR can be reviewed
- **Review large PRs** — See how the council handles complex changes
- **Compare verdicts** — Run the same PR multiple times to see consistency
- **Export for teams** — Use Markdown export for team discussions
- **Sign in with GitHub** — Get personalized experience and history

---

---

## 🎨 Customization

### Theme Options
- ☀️ **Light Mode** — Clean, professional interface
- 🌙 **Dark Mode** — Easy on the eyes with video background
- 🖥️ **System** — Follows OS preference automatically

### Agent Configuration
The AI agents use enhanced prompts for comprehensive analysis. Each agent focuses on:
- **Security:** OWASP Top 10, secrets detection, auth issues
- **Performance:** O(n²) detection, N+1 queries, memory leaks
- **Style:** Metrics (50-line functions, 5 params max), naming conventions
- **Architecture:** SOLID principles, design patterns, coupling

---

## 📊 Performance

| Metric | Value |
|--------|-------|
| Review Time | ~15-30 seconds |
| Frontend Bundle | ~110 kB |
| Mobile Ready | ✅ Yes |
| Dark Mode | ✅ Yes |
| PWA Ready | ✅ Yes |

---

## 🛡️ Security

- ✅ No PR code stored permanently (ephemeral processing)
- ✅ GitHub OAuth with JWT tokens
- ✅ CORS protection for API endpoints
- ✅ Environment variables for all secrets
- ✅ Input sanitization and validation
- ✅ Supabase service role (no exposed schemas)

---

## 👨‍💻 Creator

**Derril Filemon**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue.svg)](https://www.linkedin.com/in/derril-filemon-a31715319)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black.svg)](https://github.com/derril-tech)

This project demonstrates proficiency in:

- 🤖 **AI/ML Integration** — Multi-agent architecture, OpenAI GPT-4.1, prompt engineering
- ⚛️ **Modern React** — Next.js 15, React 19.2, App Router, Server Components
- 🐍 **Python Backend** — FastAPI, async/await, Pydantic v2, clean architecture
- 🎨 **UI/UX Design** — Responsive design, animations, accessibility, design systems
- ☁️ **Cloud Architecture** — Supabase, Upstash Redis, Railway, Vercel
- 🔐 **Security** — OAuth flows, JWT tokens, secure API design
- 📱 **Mobile Development** — Touch-friendly design, responsive layouts

---

## 🙏 Acknowledgments

- **[Microsoft AutoGen](https://microsoft.github.io/autogen/)** — Multi-agent patterns inspiration
- **[OpenAI](https://openai.com/)** — GPT-4.1 API
- **[GitHub](https://github.com/)** — PR API and OAuth
- **[Supabase](https://supabase.com/)** — Database & real-time
- **[Upstash](https://upstash.com/)** — Redis caching
- **[Railway](https://railway.app/)** — Backend deployment
- **[Vercel](https://vercel.com/)** — Frontend hosting
- **[shadcn/ui](https://ui.shadcn.com/)** — Beautiful components

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

<div align="center">



[Live Demo](https://ai-code-reviewer-council.vercel.app/) 

Made with ❤️ and ☕ by [Derril Filemon](https://github.com/derril-tech)

</div>
