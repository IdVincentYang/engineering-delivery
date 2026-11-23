# Engineering Delivery

组织有明确交接关系的工程任务，覆盖设计、实现、评审与交付。入口是 [SKILL.md](skills/engineering-delivery/SKILL.md)，配套参考和模板分别位于 `references/` 和 `assets/`。

## 安装到 Codex

```sh
DISABLE_TELEMETRY=1 npx skills add git@github.com:IdVincentYang/engineering-delivery.git \
  --skill engineering-delivery -g -a codex
```

如果已经有本地检出，也可以用 `.` 替换仓库 URL，在仓库根目录执行。安装后，在 Codex 中用 `$engineering-delivery` 调用。

## 来源

从 `yt-dls` 的 `.agents/skills/engineering-delivery/` 迁出。该目录在 `yt-dls` 的最后一次变更提交为 `bd18f6c89c8a88a541d9a16d89d52e6aafc9a6a1`，最初来自 FlClash 的 `security/android` 分支提交 `d59f93b3f4f60cbd8202ae6d2a3e7b2a889cda9b`。迁移保留了全部 12 个 skill 文件。
