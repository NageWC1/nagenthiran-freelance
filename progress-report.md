# Progress Report

Last updated: 2026-12-01. Minimal-detail dashboard — full reasoning and dated history live in `freelance-monetization.md` (pricing/positioning) and `freelance-operations.md` (delivery mechanics).

## 2026-12-01: Upwork profile — Portfolio section, 7 entries drafted

New distribution channel alongside WhatsApp: an Upwork profile. Title and description were already done in an earlier session; this one covered the Portfolio section (title, role, ≤600-char description, up to 5 skills per project). Chose 7 items from the `nagenthiran-portfolio` repo's project cards and `templates/` sample-site gallery, favoring relevance to the services actually sold over the academic-style ML demos: **nagenthiran.com**, **Spot to Go** (Android app), **Web Scraper** (Python), **Harbour & Pine Estates** (sample real-estate site), and three more sample sites titled "[site type] — [brand name]" rather than the bare fictional name — **Photography Portfolio Website — Wren & Line Photography**, **Coffee Roastery Landing Page — Ashgrove Roasters**, **Skincare E-Commerce Website — Salt & Bloom**. Full drafted copy for all 7 saved in Claude Code memory; left-out candidates (5 ML/medical project cards, 3 more sample sites, 5 portfolio templates) are noted as fallback options. Full detail: `freelance-monetization.md`'s 2026-12-01 entry.

## 2026-11-11: Page 3 fixed, app flyer price split, Individual Service Ads descriptions drafted

Closed out both open items from 2026-11-10 below: page 3 of "whats app catalouges" (`DAHXx_oV08M`) was reworded to remove the university-project/academic-reports framing, and the desktop/mobile price split (from that same session) is now reflected in the master pricing table, which had never actually been updated to match. Also caught and fixed a stale "app development flyer" (`DAHYbp6A8i4`) still showing one combined £250 tier instead of the new split prices. Separately drafted share-ready descriptions (name + caption + WhatsApp link + matching site-demo link) for the Websites, Portfolios, CVs, Decks, and Apps posts in the "Individual Service Ads" Canva folder, at the user's request, ahead of sharing them one by one. Full detail: `freelance-monetization.md`'s 2026-11-11 entry and `dicussion/progress-report.md`.

## 2026-11-10: WhatsApp Business catalog set up

9 square catalog profile images made in Canva (folder `FAHahlzrwb4`) and exported to `catalog-image/`. Paste-ready text for each item (name, price, link, item code, description) is in `whatsapp-catalog.md`; all 9 items have been created in WhatsApp Business. New prices: desktop apps from £500, websites from £250, new Project Tutoring & Code Review at £15/hour (tutoring only, never doing the project). Full detail in `freelance-monetization.md` → "WhatsApp catalog profile images — 2026-11-10".

~~Still open: page 3 of the Canva design "whats app catalouges" (`DAHXx_oV08M`) mentions university project solutions / academic report writing and must be reworded before it is sent.~~ **Fixed 2026-11-11, see above.**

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

The original 6-post plan below was overtaken by the Canva-based catalog/ad work (see 2026-11-10/11 above) — the WhatsApp Business catalog is live, and the Individual Service Ads folder is being worked through post-by-post with the user. Remaining before that batch can go out: finish descriptions for Documents/AI-humanizing, Social Media, and Website Care Plans; get the user's verdict on the reskinned catalogue page 1 before touching pages 2–11; fix the Website dev flyer's missing WhatsApp number and the AI Content Humanizing flyer's contradictory mockup photo.
