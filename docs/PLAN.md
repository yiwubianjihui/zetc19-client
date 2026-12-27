# ZETC19 CLIENT（志成十九电教委员会） · 项目规划

> 来源：《YBH 新项目规划（扩充版）》第 4 章（2026-12-27）。
> 本文件在本仓库内持续维护；总纲保留摘要。
> **当前阶段**：仓库骨架 / 规划阶段（尚未开始功能开发）。

---

## 4. 项目三：ZETC19 CLIENT（志成十九电教委员会）

### 4.1 需求原文与解读

> 「`zetc19.yibianhui.cn` 的 App。需要将目前的部署包整合进入，提供不同班级的直接部署功能，账号登录和看资讯等功能也要有，其他的请自行发挥。」

**拆解**：
1. **是 `zetc19.yibianhui.cn` 的官方 App**：品牌、账号、内容都归属电教委员会（ZETC-19）。
2. **整合当前部署包**：把 `教学喵喵包`（ClassIsland-19/20 完整目录 + 一键 bat + patch 脚本 + 摇人器 + `.cipx` + 校验）纳入 App 的「班级部署」能力。
3. **不同班级的直接部署**：选择班级 → 获取该班部署包 → 校验 → 部署到教室机（`D:\ClassIsland-19` / `D:\ClassIsland-20`）→ 后处理 → 验证/回滚。
4. **账号登录**：现有 `/api/v1/*`（邮箱验证码注册/登录/找回/Token）；未来可选 SSO45 主站统一身份。
5. **看资讯**：电教委公告/资讯/教程。**注意：zetc19 站点目前没有资讯模块**，这是需要补的后端缺口（§4.6）。
6. **自行发挥**：远程站（ClassExland remote-station）管理、设备在线状态、下载中心、部署记录/回滚、通知、教程/FAQ、多语言、深色模式等。

**关键判断（用户已确认多端）**：部署目标是**教室 Windows 电脑**（ClassIsland 是 Windows 程序）；同时用户要求 ZETC19 CLIENT 提供**各种系统的版本**。因此形态为：

- **推荐形态（已确认）**：Flutter 多端 App，**Android / iOS / Windows / macOS / Linux 五端**：
  - **手机端（Android / iOS）**：委员日常——账号、资讯、部署包下载/校验/教程、远程站只读/指令、通知；不直接写教室机磁盘（「部署」= 下载校验 + 图文教程 + 远程站下发指令 + 可选局域网/扫码传给教室机）。
  - **Windows 桌面端**：教室机/管理机——一键直接部署到本机 `D:\ClassIsland-<班级>`（含备份/回滚/后处理/验证），以及账号、资讯、远程站、下载中心。
  - **macOS / Linux 桌面端**：账号、资讯、部署包下载校验、远程站管理、教程；不做本机 ClassIsland 部署（引导到 Windows 教室机执行）。
- 五端共享同一套 UI 设计语言与业务层（§1.10），按平台做 Material 3 / 桌面密度与窗口适配；iOS/macOS 构建依赖 macOS runner + Xcode，Linux 构建用 ubuntu runner，Windows 桌面构建需 MSVC。
- 不建议把整个功能塞进现有 `YBH-Blog-App`：包名/品牌/发布节奏不同，且 `YBH-Blog-App` 当前在 `t83-zetc19-email-auth` 分支有未提交改动、未发布。建议**新建仓库 `zetc19-client`**，复用其成熟模块（同许可 MITNC-1.0，保留声明）。

### 4.2 现有资产盘点

