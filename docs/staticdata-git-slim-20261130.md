# staticdata 备份仓 .git 瘦身记录(2026-11-30)

> 执行人: implementer agent | 用户授权: 2026-11-30「现在就开始,今天收尾」| 状态: 已完成并逐项验证

## 一、结论与前后体积

| 副本 | 瘦身前 | 瘦身后 | 说明 |
|---|---|---|---|
| GitHub 远端 `xp13465/trade-data-signal-staticdata` | 5,454,052 KB(≈5.2 GB) | 50,001 KB(≈50 MB) | GitHub API `size` 字段,约 109 倍缩减 |
| 云上生产 `/home/ubuntu/code/trade-data-signal-staticdata` (.git) | 2.0 GB | 65 MB | 工作树不动,HEAD 跟随新历史 |
| 本机镜像 `/Users/linhuichen/code/trade-data-signal-staticdata` (.git) | 6.6 GB(陈旧部分克隆,含历史垃圾) | 59 MB | 重新 clone 新历史 |
| 本机旧副本 `...-old-20260926` | 8.3 GB | 已删除 | 保留决策原定 2026-10-30 到期;独有 commit 有 bundle 备份 |

瘦身后仓库: 7,504 个提交 / 49,239 个对象 / 49 MB 单 pack。

## 二、方法(可复现)

1. **补齐完整历史**: 本机镜像用 `git fetch origin main`(去掉 partial clone filter)拉全 2026-08-08 → 2026-11-30 全部 7,809 个提交与 blob;核对 `git log --all --raw` 引用的对象零缺失。云上副本是 2026-09-12 起的浅克隆,不能单独作为历史来源。
2. **分析历史体量**: 全历史 31,695 个路径 / 158.7 GB 逻辑 blob(压缩后约 1.9 GB)。大头是每日重复提交的全量数据 JSON(`data/signal_kelly_trades.json` 24.5 GB 逻辑、`data/overview.json` 6.9 GB 等)。
3. **剔除规则**(`git filter-repo --invert-paths --paths-from-file`):
   - 当前 HEAD 已不跟踪的路径 **全部剔除**(31,245 个)——它们只占空间,当前状态在 HEAD 里也没有;
   - HEAD 仍跟踪、且历史累计体积 ≥ 10 MB 的路径剔除历史(71 个)。合计剔除 31,316 个路径的历史,保留 379 个**小文件**的差异历史。
4. **保留当前快照**: filter-repo 后,把当前 HEAD 的 67 个大文件(`git archive` 预存)原样恢复并提交。校验方式 = **树哈希逐位对比**:瘦身后提交的 tree 与瘦身前远端 HEAD 的 tree 完全一致(`7c6c4bbb…`,对应 15:41 数据快照),即工作树内容零差异。
5. **强制推送**: `git push --force origin main` + 标签 `db-archive-2026-08-10` 一并重写推送。

## 三、验证证据(逐项)

| # | 项目 | 结果 |
|---|---|---|
| 1 | 瘦身后 tree == 瘦身前 tree | PASS(`7c6c4bbb…` 双端一致) |
| 2 | 抽样文件 md5 云端/本机 | PASS(README.md / manifest.json / data/overview.json 一致) |
| 3 | 从远端重新 clone | PASS(本机镜像即新 clone,HEAD 与远端一致、工作区干净) |
| 4 | 云上切换后 `git fsck --connectivity-only` | PASS(无缺对象) |
| 5 | 远端 size 字段 | 5,454,052 KB → 50,001 KB |
| 6 | 新历史 bundle 实测可恢复 | PASS(`new-history.bundle` 克隆后 HEAD/树一致) |
| 7 | 旧副本独有 commit | `a2a57a0a`(2026-09-26 未推送的 manual-closeout)在 `~/staticdata-mirror-archive-20260926/local-unique-a2a57a0a0c.bundle`,`git bundle verify` PASS,依赖 commit `2532538017` 在归档仓中存在 |

## 四、恢复路径

- **当前数据(HEAD)**: `git clone git@github.com:xp13465/trade-data-signal-staticdata.git`
- **新历史(瘦身后完整历史)**: 同远端;另有 `~/staticdata-slim-20261130/new-history.bundle`
- **瘦身前完整历史(归档,含全部大 blob)**: `/Users/linhuichen/code/trade-data-signal-staticdata-archive-20261130`(7.2 GB,完整仓库,可 clone)
- **云上**旧对象**: `/home/ubuntu/staticdata-slim-20261130/prod-git-snapshot`(仅 09-12 起部分,作过渡快照)** 与 `old-packs/`

## 五、后续注意

1. 本仓今后只为「小文件」保留逐日差异历史;大 JSON 只保留当前版本(历史版本靠 R2 私有桶 `large-json/` 与各层备份)。
2. 云端 `staticdata_sync.sh` / `staticdata_backup_async.sh` 行为不变(仍按 .gitignore + 大 JSON 守卫提交)。
3. 归档目录确认无用后可删(删除同样遵守「先备份再删」)。