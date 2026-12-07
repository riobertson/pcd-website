# PCD Website — Claude Session Handoff
**Date:** December 7, 2026  
**Repo:** github.com/riobertson/pcd-website  
**Live site:** Auto-deploys from `main` branch via Vercel  
**Last commit:** `1805368` — Fix leadership names and staff roster

---

## Project Overview

**Purpose Church of Denton** — static site on Vercel, auto-deploys from GitHub `main`.  
Backend: Firebase Firestore REST API (project: `purposechurchdenton`, API key: `AIzaSyDpE_gUXCy12EO6qwcz2BuFMyiY1UcJc-w`)

**Brand:**
- Colors: Burgundy `#6B1F3A`, Gold `#C9A84C`, Navy `#0E1B2E`, Cream `#FAF7F2`, Dark bg `#07101C`
- Fonts: Cormorant Garamond (headings) + Jost (body)
- Address: 3401 E University Dr #101, Denton, TX 76208

---

## Completed Tasks (This Session)

### ✅ Hero Section Redesign (commit `598aed4`)
- Full-bleed dark background (`#07101C`) replacing old light hero
- Oversized stacked typography: "Purpose / Church / of Denton" in Cormorant Garamond
- Ghost letterform background elements (huge transparent "Purpose" / "Church" text)
- Subtle CSS cross graphic with gold glow at intersection
- `fadeUp` entrance animations staggered on load
- Info bar at bottom: Sunday 10AM–12PM · Midweek Manna Wed · Address
- Nav starts transparent, turns solid (`rgba(9,15,26,0.96)`) on scroll via `.nav.scrolled` class + JS

### ✅ All 7 Tabs Redesigned (commit `a7c9f7f`)
Complete dark-brand redesign of every tab section:

| Tab | Key Design |
|-----|-----------|
| **Leadership** | Dark bio cards + staff grid |
| **Events** | Dark event cards with date badges, gold recurring tags |
| **Beliefs** | 9 dark cards with CSS-drawn icons (no emojis), scripture quote block |
| **Plan Your Visit** | Service detail rows with CSS icons, numbered "What to Expect" cards |
| **Sermons** | Dark list with play buttons, series labels, "Miss a Sunday?" bar |
| **Groups** | Dark banner cards (Ladies / Men of Purpose), chip tags, Get Connected CTA |
| **Contact** | Fully classed form (all inline `style=""` removed), contact info panel |

**What was replaced across all tabs:**
- Identical gradient `page-hero` banners → per-tab dark heroes with ghost letterforms
- Emoji icons (📖 ✝ 🕊️ etc.) → CSS-drawn symbols
- All-white content zones → dark card system on `#07101C`/`#0E1B2E`
- Inline `style=""` attributes → proper CSS classes
- File size reduced: ~1.7MB → ~1.4MB (removed base64 carousel images)

### ✅ Leadership Section Populated (commits `b14de13`, `1805368`)
**Pastoral Bio Cards:**
- Senior Pastor **Michael Herron** — photo: `images/staff-michael-robertson.webp`
- First Lady **Mal Herron** — initials placeholder "MH" (no photo yet)

**Staff Grid:**
- **LaTara Robertson** — Church Admin & Minister
- **Tamara Wilson** — Worship Leader
- **Chelsea Ealy** — Church Maintenance Officer
- Children's Ministry removed per request

### ✅ Earlier Work (Previous Sessions)
- Recurring events: single Firestore record with recurrence metadata
- Recurring event chip on event cards (gold "EVERY / WED" tag with correct text color)
- Michael Robertson staff photo added to old carousel (file: `images/staff-michael-robertson.webp`)
- Sermon section redesign with animated card list and detail view
- Firebase-powered events, sermons, and contact form

---

## Pending / Future Tasks

### 🔲 Photos Needed
The following people need photos uploaded to the repo and wired into their placeholders:
- **First Lady Mal Herron** — replace `bio-initials-placeholder` ("MH") in Leadership bio card
- **Tamara Wilson** — staff avatar
- **LaTara Robertson** — staff avatar
- **Chelsea Ealy** — staff avatar

