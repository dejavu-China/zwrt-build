# zwrt-build

使用 GitHub Actions 云端编译 [fxfall/ZWRT](https://github.com/fxfall/ZWRT)（`next` 分支）固件，不占本地资源。

- 每天 **北京时间 03:00**（UTC 19:00，`cron: 0 19 * * *`）自动编译一次；另有 05:30、09:00 两个补跑时段，由 gate 任务判断当天是否已构建过，已构建则跳过
- 机型：`zte_f7015tv3`、`zte_g7615av5`（矩阵并行）
- 插件：`luci-app-fwupdate` / `fwupdate`、`luci-app-prism`、`luci-app-zte-sqm`，含 initramfs 镜像
- 加速：`ccache` + `dl` 双缓存（每个机型各 3G 上限）
- 发布：两个机型的产物合到**同一个 Release**（tag `zwrt-<日期>-<sha>`），保留最近 **3 个** Release（每份含两机型，合计 6 个固件），更旧的 Release 与 tag 自动删除

## Revision 与在线升级

每次构建都会把上游提交数算进 `DISTRIB_REVISION`（形如 `r38995-dcf957a`，与上游 `scripts/getver.sh` 的算法一致），因此：

- Release 里除原文件名外，另有一份 `zwrt-<机型>-r<提交数>-<sha>.bin`，是同一个 sysupgrade 镜像的副本
- `luci-app-fwupdate` 只认 `<任意>-r<提交数>-<sha>.bin` 这种文件名，这份副本就是给它用的
- 固件里的 `/etc/config/fwupdate` 已把 `option repo` 指向本仓库，路由器上无需手工填仓库
- 判定规则：revision 里的提交数变大 → 有新固件；提交数相同 → 视为同一版本

### 为什么一个 Release 放两个机型

`fwupdate` 查的是 `releases/latest`。如果两个机型各发一个 Release，`latest` 只会是其中一个，另一个机型就永远看不到自己的更新。合成一个 Release 后两边都能正常比版本。

上游 `fwupdate.uc` 选镜像时只看文件名里的 revision，**不看机型**，因此构建时会给它加一层设备过滤（把 `release_image()` 的正则改成 `<机型>-r<提交数>-<sha>.bin`）。上游若改动这段代码，构建会直接失败而不是悄悄退回错误行为。

另外 OTA 镜像是**逐个按固定顺序上传**的（`zte_f7015tv3` 先），这样还没升级到带过滤固件的旧机型，也能取到自己那一份。

## 手动触发

Actions → **Build ZWRT Firmware** → Run workflow。

## 注意

- 公开仓库的 Actions 分钟数不再受免费额度限制。
- `make defconfig` 后工作流会校验 `fwupdate`、`luci-app-fwupdate`、`luci-app-prism`、`luci-app-zte-sqm` 四个包是否都在配置里，缺一个直接失败。
- 单个机型构建失败时，publish 任务仍会用成功那一侧的产物发版，不会整体卡住。

