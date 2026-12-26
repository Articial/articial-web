# Articial website family

One Cloudflare Worker currently hosts nine hostname-aware, standalone brand websites from a shared design system. `articial.app` is deployment infrastructure, not the visible parent identity of UTUH or its products. Exact Worker routes preserve the zone's existing proxied DNS while replacing its failing origin response for these hostnames:

- `articial.app`
- `utuh.articial.app`
- `patch.articial.app`
- `intake.articial.app`
- `nett.articial.app`
- `proof.articial.app`
- `relay.articial.app`
- `rove.articial.app`
- `span.articial.app`

For local previews, use `?site=utuh`, `?site=patch`, or another site key.

Canonical URLs use the incoming request origin. The same build can move to future standalone domains such as `utuh.id` without publishing `articial.app` in page metadata.

## How the platform is organized

The repository provides a shared foundation for separate product and brand websites, so the same build/deployment system can support distinct identities without combining the brands into a single public site. The TypeScript source is in `src/`, build and verification tooling in `scripts/`, and routing configuration in `wrangler.jsonc`.

The hostname selects the site at request time; local preview keys let contributors inspect another site without changing DNS.

## Design showcase

| Website | Purpose |
| --- | --- |
| Articial | Independent technology and product practice |
| UTUH | Operational software brand for fragmented work |
| PATCH | Custom systems for workflow gaps |
| INTAKE | Structured order intake from unstructured inputs |
| NETT | Commerce profitability intelligence |
| PROOF | Transaction evidence and audit preparation |
| RELAY | Data normalization and exchange |
| ROVE | Rental asset lifecycle |
| SPAN | Project budget and progress control |

![Original PATCH website hero visual](dist/assets/patch-hero.webp)

*Original PATCH hero asset from the committed website build, shown as a design sample. Not a product screenshot or evidence of a deployed application.*

## Request-to-page architecture

```mermaid
flowchart LR
    A["Brand hostname"] --> B["Cloudflare Worker"]
    B --> C["Static assets"]
    B --> D["Hostname-based metadata and canonical URL"]
    C --> E["Shared HTML, CSS and JavaScript"]
    D --> E
    E --> F["Selected standalone brand site"]
    G["Local preview query"] --> E
```

The Worker selects metadata for HTML responses; the shared client build selects a site using its hostname or a local preview query. Product copy and identity can differ while the deployment foundation stays shared.

## Explore without deploying

After starting `npm run dev`, open the loopback URL printed by Wrangler. Add `?site=articial`, `?site=utuh`, and `?site=patch` in turn. Compare the distinct landing pages, navigation and responsive layouts. The website is a presentation layer; these pages describe product concepts, not proof that the corresponding operational products are live.

## Development

```bash
npm install
npm run types
npm run dev
```

## Verification

```bash
npm run check
npx wrangler deploy --dry-run
```

## Deployment

Deploy a preview without custom domains first:

```bash
npm run deploy:preview
```

Then publish all configured custom domains:

```bash
npm run deploy
```