| 资产 | 位置 | 现状（2026-12-27） | 对本项目的意义 |
|---|---|---|---|
| ZETC-19 官网 | `projects/ybh-sites/zetc19/` | 纯 PHP 8.5 + MySQL + PHPMailer；页面 `index/register/verify/login/logout/forgot/reset/me`；内容仅介绍/成立公告/首届选举结果；部署通道为宝塔 root shell（`tools/bt.py`、`deploy.py`） | App 的账号后端；需新增资讯/部署清单接口 |
| App API（方案 A） | `zetc19/site/api.php` + `src/api.php` | `/api/v1/{register,verify,resend,login,forgot,reset,me,logout}`；Bearer Token（`api_tokens` 表，30 天）；信封 `{ok,data\|error:{code,message,retry_after}}`；业务错误一律 4xx（CF 会替换 5xx 响应体）；nginx rewrite + `fastcgi_intercept_errors off`；CLI 23/23、HTTP 15/15 已测 | 直接复用；新增接口沿用同信封/鉴权风格 |
| SSO45 | `YBH协作任务/星海-1.4.5/SSO45/` | 候选，`ybh_sso` 默认关；21 项 SQLite 测试通过；未在真实 MySQL/WP/CF/验证码/跨站链路验证；台账「待核对」 | App 原生 SSO 需服务端启用后再做；当前不复制跨站密码 |
| 现有 Flutter App | `projects/ybh-blog-app/yibianhui-blog/`（`YBH-Blog-App`） | Flutter 3.47.1；`0.0.30+30`；包名 `cn.yibianhui.blog`；分支 `t83-zetc19-email-auth`（`816ec07`）+ 未提交改动；含 `zetc19_auth.dart`（Bearer/SharedPreferences/浏览器 UA）、4 个账号页、主站资讯/阅读/通知/摇人器/字体等；`APP45.md`：104 测试通过、未发布 | 可复用的登录页/注册/验证/找回逻辑、通知轮询、更新检查、主题/字体等；注意路径中文导致分析器问题 |
| 部署包（教学喵喵包） | `projects/class-exland/artifacts/pkg-1.1.0.4/教学喵喵包/` | 2026-12-25；`ClassIsland-19`、`ClassIsland-20` 完整目录（ClassIsland 2.1.0.1 + ClassExland 1.1.0.4 + 配置 + 内部名单）、`19.bat`/`20.bat`、`deploy-patch.ps1`、LuckyPicker 1.3+build27 与名单脚本、`ClassExland.cipx`、`SHA256SUMS.txt`、`使用说明.txt` | 「直接部署」的蓝本与验收对照；含敏感数据 |
| ClassExland 远程站 | `projects/class-exland/server/remote-station/` | PHP：`manifest.php`（`?device=`/`?list=1`）、`command.php`、`upload.php`、`history.php`、`update.php`；Bearer + HMAC；按设备快照、指令队列、批量发布、离线告警；设备：`志成十九`、`二十天骄`、`*-lite`、`3班`（空占位） | App 的「远程管理」数据源 |
| 下载中心 | `download.yibianhui.cn/classexland` 候选页 | 列出 `.cipx` 1.0.0.22…1.1.0.3（来自 `classisland.yibianhui.cn/remote/downloads/classexland/<ver>/ClassExland.cipx`）；本地仓库已到 1.1.0.5、教学包 1.1.0.4 | 版本滞后需核对；App 下载中心应统一版本真源 |
| 台账任务 | `YBH协作任务/项目管理中心/tasks.json` | `SSO45`、`APP45` 均「待核对」；`APP45.md` 明确「主站统一身份接入需依据电教会服务器新协议，当前分支仍保留旧入口」 | 立项时登记新任务并关联 |

### 4.3 功能范围

