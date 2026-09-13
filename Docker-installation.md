# CoreBit Docker Installation

Deploy CoreBit Network Manager with Docker in under 5 minutes.

## Requirements

- Docker Engine 20.10+ and Docker Compose
- Linux host (recommended for network monitoring)
- Port 3000 available

## Quick Start

### Step 1: Download the configuration

```bash
mkdir corebit && cd corebit

curl -O https://licensing.corebit.ease.dk/docker/docker-compose.yml
curl -O https://licensing.corebit.ease.dk/docker/env.example
```

### Step 2: Configure

```bash
cp .env.example .env
nano .env
```

**Important:** Change `SESSION_SECRET` to a random value:
```bash
openssl rand -base64 32
```

### Step 3: Start CoreBit

```bash
docker compose up -d
```

### Step 4: Access

Open `http://your-server-ip:3000`

**Default login:**
- Username: `admin`
- Password: `admin`

---

## Updating

```bash
docker compose pull
docker compose up -d
```

Your data is preserved in Docker volumes.

---

## Configuration

### Environment Variables (.env)

| Variable | Default | Description |
|----------|---------|-------------|
| `APP_PORT` | 3000 | Application port |
| `DB_PORT` | 5433 | Internal database port |
| `POSTGRES_USER` | corebit | Database username |
| `POSTGRES_PASSWORD` | corebit123 | Database password |
| `SESSION_SECRET` | (change this) | Session encryption key |

### Change Application Port

Edit `.env`:
```
APP_PORT=8080
```

Then restart:
```bash
docker compose down
docker compose up -d
```

---

## Network Access

CoreBit uses **host network mode** to directly access your network for device monitoring (SNMP, ping, Mikrotik API). This means:

- The app runs directly on your host's network stack
- Can ping and monitor any device your host can reach
- No port mapping needed (app listens directly on port 3000)

---

## Run as a remote probe agent (distributed monitoring)

The **same** Docker image can run as a **headless remote probe agent** — no database, no
web UI. Deploy one at a branch office, a customer LAN, or anything behind NAT: it connects
**outbound only** to your main CoreBit server and does the polling from that site.

Set `COREBIT_ROLE=agent` and point it at your server with `COREBIT_SERVER_URL`. No
`DATABASE_URL` is needed (the agent never touches Postgres):

```bash
docker run -d \
  --name corebit-agent \
  --network host \
  --restart unless-stopped \
  -e COREBIT_ROLE=agent \
  -e COREBIT_SERVER_URL=https://your-corebit-server \
  -e COREBIT_AGENT_NAME="Branch office" \
  -e COREBIT_AGENT_SITE="Copenhagen" \
  -v corebit-agent:/app/data \
  ghcr.io/cis2131/corebit-docker
```

Or with Compose:

```yaml
services:
  corebit-agent:
    image: ghcr.io/cis2131/corebit-docker
    network_mode: host          # so the agent can ping/SNMP-poll the local network
    restart: unless-stopped
    environment:
      COREBIT_ROLE: agent
      COREBIT_SERVER_URL: https://your-corebit-server
      COREBIT_AGENT_NAME: "Branch office"   # optional, shown in the UI
      COREBIT_AGENT_SITE: "Copenhagen"      # optional
    volumes:
      - corebit-agent:/app/data
volumes:
  corebit-agent:
```

**Notes:**
- **Use a persistent volume for `/app/data`.** The agent generates an Ed25519 identity key
  there on first run; if the volume is lost it re-enrolls as a brand-new agent. (In the
  container the key dir defaults to `/app/data/agent`.)
- After it starts, open your main server → **Settings → Monitoring → Remote Agents**. The
  new agent appears as **unverified**; click **Accept** to bind it (key-based — there's no
  password or token to paste).
- Assign devices to the agent with the **"Monitored by"** picker on Add/Edit Device (or pick
  the agent as the **Scan from** target in the Network Scanner). Their status, alarms,
  history and graphs behave exactly like locally-monitored devices.
- `--network host` (or `network_mode: host`) is recommended so the agent can ping and
  SNMP-poll the site's devices directly.
- Remote agents are an add-on licensed by agent count.

### Agent environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `COREBIT_ROLE=agent` | yes | Runs the container as a headless probe agent (no DB / UI) |
| `COREBIT_SERVER_URL` | yes | URL of the main CoreBit server the agent reports to |
| `COREBIT_AGENT_NAME` | no | Friendly name shown in Settings → Remote Agents |
| `COREBIT_AGENT_SITE` | no | Location/site label shown in the UI |
| `COREBIT_AGENT_DATA_DIR` | no | Where the identity key is stored (default `/app/data/agent`) |

---

## Commands

```bash
# Start
docker compose up -d

# Stop
docker compose down

# View logs
docker compose logs -f

# View app logs only
docker compose logs -f corebit-app

# Restart
docker compose restart corebit-app

# Status
docker compose ps
```

---

## Troubleshooting

### Check logs
```bash
docker compose logs corebit-app
```

### Database issues
```bash
docker compose logs corebit-db
```

### Reset admin password

Add to `.env`:
```
ADMIN_RECOVERY_SECRET=your-secret
ADMIN_RECOVERY_PASSWORD=newpassword
```

Restart, then remove these lines after logging in.

### Complete reset (deletes all data)
```bash
docker compose down -v
docker compose up -d
```

---

## Data Persistence

| Volume | Content |
|--------|---------|
| `corebit_db` | Database |
| `corebit_backups` | Backups |
| `corebit_data` | App data |

---

## Example .env file
```
# CoreBit Network Manager - Docker Environment Configuration
# Copy this file to .env before running docker compose

#===============================================================================
# Application Settings
#===============================================================================
# Port to expose the application on (default: 3000)
APP_PORT=3000

#===============================================================================
# Database Settings
#===============================================================================
# PostgreSQL credentials - change in production!
POSTGRES_USER=corebit
POSTGRES_PASSWORD=corebit123
POSTGRES_DB=corebit
# Database port exposed on host (default: 5433 to avoid conflicts)
DB_PORT=5433

#===============================================================================
# Security Settings
#===============================================================================
# Session secret - CHANGE THIS IN PRODUCTION!
# Generate with: openssl rand -base64 32
SESSION_SECRET=please-change-this-secret-in-production

#===============================================================================
# Optional: Admin Password Recovery
#===============================================================================
# Uncomment to reset admin password on next startup
# ADMIN_RECOVERY_SECRET=your-recovery-secret
# ADMIN_RECOVERY_PASSWORD=new-admin-password
```

## Support

Issues: https://github.com/cis2131/CoreBit/issues
