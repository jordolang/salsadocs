# Jose Madrid Salsa — Platform Documentation

This repository holds the documentation for the **Jose Madrid Salsa platform**: the
websites, apps and back office that run a salsa company in Zanesville, Ohio. The code
itself lives in a separate monorepo, [`jordolang/josemadridsalsa`](https://github.com/jordolang/josemadridsalsa).

Start here if you want to know what the platform is made of, how the pieces talk to each
other, and where to go next. Everything below was checked against the monorepo at commit
`fd49976` (28 December 2026).

> **Planning in progress.** The full outline for the rest of this documentation, and the
> list of what is stale or missing today, is in
> [`docs/DOCUMENTATION_PLAN.md`](docs/DOCUMENTATION_PLAN.md).

---

## The platform in one minute

Jose Madrid sells salsa four ways: online to retail shoppers, through school and club
**fundraisers**, face to face at **shows and events**, and **wholesale** to shops. The
platform has one app for each of those front doors, all reading and writing **one shared
database**, with **BigCommerce** still doing the retail and fundraising checkout during
the cutover from the old josemadridsalsa.com store.

| What | Who uses it | Where it lives | Code |
|---|---|---|---|
| **Storefront** | Shoppers, wholesale buyers | [www.josemadridsalsa.com](https://www.josemadridsalsa.com), plus the wholesale order form at [wholesale.josemadridsalsa.com](https://wholesale.josemadridsalsa.com) | `apps/storefront` |
| **Admin panel** | Jose Madrid staff | www.josemadridsalsa.com/admin | `apps/storefront/app/admin` |
| **Fundraising site** | Groups raising money and their supporters | [fundraising.josemadridsalsa.com](https://fundraising.josemadridsalsa.com) | `apps/fundraising` |
| **Fundraiser mobile app** | Students and sellers taking orders | App Store and Google Play | `apps/fundraiser-app` |
| **Desktop admin apps** | Staff at the office | Windows installer and macOS disk image | `apps/windows-admin`, `apps/macos-admin` |
| **Self-order kiosks** | Customers at shows | Android tablet or iPad at the booth | `apps/android-kiosk`, `apps/ios-kiosk` |
| **Developer docs site** | Engineers | Its own Vercel project | `apps/docs` (and this repo) |

## How the pieces fit together

```mermaid
flowchart LR
  shopper([Shopper]) --> SF
  supporter([Supporter]) --> FR
  seller([Fundraiser seller]) --> APP
  staff([Staff]) --> DESK
  booth([Customer at a show]) --> KIOSK

  subgraph Vercel
    SF["Storefront + admin + APIs<br/>www.josemadridsalsa.com"]
    FR["Fundraising site<br/>fundraising.josemadridsalsa.com"]
  end

  APP["Fundraiser app<br/>Expo / React Native"] -->|/api/fundraiser-app| SF
  DESK["Desktop admin<br/>Electron / SwiftUI"] -->|loads /admin-desktop| SF
  KIOSK["Kiosk app<br/>Android / iPad"] -->|loads /kiosk| SF

  SF <--> DB[(PostgreSQL<br/>Supabase, via Prisma)]
  FR <--> DB

  SF -->|retail cart hand-off| BC1[BigCommerce main store<br/>hosted checkout]
  FR -->|fundraising cart hand-off| BC2[BigCommerce fundraising store<br/>hosted checkout]
  BC1 -->|webhooks + hourly copy| SF
  BC2 -->|webhooks + hourly copy| SF

  APP -->|Tap to Pay| SQ[Square]
  KIOSK -->|Square Terminal| SQ
  SF -->|paid orders, refunds| QB[QuickBooks Online]
  SF -->|merch orders| PF[Printify<br/>print on demand]
```

The short version of that picture:

- **One database.** Every web app uses the same PostgreSQL database (hosted on Supabase,
  previously Neon) through Prisma. The schema lives in
  `apps/storefront/prisma/schema.prisma`; the fundraising app generates its client from
  that same file.
- **One shared code package.** `packages/core` holds the code more than one app needs:
  Prisma, sign-in and permissions, email, UI pieces, the fundraising domain logic and the
  BigCommerce client. Each app's `@/` import looks in the app first, then in core.
- **The storefront is the hub.** The admin panel, the mobile app's API, the kiosk
  screens, the desktop apps' update feed, every webhook and every scheduled job live in
  the storefront deployment.
- **BigCommerce is the checkout for now.** With `NEXT_PUBLIC_COMMERCE_BACKEND=bigcommerce`,
  a shopper's cart is rebuilt in BigCommerce and they pay on BigCommerce's hosted
  checkout. BigCommerce orders are copied back into the platform's order table by
  webhook, with an hourly job as a safety net. Fundraiser campaign sales keep the
  platform's own checkout, because BigCommerce has no idea of campaign pricing.
- **Square takes in-person cards.** The fundraiser app (Tap to Pay or a Square Reader)
  and the kiosks (Square Terminal) charge through Jose Madrid's Square account.
- **QuickBooks Online is the books.** Paid orders and refunds sync to it hourly.
- **Printify prints the merch.** The `/merchandise` pages read the catalog live from every
  shop on the Printify account (including the one connected to Etsy). Shoppers pay through a
  Square payment link, and the paid order is sent to Printify, which prints and ships it.

## Each app at a glance

### Storefront — `apps/storefront`

The primary Next.js 16 app and the home of almost all product code: the public shop,
customer accounts, cart and checkout, recipes and the Heat Index blog, wholesale, the
staff admin panel (`/admin`), the desktop shell (`/admin-desktop`), point of sale
(`/pos`), kiosk screens (`/kiosk`), about fifty API groups under `app/api`, every
webhook (`stripe`, `paypal`, `square`, `easypost`, `resend`, BigCommerce) and twenty-two
Vercel cron jobs. Customers get a Help Center at `/help` (articles in
`apps/storefront/content/help`, searched locally) and order tracking at `/order-tracking` (order
number and phone, or `/track/<tracking number>`, with a map of the last carrier scan). Wholesale
buyers order by the case (in quarter-case steps) at `wholesale.josemadridsalsa.com`, which serves
the `/wholesale-order` page and leads them into a wholesale account application. Retail
orders have 7 business days of processing and ship on the following Thursday (the cart shows
the date); a cron buys each one's UPS or USPS label through ParcelPath beforehand, and Admin ›
Shipping › Thursday labels prints the week's labels with their packing slips. JMS Connect
(`/api/mcp`) is an OAuth-protected MCP server that lets Claude and other authorized MCP clients
read business data and propose changes for staff to approve.

- **Run:** `npm run dev` from the monorepo root → http://localhost:3000
- **Deploy:** Vercel project `josemadridsalsa`, root directory `apps/storefront`, `main` only.
  The build runs `prisma migrate deploy`, regenerates the Prisma client, seeds
  permissions, then `next build`.

### Fundraising site — `apps/fundraising`

Its own Next.js app and its own Vercel project, replacing the old
josemadridsalsafundraising.com. It serves the fundraising site (home, shop, groups, cart,
sign-up), every public fundraiser page (`/fundraisers`, `/f`), the fundraiser portal and
their APIs. The Battle Arena game and the monthly team battle were removed in December
(josemadridsalsa #861); old `/arena` and `/battle-arena` links redirect to `/groups` and the home
page. Its `/shop` reads the BigCommerce fundraising store live and hands
carts to that store's checkout. Opening a group's page (or a seller's page) credits the cart to
that group and seller, and checkout records that against the BigCommerce cart so the copied order is
credited from it; BigCommerce's checkout answer is only a fallback. Each group page also offers
branded sale kits. A fundraiser sale started on the main site (a seller's link, or a cart filled
in a fundraiser's store) is sent to the group's or seller's page here, so it checks out through
the fundraising store too. `/premium` describes Premium Fundraising Pages (a custom-designed group
page) and takes requests for them; the first, Lucas Ford Racing, is served at
lucasford.josemadridsalsa.com. The
storefront redirects (308) old fundraiser paths here, and this app sends main-site paths
back.

- **Run:** `npm run dev:fundraising` → http://localhost:3001
- **Deploy:** its own Vercel project, `main` only, skipped by `turbo-ignore` when nothing
  it depends on changed.

### Fundraiser mobile app — `apps/fundraiser-app`

One Expo / React Native app (`net.josemadrid.fundraiser`) that every group uses. Approving a
fundraiser turns the app on for the group and emails the organizer a one-time setup link. An
organizer can also ask for the app under Settings › Mobile App in the fundraiser portal, which
adds them to the app's TestFlight group (#946), or tap **I'm an organizer** in the app to have the
group ID and PIN emailed to the fundraiser's address (#938). The
organizer invites sellers with a QR code or link. A seller scans that code (or enters the group
ID and group PIN), picks a personal PIN, and takes orders from four tabs (Home, Orders, Team,
and Manage for the organizer or Account for a seller): a
Square-style register for face-to-face sales, or a phone-order form for delivery later. Every
order takes the customer's name, email and phone and whether it is delivered to the organizer or
shipped to the customer (#969). Sellers who may be under 13 take cash, check or pay later only;
the storefront refuses their card sales (#987). Cards go through Square's Mobile Payments SDK, wired in by a custom config plugin
(`plugins/with-square-mobile-payments.js`). All prices and orders come from the
storefront's `/api/fundraiser-app`. It is **not** an npm workspace; it has its own lockfile.

- **Run:** `cd apps/fundraiser-app && npm install && npx expo start`. Square's native code
  needs a development build (`npx expo run:ios` / `run:android`), not Expo Go.
- **Ship:** EAS Build and Submit (`npm run build:ios`, `npm run submit:ios`, and the
  Android equivalents). Every push to `main` that touches `apps/fundraiser-app` also starts an
  EAS iOS build that auto-submits to TestFlight (the **fundraiser-app-testflight** workflow,
  which needs an Expo access token set as a repository Actions setting; see the workflow file).

### Desktop admin apps — `apps/windows-admin`, `apps/macos-admin`

Native windows onto the real admin panel. Both open the desktop shell at
`https://www.josemadridsalsa.com/admin-desktop` and can reach every admin page from there, so a
new admin feature reaches the desktop the day it deploys. They add native menus,
printing, save dialogs, an offline screen, and on Windows, automatic updates.

They also run the packing bench. With an 80mm receipt printer set up, every newly paid order
from any channel prints an order ticket with its number as a barcode. **Pack & ship** then
takes a scan of that ticket, a scan of every jar going into the box, and once the order is
complete buys the cheapest postage, marks it shipped and prints the label and packing slip.
Labels print on 4×6 label stock or, by default on a new install, on a letter sheet. To
ship in bulk instead, the Orders list (in the browser too) exports any selection, or every
order ready to ship, as one Pirate Ship import file, and its **Packing Slips** button prints
every selected order's slip in one print job. Since release 2.2 every desktop table
sorts by any column with a click on its header. The Orders list also shows each order's
BigCommerce status and filters or changes it, one order or every marked order at a time.

Release 2.3 adds **show checkout** for loading the van before an event: scan the label on
each case (hold Cmd, or Ctrl on Windows, while scanning for half a case), scan or type each
case's date code, and check out onto the show's packing manifest. Release 2.3a adds a
**Fundraiser verifications** queue under Fundraisers that lists new fundraiser sign-ups to
approve or decline in place, with a desktop notification and badge for each new one. Spam
sign-ups that were never approved and have no orders can be removed with **Deny as spam**
(also on the web Fundraiser Accounts page, owner accounts only). Releases 2.3b and 2.3c fix
printing, downloads and uploads in the macOS app, and a **Live Chat** section answers website chat
visitors from the desktop. For shipments that aren't store orders, the web admin's **Bulk
Shipments** page (`/admin/shipping/bulk`) turns one address and a case count into a Pirate Ship
import file with one label per box. Release 2.5 gives the desktop the web admin's silver and red
colors, draws 25 more admin pages natively and opens any other web admin page in a tab. Phone
orders take packs, free shipping and a total override, manual orders can be edited, and a
**Salsa due** page lists the salsa upcoming fundraisers need.

- **Windows:** Electron 44 + TypeScript, packaged by electron-builder as an NSIS
  installer (`JoseMadridSalsaAdmin-Setup-<version>.exe`). Run with
  `npm run start --workspace=@jose-madrid/windows-admin`.
- **macOS:** SwiftUI + WKWebView, built by `apps/macos-admin/build-app.sh` into a `.dmg`.
- **Release:** the **Desktop Apps** GitHub workflow (run by hand, or by pushing a
  `desktop-v*` tag) builds both, signs them when certificates are configured, publishes
  the update feed to Vercel Blob (served through `/api/desktop/updates`), and archives a
  GitHub release.

### Self-order kiosks — `apps/android-kiosk`, `apps/ios-kiosk`

Thin native apps that lock a tablet to the storefront's `/kiosk` page and drive the
receipt printer and barcode scanner. Customers build an order on screen and pay on a
Square Terminal. The Android app builds with Gradle; the iPad app is generated with
XcodeGen.

### Everything else

- **`apps/admin`** is a placeholder that redirects to the storefront's `/admin`. It is not
  deployed.
- **`apps/agent`** is an internal AI operations agent built on the eve framework. It is
  local tooling and is left out of `npm run build`.
- **`apps/docs`** is the Fumadocs developer documentation site that ships with the code.
  See [Where the docs live](#where-the-docs-live).
- **`apps/office-display`** is a git submodule pointing at the separate `jms-office-display`
  repository: the TRMNL e-ink office display server, with its own Vercel project. Clone with
  `--recurse-submodules` to get it and the game submodule below.
- **`apps/salsa-kings-game`** (the separate `Salsa-Kings` repository, #943) is a game submodule
  shown on the not-yet-launched `/games` page (#950). The Lucas Ford Racing page keeps its own
  small race demo; the `apps/lucas-racing-game` submodule was removed in December (#991).
- **`apps/receipt-printer`** is a PowerShell script for the office PC. It polls the storefront's
  `/api/receipt-printer/feed` and prints a receipt on a USB thermal printer for every paid online
  and fundraising order, contact form message and fundraiser sign-up.

## Working in the monorepo

```bash
git clone https://github.com/jordolang/josemadridsalsa
cd josemadridsalsa
nvm use                      # Node 20 per .nvmrc (CI and Vercel use 22)
npm install                  # always from the repo root
cp .env.example .env.local   # fill in DATABASE_URL, NEXTAUTH_SECRET, MASTER_KEY at minimum
npm run db:generate
npm run dev                  # storefront on :3000
```

| Command | What it does |
|---|---|
| `npm run dev:all` | Every web app through Turborepo |
| `npm run dev:fundraising` / `dev:docs` / `dev:admin` | One app on :3001 / :3002 / :3003 |
| `npm run test && npm run lint && npm run type-check && npm run build` | The checks to pass before any pull request |
| `npm run db:migrate` / `db:seed` / `db:studio` | Database migrations, seed data, Prisma Studio |

Production secrets are Vercel environment variables, set per project. Nothing is shared
between the storefront and fundraising projects automatically.

## Where the docs live

This repo holds three kinds of pages:

| Folder | Audience | Where it's published |
|---|---|---|
| `content/help` | Customers | Copied into the storefront at `apps/storefront/content/help` (josemadridsalsa #663) and served at www.josemadridsalsa.com/help. Change both copies together |
| `content/docs/owner-runbook` | The owner | Only here |
| The rest of `content/docs` | Developers and staff | Meant to mirror monorepo `apps/docs` (below) |

There are two copies of the developer documentation today, and they have drifted:

| | This repo (`salsadocs`) | Monorepo `apps/docs` |
|---|---|---|
| Pages | 122 (plus the owner runbook), 8 of them written only here | 184 |
| Last synced | June 2026 | Current |
| Covers BigCommerce, fundraising site, mobile app, kiosks, desktop apps | No | Yes |

**Going forward, pages are written in the monorepo's `apps/docs` and mirrored here** by a
sync job, so a feature and the page describing it ship together. Building that sync is the
first step of the [documentation plan](docs/DOCUMENTATION_PLAN.md). Until it runs, edit
`apps/docs`, not `content/docs` in this repo.

## Running this docs site

This repo is a [Fumadocs](https://fumadocs.dev) site on Next.js 16. Pages are MDX files in
`content/docs`; the sidebar order comes from each folder's `meta.json`.

```bash
npm install
npm run dev     # http://localhost:3000
npm run build
```

`imported/josemadridsalsa-docs/` holds older Markdown notes brought over from the
monorepo in June 2026. They are source material, not published pages.
