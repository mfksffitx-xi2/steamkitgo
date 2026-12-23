# 入口脚本单请求修复记录（2026-12-20）

## 1. 范围与结论

- 用户授权：修复 `irm steamkitgo.com | iex` / `irm 8.154.20.167 | iex` 的二段脚本下载，同步香港副本和过期维护文档。
- 实际执行：20:25–20:31（Asia/Shanghai）完成构建、首轮自检修正 UAC URL、预检、HZ 3 处、HK 9 处、`F:\kk` 3 处同步及公网回读。
- 未触碰：`cdkExchange`、`checkCDK`、`getSetAppticket`、`getTicket`、扣费、绑定、`entitlement`、票证、R010 授权判断、发卡逻辑、`steams.zip` 及其五源。
- 结论：入口现在一次 HTTP 请求返回完整自包含安装脚本，在本机选语言后直接执行；旧的“主域 → 杭州语言脚本 / 英文 → 中文 WebClient 二跳”已移除。

## 2. 构建前冻结

| 对象 | 构建前大小 / SHA256 |
|---|---|
| 主域根入口 `a` | 10,566B / `dd47620e674eee78b795fc4719ac7423c6b47d65ffb43d60f743e4be531200d2` |
| 杭州根入口 `a` | 11,774B / `3f40ed515dea949804e4ee7ef35d6733ff8edc28b5ee7173a61c12c29675eeb3` |
| `steam_zh.ps1`（17:08 热修源） | 60,806B / `1e93a3ea46f54778e8e89b0a38ed841a9eec9a6b5977c62a975330e24b217dfb`，带 UTF-8 BOM |
| `steam_en.ps1`（17:08 热修源） | 61,727B / `ae1e7b7a84b9622b965ac69aec2fd799e2eccf18765a81a44e9e62cf35324d58`，带 UTF-8 BOM |
| HK `/www/kk/2202/public/scripts/` | 三份仍是旧 10,566 / 59,025 / 59,946 副本，与公开目录不一致 |

本地备份：`backup\`、`backup_fkk\`。远端备份：HZ `/root/skg_entry_single_20261220/backup_hz/before.tar.gz`；HK `/root/skg_entry_single_20261220/backup_hk/before.tar.gz`，并保存 `SHA256SUMS.before/.clean`。

## 3. 修改内容

1. **`steam_zh.ps1`**：仅去 UTF-8 BOM，并把非管理员 UAC 重入地址从 `http://8.154.20.167/a?v=35-libcache12` 改为 `http://8.154.20.167/steam_zh.ps1?lang=zh`，直接取本语言完整脚本。重入 URL 特意不带 `&v=`，避免嵌进 `powershell -Command "... irm URL | iex"` 时 `&` 被解析成运算符；已用 PS5.1 解析器确认两条重入命令错误数均为 0。其余安装逻辑逐行保持。
2. **`steam_en.ps1`**：去 BOM；删除文件开头“中文系统则用 WebClient 取 `steam_zh.ps1`”的整段重定向；UAC 重入改为 `http://8.154.20.167/steam_en.ps1?lang=en`。其余安装逻辑保持。
3. **`a` / `steam_auto.ps1`**：新的自包含自动语言根入口。顶部按 `CurrentUICulture`、系统区域、Steam `Language`、家庭位置在本地判断语言；`if` 分支内完整包含上述 zh 安装脚本，`else` 分支完整包含 en 安装脚本。一次请求响应即含全部代码，无二段 WebClient 下载、无 `Language bootstrap failed` 分支。
4. **同步范围**：HZ `/usr/share/nginx/html/{a,steam_zh.ps1,steam_en.ps1}`；HK `/usr/share/nginx/html/`、`/www/kk/2202/public/`、`/www/kk/2202/public/scripts/{steam_auto.ps1,steam_zh.ps1,steam_en.ps1}` 共 9 处；`F:\kk\{a,steam_zh.ps1,steam_en.ps1}`。`dispatch.php` 逻辑未改，仍按 PowerShell UA / `?lang` 返回完整文件。

## 4. 最终产物

三份均 UTF-8 无 BOM，Windows PowerShell `5.1.26100.10248` AST 错误 0：

| 产物 | 字节数 | SHA256 |
|---|---:|---|
| `built\a`（亦 `steam_auto.ps1`） | 122,206 | `4a412a95803e422654e690ac701728607920e615e8806e5f7fff28c905b4085e` |
| `built\steam_zh.ps1` | 60,806 | `52e8a73b0cf4d335c65bb74606723fe214e64bd982efb633aad2b3bd22643f72` |
| `built\steam_en.ps1` | 60,615 | `ca7c78f1d0111431eae54f6b0d9ca18999efa01a39d14e2d34576ab5f2bc6e12` |

