# Agent.md

Rules and notes for any agent working in this repository. Read this first and keep it up to date.

## What this is

The **Premium** plan (₹35,000 and up) of Arogya Medico: a frontend-only sample website for chemists and medical stores in Uttar Pradesh, shown to shop owners to sell them a website. One made-up chemist in Lucknow is built four ways, one repository for each price plan. This one is night blue, Bricolage Grotesque and Hanken Grotesk, coral, 3D pills. React 19, TypeScript, Vite 8. English only. No backend. Part of the freelance portfolio (`Aman-0402/freelancer`) and the leads dashboard (`Aman-0402/business`).

- **Live:** https://aman-0402.github.io/ArogyaMedico-Premium/
- **The four plans:** `ArogyaMedico-Starter`, `ArogyaMedico-Basic`, `ArogyaMedico-Business`, `ArogyaMedico-Premium`. The older `ArogyaMedico` repository is only the page that compares them (https://aman-0402.github.io/ArogyaMedico/) and forwards the old addresses.
- This repository holds the Premium plan. The others are `ArogyaMedico-Starter`, `ArogyaMedico-Basic`, `ArogyaMedico-Business`.

## What it holds

Twenty-three pages: three branches each with its own licence, a price table (PTR, PTC, MRP), a generic alternative finder, customer sign-in (sample code `123456`), order tracking (sample orders AM-1041 to AM-1043), 3D pills and all the shop pages of Business, plus a group dashboard at `#/dashboard` for every branch: sales, stock moves between branches, compliance, reports and a phone preview. The data is made up and is kept in the browser only.

- The dashboard sits at `#/dashboard`, outside the page count. The group data layer is `src/premium/group.ts`. A real group needs a real backend in its place.

## Rules

- **Commit and push after every change.** Conventional commits (`feat:`, `fix:`, `content:`, `style:`, `chore:`). No Co-Authored-By trailer.
- Keep `noindex` on every page. No real business names, prices, photos or people. No invented reviews. No online payment. Pictures are drawn in code.
- Never list or take orders for Schedule H1, narcotic, psychotropic or Schedule X medicines. Schedule H items are marked Prescription needed.
- No cure promises, no results claims, no before-and-after. The site is general information, not medical advice.
- Content width at most 1450px. Very good at 390px with a menu button. No sideways scroll from 320 to 2560px. Respect `prefers-reduced-motion`. Phones get a lighter 3D only after the first touch or scroll (`use3DEverywhere`), never at first paint.
- Every source file keeps the `/*! ... */` copyright block (an HTML comment in html). Put it on every new file.
- Format with `npx prettier --no-semi --single-quote --print-width 140` only on files you changed.
- Run `npm test`, `npm run check`, `npm run build` before each push. Preview needs `npx vite preview --base /ArogyaMedico-Premium/`.
- A visually hidden element (`.sr`) inside a `.scroll` table wrapper needs the wrapper to be `position: relative`, or it escapes the clip and widens the page on phones.
- `src/shared` is a copy: the other three plan repositories have the same files. A change there should be made in all four, or noted here as a difference.
- This plan keeps its own look: night blue, Bricolage Grotesque and Hanken Grotesk, coral, 3D pills. Do not borrow the look of another plan.
- The footer ends with the domain line: "On a real site you buy your own domain, in your own name and with your own ID, for the years you choose. The domain, its renewals and any legal matter about it are yours, not ours." (same meaning as `DOMAIN_NOTE` in the freelancer repo's `src/content/packages.ts`; owner's words, 2026-12-31). Keep it in the footer of every page and in any new demo built from this one.

## Map

| Path | What |
|---|---|
| `index.html`, `404.html` | The page and the not-found page. Both carry `noindex` |
| `src/premium/` | `src/premium/App.tsx` (the 23 pages), `Dashboard.tsx` (the group dashboard), `group.ts`, `shop.tsx` (order, sign-in, tracking), `branches.ts`, `Pills3D.tsx` and `Bars3D.tsx` (lazy, wide screens only), `premium.css` |
| `src/shared/data.js` | The made-up shop, licence, pharmacist, rules, stock list (40 items), branches, the four plans and the plan guide text. `CHOOSER_URL` and each plan's `url` are here |
| `src/shared/sitemap.js` | The one list of pages for each plan, the dashboard page and the menus. Plan cards, the plan guide, footers and tests read it |
| `src/shared/logic.js` | Open status, weekly-update check, expiry, search, alternatives, prices, order message, refill plan. Tested in `test/logic.test.mjs` |
| `src/shared/ui.tsx` | `useNow`, `useRoute`, `QrCode`, `Avatar`, `store`, `use3D` |
| `src/shared/PlanGuide.tsx` | The "What this plan includes" page and the ribbon on top |
| `vite.config.ts` | Base `/ArogyaMedico-Premium/` on build, the content security policy tag, font preloads |
| `recover.ts` | Reloads once by itself if a deploy removed the files an old cached page asks for |

## What the Uttar Pradesh rule asks (December 2026, secondary sources)

The state drug regulator (FSDA) directs every retail pharmacy to run a public website with its name and drug licence number, the licence holder's name and address, the premises address, the pharmacist's name, registration number and picture, and a stock list updated every week. The website address is shown at the billing counter. This plan carries all of it. Written from secondary reports in December 2026; a real shop should read the order itself.

## Making a real shop's site from this

1. Replace everything in `src/shared/data.js` with the shop's real details, licence numbers and pharmacist. Remove "(sample)" labels.
2. Replace the drawn pharmacist (`Avatar`) with the pharmacist's own photo.
3. Update `base` in `vite.config.ts`, the `og:url` and `og:image` links, and the workflow if the repository name changes.
4. Remove `noindex`. Add the shop's real stock list and keep the weekly date honest (the samples show the latest Monday).
5. Where this plan has a dashboard, replace the browser-stored data layer with a real backend before real orders are taken.

## Progress

- 2026-12-30: this plan moved into its own repository, with its own address, workflow and docs. Plan sizes: Starter 5 pages, Basic 12, Business 19 and a dashboard, Premium 23 and a group dashboard. Lighthouse on the built site: accessibility and best practices 100, layout shift 0.
- 2026-12-31: one stock photo on each branch card (Home and Branches, `.bphoto`, `branch-<id>.webp`) and a pharmacist portrait for the licence spots and footer (`Avatar` in `src/shared/ui.tsx` now draws `public/photos/pharmacist.webp`). Photos are Pexels stand-ins credited in `PHOTOS.md`; keep brand names and logos out of frame (the first Aliganj photo showed a store badge and was swapped) and keep the footer line that says they are stock images.
- 2026-12-31: phone pass (the owner said most visitors open the site from a phone). `src/shared/phone.tsx` and `phone.css` are a shared copy (Starter, Basic, Premium and Business have identical files; the chooser has no shop kit): `useHeaderHide` (the header slides away on scroll down, returns on scroll up, at the top and on focus; add `hideClass(head)` to the header class and `onFocusCapture={head.show}`), `useSheet` (page behind the menu is locked, Escape closes), `ContactTiles` (call, WhatsApp, directions: at the top of the phone menu sheet and above the footer), `QuickBar` (call, WhatsApp, order or directions pinned to the bottom of a phone), `Plates` and `FootLicence` (licence and registration numbers each in a mono block), and `use3DEverywhere` (3D at once on wide screens with a mouse; on a phone a lighter renderer after the first touch or scroll, so the first paint and Lighthouse stay fast; `lightRenderer()` gives pixel ratio 1.5 and low power). Whole boxes are links: the box gets `kit-card`, its main link gets `stretch`, and a link with a `translate` or `scale` on hover or press would shrink the tap area, so `a.stretch` resets both. Each look's menu sheet rules use `.head nav a` selectors that also hit the tiles, which is why the tile rules are written `.kit-tiles.kit-tiles a`. A column flex menu with `flex-wrap: wrap` and a max height wraps into a second column: set `flex-wrap: nowrap` in the phone block.

- 2026-12-31: main bundle split. Measured first, on a phone-sized cold load of Home at 4x CPU slowdown: `react-dom` is about 60% of the main bundle's code and our own code the rest, so a split alone can only take 15 to 20% off. The main chunk went from 371 KB (117 KB gzip) to 279 KB (89 KB gzip). Lazy chunks now: `Dashboard` (its CSS loads with it), `later` (`src/premium/later.ts`: every second-level page from `shared/pages.tsx` plus the order, account and track pages from `shop.tsx`), `qrcode` (the QR library, loaded only when a code is drawn) and a shared `truck` icon chunk. `cart.ts` holds the basket store so `App.tsx` can read it without importing the order page. **Rule: never import `./shop`, `../shared/pages` or `./Dashboard` statically in `App.tsx`; they would fall back into the main chunk.** A page that is loading shows `Wait` (`.route-wait`, 60svh high) so the footer does not jump. After the first touch or scroll the `later` chunk is fetched in the background, and the Group dashboard link warms its chunk on hover, focus and touch, so a real visitor rarely waits; Lighthouse never touches the page, so it never pays for them. `recover.js` already reloads once when a lazy chunk 404s after a deploy (tested). The CPU profile of an unminified build found two bigger costs than the bundle size. (1) `use3D()` made a WebGL2 context on every phone to answer a question the media query had already answered, and Home calls it twice (once inside `use3DEverywhere`): about 130 ms at 4x. Phones now return after the media query, and the probe runs at most once. (2) `istParts` built an `Intl.DateTimeFormat` for Asia/Kolkata; its first use costs about 90 ms at 4x while the zone database loads (caching the formatter changed nothing). It is now UTC+5:30 arithmetic, since India has no daylight saving; checked equal to the Intl version on 300,007 dates including year, leap-day and 18:30 UTC edges. Result, 15 interleaved cold loads at 4x: busy main thread median 1337 to 1260 ms; the JavaScript part fell from about 277 to 185 ms. The native part (layout, style, paint, image and font decode, about 1,060 ms) did not move and is the next place to look. Checks: every route at 390 and 1440 pixel-identical to the old build (all 26 routes, then the dashboard, rules and order pages again at 320, 768, 1024, 1920 and 2560; the only diff is the QR block, which encodes the page address and so differs by port, and its SVG is identical on one port), basket carried into the lazy order page, QR box still 150 square, no console errors, tests 21 pass, tsc clean. Gotcha: `ui.tsx` and `logic.js` are shared copies. Starter, Basic and Business got the same two files later on 2026-12-31 (committed content is byte-identical in all four), so a change to either goes into all four.
- 2026-12-31: page-change reveal. `src/shared/pageflow.tsx` and `pageflow.css` are a shared copy (same committed content in Starter, Basic, Business and Premium): `PageFlow k={route}` wraps the routes inside `main`, and every page after the first opens top-down while it rises a little (a `clip-path` wipe sized in screen heights plus a `transform`, 520 ms on a wide screen and 440 ms under 48rem; no opacity, so contrast checks never see half-faded text; nothing on the first page of a visit, with reduced motion or in print; the page has no clip or transform once it ends). It remounts per page, so in-page query changes do not replay it and Back and Forward do. A page whose code is still loading shows its `Wait` holding page (`.pf-wait`, 60svh high), so the footer does not jump; this replaced the local `Wait` and `.route-wait`. `useWarm(loadLater)` replaced the `useEngaged` timer and also starts on a mouse move, so a desktop visitor gets the pages before the first click. The group dashboard opens through `PageFlow` too (`k="dashboard"`), and its link still warms the chunk on hover, focus and touch. Main chunk 279.0 to 279.5 KB. Checks: tsc, 21 tests, build; phone, desktop and reduced-motion runs (class, animation name, no overflow, scroll at the top, clip and transform gone afterwards); dashboard chunk not fetched before the link is touched; a slow chunk shows the holding page at 506 px with the footer below; every route at 390 and 1440 against the build before this change (see the freelancer AGENTS.md entry for the result).
- 2026-12-31: going back to the plan chooser has the curtain too. `useCurtain(CHOOSER_URL)` in `src/shared/pageflow.tsx` (called once in `App.tsx`, before any early return) watches plain left clicks on any link to the chooser (the ribbon, the footer line, the plan page button), closes `.pf-curtain` (the chooser's ink colour, a transform from the top of the screen, 260 ms, z-index 300 above the opening screen's 200) and loads the chooser 270 ms later. Reduced motion, new-tab clicks and print follow the link at once, a second click while the curtain is down is ignored, and `pageshow` removes the curtain when Back restores this page from the back-forward cache. Reaching for such a link (pointer, focus or touch) adds one `<link rel="prefetch">` for the chooser, same site only. The links need no marking, so a new link to `CHOOSER_URL` gets it for free. Main chunk grew about 1.3 KB. Checks: tsc, 21 tests, build; ribbon and footer links on a phone, a desktop and with reduced motion (no curtain at rest, one curtain after the click, arrival at the chooser, no errors).

## Copyright header

Every source file starts with the copyright notice from LICENSE (`/*! ... */` in ts, tsx, js, mjs and css; an HTML comment in html). Put the same notice at the top of every new file and never remove it.
