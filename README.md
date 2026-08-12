# Spend CY cron pinger (public)

Lightweight public repo — GitHub scheduled workflows run reliably here.

Dispatches `daily-sync` to [`spend-cy-cron`](https://github.com/ioannissocratous-dotcom/spend-cy-cron)
if today's dashboard is not yet on https://spend-cy.boltable.eu.

Schedule (weekdays): **09:00** and **10:30 Cyprus**.

## Secret

| Secret | Purpose |
|---|---|
| `DISPATCH_PAT` | GitHub PAT with `repo` scope to dispatch the private worker |