| 模块 | MVP | P1 | P2 |
|---|---|---|---|
| **账号** | 邮箱/用户名 + 密码登录；注册（邮箱验证码 6 位/15 分钟）；验证；重发；忘记/重置密码；个人中心（用户名/邮箱/状态/注册/验证/最近登录）；退出（吊销服务端 token） | 修改资料/改密；登录设备管理；Token 自动续期/到期提醒 | SSO45 原生登录（主站授权 + 绑定）；多账号 |
| **资讯** | 公告/资讯列表 + 详情（标题、封面、摘要、正文富文本/HTML、发布时间、置顶）；下拉刷新；离线缓存最近 N 条 | 分类/标签；搜索；收藏；阅读进度；评论/点赞（若后端加） | 推送通知（新公告/新部署包） |
| **班级部署** | 班级列表（19 班/20 班，含 `-lite` 渠道与占位班提示）；班级详情（当前版本、目标目录、包大小、发布日期、更新说明）；部署包下载/校验（SHA256）；图文部署教程；**Windows 桌面端**：选择班级 → 校验 → 备份 → 镜像替换（保留运行时文件与 Backups/Cache/Logs/Temp）→ 后处理 → 验证 → 回滚 | 原生等价 `19.bat`/`20.bat` 全流程（含进程检测/管理员提权/快捷方式/摇人器名单步骤）；部署历史与一键回滚；dry-run 文件 diff；包签名验证；`-lite` 渠道切换 | Android 端局域网传输/扫码导入；定时检查新包；多设备（教室机）绑定 |
| **远程站** | 只读：设备列表（在线/离线/版本/文件数/最后心跳/最后 IP 脱敏）；快照/版本历史查看 | 定向指令（`apply` 预览、`remote.reload`、`app.restart` 需二次确认 + `confirm=yes`）；批量发布预览；结果回传展示；离线告警（>10 分钟） | 管理页同款发布/待审/丢弃流程；多远程站切换 |
| **下载中心** | ClassExland `.cipx` 版本列表与校验值；ClassIsland 2.1.0.1 入口；部署包清单 | 历史版本/更新日志；扫码下载到教室机 | 第三方工具（LuckyPicker 等）下载 |
| **通知/设置** | 本地通知（新公告、新部署包、部署结果）；深色模式；关于/更新检查；退出登录 | 通知偏好；多语言（中/英） | 后台周期检查（WorkManager 受限说明） |

### 4.4 「班级直接部署」设计（核心）

#### 4.4.1 部署包现状（来自 `使用说明.txt`）

- 包内：`ClassIsland-19` / `ClassIsland-20` 完整目录（ClassIsland 2.1.0.1 含 ClassExland 1.1.0.4 插件、班级配置、内部名单）、`19.bat` / `20.bat` 一键部署（请求管理员权限）、`deploy-patch.ps1`（自动调用：打开核心同步/高级控制，备份 `remote.json`/`remote-state.json`，重建状态基线）、`LuckyPicker-win-setup-1.3+build27.exe`、`LuckyPicker-Private`、`19-InitRoster.cmd` / `20-InitRoster.cmd`、`ClassExland.cipx`、`SHA256SUMS.txt`。
- 班级入口：`19.bat` 只用于 19 班（目标 `D:\ClassIsland-19`），`20.bat` 只用于 20 班（目标 `D:\ClassIsland-20`）；**不要混用**。
- 部署流程（原文 5 步）：
  1. 结束 ClassIsland 与摇人器进程；
  2. 把现有远程运行文件（`remote.json`、`remote-state.json`、`plugin-update-state.json`、`bridge.json`、`audit.log*`、`layout.log`）备份到 `%TEMP%\cx-keep-<班级号>`；
  3. `robocopy /MIR` 把 `D:\ClassIsland-<班级号>` 整目录替换为包内同名目录（`Backups`/`Cache`/`Logs`/`Temp` 不镜像删除，保留原有备份与日志）；
  4. 还原第 2 步文件并运行 `deploy-patch.ps1`（打开 `EnableCoreConfigSync`/`EnableAdvancedControl`（仅教室机）；备份 `remote.json`/`remote-state.json` 为 `.bak-时间戳`；按替换后文件重建 `remote-state.json` 基线，清空旧待审/冲突）；
  5. 重启 ClassIsland；更新/安装摇人器 1.3+27；创建桌面快捷方式。
  - 第二步（独立）：在教室日常账号（非管理员）运行 `19-InitRoster.cmd` / `20-InitRoster.cmd`，输入班号确认，更新 `%LOCALAPPDATA%\LuckyPicker\students.internal.json`（已是新版跳过，旧版备份后原子替换并校验哈希，启动摇人器重建语音缓存）。
- 注意：`remote.json` 缺失时 `deploy-patch.ps1` 会失败并中止启动；先核验 `SHA256SUMS.txt`；不要在上课中或无人看管时执行。

#### 4.4.2 部署清单（Manifest）建议

托管在服务端（`zetc19.yibianhui.cn` 或 `classisland.yibianhui.cn`，需鉴权），App 拉取后校验：

