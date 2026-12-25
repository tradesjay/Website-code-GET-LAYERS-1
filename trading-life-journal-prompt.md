# Build this site as a single HTML file: Afterclose — Trading & Life Journal

You are an expert creative front-end developer. Produce a single self-contained `index.html` that matches the brief below exactly: layout, sections, visuals, motion and interaction. Pure HTML/CSS/JS in one file, with no build step, framework or bundler. Use ES modules with a CDN importmap for the one library used (Lenis, for smooth scroll). Hardcode every value given here as a fixed constant. Write all spring and text animation in plain JS (a tiny rAF spring helper) and CSS. No React, no @react-spring, no spring-text-engine.

## What it is

A single-screen-then-scroll landing page for **"Afterclose", a journal for traders who want to keep score of their trades and their life** ("Afterclose Trading & Life Journal"). The idea: log the trade, review the decision, then close the screen and check in on yourself.

The look is editorial and calm. A deep-green full-bleed hero with a parallax desk-at-dawn scene and an oversized uppercase headline that reveals word by word from behind a clipping mask. Then a stack of light and dark sections: a principles carousel with giant ghost words, a numbered list of daily rituals, two journal-page cards, a 4-up numbers band, a 3-up grid of sample entries, and a dark footer. It opens with a **dark intro loader** (wordmark and a filling progress bar) that slides up to reveal the hero, after which the hero's text and cards animate in. Smooth scrolling is driven by **Lenis**. Motion is spring-based throughout: scroll-triggered reveals (clip-mask slide-ups, fade and rise), hover micro-interactions (arrows nudge, cards lift and scale, icons rotate), parallax tied to scroll progress, and two carousels.

The whole layout is **rem-based and adaptively scaled**: the root `font-size` is recomputed from the viewport width so the design stays proportional at every size (scales down below 1920px via `vw` media queries, up above 1920px via JS). Treat almost every dimension as `rem`.

**Tone rules for all copy:** process over profit. No promised returns, win rates, or "get rich" language. All trades, figures and entries shown are labelled as samples. Do not invent user counts, ratings or testimonials.

## Page shell & libraries

- **Lenis** via importmap:
  ```html
  <script type="importmap">
  { "imports": { "lenis": "https://cdn.jsdelivr.net/npm/lenis@1.1.18/+esm" } }
  </script>
  ```
  `const lenis = new Lenis({ smoothWheel: true })`, driven by a `requestAnimationFrame` loop. Use `lenis.stop()` / `lenis.start()` to lock scroll for the loader, open menu and open modal (also set `html { position:relative; overflow:hidden; height:100% }` while locked and remove it after). On first load call `window.scrollTo(0,0)`.
- **Font:** Google Font **Onest**, weights 400 and 500, `display=swap`, loaded via `<link>`. `body { font-family:"Onest", system-ui, sans-serif }`.
- **Reset:** border-box everything; zero default margins; images and SVG art `display:block; max-width:100%`; `body { min-height:100vh; background:var(--background); color:var(--foreground) }`; buttons `cursor:pointer`; `:focus-visible { outline:2px solid var(--brand-light); outline-offset:2px }`.
- **Page frame:** white body. Everything sits in `<main>` with padding `0.5rem` (mobile) / `0.75rem` (≥640px), `width:100%; overflow-x:clip`. This inset gives the hero and dark sections their rounded card framing.
- **Adaptive rem grid (bake in exactly):**
  ```css
  html { font-size: 16px }
  @media (max-width: 1920px) { html { font-size: 0.833333vw; } }
  @media (max-width: 1440px) { html { font-size: 1.111111vw; } }
  @media (max-width: 1024px) { html { font-size: 1.5625vw;  } }
  @media (max-width: 640px)  { html { font-size: 4.444444vw; } }
  ```
  On load and resize:
  ```js
  const FONT_BASE = 16, BASE_W = 1920, COEF = 0.6666;
  const reduction = ((BASE_W - innerWidth) / BASE_W) * 100 * COEF;
  const size = FONT_BASE - (FONT_BASE * reduction) / 100;
  if (size > FONT_BASE) html.style.fontSize = size + "px"; else html.style.removeProperty("font-size");
  ```

