# 第三方组件与致谢（THIRD-PARTY-NOTICES）

> 当前仓库仅含文档与骨架，**尚未打包任何第三方代码或二进制**。以下为规划中的参考项目与拟用依赖；实际引入时更新本文件并附许可证全文（必要时放 `licenses/` 目录）。

## 一、参考项目与致谢（仅功能/设计参考，除非注明）

| 项目/来源 | 许可证 | 关系与边界 |
|---|---|---|
| YBH-Blog-App（同组织） | MITNC-1.0 | 复用 zetc19 账号模块、通知/更新/主题等成熟代码（保留声明与出处） |
| zetc19 官网（projects/ybh-sites/zetc19） | 项目内部 | 账号 API、SSO45 候选与页面风格来源 |
| ClassExland 远程站 / 教学喵喵包 | 项目内部（含敏感数据） | 部署流程、清单与远程站接口来源；敏感资料不入公开仓库 |

## 二、拟使用的第三方组件（尚未引入）

| 组件 | 许可证 | 用途 |
|---|---|---|
| Flutter / Dart | BSD-3-Clause | 跨平台 UI 框架 |
| flutter_secure_storage | BSD-3-Clause | Token 安全存储（Keystore/Keychain/DPAPI/libsecret） |
| http / dio | BSD-3-Clause / MIT | 网络请求 |
| path_provider / archive / crypto | BSD-3-Clause / MIT / BSD-3 | 文件目录、解压、SHA256 校验 |
| flutter_local_notifications / workmanager | BSD-3-Clause / MIT | 通知与后台检查 |
| share_plus / url_launcher / cached_network_image / flutter_html | BSD-3-Clause / MIT / MIT / MIT | 分享、外链、封面缓存、富文本 |

## 三、字体与图标

- 优先使用各平台系统字体；如内置字体或图标，必须确认许可允许再分发并在此登记。
- 当前未内置任何字体、图标或图片素材。

## 四、许可证合规说明

- 本项目以 **MITNC-1.0** 发布，详见 [LICENSE](LICENSE)。
- 若引入 GPL 代码/库导致许可冲突，将按总纲 §1.2 的规则处理（整项目改用 GPL-3.0，或替换为宽松/LGPL 依赖），并在 `docs/DECISIONS.md` 记录。
