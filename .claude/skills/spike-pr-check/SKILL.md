---
name: spike-pr-check
description: Full test pass for a Spike website (website_astro) pull request. Use every time, before raising a PR, before marking one ready for review, and again after pushing new commits to an open PR. Also use when asked to "raise a PR", "open a PR", "check my PR" or "is this ready".
---

# Spike website PR check

Run every check below yourself, fix what fails, then raise the PR with the report at the end of this file. The reviewer relies on that report and won't repeat the tests.

## Rules

- **Don't raise the PR while a check fails.** Fix it and rerun. If you can't fix it, raise a draft PR and say what fails at the top.
- **Never mark a check as passed unless you ran it on the final commit** and saw the result. A missing or empty result is a fail. If you couldn't run something, write "Not tested" and why.
- **After any new commit,** rerun the checks and update the report.
- **Compare with production.** A problem that production also has isn't yours: note it and leave it alone.
- **Never merge.** Sreekar reviews and merges.

## Setup

1. Run `git fetch origin`, then merge `origin/production` into the branch. Fix conflicts by keeping what both sides meant to do.
2. Make a second worktree on `origin/production`, outside the repo folder. Run `npm ci` and `npm run build` in both.
3. Serve both builds with `npx astro preview --port <port>`, on two different ports.
4. Install Playwright (Chromium, WebKit, Firefox), Lighthouse and axe-core in a temporary folder. Never add them to the repo.

## Checks

### 1. Branch
- [ ] The PR targets `production`. If it was stacked on another PR that has since merged, retarget it.
- [ ] No merge conflicts, and only files this change needs.
- [ ] No new packages or lockfile changes, unless the PR explains why.

### 2. Code
- [ ] The build passes with no new warnings compared with production.
- [ ] `npm test` passes. If a signup form or `workers/` changed, so does `node --test workers/insights-subscribe/test.mjs`.
- [ ] The repo's `audit` skill reports nothing that needs fixing.
- [ ] Anything removed (component, style, text key) isn't used elsewhere, and no unused code is left behind.
- [ ] If a page's content or design changed: commit, run `npm run build && npm run dates`, then commit `src/data/pageDates.json`.
- [ ] If text in a guide or a migration resource changed, its PDF is regenerated with `npm run pdf`.

### 3. Rest of the site
- [ ] Compare every built HTML page with production. Only the pages you meant to change should differ. Ignore CSS file hashes and the random ids and dot positions that change on every build.
- [ ] For a header, footer, layout or global style change, also open every page at 390px and 1440px on both builds. Compare layout, sideways scrolling and script errors.

### 4. Screen sizes
Test each changed page, plus the homepage and `/pricing/` if the header or footer changed.
- [ ] Chromium at 280, 320, 360, 375, 390, 414, 430, 540, 640, 767, 768, 820, 1023, 1024, 1180, 1279, 1280, 1366, 1440, 1920 and 2560px.
- [ ] WebKit and Firefox at 320, 375, 768, 1024, 1280, 1440 and 1920px.
- [ ] Phone landscape (844x390) and a short laptop window (1280x540).
- [ ] No sideways scrolling, cut-off text, overlaps or new script errors. Measure the text itself, not just its box: hidden overflow can hide a cut-off heading.
- [ ] Nothing next to the change has moved or wrapped differently.
- [ ] Still readable on a 390px screen with the browser's default text size at 24px and 32px (set this through Firefox preferences).
- [ ] Look at the screenshots yourself, in light and dark header states. Measurements miss ugly line breaks.

### 5. Interactions
- [ ] Every new or changed link, button, menu and download works with a mouse, the keyboard, and a tap on Android (Chromium) and iPhone (WebKit).
- [ ] The first tap works. A button that opens on focus and toggles on click can open and close in a single tap.
- [ ] Keyboard: everything is reachable, the focus outline is visible, and Esc closes menus.
- [ ] Animations are checked after they finish, and with reduced motion turned on.
- [ ] Forms are tested with a dry run. Never send test signups to the live site.

### 6. Accessibility and speed
- [ ] axe shows no new violations compared with production, including with menus open.
- [ ] Lighthouse: 3 runs each on mobile and desktop, for both builds, on the pages from check 4. Run nothing else at the same time. Use the median.
  - Accessibility and SEO: 100.
  - Performance: no more than 2 points below production. If it's lower, do 5 more runs on both before calling it noise.
  - Best practices: same as production. It shows 81 locally, which is expected.

### 7. Copy and SEO
- [ ] The title, meta description, canonical, single h1 and schema are still correct on changed pages.
- [ ] All internal links and downloads open.
- [ ] Copy says "alert", never "page", for notifying someone, and "Spike", not "Spike.sh". No em dashes or emojis.
- [ ] Repeated lines and numbers match the wording now on production.

### 8. Real phones (Khushi)
Run `npx astro preview --host`, give Khushi the network address, and ask her to try the change on a real iPhone and Android phone on the same Wi-Fi. Don't tick this for her.

## PR description

Say what changed and why, name anything removed or replaced, and add before and after screenshots for desktop and mobile. Then add this report, filled in:

```
## Test report
Tested commit: <sha>, with production <sha> merged in

| Check | Result |
|---|---|
| Branch, conflicts, packages | |
| Build, tests, audit | |
| Rest of the site | <pages compared>, <pages changed> |
| Screen sizes | <sizes and browsers>, <problems> |
| Interactions | |
| Accessibility (axe) | |
| Lighthouse mobile, PR / production | Performance _/_, Accessibility _/_, Best practices _/_, SEO _/_ |
| Lighthouse desktop, PR / production | Performance _/_, Accessibility _/_, Best practices _/_, SEO _/_ |
| Copy and SEO | |
| Real iPhone and Android | |

**Fixed while testing:**
**Not tested, and why:**
**Please look at:** <decisions or trade-offs for the reviewer>
```

If Lighthouse ran on several pages, add a row for each. When you finish, remove the extra worktree and stop the servers you started.
