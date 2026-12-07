# SASSi Rabbit — Shopify storefront

Project brief and working rules for Claude. Snapshot written 2026-12-06 when work moved from
the VS Code extension to the Claude desktop app. Facts marked "as of" can go stale, so verify
them before acting on them.

## What this is

SASSi Rabbit is a Philippine bag brand (backpacks, totes, handbags; the "Black Series" bags are
Apollo, Artemis, Athena and Aries, and Atreus is the flagship product). This repo is their
Shopify storefront. The user (DJ) is the designer/developer building it for the SASSi client
and is new to Shopify, so explain Shopify admin steps one at a time.

- **Store:** `xshymz-0f.myshopify.com`, Basic plan. Basic is the minimum that works: Starter has
  no Online Store channel, so no themes.
- **Public site:** https://sassirabbit.com
- **Live theme:** "SASSi Rabbit Theme", id **164505944293**.
  Editor: https://xshymz-0f.myshopify.com/admin/themes/164505944293/editor
- **Redundant theme:** "SASSi — Corporate Gifting preview" (#166556565733) is no longer needed
  and can be deleted. Ask DJ first.
- **GitHub:** https://github.com/djdelossantos/sassi-shopify (default branch `master`)
- **Figma:** file key `Z2VJB0nDHWWDAYAp3GqTlx` ("E-Commerce Shop"); see `DESIGN-SYSTEM-PLAN.md`.

## Decisions that are settled (don't relitigate)

- **Standard Online Store 2.0 Liquid theme, not headless.** The client has to be able to edit
  content in Shopify's theme editor. Anything content-like goes in section settings or blocks,
  never hardcoded.
- **Custom theme built from scratch** (not Dawn), with a placeholder catalog that has since
  become real.
- **`shopify-theme/` is the only source of truth** (frozen 2026-09-10). `site/` is the original
  Eleventy prototype. It is frozen: no new work there. `.github/workflows/deploy.yml` still
  builds `site/` to GitHub Pages (`djdelossantos.github.io/sassi-shopify/`) on pushes to
  `master`, and that page lagging behind the theme is intended. Don't break that workflow.
- **Markets:** the Philippines launches first, then USA, HK, SG, KR, VN, ID, JP, MY. Store
  currency is PHP. In PH the brand also sells on Shopee, Lazada and TikTok Shop. Shopify
  Payments isn't available to PH merchants, so the planned gateway is **PayMongo** (or Xendit),
  with PayPal and Wise later for international buyers.
- **Customer accounts are OFF** (2026-09-29) and are unlikely to come back.
- **GSAP stays at 3.12.5.** 3.15 broke the preloader counter and Lenis, because they share
  `gsap.ticker`.

## Standing instructions from DJ

1. **Flag Shopify compatibility risks up front.** When adding any effect, animation or
   interaction, say how it behaves on a Liquid theme and offer a workaround. Risk areas: the SPA
   router, theme-editor section reloads (`shopify:section:load` / `:unload` / `:reorder`),
   hardcoded content that should be editable, app scripts conflicting with Lenis/GSAP, and JS
   that assumes a single page lifecycle.
2. **Push to the live theme only explicitly**, with `--only` for the files you changed (see
   "Deploying" below). Never push editor-owned JSON blindly.
3. **Affiliate app reminder.** Once real checkout is live (PayMongo + shipping + taxes, with
   Marketplace buying switched off), proactively suggest adding an affiliate app. First choice
   is **UpPromote** (code-based tracking, manual approval, free tier, its own affiliate
   dashboard, no customer accounts needed). The alternative is GoAffPro. Check whether Shopify
   Collabs is available in PH before recommending it. The app's signup form replaces the Shopify
   Forms block in the Affiliate page's `@app` slot.
4. Commit messages so far are short, plain-English, imperative summaries (see `git log`).

## Repo layout

```
shopify-theme/   the real theme (pushed to Shopify)
  assets/        theme.js (~2250 lines), theme.css (~2170), tokens.css, fonts.css,
                 vendored gsap.min.js / ScrollTrigger.min.js / lenis.min.js, flat images
  sections/      header, footer, intro (hero + brand intro), categories, black-series,
                 lifestyle-grid, featured-collection, affiliate (home strip), image-panels
                 (About bg), main-product, main-collection, main-search, main-cart,
                 cart-drawer, product-recommendations, contact, affiliate-page,
                 corporate-gifting, bir-registration, main-page, main-404
  snippets/      product-card, marketplace-buy, header-submenu (mega menu), swatch-style,
                 button, icon, logo, black-series-bag
  templates/     index, product, collection, search, cart, 404, page, policy.liquid,
                 page.about-us, page.contact, page.affiliate, page.corporate-gifting,
                 page.bir-registered
  config/        settings_schema.json (Brand, Marketplace buying), settings_data.json
  .theme-check.yml  (ImgWidthAndHeight + AssetPreload disabled on purpose)
site/            frozen Eleventy prototype (GitHub Pages only)
brand/           logo SVGs with real fills, for checkout/admin surfaces outside the theme
content/         policy/shipping HTML drafts pasted into Shopify admin
DESIGN-SYSTEM-PLAN.md   Figma design-system build log (v1 components built 2026-07-18)
.mcp.json        figma-desktop (local, read-only) + figma-remote (write) MCP servers
```

## How the theme works (key mechanics)

- **Assets are flat.** Shopify `assets/` has no subfolders and no `@` in filenames, so `@2x` is
  written `-2x` and CSS `url()` paths are flat. Because `asset_url` returns hashed CDN URLs,
  JS can't build asset paths. Liquid emits resolved URLs (for example as JSON) for JS to read.
- **Range settings** must step in multiples of 0.1. For finer control, store a percentage
  integer and divide it in Liquid.
- **SPA router in `theme.js`:** fetch-and-swap navigation with the full-screen orange/white page
  transition. The preloader always counts 00→100 over 1800ms. The router is disabled when
  `Shopify.designMode` is set and hard-navigates checkout, cart, account and `/apps/*` paths,
  plus any page carrying an app-block embed. After a swap it re-runs the new page's JS
  `<script>`s but **must not** revive non-JS scripts such as the PDP variant JSON; doing that
  once killed the swatches. Motion re-init goes through `initMainMotion()` (reverts the
  gsap.context, then refreshes ScrollTrigger). `initMain()` is the per-page init entry point.
- **Cart** is a slide-in drawer using `/cart/*.js` and the Section Rendering API; `/cart`
  redirects into it.
- **Marketplace buying mode** (theme setting `marketplace_mode`, currently ON): add-to-cart is
  replaced by Buy Now, which opens Shopee/Lazada/TikTok buttons (`snippets/marketplace-buy.liquid`).
  The bag icon, cart drawer and /cart are hidden. Links come from product metafields
  `custom.shopee_url` / `custom.lazada_url` / `custom.tiktok_url` and fall back to the shop URLs
  in theme settings. It's temporary until checkout is set up.
- **Colour-grouped product photos:** image alt text "Black" or "Black - side view" (the part
  before " - ") ties a photo to a colour. Otherwise the variant image is used, and failing that
  the photo is shared. Used by the PDP gallery and product cards. Cards show at most 3 colour
  dots, then "N colors".
- **Collection filtering** uses native storefront filters from the **Search & Discovery** app
  (installed). Filters: Color (`filter.v.option.color`) and Product type
  (`filter.p.product_type`, types Backpacks / Totes / Handbags). The type tabs are single-select
  and skip values not in `collection.all_types`; Shopify's index served phantom
  "Backpack"/"Tote" values. When exactly one colour is filtered, cards show that colour's photo
  and link to its variant. Homepage category cards link to
  `/collections/all?filter.p.product_type=<Type>`. Black Series "Shop Now" links to
  `/collections/all?filter.v.option.color=Black`. All Bags lists newest first.
- **Header:** the Shop item is a full-width mega menu (`snippets/header-submenu.liquid`,
  `initMegaMenu`) that closes when one of its links is followed. Mobile uses an unboxed
  product-type dropdown (`initTypeSelect`). A Home link is controlled by the header setting
  `show_home`.
- **Forms:** Contact uses Shopify's contact form. The Affiliate page uses a **Shopify Forms**
  app block in an `@app` slot, restyled by `initShopifyFormsStyle` (obsidian borders).
  Affiliates are approved by hand and get a personal discount code (6% commission).
- **About Us** background is the static `image-panels` section (`about-bg.webp`). The old
  scroll-video and travel-hero frames have been deleted.
- **Preview a page template** with `?view=<suffix>`. The admin template dropdown lists templates
  from the published theme only.

## Workflow

**Local preview**
```
cd shopify-theme
shopify theme dev --store xshymz-0f.myshopify.com     # http://127.0.0.1:9292
```
`theme dev` runs a separate development theme. Nothing reaches the live site until you push.
Shopify CLI 4.9.4 is installed at `%APPDATA%\npm\shopify`. It sometimes throws a transient
"SSL bad record mac" error; retry and it clears. The storefront is public (no password page).

**Editor-owned files: pull before you touch them.** DJ and the client edit content directly in
the live theme editor: favicon, footer join copy, marketplace fallback URLs, homepage images, and
the Affiliate page form. Those edits live in `config/settings_data.json` and `templates/*.json`.
Before theme work, or whenever "admin changes don't show locally":
```
shopify theme pull --store xshymz-0f.myshopify.com --theme 164505944293 --path <scratch dir>
```
Diff that copy against local. Merge live edits in, and pull over local only if local has nothing
newer. Live copies carry an auto-generated `/* IMPORTANT: ... */` header comment; that header
alone is not a real difference.

**Deploying to live**
1. Pull live into a scratch dir and diff it against `shopify-theme/` (above).
2. Push only the changed files:
   `shopify theme push --store xshymz-0f.myshopify.com --theme 164505944293 --only <file> --only <file> ...`
   (add `--nodelete` when in doubt).
3. Order matters when one file depends on another. Push the new template or section before
   deleting anything it replaces.
4. Commit in git afterwards. The habit has been "Bank the live theme…" commits that snapshot
   what's live.

Headless Chrome screenshots work intermittently:
`chrome.exe --headless=new --virtual-time-budget=6000 --screenshot`.

## State as of 2026-12-06

- **Live theme == local `HEAD` (a55746e).** Verified by pulling live and diffing: the only
  differences are Shopify's auto-generated header comments, plus `.theme-check.yml`, which
  exists only locally. Everything below is live.
- **Git:** all work is on branch `theme-pages-and-shared-form-field`, pushed to GitHub on
  2026-12-06 (in sync with `origin`). It hasn't been merged into `master` yet. A PR into
  `master` would also trigger the Pages rebuild of the frozen `site/`, which is harmless.
- Working tree clean.

### Recent work (newest first)
- 2026-11-25: product cards show ≤3 colour dots then "N colors"; on mobile, the Shop page gets
  an unboxed product-type picker; the mega menu closes when a link is followed; mega-menu links
  are one step smaller and the close button is gone; the Shop dropdown became a full-width mega
  menu.
- 2026-11-24: Shop dropdown in header + product-type dropdown on mobile; All Bags newest first;
  banked a month of live editor edits.
- 2026-10-25: **BIR Registered page** (`page.bir-registered` + `sections/bir-registration`).
  The BIR seal is framed as a QR code, with a placeholder shown until the real image is uploaded
  in the editor.
- 2026-10-22/23: **Corporate Gifting page** (`sections/corporate-gifting.liquid`, 545 lines,
  `templates/page.corporate-gifting.json`). It's on the live theme, but the `gift` page still
  uses the default template, so the public and the footer link see the old page. The client
  previews it at https://sassirabbit.com/pages/gift?view=corporate-gifting. **Going public = in
  admin, set the `gift` page's template to `corporate-gifting`.** No push is needed. Don't set
  the page to Hidden, which 404s it for everyone. Check in admin whether this has already
  happened.
- 2026-10-06: domain moved to sassirabbit.com; router script-revival fix; phantom type-tab fix.
- 2026-09-29: Marketplace buying mode, colour-grouped photos, Search & Discovery filters, Home
  nav link, back-to-top, branded 404, About page rebuilt on image-panels.
- Earlier: homepage, PDP, collection, search, cart drawer, Contact, Affiliate, policy pages.

## Open items / likely next steps

- [ ] Merge `theme-pages-and-shared-form-field` into `master` via a PR (ask first).
- [ ] Corporate Gifting: switch the `gift` page template when the client approves. The client
      will then supply a new hero photo and "Why SASSi" photos. Why tiles crop 4:5 on desktop
      and 4:3 on mobile, with white text over the bottom third. They go into the editor image
      pickers; no code change.
- [ ] BIR page: the real seal/QR image is to be uploaded in the editor.
- [ ] Delete the redundant preview theme #166556565733 (ask first).
- [ ] **Checkout setup** (started 2026-12-06), walked through step by step for DJ. Decisions:
      **PayMongo** (client applies as DTI sole prop: DTI cert, BIR COR, owner's ID; payout bank
      account must be in the registered business name). SASSi is **VAT-registered**: prices are
      VAT-inclusive (Settings > Taxes: "All prices include tax", 12%). Shipping via **J&T**, using
      Shopify's own zone/weight rates (the J&T Shopify app is poorly rated; book pickups in J&T's
      portal and paste tracking numbers). Marketplace links go away at launch, but keep the
      `marketplace_mode` setting and snippet as the one-click fallback; don't delete them.
      Cart drawer/cart now read "Subtotal" + "VAT included. Shipping calculated at checkout."
      Status 2026-12-06: client has no J&T account yet, so they'll open a **J&T VIP** account
      (form on jtexpress.ph). Shipping setup waits for that; DJ's team will help the client record
      packed weights per bag type. Confirm the Chinabank payout account is in the business name.
      PayMongo self sign-up was **paused** (2026-12-06): DJ joined the notify list / Talk to Sales;
      fall back to Xendit if that stalls.
      Done 2026-12-06 in admin: business details, policies (published), checkout requires the
      shipping phone number, Philippines tax = 12% VAT with "include tax in prices" ON (all
      verified, only the phone setting was changed). Decided: no VAT on shipping fees ("Charge
      tax on shipping" stays OFF). Client's phone is +63 956 815 9975 (store contact fixed
      2026-12-06). Still open: the policies' "Shipping starts at ₱600" must match J&T rates.
      **Stock: one shared pile across Shopee/Lazada/TikTok/Shopify, synced with BigSeller**
      (decided 2026-12-07). Test BigSeller account registered on DJ's phone; Shopify store
      `xshymz-0f` authorized there (app installed 2026-12-07). Free plan caps at **3 stores**
      (shows 1/3), so the 4th needs a paid plan (Basic, $30.66/mo on the App Store listing).
      BigSeller advises one store per ERP, so disconnect from the test account before connecting
      to a final client-owned account. Marketplace connections are handed to DJ's colleague.
      All 13 products / 60 variants were "Inventory not tracked" as of 2026-12-07; turn tracking
      on (and enter counts at the shipping location) before go-live. Locations: **Soler St (JMTM
      Bldg) = warehouse**, the default location, ships online orders; **SASSi Office (Alvarado
      St) = registered business address only** (shipping off, correct). Both show Shipping
      "Off" until step 5 creates shipping zones. Warehouse address fixed 2026-12-07 to "15 AND 17
      JMTM BLDG. SOLER ST. BRGY. 293 ZONE 28, 1006 Manila" (postcode 1006 confirmed; the location
      *name* was then renamed by DJ).
      **Test theme** "SASSi - Checkout TEST (do not publish)" = **#168694055141** (duplicate of
      live, 2026-12-07) with Marketplace buying OFF. Preview:
      https://sassirabbit.com/?preview_theme_id=168694055141
      Shipping (2026-12-07): General profile fulfils from **SASSi Warehouse (Soler St)** only, one
      zone "Philippines (temporary - replace with J&T)", rate "Standard shipping" ₱600 flat,
      2-7 business days. **Temporary**: replace with J&T rates (weight-based) once the VIP account
      and rate card exist. SASSi Office location was **deactivated** 2026-12-07 and its inventory
      moved to the warehouse (all variants had been stocked only at the office, which made every
      variant unavailable once the warehouse started shipping). Test theme: add to cart + drawer
      ("Subtotal", "VAT included. Shipping calculated at checkout.") verified working.
      **Payments (found 2026-12-07):** iPay88 Philippines Online Payment already installed in
      *Test mode* (likely set up by DJ's colleague; confirm whether SASSi has an iPay88 account,
      which could replace PayMongo). PayPal listed but Inactive. Test checkout on the TEST theme:
      ₱3,990 + ₱600 shipping = ₱4,590, "Including ₱427.50 in taxes" (VAT on product only),
      correct. "Pay now" redirected to sandbox.ipay88.com.ph, which returned a CloudFront **403
      "request blocked"** from DJ's US connection (probably a non-PH block or sandbox config);
      no order was created. iPay88 has no app installed and no account behind it (DJ didn't set
      it up; likely left over from store setup): **turn it off when PayMongo is connected**.
      Shopify's **Test payment gateway** (Bogus) activated 2026-12-07 and a full test order placed:
      **#1001** (Confirmation E1DM4NXXY), TEST ORDER, Atreus Black, ₱4,590, Paid/Unfulfilled,
      email to hello@sassirabbit.com. Cleanup done 2026-12-07: Test payment gateway
      **deactivated**, #1001 **canceled** (refund "Later", no customer email, staff note) and
      **archived**. Real orders will start at #1002. The order showed "Items 0.0 kg": product
      weights are still empty (needed for J&T weight-based rates).
      Installed apps (2026-12-07): BigSeller, Forms, Search & Discovery, J&T Philippines (poorly
      rated, unused; decide once the J&T account exists), Messaging. Shipping admin also warned "2 apps are
      incompatible with Markets"; check before Shopify moves shipping into Markets (July 1, 2027).
      PDP add-to-cart now shows Shopify's 422 message under the button instead of falling back to
      a native post (network errors still fall back). Pushed to the TEST theme 2026-12-07 (with the
      cart Subtotal/VAT note) and verified; **not yet on live**, so push these at go-live:
      sections/main-product.liquid, cart-drawer.liquid, main-cart.liquid, assets/theme.js,
      assets/theme.css, locales/en.default.json, snippets/cart-summary-lines.liquid,
      config/settings_schema.json.
      Cart drawer + /cart show a breakdown (2026-12-07): Subtotal, "VAT (12%) included ₱x",
      "Shipping: Calculated at checkout" (snippet `cart-summary-lines`; rate = theme setting
      Cart > VAT rate, default 12, rounded to the centavo). Checkout itself shows "Including ₱x in
      taxes" under the total; its layout can't be changed on the Basic plan.
- [ ] After checkout: the affiliate app (UpPromote), per standing instruction 3.
- [ ] Not confirmed recently, so check before assuming: the `footer-socials` menu, category
      collections, and full product metafields (`custom.*_url`) on every product.

## Tooling notes

- Figma MCP: `figma-desktop` (read-only, needs the Figma desktop app running with Dev Mode MCP)
  and `figma-remote` (write via `use_figma`; the authorized account is the 8180 Designer Pro
  team). Open Sauce Two is not available to the remote server, so text components built
  remotely fall back to Inter. See `DESIGN-SYSTEM-PLAN.md` for details.
- The `content/` HTML files are drafts of the shipping/refund policy and shipping & returns copy
  that get pasted into Shopify admin.