### Token values
Spacing: `1`=0.25rem, `2`=0.5rem, `3`=0.75rem, `4`=1rem, and so on in 0.25rem steps. Text: `xs`=0.75rem, `sm`=0.875rem, `base`=1rem, `lg`=1.125rem, `xl`=1.25rem, `2xl`=1.5rem, `3xl`=1.875rem, `4xl`=2.25rem, `5xl`=3rem, `6xl`=3.75rem, `7xl`=4.5rem. Breakpoints: `sm` 640, `md` 768, `lg` 1024. `svh` = small viewport height.

### Palette (CSS variables on `:root`)
```css
--background:#ffffff;  --foreground:#0a0a0a;
--brand:#1f7a54;        /* ledger green */
--brand-deep:#0e2b22;   /* night green — hero, numbers, footer, loader */
--brand-light:#6fcf97;  /* mint accent, focus ring */
--accent-amber:#a86a12; /* life-page caption tint */
--loss:#c2553f;         /* red candle, used only inside artwork */
--surface:#f4f3ef;      /* warm paper */
--surface-card:#ffffff;
--ink:#0a0a0a;          --ink-soft:#6b706c;
--ghost:#dbddd6;        --hairline:#e7e8e2;
--on-brand:#ffffff;
--radius-card:1.5rem; --radius-card-lg:2rem; --radius-pill:62.5rem;
```
Alpha tints (e.g. white @ 15%, night green @ 40%) use `rgba` or `color-mix`.

### Motion helpers
- **Spring** (react-spring `{tension, friction}` model), stepped in the rAF loop: `v += (-tension*(x-target) - friction*v) * dt; x += v*dt`.
- **Easings:** `easeOutExpo` (title, stacked lines, ghost words), `easeOutQuart` (body word fade), `easeInOutCubic` (loader).
- **Scroll parallax:** map the element's viewport position (top at viewport bottom → 0, bottom at viewport top → 1) to `from`→`to`, applied each frame.

### Reveal primitives
1. **Clip-mask word/line reveal:** each word or line in an `overflow:hidden` box; inner span goes `translateY(115%); opacity:0` → `translateY(0); opacity:1`, staggered. Clip box gets `padding-bottom:0.14em` (lines) or `0.12em` (ghost words). Re-run when carousel text changes. Stacked-lines defaults: stagger 120ms, baseDelay 0, duration 950ms, easeOutExpo.
2. **In-view reveal:** starts at `from`, springs to `to` the first time it enters the viewport (once), after `delayIn`. IntersectionObserver.
3. **Hover spring:** to `to` on pointer-enter, back on leave. **Disabled at ≤768px.**

## Artwork

No external images. Draw every picture as inline SVG, generated by one `art(name)` function and held in an `ART` map so each can later be swapped for a photo. Flat, soft-gradient, editorial style; no people, no logos. Every SVG uses `preserveAspectRatio="xMidYMid slice"` and has an `aria-label`.

| Name | What it shows | Used by |
|---|---|---|
| `dawn-desk` | Wide desk by a window at sunrise: night-green sky fading to amber, a monitor with a few candlesticks, an open notebook, a mug with steam | Hero background |
| `candles` | Close crop of green and red candlesticks over a faint grid | Collection slide 1; "Trading page" card |
| `levels` | A price line bouncing between two dashed horizontal levels | Collection slide 2; Trust slide 1 |
| `notebook` | Ruled open notebook with a ribbon and a pen | Membership-style card; Trust slide 2 |
| `sunrise` | Sun over layered hills | Collection slide 3; "Life page" card |
| `moon` | Crescent moon over still water | Trust slide 3; journal intro icon |

---

## Layout & sections (in order)

Inside `<main>`: **Hero → Principles → Rituals → Journal → Numbers → Entries → Footer**, plus a **Start modal** and a **fullscreen menu overlay**, both appended at body level.

### 1) Header (inside the hero, transparent over the art)
`<header>` flex row, padding `1.5rem 1.5rem 0` / `2rem 2.5rem 0` (≥640), `text-xs`, white.
- **Left nav** (hidden below 1024, `flex:1`, gap `2rem`): `The Rituals` (`#rituals`), `Inside the Journal` (`#journal`). White 90% → 100% on hover; smooth-scroll.
- **Center brand:** candlestick mark and **Afterclose**, `text-base`, 500, uppercase, `letter-spacing:0.2em`, gap `0.5rem`. Mark `1.25rem`, `viewBox 0 0 24 24`, `stroke:currentColor`, `stroke-width:1.8`, round caps, no fill:
  ```svg
  <path d="M7 3v3M7 16v5M17 3v6M17 19v2"/>
  <rect x="4.5" y="6" width="5" height="10" rx="1"/>
  <rect x="14.5" y="9" width="5" height="10" rx="1"/>
  ```
