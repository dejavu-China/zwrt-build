# zwrt-build

使用 GitHub Actions 云端编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)（`next` 分支）固件，不占本地资源。

- 每天 **北京时间 03:00**（UTC 19:00，`cron: 0 19 * * *`）自动编译一次
- 机型：`zte_f7015tv3`、`zte_g7615av5`（矩阵并行）
- 插件：`luci-app-fwupdate` / `fwupdate`、`luci-app-prism`、`luci-app-zte-sqm`，含 initramfs 镜像
- 加速：`ccache` + `dl` 双缓存（每个机型各 3G 上限）
- 保留策略：每个机型只保留最近 **3 次** 的 Release（两个机型合计 6 份固件），更旧的 Release 与 tag 在构建结束时自动删除

## Revision 与在线升级

每次构建都会把上游提交数算进 `DISTRIB_REVISION`（形如 `r38965-18b484b`，与上游 `scripts/getver.sh` 的算法一致），因此：

- Release 里除原文件名外，另有一份 `zwrt-<机型>-r<提交数>-<sha>.bin`，是同一个 sysupgrade 镜像的副本
- `luci-app-fwupdate` 只认 `<任意>-r<提交数>-<sha>.bin` 这种文件名，这份副本就是给它用的
- 固件里的 `/etc/config/fwupdate` 已把 `option repo` 指向本仓库，路由器上无需手工填仓库
- 判定规则：revision 里的提交数变大 → 有新固件；提交数相同 → 视为同一版本

## 手动触发

Actions → **Build ZWRT Firmware** → Run workflow。

## 注意

- 公开仓库的 Actions 分钟数不再受免费额度限制。
- `make defconfig` 后工作流会校验 `fwupdate`、`luci-app-fwupdate`、`luci-app-prism`、`luci-app-zte-sqm` 四个包是否都在配置里，缺一个直接失败。
- 两个机型共用本仓库的 `releases/latest`：如果最新 Release 恰好是另一机型的，因为 revision 相同，状态只会显示「已是该版本 / 同版本的不同构建」，不会误推下载。
