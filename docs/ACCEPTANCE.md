# 验收清单（ACCEPTANCE）· ZETC19 CLIENT（志成十九电教委员会）

> 状态标记：`[ ]` 未开始 / 进行中；`[x]` 本地通过；`[!]` 未测/待实机；`[~]` 不适用。
> 纪律：**本地通过 ≠ 上线/发布**；未测项必须保留并注明原因；证据（命令输出/截图/JSON）随任务记录。
> 当前阶段：仓库骨架，以下条目均未开始。

## 功能验收（按 docs/PLAN.md）
- [ ] M0 立项与契约：建仓模板、`docs/API.md`、mock server、Flutter 骨架
- [ ] M1 账号 + 资讯（Android / iOS）
- [ ] M2 班级部署（Windows 桌面，与 19.bat/20.bat 对照）
- [ ] M3 远程站 + 下载中心 + 通知
- [ ] M4 移动端部署包体验 + SSO 预留 + 多语言
- [ ] M5 五端构建与发布（Android APK/AAB、iOS、macOS、Windows、Linux）

## 平台矩阵
- [ ] Android 10–15（真机/模拟器）
- [ ] iOS 16+（模拟器 + macOS CI 构建）
- [ ] Windows 10/11（部署测试目录 + 真实教室机待现场）
- [ ] macOS 13+（CI 构建）
- [ ] Ubuntu 24.04+（X11 / Wayland）

## 安全与隐私
- [ ] 仓库不含任何学生名单、部署包、Token、密钥
- [ ] 部署包下载需登录 + 角色校验；日志脱敏
- [ ] 包校验（SHA256/签名）、路径穿越防护、失败自动回滚

## 界面与无障碍
- [ ] 五端明暗主题截图走查；部署流程步骤条/进度/结果/错误态
- [ ] 对比度、键盘导航（桌面）、触控目标、字号缩放

## 发布前检查
- [ ] README / CONTRIBUTING / CHANGELOG / SECURITY / THIRD-PARTY-NOTICES 更新
- [ ] 版本号、tag、CI 产物、`SHA256SUMS` 一致
- [ ] 无凭据、Cookie、学生名单、私信、部署包进入仓库或 Release
- [ ] 贡献致谢与 AI 开发披露已更新
- [ ] UI 走查通过并记录截图
