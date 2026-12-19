# AI INSIDER — MURTAZA MEDIA NETWORK

AI news, research papers, models/tools and global AI specialists — live data only, with source + date + link on every item. No invented news: when a source fails, the section shows an honest unavailable state with a retry button.

- **Preview:** https://murtaza-omr.github.io/ai-insider-news/
- **Repository:** https://github.com/Murtaza-omr/ai-insider-news
- **Credit:** المبرمج مرتضى / Programmer Mortada
- **Contact:** Instagram [@hd34](https://www.instagram.com/hd34) · +17633422732 · +447576061496

Sister publications: [DEV PULSE](https://murtaza-omr.github.io/dev-pulse-news/) · [CYBER FRONT](https://murtaza-omr.github.io/cyber-front-news/) · [AI INSIDER](https://murtaza-omr.github.io/ai-insider-news/) · [DEV INDUSTRY](https://murtaza-omr.github.io/dev-industry-news/) · [TECH RADAR](https://murtaza-omr.github.io/tech-radar-news/) · [Mortada Platform](https://murtaza-omr.github.io/)

## Architecture (honest)

Single static `index.html` (inline CSS/JS) plus `assets/` certificate images, `sitemap.xml`, `robots.txt`. There is **no server and no database** behind this site:

- News, papers and tools are fetched in the visitor's browser from the public sources below.
- Bookmarks, reading history, newsletter signup and the editorial CMS (add / edit / approve / schedule) are **browser-only**, stored in `localStorage`, and labelled as such in the UI. They are invisible to other visitors and nothing is sent to a server.
- The Sabouna AI assistant answers site questions locally and otherwise POSTs to the live Sabouna endpoint `https://sabouna-ai-production.up.railway.app/api/assistant/chat` with `{message, project:"AI INSIDER", lang, history}`. No credential field is shown to visitors; on failure it says so honestly.

## Real data sources

| Section | Source | Query shape |
|---|---|---|
| AI news / breaking hero / trending / HN authors | Hacker News Algolia API | `https://hn.algolia.com/api/v1/search?query=<AI query>&tags=story&hitsPerPage=30` with a recent `created_at_i` numeric filter; uses `title, url, author, created_at, points, num_comments` |
| Research papers + global researchers | OpenAlex | `https://api.openalex.org/works?search=artificial intelligence&filter=from_publication_date:<30 days ago>&sort=publication_date:desc&per-page=20`; uses `display_name, publication_date, doi/id, primary_location.source.display_name, authorships[].author.display_name` (+ institutions), `cited_by_count`, abstract inverted index |
| Models/tools directory + labs/maintainers | GitHub API | `https://api.github.com/search/repositories?q=topic:llm pushed:><recent>&sort=stars&per_page=12` (topic switchable); real repos, stars, language, updated date |

**Why OpenAlex and not arXiv for papers:** the arXiv API does not send CORS headers, so a static browser page cannot read it directly. OpenAlex is the real CORS-friendly scholarly source, so papers and researcher profiles come from OpenAlex metadata only, linked to DOI/OpenAlex.

Categories: Large Language Models, AI Labs, AI Agents, Generative AI, Image/Video Generation, AI Programming Tools, Robotics, Machine Learning, Research Papers, AI Startups. Stories are classified by title keywords; opening a category fetches that category's real HN query. Arabic RTL is the default, with an English LTR toggle.

## Global coverage

AI INSIDER covers specialists worldwide, derived from the same live data — never invented profiles:

- **Researchers:** author names and institutions aggregated from the loaded OpenAlex papers.
- **Labs & maintainers:** repository owners (with avatars) aggregated from the loaded GitHub tools.
- **News authors:** Hacker News story authors aggregated by points/comments.
- **Builder profile:** Mortada is one profile among many, with this disclosure: *"AI INSIDER is part of Murtaza Media Network, owned by Mortada. This profile is owner coverage published by his own network, not independent third-party press."*

## Certificates gallery

Heading: **شهادات مقدمة من مرتضى / Certificates as submitted by Mortada** — *"هذه الوثائق مقدمة من مرتضى نفسه ولم تتحقق الشبكة منها بشكل مستقل. / These documents were submitted by Mortada himself; the network has not independently verified them."*

AI INSIDER carries only the three AI-relevant submitted documents (`assets/cert-01.jpg` … `cert-03.jpg`, gallery + lightbox): DeepLearning.AI Deep Learning Specialization (Tesla University), Meta Certified AI Engineering Professional, and Harvard Master's in Advanced AI Testing Tool Development. Other submitted certificates are placed by relevance across the sister publications. No verified-degree claim is made in text, headlines or schema.

## Usage

Open `index.html` in any modern browser, or serve the folder statically (e.g. GitHub Pages). An internet connection is required for the live Hacker News / OpenAlex / GitHub data and the Sabouna assistant; without it, sections show the honest unavailable + retry state.

## Limitations

- GitHub's unauthenticated search rate limit can temporarily empty the tools directory; the retry state covers this.
- Story classification is keyword-based on real titles; the original source link is always shown.
- Reader summaries use source metadata only (no scraped article bodies, no invented text).
- Local CMS/newsletter/bookmarks do not sync between devices or visitors.

## Profile, press kit, newsroom, media relations & evidence (2026-12-19 upgrade)

- **`#profile` — MURTAZA profile:** Iraqi Technology Developer; Software Developer and Cybersecurity Technologies Student; Python & C++; interests in cybersecurity, AI, web/mobile development and software engineering. Bilingual (AR RTL / EN LTR) bio and author card (Sabouna red-ball monogram, no photo), key projects (Mortada Platform https://murtaza-omr.github.io/, GitHub Murtaza-omr, Sabouna https://sabouna-ai-production.up.railway.app, camera radar), achievements stated only where a live link verifies them (Sabouna live, 48+ projects on the platform, 10 projects/day since 2026-12-15, YouTube @MortadaDailyProjects, Telegram @SabounaAI_bot / @mr_8200), official links and contact (+17633422732, +447576061496, Instagram @hd34, X @Mutraza_ai). The feature article keeps its ownership disclosure, byline (Murtaza Media Network Editorial Desk), 2026-12-19 date and a references list, at `#article/sabouna-speaks-arabic`.
- **Certificates:** the gallery above is kept with submitted / not-independently-verified labelling. 10 documents in total are distributed across the network publications pending verification; AI INSIDER carries 3. No document is claimed as verified anywhere on the page.
- **`#newsroom` — CMS upgrade (browser-only):** article and author management, approval states (draft / in review / approved / scheduled / published / archived), publishing calendar, archives, per-article references, AR/EN templates, `#article/<slug>` URLs with created/updated/published timestamps, press-release content type, a media contact form stored in `localStorage` and labelled browser-only, and a unified dashboard linking the five sister newsrooms (DEV PULSE, CYBER FRONT, AI INSIDER, DEV INDUSTRY, TECH RADAR). All CMS data lives in the visitor's browser; there is no server database and other visitors cannot see it.
- **`#press-kit`:** bio, projects, submitted certificates, network articles, socials and contact; network coverage and external coverage are listed separately, and external coverage is honestly empty until a real external article exists. Download link points to `assets/murtaza-press-kit.pdf` (PDF supplied by the network coordinator in `assets/`).
- **Media relations (`#media-relations`):** press inquiry form and interview workflow (received → review → scheduled → completed → published) with status tracked in `localStorage`, press releases via the CMS type, external-coverage tracking (empty), and a journalist directory that starts empty with an add form — no journalists are invented or pre-listed. Forms are labelled browser-only and are never transmitted; direct contact details are shown alongside.
- **`#evidence`:** checkable public links — Instagram https://instagram.com/hd34, TikTok @useryejchx4fhr (confirmed by Mortada as his), Facebook intentionally blank (no public link listed), X @Mutraza_ai, network profile links, external coverage empty, submitted-documents note, local-archive note, and an explicit no-guarantee note (no promised platform verification, ranking or third-party recognition).
- **SEO:** canonical https://murtaza-omr.github.io/ai-insider-news/, Open Graph + Twitter cards, JSON-LD `Article` + `Person` + `Organization` + `WebSite`, `hreflang` alternates for `?lang=ar` / `?lang=en` (the page honours the `lang` query parameter), and anchor URLs in `sitemap.xml`.
- **Google Search Console:** placeholder only — no verification meta tag or file has been added yet. When the owner verifies the property, add the provided verification tag to `<head>` (or the HTML file to the repo root) and submit `sitemap.xml`; nothing on this page currently claims Search Console verification.
