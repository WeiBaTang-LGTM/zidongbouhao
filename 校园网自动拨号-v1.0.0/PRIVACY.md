# 隐私与安全检查

本文件说明 CampusNetDialer 1.0.0 对个人数据的处理方式、本次整理发布时所做的清理，以及使用边界。**请勿在 Issue 中粘贴真实账号、密码或配置文件。**

## 一、代码与发布物里有什么

- 仓库中**没有任何真实校园网账号、密码、学号、姓名、邮箱、电话、机器名、浏览器数据、Cookie、token 或 VPN 配置**。
- 仓库示例数据全部为虚构值：界面截图中的 `campus-user`、`demo-pass`，单元测试中的 `student-01`、`old-pass`、`new-pass` 等，均不是真实凭据。
- 仓库不包含构建产物、运行日志、`settings.xml`、注册表导出、`dist/`、`build/`、第三方工具安装目录或个人绝对路径。`.gitignore` 已排除这些内容。
- 应用资源只包含：程序图标（自动生成）、界面截图（示例账号）、文档和源代码。

## 二、账号和密码如何被处理

1. **安装阶段（可选）**：安装向导的“账号与拨号连接”页默认**空白**，由安装者填写自己的用户名、密码和 Windows 拨号连接名称；安装包不预置、不硬编码任何凭据。提交后，安装程序只把这三项和启动/重连开关暂存到当前用户注册表：
   `HKCU\Software\CampusNetDialer\Bootstrap`
2. **首次启动**：`Program.cs` 读取该一次性注册表项 → 用 Windows DPAPI（`DataProtectionScope.CurrentUser`，固定应用熵）加密密码 → 写入 `%LOCALAPPDATA%\CampusNetDialer\settings.xml` 的 `PasswordProtected` 字段 → 删除 Bootstrap 注册表键。若程序未启动，卸载程序也会清理该键。
3. **之后维护**：主界面修改账号密码时同样只写入上述 XML；密码用 DPAPI 加密，配置文件复制到其他 Windows 用户或电脑无法解密（需要重新输入）。用户名、连接名、`AutoStart`、`AutoReconnect` 在 XML 中为明文，它们属于本机应用配置。
4. **删除**：在“设置 → 应用 → 已安装的应用”卸载后会删除 `%LOCALAPPDATA%\CampusNetDialer`（含配置与日志）、当前用户 Run 启动项和 Bootstrap 键；也可以在退出程序后手动删除该目录。
5. **展示**：界面默认以圆点遮盖密码；勾选“显示密码”只在当前窗口临时显示，不改变落盘加密方式。密码不写入日志。

## 三、日志里记录什么

`%LOCALAPPDATA%\CampusNetDialer\dialer.log`（超过 512 KB 轮转 `.old`）由 `AppLog` 写入，内容仅为：

- 本地时间、日志级别（INFO/WARN/ERROR）；
- 状态切换（Connecting、Connected、Waiting、NeedsAttention 等）、错误码、系统 RAS 错误说明；
- 所选拨号连接名称；
- 配置保存/读取、接管已有连接、拨号尝试结果等运行信息。

**不记录**：用户名、密码、拨号凭据、验证码、HTTP 请求、浏览历史、剪贴板或其他进程数据。日志不通过任何网络发送。

## 四、应用会访问哪些系统资源

| 资源 | 用途 | 是否上传/外发 |
| --- | --- | --- |
| `rasapi32.dll`（RasDialW、RasHangUpW、RasGetConnectStatusW、RasEnumConnectionsW、RasEnumEntriesW） | 对所选 Windows PPPoE 条目拨号、挂断、状态查询、只读枚举 | 否，只和本机 Windows RAS 服务交互；拨号凭据只交给 Windows 原生宽带连接 |
| `%LOCALAPPDATA%\CampusNetDialer\settings.xml` / `dialer.log` | 本地配置和运行日志 | 否 |
| `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\CampusNetDialer` | 当前用户登录后自启动（可在界面关闭，保存后删除该值） | 否 |
| `HKCU\Software\CampusNetDialer\Bootstrap` | 首次启动前临时承接安装向导填写的凭据，首次运行即删除 | 否 |
| 系统托盘图标、WinForms 窗口 | 用户界面与状态维护 | 否 |

代码中没有 `HttpClient`、`WebClient`、Socket、SMTP、FTP、遥测、自动更新、进程启动、计划任务、服务安装、驱动安装、键盘钩子、屏幕截图、剪贴板读取或浏览器数据访问逻辑；不修改路由、DNS、系统代理、hosts、防火墙、网络适配器、VPN 或组策略。

## 五、本次 1.0.0 安全整理做了什么

- 移除了早期构建脚本中通过参数把账号密码预置进安装向导的机制，并删除 `installer/setup.iss` 对 `secrets.iss` 的引用；当前仓库没有 `secrets.iss`。
- 安装向导的“校园网用户名”“密码”输入框默认均为空；用户必须自行填写。构建脚本不再接收账号/密码参数；若发现遗留凭据文件会拒绝构建。
- 删除了旧发布压缩包、旧安装包、测试日志、临时配置、旧来源压缩包和调试用源码；重新生成了干净的安装包、源码归档和校验值。
- 用自动化扫描检查了源码、文档、脚本、安装包及发布压缩包，确认不包含整理前用过的真实账号/密码、本机用户名（`C:\Users\<用户名>`）或其他个人路径标记。
- 更新了 README、故障说明、安全策略、许可证和 `.gitignore`；对外示例只使用虚构账号。
- 本机已安装的旧版副本的**配置目录**（含用户名明文和 DPAPI 密码密文）另行删除；注册表 Bootstrap 在首次启动时已被应用删除，当前不存在。

> 维护者应在每次发布前按 `SECURITY.md` 的检查清单复跑扫描；仅凭“本文件说没有”不能代替发布前自检。

## 六、使用边界与法律合规

- 本工具是合法的 Windows 网络便利程序：调用 Windows 官方 RAS API，在用户本人有权使用的电脑上为本人账号自动执行 Windows 原生 PPPoE 拨号。
- **不提供**：绕过校园网认证/计费/限速、共享或盗用他人账号、抓包/中间人解密、DNS 劫持、代理翻墙、攻击网络、隐藏流量来源等功能。
- 使用者应遵守学校/单位的网络使用规定、账号协议和当地法律；不要将本程序安装或配置在无权使用的设备上。因违反校规或法律产生的责任由使用者自行承担。
- 本项目采用 MIT License，按“现状”提供，不附带任何明示或默示担保；项目与任何学校、ISP、VPN 厂商无关联。

## 七、如果发现问题

若你在仓库、Release 附件或安装包里发现任何真实凭据、个人路径、敏感日志或疑似恶意改动，请不要公开扩散：通过 GitHub 的私密漏洞报告（Security → Report a vulnerability）通知维护者，并说明版本/文件哈希；不要附带真实密码。详见 [SECURITY.md](SECURITY.md)。
