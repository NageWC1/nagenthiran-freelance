# Progress Report

Last updated: 2026-11-10. Minimal-detail dashboard — full reasoning and dated history live in `freelance-monetization.md` (pricing/positioning) and `freelance-operations.md` (delivery mechanics).

## 2026-11-10: WhatsApp Business catalog set up

9 square catalog profile images made in Canva (folder `FAHahlzrwb4`) and exported to `catalog-image/`. Paste-ready text for each item (name, price, link, item code, description) is in `whatsapp-catalog.md`; all 9 items have been created in WhatsApp Business. New prices: desktop apps from £500, websites from £250, new Project Tutoring & Code Review at £15/hour (tutoring only, never doing the project). Full detail in `freelance-monetization.md` → "WhatsApp catalog profile images — 2026-11-10".

Still open: page 3 of the Canva design "whats app catalouges" (`DAHXx_oV08M`) mentions university project solutions / academic report writing and must be reworded before it is sent.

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
| Mobile/Desktop Apps | from £150, custom for full builds |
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

Nothing left to prepare. User sends Post 1 (`flyer-image/cv-resume-linkedin.png`) first, staggered from there — not all 6 to the same group in one go.
