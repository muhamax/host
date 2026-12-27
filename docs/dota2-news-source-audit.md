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
| EsportNow | `200` on Dota 2 news page and article pages | Main sitemap contains Dota 2 article URLs; news sitemap is empty | Technically promising; written permission required |
| Hawk.live | Previously confirmed technically accessible | No standalone public Terms of Service / content-reuse license confirmed in this review | Technically accessible; permission not confirmed |
| Hotspawn | `200` on Dota 2 news listing; 468,550 bytes | Article extraction and public RSS/API not yet verified | Public HTML accessible; written permission required |
| GGScore | `403` on `/en/dota-2/news`; 0 bytes | No separate public news API or feed verified | Tested page denied; API/feed unverified |
| Strafe | `200` on `/articles/dota2/`; 489,924 bytes; `/news/dota2` returned `308` | Article extraction and public RSS/API not yet verified | Public HTML accessible; written permission required for RSSBot reuse |
| BLAST | `200` on `/dota/news`; 173,414 bytes; Source Checker classified response as bot challenge/CAPTCHA | No public RSS/API verified | Challenge-classified response; content access and reuse permission unconfirmed |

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

## 5. Hawk.live

### Pages and contact details reviewed

- Website: https://hawk.live/
- Privacy Policy: https://hawk.live/privacy-policy/
- About: https://hawk.live/about/

### Findings

- Hawk.live had previously been confirmed as technically accessible during the source checks. This audit update does not repeat that technical test.
- The website provides a Privacy Policy, but a standalone Terms of Service / Terms & Conditions document was not located in this review.
- The Privacy Policy concerns the handling of visitor/user information. It is **not** a license to extract, translate, republish, or redistribute editorial content.
- The About page identifies Hawk Live LLC and describes its Dota 2 news coverage. That description does not itself grant republication rights.
- Contact addresses identified on the site's pages:
  - Support: `support@hawk.live`
  - Advertising / partnerships: `adv@hawk.live`

### Assessment

No explicit public permission or license for automated news extraction and Telegram republication was confirmed. The absence of a clearly located Terms page must not be interpreted as permission.

Before RSSBot integration, request written confirmation covering:

1. Automated retrieval of headlines and short summaries.
2. AI-assisted translation into Persian.
3. Republishing translated summaries in a Telegram channel.
4. Linking to the canonical article and crediting Hawk.live.
5. Any restrictions on frequency, attribution, commercial use, images, or excerpt length.

Until written approval is received, do not treat Hawk.live as legally cleared for automated reposting. Do not reproduce full articles or images unless explicitly licensed.

**Status:** `TECHNICALLY ACCESSIBLE / PERMISSION NOT CONFIRMED`

---



---

## 6. Hotspawn

### URL checked

- Dota 2 news listing: https://www.hotspawn.com/dota2/news

### Technical findings

- Source Checker returned `200`, `text/html; charset=utf-8`.
- Response size: **468,550 bytes**.
- Elapsed time: **200 ms**.
- The page is publicly fetchable without a browser session in this test.
- This check confirms access to the listing HTML only. Article-field extraction and any public RSS/API endpoint have not yet been verified.

### Terms and reuse assessment

The Hotspawn Terms of Use were reviewed. The Intellectual Property section restricts copying, reproducing, modifying, distributing, transmitting, publishing, or otherwise using site content without prior written consent.

The terms page reviewed was last updated **March 21, 2025**. No general public license for automated extraction, AI translation, or Telegram republication was identified.

A successful public HTML response does not grant content-reuse rights. Linking to the original article and crediting Hotspawn do not, by themselves, replace permission.

### Assessment

Before considering RSSBot integration, obtain written approval that specifically covers:

1. Automated retrieval of Dota 2 headlines and short summaries.
2. AI-assisted translation into Persian.
3. Republishing translated summaries in a Telegram channel.
4. Canonical article links and source attribution.
5. Any limits on excerpt length, frequency, commercial use, images, or other conditions.

Until that approval is received, do not integrate Hotspawn into production RSSBot.

**Status:** `PUBLIC HTML ACCESSIBLE / WRITTEN PERMISSION REQUIRED`



---

## 7. GGScore

### URL checked

- Dota 2 news listing: https://ggscore.com/en/dota-2/news

### Technical findings

- Source Checker returned `403`, `text/html; charset=UTF-8`.
- Response body: **0 bytes**.
- Elapsed time: **23 ms**.
- No separate public news API, RSS feed, or unauthenticated article endpoint has been verified in this investigation.

### Assessment

The confirmed result applies only to the tested news-listing URL and request. It does not establish that the entire website is unavailable or that no other normal public endpoint exists.

Do not attempt to bypass access controls or reuse personal browser/session credentials. Any future investigation should be limited to documented or normally accessible public endpoints.

The content-reuse terms and permission status have **not yet been assessed**. Do not treat technical access, if another endpoint is later found, as permission to scrape, translate, or republish articles.

**Status:** `403 ON TESTED PAGE / API AND PERMISSION UNVERIFIED`



---

## 8. Strafe

### URLs checked

