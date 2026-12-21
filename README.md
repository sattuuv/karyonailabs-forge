# Karyon Forge

Showcase of shippable apps & bots by Karyon AI Labs — live at forge.karyonailabs.org.

Static site in `public/`, deployed on Cloudflare Workers (assets), same pattern as karyonailabs-guides.

## Launch checklist (pending Satyendra's go-ahead)
1. Push this folder to `sattuuv/karyonailabs-forge` (repo created 2026-12-21, currently empty).
2. Cloudflare Workers & Pages → connect repo, deploy command `npx wrangler deploy`, custom domain `forge.karyonailabs.org`.
3. Add "Forge" tab/link on karyonailabs.org main site.
4. Before linking KYmlbb / nwg-bot repos publicly: rotate + purge the committed `.env` secrets (audit 2026-12-21) — cards intentionally have no repo links yet.
