# 100xDevs Landing Page

A responsive redesign of the [100xDevs](https://100xdevs.com) landing page, built with **Next.js 16 (App Router)**, **React 19**, **TypeScript**, **Tailwind CSS v4**, **shadcn/ui** and **Motion** (Framer Motion).

The page showcases the 100xDevs bootcamps (Web Dev + DevOps, Web3, AI & ML) with an animated hero, a benchmark section, an FAQ and footers — designed to work across mobile, tablet and large desktop screens.

## Tech Stack

| Layer | Tech |
| --- | --- |
| Framework | Next.js 16.1.6 (App Router, Turbopack) |
| Language | TypeScript |
| UI | React 19, Tailwind CSS v4, shadcn/ui (`radix-ui`, `class-variance-authority`, `tailwind-merge`, `clsx`) |
| Animation | `motion` (Framer Motion) |
| Icons | `lucide-react` |
| Linting | ESLint 9 + `eslint-config-next` |

## Features

- **Animated hero** — a centered CTA card with tilted, motion-animated bootcamp "book" cards (Web Dev + DevOps, Web3, AI & ML) and a blurred sky-blue glow.
- **Fully responsive** — layout adapts with media-query breakpoints from `1280px` through `1680px+`.
- **Benchmark section** — highlight cards for outcomes (startups, careers, engineering, founders, growth).
- **FAQ** — accordion-style expandable questions per bootcamp.
- **Footer(s)** — links, instructors and social sections.
- **shadcn/ui primitives** — reusable `Button` and `Input` components with a `lib/utils.ts` `cn()` helper.

## Getting Started

Requires **Node.js 20+**.

```bash
# 1. Install dependencies
npm install

# 2. Run the development server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser. In development mode a `react-grab` inspector script is loaded automatically (see `app/layout.tsx`).

### Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the dev server with hot reload |
| `npm run build` | Create an optimized production build |
| `npm run start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project Structure

```text
.
├── app/
│   ├── layout.tsx        # Root layout, fonts (Inter, Geist) & metadata
│   ├── page.tsx          # Home page composition
│   ├── globals.css       # Tailwind v4 theme & global styles
│   ├── bg/page.tsx       # Scratch/preview page for the hero card background
│   └── book/page.tsx     # Empty route (book cards render inside Hero)
├── components/
│   └── ui/
│       ├── button.tsx, input.tsx   # shadcn/ui primitives
│       ├── Book.tsx                # Bootcamp "book" card
│       └── sections/
│           ├── Navbar.tsx, Hero.tsx
│           ├── Benchmark.tsx, FAQ.tsx
│           └── Footer.tsx, Footer2.tsx
├── lib/utils.ts          # `cn()` class-merge helper
├── public/               # Static assets (images, icons)
└── components.json       # shadcn/ui config
```

### Routes

| Route | Description |
| --- | --- |
| `/` | Landing page (Navbar → Hero → Benchmark → FAQ → Footer) |
| `/bg` | Isolated preview of the hero background card |
| `/book` | Placeholder route, renders nothing (book is part of Hero) |

## Customization

- Edit the landing page sections in `components/ui/sections/`.
- Edit the page composition in `app/page.tsx` and site metadata in `app/layout.tsx`.
- Theme tokens and global styles live in `app/globals.css`.
- Add more shadcn/ui components with `npx shadcn@latest add <component>`.

## Deploy on Vercel

The easiest way to deploy is the [Vercel Platform](https://vercel.com/new). Import the repository, and Vercel will detect Next.js and use the default build settings (`npm run build`). See the [Next.js deployment docs](https://nextjs.org/docs/app/building-your-application/deploying) for details.

## Credits

Design redesign by **DexT_17**. Original brand and content © 100xDevs.
