<p align="center">
  <img src="work_diary_app/assets/icon/app_icon.png" width="128" alt="极简工作日记 App Icon">
</p>

<h1 align="center">极简工作日记 · WorkDiary</h1>

<p align="center">
  本地优先、多端云同步的任务与工作日记工具<br>
  Windows 桌面端 · 微信小程序 · 自托管服务端
</p>

<p align="center">
  <a href="https://work.jspang.com"><strong>官方网站</strong></a> ·
  <a href="https://work.jspang.com/#download">下载客户端</a> ·
  <a href="#系统架构">系统架构</a> ·
  <a href="#快速开始">快速开始</a> ·
  <a href="#使用指南">使用指南</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Desktop-02569B?style=flat-square&logo=flutter&logoColor=white" alt="Flutter">
  <img src="https://img.shields.io/badge/FastAPI-Server-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI">
  <img src="https://img.shields.io/badge/uni--app-WeChat-3FBF6E?style=flat-square" alt="uni-app">
  <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=flat-square" alt="MIT License">
</p>

<p align="center">
  <img src="work_diary_server/app/static/hero.png" alt="极简工作日记主视觉：日积月累，皆成成果，让工作自己会汇报" width="100%">
</p>

> 日积月累，皆成成果。把零散的任务变成清晰的记录、及时的行动和体面的汇报。

## 项目简介

**极简工作日记（WorkDiary）** 是一款本地优先的任务 / 工作日记工具。桌面端离线可用，登录后与云端实时同步；微信小程序让记录不再受设备限制；服务端支持自托管，数据掌握在自己手里。

- **三种状态**：计划中 → 执行中 → 已完成，自动记录开始与完成时间
- **多端同步**：桌面端与小程序共用一套账号和数据，变更实时推送
- **本地优先**：免注册即可使用，数据先落在本机 Hive 数据库
- **开放可自建**：Flutter 客户端、FastAPI 服务端与 uni-app 小程序全部开源

## 核心功能

| 模块 | 能力 |
| --- | --- |
| **任务流** | 计划中 → 执行中 → 已完成，自动记录开始 / 完成时间，支持回退与重新开始；个人 / 工作分类与三档紧急度 |
| **子任务** | 标题按 `1. xxx` 或 `- xxx` 自动解析为可勾选子任务，卡片内展示完成进度 |
| **循环任务** | 按日 / 周 / 月重复，支持跳过本期、停止循环，并与云端同步规则 |
| **备忘卡片** | Markdown 渲染、搜索、代码块展示，与任务在同一页面切换 |
| **截图即任务** | `Ctrl+Alt+A` 框选屏幕内容，服务端调用通义千问多模态模型提炼结构化任务 |
| **AI 日报 / 周报** | 选择时间范围生成工作总结，支持一键导出 Word（`.docx`） |
| **多端实时同步** | WebSocket 推送 + 全量 LWW 合并；小程序断线自动重连，60 秒轮询兜底 |
| **数据看板** | 完成趋势、活跃热力图、任务构成、循环达成率、专注时段分布 |
| **桌面体验** | 托盘常驻、桌面气泡、开机自启、自动升级、明暗主题跟随系统、`Ctrl+Alt+N` 快速录入 |
| **附件中转** | 桌面端与小程序之间上传、下载、确认附件，跨端接力不中断 |
| **账号体系** | 邮箱验证码注册 / 登录 / 找回密码，密码使用 PBKDF2 加盐哈希存储 |
| **管理后台** | 注册趋势、任务统计与最近注册用户看板，由服务端统一提供 |

## 系统架构

<p align="center">
  <a href="work_diary_server/app/static/architecture.png">
    <img src="work_diary_server/app/static/architecture.png" alt="极简工作日记系统架构图：桌面端与微信小程序通过同步链路连接 FastAPI 服务端，服务端对接 MySQL 与邮箱验证码、截图识别外部服务，官网由服务端静态托管" width="100%">
  </a>
</p>

<p align="center"><sub>桌面端、小程序、服务端与外部依赖的完整数据流向（点击图片查看大图）</sub></p>

桌面端和小程序都只保存一个 API 地址，不直连数据库；所有读写统一经过 FastAPI。任务、备忘与循环规则按 `updated_at` 做 LWW 合并，WebSocket 负责把变更实时推送到其他设备。

| 组成 | 代码路径 | 职责 |
| --- | --- | --- |
| 桌面端 | `work_diary_app/` | Flutter + Hive 本地库；窗口、托盘、桌面气泡、全局热键、提醒与自动升级 |
| 微信小程序 | `work_diary_miniprogram/` | uni-app + Vue 3；任务、备忘、附件与实时同步 |
| 服务端 | `work_diary_server/` | FastAPI：账号、任务、备忘、附件、AI、统计、版本与管理后台 |
| 数据层 | MySQL | 用户、任务、备忘、附件、循环规则、调用额度与版本记录 |
| 外部服务 | 163 SMTP / 通义千问 | 邮箱验证码 / 截图识别与总结 |
| 官网与下载 | `work_diary_server/app/static/` | 官网页面、下载入口、应用图标、界面截图与架构图 |

