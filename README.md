# Home Lab SIEM Stack

A personal security monitoring setup built on Wazuh and Graylog, running on a small home server. This documents my configuration, custom rules, and lessons learned standing it up from scratch.

## Architecture

```
Endpoints (Windows/Linux)
        │
        │  Wazuh agents (log collection, FIM, rootcheck)
        ▼
  Wazuh Manager  ──── alerts/events ────▶  Graylog
        │                                      │
        │  OpenSearch (event storage)           │  Dashboards + alerting
        ▼                                      ▼
  Wazuh Dashboard                       Custom stream rules
```

## What's Running

| Component | Role |
|-----------|------|
| Wazuh Manager 4.7 | HIDS, FIM, log analysis, vulnerability detection |
| Wazuh Agents | Deployed on 3 Linux VMs + 1 Windows host |
| Graylog 5.x | Centralized log aggregation, dashboards, alerting |
| OpenSearch | Backend storage for Wazuh events |
| MongoDB | Graylog metadata store |

## Custom Detection Rules

Located in `config/rules/`. Highlights:

- **SSH brute force** — alert on 5+ failed auths from same IP in 60 seconds
- **Privilege escalation** — detect unexpected `sudo` usage outside business hours
- **Outbound port scan** — flag internal hosts making sequential connection attempts
- **File integrity** — monitor `/etc/passwd`, `/etc/sudoers`, `/etc/ssh/sshd_config`

## Setup Notes

### Wazuh Manager (Docker Compose)

```bash
git clone https://github.com/wazuh/wazuh-docker.git
cd wazuh-docker/single-node
docker-compose up -d
```

Default creds: `admin / SecretPassword` — change immediately.

### Graylog

```bash
docker-compose -f config/graylog-compose.yml up -d
```

Graylog listens on port `9000` (UI), `5044` (Beats input), `514/UDP` (Syslog).

### Connecting Wazuh → Graylog

In `ossec.conf`, add an integration block to forward alerts to Graylog via syslog:

```xml
<syslog_output>
  <server>GRAYLOG_HOST</server>
  <port>514</port>
  <format>default</format>
</syslog_output>
```

Then create a Syslog UDP input in Graylog on port 514.

## Graylog Streams

- `SSH Events` — all auth-related events
- `File Integrity` — Wazuh FIM alerts
- `High Severity` — Wazuh level ≥ 10
- `Windows Events` — Sysmon + Windows Security logs

## Alerts Configured

| Alert | Channel | Threshold |
|-------|---------|-----------|
| SSH brute force | Email | 5 failures / 60s |
| New sudo user | Email | Any |
| Wazuh level ≥ 12 | Email | Any |
| Agent disconnected | Email | > 5 min |

## Lessons Learned

- OpenSearch memory is the bottleneck — allocate at least 4GB heap on the manager node
- Graylog's MongoDB fills up fast with long retention; set index rotation to 7-day cycles early
- Wazuh FIM on `/var/log` generates noise — scope it to specific config directories
- Running agents on Windows requires the Wazuh MSI installer and a firewall rule on 1514/UDP

## Hardware

Running on a repurposed mini PC (Intel N100, 16GB RAM, 512GB SSD). Total power draw ~12W idle.

## License

MIT
