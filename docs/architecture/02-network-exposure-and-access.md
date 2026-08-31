# Network exposure and access

The governing rule: **Grafana is the only monitoring service that may be reachable
through nginx.** Everything else is loopback or internal.

## What is bound where

Every published port binds to `127.0.0.1`, never `0.0.0.0`:

```yaml
prometheus:        "127.0.0.1:${PROMETHEUS_PORT}:9090"
grafana:           "127.0.0.1:${GRAFANA_PORT}:3000"
alertmanager:      "127.0.0.1:${ALERTMANAGER_PORT}:9093"
blackbox_exporter: "127.0.0.1:${BLACKBOX_PORT}:9115"
```

`node_exporter`, `cadvisor` and both Postgres exporters publish nothing at all;
Prometheus reaches them over the `monitor` network by service name.

The three loopback bindings besides Grafana exist for `curl` debugging from an SSH
session. They are not proxied and must not be.

## Must never be publicly reachable

```
Prometheus
Alertmanager (API included)
cAdvisor
node_exporter
Postgres exporters
```

Prometheus in particular is an unauthenticated read model of the whole estate.
Exposing it leaks infrastructure topology, database internals and, once
application metrics are richer, business signal.

## Reaching Grafana

Grafana is served on the tailnet, over real HTTPS:

```
https://beonedge-vps.tail4ea2bc.ts.net/grafana/
```

with a memorable alias that 301-redirects to it:

```
http://monitor.boe.app.internal/   →   https://beonedge-vps.tail4ea2bc.ts.net/grafana/
```

The SSH tunnel still works and needs no nginx at all, which makes it the fallback
when the proxy is what you are debugging:

```bash
ssh -L 3000:127.0.0.1:47434 beonedge
# then open http://localhost:3000
```

### Why a sub-path on the MagicDNS name, and not `monitor.boe.app.internal` directly

`.internal` is ICANN-reserved for private use, so no public CA will ever issue a
certificate for it. Serving Grafana on that name as its own origin means either
plain HTTP — a login password in cleartext, on the same `:80` where the
Cloudflare Tunnel terminates — or a private CA installed on every operator
device, phones included.

The tailnet's MagicDNS name has none of those problems: `tailscale cert` issues a
genuinely-trusted Let's Encrypt certificate, it is already on disk at
`/etc/nginx/tls/`, and it is already renewed by cron. So the `.internal` name
becomes a bookmark and the real origin keeps real HTTPS.

This is the same conclusion `boe_app` reached for `admin.boe.app.internal`, which
is also a 301 to this host — see `release_manager/nginx/admin.tailscale.conf`. The
one difference worth knowing: for the admin console, HTTP was not merely
inadvisable but *impossible*, because its `__Host-` prefixed session cookies are
rejected by browsers over HTTP. Grafana has no such constraint, so HTTP would have
worked here. It was still not worth a cleartext login.

### How it is kept private

Three independent layers, all required:

1. **Name.** A `*.ts.net` MagicDNS name resolves only on devices signed into this
   tailnet. It is not in public DNS.
2. **Network guard.** An `allow`/`deny` block restricting the vhost to the
   Tailscale CGNAT range (`100.64.0.0/10`) and loopback. This matters because the
   block listens on the shared wildcard `:443` — without it, anything that could
   reach the port could reach Grafana by setting the `Host` header.
3. **nginx basic auth**, enabled. Defence against a compromised or lost tailnet
   device: possession of a tailnet key alone no longer reaches the dashboards.
4. **Grafana's own login**, with `GF_AUTH_ANONYMOUS_ENABLED=false`.

The credential file lives at `/etc/nginx/.htpasswd` on the host and is **not
tracked in this repository**. The path is not a secret; its contents are. Nothing
in git, `.env.example`, the compose file, the docs or any script contains the
password.

