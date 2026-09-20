# todo-jev

**Jev** classifies Todoist tasks — `personal`, `work`, `grocery` — and writes the
result back as a label. Runs entirely on Cloudflare Workers.

Nothing is implemented yet. The design lives in **[PLAN.md](./PLAN.md)**: architecture,
ingestion (webhook + cron reconciler), the classification pipeline, Cloudflare
resource layout, security, testing, and milestones M0–M5.

Start at [§11 Milestones](./PLAN.md#11-milestones) — M0 is the scaffold.

> Note: task content is sent to the Anthropic API for classification. Personal task
> text leaves Cloudflare. See [§9 Security](./PLAN.md#9-security).
