# joviseo.vercel.app — Joviseo landing page

Source for the static landing page of Joviseo's Framer code components and templates.
Plain HTML, CSS and one inline script — no build step, no dependencies.

## Pages

- `index.html` — landing page: Templates, Components (paid and free), Plugins, featured Scroll To Top Ring demo, Features, How buying works, Pricing and FAQ
- `refund.html` — Refund Policy
- `terms.html` — Terms of Service
- `privacy.html` — Privacy Policy
- `style.css` — all styles
- `images/` — template covers and component screenshots

## Products listed

Paid Framer code components (Polar checkout links are on each card and in the Pricing section):

| Component | Price | Framer Marketplace | Live demo |
| --- | --- | --- | --- |
| Bento Grid Pro | $15 | https://www.framer.com/marketplace/components/bento-grid-pro/ | https://joviseo-scroll-to-top.framer.website/bento |
| Review Wall Pro | $12 | https://www.framer.com/marketplace/components/review-wall-pro/ | https://joviseo-scroll-to-top.framer.website/testimonials |
| Klaviyo Growth Pro | $24 | https://www.framer.com/marketplace/components/klaviyo-growth-pro/ | https://joviseo-scroll-to-top.framer.website/klaviyo |
| Studio Quote Planner | $19 | https://www.framer.com/marketplace/components/studio-quote-planner/ | https://joviseo-scroll-to-top.framer.website/studio-quote |
| ROI & Savings Pro | $17 | https://www.framer.com/marketplace/components/roi-savings-pro/ | https://joviseo-scroll-to-top.framer.website/roi |
| Logo Marquee Pro | $12 | https://www.framer.com/marketplace/components/logo-marquee-pro/ | https://joviseo-scroll-to-top.framer.website/marquee |
| Scroll To Top Ring, Before After Compare, Hover Spotlight Card, Countdown Timer, Live Pricing Toggle, Live Pricing Slider, Article TOC, Article Image Zoom, Quick Order Cart, Exit Offer Popup, Searchable FAQ, Sticky CTA Bar, Coupon Code Box, Feature Tabs, Animated Chart, Synced Carousel, Live Pricing Table, Synced Deck, Store Locator Map, Store Locator — Google Maps Edition, Chapter Video Player, Column Switcher, Synced Globe, Glide Mega Menu, Stay Quote Calendar, Living Landscape Pro, Stepwise Form Pro, Stepwise Form for Framer Forms, Warp Scroll Gallery | $5–$29 | https://www.framer.com/@joviseo-kim/ | on each card |

Templates:

| Template | Price | Live preview | Checkout |
| --- | --- | --- | --- |
| Veloce Launchpad — AI SaaS landing template | $49 | https://veloce-ai.framer.website | https://buy.polar.sh/polar_cl_qlC4IlYCtineJdjv3ygk4VeopbCy4N1W5VDpF3ljl0K |
| Notewell Journal — blog and help center | $49 | https://notewell-journal.framer.website | https://buy.polar.sh/polar_cl_iqLiqDSglmlyixu1rZSsps9pFAaLQ9NwhsuKX3VJGgg |
| Nestwell — guesthouse direct booking | $59 | https://nestwell-stay.framer.website | https://buy.polar.sh/polar_cl_IhBHpwxxeoDEl8y9vvJxiClCwGBiAmXUYQdRR17xxii |

Framer plugins (license key from Polar, unlocked inside the plugin):

| Plugin | Price | Framer Marketplace | Checkout |
| --- | --- | --- | --- |
| SEO & Meta Audit Pro | $19 | https://www.framer.com/marketplace/plugins/seo-meta-audit-pro/ | https://buy.polar.sh/polar_cl_HVdzwJBvyCEBqrlPrWNTRvD2AzqAxQF2Rausq0HWN7j |
| Style Guide Generator | $15 | https://www.framer.com/marketplace/plugins/style-guide-generator/ | https://buy.polar.sh/polar_cl_1Mxk5qm0XlguYham8wAGUaa27y1oS2k6ivikS1mJTKC |

33 paid components plus the 2 above make 35 paid components (the hero says "thirty-five are paid").

Free components (10) link straight to the Framer Marketplace listing.

## Deploying with Vercel

Import this GitHub repository (`joviseo/vercel`) in the Vercel dashboard for the `joviseo`
project. Framework preset: **Other**. No build command and no output directory are needed —
the files are served as they are from the repository root. Every push to `main` redeploys.

## Notes for editing

- Every paid product appears twice in `index.html`: once as a card in the Components or Plugins
  grid and once in the Pricing grid. Update both when adding or removing a product.
- Checkout buttons are marked with `<!-- CHECKOUT -->` and point to Polar checkout links
  (`https://buy.polar.sh/...`).
- Component and plugin card screenshots in `images/` are 1200 × 472 JPEGs (the card demo area is
  200px tall) and use `class="crop-left"` so the left side stays visible on narrow screens. They
  are the top band of the 1200 × 900 marketplace thumbnail (plugin screenshots are 1600 × 1200,
  scaled to 1200 wide first).
