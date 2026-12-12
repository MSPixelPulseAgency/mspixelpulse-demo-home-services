# NorthStar Home Services Demo

A mobile-first React + Vite demo website for MSPixelPulseAgency home service clients.

## Commands

```bash
npm install
npm run dev
npm run build
```

## Demo Details

- Brand: NorthStar Home Services
- Location: Toronto, Ontario, Canada
- Phone: +1 (000) 000-0000
- Email: hello@mspixelpulse.com

This is a fictional demo website. Services, prices, reviews, and contact details are placeholders only.

## Website and demo management

- **Live Website:** [https://homeservices.mspixelpulse.com](https://homeservices.mspixelpulse.com)
- **Original Vercel URL:** `https://mspixelpulse-demo-home-services.vercel.app` (redirects to the live website)
- **MSPixelPulse Projects:** [MSPixelPulse Projects](https://mspixelpulse.com/projects)
- **Aurelion Demo Library:** [Private Demo Management — Owner Access Required](https://mahakpatel.com/play/ai?view=demo-library)

The category subdomain is the primary public demo link; the original Vercel address redirects to it (`vercel.json`).

The demo is public but not indexed: `vercel.json` sends `X-Robots-Tag: noindex, follow` on every route, `index.html` has the matching robots meta tag, and `public/robots.txt` allows crawling so the noindex can be seen. There is no sitemap. Review cards are labelled "Sample review" and carry no star or number ratings. The Aurelion link is an owner-only management interface and does not grant access.
