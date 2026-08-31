# Alert receivers — what is done, and what needs you

Routing is complete and proven. **Delivery is not configured**, because it needs
credentials that must not be invented.

This document is the whole decision surface. Everything else about alerting —
routes, matchers, grouping, timings, severity, environment separation, inhibition
— is live in [`../../stack/config/alertmanager/alertmanager.yml`](../../stack/config/alertmanager/alertmanager.yml)
and needs nothing from you.

## What routing already does

Verified with `amtool config routes test`, not by reading the file:

| Alert class | Receiver |
| --- | --- |
| `Watchdog` | `watchdog` |
| `environment=prod` + `critical` | `prod-critical` |
| `environment=prod` + other | `prod-warning` |
| `environment=infra` + `critical` | `infra-critical` |
| `environment=infra` + other | `infra-warning` |
| `environment=dev` + anything | `dev` |
| `severity=info` or `none` | `silent-info` |
| `environment=landing` | `silent-info` |
| no `environment` label | `default-unrouted` |

All eight receivers exist as no-ops. Alerts route correctly and are visible in the
Alertmanager UI and in Grafana; nothing is sent anywhere.

## Decision 1 — the notification channel

Pick one. Both have their configuration written out and commented in
`alertmanager.yml`, directly under the receiver it belongs to.

### Option A — email via AWS SES

`boe_app` already has `release_manager/aws_ses/`, so the account side may exist.

Needed from you:

| Item | Notes |
| --- | --- |
| SES SMTP username | Not your AWS access key — SES issues separate SMTP credentials |
| SES SMTP password | Will be stored in `monitor_service/.env`, never in shipped config |
| SES region endpoint | e.g. `email-smtp.ap-south-1.amazonaws.com:587` |
| Verified `from` address | SES requires domain or address verification |
| Destination address | Where alerts should land |

Also confirm the SES account is out of sandbox mode, or it can only send to
verified addresses.

### Option B — Telegram

Lower friction: no domain verification, no SMTP, and it reaches a phone without an
app install.

Needed from you:

| Item | How to get it |
| --- | --- |
| Bot token | Message `@BotFather`, `/newbot` |
| Chat ID | Add the bot to the group, then read `getUpdates`. Group IDs are negative |

I would default to Telegram for `prod-critical` and email for the quieter
receivers, if you want both.

## Decision 2 — the dead-man switch

This is the gap the stack cannot close by itself, and it is worth understanding
rather than skipping.

Prometheus cannot alert on its own death — a dead Prometheus evaluates no rules.
The `Watchdog` rule handles this by firing **permanently, on purpose**, and routing
to the `watchdog` receiver every 60 seconds. Its steady arrival is the proof of
life; its *absence* is the signal.

That only works if something outside this host is watching for silence. A normal
email or chat receiver is the wrong tool — it would deliver a message every minute
forever and prove nothing.

Needed from you: **one heartbeat URL** from any of these:

- [Healthchecks.io](https://healthchecks.io) — has a free tier, self-hostable
- Dead Man's Snitch
- Better Stack heartbeats

Create a check with a 5-minute grace period and give me the ping URL. It goes into
`.env`, not the shipped config.

Until then: total failure of Prometheus, or of the host, is undetectable from
outside. Every other failure mode is covered.

## Decision 3 — nginx basic auth in front of Grafana

**Done.** Enabled in `nginx/grafana-location.conf` on both the `/grafana/` and
`/grafana/api/live/` locations. The credential file is `/etc/nginx/.htpasswd`,
created on the host and never tracked. Grafana's own login remains required and the
tailnet guard is unchanged, so there are now three independent layers.

## What I will do once you answer

1. Wire the receiver in `alertmanager.yml` using a `*_file` secret reference.
2. Add the secret to `monitor_service/.env` and mount it — never in shipped config.
3. Point `prod-critical` at it, and the rest per your preference.
4. Prove delivery end to end with `amtool alert add`, so a real notification
   arrives rather than being assumed.
5. Add Alertmanager silences for the three intentionally-absent targets if any
   remain noisy — though `deploy_state="planned"` should already keep them off the
   notifying paths.

## What must not happen

Do not put a token or password directly in `alertmanager.yml`. It is tracked in git
and world-readable in the repository. Every commented example uses either a
`*_file` option or an environment reference for exactly that reason.
