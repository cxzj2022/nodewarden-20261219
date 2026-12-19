# Deployment notes — bb.ccc158.ggff.net

This fork tracks the vault server deployed at
https://bb.ccc158.ggff.net (Cloudflare Worker `vlt-6nf7y1ix3c`).

- Upstream: https://github.com/shuaiplus/nodewarden (LGPL-3.0)
- Fork created: 2026-12-19 (repository name carries the date suffix
  per the owner's fork-naming rule)
- Currently deployed build: upstream commit
  `b5931f9c61889127d3e0e24bcf9f1727500688db` (2026-12-10),
  package version 1.8.2; upgraded 2026-12-19 from `954bd05`
  (2026-11-21) after local tests passed, production routes verified.
- Local change vs upstream: `wrangler.kv.toml` carries the deployment
  configuration (random Worker name `vlt-6nf7y1ix3c`, D1 database
  `vlt-6nf7y1ix3c-db`, KV namespace `vlt-6nf7y1ix3c-attachments-kv`).
  No application code was changed. Resource IDs are redacted in this
  public fork; fill `database_id` and the KV `id` from the Cloudflare
  console before deploying.
- Storage mode: KV (no R2, no payment method). Single attachment/Send
  file limit 25 MiB.
- The runtime Secret `JWT_SECRET` is NOT in this repository; it lives
  only in the Cloudflare Worker's Variables and Secrets settings.
  Any redeploy must set it again (32+ random characters) before the
  first account can register.

## Redeploy sketch

1. `npm ci && npm run build`
2. `npx wrangler deploy --config wrangler.kv.toml --dry-run` to bundle,
   or deploy directly with Wrangler using the same config.
3. Ensure D1/KV bindings in `wrangler.kv.toml` point at existing
   resources (reusing them keeps existing vault data).
4. Set the `JWT_SECRET` runtime Secret in the Worker settings.
5. Attach the custom domain and disable the workers.dev subdomain.
