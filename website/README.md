# Personal landing page (michielhamers.nl)

Static site: plain HTML and CSS, no build step, no tracking, no external requests.

- `index.html` is the Dutch page (site root), `en/index.html` English, `es/index.html` Spanish.
- `static/site.css`, `static/site.js`, `images/` are shared by all languages.
- `robots.txt` and `sitemap.xml` include hreflang alternates.

Local preview: `cd website && python3 -m http.server 8099`, then open http://localhost:8099/.

Deployment is unchanged: upload the contents of this folder to the existing hosting by FTP.
Do not publish before the new site is approved.