- **Right** (`flex:1`, justify-end): text button **"Start Journaling"** (hidden below 640, uppercase, underline on hover) opening the **Start modal**; and a **burger** `2.5rem` circle, white 15% with backdrop blur, hover 25%, two 1px × 1rem white bars with 5px gap, opening the **menu**.

### 2) Hero
`<section>` in `--brand-deep`, white text, `position:relative; isolation:isolate; overflow:hidden`, radius `2rem`. Height `calc(100svh - 1rem)` / `calc(100svh - 1.5rem)` (≥640), `min-height:36rem`, flex column.
- **Parallax plate** (`absolute; inset:0; z-index:-10`): inner layer `left:0; right:0; top:-16%; height:132%` holding `dawn-desk`, parallaxed `translateY(0%)` → `translateY(12%)`. Overlay `linear-gradient(to bottom, rgba(14,43,34,.65), rgba(14,43,34,.35), rgba(14,43,34,.75))`.
- **Title:** padding `1rem 1.5rem 0` (side `2.5rem` ≥640). `<h1 id="hero-title">` **"Own The Day"**, `12.5vw`, 500, uppercase, `line-height:0.85`, `letter-spacing:-0.02em`, `white-space:nowrap`. Word-by-word clip reveal: stagger 140ms, 1100ms per word, easeOutExpo, **gated on loader ready**.
- **Bottom row** (`margin-top:auto`, padding `0 1.5rem 2rem` / `0 2.5rem 2.5rem`): column on mobile, row space-between, items-end on ≥640, gap `1.5rem`.
  - **Tagline:** stacked lines **"Log the Trade,"** / **"Live the Life"**, `2.4rem`, 500, uppercase, `line-height:0.95`, white 85%. baseDelay 350, stagger 110, 900ms, easeOutExpo, gated.
  - **Right cluster** (items-end, gap `1rem`):
    - **Collection slider** (hidden below 768, `width:16rem`, gap `0.75rem`). Glass card: radius `1.5rem`, 1px white 15% border, white 10% fill, padding `0.75rem`, night-green 20% shadow, backdrop blur. Left a `3.5rem` square (radius `0.75rem`) artwork; right label (`0.7rem`, 500, uppercase), title (`0.7rem`, uppercase, 80%), underlined link `"{cta} →"` (`0.65rem`). Slides:
      1. `candles` — **"Trade Log"**, **"Every Setup"**, **"See the page"** (`#journal`)
      2. `levels` — **"Playbook"**, **"Your Levels"**, **"Plan the day"** (`#rituals`)
      3. `sunrise` — **"Life Page"**, **"Off Screen"**, **"Check in"** (`#journal`)
      Autoplay 3800ms, wraps, gated. Cross-fade old → new (`{opacity:0,y:16,scale:.96}` → `{opacity:1,y:0,scale:1}`, `{210,24}`). Dots below, light tone. In-view rise `{opacity:0,y:28}`, delayIn 650, `{200,26}`.
    - **Today card** (in-view rise, delayIn 780, `{200,26}`): `<article>`, width 100% max `20rem` / `15rem` (≥640), same glass style, flex row gap `0.75rem`. Left column: big value **"4/4"** (`1.875rem`, 500); four overlapping `1.25rem` circles (1px night-green 40% border) filled `#6fcf97`, `#e8c46a`, `#1f7a54`, `#ffffff`; caption **"Rules kept · sample day"** (`0.65rem`, 80%). Right: `4rem`-wide 3:4 `notebook` art, radius `0.75rem`.

### 3) Principles carousel (replaces a "trusted by" block)
`<section>` white, `position:relative; isolation:isolate; overflow:hidden`, padding `4rem 1.5rem` / `5rem 2.5rem`. Three slides; changing slide re-fires the ghost words and cross-fades the center art.
- **Top badges row** (z-20, column → row space-between ≥640):
  - Round badge `7rem`/`8rem`, `--surface`: **"1%"** (`text-2xl`, 500) over **"Better than yesterday is the whole goal"** (`0.6rem`, `--ink-soft`, max-width `7em`). In-view `{opacity:0,scale:.9}`, `{220,22}`.
  - Badge card (max `28rem`, radius `1.5rem`, `--surface`, padding `1.25rem`/`1.5rem`): chip **"#01"** (radius `0.75rem`, white, `text-xl`) with title **"Process before profit"** (`text-lg`) and body **"You can't control what the market does next. You can control the plan, the size, the exit and how you speak to yourself afterwards."** (`text-xs`, `--ink-soft`). In-view `{opacity:0,y:24}`, delayIn 120, `{200,26}`.
