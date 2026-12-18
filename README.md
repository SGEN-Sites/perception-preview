# Perception Cannabis: website redesign preview

A redesign preview for Perception Cannabis, the neighborhood dispensary at 7000 N Clark St, at Clark and Lunt
in Rogers Park, Chicago. The structure follows The Travel Agency, with education, location and local search
pages informed by RISE Cannabis (structure only: none of their text, images or branding).

**Preview:** https://sgen-sites.github.io/perception-preview/ (633 pages; every page is `noindex` and
robots.txt blocks crawlers)

| Start here | Link |
|---|---|
| Home | https://sgen-sites.github.io/perception-preview/ |
| The menu, 444 products | https://sgen-sites.github.io/perception-preview/location/perception/ |
| Flower, with products on the page | https://sgen-sites.github.io/perception-preview/location/perception/flower/ |
| Deals by day of the week | https://sgen-sites.github.io/perception-preview/location/perception/deals/ |
| Brands, 117 | https://sgen-sites.github.io/perception-preview/brands/ |
| The Rogers Park store | https://sgen-sites.github.io/perception-preview/locations/illinois/rogers-park/ |
| Guides | https://sgen-sites.github.io/perception-preview/learn/ |

## What is live and what is a demo

- **Ordering:** this preview takes no orders. Every Order button opens that product on the store's own live
  menu at perceptioncannabis.com, where orders are placed. Please don't send test orders.
- **Snapshot:** products, prices, stock and deals are a copy of the live menu from December 18, 2026. The
  live menu sets the real price.
- **Filters, search, sort and the shortlist** run in the browser on that snapshot. The shortlist stays on
  the visitor's device.
- **Phone, maps and Instagram** open the store's real channels.
- **St. Paul, MN** is shown as coming soon, as on the live site. It is not open.

## Content

- Products, categories, brands, filters, deals, store facts and the legal text come from the live site, at
  the same addresses where possible (the menu, categories, products and legal pages). The old category
  search addresses forward to the new category pages.
- New pages (guides, strain types, Illinois law, FAQs, locations, directions, neighborhoods, about,
  community, events, careers, press and savings) use facts from the store's website, the 49th Ward office,
  the Loyola Phoenix, Illinois state sources and OpenStreetMap.
- Neighborhood photos are from Wikimedia Commons, credited on each photo and on the credits page. Map data
  © OpenStreetMap contributors, ODbL.
- 20 images were made with an AI image model and one short clip with an AI video model. The larger ones are
  tagged "AI image" or captioned as AI where they appear, and every one is listed on the credits page. None
  of them shows the store, its staff or its stock.

## Technology

- A static site: HTML, CSS and a little JavaScript, with no framework and no tracking. Fonts: League Spartan
  and Onest, self-hosted.
- This repo holds the built site only.
- Motion follows the visitor's reduced-motion setting. Without JavaScript every text and image still shows.
- Lighthouse on December 18, 2026 (local build, four pages): speed 96 to 98 on phones and 100 on desktop;
  accessibility and best practices 100.
