# Little Wonders International Kindergarten — Demo Site

- **Business:** Little Wonders International Kindergarten (روضة ليتل وندرز الدولية)
- **Category:** kindergarten / preschool (روضة / حضانة)
- **pitch_type:** site
- **Locale:** ar (Amman, Jordan) — Arabic-first, full RTL (`dir="rtl"`, `lang="ar"`), bilingual EN accents
- **Address:** WVQ8+RQX, Omar Khulayfat, Amman, Jordan
- **Phone / WhatsApp:** +962 77 5555751 (CTA → https://wa.me/962775555751)
- **Hours:** Sun–Thu 8:00 AM – 4:00 PM; Friday & Saturday closed
- **Build date:** 2026-07-25
- **Demo URL:** https://aro-software.github.io/demo-little-wonders-international-kindergarten/

## Art-direction note
Bright, trustworthy "international" premium — playful but polished. The design is built almost
entirely from type, colour and CSS/SVG shapes since only one photo was available. Two signature
devices, both pulled from the business's own storefront: (1) a recreated **round sun-face "Little
Wonders" wordmark** rendered in pure SVG (yellow ring + smiling sun), and (2) a **rainbow-pencil
spectrum ribbon** used as the recurring section divider, echoing the colourful pencil mural on
their facade. Palette: sunny cream paper, sky blue, sun yellow, coral (from the red fence), deep
ink navy, plus a six-stop rainbow spectrum reserved for the signature ribbon. Type: Baloo
Bhaijaan 2 (rounded Arabic + Latin display) with Tajawal (clean Arabic body) — two families only,
to protect mobile Lighthouse. Tagline energy taken from the wall itself: "Every child is brilliant"
(كل طفل نجم). Enroll-now WhatsApp CTA appears in the hero, sticky header, a mid-page enroll band,
contact card, footer, and a mobile sticky bottom bar.

## Content-policy note (Places-grounded)
All copy is generic and truthful. **No fabricated credentials or statistics** — no years in
operation, child/staff counts, accreditations, testimonials, or prices. The only cited metric is
the **Google rating of 4.6**, attributed to Google. The stated opening hours were provided and are
shown as given. Program cards describe generic offerings (age groups, bilingual learning, daily
activities, care & safety) with no invented specifics. No jewellery / Khalili reference anywhere.

## Assets note
Only **one** photo was used: `assets/facade-logo-mural.jpg` — the business's stone facade showing
the round "Little Wonders" sun logo, the name banner, and the colourful pencil/cartoon mural. It
serves as the hero background and the single framed facade showcase. **All of the business's other
Google Places photos were withheld because they showed identifiable children** and did not clear
privacy screening. No web downloads, no hotlinking, no fabricated/AI photos, and no fake photo
grid — the rest of the page is intentionally type-, colour-, and SVG-driven.

## Tech
- Single self-contained `index.html` (inline CSS + JS). Only external request: Google Fonts.
- Mobile-first at 375px, clamp() fluid type, tap targets ≥ 44px, no horizontal scroll.
- Tasteful 60fps motion (IntersectionObserver reveals, hero entrance, condensing sticky header,
  smooth-scroll nav, subtle hover) — transform/opacity only, `prefers-reduced-motion` fully
  respected (content visible without JS).
- No consent trackers; no localStorage-dependent features.

Footer credit: **Demo by ARO Solutions** · https://www.aro.solutions
