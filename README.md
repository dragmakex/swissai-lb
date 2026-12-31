# SwissAI LB

Distribute requests across SwissAI API keys and inspect request history in the web dashboard. One Python process serves the application and uses SQLite by default. **Development beta.**

## Run locally

Requires Python 3.13+, [uv](https://docs.astral.sh/uv/), and [Bun](https://bun.sh/). If port 2455 is busy, use `--port 2456` in the last command.

```bash
uv sync --frozen
(cd frontend && bun install --frozen-lockfile && bun run build)
uv run swissai-lb --host 127.0.0.1 --port 2455
```

Use the dashboard and client URLs for the port you chose:

| Port | Dashboard | OpenAI-compatible base URL |
| --- | --- | --- |
| `2455` | `http://127.0.0.1:2455` | `http://127.0.0.1:2455/v1` |
| `2456` | `http://127.0.0.1:2456` | `http://127.0.0.1:2456/v1` |

1. Open the dashboard and set your password. Dashboard login does not protect inference requests.
2. Under **SwissAI Keys**, add your upstream keys. The default upstream is `https://api.swissai.svc.cscs.ch/v1`.
3. Under **APIs**, create a local client key. Save it securely. The dashboard shows it only once.
4. In **Settings**, enable **API key authentication** for inference requests.
5. Set your client's base URL to match the port you chose. Use the local client key, not an upstream key, as its API key.

## Container

Requires Docker with Compose 2.24+.

```bash
docker compose up -d --build
```

[Compose](docker-compose.yml) binds `127.0.0.1:2455` and stores data in the `swissai-lb-data` volume. No environment file is required. Use the dashboard and client URLs for port 2455.

If the dashboard asks for a [bootstrap token](openspec/specs/admin-auth/ops.md#bootstrap-and-ordinary-sign-in) during initial setup, use the value in `/var/lib/swissai-lb/bootstrap.token` inside the `server` container.

To preserve the volume, run `docker compose down` without `-v`.

For remote access, keep the loopback binding and use a TLS reverse proxy or an SSH tunnel:

```bash
ssh -N -L 2455:127.0.0.1:2455 user@your-vps
```

## Data and development

Host data lives in `~/.swissai-lb`. Back up the database and `encryption.key` together. Without that key, saved upstream credentials are unreadable. Never commit keys, database files, bootstrap tokens, or `.env.local`.

- [Operations and backup guidance](openspec/specs/swissai-key-pool/context.md)
- [Settings reference](openspec/specs/configuration-tiers/reference.md) and [login recovery](openspec/specs/admin-auth/ops.md)
- Run `make ci` for local checks. Run `make ci-extended` to add integration, database, and container checks.

Based on [codex-lb](https://github.com/Soju06/codex-lb).
