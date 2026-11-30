# Tax Swami — taxswami.com

Website for Tax Swami, Tax & Legal Advisors (Delhi).

Static site: no build step, no database, no server code. Hosted on Vercel.

## Structure

```
website/                    everything that gets published
├── index.html              Home
├── about/                  About
├── contact/                Contact (form → info@taxswami.com)
├── career/                 Careers (form → info@taxswami.com)
├── business-registration/  Service pages, one folder per page,
├── licenses/                 each with its own index.html
├── filing-returns/
├── audit-assurance/
├── advisory-consultancy/
├── trade-patent/
├── litigation/
├── income-tax/ …           Tax Resource Bank pages (quick links, GST/VAT links,
├── important-links/          important links, calculators, etc.)
├── sitemap.xml, robots.txt
└── assets/
    ├── site/               the site's own images, fonts and page scripts
    ├── fonts/              Google Fonts files
    ├── framer-app/         Framer runtime scripts
    └── framer-editor/      Framer helper script
vercel.json                 hosting config + redirects for old URLs
```

## Editing text or links

The site was designed in Framer and exported as static files. Every piece of
text and every link appears in **two** places, and both must be changed:

1. the page's `website/<page>/index.html` (what loads first), and
2. that page's script in `website/assets/site/sites/7cvzbJlANcs8DAw5mEN5fe/*.mjs`
   (what the page shows once it has finished loading).

Search for the exact old text or URL across `website/` and replace every match.

## Run locally

```bash
python3 -m http.server 8000 --directory website
```

Then open http://localhost:8000

## Deploying

Push to the `main` branch. Vercel deploys automatically within a minute.

## Email and forms

- Contact and Careers forms post to [FormSubmit](https://formsubmit.co) and
  arrive at **info@taxswami.com**.
- The info@taxswami.com mailbox is on **Zoho Mail**.
- Domain DNS is at **GoDaddy**: the A record points to Vercel, and the MX
  records (`mx.zoho.in`, `mx2.zoho.in`) and SPF (`v=spf1 include:zoho.in ~all`)
  point to Zoho.

## Live site

https://taxswami.com
