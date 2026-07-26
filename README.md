# PC Calcio 7 Trainer — website

Static marketing/documentation site for
[pccalcio7-trainer](https://github.com/andreaolivato/pccalcio7-trainer).

Plain HTML and CSS, no build step. The only external request at runtime is
Google Analytics (G-SGL1SXLK6H), loaded in cookieless consent-mode: all storage
denied, no cookies, query strings stripped from tracked URLs. Everything else
is self-contained. Open `index.html` directly in a browser, or serve the
folder as-is.

```
index.html       Italian (primary audience, site root)
en/index.html    English
es/index.html    Spanish
style.css        shared stylesheet
screenshot.png   trainer screenshot (copied from the trainer repo, not hotlinked)
favicon.png      pixel-art football
sitemap.xml      with hreflang annotations
robots.txt       points at the sitemap
```

JavaScript is optional everywhere. The root page redirects non-Italian browsers
to `/en/` or `/es/`, but an explicitly chosen language (any click on a language
link, stored in localStorage) always wins, and internal navigation is never
redirected. With JS off, every page simply stays as it is.

The download button uses the `releases/latest/download/` URL so it always
serves the newest release.

## Deployment

Live at **https://calcio.dev/** — GitHub Pages from the `main` branch, root
folder, with the custom domain set via the `CNAME` file.

DNS for the apex domain must point at GitHub Pages: four `A` records to
`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
(optionally `AAAA` records to `2606:50c0:8000::153` … `:8003::153`). In the
repo's Pages settings, set the custom domain to `calcio.dev` and enable
*Enforce HTTPS* — mandatory anyway, since `.dev` is HSTS-preloaded and only
loads over HTTPS.
