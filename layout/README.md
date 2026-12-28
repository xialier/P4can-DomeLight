# 壳界面布局文件

混合壳 App 启动时比对本目录 `layout.json` 的 version 与本机缓存，
不一致才下载 `dashboard.html`，SHA256 校验通过后缓存并无感重载；
拉不到/校验失败继续用内置或已缓存布局。

更新布局只需改 `dashboard.html`、重算 sha256、 bump `layout.json` 的
version 后提交到 GitHub 仓库 main 分支 `layout/` 目录，用户不用装新 APK。
