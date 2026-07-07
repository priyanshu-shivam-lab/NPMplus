# NPMplus + CrowdSec + Suricata Security Gateway

Public, reusable deployment guide for running NPMplus with CrowdSec (AppSec + decisions) and Suricata (network IDS) using Docker Compose.

## 1. Prerequisites

- Linux host with Docker Engine and Docker Compose plugin
- A public domain pointing to your server
- Ports 80/443 reachable from the internet
- Root or sudo access

## 2. Clone And Prepare

```bash
git clone <your-repo-url> security-gateway
cd security-gateway

mkdir -p npm-data crowdsec-data crowdsec-conf/acquis.d suricata-conf suricata-logs/rules
sudo chown -R 1000:1000 crowdsec-data
```

## 3. Configure Environment Variables

The compose file uses safe defaults, but you should set your own values. Copy the provided [.env.example](.env.example) to `.env` (Docker Compose loads `.env` automatically, and the values persist across reboots/reruns):

```bash
cp .env.example .env
nano .env
```

Notes:
- `TZ`: use your local timezone (example: `Europe/Berlin`, `Asia/Kolkata`)
- `ACME_EMAIL`: use a real email for Let's Encrypt notifications
- `SURICATA_INTERFACE`: the network interface Suricata should monitor. Find yours with `ip -brief link` (examples: `eth0`, `ens18`)

## 4. CrowdSec Acquisition Config

Create [crowdsec-conf/acquis.d/npmplus.yaml](crowdsec-conf/acquis.d/npmplus.yaml):

```yaml
# NPMplus logs (access.log and stream.log written by LOGROTATE)
filenames:
  - /var/log/npmplus/*.log
labels:
  type: npmplus
---
# CrowdSec AppSec component (WAF)
source: appsec
listen_addr: 0.0.0.0:7422
appsec_config: crowdsecurity/appsec-default
name: appsec
labels:
  type: appsec
---
# Suricata eve.json logs
filenames:
  - /var/log/suricata/eve.json
labels:
  type: suricata-evelogs
```

Important: NPMplus writes access logs in a custom format, so the standard `crowdsecurity/nginx` collection cannot parse them correctly. The compose file installs the `ZoeyVid/npmplus` collection instead, which ships parsers/scenarios built for this exact log format.

`appsec_config` (singular) is the field name used by NPMplus's own documentation; it still works but is a deprecated alias for `appsec_configs` (a list). Either form is accepted by current CrowdSec versions.

## 5. Suricata Config

Copy the repository Suricata configuration to [suricata-conf/suricata.yaml](suricata-conf/suricata.yaml).

## 6. Deploy

```bash
docker compose up -d
docker exec suricata suricata-update
docker compose restart suricata
```

## 7. Access The NPMplus Admin UI

1. Open `https://<your-server-ip>:81` in a browser (self-signed cert on first run, so expect a browser warning).
2. Log in with the initial admin account:
   - By default NPMplus generates a random password and prints it in the container logs on first start: `docker logs npmplus`
   - Alternatively, set `INITIAL_ADMIN_EMAIL` and `INITIAL_ADMIN_PASSWORD` as environment variables in `docker-compose.yml` before the first start to choose your own credentials
   - If you can't find the generated credentials in the logs (for example, the container started before you checked), open the WebUI anyway — it may present a first-run setup form letting you create the admin account directly
3. Change the password immediately after your first login if a random one was generated.

## 8. Connect NPMplus To CrowdSec

Generate a bouncer key:

```bash
docker exec crowdsec cscli bouncers add npmplus -o raw
```

Set the key in [npm-data/crowdsec/crowdsec.conf](npm-data/crowdsec/crowdsec.conf) (created automatically by NPMplus on first start). Ensure:

```ini
ENABLED=true
API_KEY=your-generated-key
```

Restart NPMplus:

```bash
docker restart npmplus
```

Optional (recommended): CrowdSec only detects and stores decisions; blocking still happens in NPMplus/AppSec. For defense at the network layer as well, install a [firewall bouncer](https://docs.crowdsec.net/u/bouncers/firewall) on the host so malicious IPs are dropped before they even reach NPMplus.

## 9. Verify

```bash
docker compose ps
docker logs --tail=100 npmplus
docker logs --tail=100 crowdsec
docker logs --tail=100 suricata
docker exec crowdsec cscli metrics
```

Optional checks:
- WAF behavior: `curl http://localhost/.env` should be blocked (commonly 403)
- Suricata events: `tail -f suricata-logs/eve.json`

## 10. Upgrade Procedure

1. Backup compose and data.
2. Pull new images.
3. Recreate services.
4. Refresh Suricata and CrowdSec content.
5. Validate logs and metrics.

Example commands:

```bash
cp docker-compose.yml docker-compose.yml.bak-$(date +%F-%H%M)
tar -czf data-backup-$(date +%F-%H%M).tgz npm-data crowdsec-data crowdsec-conf suricata-conf suricata-logs

docker compose pull
docker compose up -d --remove-orphans

docker exec suricata suricata-update
docker compose restart suricata
docker exec crowdsec cscli hub update
docker exec crowdsec cscli collections upgrade
docker compose restart crowdsec

docker compose ps
docker exec crowdsec cscli metrics
```

## 11. Rollback

```bash
docker compose down
cp docker-compose.yml.bak-YYYY-MM-DD-HHMM docker-compose.yml
docker compose up -d
```