- Initially tested: https://www.strafe.com/news/dota2
- Corrected Dota 2 articles page: https://www.strafe.com/articles/dota2/

### Technical findings

| Request | Result |
|---|---|
| `/news/dota2` | `308`, JSON, redirect not followed by Source Checker |
| `/articles/dota2/` | `200`, `text/html; charset=utf-8`, 489,924 bytes, 193 ms |

The `308` response is a redirect, not evidence that Strafe is inaccessible. The corrected articles URL is publicly fetchable in this test.

This confirms access to the Dota 2 articles listing HTML only. Article-field extraction and any public RSS/API endpoint have not yet been verified.

### Terms and reuse assessment

Official Terms of Service reviewed:

- https://www.strafe.com/terms-conditions/

The Terms identify the provider as **Sidledes AB**, registered in Sweden.

Relevant provisions:

- The access/use right granted by Strafe is limited, non-exclusive, non-transferable, non-sublicensable, and for users' **own private purposes only**.
- The User Conduct section also limits use to private purposes and excludes commercial use.
- The Terms state that the limited license to use the Site and Application does not grant a license to copy, modify, reproduce, publicly perform, or otherwise engage in conduct that would infringe third-party intellectual property rights.
- Intellectual property rights relating to the Services are owned by Strafe, its licensors, or third-party content providers.
- The explicit scraping/harvesting restriction located in the reviewed Terms concerns personal information about other users. It should not be overstated as an express blanket ban on every form of editorial-content scraping.

### Assessment

The Terms do **not** provide a general license for automated news collection, AI-assisted Persian translation, or republication of Strafe articles in a Telegram channel. The private-use limitation and the absence of a content-reuse license mean that the proposed RSSBot workflow is not cleared.

Before considering integration, obtain written approval from Strafe/Sidledes AB that specifically covers:

1. Automated retrieval of Dota 2 headlines and short summaries.
2. AI-assisted translation into Persian.
3. Republishing translated summaries in a Telegram channel.
4. Canonical article links and source attribution.
5. Any restrictions on excerpt length, frequency, commercial use, images, or other conditions.

**Status:** `PUBLIC HTML ACCESSIBLE / WRITTEN PERMISSION REQUIRED FOR RSSBOT REUSE`

## RSSBot integration decision

Do not add any source to production RSSBot solely because its pages are technically fetchable.

1. **EsportNow:** retain as a strong technical candidate, pending written permission and a final check of what fields may be reused.
2. **Hotspawn:** public listing HTML is fetchable; do not integrate until written permission is obtained.
3. **Hawk.live:** technically accessible, but obtain written permission or clear published reuse terms before automated extraction and Telegram reposting.
4. **EGamersWorld:** do not integrate unless the publisher grants permission and provides an approved access method that works without reusing a personal browser session.
5. **Esports.gg:** leave unconfirmed; only the tested page's `403` is known.
6. **Dot Esports:** leave unconfirmed; only the tested page's `403` is known.
7. **GGScore:** leave unconfirmed; the tested news page returned `403`, and neither a public API/feed nor reuse permission has been verified.
8. **Strafe:** the `/articles/dota2/` page is publicly fetchable, but its Terms limit use to private purposes and do not grant republication rights; obtain written permission before RSSBot integration.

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


---

## 9. BLAST

### URL checked

- Dota 2 news listing: https://blast.tv/dota/news

### Technical findings

Source Checker returned:

| Field | Result |
|---|---|
| HTTP status | `200` |
| Content type | `text/html; charset=utf-8` |
| Response size | **173,414 bytes** |
| Elapsed time | **21 ms** |
| Classification | `bot_challenge_or_captcha` |

Although the server returned HTTP `200`, Source Checker classified the HTML response as a bot challenge or CAPTCHA. Therefore, the status code alone must not be interpreted as confirmation that the editorial news content is available for normal automated extraction.

No public RSS feed or unauthenticated news API was verified in this check.

### Terms and reuse assessment

The official BLAST Terms and Conditions were reviewed:

- https://blast.tv/terms-conditions/

The terms reserve intellectual-property rights in the website and its content to BLAST and/or relevant rights holders. The reviewed terms do not grant a general license for automated news extraction, AI-assisted Persian translation, or republication of editorial content in a Telegram channel.

A separate BLAST SLAM content/production guide concerns audiovisual event content; it is not a general permission to reuse written news articles.

No explicit public license or written permission covering the proposed RSSBot workflow was confirmed.

### Assessment

Do not attempt to bypass the bot challenge or use personal browser/session credentials. The current test establishes only that the URL returned an HTTP response that was classified as a challenge; it does not establish usable article access.

Before considering integration, obtain written approval that specifically covers:

1. An approved method for automated retrieval of Dota 2 headlines and short summaries.
2. AI-assisted translation into Persian.
3. Republishing translated summaries in a Telegram channel.
4. Canonical article links and source attribution.
5. Any restrictions on excerpt length, frequency, commercial use, images, or other conditions.

**Status:** `CHALLENGE-CLASSIFIED HTTP 200 / PUBLIC FEED OR API UNVERIFIED / WRITTEN PERMISSION REQUIRED`
