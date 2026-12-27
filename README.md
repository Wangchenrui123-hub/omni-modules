# OMNI · 全球模块总库

面向 Xposed、LSPosed 与 Magisk 的全球模块索引站，当前收录 2171 项。按热度由高至低排列，热度最高者常驻顶部。

## 定位

自建、自托管的模块总库：**索引数据、页面、安装包与说明文档全部保存在本仓库，不连接任何第三方模块商店或索引服务器**。仅收录索引信息，模块版权归各自作者所有。

## 收录范围

| 分支 | 数量 | 说明 |
| --- | ---: | --- |
| Xposed | 1804 | 经典框架仓库、开源组织目录与中文模块 |
| LSPosed | 178 | 新一代框架模块 |
| Magisk | 200 | 系统级刷入模块 |

热度依据 GitHub Star 与官方仓库下载排序综合计算，榜首置顶，其余依次递减。

## 核心能力

- 热度榜首置顶卡与 TOP 100 总榜
- 分支矩阵、搜索、分类筛选、热度 / 名称 / 星标 / 风险排序
- 静态风险评估：按权限层级、来源可验证性与维护状态给出低 / 中 / 高评级与风险标签
- 收藏夹、最近浏览、下载记录、四套液态玻璃主题
- 自有仓库安装包下载，零外部跳转
- 响应式布局：小屏设备、手机、平板与桌面端自适应
- 索引同步与本机安装桥接

## 目录

- `index.html` — 响应式索引站（GitHub Pages 入口，仅内嵌轻量软件包列表与简介）
- `data/catalog.json` — 轻量软件包目录（id、名称、简介、热度、排名、分支、风险、安装包文件名）
- `data/brief/` — 按 Xposed / LSPosed / Magisk 分支的简介分片
- `data/ranking/` — 热度 TOP100、低风险精选、自有安装包榜单
- `data/categories/` — 按分类的轻量索引分片
- `data/meta.ini` — 统计与索引体积元信息
- `config/omni.ini` — 客户端与主程序配置（版本、源、主题、ABI、版本映射）
- `config/categories.ini` / `config/branches.ini` — 分类与分支统计
- `modules.json` — 全量模块索引（含热度、排名、风险评级与安装包文件名）
- `manifest.json` — 版本、时间与统计
- `apk/omni_legacy_api21.apk` — 老系统客户端（Android 5.0–7.1，API 21）
- `apk/omni_modern_api34.apk` — 新系统客户端（Android 8.0+，API 34）
- `apk/omni_modules.apk` — 默认客户端入口（等同老系统版）
- `apk/ABI.md` — 双版本与 CPU 架构（ARM32 / ARM64 / x86 / x86_64）说明
- `modules/` — 托管于本仓库的模块安装包，与索引条目一一绑定
- `GUIDE.md` — 使用说明与风险评估说明
- `CHANGELOG.md` — 版本记录

## 使用

打开本仓库 GitHub Pages，或按系统版本安装对应客户端：老机选 `omni_legacy_api21.apk`，新机选 `omni_modern_api34.apk`。两个版本均为纯 DEX，跨 armeabi-v7a / arm64-v8a / x86 / x86_64 全架构通用。客户端默认读取内嵌的轻量软件包列表与简介，可在设置中同步 `data/catalog.json`。

## 分支

- `gh-pages` — 轻量站点源（仅页面、索引、配置与客户端，供 Pages 快速构建）
- `main` — 完整仓库，含 `modules/` 下全部模块安装包；客户端下载直链指向 `main/modules/`

---

OMNI Global Index · 仅提供索引，不承担第三方模块的安全性背书。
