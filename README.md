# Arogya Medico: Premium plan

A frontend-only sample website for a chemist in Uttar Pradesh, made to show shop owners what the **Premium** plan (₹35,000 and up) buys. It is one of four plans, each in its own repository.

- **Live:** https://aman-0402.github.io/ArogyaMedico-Premium/
- **All four plans side by side:** https://aman-0402.github.io/ArogyaMedico/
- **Part of:** the freelance portfolio at https://aman-0402.github.io/freelancer/ (Work page)
- **Want a site like this?** Pick the features and send them on WhatsApp: https://aman-0402.github.io/freelancer/work/arogya-medico/start/
- **Dashboard:** `#/dashboard`

> The shop, pharmacist, licence numbers, medicines, brands and prices are made up.

## What is in it

Twenty-three pages: three branches each with its own licence, a price table (PTR, PTC, MRP), a generic alternative finder, customer sign-in (sample code `123456`), order tracking (sample orders AM-1041 to AM-1043), 3D pills and all the shop pages of Business, plus a group dashboard at `#/dashboard` for every branch: sales, stock moves between branches, compliance, reports and a phone preview. The data is made up and is kept in the browser only.

The page "What this plan includes" (`#/plan`) lists every page and what is left for the next plan. The page list is one file, `src/shared/sitemap.js`.

## The Uttar Pradesh rule

The state drug regulator (FSDA) directs every retail pharmacy to run a public website with its name and drug licence number, the licence holder's name and address, the premises address, the pharmacist's name, registration number and picture, and a stock list updated every week. The website address is shown at the billing counter. This plan carries all of it. Written from secondary reports in December 2026; a real shop should read the order itself.

## Run it

```
npm install
npm run dev
npm test
```

## Copyright and license

Copyright (c) 2026 Aman Raj (GitHub: Aman-0402). All rights reserved. This is a proprietary demo. You may view the live site, but the code, design and text may not be copied, reused or used to train or prompt AI tools without written permission. See [LICENSE](LICENSE). Libraries keep their own licenses. To ask for permission or a website like this: https://aman-0402.github.io/freelancer/contact/
