# Changes needed in `boe_app`

Everything the monitoring stack needs from `boe_app`, in one place, because
`boe_app` is under active work by another agent and these should be reviewed as a
set rather than discovered one at a time.

Both are one-line additions. Neither changes application behaviour.

## 1. Include the Grafana location in the tailscale vhost

**File:** `release_manager/nginx/admin.tailscale.conf`
**Where:** inside the `:443` `server` block, the one with
`server_name beonedge-vps.tail4ea2bc.ts.net;`

```nginx
include /etc/nginx/snippets/boe-monitor-grafana.conf;
```

**Why it cannot live anywhere else.** nginx allows one `server` block per
`listen` + `server_name` pair. That block already exists here and owns the only
Tailscale-issued certificate on the host. Grafana cannot have its own `:443` block
on that name, and cannot use a different name without a certificate problem —
`.internal` has no public CA, and `tailscale cert` only issues for this node's own
MagicDNS name.

The snippet itself is owned by this repository at
[`../../nginx/grafana-location.conf`](../../nginx/grafana-location.conf) and installs
to `/etc/nginx/snippets/boe-monitor-grafana.conf`. So the coupling is one line, and
the monitoring configuration stays on our side of the boundary.

**Verify:** `sudo nginx -t`, then from a tailnet device:

```bash
curl -s https://beonedge-vps.tail4ea2bc.ts.net/grafana/api/health | jq .
```

## 2. Let containers reach `stub_status`

**File:** `release_manager/nginx/boe-shared.conf`
**Where:** the `stub_status` server block (currently around line 127)

```nginx
server {
    listen 127.0.0.1:8080;
    listen 172.17.0.1:8080;      # ← add this line
    server_name _;

    location = /nginx_status {
        stub_status;
        allow 127.0.0.1;
        allow 172.16.0.0/12;   # docker networks (monitoring exporter)
        deny all;
        access_log off;
    }

    location / { return 404; }
}
```

**Why.** The block already has `allow 172.16.0.0/12` with the comment "docker
networks (monitoring exporter)", so containers were always the intended caller —
but `listen 127.0.0.1:8080` means no container can get there. The bind address and
the allow list contradict each other, and the bind address wins. Verified from a
container on the VPS: the request to `172.17.0.1:8080` times out.

Until this lands, the `nginx` scrape target stays down and there is no visibility
into request volume, connection counts or nginx-level errors at the edge.

**This is not a new exposure.** `172.17.0.1` is the docker bridge address. It is
reachable from the host and from containers, and from nowhere else — not the LAN,
not the internet. The `allow`/`deny` block still applies on top.

Unlike the backend metrics jobs, this one could not be solved on the monitoring
side by scraping a container name, because nginx runs on the host and has no
container name to reach.

**Verify:**

```bash
sudo nginx -t && sudo systemctl reload nginx
ss -ltn | grep 8080          # expect BOTH 127.0.0.1:8080 and 172.17.0.1:8080
curl -s http://172.17.0.1:8080/nginx_status
```

## Not required, but worth knowing before prod deploys

**`boe_prod_internal`'s subnet may fall outside the `/metrics` allowlist.** The
allowlist in `backend_controller/src/runtime/metrics.ts:50-58` covers `172.17.*`,
`172.18.*` and `172.19.*`. Docker assigns subnets in creation order, and
`172.19`–`172.22` are already taken by `boe_dev_internal`, `boe_dev_egress`,
`boe-landing_edge` and `boe_dev_frontend`. So a freshly created
`boe_prod_internal` will most likely land on `172.23.0.0/16` or higher, and
Prometheus scraping `boe-prod-backend:47413` from that network would be refused
with `403`.

Two ways to avoid it, whichever suits:

- pin the subnet in the prod compose file's network definition to something inside
  `172.17`–`172.19`, or
- widen the allowlist in `metrics.ts`.

Dev is unaffected — `boe_dev_internal` is `172.19.0.0/16`, which is allowed, and a
`200` was confirmed on the VPS from a container on that network.

**No application change is needed for the metrics endpoint itself.** It exists, it
works, and its gate behaves correctly. The only reason it was never scraped
successfully is that the scrape targets pointed at an address nothing was listening
on. That is fixed on the monitoring side.
