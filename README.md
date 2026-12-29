# Finance

Finance 是一个面向个人日常记账和财务回顾的 Windows 免安装程序。

将收入、支出和余额记录保存在本地 Excel 文件中，同时提供查询、管理、统计图表和数据备份功能。

产品主页：[finance.oakun.cn](https://finance.oakun.cn/) —— 提供 Windows / Android 下载入口，网页版可直接在线使用（[finance.oakun.cn/app/](https://finance.oakun.cn/app/)）。

## 界面预览

![Finance 数据录入与财务概览](images/data-entry.png)

> 截图中的金额、分类和日期均为演示数据。

## 主要功能

- **数据录入**：支持单条录入和快捷批量录入；批量模式可用空格或中英文逗号分隔参数、换行或中英文分号分隔记录，并可用“分类：”前缀为每条记录指定分类。
- **余额管理**：查看、校准和回顾每日余额。
- **数据查询**：集中查看收支记录，便于筛选和检查。
- **收支管理**：分别管理收入和支出数据。可直接双击表格单元格编辑日期、分类、事由、金额和备注，完成编辑后自动写回 Excel；同时支持删除和导出。
- **分类管理**：PC 端提供独立页面；连接云端后可重命名、合并或删除收入/支出分类。删除分类只把原记录归入“其他”，不会删除交易或改变金额和余额。
- **财务可视化**：提供记账日历、收支趋势、分类排行、分类分析、年度收支热图和余额趋势。
- **数据管理**：历史备份随数据文件保存并按数量轮换；还可在另一目录维护一个最新副本，支持迁移、手动备份和恢复。
- **本地存储**：程序只读写用户指定的 Excel 文件，不主动上传财务数据；若选择 OneDrive 等同步目录，则由相应同步软件处理。
- **软件更新**：状态栏提供常驻“检查更新”入口，发现新版本后高亮提示并展示可滚动的更新内容；按设置的频率核对 GitHub 最新发布文件，可在程序内下载、查看进度、取消，并经 SHA-256 校验后自动替换和重启。无网络或更新失败时继续使用旧版。

## 功能截图

### 数据查询

可按日期、类型、分类和关键词查询收支记录，并查看合计、净收支和当前余额。

![Finance 数据查询](images/data-query.png)

### 支出管理

表格不只用于查看：**双击任意可编辑单元格，即可直接修改记录并写回 Excel**。收入管理页面的操作方式相同。

![Finance 支出管理与表格直接编辑](images/expense-management.png)

### 财务可视化

| 收支趋势 | 分类排行 |
| --- | --- |
| ![收支趋势](images/visual-income-expense-trend.png) | ![分类排行](images/visual-category-ranking.png) |

| 分类分析 | 收支热图 |
| --- | --- |
| ![分类分析](images/visual-category-analysis.png) | ![收支热图](images/visual-income-expense-heatmap.png) |

**余额趋势**

![余额趋势](images/visual-balance-trend.png)

## 下载与使用

1. 进入 [Finance 最新版发布页](https://github.com/OAKun/Finance/releases/latest)。
2. 下载 `Finance.exe`。
3. 将程序放在桌面、用户文档或其他具有写入权限的普通文件夹中。
4. 双击运行。首次启动会在程序目录自动生成 `user.config`，并打开“数据与备份”窗口供用户设置数据文件位置。

适用于 Windows 64 位环境，无需安装 Python 或其他运行库。

首次通过浏览器下载时，如果 Edge 或 Windows 提示“Microsoft Defender SmartScreen 无法验证此文件是否安全”，通常是因为本软件未进行代码签名且下载量较少。程序内自动更新不经过浏览器，但 Windows Defender 仍可能扫描下载或启动的 EXE；遇到拦截时 Finance 会放弃更新并保留或恢复旧版。

每次更新的具体内容请查看 [Finance Releases](https://github.com/OAKun/Finance/releases)。

### 中国大陆下载镜像（CNB）

发布脚本支持将同一批 `Finance.exe`、`Finance.apk`、更新清单和校验文件同步到
CNB Release。**CNB 是国内首选更新源，GitHub 只是同一发布地址的次选备份**——
GitHub 对国内用户（无代理）经常不可达，CNB 才是国内主通道。配置 CNB 后，
主页与 Android 更新检查按"CNB 优先、GitHub 兜底"的顺序读取；未配置时保持
GitHub-only 行为。

Android 侧特别注意：`assembleRelease` **必须**带
`-PcnbRepoSlug=oakun/Finance`，漏传会导致 APK 只剩 GitHub 源、国内用户
"检查更新"全部失败（2026-09-05 事故，勿再犯）。

发布脚本默认目标为 `oakun/Finance`。令牌可以放在发布机环境变量中，或写入
`release/cnb-token.local`（本地令牌文件，会被自动排除，不要提交或上传）：

```powershell
$env:CNB_REPO_SLUG = "组织/仓库"
$env:CNB_TOKEN = "你的 CNB 访问令牌"
py publish_github.py
```

发布前核对 `publish_github.py` 底部的 `update_android` 配置：仅发布 PC 时为 `False`，
保留并校验原 `Finance.apk` 与 `Finance-android.json`；发布 Android 新包时为 `True`，
先完成 APK 内部版本、签名、哈希及既有发布政策要求。两种模式均使用同一固定发布脚本，
重建 CNB/GitHub 的 `latest`，保持既有附件名和下载路径。

当前 CNB 仓库路径为 `oakun/Finance`，首次发布前需先在 CNB 初始化 `main` 分支；
默认下载地址为：
`https://cnb.cool/<组织>/<仓库>/-/releases/latest/download/<文件名>`。

## Android 版

当前同步版本：Android 1.1.13（versionCode 24），在线及 APK 内置网页 1.2.8；Windows PC 包于 2026-12-29 更新，新增状态栏常驻更新入口和可滚动版本说明弹窗。

Android 版是同一 Finance 账本的手机入口：轻量原生壳内置网页界面，使用国内 CloudBase 数据通道；登录、记账、统计与电脑端使用同一账号和数据，正式账本仍由电脑端统一提交。

1. 进入 [Finance 最新版发布页](https://github.com/OAKun/Finance/releases/latest)。
2. 下载 `Finance.apk` 并安装；系统询问时允许"安装未知应用"。
3. 打开 Finance，使用已有账号登录即可。

Android 壳内置自动更新：启动时会核对最新版本清单，发现新版后提示下载，经 SHA-256 校验后拉起系统安装器。APK 内置网页变化也需要更新 APK；在线网页更新只作用于浏览器或手动切换的在线入口。

线上发布只维护一个 APK 附件，名称固定为 `Finance.apk`，不带版本号。
App 的更新清单与 APK 下载路径保持固定；版本号和校验值记录在更新清单中。
不得为排查升级故障另发带版本号的 APK 附件或擅自修改更新路径。

发布前必须检查 APK 实际内部版本、版本码和原签名；上传 APK 后再上传更新清单，并从 CNB、GitHub 固定地址下载核对哈希。更新使用 Android 独立安装会话，缓存与会话内文件名统一为 `Finance.apk`，不得回退到共享文件链接的交接方式。

发布文件正确与手机安装成功须分别验证。未完成手机实机检查时，应明确记录待验证，不能用电脑下载检查代替实机结果；旧版更新器只有安装新版后才会改变。

## 数据与配置

- 默认数据文件名为 `finance_records.xlsx`。
- “数据与备份”可修改数据位置、迁移数据、设置历史备份数量，并按需启用额外最新副本。
- “参数设置”可修改界面字号、自动更新检查频率，也可手动检查更新。
- 历史备份始终位于当前数据目录；额外目录只保留一个最新副本，关闭后不会删除已有文件。
- 自动更新只替换 `Finance.exe`；手动更换新版时也请保留原有 `user.config` 和数据文件。
- 不建议将程序放在可能需要管理员权限的 `Program Files` 目录。
