# Security Notes

How Shakshuka's security model works, what its limits are, and how to use it
safely. Read this if you plan to expose the app to anything beyond your own
machine.

## The short version

- The web UI and REST API are designed for **localhost and your trusted home
  network only**. There is no user authentication by design.
- Never port-forward port **8989** on your router. Never run the app on an
  untrusted/public Wi-Fi network with LAN sync enabled.

## Network exposure

| Path | Transport | Auth | Risk |
|---|---|---|---|
| Browser → app (same machine) | loopback | none needed | Minimal |
| Companion phone → app (LAN) | **plaintext HTTP** | Bearer token (pairing) | **See MITM below** |
| AI agent (OpenClaw) → app | loopback | none (by design) | Local processes only |
| Internet → app | blocked | — | Only if you forward ports — don't |

## MITM on phone ↔ PC sync (known limitation)

The companion app syncs with your desktop over plain HTTP on the LAN. The
pairing token is a credential: on a **hostile network** (café, airport,
shared office Wi-Fi), an attacker sniffing traffic could capture the token
and read or modify your tasks.

Rules of thumb until local HTTPS support exists:

1. Only pair and sync on networks you control (your home router).
2. If your phone shows "pairing no longer valid" after using a foreign
   network, re-pair at home.
3. Long-term fix (planned): local HTTPS with a self-signed certificate or
   token binding. Track it as a roadmap item.

## Update system integrity

- Update packages are only downloaded over **HTTPS from official GitHub
  release hosts** (host allowlist enforced in `src/update_manager.py`).
- When GitHub publishes a `sha256` digest for a release asset, the downloaded
  installer is **verified before execution**; a mismatch aborts the install
  and deletes the file.
- Downloads and installs are additionally restricted to **localhost
  requests** — devices on your network cannot trigger updates.

## Desktop-only endpoints

`/api/shutdown`, folder-opening, and update download/install endpoints
return **403 for any request that does not originate from the machine
running Shakshuka** (`src/routes/route_decorators.py: require_local_request`).

## Input handling & XSS

- Stored text is kept **raw**; every render path escapes
  (JS `Utils.sanitizeHTML`, Jinja auto-escaping, companion app text
  widgets). Tests guard both behaviors.
- SQL access is fully parameterized.
- Task imports are capped at 5 MB; backup restores at 100 MB.

## Rate limiting & brute force

- PIN verification enforces attempt limits with lockout and reports
  remaining attempts.
- Per-endpoint rate limiting is available via the `rate_limit` decorator
  (`src/routes/route_decorators.py`); the mobile pairing flow applies its
  own lockout.

## Reporting a security issue

See `security.txt` or open a private security advisory on the GitHub
repository — please do not open public issues for exploitable findings.