```json
{
  "schema": 1,
  "class_id": "19",
  "class_name": "志成十九班",
  "device_name": "志成十九",
  "channel": "stable",
  "package_version": "1.1.0.4",
  "released_at": "2026-12-25",
  "classisland_version": "2.1.0.1",
  "classexland_version": "1.1.0.4",
  "target_dir": "D:\\ClassIsland-19",
  "archive": {
    "url": "https://<host>/deploy/19/1.1.0.4.zip",
    "size": 123456789,
    "sha256": "<64 hex>",
    "signature": "<可选：Ed25519/HMAC>"
  },
  "files": [
    {"path": "ClassIsland-19/ClassIsland.exe", "sha256": "<64 hex>", "size": 123}
  ],
  "keep": [
    "remote.json", "remote-state.json", "plugin-update-state.json",
    "bridge.json", "audit.log*", "layout.log",
    "Backups/", "Cache/", "Logs/", "Temp/"
  ],
  "post_deploy": ["deploy-patch.ps1"],
  "notes": "更新说明",
  "min_client": "1.0.0"
}
```

- **完整性**：先校验压缩包 `sha256`，解压后再逐文件比对 `files[]`；`SHA256SUMS.txt` 保留在包内作为第二重校验。
- **签名（P1）**：对 manifest 规范化 JSON 做 Ed25519 签名（公钥内置于 App），防止中间人/篡改；服务端签发；私钥不入 App/仓库。
- **敏感数据**：部署包含真实学生名单，**不得匿名公开**。下载必须携带登录 Bearer Token + 角色校验（委员/管理员），或使用短时效签名 URL；Android 端存应用私有目录；日志不打印名单内容。

#### 4.4.3 Windows 桌面端「直接部署」流程（对齐 19.bat）

1. **选择与核对**：列出班级（19/20；`-lite` 单独标识），显示版本/大小/发布日期/更新说明；要求用户二次确认（输入班号或勾选「我确认是 19 班」）。
2. **环境检查**：是否管理员（否 → 请求提权/重启为管理员）；检测 `ClassIsland`、`LuckyPicker` 进程并提示退出；检查磁盘空间（≥ 包大小 × 2.5）；检查目标目录与 `remote.json` 是否存在；检查包版本是否与已安装相同（相同则提示无需部署）。
3. **下载与校验**：下载到临时目录（断点续传/进度/取消）；校验 `sha256`；解压到临时目录并逐文件校验。
4. **备份/回滚点**：把现有 `D:\ClassIsland-<班级>` 关键文件（或整目录）备份到 `%TEMP%\cx-keep-<班级>` + App 自选回滚目录；备份 `remote.json` 等运行文件；记录清单（用于回滚与 diff）。
5. **应用替换**：等价 `robocopy /MIR`：目标目录与包内目录做镜像，但 `keep` 列表中的文件/目录不删除、不覆盖；用「临时目录 → 原子替换/逐文件替换」避免半成品；替换前再次确认进程已退出。
6. **还原运行文件 + 后处理**：还原 `remote.json`、`remote-state.json`、`plugin-update-state.json`、`bridge.json`、`audit.log*`、`layout.log`；执行 `deploy-patch.ps1`（或内置等价逻辑：置 `EnableCoreConfigSync`/`EnableAdvancedControl=true`、备份 `.bak-时间戳`、重建 `remote-state.json` 基线、清空待审/冲突）；失败则自动回滚并提示。
7. **验证与启动**：校验关键文件哈希、ClassExland 版本、`remote.json` 存在且 JSON 合法；启动 ClassIsland；可选运行 `tools/verify_classroom_config.py` 等价检查（19/20 ok=true）；写本地部署日志（时间、班级、版本、校验结果、耗时、操作者）。
8. **摇人器名单（可选/引导）**：提示切换到教室日常账号运行 `19-InitRoster.cmd`（不由 App 以管理员代跑）；P1 可内置等价逻辑（读包内 `LuckyPicker-Private` 名单 → 备份旧文件 → 原子替换 → 校验哈希 → 启动摇人器）。
9. **回滚**：任何一步失败 → 从备份恢复原目录与运行文件；保留日志与失败原因；提供「一键回滚到上一版本」。