- **Ghost heading** (`<h2 id="principles-title">`, z-0, no pointer events, no select, max `88rem`, margin-top `3rem`): `8.2vw`, 500, uppercase, `line-height:1.02`. Two rows of two words, `justify-between`. Third word (bottom-left) is `--ink`, the rest `--ghost`. Clip reveal 700ms easeOutExpo, re-fired per slide. Scroll parallax on X: TL `-3%→3%`, TR `3%→-3%`, BL `-2%→4%`, BR `4%→-3%`.
  - Slide 1 `["Plan","The","Trade","First"]` · Slide 2 `["Review","Every","Single","Close"]` · Slide 3 `["Rest","Reset","Come","Back"]`
- **Center card** (z-10; absolutely centered ≥640; width `13rem`/`16rem`): `<figure>` rotated a static `6deg`, 3:4, radius `1.5rem`, `--brand` fill, holding artwork and a glass caption (inset `0.75rem` at bottom, night green 40%, blur): name (`text-sm`) and line (`0.65rem`, 80%). In-view `{opacity:0,y:60,scale:.92}`, `{170,26}`. Art cross-fade `{260,26}`.
  - 1 `levels` **"The Plan"**, "Before the bell" · 2 `notebook` **"The Review"**, "After the close" · 3 `moon` **"The Reset"**, "Before you sleep"
- **Controls row** (z-20, margin-top `3rem`/`6rem`, space-between): prev arrow (outline), 3 dots (dark), next arrow (solid). Wrap-around.

### 4) Daily rituals
`<section id="rituals">`, `--surface`, padding `6rem 1.5rem` (side `2.5rem` ≥640).
- Eyebrow **"The daily rituals"**; `<h2>` stacked **"Built for"** / **"every day"** (`text-5xl`, 500, line 0.95, margin-top `1rem`).
- `<ul>` (margin-top `3.5rem`) of four rows, each an `<a>` with 1px hairline top border (last also bottom), white fill on focus, padding `1.75rem 0`, flex gap `1.5rem`: number (`2.5rem` wide, `text-sm`, `--ink-soft`), name (`text-2xl` → `text-3xl` ≥640) with description (`text-sm`, `--ink-soft`), and a `2.75rem` circle with a right arrow. Row in-view `{opacity:0,y:26}`, delayIn `i×90`, `{190,26}`. Row hover moves the arrow `{x:0,opacity:.55}` → `{x:8,opacity:1}`, `{300,20}`.
  1. `01` **Pre-Market Plan**: "Bias, key levels, setups you'll take and the most you're willing to lose." (`#plan`)
  2. `02` **Trade Log**: "Entry, stop, target, size, result in R, and why you took it." (`#log`)
  3. `03` **Post-Close Review**: "Grade the decision, not the outcome. Keep one lesson." (`#review`)
  4. `04` **Life Check-In**: "Sleep, movement, people, mood, and one thing you're grateful for." (`#checkin`)
- Arrow path: `M5 12h14M13 6l6 6-6 6`, stroke 1.8, round.

### 5) Inside the journal
`<section id="journal">`, white, radius `2rem`, `margin-top:-2.5rem` (overlaps the rituals surface), padding `4rem 1.5rem 5rem` (side `2.5rem` ≥640). Grid 1 → 2 columns ≥768, `align-items:end`, gap `2.5rem`.
- **Intro** (max `24rem`): `4rem` rounded `moon` art (in-view `{opacity:0,scale:.85}`, `{240,20}`); `<h2>` stacked **"Two Pages,"** / **"One Honest"** / **"Day"** (`text-5xl`, stagger 120, margin-top `1.5rem`); body **"The left page is for the market. The right page is for you. Read them together and you start to see how one moves the other."** (`text-sm`, `--ink-soft`, max `20rem`) revealed word by word, `{opacity:0,y:18}`, stagger 28ms, delayIn 250, 700ms easeOutQuart.
- **Page cards** (flex, items-end, gap `1.25rem`): two `<figure>`, `flex:1`, 3:4, radius `1.5rem`. In-view `{opacity:0,y:48}`, delayIn `i×140`, `{180,26}`; second has `margin-bottom:2rem`; image hover scale `1 → 1.03`, `{300,22}`. Glass caption at the bottom, white text:
  - `candles` (tint night green 55%): **"Trading Page"**, "Plan, fills, screenshot notes and a grade from A to F."
  - `sunrise` (tint amber 55%): **"Life Page"**, "Energy, mood, habits and what mattered off the screen."