## 技术栈

| 端 | 主要技术 |
| --- | --- |
| 桌面端 | Flutter 3 · Dart 3 · Hive · window_manager · tray_manager · hotkey_manager |
| 微信小程序 | uni-app · Vue 3 · Vite · markdown-it · mp-html |
| 服务端 | Python · FastAPI · Uvicorn · PyMySQL · PyJWT · 163 SMTP |
| AI 能力 | 通义千问多模态模型（DashScope，OpenAI 兼容接口） |
| 测试 | flutter test · pytest · Node ESM 测试脚本 |

## 项目结构

```text
.
├── work_diary_app/                     # Flutter 桌面客户端（Windows 为主，兼容 Linux / macOS / Web 构建）
├── work_diary_server/                  # FastAPI + MySQL 服务端
│   └── app/static/                     # 官网静态页、图标、截图与架构图
├── work_diary_miniprogram/             # uni-app 微信小程序
├── site_assets/                        # 站点素材（小程序码等）
├── tools/                              # 窗口截图、裁剪与密钥扫描辅助脚本
├── 使用说明.txt
├── 打包流程与注意事项.md
└── 部署上传清单.md
```

> Android 端已退役，不再维护。

## 快速开始

| 目标 | 环境要求 |
| --- | --- |
| 运行桌面端 | Flutter SDK（启用 Windows 桌面支持） |
| 运行服务端 | Python 3 + MySQL；也可使用仓库内 Dockerfile |
| 运行小程序 | Node.js + 微信开发者工具 |

### 1. 启动服务端

```bash
cd work_diary_server
python -m venv .venv
source .venv/bin/activate        # Windows 使用 .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env             # Windows 使用 copy .env.example .env
# 按 .env 注释填写数据库、SMTP、JWT_SECRET 等配置
uvicorn app.main:app --host 0.0.0.0 --port 8010
```

所有密钥、密码与域名均通过 `.env` 配置，仓库不包含真实凭据。首次启动会自动建表；升级服务端后需重启一次，以创建新增表与字段。接口文档可在 `http://<服务器>:8010/docs` 查看。

### 2. 运行桌面端

```bash
cd work_diary_app
flutter pub get
flutter run -d windows
```

客户端默认连接线上服务 `https://work.jspang.com`。如需连接自建服务，在可执行文件同目录放置 `api_url.txt`（一行 API 地址）即可，无需重新编译。

### 3. 运行小程序

```bash
cd work_diary_miniprogram
npm install
npm run dev:mp-weixin
```

随后用微信开发者工具导入 `dist/dev/mp-weixin` 目录；发布前执行 `npm run build:mp-weixin`。

## 使用指南

1. 从[官网](https://work.jspang.com/#download)下载 Windows 绿色版，解压后双击 `work_diary_app.exe` 启动。
2. 首次运行若出现「Windows 已保护你的电脑」，点击「更多信息」→「仍要运行」即可。
3. 免注册即可在本地记录；使用邮箱注册 / 登录后，任务会自动同步到云端，换设备登录同一账号即可继续。
4. 常用快捷键与提醒：

    - `Ctrl+Alt+A`：框选截图，AI 识别为任务
    - `Ctrl+Alt+N`：全局唤起快速录入框
    - 计划开始前 10 分钟、预计完成前 20 分钟自动提醒

5. 同步失败时，可在左下角功能菜单中选择「云端同步」手动重试；数据以最后修改时间较新的版本为准。

## 测试

```bash
# 服务端（需先安装 pytest）
cd work_diary_server && pytest

# 桌面端
cd work_diary_app && flutter test

# 小程序（Node ESM 测试脚本，逐个运行）
cd work_diary_miniprogram
for f in tests/*.mjs; do node "$f"; done
```

## 文档

| 文档 | 内容 |
| --- | --- |
| [使用说明.txt](使用说明.txt) | Windows 版安装、使用与常见问题 |
| [work_diary_server/README.md](work_diary_server/README.md) | 服务端接口、部署方式与安全注意事项 |
| [work_diary_miniprogram/README.md](work_diary_miniprogram/README.md) | 小程序功能清单与开发流程 |
| [打包流程与注意事项.md](打包流程与注意事项.md) | 客户端打包与发布流程 |
| [部署上传清单.md](部署上传清单.md) | 服务端部署与上传检查清单 |
| [升级说明-v1.0.6.md](升级说明-v1.0.6.md) | 近期版本升级说明 |
| [AGENTS.md](AGENTS.md) | 仓库协作与文档约定 |

## 版本与发布

版本号遵循语义化版本（`v1.0.x`）。版本变更见[官网更新日志](https://work.jspang.com)与 Git 提交历史；桌面端支持应用内自动升级。

## 开源协议

[MIT](LICENSE)。你可以自由使用、修改与商用，保留版权声明即可。

## 免责声明

本软件按「现状」开源，作者不对因使用本软件或自建服务造成的数据丢失承担责任。

---

<p align="center">
  <a href="https://work.jspang.com">work.jspang.com</a> · 极简工作日记 WorkDiary
</p>
