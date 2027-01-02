<div align="center">

<p>
  <img src="docs/logo.png" width="128" height="128" alt="Xuedu MiniProgram Logo" />
</p>

<h1>Xuedu MiniProgram (学风督察小程序)</h1>

<p>
  <strong>English</strong> &nbsp;|&nbsp; <a href="README_ZH.md">简体中文</a>
</p>

<p>
  <strong>Internal Collaboration Mini Program for the Academic Integrity Supervision Team, College of Computer and Information Science, Southwest University</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/WeChat-MiniProgram-07C160?style=flat-square&logo=wechat&logoColor=white" alt="WeChat MiniProgram" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/CloudBase-PostgreSQL-0052D9?style=flat-square&logo=postgresql&logoColor=white" alt="CloudBase PostgreSQL" />
  <img src="https://img.shields.io/badge/Version-2.0.0-6366F1?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/Usage-Internal%20Use-F59E0B?style=flat-square" alt="Internal Use" />
</p>

<p>
  <a href="#-core-capabilities">Capabilities</a> •
  <a href="#-role--permission-matrix">Roles &amp; RBAC</a> •
  <a href="#-system-architecture">Architecture</a> •
  <a href="#-local-development--testing">Development</a> •
  <a href="#-documentation-index">Docs</a>
</p>

</div>

---

> [!NOTE]
> A native WeChat Mini Program built for **internal use by the Academic Integrity Supervision Team at SWU CCIS**, covering shift scheduling, classroom inspection logging, sign-off photo archiving, and term attendance exports. Latest recorded dev upload: **`v2.0.0`** (verified with 302 unit tests and 63 PostgreSQL integration tests).

---

## ✨ Core Capabilities

| Module | Description |
| :--- | :--- |
| **📅 Smart Scheduling &amp; Approval** | Collects member free slots by term and week, generates schedule/reassignment drafts automatically, and requires final admin approval. |
| **📝 Classroom Inspection &amp; Archiving** | Inspectors submit attendance records and sign-off photos to private cloud storage, traceable by week, class, and course. |
| **🛡️ Server-Side Trusted Auth** | All permission checks run server-side against trusted WeChat identity — client-passed role claims are never trusted. |
| **📊 Strict Metric Exports** | Generates full Excel reports with charts; strictly distinguishes `0` (measured zero) from `-1` (missing value) so missing entries never skew attendance rates. |
| **🗄️ Transactional Cloud Architecture** | CloudBase cloud functions backed by PostgreSQL transactional tables with bounded pagination (default 50, max 100) for concurrent consistency. |

---

## 👥 Role &amp; Permission Matrix

| Role | Schedule Draft / Finalize | Member Approval | All Records &amp; Photos | Full Excel / Name Export | Own Availability &amp; Tasks |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Admin** | Draft + Finalize | Full management | ✅ | Full Excel + TXT list | ✅ |
| **Team Lead** | ❌ | Approve / remove members | ✅ | ❌ | ✅ |
| **Info Officer** | Draft only | ❌ (cannot view others' slots) | ✅ | Full Excel only | ✅ |
| **Member** | ❌ | ❌ | Own records only | ❌ | ✅ |

> [!IMPORTANT]
> Both scheduling and task reassignments follow a two-step **Draft → Confirm** flow; only **Admins** can finalize changes to prevent accidental live overwrites.

---

## 🏗️ System Architecture

```mermaid
flowchart LR
    A["WeChat Mini Program<br/>WXML / Sass / TypeScript"] --> B["Client Service Layer<br/>miniprogram/services/v2/"]
    B --> C["Cloud Function Entry<br/>xueduTrial"]
    C --> D["Server Gateway &amp; Policy<br/>server/v2/ gateway &amp; policy"]
    D --> E[("CloudBase PostgreSQL<br/>Tables &amp; Transactions")]
    D --> F[("Private Object Storage<br/>Sign-Off Photos")]
```

### Key Data Conventions

- **Sync Model**: Syncs actively on page open or pull-to-refresh (no persistent push socket); unsubmitted drafts stay local on the device.
- **Zero vs. Missing Values**: Free slots and records are scoped by `term + week`; in headcount fields, `0` means observed zero while `-1` means uncollected/missing (excluded from averages and rates).
- **Version Check**: Verify the data version before and after exporting Excel reports to avoid stale snapshots during concurrent submissions.

---

## 🚀 Local Development &amp; Testing

### Requirements

- **Node.js** `>= 18` (TypeScript `~5.9.3` &amp; `tsx`)
- **WeChat DevTools** (for preview, device debugging, and uploads)

### Common Commands

```bash
# Install dependencies
npm ci

# Client & server TypeScript typecheck
npm run typecheck

# Run unit tests & WXML static checks
npm test
npm run test:wxml

# Run PostgreSQL integration tests (requires test DB env)
npm run test:db
npm run test:db:all

# Build cloud function bundle (build only, does not deploy)
npm run build:cloud

# Pre-release verification checks
npm run check:release
npm run check:release:verify
```

> [!WARNING]
> Passing local tests or uploading a dev build does **not** replace end-to-end device acceptance or production release sign-off. Verify full photo transport, concurrency, and DB backup/restore per the operations docs.

---

## 📚 Documentation Index

| Document | Description |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | Current development entry points &amp; repository conventions |
| [docs/ARCHITECTURE-OPERATIONS.md](docs/ARCHITECTURE-OPERATIONS.md) | System architecture &amp; daily operations guide |
| [docs/CLOUD-SETUP.md](docs/CLOUD-SETUP.md) | CloudBase environment, database &amp; storage setup |
| [docs/CODEX-DEPLOYMENT.md](docs/CODEX-DEPLOYMENT.md) | Cloud function deployment, migrations &amp; rollback steps |
| [docs/V2-PROTOCOL.md](docs/V2-PROTOCOL.md) | V2 client-server protocol &amp; error code specification |
| [docs/RELEASE-2.0.0.md](docs/RELEASE-2.0.0.md) | `v2.0.0` dev upload log &amp; test baseline |
| [docs/REVIEW-ACCESS.md](docs/REVIEW-ACCESS.md) | WeChat review walkthrough guide (no sensitive credentials) |
