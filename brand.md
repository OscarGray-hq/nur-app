# NUR — Brand Brief

## Overview
- **Name:** Nur (Arabic for "light") — *nur.app*
- **Tagline:** Know yourself at a cellular level.
- **One-liner:** Nur is a precision home diagnostic device and AI subscription that tracks cortisol, glucose, and inflammation — and delivers a personalised weekly health brief.
- **Stage:** VALIDATION (landing page live, waitlist building)

## Positioning
- **Category:** Precision health intelligence
- **Analogy:** Apple-meets-Hermès for personal health
- **NOT:** Clinical, medical, pharmaceutical, wearable fitness tracker
- **IS:** Premium, minimal, intelligent, personal

## Target Customer
- Health-conscious professionals, 28–50
- London-based (initial market), expanding to major European cities
- Already spending on health — gym memberships, supplements, therapy, nutrition
- Time-poor, high-performing, curious about optimisation
- Frustrated by generic advice and one-size-fits-all wellness

## Product
1. **Nur Device** — sleek home biomarker testing kit (fingertip sample)
   - Tracks: cortisol, glucose, inflammation markers
   - 60-second test from home
2. **Nur AI Subscription** — interprets results, spots trends, gives actionable advice
   - Weekly Health Brief delivered to phone
   - Personalised protocol: sleep, nutrition, movement, stress

## Revenue Model
- Device: one-time purchase (TBD pricing — est. £150–250)
- Subscription: monthly AI brief & analysis (est. £25–40/mo)
- Founding member offer: 40% off subscription for life

## Brand Identity

### Colour Palette
- Background: Deep Charcoal `#1a1a1a`
- Text: White `#ffffff`
- Accent / CTA: Warm Gold `#C9A84C`
- Secondary: Mid Charcoal `#222222`, Light Charcoal `#2e2e2e`

### Typography
- Font: **Inter** (Google Fonts)
- Weights: 300 (body), 400 (regular), 600 (medium-bold), 700 (headings)
- Style: Clean, geometric, modern sans-serif

### Visual Language
- Minimal, dark, premium
- Abstract SVG geometric rings / radial gradients — no stock photos
- Lots of negative space
- Subtle gold accents on key moments (CTA, highlights, step numbers)

### Tone of Voice
- Confident, calm, precise
- Speaks to the intelligent professional
- Avoids: clinical jargon, fear-mongering, pseudoscience hype
- Uses: clarity, directness, subtle sophistication

## Competitive Landscape
- **Levels (CGM):** glucose only, US-focused, more "biohacker" positioning
- **ZOE:** gut microbiome focus, UK-based, subscription, more mass market
- **Thriva / Forth:** periodic blood testing, clinical feel, no AI personalisation
- **Whoop / Oura:** wearable-based, activity/HRV focus, no biomarker testing

**Nur's edge:** Biomarker breadth (cortisol + glucose + inflammation) + AI interpretation + premium positioning + weekly actionable brief

## Deployment Notes
- Single `index.html` — deployable to **Netlify in one drag-and-drop**
- Form uses `data-netlify="true"` — Netlify Forms handles submissions for free
- No external dependencies except Google Fonts CDN
- Add a `/success` page to Netlify for form success redirect (optional)
- Custom domain: point `nur.app` to Netlify via DNS CNAME/A records

## Next Steps
1. Deploy to Netlify (free tier)
2. Connect `nur.app` domain
3. Set up Netlify Forms notifications to Gabriel's email
4. Drive waitlist signups via LinkedIn content + personal network
5. At 200+ signups: validate with 10 user interviews
6. Assess: build device vs. partner with existing biomarker lab for MVP