校验断言：三份均无 `Language bootstrap failed`、无 `$__kkZhScript`、无 `DownloadString(...steam_zh/en.ps1)` 入口二跳；`a` 内两条 UAC 地址分别指向对应语言杭州完整脚本；`a` 第 114 行中文、1236 行英文；`steam_zh.ps1`/`steam_en.ps1` 第 99 行各自对应自己的杭州完整脚本。期间发现首版 UAC URL 带 `&v=` 在二次命令字符串中会解析报错，已改为无 `&` 的地址、重建并重新覆盖部署；最终产物是修正后的上述哈希。

## 5. 公网回读（20:29，PowerShell UA）

| 路径 | HTTP | 字节 | SHA256 / 结果 |
|---|---:|---:|---|
| `https://steamkitgo.com/` | 200 | 122,206 | `4a412a95…` / 无 BOM |
| `https://steamkitgo.com/?lang=auto` | 200 | 122,206 | `4a412a95…` |
| `https://steamkitgo.com/?lang=zh` | 200 | 60,806 | `52e8a73b…` |
| `https://steamkitgo.com/?lang=en` | 200 | 60,615 | `ca7c78f1…` |
| `https://steamkitgo.com/steam_zh.ps1?v=35-libcache12` | 200 | 60,806 | `52e8a73b…` |
| `https://steamkitgo.com/steam_en.ps1?v=35-libcache12` | 200 | 60,615 | `ca7c78f1…` |
| `http://8.154.20.167/` | 200 | 122,206 | `4a412a95…` / 无 BOM |
| `http://8.154.20.167/a?v=35-libcache12` | 200 | 122,206 | `4a412a95…` |
| `http://8.154.20.167/steam_zh.ps1?...` | 200 | 60,806 | `52e8a73b…` |
| `http://8.154.20.167/steam_en.ps1?...` | 200 | 60,615 | `ca7c78f1…` |
| 浏览器 UA 访问主域 | 302 | — | 仍跳 `https://store.steampowered.com/`，不下发脚本 |

Windows PowerShell 5.1 实际 `Invoke-RestMethod`：主域根与杭州根均返回完整脚本，字符串长度 120,258、AST 错误 0；主域 `?lang=zh`/`?lang=en` 分别 59,552 / 59,925 字符、AST 错误 0；杭州两语言完整脚本及主域两语言完整脚本经 `WebClient` 拉取均为 59,552 / 59,925 字符。最终版 `WebClient` 对主域/杭州、默认代理/直连全部直接返回完整脚本，不再有二跳失败。

## 6. 部署后核对

- HZ 3/3、HK 9/9 个目标文件 `sha256sum` 均与暂存 `SHA256SUMS` 一致；`cmp -s` 全通过；属主/权限保留为 `644 root:root`。
- HK Nginx、PHP-FPM、MySQL、Redis、Cloudflare 隧道均 active，隧道 `/ready` 返回 200；HZ Nginx active（HZ 仅静态站，其余服务不承担运行角色）。
- `F:\kk\a`、`steam_zh.ps1`、`steam_en.ps1` 哈希与构建产物一致；旧件在 `backup_fkk\`。
- `steams.zip` 与三份语言文档内的下载校验值保持 `3,532,698B / 069abe8a3161611efb44999de36c8d9506372024adecdb1366757bb05a4e4188`；五源顺序未改。

## 7. 已更新文档

- `指令\00-当前铁律.md`：顶部新增单请求入口现行口径，旧入口哈希标明已被覆盖；R010 热修条改为脚本哈希以新口径为准。
- `指令\HANDOVER_指令与线上下载源.md`：更新玩家入口、ZIP 下载源表、入口机制、故障定位；V37/V38 发布条目改标历史追溯。
- `指令\入口脚本功能维护地图_20261219.md`：整篇重写为当前 V35 回滚 + 单请求入口的模块地图、指纹、部署、验证与回滚说明。
- `指令\README.md`：当前结论置顶单请求修复，旧 V38/V37 线上描述改为历史。

## 8. 回滚

同目录备份可直接恢复旧入口三份与旧 HK 副本。远端回滚解压：

```bash
# HZ
tar -xzf /root/skg_entry_single_20261220/backup_hz/before.tar.gz -C /
# HK
tar -xzf /root/skg_entry_single_20261220/backup_hk/before.tar.gz -C /
```

回滚只恢复入口脚本，不影响 ZIP、数据库、卡密或激活状态。回滚后需重新逐路回读旧大小/哈希。
