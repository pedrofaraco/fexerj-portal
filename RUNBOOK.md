## FEXERJ Portal — Operations Runbook

Day-to-day deploy / restart / diagnose commands for the FEXERJ Portal.
Two deployment targets are supported — pick the section that matches your host.

- [Synology NAS (Docker Compose)](#synology-nas-docker-compose) — current production host
- [AWS EC2 (systemd + Nginx)](#aws-ec2-systemd--nginx) — legacy / on-demand

Code architecture, API payloads, and file formats live in [`README.md`](README.md).
Calculator internals live in [`CALCULATOR.md`](CALCULATOR.md).

---

### Environments

| Environment | Branch    | Typical domain                | Notes                              |
|-------------|-----------|-------------------------------|------------------------------------|
| Production  | `master`  | `fexerj.<your-domain>`        | `PORTAL_ENVIRONMENT=production`    |
| UAT         | `develop` | `uat.fexerj.<your-domain>`    | `PORTAL_ENVIRONMENT=development`   |

Verify which revision is actually serving traffic by looking at the footer of the login/run pages:

> `Frontend <short-sha> · <local date/time>`

The short SHA is injected at build time (`vite.config.js` → `BuildStamp`). If it does not match the merged commit, your build is stale.

---

## Synology NAS (Docker Compose)

Assumptions (set in `scripts/deploy-synology.conf`):

- **Prod dir** on NAS: e.g. `/volume1/docker/fexerj-portal-prod`
- **UAT dir** on NAS: e.g. `/volume1/docker/fexerj-portal-uat`
- **Compose project names**: `fexerj-prod` / `fexerj-uat`
- **Containers**: `fexerj-<env>-nginx-1`, `fexerj-<env>-backend-1`

`docker compose` commands on the NAS require `sudo` (Synology permission model). Always pass `-p <project>` so you're looking at the right stack.

---

### Deploy (from your laptop)

```bash
bash scripts/deploy-synology.sh prod   # master → production stack
bash scripts/deploy-synology.sh uat    # develop → UAT stack
```

The script SSHs into the NAS, fast-forwards the checked-out branch, rebuilds the frontend, and runs `docker compose ... up -d --build`. Before building the **`nginx`** image it sets **`BUILD_COMMIT`** (`git rev-parse --short HEAD`) and **`BUILD_FRONTEND_SNAPSHOT`** (`git rev-parse --short HEAD:frontend`, the short hash of the **`frontend/`** tree). The footer shows **`BUILD_FRONTEND_SNAPSHOT`** prominently: **matching values on UAT and prod mean the same `frontend/` snapshot**, even when **`BUILD_COMMIT` differs** (e.g. `develop` vs `master` branch tips). Manual **`docker compose ... --build`** should run both exports from the deploy directory: `export BUILD_COMMIT=$(git rev-parse --short HEAD)` and `export BUILD_FRONTEND_SNAPSHOT=$(git rev-parse --short HEAD:frontend)`. On any deploy failure it automatically resets the NAS working copy to the previous commit and rebuilds — the previous version is restored without manual intervention.

First-time run per environment: prompts for `PORTAL_USER` / `PORTAL_PASSWORD` and writes them to `<deploy_dir>/.env` (chmod 600).

#### Putting the per-game model on UAT

The per-game rating model lives on `feature/rating-fide-engine` and is **not merged into `develop`**. To let the federation try it on UAT, point UAT at that branch instead of merging:

1. In `scripts/deploy-synology.conf`, set `UAT_BRANCH="feature/rating-fide-engine"`.
2. `bash scripts/deploy-synology.sh uat`.

The deploy fetches, checks out and `reset --hard`s whatever branch is named, so any pushed branch works. To go back, set `UAT_BRANCH="develop"` and deploy again.

**What this costs while it is pointed there:** UAT stops being a mirror of production, so a `master` hotfix cannot be validated on it until UAT is pointed back. That is the whole reason the branch is not merged instead — see `.superpowers/sdd/progress.md`.

**What the operator needs to know for that round:**

- The mode selector on the run form defaults to the current model. The per-game model is `Modelo FIDE (por partida)`.
- `tournaments.csv` needs the extra `TimeControl` column (`STD`, `RPD` or `BLZ`) and a readable `EndDate` on every row.
- `players.csv` may be either the federation's 12-column file — converted on read — or the 42-column one the model writes. **`Birthday` is required only where it decides the K factor** (30 games or more, rated below 2100, never reached 2200). On the current list that is **one row, id 3000**, which carries an Excel serial number instead of a date: the validator rejects the file until that one cell is fixed. The other 297 missing or unreadable dates do not block a run.
- Uploading the 12-column file converts it without the cut-over rule for active players: their old games carry over only through `scripts/converter-lista.py`, which runs once, at the real cut-over, against the list published two years earlier. Fine for a trial; the numbers for players with fewer than 5 games will differ from the real cut-over.
- If a participant has a local rating below 1600, a FIDE rating of at least 2000 and an empty `LastPlayed` for that modality, validation blocks the whole period: the program cannot establish the inactivity required for substitution. There is not yet an approved way to resolve unknown activity; do not remove the FIDE rating or invent a date to bypass the check.
- The interval selected is the **period**, not a chain of tournaments: every game is calculated against the rating at the start of it.
- The ZIP comes back with `RatingList.csv`, `Audit_Games.csv`, `Audit_Period.csv` and `Audit_Checks.csv`. The last one lists the cases that want a human look; empty means none.

#### Synology “container stopped unexpectedly” after deploy

Every `docker compose up -d --build` **stops the old backend container** and starts a new one with the rebuilt image. Synology Container Manager treats any main-process exit (Docker `die` event) as *unexpected*, **even when the stop is intentional and exit code is 0**. You may get an email such as:

> Container fexerj-prod-backend-1 in Container Manager stopped unexpectedly

This is **normal during deploy**, not a crash. After the alert, confirm the stack is healthy:

```bash
sudo docker inspect fexerj-prod-backend-1 --format 'Status={{.State.Status}} Restarts={{.RestartCount}}'
curl -sS https://<env-domain>/health
```

`Status=running` and `Restarts=0` with `{"status":"ok"}` means the deploy succeeded.

To stop these emails on every release: **Control Panel → Notifications → Rules** → edit your rule → **Container Manager** → uncheck **Unexpectedly stopped** (wording may vary by DSM language).

A **real** failure looks different: repeated alerts, `Restarts` increasing, portal down, or error tracebacks in `docker compose ... logs backend`.

---

### Confirm the new code is actually running

From your laptop, after the script prints "Portal is live":

1. Open `https://<env-domain>/` and read the build stamp in the footer — compare the short SHA with the commit you just deployed.
2. Or hit the health endpoint:

```bash
curl -sS https://<env-domain>/health
```

From the NAS, check the checked-out commit directly:

```bash
cd /volume1/docker/fexerj-portal-<env>
git rev-parse HEAD
git log -1 --oneline
```

---

### Logs

Combined backend + nginx stack logs (follow live):

```bash
cd /volume1/docker/fexerj-portal-<env>
sudo docker compose -f docker-compose.yml -p fexerj-<env> logs -f --tail 200
```

Backend-only:

```bash
sudo docker compose -f docker-compose.yml -p fexerj-<env> logs --tail 300 backend
```

Container Nginx (proxy in front of the backend, inside the stack):

```bash
sudo docker compose -f docker-compose.yml -p fexerj-<env> logs --tail 300 nginx
```

> UAT uses `docker-compose.uat.yml`.

---

### Start / stop / restart

```bash
cd /volume1/docker/fexerj-portal-<env>

sudo docker compose -f docker-compose.yml -p fexerj-<env> up -d        # start (or apply config change)
sudo docker compose -f docker-compose.yml -p fexerj-<env> restart      # restart all services
sudo docker compose -f docker-compose.yml -p fexerj-<env> restart backend
sudo docker compose -f docker-compose.yml -p fexerj-<env> down         # stop and remove containers
```

---

### Changing credentials

```bash
sudo nano /volume1/docker/fexerj-portal-<env>/.env
sudo docker compose -f docker-compose.yml -p fexerj-<env> restart backend
```

Keep `PORTAL_PASSWORD` ≥ 8 chars; on prod, `PORTAL_ENVIRONMENT=production` is required — the backend refuses to start with `changeme` or short passwords.

---

### Manual rollback (Synology)

`deploy-synology.sh` auto-rolls back on failure. To roll back manually to a specific commit on the NAS:

```bash
cd /volume1/docker/fexerj-portal-<env>
git fetch origin
git reset --hard <commit-sha>
cd frontend && npm ci --silent && npm run build && cd ..
sudo docker compose -f docker-compose.yml -p fexerj-<env> up -d --build
```

---

### Reverse-proxy notes (Synology DSM)

Synology DSM terminates TLS and forwards to the container Nginx on a local port. Two common symptoms to know about:

- **HTTP 413 / truncated uploads** → raise `client_max_body_size` in DSM's reverse-proxy custom headers *and* bump `PORTAL_MAX_UPLOAD_MEGABYTES` in `.env`.
- **HTTP 504 on `/run`** → raise `proxy_read_timeout` in DSM's reverse-proxy settings. The rating cycle can take a while on large binaries.

---

## AWS EC2 (systemd + Nginx)

Used for on-demand launches from a laptop. The instance is terminated when not in use.

### Launch / terminate

```bash
bash scripts/launch.sh prod         # fresh EC2 instance, master branch
bash scripts/launch.sh uat          # fresh EC2 instance, develop branch
bash scripts/terminate.sh <env>     # destroy the instance (Elastic IP is preserved)
```

`launch.sh` polls `https://<domain>/health` and prints elapsed time when the portal answers (~8 minutes typical).

---

### Initial server setup (on a fresh Ubuntu 24.04 EC2)

```bash
git clone https://github.com/pedrofaraco/fexerj-portal.git
cd fexerj-portal
sudo bash scripts/setup.sh
```

The script prompts for domain + credentials, then installs system packages, Node, Python venv, builds the frontend, writes `/etc/fexerj-portal.env` (chmod 600), registers the `fexerj-portal` systemd service, configures Nginx, and issues a Let's Encrypt cert via Certbot.

> The domain must already resolve to the public IP before running — Certbot needs DNS.

---

### Deploy updates (on an already-provisioned EC2)

After merging into `master`, SSH in and run:

```bash
cd fexerj-portal
bash scripts/update.sh
```

Pulls the latest code, updates dependencies, rebuilds the frontend, restarts the service. If any step fails, it auto-reverts to the previous commit, rebuilds, and restarts — no manual rollback needed in the common case.

Manual rollback to a specific commit:

```bash
cd fexerj-portal
git fetch origin
git reset --hard <commit-sha>
source .venv/bin/activate
pip install -r requirements.txt
cd frontend && npm ci --silent && npm run build && cd ..
sudo systemctl restart fexerj-portal
sudo systemctl reload nginx
```

---

### Start / stop / restart (EC2)

```bash
sudo systemctl status  fexerj-portal
sudo systemctl restart fexerj-portal
sudo systemctl stop    fexerj-portal
sudo systemctl start   fexerj-portal
sudo systemctl reload  nginx
```

---

### Logs (EC2)

Application:

```bash
sudo journalctl -u fexerj-portal -f
sudo journalctl -u fexerj-portal --since "30 min ago"
```

Nginx:

```bash
sudo tail -f /var/log/nginx/access.log
sudo tail -f /var/log/nginx/error.log
```

---

### Changing credentials (EC2)

```bash
sudo nano /etc/fexerj-portal.env
sudo systemctl restart fexerj-portal
```

Keep `PORTAL_ENVIRONMENT=production` on public hosts and ensure `PORTAL_PASSWORD` meets the length / non-default rules.

---

## Common ops

### Healthcheck (both deployments)

```bash
curl -sS https://<env-domain>/health                   # unauthenticated
curl -sS -u "$PORTAL_USER:$PORTAL_PASSWORD" https://<env-domain>/me
```

`GET /health` returns `{"status":"ok"}` when the backend is up. Any 5xx or timeout = investigate (see triage loop below).

---

### Triage loop (when something looks wrong)

1. **Frontend build stamp** — does the footer match the merged commit? If not, the deploy didn't take.
2. **Health endpoint** — `curl -sS https://<domain>/health`. 502 = container/systemd down; 504 = proxy timeout (see reverse-proxy notes).
3. **Backend logs** — look for tracebacks around the failing request timestamp.
   - Synology: `sudo docker compose -f docker-compose.yml -p fexerj-<env> logs --tail 300 backend`
   - EC2: `sudo journalctl -u fexerj-portal --since "15 min ago"`
4. **Proxy logs** — if the backend shows no error, the failure is in front of it.
   - Synology container nginx: `... logs --tail 300 nginx`
   - Synology DSM reverse proxy: **Control Panel → Login Portal → Advanced → Reverse Proxy → <rule> → Log**
   - EC2: `/var/log/nginx/error.log`
5. **Request correlation** — every request gets an `X-Request-ID` header (see `backend/request_id.py`). Grep for it across logs to pin down a single request:

   ```bash
   sudo docker compose -f docker-compose.yml -p fexerj-<env> logs backend | grep "<request-id>"
   ```

---

### Error-code cheat sheet

| Status | Likely cause | Where to look |
|-------:|--------------|---------------|
| `401`  | Missing / wrong Basic auth | Browser sent no credentials, or credentials differ from `.env` / `/etc/fexerj-portal.env` |
| `413`  | Upload exceeded `PORTAL_MAX_UPLOAD_MEGABYTES` (or proxy limit) | `.env` + reverse-proxy `client_max_body_size` |
| `422`  | Validation rejected the request (bad CSV, unknown player id, etc.) | Backend returns a human-readable Portuguese message in `detail` |
| `500`  | Uncaught backend exception | Backend traceback |
| `502`  | Proxy can't reach the backend | Container/systemd is down or crashing on startup |
| `504`  | Proxy timed out waiting for backend | Long-running `/run`; raise `proxy_read_timeout` |

---

### Running the test suites locally

```bash
source .venv/bin/activate
pytest -q                                     # backend + calculator — 80% coverage gate
( cd frontend && npx vitest run )             # frontend unit tests
( cd frontend && npm run lint )               # ESLint
```

`tests/test_legacy_engine_golden.py` is the test that pins the official engine
(`calculator.FexerjRatingCycle`, `mode=legacy`) — it must keep passing unmodified, since it
guards the rating values the federation publishes.