#### 4.4.4 Android 端能力

- 下载并校验部署包（存应用私有目录，可分享给文件管理器/通过系统分享发送）；查看图文/视频教程；二维码分享清单；远程站只读/指令；新包通知。
- 不尝试在 Android 上执行 Windows 部署（除非未来通过 SMB/远程代理，属于 P2 以外）。

### 4.5 技术选型

| 项 | 选择 | 理由/备注 |
|---|---|---|
| 框架 | **Flutter 3.47.1 / Dart 3.13.1** | 与现有 `YBH-Blog-App` 同栈，可复用账号/通知/更新/主题代码；一套代码覆盖五端 |
| 目标平台 | **Android / iOS / Windows / macOS / Linux**（`cn.yibianhui.zetc19`，独立包名）；Android 与 Windows 先行 | 用户要求提供各种系统版本；Android/iOS 覆盖委员日常，Windows 桌面承担「直接部署」，macOS/Linux 桌面做账号/资讯/下载校验/远程站管理 |
| 平台构建 | Android：本机 Android SDK；Windows 桌面：需 MSVC；iOS/macOS：需 macOS + Xcode（用 GitHub Actions `macos-latest` 兜底构建）；Linux：ubuntu runner/容器 | 本机为 Windows，iOS/macOS/Linux 的构建与验收需 CI 或对应机器；各端发布节奏可分阶段 |
| 代码复用 | 从 `YBH-Blog-App` 复制 `zetc19_auth.dart` + 4 个账号页 + 通知轮询/更新检查思路，**保留 MITNC 声明与出处**；不直接 fork 其未提交分支 | 避免耦合其未发布状态；后续可抽公共 Dart package（P1） |
| 安全存储 | `flutter_secure_storage`（Android Keystore / iOS·macOS Keychain / Windows DPAPI / Linux libsecret）替代 `SharedPreferences` 存 token | 现有实现存 SharedPreferences，新 App 应升级 |
| 网络 | `http` 或 `dio`；统一 UA（Cloudflare 对非浏览器 UA 弹完整性检查，现有 App 用移动 Chrome UA）；超时 25 s；401 清会话 | 长期更规范：与站点协商 CF 规则放行 App UA；短期沿用 UA 并在文档标注 |
| 本地存储 | `shared_preferences`（非敏感设置）+ 应用私有目录（部署包缓存/清单缓存）+ `path_provider` | 不把部署包/名单放公共存储 |
| 部署执行 | Windows 端 Dart `Process`/`dart:io` + PowerShell/robocopy 调用或纯 Dart 文件操作；提权用 `runas`/计划任务/UAC 清单；包校验用 `crypto`（SHA256） | 先做「校验 + 引导运行官方 bat」低风险版，再做原生等价版并对照测试 |
| 通知 | `flutter_local_notifications` + `workmanager`（Android 周期检查，受系统限制）；桌面端通知能力 M0 验证 | 复用现有 App 模式 |
| 构建注意 | 项目路径避免中文（映射英文盘符）；Windows 桌面需 MSVC；各端签名密钥用 Secrets 注入，不入库 | `APP45.md` 已记录路径问题与签名教训 |
| 界面 | 遵循 §1.10：五端统一品牌视觉；Material 3 移动端 + 桌面密度适配；明暗主题；部署/远程流程有步骤条、进度、结果反馈 | 美观为硬要求；M0 先出关键界面设计稿 |

### 4.6 后端与接口规划（zetc19 站点侧）

**原则**：沿用 zetc19 现有代码风格（纯 PHP 8.5、无框架、`src/api.php` 信封、CSRF/限流/审计）；所有改动按站点协作流程走隔离候选、测试证据、经授权才上线；不把测试脚本/SQL/真实数据放公开目录。

**建议新增接口**（草案，字段以实现时契约为准）：

