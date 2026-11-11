# Progress Report

Last updated: 2026-11-11. Minimal-detail dashboard — full reasoning and dated history live in `freelance-monetization.md` (pricing/positioning) and `freelance-operations.md` (delivery mechanics).

## 2026-09-07 → 2026-11-11: this file was stale — see `freelance-monetization.md` instead

This dashboard went unmaintained while the real work moved to Canva and was tracked in `dicussion/progress-report.md` instead: the 7 pricing-catalog flyers, the 26-design individual-service-ad batch, the Canva Pro quota unblock, a full visual QA pass, the WhatsApp Business catalog (9 items, live), the desktop/mobile price split (desktop now from £500, mobile stays from £150), and — today — a fix to the catalogue's academic-framing page 3, a matching fix to the "app development flyer" (now two tiers, not one stale combined price), and drafted share-ready descriptions (name + caption + WhatsApp link + site link) for the Websites, Portfolios, CVs, Decks, and Apps posts in the Individual Service Ads folder. Full detail: `freelance-monetization.md`'s "2026-09-07 → 2026-11-10 catch-up" and "2026-11-11" entries, and `dicussion/progress-report.md`.

**Pricing snapshot and next-action sections below are corrected as of today** (desktop app row was stale); the posts table and bug history below remain accurate for the original 6 local-HTML flyers specifically.

## 2026-09-07: all 6 flyers redesigned

Visual theme swapped from the old dark navy/teal to the light white/blue theme matching the redesigned `nagenthiran-portfolio` site, plus a new reassurance line on every flyer aimed at reducing hesitation to message ("you don't need a plan/full spec/polished draft — just message me"). All 6 re-rendered, verified, and unchanged in pricing/scope. Full detail in `freelance-monetization.md`'s 2026-09-07 status entry.

## Posts — send order decided 2026-08-31, ready to send

| # | Post | PDF | Image (send this) |
|---|---|---|---|
| 1 | CV / Résumé / LinkedIn | `posts/cv-resume-linkedin.pdf` | `flyer-image/cv-resume-linkedin.png` |
| 2 | Websites (+ Monthly Care Plans, Domain & Hosting Setup add-on) | `posts/websites.pdf` | `flyer-image/websites.png` |
| 3 | Documents & Presentations (+ AI Content Humanizing bundled in) | `posts/documents-presentations.pdf` | `flyer-image/documents-presentations.png` |
| 4 | Mobile & Desktop Apps (+ App Store Submission Handling add-on) | `posts/mobile-desktop-apps.pdf` | `flyer-image/mobile-desktop-apps.png` |
| 5 | Custom AI Tools & Automation | `posts/ai-tools-automation.pdf` | `flyer-image/ai-tools-automation.png` |
| 6 | AI Content Humanizing (standalone) — **send more selectively**, not a broad blast | `posts/ai-content-humanizing.pdf` | `flyer-image/ai-content-humanizing.png` |

Reasoning for the order: open cheapest/lowest-risk/broadest-appeal, let price climb roughly with the credibility each prior send builds, save the most novel/highest-consideration offers for last. Full reasoning in `freelance-monetization.md` → Launch plan.

All 6 flyers drafted, rendered to single-page A4 PDF, visually verified, and converted to PNG (~200dpi) — nothing left to prepare, they're ready to attach and send as-is. Two bugs caught and fixed during review passes, both before any flyer was sent:
- **Pricing:** the AI Content Humanizing price bundled into the Documents post said "from £60," inconsistent with the standalone post's true £20 floor — corrected on both posts and in the master pricing table.
- **Centering (2026-08-31, larger fix):** every flyer PDF generated via Chrome's `--print-to-pdf` was silently miscentered — content shrunk to ~82% and left-anchored instead of centered, ~4x more whitespace on the right than the left. Root cause was the print pipeline itself, not the CSS (which was verified genuinely symmetric). Fixed by switching the render pipeline to screenshot-based PNG + PDF-built-from-that-PNG (details in `CLAUDE.md`) and regenerating all 6 PDFs and PNGs. Re-verified via direct pixel measurement, not just by eye.

None sent to a client yet.

## Pricing snapshot

All prices are a deliberate, researched discount off beginner-freelancer market rates (not guesses) — see `freelance-monetization.md`'s "Pricing revision" and "Custom AI Tools" sections for the market-rate comparisons behind each number.

| Category | Range |
|---|---|
| CV / LinkedIn | £10–25 |
| Websites | £150–350+ |
| Website Care Plans | £10–35/mo |
| Mobile Apps | from £150, custom for full builds |
| Desktop Apps | from £500, custom for full builds |
| Documents/Slides | £35–85 |
| AI Content Humanizing | £20–60+ |
| Custom AI Tools | £150–250+, custom for automations |
| Social Media Handle | £10/post, £30 for the 4-platform bundle |

## Open decisions blocking the first real client

From `freelance-operations.md`:
- Hosting platform default (Netlify / Vercel / Cloudflare Pages / GitHub Pages)
- Payment method for UK→Sri Lanka transfers (Wise / Revolut)
- Edit-tracking method for Care Plan clients
- Mobile/desktop app delivery workflow (who holds the developer account, update process)
- AI usage cost pass-through mechanism for Custom AI Tools (client's own API key vs. user's key + invoicing)

## Next action

The original 6-post plan below was overtaken by the Canva-based catalog/ad work (see the 2026-09-07 → 2026-11-11 note above) — the WhatsApp Business catalog is live, and the Individual Service Ads folder is being worked through post-by-post with the user. Remaining before that batch can go out: finish descriptions for Documents/AI-humanizing, Social Media, and Website Care Plans; get the user's verdict on the reskinned catalogue page 1 before touching pages 2–11; fix the Website dev flyer's missing WhatsApp number and the AI Content Humanizing flyer's contradictory mockup photo.
