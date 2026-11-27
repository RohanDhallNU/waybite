# Waybite - Cost Breakdown

How much it costs to run Waybite, and how it stays free.

> Prices are from the Google Maps Platform global pricing list, checked November 2026.
> Google can change pricing, so verify at https://developers.google.com/maps/billing-and-pricing/pricing before raising any limits.

---

## 1. The full stack and what each piece costs

| Service | What Waybite uses it for | Cost |
|---|---|---|
| GitHub | Hosting the code | Free |
| Netlify (free plan) | Hosting the site + Netlify Functions backend | Free |
| Neon Postgres (free plan) | Saved trips, cached route results | Free |
| Wikipedia / Wikimedia | Free photos for landmarks and sights | Free (credit required) |
| Google Maps Platform | Map, routes, places, ratings, photos | Free up to monthly caps (below) |

Google is the only part that can cost money, so the rest of this doc is about Google.

---

## 2. Google Maps Platform - free caps and prices

Free caps reset every month. Prices are per 1,000 requests after the free cap.

| What it does in Waybite | Google SKU | Tier | Free per month | Price after free cap |
|---|---|---|---|---|
| Shows the map | Dynamic Maps | Essentials | 10,000 loads | $7.00 / 1,000 |
| Gets the driving route | Routes: Compute Routes Essentials | Essentials | 10,000 | $5.00 / 1,000 |
| Suggests places while typing start / destination | Autocomplete Requests | Essentials | 10,000 | $2.83 / 1,000 |
| Finds sights and food along the route (with ratings) | Places API Text Search Enterprise | Enterprise | 1,000 | $35.00 / 1,000 |
| One photo per place in the list | Places API Place Details Photos | Enterprise | 1,000 | $7.00 / 1,000 |

**The two to watch:** Text Search Enterprise and Place Details Photos. They have the smallest free caps.

---

## 3. What one trip search uses

One "trip search" = someone enters a start and destination and gets the results list.

| Request | Without optimizations | With lazy-loaded photos | With lazy photos + Wikipedia for sights |
|---|---|---|---|
| Map load | 1 | 1 | 1 |
| Route | 1 | 1 | 1 |
| Autocomplete (typing, debounced) | ~8 | ~8 | ~8 |
| Place searches (sights + food) | 2 | 2 | 2 |
| Google photos | 20 | ~8 | ~4 |

- **Lazy-loaded photos:** a photo is only requested when its card scrolls onto the screen.
- **Wikipedia for sights:** landmarks try a free Wikipedia image first; Google photos are used for restaurants and anything Wikipedia doesn't have.

---

## 4. Monthly cost by number of trip searches

| Trip searches / month | Without optimizations | With lazy photos | With lazy photos + Wikipedia |
|---|---|---|---|
| 50 | $0 | $0 | $0 |
| 150 | ~$14 | ~$1.40 | $0 |
| 500 | ~$63 | ~$21 | ~$7 |
| 1,000 | ~$168 | ~$84 | ~$56 |

How the numbers work (example: 500 searches, lazy photos):
- Photos: 500 x 8 = 4,000. Minus 1,000 free = 3,000 x $0.007 = **$21**
- Place searches: 500 x 2 = 1,000. All inside the free cap = **$0**
- Map, routes, autocomplete: all inside free caps = **$0**

At 1,000 searches, place searches go over their free cap too (2,000 - 1,000 free = 1,000 x $0.035 = $35), which is why the cost jumps.

**Free limit in practice:** with both optimizations, Waybite stays at $0 up to roughly 200-250 trip searches a month.

---

## 5. How Waybite is kept at $0

### Daily quotas (the real safety net)
Set in Google Cloud Console - APIs & Services - each API - Quotas. When a quota is hit, Google blocks extra requests for the day instead of charging.

Daily limit = monthly free cap / 31, rounded down.

| API | Monthly free cap | Daily quota to set |
|---|---|---|
| Maps JavaScript API (map loads) | 10,000 | 300 |
| Routes API | 10,000 | 300 |
| Places API (New) - Autocomplete | 10,000 | 300 |
| Places API (New) - Text Search | 1,000 | 30 |
| Places API (New) - Photos | 1,000 | 30 |

If an API only offers per-minute limits, set those low and rely on the budget alert as backup.

### Other protections
- **Budget alert at $1** - emails a warning. It does not stop charges, which is why quotas matter more.
- **Two restricted API keys:**
  - Browser key (map only) - restricted to the Waybite website address.
  - Server key (routes, places, photos) - stored only in Netlify environment variables, never in the repo.
- **Field masks** - every Places request asks only for the fields Waybite needs (name, location, rating, review count, photo reference). Asking for extra fields can push a request into a pricier tier.
- **Placeholder images** - if the photo quota is hit, cards show a category icon instead of breaking.
- **Caching in Neon** - repeated searches reuse saved route and place IDs instead of calling Google again. Google photos are not stored, since Google's terms restrict saving their content.

---

## 6. When costs would start

- Only if daily quotas are raised above the free amounts.
- Most likely trigger: lots of people browsing photos.
- Before raising quotas, check the pricing page and update this doc.
