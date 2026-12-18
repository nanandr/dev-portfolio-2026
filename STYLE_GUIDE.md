You are an expert design systems engineer and frontend architect. 
Generate a comprehensive, production-ready **Project Style Guide & Design System Prompt** for this portfolio project (`dev-portfolio-2026`).

### Strict Design Rules & Constraints to Enforce:
1. **No Border Radius**: Every UI element, card, button, badge, input, and container must have absolute sharp corners (`rounded-none`). No rounded corners (`rounded`, `rounded-lg`, etc.) are permitted anywhere.
2. **Tailwind CSS & Theme Colors**: Use Tailwind CSS v4 design tokens (`bg-background`, `text-ink`, `text-muted`, `bg-bone`, `bg-gray`, `bg-accent`, etc.) defined in `@theme` inside `app/globals.css`.
3. **Typography & Aesthetic**: Brutalist yet refined, brutalist minimalism, technical, high-contrast, editorial layout with Monospace accents (`font-[IBM_Plex_Mono]`). Uppercase tracking (`tracking-[0.16em]`, `tracking-wider`) for labels, navigation, and tags.
4. **Card Themes & Utilities**: Support dynamic card themes (`t-paper`, `t-bone`, `t-gray`, `t-ink`) with CSS variable injection (`--card-bg`, `--card-ink`, `--card-line`, `--card-mut`).

---

# DESIGN SYSTEM & STYLE GUIDE

## 1. DESIGN PHILOSOPHY
This design system embraces **Brutalist Minimalism meets High-End Editorial** aesthetics. It rejects decorative softness (like soft drop shadows or rounded pill buttons) in favor of uncompromising structural grids, strict 90-degree geometry (`rounded-none`), visible hairlines (`border-line`), and high-contrast typography.

---

## 2. COLOR SYSTEM (TAILWIND v4 TOKENS)
All color references must use the semantic Tailwind theme tokens configured in `app/globals.css`:

| Token Name | Hex Code / Value | Usage & Context |
| :--- | :--- | :--- |
| `background` | `#FFFFFF` | Primary viewport background (`bg-background`) |
| `ink` | `#111111` | Primary text and dark elements (`text-ink`, `bg-ink`) |
| `body` | `#333333` | Secondary body copy (`text-body`) |
| `muted` | `#666666` | Labels, captions, metadata (`text-muted`) |
| `line` | `rgba(17, 17, 17, 0.12)` | Structural borders and dividers (`border-line`, `border-[var(--card-line)]`) |
| `bone` | `#F5F5F3` | Off-white card background / section alternative (`bg-bone`, `t-bone`) |
| `gray` | `#EBEBE8` | Neutral structural card background (`bg-gray`, `t-gray`) |
| `accent` | `#E8401C` | High-visibility interactive highlights, selection background, and accent lines |

---

## 3. CORE RULE: ZERO BORDER RADIUS
- **Strict Prohibition**: Never use `rounded-*` utility classes (e.g., `rounded`, `rounded-lg`, `rounded-full`, `rounded-md`).
- **Required Behavior**: All containers, buttons, cards, images, badges, and inputs must have sharp 90-degree corners (`rounded-none` or default unrounded CSS boxes).

---

## 4. TYPOGRAPHY & TEXT STYLING
- **Font Families**: 
  - Sans-serif for body copy and headings.
  - Monospace (`font-[IBM_Plex_Mono]`) for technical labels, numbers, and subtitles.
- **Transform & Tracking**:
  - Section labels, navigation links, tags, and years must be uppercase: `uppercase`.
  - Letter spacing must be expanded for technical labels: `tracking-[0.16em]` or `tracking-[0.18em]`.
  - Headings should use tight leading: `leading-none` or `tracking-tight`.

---

## 5. COMPONENT SPECS & PATTERNS

### A. Navigation Bar (`Navbar.tsx`)
- **Layout**: Fixed positioning (`fixed top-0 left-0 right-0 z-50`), height `h-14` (sm: `h-16`), horizontal padding `px-6 lg:px-14`.
- **States**: 
  - Unscrolled: Transparent background and border.
  - Scrolled (`scrolled` state): `bg-background/90 backdrop-blur-md border-line`.
- **Interactive Elements**: Navigation links use uppercase text with `text-[11px] tracking-[0.16em]`, hover state `hover:bg-ink hover:text-white` with active press micro-interaction (`active:scale-95`).

### B. Cards & Stacked Sections (`Projects.tsx`)
- **Theme Variants (`.t-*` utilities)**:
  - `.t-paper`: `--card-bg: #FFFFFF; --card-ink: #111111;`
  - `.t-bone`: `--card-bg: #F5F5F3; --card-ink: #111111;`
  - `.t-gray`: `--card-bg: #EBEBE8; --card-ink: #111111;`
  - `.t-ink`: `--card-bg: #111111; --card-ink: #F9F9F8;`
- **Geometry**: Sharp corners (`rounded-none`), top border (`border-t border-[var(--card-ink)]`), header bar (`h-14` with bottom border).
- **Sticky Stack behavior**: Uses CSS sticky positioning with staggered `top` offsets (`calc(4rem + index * 3.5rem)`).

### C. Buttons, Badges & Tags
- **Buttons / Actions**: Sharp rectangles with high-contrast hover inversions (`hover:bg-ink hover:text-white active:scale-95 transition-colors`).
- **Tags & Badges**: Bordered rectangles (`border border-[var(--card-line)] py-1 px-3 text-[10px] tracking-[0.12em] uppercase text-[var(--card-mut)]`).

---

## 6. ANIMATION & INTERACTION GUIDELINES
- **GSAP & ScrollTrigger**:
  - Use `[data-reveal]` with `visibility: hidden;` initially to prevent layout flashes.
  - Fade-up reveals: `{ y: 40, autoAlpha: 0 }` transitioning to `{ y: 0, autoAlpha: 1, duration: 0.8, ease: "power3.out" }`.
  - Parallax image effects inside project cards with scrubbed `yPercent` ranges.
- **Transitions**: Smooth state changes (`transition-all duration-300 ease-in-out`).

---

## 7. QUICK PROMPT TEMPLATE FOR AI AGENTS
When building new components or pages for this project, prepend or reference this instruction:
> *"Build this component adhering strictly to the project's design system: use Tailwind v4 theme tokens (`bg-background`, `text-ink`, `text-muted`, `border-line`, `bg-bone`, etc.), apply uppercase tracking (`tracking-[0.16em]`) for metadata/labels, and **zero border radius** (`rounded-none` or sharp 90-degree corners on all elements). Maintain editorial brutalism with clean borders and high-contrast typography."*
