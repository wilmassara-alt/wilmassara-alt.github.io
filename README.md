# wilmassara.com

Astro site for Wil Massara, Gen Z keynote speaker. Copy and data live in `src/data/site.ts`; blog posts are markdown in `src/content/blog`; photos in `src/assets/photos`; the showreel and hero loop in `public/media`.

## Run locally

```bash
npm install
npm run dev
```

## Deploy

The site is published from the `gh-pages` branch of `wilmassara-alt/wilmassara-alt.github.io`. After any change:

```bash
git add -A && git commit -m "Describe the change" && git push && npm run deploy
```

`npm run deploy` builds the site and force-pushes `dist` to `gh-pages`. GitHub Pages serves it within a minute at https://wilmassara-alt.github.io/ and, once DNS is set, at https://wilmassara.com/. (A GitHub Actions version of the deploy is kept in `deploy-notes/` for later; it needs a token with the `workflow` scope, which the Claude Code token on this Mac does not have.)

## Launch checklist

1. Deployed from the `gh-pages` branch. Done 2026-10-24.
2. DNS in Squarespace Domains points at GitHub Pages (four A records at @, CNAME www to wilmassara-alt.github.io). Google Workspace MX and DKIM records untouched. Done 2026-10-24.
3. Custom domain attached on GitHub (`public/CNAME` = wilmassara.com). Done 2026-10-24. In the repo Settings > Pages, tick "Enforce HTTPS" once the certificate is issued (up to an hour after DNS propagates), or run:

```bash
gh api -X PUT repos/wilmassara-alt/wilmassara-alt.github.io/pages -F https_enforced=true
```

4. Enquiry form: Tally form RW0Jep, embedded by `src/components/BookingForm.astro` (replaced FormSubmit on 2026-12-08). Every submission is emailed to hello@wilmassara.com.
5. Google Search Console: domain property `sc-domain:wilmassara.com` verified via DNS TXT on 2026-10-24 (record `google-site-verification=...` at @, keep it), sitemap-index.xml submitted and read with status Success. Signed in as hello@wilmassara.com. Still optional: Bing Webmaster Tools (it can import the Search Console property in one click).
6. SPF added 2026-10-31: TXT at @ `v=spf1 include:_spf.google.com ~all` for Google Workspace mail from hello@. DNS now holds: four GitHub A records, CNAME www, Google MX, DKIM, Search Console verification TXT, SPF TXT.

## Measurement

- Cloudflare Web Analytics beacon is in `src/layouts/Base.astro` (account hello@wilmassara.com, hostname wilmassara.com). Dashboard: https://dash.cloudflare.com/ > Analytics > Web analytics.
- Google Search Console: domain property under hello@wilmassara.com.
- Bing Webmaster Tools (set up 2026-11-09, signed in with Google as hello@wilmassara.com): site www.wilmassara.com, imported and verified from Search Console (Bing treats wilmassara.com and www as one site). Sitemap https://wilmassara.com/sitemap-index.xml submitted. The msvalidate.01 meta tag in Base.astro and public/BingSiteAuth.xml (code E28C777233E70F0DB753EA8AC8754244) stay in place as a second verification. Dashboard: https://www.bing.com/webmasters/home?siteUrl=https://www.wilmassara.com/ (search performance, AI Performance for Copilot citations).
- A monthly SEO review runs as a Claude Code scheduled task ("Monthly SEO review: wilmassara.com") on the 21st at 9am local time. It checks site health, Search Console, AI visibility, asks for the month's enquiry count, proposes next actions and appends to `deploy-notes/seo-log.md`.
- Speed baseline (Lighthouse mobile, 2026-11-06): home 87 / corporate pages 95 / blog posts 92 performance; accessibility, best practices and SEO all 100. Re-run with `npx lighthouse https://wilmassara.com/ --chrome-flags=--headless=new`. Keep it there: the hero shows the optimised poster first and videos marked `data-lazy-video` only start after load; the motion bundle loads on idle; Cabinet Grotesk is self-hosted in `public/fonts/`; the hero loop in `public/media/hero-loop.mp4` stays under 600 KB (its poster on the photo strips is `hero-loop-poster.jpg`, a frame from the loop, separate from the showreel poster).
- Inbound links from Wil's own sites were staged (not published) on 2026-10-24 on the YLAA speaker profile and team profile (ylaaus.com). Publish the YLAA site to make them live. Wil asked for no link on The Youth Impact Foundation site; a staged TYIF edit was reverted the same day.

## Content rules

- Canonical numbers: 70,000+ young people, 1,500+ schools. Founded YLAA at 15 in 2018.
- No current age anywhere. No em dashes. Australian spelling.
- Fees on request only; no bureau names on the site.
- Never invent clients, quotes, press or statistics.

## Design checks

The design follows the tasteskill direction in `.taste-skill/direction.json`. After design changes run:

```bash
node ~/.claude/skills/design-taste-frontend/scripts/inspect.mjs http://localhost:4321/
```
