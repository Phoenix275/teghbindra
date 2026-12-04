# teghbindra.com — Master Plan

One document for every aspect of the site: why it exists, what the research says,
what's on it, how it looks, how it's protected, and what happens next.
Last full revision: 2026-12-03.

---

## 1. Purpose, audience, one job

- **Subject:** Tegh S. Bindra — student who ships real products and publishes research.
- **Audience, in order:** (1) recruiters and internship coordinators who Googled the name,
  (2) hiring engineers doing pre-interview homework, (3) admissions/program reviewers.
- **The one job:** within ~10 seconds, convince a skeptical adult that a teenager ships
  real, measurable work — then route them to proof (live demos, papers, GitHub) and email.
- **Non-goals:** not a blog platform, not a design showcase, not a social feed.
  Budget: **$0 forever** (Astro static + Cloudflare Pages free tier + domain already owned).

## 2. How websites get planned (the method this doc follows)

The professional process, boiled down from agency practice: **discovery → content
inventory → information architecture → design system → build → QA → launch → maintain.**
The two rules that matter most, per the IA literature:

1. **Content first.** Inventory what you actually have before drawing any layout; group
   pages by the *visitor's task*, never by what's convenient to the owner.
2. **Shallow depth.** Everything reachable within 3 clicks of the homepage. For a
   personal site that means: one page does almost all the work.

This doc is the discovery + inventory + IA + design record. Sections 3–10 are the plan;
section 11 is the backlog.

## 3. Research record (what we know and how we know it)

### 3a. What demonstrably works — first-person accounts (Hacker News)

From *Ask HN: What has your personal website done for you?* (513 pts) and *Did your
personal website help you get hired?*:

- **Writing compounds harder than anything else.** Blogged tutorials/writeups led to
  5 offers at 2–3× salary (donalbrecht), skipping technical screens entirely (Xe Iaso),
  being poached from Google six years after a post (Gabriel Gambetta).
- **Hiring managers and interviewing engineers look; keyword recruiters don't.**
  Teams review site + GitHub + LinkedIn before interviews.
- **A lazy site counts *against* you:** "an empty template and a single entry dated
  4 years ago saying TODO" (actual hiring manager). Corollary: never ship an empty
  Blog/Projects section.
- **Projects beat chrome:** "the projects got me hired, the portfolio website itself
  didn't." Interviews will revolve around defending the site's technical choices.
- **They read the code behind the links.** Linked repos need clean READMEs; one
  reviewer rejected candidates over committed autosave files.

### 3b. The exemplars (read directly, Dec 2026)

- **karpathy.ai:** one identity line, reverse-chronological timeline, dense links to
  real artifacts, zero decoration.
- **patrickcollison.com:** a bare list of content pages. In elite SWE/quant circles,
  **austerity is the status signal** — credibility comes from output density.
- Pattern to copy: timeline + artifacts + a "now" signal. Pattern to avoid: anything
  that looks like effort went into the wrapper instead of the work.

### 3c. "Vibe-coded" tells (2026 consensus, multiple sources)

Inter-everywhere · purple/indigo gradients · gradient headline text · centered hero
with two buttons · three feature cards · emoji as icons · badge spam · over-nested
boxes (background→container→card→inner card). Fix is not a ban list but **decisions**:
one display face, one accent, one radius, real content, real numbers, references over
adjectives. Current site passes all of these; keep it that way. A `DESIGN` section
(§6) exists precisely so future AI edits stay constrained.

### 3d. Creator-economy takeaways (TikTok-genre advice, via written equivalents —
TikTok blocks automated reading)

- The site is the **owned home base**; platforms are rented land.
- Let visitors **consume proof without leaving the page** (live demo links, embedded
  results — our equivalent of creators embedding their videos).
