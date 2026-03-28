# TruMonie Landing Page Design Implementation Guide

## 1. Purpose
This document is the implementation source of truth for the AI UX/UI designer creating the TruMonie marketing landing page.

The TruMonie **mobile app is the bank**.  
The website is a narrative layer that:
- Explains what the app does.
- Shows why it matters in real life.
- Builds trust.
- Pushes users to download the app.

---

## 2. Brand Positioning
Use this exact strategic framing:
- Product category: Mobile-first digital banking app.
- Core promise: One trusted app for money movement, bills, savings, group finance (Ajo/Esusu), FX, remittance, and card control.
- Brand tone: Confident, clear, warm, modern, practical.
- Avoid tone: Corporate-boring, hype-heavy crypto slang, generic fintech cliché language.

Design personality:
- Clean but expressive.
- Premium utility, not luxury fashion.
- Human and community-aware.
- Distinct from white/purple generic SaaS templates.

---

## 3. Audience
Primary:
- Young professionals and founders in African urban markets.
- Salary earners, freelancers, side-hustlers.
- Users who pay bills often and need fast transfer reliability.

Secondary:
- Community savers (Ajo/Esusu users).
- Cross-border users (remittance + FX scenarios).
- Users who want stronger money control and trust signals.

---

## 4. Page Goal Hierarchy
Priority order:
1. Communicate that TruMonie is a complete mobile bank.
2. Make feature breadth understandable in under 15 seconds.
3. Build trust with security/compliance cues.
4. Drive app download CTA clicks.

---

## 5. Information Architecture
Page sections in exact order:
1. Sticky header / nav.
2. Hero.
3. Why TruMonie.
4. Feature reveal grid.
5. Security + trust section.
6. Final CTA section.
7. Footer.

Anchor navigation labels:
- Features
- Why It Matters
- Security

---

## 6. Layout System
Desktop canvas behavior:
- Max content width: `1120px`.
- Horizontal page padding: `4vw` equivalent.
- Section vertical spacing: `72px` to `80px`.
- Card radius: `22px`.
- Grid gap: `14px` to `16px`.

Desktop composition rules:
- Hero: 2-column split (copy left, visual/phone preview right).
- Why section: 3 equal cards.
- Feature section: 4-column grid (8 feature cards).
- Security section: 2-column split (text panel + process panel).
- CTA section: centered block.

Tablet behavior (`<=1020px`):
- Hero becomes 1 column.
- Security becomes 1 column.
- Feature grid becomes 2 columns.
- Why section remains stacked (1 column).

Mobile behavior (`<=760px`):
- Sticky header can become static.
- Nav links collapse/hide; keep brand + primary CTA.
- All card grids become 1 column.
- Keep generous whitespace; no cramped forms.

---

## 7. Typography System
Primary sans:
- `Space Grotesk` (weights 400, 500, 700)

Display serif accent:
- `Instrument Serif` (normal + italic)

Type hierarchy:
- Hero H1: `clamp(2rem, 4vw, 4rem)`, tight line-height (`~1.02`), negative tracking.
- Section H2: `clamp(1.6rem, 2.3vw, 2.7rem)`.
- Card titles: `1.1rem`, semibold-bold.
- Body: `1rem` equivalent with muted color.
- Eyebrow labels: uppercase, letter spacing `0.12em`, `~0.78rem`.

Copy styling note:
- Use serif accent only for selective emphasis (for uniqueness).
- Do not use serif for body text.

---

## 8. Color System (Tokens + Usage)
Use these exact base tokens:

```css
--bg: #f4f8f6;
--bg-soft: #e7f0ec;
--surface: #ffffff;
--surface-strong: #0d2a25;
--text: #12211e;
--text-muted: #415853;
--text-invert: #eff7f4;
--primary: #008a6f;
--primary-2: #00a885;
--accent: #ff8c42;
--border: #c9d9d3;
```

Usage rules:
- Background: pale green-ash neutrals.
- Primary brand actions: teal gradient (`primary -> primary-2`).
- Accent: orange only for highlights, not full backgrounds.
- Trust/dark panels: deep green-charcoal surfaces.
- Borders: soft visible, never pure gray default.

Do not use:
- Purple-heavy schemes.
- Flat white-only background.
- Over-saturated neon palette.

---

## 9. Motion and Animation System
Animation style:
- Purposeful and calm.
- Movement supports hierarchy, not decoration.

Global motion rules:
- Standard transition duration: `220ms`.
- Reveal duration: `620ms`.
- Easing for hover micro-motion: `ease`.
- Easing for section reveal: smooth deceleration style.

Required animations:
1. On-load hero reveal:
- Hero copy enters with slight upward translate and fade.
- Phone visual enters with slight delay.

2. On-scroll section reveal:
- Each major block/card fades in + translateY from 16-20px.
- Trigger threshold around 15% viewport intersection.
- One-time reveal (no replay on reverse scroll).

3. Button interaction:
- Hover: subtle `translateY(-2px)`.
- Active press: return to base.
- Add soft shadow pulse on primary only.