### 6) By the numbers
`<section>`, `--brand-deep`, white, radius `2rem`, margin-top `0.75rem`, padding `5rem 1.5rem` (side `2.5rem`).
- Eyebrow (light) **"By design"**; `<h2>` stacked **"A journal that"** / **"keeps you honest"**.
- `<dl>` 2 → 4 columns ≥1024, gap `3rem 2rem`, margin-top `4rem`. Cells: 1px white 20% top border, padding-top `1.25rem`, value `text-6xl` → `text-7xl`, label `text-sm` white 65%. In-view `{opacity:0,y:30}`, delayIn `i×110`, `{180,24}`.
  - **5** Questions per trade · **10** Minutes to close out a day · **2** Pages for every date · **52** Weekly reviews a year

### 7) Sample entries
`<section id="entries">`, white, padding `5rem 1.5rem` / `6rem 2.5rem`.
- Eyebrow **"Sample entries"**; `<h2>` stacked **"What a page"** / **"looks like"**.
- `<ul>` 1 → 3 columns ≥768, gap `1.25rem`, margin-top `3.5rem`. Cards: flex column space-between, radius `1.5rem`, `--surface`, padding `1.75rem`. Opening quote glyph (`text-4xl`, `--brand`), `<blockquote>` (`text-lg`), `<figcaption>` with hairline top border: title (500) and tag (`text-sm`, `--ink-soft`). In-view `{opacity:0,y:40}`, delayIn `i×120`, `{180,26}`; hover lift `y:-8`, `{300,22}`.
  1. "Waited for the retest, took the planned size, got stopped. A good trade that lost." — **Tuesday, −1R**, *Sample · Trade log*
  2. "Chased the open after a bad night's sleep. The setup wasn't on my plan. No more trading before I've had breakfast." — **Thursday, +0.4R, grade D**, *Sample · Review*
  3. "Shut the laptop at four. Long walk, called home, asleep by ten. Best thing I did all week." — **Friday, no trades**, *Sample · Life page*

### 8) Footer
`<footer id="contact">`, `--brand-deep`, white, radius `2rem`, margin-top `0.75rem`, padding `3.5rem 1.5rem` / `4rem 2.5rem`.
- **CTA band** (1px white 15% bottom border, padding-bottom `3.5rem`, column → row): light eyebrow **"Get started"** and stacked **"Ready to"** / **"review?"** (`text-6xl`, line 0.92); light pill **"Start Journaling"** (in-view `{opacity:0,y:20}`, delayIn 150, `{200,24}`) opening the modal.
- **Columns** (`padding:3.5rem 0`, ≥768 `1.4fr 1fr 1fr 1fr`, gap `2.5rem`):
  - Brand (max `20rem`): mark and **Afterclose**; **"A trading and life journal for people who want to get better at both."**; `<address>` with **hello@afterclose.example** (`mailto:`).
  - **Journal:** Pre-Market Plan (`#plan`), Trade Log (`#log`), Review (`#review`), Life Check-In (`#checkin`)
  - **Explore:** Rituals (`#rituals`), Inside (`#journal`), Sample Entries (`#entries`), Weekly Review (`#weekly`)
  - **Company:** About (`#about`), Contact (`#contact`), Help (`#help`)
  - Column headings: `text-xs`, uppercase, tracking 0.2em, white 50%. Links `text-sm`, white 80%, spaced `0.75rem`.
- **Bottom bar** (top border, padding-top `2rem`, `text-sm`, white 60%): **"© 2026 Afterclose. All rights reserved."**; social (Instagram, X, YouTube as `#` anchors); legal (Privacy, Terms). Below it, `text-xs`: **"Afterclose is a journaling tool. It is not financial advice. Trading involves risk, including loss of capital."**

