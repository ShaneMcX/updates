# updates

App updates and downloads. A push to `main` publishes the same files in two places:

| Address | Host | Used by |
| --- | --- | --- |
| `updates.atomicpug.com` | Cloudflare Workers (`wrangler.jsonc`) | McMarkdown after 2.2.2 |
| `updates.mcx.page` | GitHub Pages (`CNAME`) | McMarkdown 2.2.2 and earlier |

Keep both working: a copy of the app always checks the address it was built with, so without the old one, older copies never hear of new versions.
