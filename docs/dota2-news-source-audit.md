# Dota 2 News Source Audit

**Repository:** `muhamax/host`  
**Audit date:** 2026-12-28  
**Purpose:** Record the technical checks performed for candidate Dota 2 news sources before considering RSSBot integration.

## Summary

| Source | Page fetch from Source Checker | Structured discovery found | Current decision |
|---|---:|---|---|
| EGamersWorld | `403` on public page; API returned `403` without browser session | Internal blog API observed in browser, but request used session cookies | Do not integrate; browser-session dependent and written permission required |
| Esports.gg | `403` on `/news/dota-2/` | No article API verified | Unconfirmed; investigate only through normal public endpoints |
| Dot Esports | `403` on `/dota-2` | No article API verified | Unconfirmed; investigate only through normal public endpoints |
| EsportNow | `200` on Dota 2 news page and article pages | Main sitemap contains Dota 2 article URLs; news sitemap is empty | Technically promising; obtain permission before automated extraction/reposting |

A `403` from Source Checker means that the tested request was denied. It does **not** prove that the website is offline or that no public API exists.

---

## 1. EGamersWorld

### URLs checked

- News: https://egamersworld.com/dota2/news
- Blog: https://egamersworld.com/dota2/blog
- Observed article URL pattern: https://egamersworld.com/blog/{slug}

### Technical findings

- Source Checker request to the blog page returned `403`, `text/html`, and zero bytes read.
- Browser DevTools exposed a structured blog response containing article fields such as `_id`, `games`, `title`, `announce`, `publishAt`, `image`, `slug`, `author`, `createdAt`, and `views`.
- A paginated endpoint was observed:
  `GET https://egamersworld.com/api/en/dota2/blog/page/2`
- The browser request returned `200` with `application/json`, but it included cookies/session data.
- The same endpoint tested through Source Checker without browser cookies returned `403`.

### Assessment

The site has a structured internal blog endpoint, but unauthenticated/server-side access has **not** been established. Do not copy browser cookies, clearance tokens, or session credentials into RSSBot or Source Checker.

The site's terms were reviewed during the investigation and the recorded assessment was **written permission required** for automated reuse/reposting. Treat this as a permission blocker until the publisher provides written approval.

**Status:** `BROWSER-SESSION-DEPENDENT / PERMISSION REQUIRED`

Contact identified during the review: `partnership@egamersworld.com`.

---

## 2. Esports.gg

### URL checked

- https://esports.gg/news/dota-2/

### Technical findings

- Source Checker returned `403`, `text/html`, with zero bytes read.
- No separate public news API or unauthenticated article feed was verified in this investigation.

### Assessment

Only the page-level denial is confirmed. The result does not establish whether other normal public endpoints exist. Do not attempt to bypass access controls.

**Status:** `403 ON TESTED PAGE / API UNVERIFIED`

---

## 3. Dot Esports

### URL checked

- https://dotesports.com/dota-2

### Technical findings

- Source Checker returned `403`, `text/html`, with zero bytes read.
- No separate public news API or unauthenticated article feed was verified in this investigation.

### Assessment

Only the tested page's denial is confirmed. No conclusion should be drawn about the availability of other public feeds or APIs.

**Status:** `403 ON TESTED PAGE / API UNVERIFIED`

---

## 4. EsportNow

### URLs checked

- Dota 2 news listing: https://esportnow.gg/dota2/news
- Sample article: https://esportnow.gg/dota2/news/bex-and-bogg-dota-2-new-hero
- News sitemap: https://esportnow.gg/news-sitemap.xml
- Main sitemap: https://esportnow.gg/sitemap.xml

### Technical findings

| Request | Result |
|---|---|
| `/dota2/news` | `200`, HTML, 136,025 bytes |
| Sample article page | `200`, HTML, 134,471 bytes |
| Sample article without `_rsc` query | `200` |
| `/news-sitemap.xml` | `200`, XML, 178 bytes; empty `urlset` |
| `/sitemap.xml` | Accessible; content saved in this repository as `checker.txt` |

The main sitemap snapshot in `checker.txt` was 193,309 bytes. Parsing the snapshot found **34 URLs under `/dota2/news/`**. The sitemap also listed the Dota 2 news category page.

The article URL observed in DevTools used a Next.js React Server Components `_rsc` query parameter. A normal article URL without that parameter also returned `200`, so the query parameter is not required for fetching the article HTML.

### Assessment

EsportNow is the strongest technical candidate among these four sources so far:

- Its Dota 2 listing and article pages are fetchable without a browser session.
- The main sitemap provides discoverable article URLs.
- The dedicated news sitemap exists but is currently empty.
- No standalone public JSON news API has been confirmed yet.

The technical accessibility of pages does **not** grant permission to scrape, republish, or automatically post their content. The site's editorial/usage terms were reviewed in the investigation; the recorded decision is to obtain written permission before automated extraction or Telegram reposting.

Contact identified during the review: `Business@esportnow.gg`.

**Status:** `PUBLIC HTML + SITEMAP ACCESSIBLE / PERMISSION REQUIRED`

---

## RSSBot integration decision

Do not add any of these four sources to production RSSBot yet.

1. **EsportNow:** retain as the leading technical candidate, pending written permission and a final check of what fields may be reused.
2. **EGamersWorld:** do not integrate unless the publisher grants permission and provides an approved access method that works without reusing a personal browser session.
3. **Esports.gg:** leave unconfirmed; only the tested page's `403` is known.
4. **Dot Esports:** leave unconfirmed; only the tested page's `403` is known.

If permission is granted, prefer the narrowest approved data scope: headline, publication date, a short permitted summary, canonical article URL, and source attribution. Do not republish full article text or images unless explicitly licensed.

## Method and safety notes

- Source Checker tests were manual, one URL at a time.
- A successful `200` confirms that the tested URL was fetchable at that time; it does not prove a stable API contract.
- A `403` is a denial for that particular request, not proof of site unavailability.
- Never store or reuse `Cookie`, `Authorization`, `cf_clearance`, or other personal/session credentials in repository files or Worker configuration.
- Do not bypass CAPTCHA, bot challenges, or other access controls.
- Recheck endpoints and publisher terms before implementation because site behavior and policies can change.

## Related repository artifact

- `checker.txt` — sitemap snapshot used to identify EsportNow article URLs.
