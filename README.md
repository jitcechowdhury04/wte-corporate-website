# [BRAND NAME] — Corporate Waste-to-Energy & Hydrogen Platform

Enterprise Next.js (App Router, TypeScript, Tailwind CSS) corporate website, interactive feasibility screening tool, and brand/digital-identity documentation for **[COMPANY NAME]** operating across Waste-to-Energy (WtE), Plasma Gasification, Waste-to-Hydrogen, Conventional Hydrogen Engineering, and Circular Resource Recovery.

---

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start development server
npm run dev

# 3. Lint & Production Build
npm run lint
npm run build
npm run start
```

Open `http://localhost:3000` in your browser.

---

## Key Project Structure

- `src/config/site.ts` — Central corporate identity, navigation, contact placeholders, and SEO defaults.
- `src/data/` — Structured content modules (`technologies.ts`, `waste-streams.ts`, `services.ts`, `projects.ts`, `industries.ts`, `insights.ts`, `careers.ts`).
- `src/components/brand/Logo.tsx` — 3 SVG corporate logo concepts (Primary, Horizontal, Icon-Only).
- `src/components/visuals/` — Animated Hero Facility Schematic, Interactive Process Diagrams, and Circular Economy Loop.
- `src/app/` — Complete Next.js App Router pages, legal/regulatory pages, `sitemap.ts`, `robots.ts`, and API routes (`/api/enquiry`, `/api/careers`, `/api/health`).
- `public/downloads/corporate-profile.pdf` — 12-page branded Corporate Profile PDF (generated via `scripts/generate_corporate_profile.py`).
- `docs/` — Complete documentation suite:
  - `docs/BRAND_IDENTITY.md`
  - `docs/CORPORATE_DIGITAL_IDENTITY_PLAN.md`
  - `docs/SEO_STRATEGY.md`
  - `docs/TECHNICAL_AND_MAINTENANCE_GUIDE.md`
  - `docs/TESTING_REPORT.md`
  - `docs/FINAL_PROJECT_REPORT.md`

---

## Environment Variables

Copy `.env.example` (or create `.env.local`) for production email/database integration. In local development without `SMTP_*` variables, `/api/enquiry` and `/api/careers` validate inputs and report Local Development Mode safely without exposing secrets.

See `docs/TECHNICAL_AND_MAINTENANCE_GUIDE.md` for full deployment, domain/DNS, and email configuration instructions.
