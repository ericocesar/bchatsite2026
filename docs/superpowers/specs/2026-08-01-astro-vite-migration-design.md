# Migrate `bchat2026` to Astro + React + Vite — Design Spec

**Date:** 2026-08-01
**Status:** Draft, awaiting user approval
**Supersedes:** legacy single-page `index-HTML5-VIDEO.html` (jQuery + Vendetta-era plugins)

---

## 1. Goal

Rebuild the `bchat2026` "hombre / Coming Soon" site as a multi-page static site using **Astro (SSG) + React islands + Vite**, dropping jQuery, the 226 KB `plugins.css`, and the 1.3 MB legacy `plugins.js` family. Adopt a **creative fork** of the original visual identity — keep the dark, atmospheric "Coming Soon" feel, but ship a fresh design system (Syne + Inter typography, custom CSS tokens, no kukuri hover effect, custom menu overlay). Replace the original effect library (`birds.js`, `snow.js`, `fog.js`, `particles.min.js`, `plugins-birds.js`, `plugins.js`) with a focused atmospheric stack: **video background + `tsparticles` (particles) + Canvas 2D fog + Canvas 2D snow**.

---

## 2. Architecture

```
Astro 4 (SSG, output: 'static')
├─ src/pages/
│   ├─ index.astro          (/, Home/Hero)
│   ├─ about.astro
│   ├─ services.astro
│   ├─ works.astro
│   ├─ contact.astro        (ContactForm island)
│   └─ api/contact.ts        (serverless endpoint OR removed — TBD per integration choice)
├─ src/layouts/
│   └─ BaseLayout.astro     <head>, fonts, global CSS, <Nav/>, <Atmosphere/>, <ViewTransitions/>, <slot/>
├─ src/components/astro/
│   ├─ Footer.astro
│   ├─ PageHero.astro
│   └─ SectionGrid.astro
├─ src/components/react/
│   ├─ Nav.tsx              client:load
│   ├─ Atmosphere.tsx       client:load
│   │   ├─ VideoBg.tsx
│   │   ├─ Particles.tsx
│   │   ├─ Fog.tsx
│   │   └─ Snow.tsx
│   └─ ContactForm.tsx      client:visible
├─ src/content/
│   ├─ config.ts            (Zod schemas)
│   ├─ works/               (works collection entries)
│   ├─ services/            (services collection entries)
│   └─ team/                (about page team entries)
├─ src/styles/
│   ├─ tokens.css           (CSS custom props — colors, type scale, spacing)
│   ├─ reset.css            (modern reset)
│   ├─ global.css           (typography, layout primitives)
│   └─ nav.css              (menu overlay styles)
├─ src/lib/
│   ├─ particles-engine.ts  (pure functions used in tests)
│   ├─ fog-engine.ts        (pure functions used in tests)
│   ├─ snow-engine.ts       (pure functions used in tests)
│   └─ nav-helpers.ts       (path matching, active link detection)
├─ src/config/
│   ├─ particles.ts         (tsparticles config)
│   ├─ site.ts              (site metadata, nav links)
│   └─ social.ts            (social icon URLs/handles)
└─ public/
    ├─ videos/hombre.mp4    (self-hosted hero video)
    ├─ favicon.svg
    └─ robots.txt
```

**Build flow:** `astro build` → emits `dist/<route>/index.html` per route + hashed JS chunks for each React island + Astro-optimized image assets. Vite handles JS bundling, CSS code-splitting, ES2022 target.

---

## 3. Components and Contracts

### 3.1 `Nav` (React, `client:load`)

- **Props:** `{ currentPath: string; links: { href: string; label: string }[]; brand?: string }`
- **State:** `{ isOpen: boolean; isExiting: boolean }`
- **Refs:** trigger button (for focus return), first menu item (for initial focus trap)
- **Behavior:**
  - Click trigger toggles overlay
  - `Escape` closes overlay, returns focus to trigger
  - Focus trap when `isOpen === true` (Tab cycles within menu)
  - Active route gets `aria-current="page"` and `.is-active` class
  - Click on link navigates via Astro view transitions (no full reload)
- **No external deps** — pure React + CSS transitions
- **Cleanup:** event listeners removed on unmount

### 3.2 `Atmosphere` (React, `client:load`)

