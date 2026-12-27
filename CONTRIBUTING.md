# 贡献指南

## 仓库与基线

- 仓库：`yiwubianjihui/zetc19-client`
- 当前阶段：仓库骨架 / 规划阶段（尚未开始功能开发）
- 目标平台：Android / iOS / Windows / macOS / Linux
- 技术栈（拟定）：Flutter 3.47 / Dart 3.13（五端；复用 YBH-Blog-App 成熟模块并保留声明）
- 许可：MITNC-1.0（MIT + NO CLAUDE，禁止 Anthropic 及其关联方与 Claude 系列产品使用）；详见 [LICENSE](LICENSE)。

## 文档索引

- 规划：[docs/PLAN.md](docs/PLAN.md) · 界面：[docs/UI-DESIGN.md](docs/UI-DESIGN.md) · 决策：[docs/DECISIONS.md](docs/DECISIONS.md) · 验收：[docs/ACCEPTANCE.md](docs/ACCEPTANCE.md)
- 致谢与许可：[THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) · 安全：[SECURITY.md](SECURITY.md) · 更新日志：[CHANGELOG.md](CHANGELOG.md)

## 分支与提交

- `main` 为受保护分支；开发从 `main` 拉分支：`feat/<简述>`、`fix/<简述>`、`docs/<简述>`。
- 提交信息建议采用 Conventional Commits：`feat:` / `fix:` / `docs:` / `chore:` / `refactor:` / `test:`。
- 小步提交；不提交构建产物、依赖目录、日志、个人配置、密钥与任何敏感数据。
- 涉及范围/架构/技术栈变化时，同步更新 `docs/DECISIONS.md` 与 `docs/PLAN.md`。

## 代码与文档规范

- 文档使用中文（代码注释同语言），术语与文件名保持一致；Markdown 表格注意转义 `|`。
- 代码格式：M0 确定技术栈后补充（如 `cargo fmt`/`clippy`、`clang-format`、`dart format`/`flutter analyze`、`dotnet format`）。
- 所有功能须先有对应验收条目（`docs/ACCEPTANCE.md`），再写实现。

## 测试与验收

- 单元测试 + 集成测试 + 实机矩阵；本地通过 ≠ 上线/发布。
- 未测试项必须保留在 `docs/ACCEPTANCE.md` 并注明原因；不要用「应该可以」代替证据。
- PR 附测试命令与结果；界面改动附明暗主题/DPI 截图（见 `docs/UI-DESIGN.md` 走查清单）。

## 安全与隐私

- **严禁**提交或粘贴：凭据、Token、Cookie、密钥、签名文件、学生名单、班级部署包、私信、内部资料。
- 写操作遵循「dry-run 预览 → 备份 → 原子替换 → 可回滚 → 审计日志」；日志脱敏。
- 发现安全问题请按 [SECURITY.md](SECURITY.md) 私密报告，不要公开 Issue 贴敏感细节。

## 许可与 AI 使用披露

- 提交贡献即表示同意以 MITNC-1.0 许可发布。
- 使用 AI 编程助手生成的代码/文档，须在 PR 或提交说明中如实注明，并由人工审阅、测试后提交。
- **不得复制** GPL 或其他不兼容许可项目的代码（除非项目整体改用相应许可并在 `docs/DECISIONS.md` 记录、保留上游声明）；参考项目只做功能/交互对照。

## 版本与发布

- 采用语义化版本 `MAJOR.MINOR.PATCH`；在 `CHANGELOG.md` 记录变更。
- 发布由 tag `vX.Y.Z` 触发（CI 待 M0 启用）；发布哈希（`SHA256SUMS`）只来自 CI 产物；本地构建哈希不作为发布依据。
- 签名密钥/证书通过 CI Secrets 注入，不入库。

## 界面要求

- 遵循 [docs/UI-DESIGN.md](docs/UI-DESIGN.md) 与总纲 §1.10：统一设计 token、明暗主题、高 DPI、完整空态/加载/错误态、无障碍与合规素材。
