# Retired Hara services

These snapshots came from `hara-lang/hara` at local checkpoint `bf664e80` during
the workspace component migration. They are retained for provenance and contract
reference only and must not be deployed.

- `registry-api` was replaced by the active `hara-lang/hara-identity` and
  `hara-lang/hara-packages` Netlify services.
- `platform-cloudflare` was the earlier Worker implementation of those service
  origins. Its Wrangler file is deliberately named `wrangler.reference.jsonc`,
  so Wrangler cannot discover and deploy it implicitly.

The `id.hara-lang.org` and `packages.hara-lang.org` domains remain exclusively
owned by their current Netlify-backed repositories.