- **Props:** `{ layers?: ('video'|'particles'|'fog'|'snow')[]; videoSrc?: string; posterSrc?: string }`
- **Default layers:** all four, in z-order `video → fog → particles → snow` (bottom to top)
- **State:** `{ reducedMotion: boolean }` (derived from `window.matchMedia('(prefers-reduced-motion: reduce)')`)
- **Behavior:**
  - Mounts a single `<div class="atmosphere" aria-hidden="true">` with `position: fixed; inset: 0; pointer-events: none; z-index: 0`
  - Each layer mounts/unmounts based on `layers` prop
  - On `reducedMotion === true`: fog/snow/particles unmount, video gets `preload="metadata"` only (no autoplay)
  - Listens to `matchMedia` change events and re-evaluates on flip
- **Cleanup:** removes all child layers and listeners on unmount

### 3.3 `VideoBg` (React, child of `Atmosphere`)

- **Props:** `{ src: string; poster?: string }`
- **Renders:** `<video autoPlay loop muted playsInline preload="metadata" poster={poster}>`
- **Behavior:**
  - Single `<source src={src} type="video/mp4" />`
  - On `reducedMotion`: sets `preload="none"` and pauses the video immediately
  - Re-evaluates reduced-motion on prop change
- **Cleanup:** calls `video.pause()` and removes `<source>` on unmount

### 3.4 `Particles` (React, child of `Atmosphere`)

- **Wrapper around** `@tsparticles/react`'s `Particles` + `@tsparticles/slim` preset
- **Config imported from** `src/config/particles.ts`:
  - `particles.number.value: 80`
  - `particles.color.value: "#ffffff"`
  - `particles.opacity.value: 0.5`
  - `particles.size.random: true; min: 0.5; max: 2`
  - `particles.move.enable: true; speed: 0.6; direction: "none"; outModes: "out"`
  - `interactivity.events.resize: true` (reflow on window resize)
- **Cleanup:** `tsparticles` handles its own destruction on unmount

### 3.5 `Fog` (React, child of `Atmosphere`)

- **Owns** one `<canvas>` + `requestAnimationFrame` loop
- **State:** array of 8 fog layers with `{ x, y, scale, alpha, driftPhase }`
- **Rendering:** radial gradients (`ctx.createRadialGradient`) per layer, drift via `Math.sin(time * driftSpeed + driftPhase)` on `x`
- **Cleanup:** `cancelAnimationFrame`, removes the canvas element
- **Engine extracted to** `src/lib/fog-engine.ts` for unit testing (pure update/render functions)

### 3.6 `Snow` (React, child of `Atmosphere`)

- **Owns** one `<canvas>` + `requestAnimationFrame` loop
- **State:** 120 snowflake instances with `{ x, y, vy, vx, size, swayPhase }`
- **Behavior:** `y += vy`, `x += vx + sin(time + swayPhase) * 0.5`, respawn at top when `y > height`
- **Cleanup:** `cancelAnimationFrame`, removes canvas
- **Engine extracted to** `src/lib/snow-engine.ts`

### 3.7 `ContactForm` (React, `client:visible`)

- **Props:** `{ endpoint: string }`
- **State:** `{ name, email, message, status: 'idle'|'submitting'|'success'|'error', errors: Record<string,string> }`
- **Validation:** Zod schema shared with server endpoint
- **Submit:** `fetch(endpoint, { method: 'POST', body: JSON.stringify(payload) })`
- **Accessibility:**
  - `<form aria-describedby="contact-help">`
  - Errors in `aria-invalid` + `aria-describedby` per field
  - Status region: `aria-live="polite"` for success/error messages
- **No spam protection in MVP** (reCAPTCHA out of scope; honeypot field accepted as v1.1)

### 3.8 Content collections

- **`works` collection:** `{ slug, title, year, role, description, cover: image() }`
- **`services` collection:** `{ slug, title, summary, bullets: string[] }`
- **`team` collection:** `{ slug, name, role, bio, photo: image() }`
- All schemas in `src/content/config.ts` using Zod from `astro:content`

### 3.9 Typography

- **Display font:** `@fontsource-variable/syne` (400–800) — variable, self-hosted
- **Body font:** `@fontsource-variable/inter` (400–700) — variable, self-hosted
- **CSS vars:** `--font-display`, `--font-body` defined in `tokens.css`
- **No Google Fonts CDN request at runtime**

---

## 4. Data Flow and State

### 4.1 Build-time (Astro)