| 方法 | 路径 | 鉴权 | 说明 |
|---|---|---|---|
| GET | `/api/v1/news?page=&page_size=&category=` | 公开（或登录） | 资讯列表：`{items:[{id,title,summary,cover_url,published_at,pinned,category}], page, total}` |
| GET | `/api/v1/news/{id}` | 公开（或登录） | 资讯详情：`{id,title,body_html,cover_url,published_at,author,attachments}` |
| GET | `/api/v1/deploy/classes` | Bearer | 班级列表：`[{class_id,class_name,device_name,channel,latest_version,target_dir,updated_at}]` |
| GET | `/api/v1/deploy/manifest?class=19` | Bearer + 角色 | 该班最新部署清单（§4.4.2） |
| GET | `/api/v1/deploy/package/{class}/{version}` | Bearer + 角色（或短时效签名 URL） | 部署包下载（`Content-Disposition`、`no-store`、限流、审计日志） |
| GET | `/api/v1/deploy/history?class=19` | Bearer + 角色 | 部署历史/回滚点（可选） |

**数据表（建议）**：
- `news(id, title, summary, body_html, cover_url, category, pinned, status, author_id, published_at, created_at, updated_at)`
- `deploy_packages(id, class_id, channel, version, manifest_json, archive_path, sha256, size, status, released_at, created_at)`
- 角色：沿用 `users` 表现有字段（SSO45 不改角色）；部署相关接口要求 `role in ('admin','committee','technician')` 之类（以现有表结构为准，M0 核对）。

**资讯来源三选一（推荐 1）**：
1. **zetc19 自带轻量 `news` 表 + 接口**（推荐）：同域同账号，发布简单，可置顶/分类；后台可先做极简 PHP 管理页或用数据库/SQL 发布。
2. 复用主站 WordPress REST（`/wp-json/wp/v2/posts?categories=<电教分类>`）：无需新表，但跨站、分类维护、CF/CORS 与账号体系分离。
3. 静态 `news.json`（托管在 zetc19 或 download 站）：最快，但无搜索/分页/权限控制。

**SSO45 接入路径（不阻塞 M1）**：
- 现状：`ybh_sso` 关闭；候选只在委员会站点 `login.php` 显示「使用 YBH 主站账号登录」，首次绑定要求原委员会账号登录态 + 密码复核 + 主站授权；不自动创建账号；两端退出独立。
- App 端后续（服务端启用并通过真实验收后）：浏览器/系统认证会话（Custom Tabs / ASWebAuthenticationSession）打开主站授权 → 回调 deep link 携带一次性 code → App 用 code 换取委员会会话/App token；**不在 App 内嵌主站登录表单、不复制跨站密码**；现有 `/api/v1` 保持可用作回退。
- 台账：`SSO45` 仍「待核对」；App 原生 SSO 属于后续任务，需先完成服务端联调与安全评审。

**Cloudflare 注意**：
- 现有 App 用移动 Chrome UA 规避非浏览器 UA 拦截；新 App 沿用并记录；若站点改用 CF 规则放行 App UA，需要同步改 `zetc19_auth.dart` 的 UA 与文档。
- 业务错误保持 4xx（CF 会替换 5xx 响应体）；下载接口注意 `Cache-Control: no-store`、`Content-Type`、范围请求（大文件断点续传可选）。

### 4.7 架构与目录结构

```text
zetc19-client/
├── pubspec.yaml
├── lib/
│   ├── main.dart
│   └── src/
│       ├── app.dart / app_config.dart
│       ├── data/            # api_client, auth_store(secure), zetc19_auth, news_api, deploy_api, remote_station_api
│       ├── models/          # User, NewsItem, ClassInfo, DeployManifest, RemoteDevice...
│       ├── deploy/          # package_verifier, manifest_verifier, backup, mirror_apply, patch, rollback, process_guard, deploy_controller
│       ├── remote/          # remote station client（manifest/list/command/history）
│       ├── ui/              # home, news, news_detail, account(login/register/verify/reset/profile), deploy(class_list/detail/progress/result), downloads, remote, settings
│       └── util/            # i18n, theme, notifications, update
├── test/                    # 单测：清单校验/哈希/路径安全/镜像规则/回滚/API 解析；widget 测试
├── tool/                    # mock_server.dart（本地假 API）、manifest_builder.dart
├── docs/{PLAN.md, API.md, DEPLOY.md, SECURITY.md, ACCEPTANCE.md}
└── .github/workflows/{ci.yml, release.yml}
```

