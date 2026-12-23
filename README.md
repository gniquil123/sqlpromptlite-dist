# sqlpromptlite-dist

SqlPromptLite 的**公开发布仓**：只有编译产物，没有源码。

源码仓库和它的 Release 页面是私有的，而插件检查更新时是匿名读取的——GitHub 对私有 Release 的附件
只给已登录的用户——所以安装包和更新清单单独放在这个公开仓库里，插件本身不带任何 Token。

## 里面有什么

每个版本的 Release（tag `vX.Y.Z`）带两个附件：

| 文件 | 用途 |
|---|---|
| `SqlPromptLite.Ssms.vsix` | SSMS 22 插件安装包 |
| `latest.json` | 更新清单：版本、发布日期、更新说明、下载地址、SHA-256、大小 |

最新一版清单的固定地址（匿名可读）：

```
https://github.com/gniquil123/sqlpromptlite-dist/releases/latest/download/latest.json
```

清单格式：

```json
{ "version": "1.10.0.0", "publishedAt": "2026-12-23", "notes": "…",
  "package": { "url": "https://…/SqlPromptLite.Ssms.vsix", "sha256": "…", "size": 2049705 } }
```

## 手动安装

从最新 Release 下载 `SqlPromptLite.Ssms.vsix`，解包到
`C:\Program Files\Microsoft SQL Server Management Studio 22\Release\Common7\IDE\Extensions\SqlPromptLite\`，
然后重启 SSMS（需要管理员）。

## 插件是怎么更新的

1. SSMS 启动约 20 秒后，插件读上面的 `latest.json`。
2. 有比当前运行版本更新的版本时提示：现在升级 / 跳过此版本 / 以后再说。
3. 选「现在升级」：下载安装包，核对大小、SHA-256 和包内版本号，等 SSMS 关闭后自动替换。

下载只走 https；清单和安装包对不上就不装。

## 说明

本仓库只放产物，不放源码。产物按「现状」提供；仓库内容与产物采用 MITNC-1.0（MIT + NO CLAUDE）许可，见 [LICENSE](LICENSE)。
