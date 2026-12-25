# 安全策略

## 报告安全问题

请不要在公开 Issue 中粘贴任何账号、密码、`settings.xml`、`CampusNetDialer\Bootstrap` 注册表导出、VPN 配置或含个人信息的日志。

- 优先使用 GitHub 的 **Security → Report a vulnerability** 私密报告功能。
- 如果必须公开讨论，请只用虚构的测试账号，并先删除日志中的连接名称等环境信息。
- 维护者会在确认问题后给出修复版本；在修复发布前请不要公开细节。

## 支持版本

| 版本 | 是否接收安全更新 |
| --- | --- |
| 1.0.x | 是 |
| 更早/来源不明的重打包版本 | 否 |

## 从何处获取可信安装包

- 只从本仓库的 **Releases** 页面或按本仓库源码自行构建的安装包进行安装。
- 每个 Release 同时提供 `SHA256SUMS.txt`；下载后请在 PowerShell 中核对：

```powershell
Get-FileHash .\CampusNetDialer-Setup-1.0.0.exe -Algorithm SHA256
```

- 当前安装包没有商业代码签名，因此 SmartScreen 可能提示“未知发布者”。这不等于程序有问题，但**仅对从本仓库获取且哈希匹配的文件**选择“仍要运行”。不要因为“能运行”就信任任何同名文件或第三方网盘转载版。
- 发布前由维护者确认：安装包与源码包不包含任何真实账号、密码、个人路径、令牌、浏览器数据或日志；安装向导的账号页为空，由安装者自行填写。

## 安全设计边界

- 程序只调用 `rasapi32.dll` 的原生 RAS 函数，对所选电话簿条目执行拨号/挂断/状态查询/只读枚举；不发送 HTTP 请求，不包含遥测、远程控制或自动更新。
- 密码由 Windows DPAPI 以 `CurrentUser` 范围加密后存入 `%LOCALAPPDATA%\CampusNetDialer\settings.xml`；本机其他 Windows 用户无法解密。应用日志不记录用户名、密码、凭据。
- 安装向导填写的初始凭据仅在首次安装后暂存到 `HKCU\Software\CampusNetDialer\Bootstrap`，由程序首次启动时转存加密配置并删除；卸载程序也会删除该键。
- 程序不会修改系统代理、DNS、路由、防火墙、VPN 或网络适配器，也不会断开 VPN。
- 下载的压缩包、日志、配置文件不应提交到 Git 仓库；`.gitignore` 已排除 `build/`、`dist/`、日志、测试输出等路径。

## 依赖与构建链

- 应用运行时仅依赖 Windows 自带的 .NET Framework 4.8 与 Windows RAS API；没有 NuGet/npm/pip 运行时依赖。
- 构建工具为 .NET Framework 的 `csc.exe` 与 Inno Setup 7；图标脚本使用 Pillow（仅生成图标时使用）。
- 使用官方渠道获取 Inno Setup，并核对数字签名；本项目构建前不会联网下载任何东西。
- 不把个人账号传入构建参数：`build.ps1` 不接受账号/密码参数，并会在发现遗留的 `installer\secrets.iss` 时拒绝构建。

## 发布检查清单（维护者）

- [ ] `git grep` 与发布物二进制扫描不含真实账号、密码、个人路径、机器名、邮箱、token。
- [ ] 仓库没有 `settings.xml`、`*.log`、`dist/`、`build/`、测试截图中的真实账号、私钥或 `.env`。
- [ ] 安装向导的账号页为空（本次 1.0.0 安全整理版已改为空白，安装者自己填写）。
- [ ] 自动化测试通过；Release 附件仅含干净构建的安装包、`SHA256SUMS.txt`（以及可选的说明文档）。
- [ ] 如果曾发布过含预置凭据的提交或附件：立即删除该 Release/附件、改写或删除旧提交历史，并通知相关用户更换密码；仅在最新提交中删除文件并不足以清除 Git 历史。
