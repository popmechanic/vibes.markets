# vibes.markets

A multi-tenant SaaS prediction market platform.

## Tech Stack

- **Frontend**: Single-file React app with Babel transform, Tailwind CSS 4, and Fireproof (local-first database)
- **Backend**: Cloudflare Workers for API and subdomain routing
- **Auth & Billing**: Clerk
- **Hosting**: Cloudflare Pages + Workers

## Architecture

### Subdomain-based Multi-tenancy

- `vibes.markets` → Landing page
- `admin.vibes.markets` → Admin dashboard
- `*.vibes.markets` → Tenant prediction market apps

### Key Files

| File | Purpose |
|------|---------|
| `index.html` | Complete SaaS app (landing, tenant app, admin dashboard) |
| `worker.js` | Cloudflare Worker for subdomain routing and API |
| `wrangler.toml` | Worker configuration |
| `app.jsx` | Standalone prediction market app |

### API Routes

- `GET /api/tenants` - List all tenants
- `GET /api/stats` - Platform statistics
- `POST /api/tenants/register` - Register new tenant
- `POST /webhooks/clerk` - Clerk webhook handler

## Deployment

```bash
# Deploy static site to Cloudflare Pages
wrangler pages deploy vibes.markets --project-name=vibes-market

# Deploy worker
wrangler deploy
```

## Setup

1. Create KV namespace: `wrangler kv namespace create "TENANTS"`
2. Set Clerk webhook secret: `wrangler secret put CLERK_WEBHOOK_SECRET`
3. Configure Cloudflare DNS with wildcard CNAME
4. Set up worker routes in Cloudflare dashboard

See `DEPLOYMENT-LEARNINGS.md` for detailed setup and troubleshooting.

## License

MIT
