# DealDrop — live-feed-ready Android PWA

## What's new
- Loads `deals.json` at startup and refreshes every 30 minutes.
- Rejects malformed deals and non-HTTPS merchant URLs.
- Automatically hides expired offers using `expiresAt`.
- Search, categories, saved deals and voucher copying.
- Publisher tools can import JSON or CSV locally for preview.
- Affiliate links open with `rel="sponsored nofollow"`.

## Important: this is feed-ready, not yet connected to a retailer account
There are no live offers included. You must be approved by a retailer/affiliate network and populate `deals.json` with current offers and the tracking URLs that network gives you. Do not scrape retailer sites or invent discounts.

## Feed format
Use `deals.json` as an array or an object with a `deals` array:
```json
{
  "updatedAt": "2026-12-20T12:00:00Z",
  "deals": [{
    "id": "merchant-item-001",
    "title": "Example product",
    "merchant": "Approved retailer",
    "category": "Technology",
    "emoji": "🎧",
    "discount": "20% off",
    "price": "£39.99",
    "oldPrice": "£49.99",
    "code": "EXAMPLE",
    "url": "https://approved-tracking-link.example/...",
    "expiresAt": "2027-01-15T23:59:00Z",
    "description": "Offer terms in brief"
  }]
}
```
CSV headers supported: `id,title,merchant,url,category,discount,price,oldPrice,code,expiresAt,description,emoji`.

## Automatic updates
Publish the new `deals.json` beside `index.html` on the same HTTPS host. The app checks it every 30 minutes. A real network feed needs a server-side scheduled importer or a trusted integration that refreshes this JSON from your approved feed URL. Do not put affiliate API keys in browser code. The local file importer only changes the current device's view; it does not publish updates to all users.

Awin says its publisher tools include offer discovery and Create-a-Feed product feeds; feed availability depends on advertiser access. Its API documentation describes publisher endpoints for offers, tracking links and performance, while API availability/features depend on account and plan. Apply, get accepted by advertisers, and follow each programme's promotional rules before using its links.

Amazon Associates UK requires at least three qualifying sales within the first 180 days for application review; its Creators API access currently requires 10 qualifying sales in the trailing 30 days. Treat Amazon as a later integration rather than the first live feed.

## Free/low-cost launch
1. Upload these files to a GitHub repository.
2. Enable GitHub Pages (HTTPS) or another static HTTPS host.
3. Apply to affiliate programmes and individual retailer programmes.
4. Add only approved tracking links to `deals.json`.
5. For updates shared by all users, use a scheduled workflow or server-side job to refresh `deals.json`. Keep all secrets server-side.
6. On Android Chrome, open the hosted URL and choose Install app / Add to Home screen.

This is an installable PWA, not a signed Android APK or a Google Play publication. Play Store publication, a server-side importer, analytics and push notifications are separate later tasks.

## Monetisation target maths
At an illustrative £2.50 approved commission per order, £5,000/month would require 2,000 approved orders/month (about 67/day). This is a scenario, not a forecast. Commissions, approval rates, conversion and traffic vary. Track clicks, orders, approved commissions and reversals before making revenue assumptions.

## Disclosure
Add a clear affiliate disclosure near the deals and review UK advertising guidance. Make sure the privacy notice covers analytics/cookies and any personal data collection. Never claim a price or discount is verified unless it is.
