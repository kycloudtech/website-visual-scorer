# Industrial Manufacturing — Before/After: 56 → 76 (+20 points)

**URL:** bisonconvey.com  
**Industry:** Industrial Conveyor Belt Manufacturing (Mining, Ports, Steel, Cement)  
**Dates evaluated:** v1: 2026-04-26 / v2: 2026-04-26 (same day, post-update)  
**Evaluator notes:** This is the most instructive case in our benchmark set. A single round of targeted fixes produced a 20-point improvement in one working day — moving the site from "do not deliver" to "good, ship with minor remaining tasks." The fixes cost near-zero in design time and zero in external spend.

---

## Score Comparison

| Dimension | v1 (Before) | v2 (After) | Delta |
|-----------|-------------|------------|-------|
| Visual Hierarchy | 12/25 | 20/25 | **+8** |
| Brand Consistency | 11/20 | 15/20 | **+4** |
| Conversion Guidance | 13/25 | 18/25 | **+5** |
| Readability | 14/20 | 15/20 | +1 |
| Performance Perception | 6/10 | 8/10 | +2 |
| **Total** | **56/100** | **76/100** | **+20** |

**v1 Verdict:** 🔴 重构级 — Do not deliver in current state  
**v2 Verdict:** 🟡 良好 — Ship with minor remaining tasks

---

## What Changed (and What It Cost)

The +20 point improvement came from fixing exactly **three blocking issues** identified in the v1 audit. No redesign. No new content. No developer sprint.

### Fix 1: Replaced AI-generated images with real product/scene photos
**v1 finding:** Product images had filenames like `Gemini_Generated_Image_2fh26g2fh26g2fh2-1.png`, directly exposing that images were AI-generated.  
**Risk:** Mining and port procurement managers doing due diligence would immediately question whether the company actually manufactures what it claims.  
**Fix:** Replace with real factory/product photography. Add real industrial scene images (mining quarry, port, steel plant) as hero images.  
**Score impact:** Visual Hierarchy +8, Brand Consistency +4

### Fix 2: Replaced wrong company's certification image
**v1 finding:** The certifications section showed a certificate with filename `HiTop-Motion_Certification` — a completely different company's document.  
**Risk:** This is a legal liability issue, not just a visual one. Displaying another company's certificates as your own is misrepresentation.  
**Fix:** Replace with BisonConvey's own ISO 9001, SGS, CE, and OHSAS certificates.  
**Score impact:** Conversion Guidance +3 (trust signal legitimacy restored)

### Fix 3: Established a brand color system
**v1 finding:** The site had no discernible color identity — black text on white, no brand accent color, no visual anchoring.  
**Fix:** Implemented a dark base (charcoal/black) with gold/amber accent color. Applied consistently to headings, CTA buttons, and highlight elements.  
**Score impact:** Visual Hierarchy +4, Brand Consistency +2

---

## v1 Detailed Findings

### 🚨 Block (v1)

**AI image filenames exposed**
Filename: `Gemini_Generated_Image_2fh26g2fh26g2fh2-1.png` visible in page source.  
This is an automatic Block regardless of overall score. Industrial B2B buyers checking supplier credibility will find this.

**Wrong company's certification displayed**
Filename: `HiTop-Motion_Certification` — a different manufacturer's document shown as BisonConvey's own certification.  
Automatic Block. Legal and credibility risk.

**No hero imagery — text-only first screen**
Heavy industrial buyers need to see the product or the factory within the first screen to establish that the company physically exists and manufactures what it claims.

### ⚠️ Improve (v1)

- No brand color system (any competitor looks more professional)
- "Premium" positioning claimed in copy but not supported by visual treatment
- Trust signals (years, countries, certifications) scattered rather than consolidated near CTA
- Inquiry form accessible only by scrolling to page bottom

---

## v2 Remaining Issues (Post-Fix)

### 🚨 Block (v2)

**"Download Catalog" button links to `#`**
The primary secondary CTA on the hero section — "Download Catalog" — clicks to nothing. For industrial buyers, a product catalog is a core decision-making tool. A broken catalog link on the hero is a conversion killer.  
*Fix: Link to actual PDF, or remove the button until the PDF is ready.*

### ⚠️ Improve (v2)

**Number animation renders as raw string `0123456789`**
The animated counter section (Years / Countries / Product Lines / Client Satisfaction) shows the raw animation character sequence in some rendering environments. If JavaScript fails to initialize, the display is actively harmful.  
*Fix: Set final numeric values as HTML defaults; animate as progressive enhancement only.*

**WhatsApp contact only in footer**
For buyers in Africa, Middle East, and Southeast Asia — common markets for mining/port conveyor suppliers — WhatsApp is the primary B2B communication channel. Having it only in the footer significantly reduces mobile conversion.  
*Fix: Add WhatsApp link adjacent to primary hero CTA.*

**Hero lacks numeric trust anchors**
"Since 2005" and "30+ Countries" are present in the page but only appear in a lower section. The hero subtitle is generic ("Engineered for durability and performance...").  
*Fix: Add one line of trust data below the hero CTA buttons: `Since 2005 · 30+ Countries · ISO 9001 Certified`*

---

## Key Lesson for Website Builders

The three fixes that produced +20 points were all **content and asset issues**, not design issues:

1. Image authenticity (real vs AI-generated)
2. Document authenticity (correct company's certificates)
3. Brand color application (consistent accent color)

None required a developer. None required new design work. All three were **quality control failures** that a pre-delivery checklist would have caught.

This is the core use case for this scoring system: not to replace design judgment, but to catch preventable mistakes before client delivery.

---

## Pre-Delivery Checklist (derived from this case)

Before delivering any B2B manufacturing website, verify:

- [ ] All image filenames are meaningful and contain no AI tool names
- [ ] All certification images belong to the site's own company (check filename + visual content)
- [ ] All CTA buttons resolve to real pages or anchors (no `#` links)
- [ ] Placeholder text (`Lorem ipsum`, `[COMPANY NAME]`, etc.) has been replaced
- [ ] The hero section includes at least one real product or facility photograph
- [ ] A brand color appears consistently on buttons and accent elements throughout
- [ ] JavaScript-dependent content (counters, animations) has correct fallback values in HTML
