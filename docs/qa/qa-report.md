# QA report — 30 Nov 2026

Quality pass of the MVP (plan block 11). Automated checks were run by Claude; the manual checklist is for a human reviewer.

## 1. Automated checks (Claude, Chrome only)

Run against a production build (`npm run build` + `vite preview`), every page in **English and Polish**: Home, For kids, Family, For adults, Schedule, Pricing, Events, Visit & contact, 404.

| Check                                                  | Tool                    | Scope                         | Result                                                                                                            |
| ------------------------------------------------------ | ----------------------- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Accessibility (WCAG 2.0/2.1/2.2 A + AA, best practice) | axe-core                | 18 URLs × 320 px and 1440 px  | ✅ 0 violations                                                                                                   |
| No horizontal scrolling                                | Playwright              | 18 URLs × 320 / 768 / 1440 px | ✅ none                                                                                                           |
| Keyboard focus order                                   | Playwright, Tab key     | Home, 1440 px                 | ✅ skip link first, then logo, nav, language switch, Book, page actions; visible 3 px focus outline on every stop |
| Lighthouse — Home (mobile)                             | Lighthouse              | `/`                           | Performance 95 · Accessibility 100 · Best practices 100 · SEO 92 → 100 after fix                                  |
| Lighthouse — Schedule (mobile)                         | Lighthouse              | `/schedule`                   | Performance 100 · Accessibility 100 · Best practices 100 · SEO 92 → 100 after fix                                 |
| Core Web Vitals (lab)                                  | Lighthouse              | Home                          | LCP 2.3 s · CLS 0 · TBT 190 ms                                                                                    |
| Component tests + a11y per story                       | Storybook + Vitest (CI) | 51 tests                      | ✅ pass on every PR                                                                                               |

### Findings

| #   | Finding                                                                         | Severity                              | Action                                                         |
| --- | ------------------------------------------------------------------------------- | ------------------------------------- | -------------------------------------------------------------- |
| 1   | `robots.txt` invalid: the SPA redirect returned the HTML page for `/robots.txt` | Low (SEO)                             | **Fixed** — added `public/robots.txt`                          |
| 2   | Home hero image is found late by the browser (set by React, not in the HTML)    | Low (LCP 2.3 s, still "good" < 2.5 s) | Future: preload the hero only on Home (e.g. with prerendering) |
| 3   | Some JavaScript is unused on first load (all pages in one bundle)               | Low                                   | Future: split pages with `React.lazy` if the site grows        |

## 2. Manual checklist (human)

Automated tools cannot judge appearance, and Claude can only test Chrome. Please check and tick:

### Browsers — on the Mac

| Check                                                               | Safari | Firefox |
| ------------------------------------------------------------------- | ------ | ------- |
| Fonts: headings Josefin Sans, body DM Sans                          | ☐      | ☐       |
| Home hero: headline on the empty wall, never over the woman         | ☐      | ☐       |
| Kids / Family / Adults photos: rounded corners, AI caption readable | ☐      | ☐       |
| Menu, language switch EN ↔ PL, all links work                       | ☐      | ☐       |
| Schedule tabs: click and keyboard (Tab, then arrow keys)            | ☐      | ☐       |
| Pricing FAQ opens and closes                                        | ☐      | ☐       |
| "Book" opens Fitssey in a new tab                                   | ☐      | ☐       |
| Tab key shows a visible focus outline everywhere                    | ☐      | ☐       |

Safari note: to move focus to links with Tab, turn on _Safari → Settings → Advanced → "Press Tab to highlight each item on a webpage"_.

### Phone

| Check                                                     | Result |
| --------------------------------------------------------- | ------ |
| Menu button opens and closes the menu; Escape/close works | ☐      |
| Text readable without zooming; buttons easy to tap        | ☐      |
| Photos load sharp and are not cut badly                   | ☐      |
| Schedule tabs and class cards fit the screen              | ☐      |

### Content and design (human judgement)

| Check                                                      | Result |
| ---------------------------------------------------------- | ------ |
| All facts match the 2026/27 snapshot (times, prices, ages) | ☐      |
| Polish texts read naturally                                | ☐      |
| Overall look feels like Find Balans                        | ☐      |

## 3. What this QA does not cover

- Visual regression testing (screenshot comparison between versions) — future.
- Screen reader testing with VoiceOver — recommended as a short manual check before publishing the case study.
- Real-device testing on Android.