- Content collections read at build time, validated by Zod
- Images imported via `import logo from '../assets/logo.png'` → Astro emits AVIF + WebP + original, with `srcset`
- Site metadata, nav links, social handles in `src/config/*.ts`
- Routes generated automatically from `src/pages/`

### 4.2 Request-time (Client islands)

- Each React island is hydrated independently
- `Atmosphere` is mounted once per page on top of viewport
- `Nav` persists across navigations (no remount due to view transitions)
- `ContactForm` hydrates only when the contact page enters viewport
- **No shared client store.** Each island owns its state. Inter-island communication is out of scope.

### 4.3 Routing

- File-based via `src/pages/*.astro`
- `<ViewTransitions />` from `astro:transitions` mounted in `BaseLayout` for smooth page changes
- `<Nav>` detects current route via `window.location.pathname` (passed as prop from layout)

### 4.4 Forms / API

- Contact submission endpoint at `src/pages/api/contact.ts`:
  - `POST` JSON body `{ name, email, message }`
  - Validates with shared Zod schema
  - Forwards to Mailchimp transactional API (or any 3rd-party) **via env-driven adapter**
  - **MVP choice:** stash the payload as a JSON line to `tmp/contact.log` if no adapter configured. Production wiring is **explicitly deferred** — see "Out of Scope" §11.
- Returns `{ ok: true }` on success, `{ ok: false, error }` on failure

---

## 5. Build Pipeline

### 5.1 Dependencies

**Runtime (`dependencies`)**
- `astro` ^4
- `@astrojs/react` ^3
- `react` ^18
- `react-dom` ^18
- `tsparticles` ^3
- `@tsparticles/react` ^3
- `@tsparticles/slim` (preset)
- `@fontsource-variable/syne`
- `@fontsource-variable/inter`
- `zod` ^3

**Dev (`devDependencies`)**
- `typescript` ^5
- `@types/react`, `@types/react-dom`
- `vitest` ^1, `@testing-library/react`, `@testing-library/jest-dom`, `jsdom`
- `@playwright/test`
- `eslint` + `eslint-plugin-astro`, `prettier-plugin-astro`
- `@axe-core/playwright`

**Total runtime packages:** ≤ 10 (per success criteria).

### 5.2 Scripts (`package.json`)

```
"dev":       "astro dev"
"build":     "astro build"
"preview":   "astro preview"
"check":     "astro check"
"test":      "vitest run"
"test:e2e":  "playwright test"
"lint":      "eslint --ext .ts,.tsx,.astro src"
"format":    "prettier --write \"src/**/*.{ts,tsx,astro,css,md}\""
```

### 5.3 Configuration

- `astro.config.mjs`:
  - `integrations: [react()]`
  - `output: 'static'`
  - `vite.build.target: 'es2022'`
  - `vite.build.cssCodeSplit: true`
- `tsconfig.json`: extends `astro/tsconfigs/strict`
- `vitest.config.ts`: `environment: 'jsdom'`, alias `@/` → `src/`
- `playwright.config.ts`: web server `astro preview`, base URL `http://localhost:4321`
- `.gitignore`: `dist/`, `node_modules/`, `.astro/`, `playwright-report/`, `test-results/`

### 5.4 Image optimization

- Astro `<Image />` and `<Picture />` components used everywhere
- Originals converted to AVIF + WebP on build, `srcset` + `sizes` auto-generated
- Works grid uses `<Image width height />` to avoid CLS
- SVG assets inlined where possible

---

## 6. Testing Strategy

### 6.1 Unit (Vitest)

- `lib/particles-engine.test.ts` — pure update/render logic
- `lib/fog-engine.test.ts` — layer math (deterministic with seeded `time`)
- `lib/snow-engine.test.ts` — particle position updates, respawn boundary
- `lib/nav-helpers.test.ts` — `isActive(path, href)` matching rules
- `src/content/config.ts` — invalid entries rejected by Zod

### 6.2 Component (React Testing Library + jsdom)

- `Nav.test.tsx`:
  - opens on trigger click, closes on `Escape`
  - focus returns to trigger after close
  - active link has `aria-current="page"`
- `Atmosphere.test.tsx`:
  - default mount renders all four layers
  - `layers=[]` renders nothing
  - `prefers-reduced-motion` matchMedia mock → fog/snow/particles unmounted
