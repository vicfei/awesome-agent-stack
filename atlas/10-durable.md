# 10 · Durable execution

> Checkpointing, resumption, and workflow state that survives crashes.

| entry | form | status | ★ | 90d commits | last push | governance-adjacent |
|---|---|---|---|---|---|---|
| [LoopX](https://github.com/loopx-project/loopx) | control plane | 🟡 beta | 6864 | 15780 | 2026-12-15 | ✓ |
| [Restate](https://github.com/restatedev/restate) | durable runtime | 🟢 production | 4822 | 770 | 2026-12-15 | ✗ |
| [Temporal](https://github.com/temporalio/temporal) | durable runtime | 🟢 production | 25070 | 661 | 2026-12-15 | ✗ |
| [dapr-agents](https://github.com/dapr/dapr-agents) | framework | 🟡 beta | 783 | 219 | 2026-12-11 | ✗ |

### notes
- **LoopX** — The control plane for 24/7 always-on agents — durable state (goals/requirements/decisions/ownership/evidence) that survives sessions, restarts, and harness changes. *(source-verified 2026-11-19)*
  - Kernel owns durable goal/todo/gate/evidence/quota truth; capabilities are provider-neutral verifiable outcomes; agent runtimes are peers with claims/leases/typed continuation. The most governance-fluent vocabulary in the durable layer (owner/safety/publication gates, authority+evidence on cards) — but evidence lives in mutable state, not tamper-evident chains, and there is no admission ladder. 17k commits of deep engineering; DSH first-class runtime (dsh-loopx-plugin).
  - adopted by: DSH plugin ecosystem, Trendshift
- **Restate** — Lighter-weight durable execution. *(not yet source-verified)*
- **Temporal** — The durable-execution incumbent agents increasingly run on. *(not yet source-verified)*
- **dapr-agents** — Dapr's agent building blocks. *(not yet source-verified)*
