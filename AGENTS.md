# 仓规则（2026-11-30 jc 定）

## PR 目标仓——红线

**本仓是 fork。上游 hxblue/agent-autoloop-console 不是我们的仓，PR 一律禁投上游。**

- PR 只许开向 **`jsonpang/agent-autoloop-console`**（我们的 fork）
- `gh pr create` 必须显式 `--repo jsonpang/agent-autoloop-console`——gh 在 fork 里默认往父仓开，已发生事故（PR #1 误投 hxblue，已关闭）
- remote 构成：`origin`=jsonpang（fetch+push），`upstream`=hxblue（仅 fetch 同步用，push 已禁）
- 误投上游的 PR 立即关闭并重开到 fork

## 项目性质

agent-autoloop 中台的本机网页工作台，独立项目，只经中台 HTTP 接口工作，不改中台代码。
结构/用法见 README.md。
