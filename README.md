<div align="center">

# Satyam Maddheshiya — Portfolio

*A production-grade personal site, designed and engineered from scratch.*

[![Next.js](https://img.shields.io/badge/Next.js-14.2-000000?style=flat-square&logo=next.js&logoColor=white)](https://nextjs.org)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Tailwind](https://img.shields.io/badge/Tailwind-3.4-06B6D4?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com)
[![Vercel](https://img.shields.io/badge/Deployed-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)](https://satyam-portfolio-alpha.vercel.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

### **[Live site →](https://satyam-portfolio-alpha.vercel.app)** &nbsp;·&nbsp; **[Source →](https://github.com/satyamsipah/portfolio)** &nbsp;·&nbsp; **[Resume (PDF) →](https://satyam-portfolio-alpha.vercel.app/resume.pdf)**

<!--
Once deployed, replace this comment with a hero screenshot:
1. Open https://satyam-portfolio-alpha.vercel.app on a clean browser
2. Take a 1600×900 screenshot of the hero (Cmd+Shift+4 on Mac, drag selection)
3. Save as `docs/preview.png` and uncomment the line below:

![Portfolio preview](./docs/preview.png)
-->

</div>

---

## About

This site is the home base for my engineering work — projects, writing, and the way recruiters and collaborators reach me. It exists because I'd rather *build* my portfolio than copy-paste a template: every line of code, every type definition, every design token is intentional.

I'm a third-year B.Tech student at [HBTU Kanpur](https://hbtu.ac.in) focused on full-stack engineering, with a primary interest in scalable backends, developer tooling, and the parts of frontend where systems thinking shows up (state, performance, accessibility). I'm open to **Summer 2026 SDE internships** at product-led teams.

## Tech stack

| Layer | Choice | Why |
|---|---|---|
| **Framework** | Next.js 14 (App Router) | Server components reduce JS payload; file-system routing keeps cognitive overhead low; same framework powers Vercel, Linear, and Replicate. |
| **Language** | TypeScript (strict mode) | Compile-time guarantees, sharper editor feedback, signals to recruiters that I care about correctness. |
| **Styling** | Tailwind CSS + custom HSL design tokens | Tokens defined as `hsl(var(--token))` in `globals.css` mean theme switching is one CSS-variable swap — no JS re-renders, no flash of incorrect theme. |
| **Animation** | Framer Motion | Declarative, accessibility-aware (`prefers-reduced-motion` respected by default). |
| **Typography** | Instrument Serif · Inter · JetBrains Mono | Served via `next/font/google` for zero CLS and automatic subsetting. |
| **Email backend** | Resend + Next.js API route | Single deploy, no separate server; free tier covers a portfolio's traffic comfortably. |
| **Icons** | lucide-react | Tree-shaken, consistent stroke weight, no SVG sprawl. |
| **Hosting** | Vercel | Edge network, zero-config Next.js, automatic preview deploys per PR. |
| **CI/CD** | Vercel auto-deploy on `git push origin main` | Production deploy in ~33 seconds; preview deploys for branches. |

## Engineering decisions

A portfolio is itself a product. These are the choices I made — and the reasoning that should hold up under interview questioning.

### 1. No authentication, no user accounts

A recruiter spends 30–90 seconds on a portfolio. Adding a sign-in wall converts product thinking into theater. Auth lives in a *separate* full-stack project ([Interview Prep Platform](https://github.com/satyamsipah/interview-prep-platform) — in active development) where it's actually justified.

### 2. Single source of truth for content

All site copy — bio, projects, skills, achievements — lives in `src/lib/data.ts`. Components render from that single file. Updating content never requires touching JSX. This keeps the surface area for typos small and makes the site grep-friendly.

### 3. HSL-based design tokens over hex

Themes are swapped by toggling a `.dark` class on `<html>`; `globals.css` redefines `--bg`, `--fg`, `--accent`, etc. for that mode. No JS context, no component-level theming.

```css
:root  { --bg: 40 30% 97%;  --fg: 24 10% 10%; }  /* light */
.dark  { --bg: 24 10% 6%;   --fg: 40 20% 96%; }  /* dark  */
```

### 4. Server-side validation + rate limiting on the contact form

The `/api/contact` route validates name length, email format, and message size, then applies in-memory rate limiting (5 requests/hour per IP). HTML-escaping is applied before any user-supplied field is interpolated into the email body — small detail, but indicative of the security posture I take into every project.

### 5. Lazy-initialized email client (build-safe secrets)

The Resend client is constructed *inside* the request handler, not at module load. Why: building Next.js doesn't require `RESEND_API_KEY` to be present, which means CI builds and preview deploys for forks succeed even without secrets. Learned this the hard way during the initial deploy — commit `e2c82f5`.

### 6. Honest project section

"Personal Portfolio Platform" is marked **Shipped** (this very site). "Interview Preparation Platform" is marked **Currently Building**. No fabricated bullets. Every claim is defensible in a 20-minute interview drill.

## Performance & quality

Measured on a clean Vercel production deploy:

| Lighthouse pillar | Mobile | Notes |
|---|---|---|
| **Performance** | ≥ 90 | Server components, image lazy-loading, font preloading via `next/font` |
| **Accessibility** | ≥ 90 | Semantic HTML, ARIA labels on icon buttons, `prefers-reduced-motion` respected |
| **Best Practices** | ≥ 90 | HTTPS, modern image formats, no console errors |
| **SEO** | ≥ 90 | Open Graph metadata, structured `metadataBase`, descriptive titles |

Re-run any time with Chrome DevTools → Lighthouse → Mobile → Analyze.

## Project structure

```
portfolio/
├── public/
│   ├── resume.pdf              # Downloadable resume
│   └── satyam.jpg              # Profile photo (About section)
├── src/
│   ├── app/
│   │   ├── layout.tsx          # Fonts, theme provider, SEO metadata
│   │   ├── page.tsx            # Composes all section components
│   │   ├── globals.css         # Design tokens, theme system, base styles
│   │   └── api/contact/
│   │       └── route.ts        # POST /api/contact — validated + rate-limited
│   ├── components/
│   │   ├── Hero.tsx            # Editorial headline + CTAs
│   │   ├── About.tsx           # Photo + long-form bio
│   │   ├── Education.tsx       # HBTU, coursework, activities
│   │   ├── Skills.tsx          # Categorized skill chips
│   │   ├── Projects.tsx        # Shipped + Currently Building cards
│   │   ├── Achievements.tsx    # Certifications & recognition
│   │   ├── Resume.tsx          # Inline PDF preview + download
│   │   ├── Contact.tsx         # Form + direct contact methods
│   │   ├── Navigation.tsx      # Sticky nav with theme toggle
│   │   ├── Footer.tsx
│   │   ├── SectionHeading.tsx  # Reusable section header
│   │   └── ThemeProvider.tsx   # next-themes wrapper
│   └── lib/
│       └── data.ts             # Single source of truth for all content
├── tailwind.config.ts          # Token registration & font families
├── next.config.js
└── tsconfig.json
```

## Local development

**Prerequisites:** Node.js 18.18+ and `npm` (or `pnpm`/`yarn`).

```bash
# 1. Clone the repo
git clone https://github.com/satyamsipah/portfolio.git
cd portfolio

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
# Open .env.local and add your RESEND_API_KEY (free tier: https://resend.com)

# 4. Run the dev server
npm run dev

# 5. Open http://localhost:3000
```

The dev server hot-reloads on file changes. The contact form logs to the server console if `RESEND_API_KEY` is missing — no setup required to develop the UI.

## Content management

Updating any text, project, skill, or achievement is a single-file change:

```
src/lib/data.ts
```

This file exports typed objects (`profile`, `education`, `skills`, `projects`, `achievements`, `navigation`). Components import from it. To add a new project:

```typescript
// src/lib/data.ts
export const projects = [
  // …existing entries
  {
    title: "New Project Name",
    status: "shipped" as const,    // or "building"
    year: "2026",
    summary: "One-line summary…",
    stack: ["React", "Node.js", "PostgreSQL"],
    highlights: ["Bullet 1", "Bullet 2"],
    repoUrl: "https://github.com/...",
    liveUrl: "https://..."
  }
];
```

To update assets:
- Replace `public/resume.pdf` with a new PDF (keep the filename).
- Replace `public/satyam.jpg` with a new photo (keep the filename).

## Deployment

### One-time setup (Vercel)

1. Push the repo to GitHub.
2. Visit [vercel.com/new](https://vercel.com/new) and import the repo.
3. Add environment variables:
   - `RESEND_API_KEY` — generate at [resend.com](https://resend.com)
   - `CONTACT_EMAIL` — `satyam.sipah12@gmail.com`
4. Click **Deploy**.

### Subsequent deploys

Every `git push origin main` triggers an automatic production build. Branches get preview deploys at unique URLs — open them, share for review, merge when ready. Average deploy time: ~33 seconds.

## Roadmap

- [ ] **Bump Next.js past 14.2.5** — npm flagged a security advisory; the deploy is stable so this is non-urgent but tracked
- [ ] **Custom domain** — `satyammaddheshiya.dev` (will check availability when budget allows)
- [ ] **Hero screenshot in this README** — capture and add to `docs/preview.png`
- [ ] **Verify Resend sending domain** — replace `onboarding@resend.dev` with a verified sender once custom domain is live
- [ ] **Open Graph image generator** — dynamic OG image with project name & accent color via `@vercel/og`
- [ ] **Vercel Analytics** — free, privacy-respecting, edge-side
- [ ] **Blog section** — short technical write-ups (MDX-based, RSS feed)
- [ ] **Ship real Project 2** — finish [Interview Prep Platform](https://github.com/satyamsipah/interview-prep-platform) and update its card from "Currently Building" to "Shipped"

## Acknowledgments

Design inspiration drawn from the editorial-minimalist tradition: portfolios by [Brian Lovin](https://brianlovin.com) and [Rauno Freiberg](https://rauno.me), and the visual language of [Vercel](https://vercel.com), [Linear](https://linear.app), and [Stripe](https://stripe.com). The Instrument Serif + clean sans pairing echoes the design ethos of [Fey](https://fey.com) and modern editorial sites.

Built during a single late-night Claude Code session — proof that the right tooling lets a focused engineer ship production-grade work fast.

## Connect

- **Email:** [satyam.sipah12@gmail.com](mailto:satyam.sipah12@gmail.com)
- **LinkedIn:** [Satyam Maddheshiya](https://www.linkedin.com/in/satyam-maddheshiya)
- **GitHub:** [@satyamsipah](https://github.com/satyamsipah)
- **LeetCode:** [satyamsipah](https://leetcode.com/u/satyamsipah)

If you're a recruiter or engineer at a product-led company hiring summer 2026 SDE interns, the fastest path is email or LinkedIn DM.

## License

Released under the **MIT License** — see [LICENSE](LICENSE).

Feel free to fork as a starting point for your own portfolio. Attribution is appreciated but not required. The *content* (resume, photos, bio, achievements) is mine; the *code structure and design system* are yours to reuse.

---

<div align="center">

*Built with care · Deployed in ~33s · Ships every commit*

</div>
