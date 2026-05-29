# Node Monitoring Stack

A self-hosted monitoring stack for servers and blockchain nodes, built on
**Prometheus + Alertmanager + Grafana + Blackbox Exporter**, wired together with
Docker Compose. It ships with a curated set of alert rules for Linux hosts
(via `node_exporter`) and for several blockchain node types (Cosmos/Tendermint,
CometBFT, NEAR, Ronin, Chromia, SSV), plus HTTP/TLS uptime checks.

> The configs here are **examples with placeholder targets and credentials**.
> Replace them with your own before deploying. Nothing in this repo contains
> live secrets.

## What's included

| Component         | Purpose                                                      |
| ----------------- | ------------------------------------------------------------ |
| Prometheus        | Scrapes metrics and evaluates alert rules                    |
| Alertmanager      | Routes firing alerts to Telegram                             |
| Grafana           | Dashboards / visualization                                   |
| Blackbox Exporter | Probes external HTTP(S) endpoints for availability & TLS     |

```
.
├── docker-compose.yml            # Prometheus + Grafana + Alertmanager + Blackbox
├── postgres-compose.yml          # Optional standalone Postgres (e.g. for Grafana)
├── docker_compose.sh             # Helper: installs Docker / Docker Compose on Ubuntu
├── install_exporters.sh          # Helper: installs node_exporter on a target host
├── .env.example                  # Copy to .env and fill in credentials
├── blackbox/
│   └── blackbox.yml              # Blackbox prober modules
└── prometheus/
    ├── prometheus.yml            # Scrape targets (EDIT THESE)
    ├── web.yaml                  # Basic-auth for the Prometheus endpoint
    ├── alerts/alert.rules        # Alerting rules
    └── alert_manager/
        ├── alertmanager.yml      # Telegram routing config
        └── telegram.tmpl         # Telegram message template
```

## Quick start

1. **Configure credentials**

   ```bash
   cp .env.example .env
   # edit .env and set GF_SECURITY_ADMIN_PASSWORD, etc.
   ```

2. **Set your alerting destination** in `prometheus/alert_manager/alertmanager.yml`:
   - Create a bot with [@BotFather](https://t.me/BotFather) and paste the token into `bot_token`.
   - Set `chat_id` to your channel/group ID.

3. **Define your scrape targets** in `prometheus/prometheus.yml`. The file ships
   with `example_*` jobs pointing at `10.0.0.1` / `example.com` — replace them
   with your real hosts and node endpoints.

4. **(Optional) Protect Prometheus with basic auth.** Generate a bcrypt hash and
   put it in `prometheus/web.yaml`:

   ```bash
   htpasswd -nBC 12 "" | tr -d ':\n'   # prints the hash
   ```

5. **Launch the stack**

   ```bash
   docker compose up -d
   ```

   Grafana → http://localhost:3000 · Prometheus → http://localhost:9090 ·
   Alertmanager → http://localhost:9093

### Installing node_exporter on a target host

Run `install_exporters.sh` on each server you want to monitor. Edit the `ufw`
rule near the bottom to allow only your Prometheus server's IP to reach port
`9100` before running it.

## Alert rules

`prometheus/alerts/alert.rules` covers:

- **Host health** (`node_exporter`): instance down, disk/inode prediction,
  read-only filesystem, OOM, high CPU, textfile collector failures.
- **Blockchain nodes**: CometBFT/Tendermint/Cosmos missed blocks & stuck height,
  low P2P peers, NEAR sync & chunk gaps, Ronin txpool/peers/disk, Chromia block
  height & revolts, SSV node/beacon/eth1 status.
- **Blackbox**: target down, non-2xx HTTP, SSL cert expiry, slow DNS/TCP/TLS,
  ICMP loss/RTT.

Chain-specific selectors (e.g. `chain_id`, `account_id`, `validator_address`)
use placeholders like `your-pool.poolv1.near` — update them for your validators.

## Security notes

- **Never commit a real `.env`, `grafana.db`, or the `data/` directory** — they
  are gitignored. Grafana recreates `data/grafana` on first run.
- Bind Grafana/Prometheus to localhost or put them behind a reverse proxy with
  TLS; don't expose them to the public internet unauthenticated.

## License

MIT — see [LICENSE](LICENSE).