**部署引擎模块边界**（重点可测）：
- `manifest_verifier`：schema 校验、签名验证（P1）、版本比较。
- `package_verifier`：压缩包 SHA256、解压路径穿越防护（拒绝 `..`/绝对路径/符号链接）、逐文件哈希。
- `mirror_apply`：等价 `robocopy /MIR` 的规则（排除 `keep` 列表、不删 `Backups/Cache/Logs/Temp`）；先写临时目录、再切换；支持 dry-run 输出 diff。
- `backup` / `rollback`：备份清单、恢复、失败自动回滚。
- `patch`：等价 `deploy-patch.ps1` 的 JSON 修改（备份 `.bak-时间戳`、设置开关、重建基线、清待审/冲突）；或签名校验后调用包内脚本。
- `process_guard`：检测/结束（提示用户）ClassIsland、LuckyPicker 进程；禁止在运行中替换。
- `deploy_controller`：状态机（Idle → Precheck → Downloading → Verifying → BackingUp → Applying → Patching → Verifying → Done/Failed/RolledBack），每步可取消/超时/日志。

### 4.8 里程碑

| 阶段 | 目标 | 产出 | 退出条件 |
|---|---|---|---|
| **M0 立项与契约** | 建仓 + 模板；确认部署包托管/鉴权/签名方案；写 `docs/API.md` + mock server；Flutter 工程骨架；与站长确认 zetc19 改动范围 | 仓库骨架、接口契约、mock、任务台账登记 | 契约评审通过；mock 可跑通登录+资讯+清单 |
| **M1 账号 + 资讯（Android / iOS）** | 登录/注册/验证/重发/找回/重置/个人中心/退出；Token 安全存储；资讯列表/详情/置顶/缓存；深色模式；五端共用 UI 组件与设计 token | 可安装 APK（内测签名）+ iOS 模拟器构建（macOS CI） | 真实 zetc19 测试账号全链路通过（含限流/错误码/401/离线）；资讯接口（或过渡静态源）可用；关键界面设计稿确认 |
| **M2 班级部署（Windows 桌面）** | 班级列表/详情、清单拉取、下载校验、备份、镜像替换、保留文件、patch、验证、回滚、部署日志；与 `19.bat`/`20.bat` 对照 | Windows 包（zip/安装器）+ 测试报告 | 在隔离测试目录完成 19/20 班 dry-run + 实跑 + 回滚；篡改包/缺 remote.json/进程占用等异常均有明确提示与回滚 |
| **M3 远程站 + 下载中心 + 通知** | 设备列表/在线状态/历史只读；定向指令（预览 + 确认）；离线告警；`.cipx`/部署包下载；本地通知 | 功能版 | 测试远程站联调通过；危险指令需二次确认与 `confirm=yes` |
| **M4 Android 部署包体验 + SSO 预留** | Android 下载/校验/分享/教程/二维码；SSO 接口预留（服务端启用后接）；多语言 | 功能版 | 部署包下载需登录+角色；敏感数据不出私有目录 |
| **M5 多端发布** | 签名 APK/AAB、iOS（macOS CI + TestFlight/ipa）、macOS 包（dmg/公证或说明）、Windows 包、Linux 包（deb/AppImage/Flatpak 可选）、更新清单、文档、Release + SHA256SUMS | v1.0.0 | 五端验收矩阵全绿或未测项明示；AI/贡献披露齐全；UI 走查通过 |

### 4.9 验收矩阵（要点）

