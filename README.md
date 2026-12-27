# ZETC19 CLIENT（志成十九电教委员会）

[![License](https://img.shields.io/badge/License-MITNC--1.0-blue.svg)](LICENSE)
[![Status](https://img.shields.io/badge/Status-Skeleton%20%2F%20Planning-lightgrey.svg)](#当前状态)
[![Platform](https://img.shields.io/badge/Platform-Android%20%2F%20iOS%20%2F%20Windows%20%2F%20macOS%20%2F%20Linux-informational.svg)](#目标平台)

> 志成十九电教委员会官方多端 App：账号、资讯、班级部署、远程站与下载中心。

## 当前状态

**仓库骨架 / 规划阶段（尚未开始功能开发）**。

本仓库目前只包含规划文档、许可、贡献指南与工程配置；不包含业务代码、构建产物或第三方二进制。下一步按 [`docs/PLAN.md`](docs/PLAN.md) 的 M0 任务推进（详见各阶段里程碑）。

## 目标平台

Android / iOS / Windows / macOS / Linux

## 技术栈（拟定）

Flutter 3.47 / Dart 3.13（五端；复用 YBH-Blog-App 成熟模块并保留声明；拟定，见 [docs/DECISIONS.md](docs/DECISIONS.md)）

## 功能规划摘要

- **账号**：接入 `zetc19.yibianhui.cn` 现有 `/api/v1/*`（登录/注册/邮箱验证/找回/个人中心/退出），Token 存系统安全存储；SSO45 主站统一身份预留。
- **资讯**：电教委公告/资讯/教程列表与详情、置顶、离线缓存、通知（后端 `news` 模块待建，先以 mock/过渡源开发）。
- **班级部署**：班级列表（19/20 班、`-lite` 渠道、占位班提示）、部署清单与 SHA256 校验、图文教程；**Windows 桌面端**一键直接部署到 `D:\ClassIsland-<班级>`（备份/镜像替换/保留运行时文件/后处理/验证/回滚）；移动端与 macOS/Linux 端提供下载、校验、分享与教程。
- **远程站**：ClassExland remote-station 设备列表/在线状态/历史只读、定向指令（二次确认）、离线告警。
- **下载中心**：ClassExland `.cipx` 版本、ClassIsland、部署包清单与校验。
- **通知/设置**：新公告/新部署包/部署结果通知、深色模式、多语言、更新检查。

## 界面与体验要求

用户明确要求**界面美观**。本项目须遵循总纲 §1.10 与 [`docs/UI-DESIGN.md`](docs/UI-DESIGN.md)：

五端统一品牌视觉（电教委 ⚡ 标识，星海/蓝白配色可延续主站气质）；移动端 Material 3、桌面端适配窗口密度与键盘；资讯阅读排版舒适；部署/远程流程有步骤条、进度、结果与错误反馈；明暗主题。

## 文档索引

- [项目规划 docs/PLAN.md](docs/PLAN.md)
- [界面设计 docs/UI-DESIGN.md](docs/UI-DESIGN.md)
- [决策记录 docs/DECISIONS.md](docs/DECISIONS.md)
- [验收清单 docs/ACCEPTANCE.md](docs/ACCEPTANCE.md)
- [贡献指南 CONTRIBUTING.md](CONTRIBUTING.md) · [更新日志 CHANGELOG.md](CHANGELOG.md) · [安全 SECURITY.md](SECURITY.md)
- [第三方组件与致谢 THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)

## 贡献与致谢

本项目的功能设计参考了以下项目/资料，在此致谢（仅功能与交互参考，未复制其代码，除非另有说明）：

- YBH-Blog-App（同组织） — MITNC-1.0，复用 zetc19 账号模块、通知/更新/主题等成熟代码（保留声明与出处）
- zetc19 官网（projects/ybh-sites/zetc19） — 项目内部，账号 API、SSO45 候选与页面风格来源
- ClassExland 远程站 / 教学喵喵包 — 项目内部（含敏感数据），部署流程、清单与远程站接口来源；敏感资料不入公开仓库

第三方组件、字体与许可证详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

## AI 开发说明

本项目由 YBH（义编会）发起与维护。开发过程使用 AI 编程助手参与（包括 Trae CN / DeepSeek 等，具体以提交记录与 CHANGELOG 为准），用于代码起草、文档整理、测试辅助与审查建议；所有提交均经人工审阅、实机测试与发布前检查。

AI 生成内容不替代第三方版权；参考项目与第三方组件的版权归各自作者所有，详见 [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md)。

## 许可证

本项目以 **MITNC-1.0（MIT + NO CLAUDE）** 开源，详见 [LICENSE](LICENSE)。
SPDX-License-Identifier: `LicenseRef-MITNC-1.0`。
