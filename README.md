# ZineHub

ZineHub is a static, multi-page HTML and CSS site. It has no build step or server-side runtime.

## Deploy to Vercel

1. Import this repository into Vercel.
2. Set the **Framework Preset** to **Other**.
3. Leave the **Root Directory** as `./`.
4. Leave **Build Command** and **Output Directory** empty. Vercel serves the project files directly.
5. Deploy.

Vercel rewrites `/` to the existing `Index.html` homepage, so no framework or build step is needed. Its `cleanUrls` setting also makes pages available without the `.html` suffix, for example `/Movies` and `/Seats`. Existing `.html` links continue to work. Legacy `/Home.html` and `/Index.html` URLs redirect to `/`.

Keep image references under `Images/` and use the exact filename casing; Vercel's production filesystem is case-sensitive.
