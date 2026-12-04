---
name: fbmcp-deploy
description: Deploy (install, run, upgrade) a released fbmcp solution from the fbmcp-docker release bundle with Docker Compose. Use when asked to deploy, install, run, upgrade or check a released fbmcp version (fbmcp-docker-X.Y.Z-compose.tar.gz), locally or on a server.
---

# Deploying fbmcp from a release

A fbmcp-docker release (`fbmcp/fbmcp-docker`, tag `vX.Y.Z`) runs the whole stack with Docker Compose,
from the release's images. Nothing is built. How the release itself is made: the `fbmcp-release` skill.

| Service | What it is | Address |
|---|---|---|
| `daph` | The portal | http://localhost:4200 |
| `fbmcp-c` | The API (control plane) | http://localhost:5080 (health: `/health/ready`) |
| `fbmcp-query` | The MCP server for AI agents | http://localhost:5090/mcp |
| `fbmcp-assist` | The backend of the portal's AI mode | http://localhost:5100 |
| `fbmcp-w` | The agent that analyzes the archives in `input/` | none |
| `keycloak` | Sign-in (Keycloak 26.4) | http://localhost:8080 |
| `postgres` | The database (PostgreSQL 17) | `localhost:5432` |

## 0. Before you start

- Requirements: Docker Engine 24+ with Compose v2.24+ (or Docker Desktop), `linux/amd64` or
  `linux/arm64`, at least 4 CPUs and 8 GB of memory (`docker info --format '{{.NCPU}} {{.MemTotal}}'`).
- Check the ports are free: `lsof -nP -iTCP:<port> -sTCP:LISTEN` for 4200, 5080, 5090, 5100, 8080, 5432.
  On the developer's Mac the stack built from source (Compose project `fbmcp-docker`, containers
  `fbmcp-docker-*`) usually holds all of them. Ask the user before stopping it. Stop it with
  `docker compose -p fbmcp-docker stop` (containers and volumes stay; `docker compose -p fbmcp-docker start`
  brings it back). Never `down -v` it.
- Running both side by side needs other ports in `.env` **and** new portal redirect URIs and web origins
  in `keycloak/fbmcp-realm.json` (client `fbmcp-portal` hard-codes `http://localhost:4200/*`).
- The Compose project name is the bundle's folder name (for example `fbmcp-docker-200-compose`), so the
  release gets its own volumes and never touches the source stack's data.
- Ask before downloading. The bundle is about 1 MB; each image archive is about 560 MB.

## 1. Download and verify

```bash
mkdir -p ~/fbmcp-deploy && cd ~/fbmcp-deploy
gh release download vX.Y.Z --repo fbmcp/fbmcp-docker --pattern 'fbmcp-docker-X.Y.Z-compose.tar.gz' --pattern 'fbmcp-docker-X.Y.Z-SHA256SUMS.txt'
grep ' fbmcp-docker-X.Y.Z-compose.tar.gz$' fbmcp-docker-X.Y.Z-SHA256SUMS.txt | shasum -a 256 -c
tar -xzf fbmcp-docker-X.Y.Z-compose.tar.gz && cd fbmcp-docker-X.Y.Z-compose
```

The bundle's `README.md` is the install guide. Its `.env.example` already pins `FBMCP_VERSION=X.Y.Z`.

## 2. Get the images

There are two ways. Try A first; use B when A fails or the machine cannot reach `ghcr.io`.

### A. From the registry (ghcr.io)

The images are `ghcr.io/fbmcp/{fbmcp-c,daph,fbmcp-query,fbmcp-assist,fbmcp-w}:X.Y.Z` (PostgreSQL and
Keycloak come from their own registries). List what the bundle uses, then pull:

```bash
docker compose config --images
docker compose pull
```

- If it succeeds, go on to step 3, and later start with a plain `docker compose up -d`.
- If it fails with `unauthorized` or `denied`, the registry wants a sign-in. Either the user signs in
  once and pulls again, or use way B:

  ```bash
  docker login ghcr.io          # the user types their GitHub user name and a token with read:packages
  docker compose pull
  ```

  The user runs `docker login` themselves. Never ask for, read or type the token.

### B. From the release's image archive (no registry)

Use this when the registry pull fails, or the machine has no internet access. Ask the user before
downloading: each archive is about 560 MB.

1. Pick the archive for the machine's architecture: `docker version --format '{{.Server.Arch}}'`
   gives `arm64` → `linux-arm64`, or `amd64` → `linux-x64`.
2. Download it and check it against the SHA256SUMS file from step 1:

   ```bash
   gh release download vX.Y.Z --repo fbmcp/fbmcp-docker --pattern 'fbmcp-docker-images-X.Y.Z-linux-arm64.tar.gz'
   grep ' fbmcp-docker-images-X.Y.Z-linux-arm64.tar.gz$' fbmcp-docker-X.Y.Z-SHA256SUMS.txt | shasum -a 256 -c
   ```

   On a machine without internet access, download it elsewhere and copy it over.
3. Load it. It holds all seven images (the five fbmcp images, PostgreSQL and Keycloak):

   ```bash
   docker load -i fbmcp-docker-images-X.Y.Z-linux-arm64.tar.gz
   ```

4. Start with `docker compose up -d --pull never` (step 5), so Compose uses the loaded images and does
   not try the registry.

## 3. Configure

`cp .env.example .env`, then replace every development value. Generate the secrets and write them
straight into the files; never print them:

