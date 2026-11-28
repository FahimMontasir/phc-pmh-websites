# Prottasha websites

Two single-file static sites (logos inlined), deployed with Cloudflare Pages from `main`.

| Folder | Domain | Pages project |
| --- | --- | --- |
| `prottashahealthcare.com/` | https://prottashahealthcare.com | `prottasha-healthcare` |
| `prottasha-multicare.com/` | https://prottasha-multicare.com | `prottasha-multicare` |

Bangla is the default. Visitors outside Bangladesh (by timezone / Cloudflare `loc`) get English; the বাং/EN toggle overrides and is remembered. `?lang=en` / `?lang=bn` forces a language.

## Deploy

Push to `main` → Cloudflare Pages rebuilds both projects automatically (about 30 s). No build step: each folder's `index.html` is served as-is from Cloudflare's edge.
