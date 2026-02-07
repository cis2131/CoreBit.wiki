# TimescaleDB Installation Guide for CoreBit

CoreBit can optionally use [TimescaleDB](https://www.timescale.com/) for storing historical metrics data (CPU, memory, bandwidth, Prometheus metrics, snmp metrics and ping history). TimescaleDB is a PostgreSQL extension that adds time-series superpowers — automatic partitioning, compression, and built-in retention policies — making it ideal for long-term metrics storage.

This guide covers the different ways to install TimescaleDB alongside CoreBit.

---

## Important: What TimescaleDB Does in CoreBit

When configured, TimescaleDB takes over **only metrics storage**. Everything else (devices, maps, settings, notifications, etc.) stays in your main PostgreSQL database.

Benefits of using TimescaleDB:
- **Much longer retention** — store years of data instead of months
- **Better query performance** — hypertables automatically partition data by time
- **Automatic retention** — old data is dropped efficiently via `drop_chunks` (no row-by-row deletion)
- **Compression** — optionally compress old data to save disk space (up to 90% reduction)

CoreBit does **not** install, backup, or manage TimescaleDB for you. It is your infrastructure and your responsibility.

---

## Installation Options

### Option 1: Extension on Existing PostgreSQL (Recommended for bare-metal installs)

Install the TimescaleDB extension directly into your existing PostgreSQL server. This is the simplest approach if CoreBit's database is already running PostgreSQL.

> **Docker users:** This option is for bare-metal/traditional CoreBit installations only. If you're running CoreBit via Docker Compose, the included PostgreSQL container (`postgres:16-alpine`) does not have TimescaleDB. Use **Option 3** (add a TimescaleDB container alongside your existing stack) or **Option 4** (remote server) instead.

#### Steps

**Ubuntu/Debian:**

```bash
# Add the TimescaleDB APT repository
echo "deb https://packagecloud.io/timescale/timescaledb/ubuntu/ $(lsb_release -cs) main" | \
  sudo tee /etc/apt/sources.list.d/timescaledb.list
curl -L https://packagecloud.io/timescale/timescaledb/gpgkey | sudo apt-key add -
sudo apt update

# Install TimescaleDB for your PostgreSQL version (replace 16 with your version)
sudo apt install timescaledb-2-postgresql-16

# Run the tuning tool to optimize postgresql.conf (optional but recommended)
sudo timescaledb-tune

# Restart PostgreSQL to load the extension
sudo systemctl restart postgresql
```

**RHEL/CentOS/Rocky Linux:**

```bash
# Add the TimescaleDB YUM repository
sudo tee /etc/yum.repos.d/timescale_timescaledb.repo <<EOL
[timescale_timescaledb]
name=Timescale TimescaleDB
baseurl=https://packagecloud.io/timescale/timescaledb/el/$(rpm -E %{rhel})/\$basearch
gpgcheck=0
enabled=1
EOL

# Install TimescaleDB for your PostgreSQL version
sudo yum install timescaledb-2-postgresql-16

# Run tuning tool and restart
sudo timescaledb-tune
sudo systemctl restart postgresql
```

**Create a separate database for metrics:**

```bash
sudo -u postgres psql
```

```sql
CREATE DATABASE corebit_metrics;
\c corebit_metrics
CREATE EXTENSION timescaledb;

-- For PostgreSQL 15+: grant CREATE on public schema to the user CoreBit will connect as
-- Replace 'your_user' with the username you will enter in CoreBit's TimescaleDB settings
GRANT CREATE ON SCHEMA public TO your_user;
```

**In CoreBit Settings:**
- Host: `localhost` (or `127.0.0.1`)
- Port: `5432` (same as your main PostgreSQL)
- Database: `corebit_metrics`
- Username/Password: your PostgreSQL credentials (Can be found in /opt/corebit/.env)

#### Pros
- Simplest installation — just a package and a restart
- No extra services or containers to manage
- Shares resources efficiently with the main database
- Uses the same PostgreSQL version and configuration
- Easy to backup alongside main database if desired

#### Cons
- Shares resources (CPU, memory, I/O) with the main CoreBit database
- Upgrading PostgreSQL requires upgrading the TimescaleDB extension too
- If PostgreSQL has issues, both CoreBit and metrics are affected

#### Best for
- Single-server deployments where simplicity is preferred
- Small to medium networks (up to a few hundred devices)

---

### Option 2: Separate PostgreSQL Instance with TimescaleDB

Run a second PostgreSQL instance on a different port, dedicated to metrics storage. This provides full isolation from your main CoreBit database.

#### Steps

```bash
# Install TimescaleDB package (same as Option 1)
sudo apt install timescaledb-2-postgresql-16

# Create a new PostgreSQL cluster on a different port
sudo pg_createcluster 16 metrics -- -p 5433
sudo systemctl start postgresql@16-metrics

# Configure TimescaleDB in the new cluster
sudo -u postgres psql -p 5433
```

```sql
CREATE DATABASE corebit_metrics;
\c corebit_metrics
CREATE EXTENSION timescaledb;

-- Create a dedicated user (recommended)
CREATE USER corebit_metrics_user WITH PASSWORD 'your_secure_password';
GRANT ALL PRIVILEGES ON DATABASE corebit_metrics TO corebit_metrics_user;

-- For PostgreSQL 15+: grant CREATE on public schema to the new user
GRANT CREATE ON SCHEMA public TO corebit_metrics_user;
```

**In CoreBit Settings:**
- Host: `localhost`
- Port: `5433`
- Database: `corebit_metrics`
- Username: `corebit_metrics_user`
- Password: your chosen password

#### Pros
- Full isolation — metrics database cannot impact the main CoreBit database
- Independent resource allocation (can tune memory, connections separately)
- Can run a different PostgreSQL version if needed
- Can be moved to a different server later without changes

#### Cons
- More resource usage (two PostgreSQL processes running)
- Additional service to manage, monitor, and keep updated
- More complex backup strategy (two databases to backup)
- Slightly more involved setup

#### Best for
- Production environments where stability is critical
- Larger networks where metrics volume is significant
- When you want the option to move metrics to a separate server later

---

### Option 3: Docker Container (Recommended for Docker-based CoreBit)

Run TimescaleDB in a Docker container. This works whether CoreBit is installed traditionally (bare-metal) or via Docker Compose.

#### Steps for bare-metal CoreBit (CoreBit installed directly on the host)

```bash
# Pull and run the TimescaleDB container
docker run -d \
  --name timescaledb \
  --restart unless-stopped \
  -p 5433:5432 \
  -e POSTGRES_DB=corebit_metrics \
  -e POSTGRES_USER=corebit_metrics \
  -e POSTGRES_PASSWORD=your_secure_password \
  -v timescaledb_data:/var/lib/postgresql/data \
  timescale/timescaledb:latest-pg16
```

The TimescaleDB extension is pre-installed in the container. Enable it:

```bash
docker exec -it timescaledb psql -U corebit_metrics -d corebit_metrics -c "CREATE EXTENSION IF NOT EXISTS timescaledb;"
```

**In CoreBit Settings:**
- Host: `localhost`
- Port: `5433`
- Database: `corebit_metrics`
- Username: `corebit_metrics`
- Password: your chosen password

#### Steps for Docker-based CoreBit (CoreBit running via Docker Compose)

Since CoreBit's Docker deployment uses `network_mode: host`, the app container shares the host's network stack. This means you can run the TimescaleDB container with a port exposed on the host and CoreBit will reach it via `localhost`.

**Option A — Standalone container (simplest):**

```bash
# Run TimescaleDB on port 5434 (avoid 5433 which may be used by CoreBit's main DB)
docker run -d \
  --name timescaledb \
  --restart unless-stopped \
  -p 127.0.0.1:5434:5432 \
  -e POSTGRES_DB=corebit_metrics \
  -e POSTGRES_USER=corebit_metrics \
  -e POSTGRES_PASSWORD=your_secure_password \
  -v timescaledb_data:/var/lib/postgresql/data \
  timescale/timescaledb:latest-pg16
```

```bash
docker exec -it timescaledb psql -U corebit_metrics -d corebit_metrics -c "CREATE EXTENSION IF NOT EXISTS timescaledb;"
```

**In CoreBit Settings:**
- Host: `127.0.0.1`
- Port: `5434`
- Database: `corebit_metrics`
- Username: `corebit_metrics`
- Password: your chosen password

**Option B — Add to your docker-compose.yml:**

Add a `timescaledb` service to the same `docker-compose.yml` file where CoreBit is defined:

```yaml
  timescaledb:
    image: timescale/timescaledb:latest-pg16
    container_name: corebit-timescaledb
    restart: unless-stopped
    environment:
      POSTGRES_DB: corebit_metrics
      POSTGRES_USER: corebit_metrics
      POSTGRES_PASSWORD: your_secure_password
    volumes:
      - corebit_timescaledb:/var/lib/postgresql/data
    ports:
      - "127.0.0.1:5434:5432"
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U corebit_metrics -d corebit_metrics"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - corebit-network
```

Don't forget to add the volume under the `volumes:` section:

```yaml
volumes:
  corebit_timescaledb:
    name: corebit_timescaledb
```

Then run:

```bash
docker compose up -d timescaledb
docker exec -it corebit-timescaledb psql -U corebit_metrics -d corebit_metrics -c "CREATE EXTENSION IF NOT EXISTS timescaledb;"
```

**In CoreBit Settings:** same as Option A above (`127.0.0.1:5434`).

#### Pros
- Quick to set up — one command to get started
- Fully isolated from the main PostgreSQL
- Easy to upgrade — just pull a new image
- Pre-configured with TimescaleDB (no manual extension install)
- Easy to remove without affecting anything else
- Works naturally with CoreBit's Docker deployment

#### Cons
- Requires Docker to be installed and running
- Container restarts can cause brief metrics gaps
- Docker adds a small performance overhead
- Volume management required for data persistence

#### Best for
- CoreBit Docker deployments (this is the recommended option)
- Users already familiar with Docker
- Testing or evaluating TimescaleDB before committing
- When you want easy upgrades and clean separation

---

### Option 4: Dedicated Remote Server

Run TimescaleDB on a completely separate server. Best for large-scale deployments.

#### Steps

1. Set up a new server (VM, cloud instance, etc.)
2. Install PostgreSQL + TimescaleDB using Option 1 or Option 3 on that server
3. Configure PostgreSQL to accept remote connections:
   - Edit `postgresql.conf`: set `listen_addresses = '*'`
   - Edit `pg_hba.conf`: add your CoreBit server's IP
4. Open port 5432 in the firewall

**In CoreBit Settings:**
- Host: IP address or hostname of the remote server
- Port: `5432`
- Database: `corebit_metrics`
- Username/Password: your configured credentials
- SSL: Enable if the connection crosses untrusted networks

#### Pros
- Complete resource isolation
- Can use a server optimized for I/O (SSD, more RAM)
- Scales independently from CoreBit
- No impact on CoreBit if the metrics server needs maintenance

#### Cons
- Network latency added to every metrics write/read
- Another server to maintain, patch, and secure
- Higher cost (additional infrastructure)
- Network connectivity becomes a dependency
- SSL recommended for security

#### Best for
- Large networks (500+ devices)
- Enterprise environments with dedicated infrastructure teams
- When metrics storage needs exceed the main server's capacity

---

## After Installation: CoreBit Configuration

Once TimescaleDB is running (regardless of which option you chose):

1. Go to **Settings** in CoreBit
2. Scroll down to **TimescaleDB (External Metrics Storage)**
3. Enter the connection details (host, port, database, username, password)
4. Click **Test Connection** — verify it says "TimescaleDB extension detected"
5. Click **Save Connection Settings**
6. Click **Initialize Hypertables** — this creates the metrics tables as hypertables
7. Choose your desired **Retention Period** (30 days to 5 years)

Once initialized, CoreBit will automatically:
- Write all new metrics data to TimescaleDB
- Read historical data from TimescaleDB for charts
- Skip the built-in retention cleanup (TimescaleDB handles it via `drop_chunks`)
- Continue using the main database for everything else

---

## Checking Your PostgreSQL Version

To find out which PostgreSQL version is installed:

```bash
psql --version
# or
pg_config --version
```

Make sure the TimescaleDB package version matches (e.g., `timescaledb-2-postgresql-16` for PostgreSQL 16).

---

## Backup Considerations

CoreBit's built-in backup/restore does **not** include TimescaleDB data. You are responsible for backing up the metrics database.

Recommended approach using `pg_dump`:

```bash
# Backup
pg_dump -h localhost -p 5432 -U postgres -d corebit_metrics -F c -f corebit_metrics_backup.dump

# Restore
pg_restore -h localhost -p 5432 -U postgres -d corebit_metrics -c corebit_metrics_backup.dump
```

For large datasets, consider TimescaleDB's continuous aggregates and compression to reduce backup size.

---

## Troubleshooting

**"TimescaleDB extension is NOT installed"**
- Make sure you installed the correct package for your PostgreSQL version
- Run `CREATE EXTENSION timescaledb;` in the `corebit_metrics` database
- Restart PostgreSQL after installing the extension package

**Connection refused**
- Check that PostgreSQL is listening on the correct port
- Verify `pg_hba.conf` allows connections from CoreBit's IP
- Check firewall rules

**Permission denied for schema public (PostgreSQL 15+)**

PostgreSQL 15 and later revoked the default `CREATE` privilege on the `public` schema for non-superusers. You must grant it manually.

> **Important:** You must run this command on the **TimescaleDB database** (e.g. `corebit_metrics`), NOT on your main CoreBit database (e.g. `corebit`). These are two separate databases and the permission must be granted in the one where the hypertables will be created.

```bash
# Connect to the TimescaleDB database as a superuser
sudo -u postgres psql corebit_metrics
```

```sql
-- Grant CREATE privilege to the user CoreBit uses to connect
-- Replace 'corebit_metrics' with the actual username from your TimescaleDB settings
GRANT CREATE ON SCHEMA public TO corebit_metrics;
\q
```

After running the command, go back to CoreBit Settings and click **Initialize Hypertables** again.

If you are unsure which username to grant, check the **Username** field in CoreBit's TimescaleDB connection settings — that is the user that needs the privilege.

**Metrics not appearing after enabling**
- New metrics only — existing data in the main database is not migrated
- Check the CoreBit server logs for any TimescaleDB connection errors
- Verify the connection is still active in Settings (green status indicator)
