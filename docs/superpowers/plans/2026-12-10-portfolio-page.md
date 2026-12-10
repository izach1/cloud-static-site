# Portfolio Page Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace `site/index.html` with a calm, dark, single-page portfolio for cloud support roles, and restyle `site/error.html` to match.

**Architecture:** Two hand-written static HTML files with inline `<style>`; `index.html` has one inline `<script>`. No build step, no new dependencies. The existing `.github/workflows/deploy.yml` deploys `site/**` on push to `main`, so all work happens on branch `portfolio-redesign` and merges only after placeholders are filled.

**Tech Stack:** HTML, CSS, vanilla JS. Google Fonts: Unbounded (800, 600) and Hanken Grotesk (400, 600), `display=swap`.

**Spec:** `docs/superpowers/specs/2026-12-10-portfolio-page-design.md`
**Visual reference:** `.superpowers/brainstorm/1707-1796933542/content/calmer-v2.html` (approved; the spec's "Design review notes" override it where they differ)

## Global Constraints

- Colors exactly: Ink `#05080C`, Text `#C3CDD7`, Muted `#8A97A6`, Rule `#142030`, Edge `#9ED8FF`, Signal `#2FA8F5`, Depth `#186C9F`. Signal is the only accent. Depth is used only on headline line 3.
- Background: flat Ink plus one faint radial Signal glow behind the hero. No facets, no other gradients.
- Fonts: Unbounded only for the headline and section headings; Hanken Grotesk for everything else; monospace only for real code like `X-Cache: Hit`.
- No numbered markers, no ALL-CAPS labels (except the headline itself), no middle-dot strings, no `→` on links or buttons. Sentence-case headings.
- Left-aligned single column: text max 44rem, wrap max 68rem.
- Section order: header, hero, Problems I've debugged (`#debugging`), This site (`#site`), About (`#about`), footer. No clock.
- Motion: only the three headline lines appear in sequence on load (CSS-only). Under `prefers-reduced-motion: reduce`, no animation.
- No phone number or street address anywhere.
- Unknown values use markers starting `TODO-ISAAC` (`TODO-ISAAC-EMAIL`, `TODO-ISAAC-LINKEDIN`, `TODO-ISAAC-DEGREE`). `grep -rn TODO-ISAAC site` must print nothing before merging to `main`.
- One `h1`, visible `:focus-visible` outline in Signal, body text contrast ≥ 4.5:1 on Ink.
- Story, fact and next-step wording comes from the current `site/index.html` at `HEAD`, tightened, same meaning.

## Review Focus

1. **Opened outside CloudFront** (file preview): the hero live line and the route keep their static text; no console errors.
2. **Phone width (375px):** the wide Unbounded "ENGINEER" and the route must not cause horizontal scrolling.
3. **Reduced motion or JS disabled:** all content visible; nothing left at `opacity: 0`.
4. **Fonts blocked:** fallback stacks render readable text immediately.
5. **Missing resume:** `/resume.pdf` must exist before merge, or the Resume link 404s to the error page.

---

### Task 1: Page shell and hero

**Files:**
- Modify (full rewrite): `site/index.html`

**Interfaces:**
- Produces: CSS custom properties `--ink --text --muted --rule --edge --signal --depth`; `.wrap`; sections as `<section id="..." aria-labelledby="...-h"><h2 id="...-h">...</h2>`; nav links to `#debugging #site #about`.
- Produces: `<p id="hero-route">` with static text "This page reached you through Amazon CloudFront." for Task 3 to fill.

- [ ] **Step 1:** `git switch -c portfolio-redesign` → `Switched to a new branch 'portfolio-redesign'`

- [ ] **Step 2: Write the shell.** Title `Isaac | Cloud Support Engineer`; meta description naming cloud support and AWS. Header: `isaacbuilds.dev` and nav "Debugging", "This site", "About". Hero: small "Hi, I'm Isaac." then the `h1` with three block lines CLOUD / SUPPORT / ENGINEER (Edge, Signal, Depth; `clamp(2.25rem, 8vw, 5rem)`); intro:

  > New grad (TODO-ISAAC-DEGREE). I managed a restaurant while finishing my degree, so I'm used to fixing problems for real people under pressure. Now I build and troubleshoot infrastructure on AWS.

  Solid button `mailto:TODO-ISAAC-EMAIL` "Email me"; text links `/resume.pdf` "Resume" and `TODO-ISAAC-LINKEDIN` "LinkedIn"; then `#hero-route` in Muted.

- [ ] **Step 3: Headline reveal.** `@keyframes rise { from { opacity: 0; transform: translateY(.4em); } }` on the three lines, `.5s both`, delays 0 / .12 / .24s; `animation: none` under reduced motion.

- [ ] **Step 4: Verify.** Open `site/index.html` in the Browser pane: matches the mockup's hero; then `resize_window` preset `mobile` and run `document.documentElement.scrollWidth <= innerWidth` → `true`. Reset preset `desktop`.

- [ ] **Step 5: Commit** `git add site/index.html && git commit -m "Rebuild portfolio hero in the calm dark design"`

### Task 2: Content sections and footer

**Files:**
- Modify: `site/index.html`

**Interfaces:**
- Consumes: Task 1 variables and section pattern.
- Produces: in `#site`, the route `<ol class="route">` with ids `stop-edge`, `stop-s3`, `stop-s3-detail`, `route-note` and classes `stop served skipped badge-hit` (same as at `HEAD`), for Task 3.

- [ ] **Step 1: Problems I've debugged.** Two `<article>`s, no numbers. Each: `h3` title, small Muted service line (CloudFront / IAM and OIDC), then a `<dl>` with Symptom, Evidence, Fix. Story 1 "The 404 page that returned 200": page showed "404" text with status 200; `X-Cache: Hit` showed CloudFront serving a stale copy; re-uploaded the file and invalidated the cache. Story 2 "AWS refused GitHub Actions": the deploy role couldn't be assumed; CloudTrail showed GitHub's ID-based subject, not `owner/repo`; redeployed the trust policy with that value, which also blocks a recreated repo with the same name.

- [ ] **Step 2: This site.** One-sentence summary; route You → Route 53 → CloudFront → S3 (horizontal ≥ 760px, vertical below; line and borders Signal; served stops filled; skipped stops dashed Muted; `.badge-hit` in Edge; no animation); the four facts; links "See the code" → `https://github.com/izach1/cloud-static-site` and "Read the design decisions" → `https://github.com/izach1/cloud-static-site#design-decisions`; closing sentence: next he's querying the access logs with Athena, adding alarms and a budget, and building a visitor counter with Lambda, API Gateway and DynamoDB.

- [ ] **Step 3: About.** "Why support" paragraph mapping restaurant management to calming upset customers, triage during a rush, training staff, and holding a job while studying. Degree line with `TODO-ISAAC-DEGREE`. Two short lists: **AWS** S3, CloudFront, Route 53, ACM, IAM, CloudFormation, CloudTrail, CloudWatch Logs; **Tools** Git, GitHub Actions, AWS CLI, cfn-lint, HTML, CSS, JavaScript.

- [ ] **Step 4: Footer.** Links "Email", "LinkedIn", "Source" (same targets as the hero; Source → repo) and "© 2026 Isaac". Space them apart; no middle dots.

- [ ] **Step 5: Verify** at desktop and mobile: sections in spec order, one `h1`, no horizontal scroll at 375px.

- [ ] **Step 6: Commit** `git add site/index.html && git commit -m "Add debugging stories, this-site and about sections"`

### Task 3: Live route script

**Files:**
- Modify: `site/index.html` (inline script)

**Interfaces:**
- Consumes: `#hero-route` (Task 1) and the route ids (Task 2).
- Produces: `fillRoute(): Promise<void>`, ported from the script at `HEAD`: `HEAD` request to `location.href` with `cache: "no-store"`; return early if `x-amz-cf-pop` is missing; keep the existing POP-to-city table; update the route stops and `#route-note` as before; additionally set `#hero-route` to `This page reached you through CloudFront in ${where}, ${hit ? "from its cache" : "fresh from S3"}.` Whole body in `try/catch` that keeps the static text.

- [ ] **Step 1: Port the script** and call `fillRoute()`.
- [ ] **Step 2: Verify outside CloudFront:** reload from file; static text stays; `read_console_messages` `onlyErrors: true` → none.
- [ ] **Step 3: Commit** `git add site/index.html && git commit -m "Show the live CloudFront route in the hero and site section"`

### Task 4: Error page

**Files:**
- Modify (full rewrite): `site/error.html`

- [ ] **Step 1: Write it** with the same tokens and fonts, no script. Title `Page not found | isaacbuilds.dev`; `h1` "This page isn't here." in Unbounded; one line "Check the address, or go back to the home page."; Signal button "Go to the home page" → `/`. Root-relative links only, since CloudFront serves this file for any missing path.
- [ ] **Step 2: Verify** at desktop and mobile in the Browser pane.
- [ ] **Step 3: Commit** `git add site/error.html && git commit -m "Restyle error page to match the portfolio"`

### Task 5: Final checks and handoff

**Files:**
- Add when provided: `site/resume.pdf`
- Modify: `site/index.html` (fill placeholders)
- Commit: `.gitignore`, spec, this plan

- [ ] **Step 1: Contrast.** Text, Muted and Signal on Ink ≥ 4.5:1; Depth on Ink ≥ 3:1 (large headline only). Compute with the WCAG formula in the Browser pane console.
- [ ] **Step 2: Reduced motion.** Confirm the reduced-motion block covers every element with an `animation`, and after 1s no element has computed `opacity` `0`.
- [ ] **Step 3: Commit docs** `git add .gitignore docs/superpowers && git commit -m "Add portfolio design spec and plan; ignore mockup files"`
- [ ] **Step 4: Fill placeholders** when Isaac provides email, LinkedIn, resume PDF and degree. `grep -rn TODO-ISAAC site` → no output; `site/resume.pdf` exists. Commit.
- [ ] **Step 5: Hand off.** Isaac pushes the branch, opens a PR, merges to `main`. Then check `https://isaacbuilds.dev` (hero live line shows a real edge location) and `https://isaacbuilds.dev/missing` (new error page, status 404).
