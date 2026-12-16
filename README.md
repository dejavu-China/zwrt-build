# zwrt-build

使用 GitHub Actions 云端编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)（`next` 分支）固件，不占本地资源。

- 每两天自动编译一次：**北京时间 03:00**（UTC 19:00，`cron: 0 19 */2 * *`）
- 机型：`zte_f7015tv3`、`zte_g7615av5`（矩阵并行）
- 插件：`luci-app-fwupdate` / `fwupdate`、`luci-app-prism`、`luci-app-flowproxy`、`luci-app-zte-sqm`，含 initramfs 镜像
- 产物发布到本仓库 Releases：`zwrt-<机型>-<北京时间日期>-<源码 sha>`
- 加速：`ccache` + `dl` 双缓存（每个机型各 3G 上限）

## 手动触发

Actions → **Build ZWRT Firmware** → Run workflow。

## 注意

- 本仓库为私有仓库，Actions 免费分钟数为 2000 分钟/月；两个机型每日各跑一次会消耗分钟数。
- `fwupdate` 的在线升级通过 `https://api.github.com/repos/<repo>/releases/latest` 查询，不带认证 token，私有仓库的该接口需要认证（404）。如需在路由器上使用在线升级，需要把 Releases 放到公开仓库，或自行配置可访问的 `api_url`。
