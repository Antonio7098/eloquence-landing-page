# Eloquence Landing Page Brief (Beta)

## 1) Summary
Eloquence is a **voice-first AI speech coach** that provides real-time, personalized feedback during natural conversation and tracks progress across skills like clarity, eloquence, and persuasiveness.

This landing site is for the **beta**. There is **no sign-in** required on the website.

## 2) Primary goal
Drive beta adoption via a clear call-to-action that communicates:
- The product value quickly
- The product is **in beta**
- Users can **download the app directly**

## 3) Audience
- People who want to improve speaking (clarity, confidence, persuasiveness)
- Early adopters willing to try a beta app

## 4) Core message
**“Voice-first AI speech coaching in real conversation.”**

Supporting points:
- Real-time conversation loop (speak → transcript → AI response audio)
- Background assessment and structured feedback
- Skill tracking over time (up to 2 tracked skills)

## 5) CTAs
### Primary CTA (hero)
Button label (exact): **“Join the beta testing now”**

Button behavior:
- Navigate to `/download` (recommended) OR trigger platform selection (iOS/Android) inline.

### Secondary CTA
- “Watch demo” (anchors to demo section or opens a short video modal)

## 6) Required routes / pages
### `/` (Home)
Single-page marketing layout.

### `/download`
Beta download page.

Requirements:
- Prominent beta disclaimer
- Separate download actions for iOS and Android (even if one is “coming soon”)
- If you have a single universal link, still provide platform guidance text

### `/privacy`
Privacy Policy page.

Important:
- Must be a stable URL. The mobile app links to this via `EXPO_PUBLIC_PRIVACY_URL`.

### `/terms`
Terms of Service page.

Important:
- Must be a stable URL. The mobile app links to this via `EXPO_PUBLIC_TERMS_URL`.

### `/support`
Support page.

Requirements:
- Contact email
- Optional: feedback form link
- Optional: known issues section

## 7) Home page information architecture (recommended sections)
### A) Hero
- Headline
- 1–2 sentence subheadline
- Primary CTA: “Join the beta testing now”
- Secondary CTA: “Watch demo”

### B) How it works (3–5 steps)
Example structure:
1. Speak naturally
2. Get an AI response (voice)
3. Receive feedback in the background
4. Track skill progress over time

### C) Key features
Include 4–6 feature cards:
- Voice-first interaction
- Real-time coaching loop
- Pipeline visibility (optional wording: “see what the app is doing in real time”)
- Skill tracking (up to 2 skills)
- Detailed feedback with examples

### D) Screenshots / demo
- 2–4 screenshots from the mobile UI
- Optional 15–30 second demo video

### E) Beta expectations
A short callout block:
- “This is a beta: occasional latency, occasional transcription errors, and rapid iteration.”
- Encourage feedback

### F) FAQ
Suggested questions:
- “What platforms are supported?”
- “Is it free during beta?”
- “Do I need an account?” (Answer: “No, not for beta download/use on the website.”)
- “What does it help me improve?”

### G) Footer
Include links:
- Privacy
- Terms
- Support

## 8) Visual / UX requirements
- Modern, minimal, fast-loading
- Mobile-first responsive layout
- Accessible (WCAG-minded): semantic headings, contrast, keyboard nav
- Clear “beta” labeling near primary CTA and on `/download`

## 9) Technical requirements (new repo)
Recommended implementation:
- Next.js (App Router) + Tailwind
- Static-first pages where possible (fast + cheap to host)

No authentication required.

Required environment/config hooks:
- A single place to configure download links:
  - `IOS_BETA_URL`
  - `ANDROID_BETA_URL`
  - `SUPPORT_EMAIL`

## 10) SEO requirements
- Unique title/description for `/`
- OpenGraph/Twitter cards for `/`
- `sitemap.xml` and `robots.txt`

## 11) Analytics (minimal)
Track only essential events:
- `cta_join_beta_clicked` (hero)
- `download_ios_clicked`
- `download_android_clicked`

## 12) Content inputs needed (from you)
- App store / beta links:
  - iOS link:
  - Android link:
- Support email:
- 2–4 screenshots (preferred: 1290×2796 or similar)
- Optional: 15–30s demo video

## 13) Acceptance criteria
- Home page clearly communicates product + beta state within 5 seconds
- Primary CTA labeled exactly “Join the beta testing now”
- `/privacy` and `/terms` exist and are stable URLs suitable for linking from the mobile app
- `/download` provides direct download actions with clear platform guidance
- Lighthouse-oriented quality bar:
  - Good performance on mobile
  - No obvious accessibility violations

## 14) Nice-to-haves (post-MVP)
- Email capture waitlist (if you later want to throttle beta)
- Testimonials section
- Changelog / “What’s new in beta”