- **One page beats many** for most individuals; mobile-first is table stakes.
- Keep numbers current (their "update your follower counts" = our "update the proof
  strip when ratings/dates change").

### 3e. Employer-side facts

~93% of hiring managers say they'd look at a portfolio; only ~15% of candidates have
one. Most recruiters Google the candidate. 3–5 deep case studies beat 10 shallow ones;
each needs role, problem, process, measurable result.

## 4. Content inventory & information architecture

**Single page** (`/`) + one writeup (`/writing/...`) + resume PDF. Order on the page =
priority order for a skimming recruiter:

| # | Section | Job | Status |
|---|---------|-----|--------|
| 1 | Hero: name, one-line thesis, intro with 3 bolded proofs, contact row | identity in 5s | live |
| 2 | Proof strip (one mono line) | scannable credentials | **edit pending: drop Codeforces, add "Now building Stackhaus"** |
| 3 | Selected work: 5–6 case studies, each Problem → Built → Result + links | the meat | **add Stackhaus; keep Underwriting, GUARD, Meningitis, BioProof, Cognigauge** |
| 4 | Writing: real posts only, never a shell | compounding asset | 1 post live; next post candidates in §11 |
| 5 | Experience timeline (reverse-chron, karpathy-style) | context | needs Jul–Dec 2026 update |
| 6 | Education | UT Austin CAP '30 via UTSA | live |
| 7 | Leadership & honors (2-col) | breadth | live |
| 8 | Contact footer | the ask | live |

**Case-study template (hard rule):** every project states a *measurable* result
(~80% STP held-out; AUC 0.68–0.73 vs 59k real applicants; 2nd of 18 teams; ~12% bias
reduction). A project with no honest number isn't ready for the site.

**Out of scope until real/public:** XAVIER (unreleased codename), Columbia research
(no details on record — needs one sentence from Tegh), anything under NDA.

## 5. Voice & copy rules

First person. Plain verbs. Every claim checkable. No "passionate", "innovative",
"seamless", "empower". Specifics over adjectives ("20,435 NHANES adults, 2,293 linked
deaths" not "large real-world dataset"). Self-deprecation allowed; self-grading is not
(the old STRONG-APPROVE card died for this). Honest-limits sections stay ("What I
refuse to claim") — they're the most credible paragraphs on the site.

## 6. DESIGN — the constraint contract (binding for all future edits, human or AI)

- **Palette (only these):** paper `#f3f4ee` · card `#fbfbf6` · ink `#17241d` ·
  ink-soft `#51625a` · line `#c9cfc2` · green `#14684a` (one accent) · green-wash
  `#e3ede5`. Amber/red exist as tokens but ship unused.
- **Type:** STIX Two Text (display serif — the LaTeX/IEEE nod) · Public Sans (body) ·
  IBM Plex Mono (every number, label, nav). Never Inter. Never a gradient.
- **Shape:** zero border-radius. Hierarchy from borders, dotted leaders, and spacing —
  never cards or shadows (one `box-shadow` offset allowed on the formula block only).
- **Layout:** single column hero (max 46rem); sections on a `11rem + 1fr` grid with
  sticky mono section labels; stacks at 880px; 16px gutters at phone width; no
  horizontal scroll.
- **Motion:** none, except native smooth-scroll (disabled under reduced-motion).
- **Wordmark:** "Tegh S. Bindra" in the serif. Never the raw domain.
- **Images:** none on the page except the OG card. OG card = paper bg, green bar,
  serif name, mono tagline + proof footer, regenerated via headless browser whenever
  hero copy changes.

## 7. Security & privacy

Static site, no backend ⇒ the browser-side headers are ~the entire attack surface.
Cloudflare Pages ships **no** security headers by default.

- **`public/_headers` (to add, §11):** HSTS · `X-Content-Type-Options: nosniff` ·
  `X-Frame-Options: DENY` · `Referrer-Policy: strict-origin-when-cross-origin` ·
  `Permissions-Policy` denying camera/mic/geolocation · CSP allowing only self +
  Google Fonts, shipped **report-only first**, enforced after a week of clean reports.
- **Dependencies:** Dependabot on (Astro is the only dep).
- **Email:** stays plaintext `bindrategh@gmail.com` — reachability beats spam-proofing.
- **Phone number:** lives in the public resume PDF. Standing decision needed: keep, or
  swap an email-only PDF. Default if no answer: keep (it's a resume; that's its job).
- **Never:** analytics scripts from third parties (Cloudflare Web Analytics only, it's
  cookieless), tracking pixels, newsletter popups.

## 8. SEO & discoverability

Target query is exactly one: **"Tegh Bindra"**. Already in place: Person JSON-LD with
`sameAs` (GitHub, LinkedIn), canonical URLs, OG + twitter-card meta, robots.txt,
sitemap.xml, descriptive `<title>`s. After the domain connects: submit sitemap in
Google Search Console (free, his login). Each new writeup = one more indexed proof page.

## 9. Performance & quality bars

- Astro static, **zero client JS** — keep it that way; any future interactivity must
  justify itself against this line.
- Page weight budget: < 150KB HTML+CSS (fonts excluded); Lighthouse ≥ 95 across the
  board; works at 375px with no horizontal scroll; visible keyboard focus;
  `prefers-reduced-motion` respected.
- Build must stay a single `npx astro build` with no plugins.

## 10. Operations

- **Repo:** github.com/Phoenix275/teghbindra (public — interviewers read source).
- **Deploy:** `npm run build` then
  `script -q /dev/null npx wrangler@latest pages deploy dist --project-name teghbindra --branch main --commit-dirty=true`
  (pty wrapper required). Live: https://teghbindra.pages.dev
- **Domain:** teghbindra.com owned at Namecheap, **still on registrar nameservers as of
  2026-12-03** — the site is invisible at the real domain until the NS switch.
  Custom domains are already attached to the Pages project and will validate
  automatically once DNS lands on Cloudflare.
- **Dev:** `npm run dev` (launch.json entry "teghbindra", port 4321).
- **Cadence:** update the site the week anything ships or a number changes; a stale
  site is the "TODO dated 4 years ago" failure mode.

## 11. Backlog

**Now (needs nothing from Tegh):**
1. `_headers` file (report-only CSP) + Dependabot.
2. Proof strip: remove "Codeforces Master · 2150" → "Now building Stackhaus — iOS".
3. Experience timeline: add Jul–Dec 2026 (GLP wrap-up, Stackhaus).

**Blocked on one answer each from Tegh:**
4. Stackhaus case study — what's public (site? TestFlight? screenshots?).
5. Columbia research — one sentence of what it is, or it stays off.
6. Domain NS switch — his Namecheap login, 5 minutes, highest-impact item on this list.
7. Resume PDF phone number — keep or swap email-only version.

**Later:**
8. Writeup #2 (candidates: Stackhaus design-contract enforcement; building a verified
   browser-port of a Python scoring engine; GUARD methodology if publishable).
9. Google Search Console + Cloudflare Web Analytics once the domain is live.
10. `tegh@teghbindra.com` via Cloudflare Email Routing (free) once the zone exists.
