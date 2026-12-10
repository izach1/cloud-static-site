# Portfolio page redesign

## Intent
Turn isaacbuilds.dev into a one-page portfolio that gets Isaac interviews for
**entry-level cloud support roles**. Readers are recruiters (30-second skim)
and hiring managers (who click through to the code). Isaac just finished a
bachelor's degree, managed a restaurant while studying, and this is his first
tech job search.

## Goals
- In one screen: the role he wants, that he's a new grad who already builds on AWS, and how to contact him.
- Show support-relevant proof: troubleshooting stories (symptom, evidence, fix) and working under pressure with real people (restaurant management).
- Contact through LinkedIn (main button), Resume (PDF) and GitHub, near the top and again at the bottom. No email address on the page: Isaac chose to keep it on LinkedIn only.

## Non-goals
- Multiple pages, a blog, a static site generator or a build step.
- Pitching for cloud/DevOps engineer roles (considered and set aside).
- Infrastructure changes: the page deploys through the existing GitHub Actions workflow.

## Anti-goals
- Content hidden behind long scroll animations: a skimming recruiter must see everything by scrolling normally.
- A copy of adrianvalera.com. It is the inspiration for the mood, not a template.
- Phone number or street address anywhere on the public site, including the resume PDF.

## Approaches
- **Rework the existing draft:** keep the light design, change the content. Rejected: Isaac wants a new dark design.
- **Multiple pages / site generator:** better once there are several projects; today it adds clicks and a build step for one page. Rejected.
- **Chosen: rewrite `site/index.html` as a new single dark page** in the style of the approved calmer mockup (`calmer-v2`), in plain HTML/CSS with a small inline script.

## Design (approved mockup: calmer-v2, revised after a design review)
Isaac first approved a busier mockup (`inspired-v1`), then chose a calmer one: same headline, everything else quieter. The design review below tightened it further.

**One bold thing:** the stacked headline CLOUD / SUPPORT / ENGINEER in Unbounded 800, one line each in Edge, Signal and Depth blue. The three blues read as a request travelling from the edge to the origin, so the fade has a reason. Everything else on the page is quiet.

**Tokens**
- Color: Ink `#05080C` (background: a blue-black, not neutral grey-black), Text `#C3CDD7`, Muted `#8A97A6`, Rule `#142030`, Edge `#9ED8FF`, Signal `#2FA8F5` (the only accent: links, the button, focus), Depth `#186C9F` (headline line 3 only). Background is flat Ink with one faint Signal glow behind the hero; no facets, no gradient washes elsewhere.
- Type: Unbounded for the headline and section headings only; Hanken Grotesk for everything else. Body 1.0625rem/1.6, line length under 70 characters. Section headings in sentence case. Monospace only where the text is real code (`X-Cache: Hit`, header names).
- Layout: left-aligned in one column (max 44rem text, 68rem wrap); the route diagram is the only full-width element.

```
isaacbuilds.dev                        Debugging  This site  About
Hi, I'm Isaac.
CLOUD
SUPPORT                     (Edge → Signal → Depth)
ENGINEER
New grad, restaurant manager, builds on AWS…
[Email me]   Resume   LinkedIn
This page reached you through CloudFront in Phoenix, from cache.   ← live, small, Muted
──────────────────────────────────────────────────────────────────
Problems I've debugged        2 stories: symptom / evidence / fix
This site                     live route + 4 facts + links + what's next
About                         why support + degree + skills
──────────────────────────────────────────────────────────────────
Email · LinkedIn · Source (footer)
```

**Sections, in order:**
1. **Header:** `isaacbuilds.dev` and nav (Debugging, This site, About). No clock.
2. **Hero:** "Hi, I'm Isaac." above the headline; intro mentioning the new degree and running a restaurant while studying; a solid "Email me" button plus quiet Resume and LinkedIn text links; one small live line that says which CloudFront location served the page and whether it came from cache (static fallback text when the headers are missing).
3. **Problems I've debugged:** two stories, not numbered (they aren't a sequence). Each shows the service it involved, then Symptom / Evidence / Fix. The 404 that returned 200 (CloudFront, `X-Cache: Hit`). AWS refused GitHub Actions (IAM, OIDC, CloudTrail).
4. **This site:** the live route You → Route 53 → CloudFront → S3 (reads the page's own `x-amz-cf-pop` and `x-cache` headers), the four facts (private bucket + OAC, OIDC with no stored keys, cfn-lint in CI, private access logs), links to the code and design decisions, and one closing sentence on what's next (Athena, alarms and a budget, visitor counter).
5. **About:** why he fits support (restaurant management mapped to customer handling, triage, training staff, reliability while studying); degree; skills he has actually used, as two short lists (AWS, Tools).
6. **Footer:** Email, LinkedIn, Source. Plain words, no separators made of middle dots, no arrows on links.

**Motion:** one moment only: the three headline lines appear in sequence on load. The route diagram does not animate. Nothing is hidden until scrolled. Off under `prefers-reduced-motion`.

**Design review notes** (frontend-design pass on calmer-v2):
- Removed the 01/02 numbers: two unrelated stories aren't a sequence.
- Removed Martian Mono for labels; kept monospace only for real header names.
- Gave the headline's three blues a meaning and made Signal the single accent.
- Swapped neutral near-black for a blue-black Ink so the dark theme belongs to this page.
- Added the live line to the hero: it's the most specific thing about this site, and it was hidden halfway down.
- Footer drops the "A · B · C" middle-dot string.

**Also:** restyle `site/error.html` to match. Add `site/resume.pdf` once Isaac provides it.

## Constraints
- Static files only, served from the private S3 bucket through CloudFront. Deployed by pushing `site/**` to main.
- The CloudFront response headers policy is the managed SecurityHeadersPolicy (no CSP), so Google Fonts load fine.
- Accessible: real headings, visible focus, readable contrast on dark, works at phone width.

## Needed from Isaac before the build is finished
- Email address to show (a dedicated one is fine).
- LinkedIn URL.
- Resume PDF (without phone or street address).
- Degree name/field, for the intro and About.

Until those arrive, the page uses clearly marked placeholders.

## Left to the builder
Exact copy wording, spacing, the facet pattern, the mobile layout, and the skills grouping.
