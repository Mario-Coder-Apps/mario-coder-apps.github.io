# mario-coder-apps.github.io
Cavebeer Entertainment - the studio page (index.html, impressum.html) and app-ads.txt for AdMob.
The apps live in their own repos: /idlemonsterforge-legal/, /idletransportcorp-legal/.

SEO (2026-11-16): robots.txt and sitemap.xml at the root serve the whole host, so they list the app repos' pages too
(each app: /<repo>/ in English and /<repo>/de/ in German). img/og.jpg is the share image, img/logo.png the
Organization logo of the JSON-LD. Google Search Console: URL-prefix property https://mario-coder-apps.github.io/,
its verification file googlee0e09d1637f2fef2.html is in this repo's root (2026-11-16) - never delete it, Google checks it again. Update sitemap.xml (lastmod) when a page changes.

Custom domain (2026-12-07): the whole host, the app repos' pages included, is served at https://cavebeerentertainment.de
(registered at Infomaniak, DNS zone there: GitHub Pages A / AAAA records, www CNAME to mario-coder-apps.github.io,
Infomaniak mail MX / SPF / DMARC, the Search Console TXT). The CNAME file in this repo holds the domain: never delete
it. Old github.io addresses redirect to the same path on the new domain. Search Console: Domain property
cavebeerentertainment.de (DNS TXT). Every absolute URL (canonical, og, JSON-LD, sitemap, robots) uses the new domain.