To add a photo: drop the image file into `/images/`, then update the HTML placeholder in the Leadership section. For bio cards use `<img src="images/filename.webp" class="bio-img">` inside `.bio-photo.bio-photo-img`. For staff avatars replace the initials div with an `<img>`.

### 🔲 Photo/Video Slideshow in Hero
User wants a crossfading photo slideshow behind the hero text when photos are ready. The hero background is currently CSS-only (`#07101C` + radial gradients). When photos are available:
- Add an array of image URLs to the hero JS
- Crossfade between them every 5–7 seconds using `opacity` transitions on absolute-positioned `<img>` elements behind `.hero-bg`

### 🔲 Real Map in Plan Your Visit
Current map box is a CSS placeholder (pin icon + address text). Consider embedding a Google Maps static image or linking out to Google Maps. iframes are blocked in artifacts but the live site can use them.

### 🔲 Sermon Content
Sermons tab pulls from Firestore. Currently shows sample/empty state. Pastor needs to add sermon records via the dashboard or Firestore console.

### 🔲 Groups Expansion
Only 2 groups currently (Ladies of Purpose, Men of Purpose). When more groups are added, update the `groups-grid` section in the Groups tab.

---

## File Structure
```
pcd-website/
├── index.html              # Main site (all tabs)
├── images/
│   └── staff-michael-robertson.webp   # Pastor Michael's photo
├── assets/
│   ├── wop-assignment-retreat-2027.webp
│   └── wop-retreat-2027-flyer.webp
├── api/                    # Twilio SMS API
├── privacy.html
├── terms.html
├── PurposeChurch_Dashboard.html
├── vercel.json
└── push.ps1
```

---

## Key CSS Classes Added This Session

```css
/* Hero */
.hero, .hero-bg, .hero-ghost, .hero-cross, .hero-inner
.hero-eyebrow, .hero-headline .line1/.line2/.line3
.hero-tagline, .hero-ctas, .cta-primary, .cta-outline
.hero-infobar, .info-item, .info-label, .info-value, .info-sub
.live-pill, .hero-scroll, .scroll-track
.nav.scrolled  ← added by scroll JS

/* Page Heroes (all tabs) */
.page-hero, .ph-ghost, .ph-inner, .ph-eyebrow, .ph-title, .ph-desc, .ph-divider

/* Shared Components */
.d-card, .d-card-gold, .css-icon, .btn-primary, .btn-outline
.sec-eyebrow, .sec-heading, .sec-rule

/* Leadership */
.bio-card, .bio-photo, .bio-photo-img, .bio-img, .bio-initials-placeholder
.bio-content, .bio-role, .bio-name, .bio-rule, .bio-quote, .bio-text
.staff-section, .staff-grid, .staff-card, .staff-avatar, .staff-name, .staff-role

/* Events */
.events-grid, .event-card, .event-header, .event-date-badge
.event-tags, .event-tag.recurring, .event-body, .event-title
.event-time, .event-desc, .event-footer, .events-note

/* Beliefs */
.beliefs-grid, .belief-card, .belief-icon, .belief-title, .belief-text
.beliefs-quote, .bq-text, .bq-ref

/* Visit */
.visit-grid, .visit-details, .visit-row, .vr-icon, .vr-label, .vr-value
.visit-map, .map-placeholder, .map-pin, .map-body
.expect-section, .expect-grid, .expect-card, .ec-num, .ec-title, .ec-text

/* Sermons */
.sm-list, .sm-card, .sm-play, .sm-info, .sm-series, .sm-title, .sm-speaker
.sm-miss

/* Groups */
.groups-grid, .group-card, .group-banner, .gb-ladies, .gb-men
.gb-cross, .gb-label, .gb-type, .gb-name, .group-body
.group-desc, .group-details, .gd-chip, .groups-join

/* Contact */
.contact-grid, .contact-info, .contact-row, .cr-icon-wrap
.contact-form, .form-row, .form-field, .sms-block, .form-submit
```

---

## How to Continue in a Local Session

1. `cd C:\Users\riobe\pcd-website`
2. `git pull` (gets all changes from this session)
3. `claude` (opens local Claude Code)
4. Paste this file's contents or reference it as context

The local session will have full file access — you can drop photos into `/images/` and reference them directly.