## Shared components
- **Eyebrow:** inline-flex, gap `0.5rem`, `text-xs`, 500, uppercase, `letter-spacing:0.22em`, `0.375rem` leading dot. Dark: `--ink-soft` text, `--brand` dot. Light: white 70%, `--brand-light` dot.
- **Pill button:** radius pill, padding `0.875rem 1.75rem`, `text-sm`, 500, uppercase, trailing arrow (`1rem`) springing `x:0→5` on hover `{320,20}`. `light`: white bg, night-green text, hover mint bg with night-green text. `solid`: ink bg, hover night green. `outline`: current border, hover ink bg and white text.
- **Arrow button:** circle `3rem`/`3.5rem`. `outline`: hairline border, hover ink border. `solid`: ink, hover night green. Arrow `1.25rem`, scales to 1.15 on hover `{320,18}`; prev is `scaleX(-1)`.
- **Carousel dots:** gap `0.5rem`, button padding `0.375rem`, pill `0.375rem` tall. Active `1.25rem` wide (ink / white); idle `0.375rem` (`--ghost` / white 40%). `aria-current` on active.

## Start modal
Opened by the header button, menu button and footer pill. `position:fixed; inset:0; z-index:90`; items-end on mobile, centered ≥640; padding `0.75rem`/`1.5rem`; no pointer events and `inert` when closed.
- **Backdrop:** night green 40% with blur, opacity `{240,30}`, click closes.
- **Panel** (`role="dialog" aria-modal="true"`): from `{opacity:0,y:28,scale:.96}`, `{240,26}`; `max-height:92svh; overflow-y:auto`; radius `2rem`; white; padding `1.5rem`/`2rem`; max-width `32rem`; large shadow.
  - Eyebrow **"Start your journal"**; stacked `<h2>` **"Write your"** / **"first entry"** (`text-4xl` → `text-5xl`, stagger 90, 800ms). Close button `2.5rem` circle, `--surface`; X (`M6 6l12 12M18 6L6 18`) rotates 90° on hover `{300,18}`.
  - Form (`noValidate`, gap `1rem`): **"First name"** (placeholder "Alex"), **"Email"** ("you@email.com"), **"What do you want to get better at?"** (textarea, 3 rows, "Sticking to my stop, and being asleep before midnight…"). Labels `text-xs`, uppercase, tracking 0.18em, `--ink-soft`. Inputs full width, radius `0.75rem`, 1px hairline, padding `0.75rem 1rem`, mint focus ring. Submit **"Save my spot"** (ink pill; **"Saving…"** and disabled while submitting).
  - **Submit is a stub. Never send data anywhere.** `preventDefault`, show "Saving…", then the success panel (radius `1.5rem`, `--surface`): green circle with white check (`M5 13l4 4L19 7`), **"You're on the page"**, **"Thanks, {firstName or 'there'}. This is a demo, so nothing was sent or stored."**, and a **"Done"** pill.
- Esc closes; focus is trapped while open and returns to the trigger on close; opening stops Lenis and focuses the first field after ~120ms; closing restarts Lenis and resets the form after ~350ms.

## Fullscreen menu
`position:fixed; inset:0; z-index:70`; no pointer events and `inert` when closed.
- Night-green backdrop fading `{260,30}`; panel from `{opacity:0,y:-24}`, `{220,28}`, padded so the close button lands where the burger was.
- Top row: brand and close button (white 15%, rotating X). Center links (`text-5xl` → `text-7xl`, hover mint): **Rituals** (`#rituals`), **Journal** (`#journal`), **Entries** (`#entries`), **Contact** (`#contact`), each rising `{opacity:0,y:28}`, delayIn `120 + i×70`, `{200,26}`; click smooth-scrolls and closes. Bottom row: light pill **"Start Journaling"** (closes menu, opens modal) and social links.
- Esc closes; opening stops Lenis, closing restarts it.

## Loader
Full-screen night-green curtain (`fixed; inset:0; z-index:200`), centered column, gap `2rem`: mark (`1.75rem`) and **Afterclose** (`text-2xl`, uppercase, tracking 0.2em) springing in from `{opacity:0,y:16}` `{200,22}`; under it a `10rem × 1px` track (white 20%) with a white fill scaling X `0→1` from the left, delay 120ms, duration 1280ms, easeInOutCubic.

`MIN_VISIBLE_MS = 1400`, `MAX_VISIBLE_MS = 2600`, `EXIT_MS = 850`. Stop Lenis on mount. When `window` load fires, count down 1400ms; force the finish at 2600ms if it never fires. Then set `ready = true` (releases hero title, tagline, slider, Today card), start Lenis, slide the curtain `translateY(0%) → -105%` over 850ms easeInOutCubic, and remove it.

With `prefers-reduced-motion: reduce`: minimum ~200ms, instant exit, no parallax, no carousel autoplay, reveals shown in their final state.