Basic auth is applied to **both** `location /grafana/` and
`location /grafana/api/live/`. nginx does not inherit `auth_basic` between sibling
locations, so protecting only the first would leave the live WebSocket path as an
unauthenticated route into Grafana. Browsers replay credentials for the same realm
and origin, so the upgrade still succeeds after login.

### The files, and the one line `boe_app` must add

This repository owns two nginx files:

| File | Installs to | Purpose |
| --- | --- | --- |
| [`../../nginx/monitor.tailscale.conf`](../../nginx/monitor.tailscale.conf) | `/etc/nginx/sites-available/boe-monitor-tailscale` | The `:80` redirect vhost for `monitor.boe.app.internal` |
| [`../../nginx/grafana-location.conf`](../../nginx/grafana-location.conf) | `/etc/nginx/snippets/boe-monitor-grafana.conf` | The `location /grafana/` blocks |

The second is a **snippet, not a vhost**. nginx allows only one server block per
`listen` + `server_name`, and the `:443` block for the MagicDNS name already
exists in `boe_app` — it owns the only Tailscale certificate on the host. Grafana
cannot have its own `:443` block on that name, and cannot use a different name
without a certificate problem.

So `boe_app`'s `admin.tailscale.conf` needs one line added inside its `:443`
server block:

```nginx
include /etc/nginx/snippets/boe-monitor-grafana.conf;
```

That is the whole coupling. It is one line rather than zero because the
alternative — a second certificate, or Grafana on a cleartext origin — is worse.

Each operator device also needs a hosts entry, since MagicDNS does not resolve
`.internal`:

```
100.122.85.101 monitor.boe.app.internal
```

### Sub-path serving is one decision in three files

Get one wrong and Grafana starts but renders blank behind the proxy, which reads
as a broken proxy rather than a config mismatch:

| File | Setting |
| --- | --- |
| `stack/.env.example` | `GRAFANA_ROOT_URL=https://beonedge-vps.tail4ea2bc.ts.net/grafana/` |
| `stack/docker-compose.monitor_service.yml` | `GF_SERVER_SERVE_FROM_SUB_PATH: "true"` |
| `nginx/grafana-location.conf` | `proxy_pass` with **no** trailing slash, so the prefix is not stripped |

## What must still never be proxied

Prometheus (`47431`), Alertmanager (`47432`) and blackbox (`47433`) are loopback
debugging ports and get no nginx location. Adding one for Prometheus would publish
an unauthenticated read model of the whole estate.

## Application-metrics exposure

The backend's `/metrics` endpoint is guarded in the application, not by network
placement alone: it is gated on the request's remote address being private, and
returns `403` with `# metrics endpoint is only available from internal addresses`
otherwise. The allowlist is in
`backend_controller/src/runtime/metrics.ts:50-58`:

```
127.0.0.1, ::1, localhost
172.17.*, 172.18.*, 172.19.*
10.*, 192.168.*
```

**Correction to an earlier claim in this document.** It previously said a `403`
observed from `curl http://127.0.0.1:47423/metrics` on the VPS proved that "host
loopback is not treated as internal by that check". That is wrong — line 53 allows
`127.0.0.1` explicitly. Whatever produced that `403`, it was not the loopback rule.
The likely cause is the source address arriving as a docker gateway outside the
allowlist: `boe_dev_frontend` is `172.22.0.0/16` and `boe_dev_egress` is
`172.20.0.0/16`, neither of which the allowlist covers.

**The gate is not what blocks Prometheus, though.** The scrape targets are written
as `172.17.0.1:47413` and `172.17.0.1:47423`, but both backends publish
`127.0.0.1:<port>` — loopback only. Nothing is listening on the bridge gateway, so
the scrape fails to connect before the gate is ever consulted. Verified with
`ss -ltn` on the VPS.

That makes this the single highest-value defect in the stack, since these two jobs
carry every application-level signal. Both fix options and their tradeoffs are in
[`../known-gaps.md`](../known-gaps.md); the short version is to attach Prometheus to
`boe_dev_internal` (gateway `172.19.0.1`, which the allowlist does cover) and
scrape by service name.
