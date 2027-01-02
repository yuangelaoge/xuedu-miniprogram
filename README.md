<div align="center">

<p>
  <img src="docs/logo.png" width="128" height="128" alt="学风督察小程序 Logo" />
</p>

<h1>学风督察小程序 · Xuedu MiniProgram</h1>

<p>
  <strong>简体中文</strong> &nbsp;|&nbsp; <a href="README_EN.md">English</a>
</p>

<p>
  <strong>西南大学计算机与信息科学学院 · 学风督察小组内部协作平台</strong>
</p>

<p>
  <img src="https://img.shields.io/badge/WeChat-MiniProgram-07C160?style=flat-square&logo=wechat&logoColor=white" alt="WeChat MiniProgram" />
  <img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/CloudBase-PostgreSQL-0052D9?style=flat-square&logo=postgresql&logoColor=white" alt="CloudBase PostgreSQL" />
  <img src="https://img.shields.io/badge/Version-2.0.0-6366F1?style=flat-square" alt="Version" />
  <img src="https://img.shields.io/badge/Usage-Internal%20Use-F59E0B?style=flat-square" alt="Internal Use" />
</p>

<p>
  <a href="#-核心能力">核心能力</a> •
  <a href="#-角色与权限矩阵">角色权限</a> •
  <a href="#-系统架构">系统架构</a> •
  <a href="#-本地开发与验证">本地开发</a> •
  <a href="#-文档索引">文档索引</a>
</p>

</div>

---

> [!NOTE]
> 本项目为**西南大学计信院学风督察小组内部使用**的微信原生小程序，面向学院日常查课排班、课堂巡查记录、签字照片留存与学期数据统计导出场景。当前最新有记录的微信开发版上传版本为 **`v2.0.0`**（含 302 项常规测试与 63 项 PostgreSQL 集成测试校验）。

---

## ✨ 核心能力

| 模块 | 能力说明 |
| :--- | :--- |
| **📅 智能排班与审批流** | 按学期与周次收集成员无课时段，支持自动匹配生成排班草稿、任务调整草稿及管理员终审确认。 |
| **📝 课堂巡查与留痕** | 督察成员在线提交听课/查课记录与签字照片，照片存至私有云存储，支持按周次、班级与课程溯源。 |
| **🛡️ 服务端可信鉴权** | 权限校验完全在服务端基于可信微信身份执行，不信任客户端透传角色，杜绝越权操作。 |
| **📊 严格口径数据导出** | 内置统计分析与图表生成的完整 Excel 导出；严格区分 `0`（真实零）与 `-1`（缺失值），缺失值不污染出勤率计算。 |
| **🗄️ 事务化云端架构** | 基于 CloudBase 云函数与 PostgreSQL 实体表事务写入，列表默认分页 50 条（上限 100 条），保障多角色并发一致性。 |

---

## 👥 角色与权限矩阵

| 角色 | 排班草稿 / 确认调整 | 成员审核与管理 | 全组记录与签字照片 | 完整 Excel / 名单导出 | 个人无课与任务 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **管理员** | 生成草稿 + 终审确认 | 全部管理权限 | ✅ | 完整 Excel + TXT 名单 | ✅ |
| **组部长** | ❌ | 审核申请 / 移除普通成员 | ✅ | ❌ | ✅ |
| **信息部干事** | 仅生成排班草稿 | ❌（不可见他人无课时段） | ✅ | 仅完整 Excel | ✅ |
| **普通成员** | ❌ | ❌ | 仅本人记录 | ❌ | ✅ |

> [!IMPORTANT]
> 排班与任务调整均采用 **「草稿 → 确认」两段式流程**；当前权限策略下仅**管理员**拥有最终确认权，避免误操作直接覆盖线上排班。

---

## 🏗️ 系统架构

```mermaid
flowchart LR
    A["微信小程序端<br/>WXML / Sass / TypeScript"] --> B["客户端服务层<br/>miniprogram/services/v2/"]
    B --> C["云函数入口<br/>xueduTrial"]
    C --> D["服务端网关与策略层<br/>server/v2/ gateway & policy"]
    D --> E[("CloudBase PostgreSQL<br/>实体表 & 事务")]
    D --> F[("私有对象存储<br/>课堂签字照片")]
```

### 关键数据约定

- **同步机制**：打开页面或下拉刷新时主动同步云端数据，不依赖长连接推送；本地未提交草稿仅保存在当前设备。
- **空值与零值语义**：无课时间与听课记录按「学期 + 周次」维度存储；人数类字段中 `0` 代表实测为零，`-1` 代表未采集/缺失（不参与均值与比例统计）。
- **版本核对**：导出统计 Excel 前后请核对数据版本，避免在并发录入期间导出过期快照。

---

## 🚀 本地开发与验证

### 环境要求

- **Node.js** `>= 18`（项目使用 TypeScript `~5.9.3` 与 `tsx`）
- **微信开发者工具**（用于小程序预览、真机调试与上传）

### 常用命令

```bash
# 安装依赖
npm ci

# 前后端 TypeScript 类型检查
npm run typecheck

# 运行单元测试 & WXML 静态检查
npm test
npm run test:wxml

# 运行 PostgreSQL 数据库集成测试（需配置测试库环境）
npm run test:db
npm run test:db:all

# 构建云函数发布产物（仅构建，不会自动部署或上传）
npm run build:cloud

# 发布前完整性检查
npm run check:release
npm run check:release:verify
```

> [!WARNING]
> 本地测试通过或开发版上传**不等于**真机全链路验收或正式版发布。完整照片链路、多设备并发与数据库备份恢复需按运维文档完成核验。

---

## 📚 文档索引

| 文档 | 说明 |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | 当前开发入口与仓库工程规范 |
| [docs/ARCHITECTURE-OPERATIONS.md](docs/ARCHITECTURE-OPERATIONS.md) | 系统架构设计与日常运维手册 |
| [docs/CLOUD-SETUP.md](docs/CLOUD-SETUP.md) | CloudBase 云环境、数据库与存储配置指南 |
| [docs/CODEX-DEPLOYMENT.md](docs/CODEX-DEPLOYMENT.md) | 云函数部署、迁移与回滚操作流程 |
| [docs/V2-PROTOCOL.md](docs/V2-PROTOCOL.md) | V2 前后端通信协议与错误码规范 |
| [docs/RELEASE-2.0.0.md](docs/RELEASE-2.0.0.md) | `v2.0.0` 开发版上传记录与测试基线 |
| [docs/REVIEW-ACCESS.md](docs/REVIEW-ACCESS.md) | 微信审核体验入口说明（不含任何敏感凭据） |
