# Sidebar-08 Dashboard

A modern dashboard interface built with [Next.js](https://nextjs.org) (App Router), [Tailwind CSS v4](https://tailwindcss.com), and [shadcn](https://ui.shadcn.com) (`base-nova` style on `@base-ui/react`).

## Features

- **Modern Dashboard Typography**: Self-hosted Google Fonts via `next/font/google` in [`app/layout.tsx`](app/layout.tsx):
  - **Inter** (`--font-sans`) for crisp UI & body text
  - **Plus Jakarta Sans** (`--font-heading`) for headings (`h1`–`h6`)
  - **JetBrains Mono** (`--font-mono`) for monospace metrics and code
- **Light, Dark & System Theme**:
  - Flicker-free initial theme detection before first paint via an inline script in [`app/layout.tsx`](app/layout.tsx)
  - Zero-dependency [`ThemeProvider`](components/theme-provider.tsx) synced with `localStorage` and OS `prefers-color-scheme`
  - Accessible [`ThemeToggle`](components/theme-toggle.tsx) dropdown (`Light`, `Dark`, `System`) in the dashboard header
  - Refined OKLCH color tokens for surfaces, borders, sidebar, and charts in [`app/globals.css`](app/globals.css)
- **Collapsible Sidebar Layout**: Built with [`AppSidebar`](components/app-sidebar.tsx) and [`app/dashboard/page.tsx`](app/dashboard/page.tsx) (redirected from `/`).

## Getting Started

Install dependencies and start the development server:

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser (automatically redirects to `/dashboard`).

## Scripts

- `npm run dev` — Start the Next.js development server
- `npm run build` — Create an optimized production build
- `npm run start` — Start the production server
- `npm run lint` — Run ESLint

## Project Structure

```text
app/
  dashboard/page.tsx   # Main dashboard page with header & theme toggle
  globals.css          # Tailwind v4 theme tokens (light/dark OKLCH & fonts)
  layout.tsx           # Root layout, Google Fonts, and theme initialization
  page.tsx             # Redirects to /dashboard
components/
  app-sidebar.tsx      # Main sidebar navigation
  theme-provider.tsx   # Client theme state & system preference sync
  theme-toggle.tsx     # Light / Dark / System switcher menu
  ui/                  # Base UI + shadcn primitives
```
