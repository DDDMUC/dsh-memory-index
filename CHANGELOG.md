# 更新日志 / Changelog

## 中文

**0.1.1** —— 同步上游压缩内核到最新。

`lib/vendor-compact-session.mjs` 是从 `dsh-edit-turn/tools/compact-session.mjs`
复制出来的副本，本版把它从 11 月初的快照同步到最新（+1065 行）。新增内容包括：

- `pruneOffloadTargets` —— 把 `image/offload` 的 targets 裁到「这条记录那一刻」
  的表面节点上，全失效的整条丢掉；
- `image/offload` 的 `data.targets[].seq` 参与重编（小写 `seq` 过去够不着
  `/Seq$/`，重编后停在旧编号，宿主会报 `target seq N is not a current surface node`）；
- `image/offload` 归入 `RELATIONSHIP_TYPES`，不再被 `renumber` 搬到日志最前
  （那里节点栈为空，targets 会被整批判死）；
- `plugin:dsh-edit-turn/patch` 的 `targets[].seq` 同样参与重编；
- 注释里的本机实测痕迹清理。

**本插件只用到这份副本的 `readLogAsync`（读日志），不走 `renumber`**，所以上面
这些改动不影响它的行为；同步是为了让副本与上游一致，避免以后误用。

8 pass / 0 fail。

**0.1.0** —— 第一个版本。

- 规则抽取六类记忆：命令 / 文件 / 链接 / 错误 / 决定 / 待办；不调用模型。
- 索引写在 `~/.dsh/dsh-memory-index/index.json`，可 grep、可供其它插件读取。
- 三条本机只读路由：`/state`、`/search`、`/rebuild`。
- 设置页卡片：类型统计、最近条目、检索、重建。
- 8 条单元测试（抽取 5 + 索引 3）。
