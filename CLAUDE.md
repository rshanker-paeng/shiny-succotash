# App profile

- App: BWG Global Advisory website — public BWG Global Advisory website, published at https://www.bwgglobal.net. A BWG Global site, not a Stylumen app; the Stylumen agents' defaults apply except where noted here.
- Platforms: web (GitHub Pages)
- Folders: src/index.html (the page you edit), src/input.css (Tailwind entry), build.mjs; index.html at the root is generated — never edit it by hand
- Build and test: `npm ci && npm run build`, then commit the rebuilt index.html. CI (if present) fails when index.html is out of date
- Data: the contact and Discovery Assessment forms send what visitors type to BWG by email through Web3Forms; scheduling is through Calendly. These are allowed. Do not add any other place that stores visitor data.
- Analytics: Umami Cloud (cookieless) is allowed; no other trackers
- Content (for content-intake): not used
- App-specific rules: keep CNAME, robots.txt and sitemap.xml correct for www.bwgglobal.net

# Working in this repo

- Shared Stylumen agents (`stylumen:web-dev` and the others) are enabled in `.claude/settings.json` from rshanker-paeng/fantastic-goggles.
- Work on feature branches and open pull requests; main is what GitHub Pages publishes.
