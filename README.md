# EZ Stop Liquor & Market — website

Static site, deploy-ready for a free vercel.app subdomain.

## Deploy checklist
1. Create the Vercel project (e.g. `ez-stop-liquor`) and note its address, e.g. `https://ez-stop-liquor.vercel.app`.
2. Replace every `__BASE_URL__` token with that address (no trailing slash) in:
   `index.html`, `lotto.html`, `beer-wine-spirits.html`, `special-orders.html`, `sitemap.xml`, `robots.txt`.
   Example: `grep -rl __BASE_URL__ . | xargs sed -i 's|__BASE_URL__|https://ez-stop-liquor.vercel.app|g'`
3. Deploy the folder as-is (no build step).
4. Verify: homepage, all 3 topic pages, favicon, og:image preview.
5. Then update Google Business Profile website field + Instagram bio link, and submit `sitemap.xml` in Google Search Console.

## Facts baked in (owner-confirmed)
- 2020 Eureka Rd, Wyandotte, MI 48192 · (734) 246-2322 · @ezstopliquorstore
- Hours (confirmed Dec 11, 2026): Mon 9–11, Tue 9–10, Wed 9–11, Thu–Sat 9–midnight, Sun 9–11
- Google 4.9★ / 40 reviews (update schema + hero if this changes)
- Only price on site: minis $2.49 mix & match. No spirits deal language (MLCC).
