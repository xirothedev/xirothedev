<div align="center">

# Lê Thành Trung

**AI Driven Software Engineer — NestJS · Next.js · LLM integration in production**

[![Portfolio](https://img.shields.io/badge/Portfolio-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white)](https://xirothedev.site)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/xirothedev/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:lethanhtrung.trungle@gmail.com)

🌍 Open to **remote software engineering roles worldwide**

</div>

---

Building production systems since 2022: **700+ PRs merged across three live platforms**, LLM features shipped to real users (OCR vision pipelines, AI assistants, intelligent matching), and CI/CD where Docker builds went from ~10 minutes to ~30 seconds.

---

## 💼 Production work (private repos)

| Platform | What I built | Impact |
|---|---|---|
| **TaxEasy** — tax management SaaS | Vercel AI SDK v7 LLM gateway + OCR vision pipeline for receipt/invoice extraction (zod-validated output); email ingest flow (Cloudflare Email Routing → Worker → BullMQ → PostgreSQL/S3); anomaly detection with 8 detectors and auto-close lifecycle; full Grafana/Loki/Tempo/Prometheus observability stack | 400+ PRs |
| **Ecopick** — marketplace + tournaments | Three AI features: support assistant, product matcher, AI refund-gate; state-machine trading engine with CAS concurrency guards; scoped-role tournament system; loyalty ledger | 300+ PRs |
| **XaDaoXa** — government e-services | Zalo MiniApp (ZaUI/ZMP SDK) for citizen services + Next.js 16 CMS for commune officials; JWT access/refresh auth across separate clusters | Live for citizens |

---

## 🚀 Featured projects

<table>
<tr>
  <td width="50%" valign="top">
    <h3 align="center">🧩 Agent Skills</h3>
    <p align="center">
      <a href="https://github.com/xirothedev/agent-skills"><img src="https://img.shields.io/badge/View_Repository-181717?style=flat-square&logo=github" /></a>
      <img src="https://img.shields.io/badge/⭐_12-yellow?style=flat-square" />
      <img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" />
    </p>
    <ul>
      <li>Skills for AI coding agents (AgentSkills format)</li>
      <li>26 rules across 13 categories: security, performance, architecture</li>
      <li>Works with Claude, Cursor, Gemini, Codex</li>
    </ul>
  </td>
  <td width="50%" valign="top">
    <h3 align="center">📚 Vika</h3>
    <p align="center">
      <a href="https://vika.com.vn"><img src="https://img.shields.io/badge/Preview_Site-4285F4?style=flat-square&logo=googlechrome&logoColor=white" /></a>
      <img src="https://img.shields.io/badge/Next.js_16-000000?style=flat-square&logo=nextdotjs" />
      <img src="https://img.shields.io/badge/NestJS_11-E0234E?style=flat-square&logo=nestjs&logoColor=white" />
    </p>
    <ul>
      <li>Document intelligence platform (Bun + Turborepo)</li>
      <li>Namespace-scoped ingest jobs with lifecycle controls</li>
      <li>TOC detection, document tree indexing, grounded LLM retrieval</li>
    </ul>
  </td>
</tr>
<tr>
  <td width="50%" valign="top">
    <h3 align="center">📦 Orderly</h3>
    <p align="center">
      <a href="https://orderly.social/"><img src="https://img.shields.io/badge/Live_Demo-4285F4?style=flat-square&logo=googlechrome&logoColor=white" /></a>
    </p>
    <ul>
      <li>Order management system with workflow automation</li>
      <li>Next.js 16 + NestJS 11, Turborepo monorepo</li>
      <li>JWT auth with Zod validation, PostgreSQL + Prisma</li>
    </ul>
  </td>
  <td width="50%" valign="top">
    <h3 align="center">🛒 WebDev Studios</h3>
    <p align="center">
      <a href="https://github.com/xirothedev/webdevstudios"><img src="https://img.shields.io/badge/View_Repository-181717?style=flat-square&logo=github" /></a>
      <img src="https://img.shields.io/badge/CQRS-E0234E?style=flat-square&logo=nestjs&logoColor=white" />
    </p>
    <ul>
      <li>E-commerce platform, open-source reference implementation</li>
      <li>Google + GitHub OAuth, TOTP 2FA, PayOS payments</li>
      <li>Cloudflare R2 storage, Redis caching, rate limiting, CSRF/Helmet</li>
    </ul>
  </td>
</tr>
</table>

**More open source:** [opencode-office-plugin](https://github.com/xirothedev/opencode-office-plugin) · [claude-workflow-plugin](https://github.com/xirothedev/claude-workflow-plugin) · [skills](https://github.com/xirothedev/skills)

---

## 🤝 Open-source contributions

**Merged**

- **CodexBar** — Added per-grant Kiro bonus-credit balances and expiry dates, with a regression test for named CLI grants. Shipped in [v0.86.0](https://github.com/steipete/CodexBar/releases/tag/v0.86.0). [PR #5237](https://github.com/steipete/CodexBar/pull/5237)
- **discord.ts** — Fixed dependency resolution across imported modules and added startup and shutdown lifecycle hooks with regression tests. [PR #79](https://github.com/discord-ts-dev/discord.ts/pull/79)
- **OpenOffice** — Added session compaction that prunes older tool outputs and summarizes overflow while preserving recent turns. [PR #46](https://github.com/The-Resonance-Team/openoffice/pull/46)

**In review**

- **OpenCode** — Proposed recoverable forwarding for experimental machine links and opt-in public relays. [PR #67111](https://github.com/anomalyco/opencode/pull/67111)
- **Vercel Emulate** — Co-authored a change to sign Resend webhooks with Svix and emulate the Webhooks API. [PR #396](https://github.com/vercel-labs/emulate/pull/396)

---

## 🛠️ Stack

**Backend**
![TypeScript](https://img.shields.io/badge/typescript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/node.js-6DA55F?style=for-the-badge&logo=node.js&logoColor=white)
![NestJS](https://img.shields.io/badge/nestjs-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/postgresql-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Frontend**
![React](https://img.shields.io/badge/react-20232a?style=for-the-badge&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)

**AI**
![Vercel AI SDK](https://img.shields.io/badge/Vercel_AI_SDK-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logoColor=white)

**DevOps**
![Docker](https://img.shields.io/badge/docker-0db7ed?style=for-the-badge&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/github_actions-2671E5?style=for-the-badge&logo=githubactions&logoColor=white)
![Turborepo](https://img.shields.io/badge/turborepo-EF4444?style=for-the-badge&logo=turborepo&logoColor=white)

---

## 💬 What people say

<table>
<tr>
  <td width="20%" align="center">
    <img src="assets/testimonials/codertayto.png" alt="Lê Xuân Hiệp" width="80" style="border-radius: 50%;" /><br/>
    <strong>Lê Xuân Hiệp</strong><br/>
    <sub>CEO, Techbyte Technology</sub>
  </td>
  <td width="80%">
    <em>"…this is already really good. Keep it up. You're doing much better than average. …There's nothing to criticize."</em>
  </td>
</tr>
</table>

---

## 📊 GitHub stats

<div align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=xirothedev&theme=tokyonight" alt="GitHub Profile Details" />
</div>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/xirothedev/xirothedev/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/xirothedev/xirothedev/output/github-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/xirothedev/xirothedev/output/github-snake.svg" />
  </picture>
</div>