- `ContactForm.test.tsx`:
  - client-side validation errors
  - submits and shows success state
  - shows server error state on failed fetch

### 6.3 E2E (Playwright)

- `smoke.spec.ts`: every route (`/`, `/about`, `/services`, `/works`, `/contact`) returns 200 and main heading visible
- `atmosphere.spec.ts`: video element plays (`video.play()` event fires), particles canvas non-empty bbox
- `a11y.spec.ts`: `@axe-core/playwright` runs on each route, fails on AA violations
- `contact.spec.ts`: full form submission round-trip

### 6.4 Coverage targets

- Lines: 80% unit, 70% component
- Routes: 100% covered by at least one smoke test
- Axe violations: 0 on AA critical/serious

---

## 7. Accessibility

- **Skip link:** `<a href="#main" class="skip-link">Skip to content</a>` (visible on focus)
- **Focus management:** visible `:focus-visible` rings using `--focus-ring` token
- **Menu accessibility:** focus trap, `Escape` to close, `aria-expanded` on trigger, `role="dialog"` + `aria-modal="true"` when open
- **`prefers-reduced-motion`:** disables particles/fog/snow animations and autoplay
- **Color contrast:** all text combinations must clear WCAG AA against video background OR text background gradient overlay
- **Keyboard:** all interactive elements reachable via Tab, no `tabindex > 0` used
- **Screen reader:** decorative canvas/video marked `aria-hidden="true"`; meaningful content rendered as text

---

## 8. Performance Budget

- **Lighthouse mobile (throttled, 4G CPU):** Performance ≥ 90, Accessibility ≥ 95, Best Practices ≥ 95, SEO ≥ 90
- **JS shipped to client:** ≤ 80 KB gzipped (React 18 + islands + tsparticles slim)
- **Largest Contentful Paint:** ≤ 2.5s on simulated 4G
- **Cumulative Layout Shift:** ≤ 0.05
- **First Input Delay:** ≤ 100ms
- **Font loading:** `font-display: swap`, no FOIT, no external requests

---

## 9. Open Questions (deferred to implementation)

1. **Mailchimp integration:** keep `<contact.php>` as-is behind a reverse proxy, or replace with Astro endpoint forwarding to Mailchimp API? **Decision deferred** to writing-plans step; spec keeps the endpoint shape generic (`/api/contact` POST JSON).
2. **Brand assets:** site name, logo, exact tagline — pulled from existing `index-HTML5-VIDEO.html` or from the user. **Pending input.**
3. **Video source:** keep `hombre.mp4` or replace? Original is hosted at `http://www.11-76.com/html5-videos/hombre.mp4` (external, must migrate to `/public/videos/`). **Decision deferred** — assume migration, possibly replacement.
4. **Video poster image:** supply or generate a gradient frame.

---

## 10. Out of Scope (v1)

- CMS or admin UI (content is build-time via files)
- Authentication, user accounts
- Internationalization (English only)
- Analytics integration (can be added via `<script>` injection or partytown in v1.1)
- reCAPTCHA / Turnstile (honeypot v1, real anti-spam v1.1)
- Server-side rendering (`output: 'static'` for v1; SSR/`output: 'server'` can be revisited)
- Tailwind CSS (custom CSS tokens chosen over utility framework for fork-creative aesthetic)

---

## 11. Success Criteria (DONE)

- `pnpm build` completes with no warnings from `astro check`
- `dist/` contains `index.html` for each of `/`, `/about`, `/services`, `/works`, `/contact`
- All Lighthouse mobile scores meet the budgets in §8
- Video background plays in Chrome, Firefox, Safari (desktop and mobile)
- `prefers-reduced-motion: reduce` disables all animations, holds the video poster
- Contact form posts to `/api/contact`, receives expected response, shows success state
- CI green: `astro check` + `vitest run` + `playwright test` + `axe` zero AA violations
- No runtime CDN requests for fonts or images
- `package.json` runtime dependencies ≤ 10

---

## 12. Glossary

- **Island:** an interactive React component embedded in an otherwise static Astro page, hydrated selectively via `client:*` directives
- **Atmosphere:** the per-page layered visual effect stack (video + particles + fog + snow) implemented as a single React island
- **View Transitions:** browser/Astro API for animated page changes without full reloads
- **Hombre / Fork-creative:** the original site's dark "Coming Soon" mood; we keep the mood but rebuild the surface from scratch with our own design system
