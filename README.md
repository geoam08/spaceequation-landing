# SpaceEquation Landing Page Prototype

Premium cinematic landing-page prototype for SpaceEquation, built with Next.js, TypeScript, Tailwind CSS, and Framer Motion.

## Visualize Immediately

Open this file directly in your browser:

```text
C:\Users\Surface\Documents\Job hunt\index.html
```

That standalone HTML preview does not require Node, npm, a terminal, or a dev server.

## Run the Next.js Version Locally

```bash
npm install
npm run dev
```

Open `http://localhost:3000`.

If `npm` is not recognized, install Node.js LTS from `https://nodejs.org/`, close and reopen your terminal, then run the commands again.

## Project Structure

- `app/page.tsx` loads the landing page.
- `components/LandingPage.tsx` controls section order.
- `components/sections/` contains the major page sections.
- `components/EngineeringBackground.tsx` and `components/SystemEquationVisual.tsx` contain SVG-based engineering visuals.
- `app/globals.css` contains global styling, focus states, reduced-motion handling, and shared utility classes.
- `public/assets/` contains current placeholder/generated images.
- `index.html` is a no-build browser preview of the same landing page direction.

## Replace Images

Replace these files when approved production imagery is available:

- `public/assets/aeroplane-avionics-hero.png`
- `public/assets/aeroplane-avionics-bench.png`
- `public/assets/avionics-pcb.png`
- `public/assets/avionics-hero.png`

The founder portrait placeholder is in `components/sections/FounderStory.tsx`.

## Edit Content

Most page copy lives directly inside section components in `components/sections/`.

Key files:

- Hero and brand statement: `components/sections/Hero.tsx`
- Founder narrative: `components/sections/FounderStory.tsx`
- Experience and process claims: `components/sections/LifecycleTimeline.tsx`
- Case study placeholders: `components/sections/CaseStudyPlaceholders.tsx`
- Vision copy: `components/sections/VisionSection.tsx`

## Reduce or Disable Animations

The site respects `prefers-reduced-motion` through CSS and the shared `Reveal` component.

To reduce animations globally:

- Edit `components/Motion.tsx` and lower transition durations.
- Remove `Reveal` wrappers where motion is not desired.
- Adjust the reduced-motion block in `app/globals.css`.

## Claims Requiring Approval Before Publishing

Confirm these before public launch:

- Vikram P. Reddy's exact title.
- The founder narrative and education wording.
- Prior career experience involving Crane Aerospace & Electronics, AMETEK, Safran, Bell, Bombardier, COMAC, Honeywell, and Firan Technology Group.
- DO-254, DO-160, SOI audit support, certification support, and environmental qualification wording.
- Any case study details, outcomes, metrics, client names, or testimonials.
- Founder quote or founder perspective.
- Contact email, LinkedIn URL, privacy link, and legal footer copy.

The prototype intentionally distinguishes founder prior career experience from SpaceEquation company engagements and avoids invented testimonials, metrics, certifications, and client relationships.
