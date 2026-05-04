# Do Anything For A Refund — Landing page

Single-file HTML landing page for **doanythingforarefund.com**, the dispute-recovery product suite for Airbnb hosts and guests. Reuses the dark/gold premium aesthetic from ATL STR Network.

## Status

- [x] Page built — `index.html` is a self-contained 5-product landing page with hero, who-it's-for, product grid, critical deadlines, ATL STR cross-sell, and footer.
- [x] Product A (DIY Dispute Kit, $47) — Stripe link wired live: `https://buy.stripe.com/6oUcN4gV0aqs85K6lx0oM0h`
- [ ] Products B–E + bundle — buy buttons currently `href="#"` with `data-stripe-todo` attributes. Joy needs to paste 5 Stripe payment-link URLs.
- [ ] Domain DNS — `doanythingforarefund.com` is owned. Pick host (Cloudflare Pages mirrors the MyAIMarketplace setup).
- [ ] After deploy, post one of the FB-group marketing angles from the Notion strategy page.

## Filling in the missing Stripe links

Search `data-stripe-todo` in `index.html`. Five buttons need their `href="#"` replaced with the real `https://buy.stripe.com/...` URL. The `data-stripe-todo` attribute names which product:

| `data-stripe-todo` value | Product | Price |
|---|---|---|
| `dfy-filing-197` | Done-For-You Dispute Filing | $197 |
| `reinstatement-297` | Account Reinstatement Service | $297 |
| `audit-97` | Dispute Audit | $97 |
| `proof-bundle-127` | Airbnb Proof Bundle | $127 |
| `complete-bundle-497` | Complete System Bundle | $497 (future) |

Once a button has its real URL, the `[href="#"]` CSS rule auto-removes the dimmed/disabled styling — no other change needed.

## Deploying

Three options, fastest first:

1. **Cloudflare Pages (recommended)** — match the MyAIMarketplace setup. Create a Pages project pointing at this repo, branch `main`. DNS for `doanythingforarefund.com` already on Cloudflare? Add the custom domain in Pages settings; SSL is automatic.
2. **Netlify** — drag-and-drop the folder at app.netlify.com/drop, then connect `doanythingforarefund.com` in domain settings.
3. **DigitalOcean droplet** — add an nginx server block with `server_name doanythingforarefund.com;` pointing at `/var/www/refund` containing this file. Same droplet as the course platform.

## Local preview

```bash
cd projects/do-anything-for-a-refund
python -m http.server 8080
# visit http://localhost:8080
```

## Files

- `index.html` — the landing page (single file, all CSS inline, no JS deps)
- `README.md` — this file

## Related

- Notion strategy: https://www.notion.so/347ba8e2253d81ceb865d9b27b33a7e9
- Notion task: https://www.notion.so/347ba8e2253d8103a843dd91b4ce54ec
- Cross-sell to: https://atlstrnetwork.com
- DIY Kit content (delivered via Gumroad): https://www.notion.so/347ba8e2253d81e7a553e87b634dbdf4
