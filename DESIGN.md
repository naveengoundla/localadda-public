# LocalAdda Public PWA — Design & Architecture

The customer-facing site: discover local stores by city, browse products, preorder
via WhatsApp, and keep a personal wishlist. Installable PWA, mobile-first.

> Backend API design: see `localadda-backend/DESIGN.md`. Owner/admin dashboard:
> see `localadda-dashboard/DESIGN.md`.
>
> ⚠️ **Next.js 16** has breaking changes vs older versions (see `AGENTS.md`). It
> also uses a **webpack** config, so Turbopack must be disabled — pass `--webpack`
> for both dev and build.

## 1. Stack & deploy
- **Next.js 16 (App Router)** + **React 19** + **TypeScript** + **Tailwind v4**.
- **PWA** via `@ducanh2912/next-pwa` (SW disabled in dev; `/offline` fallback; NetworkFirst for API, CacheFirst for images).
- Output `standalone`; **build = `next build --webpack`**.
- Image optimization: AVIF/WebP; remote patterns for `assets.localadda.com`, `**.r2.dev`.

## 2. Project structure
```
app/                                   # App Router routes
├── page.tsx                           # city picker (force-dynamic)
├── [city]/page.tsx                    # city browse (ISR 300s)
├── [city]/[category]/[store]/page.tsx # store detail (ISR 300s)
├── wishlist/page.tsx                  # wishlist (client-only)
├── offline/page.tsx                   # offline fallback
└── terms|privacy|seller-terms|grievance/   # static legal pages
components/   # CityBrowse, ProductList, OrderBar, WishlistFab, BannerCarousel,
              #   NearMe, CitySearch, RememberCity, CityRedirect, Waitlist, InstallPrompt
lib/          # api.ts, customerAuth.ts, wishlist.ts, maps
proxy.ts      # sticky-city redirect
types/        # City, Store, StoreItem, Category, …
```

## 3. Routes & rendering
| Route | Purpose | Rendering |
|---|---|---|
| `/` | City picker + waitlist; fires sticky-city redirect | **force-dynamic** |
| `/:city` | Browse stores; category tabs, search, near-me (client-side) | **ISR 300s** |
| `/:city/:category/:store` | Store detail, products, preorder, hours, gallery | **ISR 300s** |
| `/wishlist` | Cross-store wishlist + export | client-only |
| `/offline` | Cache-served offline fallback | static |
| `/terms`,`/privacy`,`/seller-terms`,`/grievance` | Legal | static |

## 4. Backend endpoints consumed (cross-app dependency)
Base: `NEXT_PUBLIC_API_URL` (default `https://api.localadda.com`). All public reads
are edge-cached via `next: { revalidate }`. Semantics in `localadda-backend/DESIGN.md §17`.

**Reads (`lib/api.ts`)** — `GET /api/cities`, `GET /api/cities/:slug/stores`,
`GET /api/store/:slug`, `GET /api/cities/:slug/banners`, `GET /api/categories`.
**Waitlist** — `POST /api/waitlist`.
**Customer auth (`lib/customerAuth.ts`)** — `POST /api/customer/auth/redeem-code`,
`POST /api/customer/auth/send-otp`, `POST /api/customer/auth/verify-otp`,
`POST /api/auth/refresh`, `POST /api/auth/logout`.
Only public lists are fetched in SSR/ISR; customer auth happens **client-side** (in `OrderBar`).

## 5. Client-only features (browser storage — no backend)
| Feature | Storage | Notes |
|---|---|---|
| **Wishlist** (`lib/wishlist.ts`) | `la_wishlist` (localStorage) | Cross-store list **with quantities + snapshots**; `useWishlist()` / `useStoreWishlist()`; text + CSV export. Opt-in "♡ Wishlist" mode; **no server, per-device only** (iOS Safari may evict after 7 days unless installed). |
| **Cart** (`components/OrderBar.tsx`) | `la_cart_{slug}` | The ordering-store slice that feeds preorder; same data as the wishlist for that store. |
| **Sticky city** (`proxy.ts`, `RememberCity`, `CityRedirect`) | cookie `la_city` (180d) | `/` auto-resumes the saved city; `?pick=1` forces the picker. Proxy handles browser; client fallback handles cached PWA. |
| **Customer session** (`lib/customerAuth.ts`) | `la_customer_token`, `la_customer_profile` (30d) | short JWT + cached profile; refresh via httpOnly cookie. |

**Funnel:** browse → **♡ Wishlist** (any store, quantities) → `/wishlist` → for
ordering-enabled stores, **Continue to preorder** → unlock (invite/OTP) → pickup/delivery
→ WhatsApp message to the store (cash, offline). Non-ordering stores: Call / Directions / export.

## 6. Local development — run / restart
**Prereqs:** Node 18+, backend on `:8081` (see backend DESIGN §16).
```bash
cd localadda-public
npm install
echo "NEXT_PUBLIC_API_URL=http://localhost:8081" > .env.local   # point at local backend
npm run dev -- --webpack          # http://localhost:3000  (must pass --webpack)
```
- **Why `--webpack`:** Next 16 defaults to Turbopack, but this project carries a webpack
  config, so `next dev`/`next build` error without the flag. Build: `npm run build` (already `next build --webpack`); serve: `npm start`.
- **Restart:** Ctrl-C and re-run, or `kill $(lsof -ti tcp:3000)`.
- The PWA service worker is **disabled in dev**; test install/offline against a production build.
- The whole local stack (backend + this site + dashboard, seeded) can be started with
  `localadda-e2e/scripts/e2e-up.sh`.
