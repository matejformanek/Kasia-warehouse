# 0108 — analytics host gets the apex's HSTS + header stripping; CAA record recommended

**Date:** 2026-12-10
**Decider:** Matej
**Status:** Active (amends 0105 § Headers; CAA part is a DNS action outside the repo)

## Context

A read-only TLS/headers audit on 2026-12-10 found the apex (`kasia.cz`) clean
(TLS 1.2/1.3 only, ECDSA cert, AEAD ciphers, HSTS, nosniff, no `Server`), but
`analytics.kasia.cz` (Umami behind Caddy) lacked HSTS and advertised
`X-Powered-By: Next.js` and `Via: 1.1 Caddy`. 0105 put the header block on the
apex only. There is also no CAA record on `kasia.cz`.

## Options considered

1. Leave the analytics host as is (it is a login page, low value).
2. Copy the apex's `header { … }` block onto the analytics host (HSTS without
   `includeSubDomains`, strip `Server` / `X-Powered-By` / `Via`).
3. Add `includeSubDomains` on the apex HSTS — rejected, 0105 keeps subdomains
   independent.

## Choice

Option 2. Umami's own CSP is left untouched (it ships one). Separately,
add a DNS CAA record `0 issue "letsencrypt.org"` on `kasia.cz` at the DNS
provider (not managed in this repo) so no other CA can issue for the domain.

## Rationale

Consistent transport hardening on every public host; no behaviour change for
users. Caddy keeps renewing via Let's Encrypt, so the CAA record must allow it.

## Consequences

- Editing the Caddyfile needs a proxy recreate (RUNBOOK § 5b); deploy does this.
- HSTS on `analytics.kasia.cz` is pinned for a year: the host must stay HTTPS.
- CAA must keep `letsencrypt.org` or renewals fail.
