# sudo / SSH Login Monitoring

Grafana Alloy + Loki + Grafana stack that tails `/var/log/auth.log` to monitor sudo command execution, SSH logins, and root login/escalation events.

## Architecture

```
/var/log/auth.log -> Alloy (collect + label) -> Loki (store/index) -> Grafana (query/dashboard/alert)
```

- `sudo`, `sshd`, and `su` events are already written to `/var/log/auth.log` by PAM + rsyslog; Alloy only collects and structures them
- Alloy uses a regex stage to tag each line with a `program="sudo"|"sshd"|"su"` label so entries can be filtered by type in Grafana

## Components

| Component | Image | Port | Purpose |
|---|---|---|---|
| Loki | `grafana/loki:latest` | 3100 | Log storage and indexing |
| Alloy | `grafana/alloy:latest` | 12345 | Tails `/var/log/auth.log` and pushes to Loki |
| Grafana | `grafana/grafana:latest` | 3000 | Query, dashboards, alerting |

## Files

- `compose.yaml` — orchestration for all three services
- `config.alloy` — Alloy collection config (River syntax)
- `grafana-datasource.yaml` — provisioning config that auto-registers the Loki datasource
- `grafana-dashboards.yaml` — dashboard provisioning config (which directory to load dashboard JSON from)
- `dashboards/auth-monitoring.json` — the built-in Auth Monitoring dashboard

## Dashboard

Open http://localhost:3000/d/auth-monitoring for the built-in **Auth Monitoring** dashboard, which includes:

- SSH failed logins (5m count, stat)
- Sudo command executions (5m count, stat)
- SSH failed logins over time / sudo commands over time (timeseries)
- Sudo command log stream / SSH login log stream (logs)
- Root login / escalation events (1h count, stat) and matching log stream (logs) — covers root access via `sudo`, `su`, and direct SSH root login (success or failure)

The dashboard is managed via provisioning (not created by clicking around in the UI). To change it, edit `dashboards/auth-monitoring.json` and run:

```bash
docker compose restart grafana
```

Edits made in the Grafana UI also take effect (`allowUiUpdates: true`), but restarting the container does not write UI changes back into the JSON file — export and overwrite the JSON manually if you want to keep them.

## Start / Stop

```bash
cd ~/monitoring
docker compose up -d      # start
docker compose ps         # check status
docker compose logs alloy # check collector logs
docker compose down       # stop (volumes are kept)
```

Open Grafana at http://localhost:3000 (default account `admin` / `admin`, you'll be asked to change the password on first login).

## Permission prerequisite (rootless Docker environments)

If Docker on your machine runs in **rootless mode**, `root` (uid 0) inside a container is mapped directly to the real host account that started dockerd — not to the host's real root. Check this with:

```bash
docker info | grep -i rootless
```

`/var/log/auth.log` is owned by `syslog:adm` with mode `640`, and the account running dockerd is typically not in the `adm` group, so a direct bind mount fails with `permission denied`. The fix is to grant a dedicated ACL entry for that user, plus a default ACL on `/var/log` so that when rsyslog recreates `auth.log` on its weekly rotation, the new file automatically inherits the same permission:

```bash
sudo setfacl -m u:$(whoami):r /var/log/auth.log
sudo setfacl -d -m u:$(whoami):r /var/log
```

On a regular rootful Docker host, this step can be skipped — just set `user: "0:4"` (root:adm) on the alloy container instead.

Verify the permission took effect:

```bash
getfacl /var/log/auth.log     # should show user:<your-username>:r--
docker compose logs alloy | grep tailing   # should show "start tailing file", no permission denied
```

## Common LogQL queries (Grafana Explore or panels)

```logql
# All sudo command executions
{job="auth", program="sudo"}

# Successful SSH logins
{job="auth", program="sshd"} |= "Accepted"

# Failed SSH logins (brute-force attempts)
{job="auth", program="sshd"} |= "Failed password"

# Failed SSH login count in the last 5 minutes (for a timeseries panel or alert condition)
sum(count_over_time({job="auth", program="sshd"} |= "Failed password" [5m]))

# Root login / escalation via sudo, su, or direct SSH
{job="auth"} |~ "session opened for user root|Accepted \\S+ for root |Failed password for root "
```

## Alerting suggestions (Grafana Alerting)

- SSH brute-force: `count_over_time({program="sshd"} |= "Failed password" [5m]) > 10`
- Unexpected user running sudo: `{program="sudo"} |= "sudo:" != "<expected_username>"`
- Any root login/escalation event: `count_over_time({job="auth"} |~ "session opened for user root|Accepted \\S+ for root |Failed password for root " [5m]) > 0`

## Known limitations

- Only `/var/log/auth.log` is collected — it does not capture the full argument list of every command run under sudo. For finer-grained auditing, pair this with an auditd rule (`-a always,exit -F arch=b64 -S execve -F euid=0 -F auid>=1000 -k sudo_log`) and add another `local.file_match` source in Alloy pointing at `/var/log/audit/audit.log`.
- No remote log forwarding is configured. If `auth.log` itself is wiped on this host, the history already ingested into Loki is unaffected, but make sure the Loki data volume itself is backed up.