- **账号**：注册→验证码→登录→me→退出；错误密码/不存在账号/未验证/限流（retry_after 倒计时）/token 过期 401/离线；中文用户名/邮箱大小写；重复注册；找回密码全流程。
- **资讯**：分页/置顶/空列表/图片失败/HTML 富文本/深色模式/离线缓存/下拉刷新。
- **部署**：班级不匹配保护（19 班包不能装到 20 班目录）；SHA256 不符拒绝；包内路径穿越拒绝；`remote.json` 缺失中止；ClassIsland 运行中阻止；`Backups/Cache/Logs/Temp` 与 `keep` 文件保留；`deploy-patch.ps1` 等价结果与官方脚本一致；中途失败自动回滚；重复部署同版本提示；磁盘不足提示；权限不足提示；部署日志脱敏。
- **远程站**：设备列表/离线判定/指令确认/结果回传/令牌错误 401/网络失败不重试危险指令。
- **安全**：仓库无任何名单/部署包/密钥；APK 不含明文 token 日志；下载接口未登录 401、普通用户 403。
- **平台**：Android 10–15 真机/模拟器；iOS 16+（模拟器 + macOS CI 构建）；Windows 10/11 测试目录 + 真实教室机（待现场）；macOS 13+；Ubuntu 24.04+（X11/Wayland）；路径含中文/空格；多显示器不影响；五端明暗主题与关键页面截图走查。
- **回归**：`YBH-Blog-App` 的 `zetc19_auth` 流程（若复用代码）不回归；SSO45 未启用时旧登录可用。

### 4.10 风险与对策

| 风险 | 影响 | 对策 |
|---|---|---|
| **真实学生名单泄露** | 严重隐私事故 | 部署包接口强制登录+角色；短时效 URL；不入公开仓库/日志；包内数据脱敏审查；App 私有目录；发布前安全清单 |
| 部署包托管未定（服务器/容量/带宽/备案/CF） | 无法下载 | M0 与站长确认托管位置与鉴权；大文件分卷/断点续传；先内网/离线 U 盘过渡 |
| zetc19 站点改动需上线授权与协作流程 | 后端延期 | 按站点协作流程建任务、隔离候选、测试；先用 mock/静态数据开发 App |
| SSO45 未启用/未真实验收 | 登录方式受限 | 先只做现有 `/api/v1`；SSO 预留接口不阻塞 |
| Windows 桌面构建环境缺 MSVC | 无法出 Windows 包 | 先装 Build Tools；CI 用 windows-latest 兜底 |
| Cloudflare UA/风控拦截 | 登录/下载失败 | 沿用浏览器 UA；与站点协商 CF 规则；错误可读化 |
| 部署逻辑与 `19.bat`/`deploy-patch.ps1` 不一致 | 教室机配置损坏 | 以官方脚本为真源做对照测试；先做「校验+引导运行官方 bat」过渡；等价实现逐项比对文件哈希与 JSON |
| 与 `YBH-Blog-App` 代码分叉 | 维护两份 | 新仓库独立；共享部分抽 Dart package（P1）；明确不直接改其未提交分支 |
| 版本不一致（下载页 1.1.0.3 vs 仓库 1.1.0.5 vs 教学包 1.1.0.4） | 用户装错版本 | 建立单一版本真源（manifest 服务端生成）；App 显示并校验；发布流程核对 |

### 4.11 待确认问题（按重要性）

1. **部署包是否允许通过 App 在线分发？** 还是必须离线 U 盘/仅管理员获取？（决定接口鉴权与加密方案）
2. **平台范围（已确认）**：Android / iOS / Windows / macOS / Linux 五端；各端发布先后顺序待定（建议 Android 与 Windows 先行，iOS/macOS/Linux 随后）。
3. 是否同意**新建 `zetc19-client` 仓库**（而不是并入 `YBH-Blog-App`）？
4. 资讯来源：新建 zetc19 `news` 表/接口（推荐）还是先拉主站 WP 分类或静态 JSON？谁负责发布？
5. 班级范围：19、20 两个正式班 + `-lite` + `3班`占位？`-lite` 是否对 App 可见/可部署？
6. 部署包签名方案：是否接受 Ed25519 签名 + 内置公钥？私钥由谁保管？
7. SSO45 何时启用/谁负责真实验收？App 是否需要原生 SSO，还是浏览器授权即可？
8. 摇人器名单更新是否纳入 App 一键流程（还是保持手动 `19-InitRoster.cmd`）？
9. 远程站令牌由谁配置/保存在哪（仅本地安全存储，还是扫码配置）？