Reduced motion accessibility:
- If reduced motion is enabled, disable transform animations.
- Keep all content visible by default when JS is unavailable.

---

## 10. Component Spec and Exact Button Texts
### Header
Elements:
- Logo text: `TruMonie`
- Nav links:
  - `Features`
  - `Why It Matters`
  - `Security`
- Right CTA button text: `Get The App`

### Hero
Eyebrow:
- `MOBILE-FIRST BANKING`

H1:
- `One app for your money movement, savings, and trust.`

Subtitle:
- `TruMonie is the bank in your pocket. Send money, pay bills, join Ajo groups, save with purpose, convert FX, and manage cards from one secure mobile app.`

Buttons:
- Primary: `Download App`
- Secondary: `See What It Does`

### Why TruMonie Cards
Section eyebrow:
- `WHY TRUMONIE`

Section heading:
- `Built for daily life, not just transactions.`

Card 1:
- Title: `Clarity`
- Body: `One clean mobile experience for wallets, transfers, savings, bills, and remittance.`

Card 2:
- Title: `Community`
- Body: `Ajo/Esusu group cycles help people save together with transparent contribution flow.`

Card 3:
- Title: `Control`
- Body: `Set spending guardrails, freeze account access, and manage cards when needed.`

### Features Grid
Section eyebrow:
- `WHAT THE APP DOES`

Section heading:
- `Your financial toolbox in one mobile bank.`

Cards:
- `Wallets` — `Hold NGN and USD balances with statement history.`
- `P2P Transfers` — `Send money instantly by phone, email, or username.`
- `Bank Transfers` — `Move funds from wallet to bank accounts with payout flow.`
- `Bills` — `Pay utilities, airtime, data, and save beneficiaries.`
- `Ajo / Esusu` — `Create groups, collect cycles, rotate payouts, and track activity.`
- `Savings Vaults` — `Create goal-based vaults, deposit and withdraw with lock rules.`
- `FX` — `Get quotes and convert between supported currencies inside the app.`
- `Remittance + Cards` — `Receive/send remittance and manage virtual card state.`

### Security Section
Section eyebrow:
- `TRUST LAYER`

Heading:
- `Security and compliance designed into the flow.`

Bullet texts:
- `JWT session-based access controls for authenticated actions`
- `KYC workflow with encrypted sensitive identity data`
- `Velocity and transaction limits to reduce abuse risk`
- `Audit logging for sensitive operations and state changes`

Secondary panel heading:
- `How TruMonie helps users`

Timeline texts:
- `Open account and access wallets in-app.`
- `Move money, pay bills, save, and join group savings cycles.`
- `Stay in control with risk checks, limits, and account tools.`

### Final CTA
Heading:
- `TruMonie is the app. This site is your guide.`

Body:
- `Explore what the mobile bank can do, then get started on your phone.`

Buttons:
- `App Store`
- `Google Play`

### Footer
Brand label:
- `TruMonie`

Footer text:
- `Mobile banking for wallets, savings, community finance, and trusted money movement.`

---

## 11. Visual Direction for Uniqueness
To keep the page unique:
- Use subtle atmospheric gradients and soft “orb” background layers.
- Use mixed typography (sans + selective serif display moments).
- Use a dark “phone shell” mock card in hero to simulate app glance.
- Mix card densities: some compact, some breathing-space heavy.
- Avoid repetitive identical card heights if visual rhythm can stay balanced.

Do not:
- Clone Stripe/Linear layouts.
- Use generic icon rows with no narrative.
- Use stock purple-glass fintech styles.

---

## 12. Accessibility and Usability Requirements
Must-have:
- Text contrast meets WCAG AA.
- Focus states visible for all links/buttons.
- Buttons minimum touch target: 44px height.
- Semantic heading order H1 -> H2 -> H3.
- Meaningful link text (no “click here”).
- Motion-safe fallback for reduced-motion users.

---

## 13. Technical Delivery Constraints
Expected output:
- Single-page responsive layout.
- Desktop + mobile parity.
- Lightweight animation system.
- Clean CSS variables for theme control.

Implementation preference:
- Semantic HTML.
- Token-driven CSS architecture.
- Minimal JS (reveal observer + small interaction layer).

---

## 14. QA Checklist for Designer Output
Before handoff completion, verify:
- All required sections are present in the correct order.
- All button texts exactly match this guide.
- Copy matches this guide without accidental rewrite.
- Mobile layout remains readable without overflow.
- CTA buttons are visible above the fold in hero and again in final CTA.
- Motion does not block readability.
- Security/trust messaging is clear and not buried.
- Visual language feels distinct and not template-generic.

---

## 15. Optional Enhancement Layer (If Needed)
If adding richer storytelling:
- Add app screenshot carousel after hero.
- Add testimonial strip with real user archetypes.
- Add FAQ accordion near footer.
- Add “How TruMonie fits your day” timeline.

These enhancements must not replace core sections above.

