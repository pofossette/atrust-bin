# atrust-bin (Arch Linux Fixed)

基于 AUR `atrust-bin`（Sangfor aTrust `2.5.16.41`）修改的打包脚本，修复了在 Arch Linux / CachyOS 上的以下问题：

1. **避免 `libmmkv.so` 导致 `aTrustTray` 闪退及历史地址无法保存**：
   在 `resources/app/src/service/history_addr.js` 中对所有 Linux 发行版统一走自带 `visitHistory` CLI，不再进程内加载与新版 glibc 不兼容的 `libmmkv.so`。
2. **修复未登录态点击登录无法拉起浏览器**：
   在 `resources/app/src/service/panel_service.js` 中，当 `e.data.addr` 为空时回退使用 `WebDirManager.url`，使 `/passport/v1/public/casLogin?...` 等相对路径正确拼接完整域名后再交给 `shell.openExternal()`。
3. **隔离 `xdg-open` 环境变量污染**：
   安装 `/usr/share/sangfor/aTrust/xdg-open` 包装脚本，在调用系统 `/usr/bin/xdg-open` 前清理 `LD_LIBRARY_PATH`、`LD_PRELOAD`、`ELECTRON_*`、`NODE_ENV`，避免系统浏览器（如 Firefox）加载 aTrust 自带旧版库崩溃。
4. **禁用内置 GMProxy 插件（`noProxy`）**：
   安装 `/usr/share/sangfor/.aTrust/var/conf/noProxy` 空标志文件，显式跳过 `aTrustSSLProxy.node`，防止其加载导致托盘段错误。
5. **预设合法 `lang` 配置（`localConfig.json`）**：
   安装 `/usr/share/sangfor/.aTrust/var/conf/localConfig.json`（`{"lang":"zh-CN"}`），避免 `linuxHelper -ge LANG` 失败导致 SSO 请求携带空 `lang=` 而返回 `422 invalid_param in query`。

## 构建与安装

```bash
makepkg -si
```
