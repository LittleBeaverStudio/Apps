# LittleBeaver Apps · 版本清单

小河狸系列桌面应用的版本检测文件与更新日志。软件启动时读取 `apps/<应用>/version.json` 判断是否有新版本。

## 下载量

![发票助手下载量](https://img.shields.io/github/downloads/LittleBeaverStudio/Apps/invoice-assistant-latest/littlebeaver-invoice-assistant-latest.exe?label=%E5%8F%91%E7%A5%A8%E5%8A%A9%E6%89%8B%E4%B8%8B%E8%BD%BD%E9%87%8F&color=orange)
![财报助手下载量](https://img.shields.io/github/downloads/LittleBeaverStudio/Apps/financial-assistant-latest/littlebeaver-financial-assistant-latest.exe?label=%E8%B4%A2%E6%8A%A5%E5%8A%A9%E6%89%8B%E4%B8%8B%E8%BD%BD%E9%87%8F&color=blue)
![论文助手下载量](https://img.shields.io/github/downloads/LittleBeaverStudio/Apps/thesis-assistant-latest/littlebeaver-thesis-assistant-latest.exe?label=%E8%AE%BA%E6%96%87%E5%8A%A9%E6%89%8B%E4%B8%8B%E8%BD%BD%E9%87%8F&color=green)

计数来自 GitHub Releases 资产的下载次数，软件内一键更新也会计入。Release 网页不显示这个数字，徽章会随 API 数据更新（可能有几分钟缓存）。

## 应用

| 应用 | 版本清单 | 更新日志 | 安装包 |
|---|---|---|---|
| 小河狸发票助手 | [version.json](apps/invoice-assistant/version.json) | [changelog.md](apps/invoice-assistant/changelog.md) | [下载](https://github.com/LittleBeaverStudio/Apps/releases/download/invoice-assistant-latest/littlebeaver-invoice-assistant-latest.exe) |
| 小河狸财报助手 | [version.json](apps/financial-assistant/version.json) | [changelog.md](apps/financial-assistant/changelog.md) | [下载](https://github.com/LittleBeaverStudio/Apps/releases/download/financial-assistant-latest/littlebeaver-financial-assistant-latest.exe) |
| 小河狸论文助手 | [version.json](apps/thesis-assistant/version.json) | [changelog.md](apps/thesis-assistant/changelog.md) | [下载](https://github.com/LittleBeaverStudio/Apps/releases/download/thesis-assistant-latest/littlebeaver-thesis-assistant-latest.exe) |

各应用的 Release 使用固定 tag（`*-assistant-latest`），每次发版只替换资产文件，下载链接保持不变。