| Setting | Notes |
|---|---|
| `POSTGRES_PASSWORD` | Only used when the `pgdata` volume is created. Changing it later needs a database change too. |
| `KEYCLOAK_ADMIN_PASSWORD` | Keycloak's admin console (user `KEYCLOAK_ADMIN`). |
| `FBMCP_AUDIT_KEY` | Signs the agent's audit trail, 32+ characters. |
| `FBMCP_MCP_CLIENT_SECRET`, `FBMCP_ASSIST_CLIENT_SECRET` | Must equal the `secret` of clients `fbmcp-mcp` and `fbmcp-assist` in `keycloak/fbmcp-realm.json`. Change both places. If `.env.example` has no `FBMCP_ASSIST_CLIENT_SECRET` line, add it. |
| `KEYCLOAK_BOOTSTRAP_USER`, `KEYCLOAK_BOOTSTRAP_PASSWORD` | The realm admin fbmcp-w signs in as once to register itself. Defaults to the demo user `admin`. Must match a realm user with the `admin` role if the demo users change. |
| `LLM_PROVIDER`, `LLM_BASE_URL`, `LLM_MODEL` (`ANTHROPIC_API_KEY`) | Only for the portal's AI mode. The default expects an OpenAI-compatible server on the host at port 8081. |

A Python snippet that does this (run in the bundle folder):

```python
import json, re, secrets
env = open('.env').read()
def setv(k, v):
    global env
    pat = rf'^#?\s*{k}=.*$'
    env = re.sub(pat, f'{k}={v}', env, count=1, flags=re.M) if re.search(pat, env, re.M) else env + f'\n{k}={v}\n'
mcp, assist = secrets.token_urlsafe(32), secrets.token_urlsafe(32)
setv('POSTGRES_PASSWORD', secrets.token_urlsafe(24)); setv('KEYCLOAK_ADMIN_PASSWORD', secrets.token_urlsafe(18))
setv('FBMCP_AUDIT_KEY', secrets.token_urlsafe(48))
setv('FBMCP_MCP_CLIENT_SECRET', mcp); setv('FBMCP_ASSIST_CLIENT_SECRET', assist)
open('.env', 'w').write(env)
r = json.load(open('keycloak/fbmcp-realm.json'))
for c in r['clients']:
    if c['clientId'] == 'fbmcp-mcp': c['secret'] = mcp
    if c['clientId'] == 'fbmcp-assist': c['secret'] = assist
json.dump(r, open('keycloak/fbmcp-realm.json', 'w'), indent=2)
```

Then `chmod 600 .env`. Every other setting is in the bundle's `CONFIGURATION.md`.

The realm is imported only when Keycloak starts on an empty database. Edits to the realm file after
the first start need the Keycloak admin console instead.

## 4. Licenses

`licenses/` holds demo licenses for all six products (customer "Demo"), valid 90 days from the release
plus 14 days of grace; the date is in `licenses/README.md`. For a customer, replace them with the
licenses fbmcp-l issued (`fbmcp-c.lic`, `daph.lic`, `fbmcp-w.lic`, `fbme.lic`, `fbmp.lic`, `fbmdr.lic`).
fbmcp-c's and daph's can also be uploaded in the portal (Settings > Licenses).

## 5. Start and check

```bash
docker compose up -d            # add --pull never after docker load
docker compose ps               # all "healthy" except fbmcp-w, which has no health check
curl -s localhost:5080/health/ready
```

What a good first start looks like:

- `docker compose logs fbmcp-c | grep License` shows each license `Missing -> Valid`.
- `docker compose logs fbmcp-w` shows "Bootstrapping agent", the four component versions, and
  "serving as <FBMCP_INSTANCE_ID>". The warning `/data/workflows: no workflow files found` is expected
  on a fresh install.
- One `fail: … Failed executing DbCommand … FROM ef_migrations_history` in fbmcp-c's log on the first
  start is normal: EF Core looks for its migration table before creating it.
- Open http://localhost:4200. It redirects to Keycloak's sign-in page (http://localhost:8080). The realm's
  demo users are `admin`, `operator` and `viewer`; their passwords are in `keycloak/fbmcp-realm.json`.
  After sign-in the portal opens on Graphs, empty until archives are processed.

Then put archives (`*.cab`, `*.zip`) in `input/`; the agent picks them up on its next cycle.

For a real installation, remove the demo users or change their passwords in the Keycloak admin console,
and keep `KEYCLOAK_BOOTSTRAP_*` pointing at a real admin.

## 6. Upgrade

1. Unpack the new bundle next to the old one. Copy `.env` (set the new `FBMCP_VERSION`), the edited
   `keycloak/fbmcp-realm.json`, `licenses/`, `brand/` and `input/` across.
2. Keep the same Compose project name, or the new folder gets new, empty volumes:
   `docker compose -p <old project name> …` (the old folder's name, for example `fbmcp-docker-200-compose`).
3. `docker compose pull` (or `docker load` the new image archive), then `docker compose up -d`.
   fbmcp-c migrates the database on start.

The data lives in the volumes `<project>_pgdata`, `<project>_agent_data` and `<project>_assist_data`.

## 7. Stop or remove

- `docker compose stop` / `start`: keeps everything.
- `docker compose down`: removes the containers, keeps the volumes.
- `docker compose down -v` deletes all data. Ask the user first, every time.

## 8. Without Docker

The same release holds every component on its own (`<component>-X.Y.Z-<platform>.tar.gz`, `.zip` on
Windows), for example fbmcp-c as a Windows service or fbmcp-w on a server. Each has a README inside.
