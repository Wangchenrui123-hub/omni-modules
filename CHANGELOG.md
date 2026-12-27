# 版本记录

## v3.0

- 客户端拆分老系统与新系统双版本：`omni_legacy_api21.apk`（API 21，Android 5.0–7.1）与 `omni_modern_api34.apk`（API 34，Android 8.0+）
- 双版本均完成 JAR v1 + APK Signature Scheme v2 双签名，摘要与 RSA 签名验证通过
- 纯 DEX 实现，单包覆盖 armeabi-v7a（32 位 ARM）、arm64-v8a（64 位 ARM64）、x86（32 位）、x86_64（64 位），附 `apk/ABI.md`
- 批量将可下载模块安装包收录进自有仓库 `modules/`，索引条目与仓库内安装包一一绑定，继续零外链

## v2.2

- 品牌更名为 OMNI · 全球模块总库，仓库更名为 omni-modules
- 全部索引、页面、安装包与说明文档托管于自有 GitHub 仓库，移除所有外部链接与第三方请求
- 新增静态风险评估（低 / 中 / 高、分值、风险标签），支持风险筛选与风险排序
- 新增已校验、低风险分支入口，统计栏补充风险与校验数量
- 响应式适配小屏设备（≤359px）、手机、平板与桌面端（≥900px）及横屏
- 新增 GUIDE.md、CHANGELOG.md，更新 README.md
- 索引源与安装包下载统一走 GitHub Pages，避开 raw 域名解析缓慢问题

## v2.1

- 收录 2171 项模块（Xposed 1804 / LSPosed 178 / Magisk 200）
- 热度严格降序，榜首置顶，TOP 100 总榜
- 四套液态玻璃主题、分支矩阵、收藏/最近/下载记录、设置与原生命令桥接
