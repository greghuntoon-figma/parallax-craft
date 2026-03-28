---
name: parallax-craft
description: >
  Build scroll-driven parallax and scroll-choreography effects for web interfaces.
  Trigger when the user asks for: parallax, layered scrolling, depth effects,
  elements moving at different rates relative to scroll position, scroll-triggered
  assembly or disassembly (parts flying in/together as user scrolls), multi-phase
  scroll sequences where elements enter/pin/transform in coordination,
  scroll-linked transform choreography, horizontal scroll transforms mapped from
  vertical scroll, or cinematic scroll storytelling — even if they don't use the
  word "parallax." Do NOT trigger for simple sticky headers/navbars, basic
  reveal-on-scroll fade-ins, or standard scroll-snap layouts with no differential
  motion between elements.
---

# Parallax Craft

Build compliant, performant, portable scroll-driven motion effects — from simple
speed differentials to full assembly/disassembly choreography.

**When implementing:** read `references/parallax-scroll-patterns.md` for
production-ready code templates. Use those as your base — don't hand-roll what's
already there.

## Complexity Tiers

Classify every request into a tier before writing code. This determines your
technical approach, dependency stance, and how much choreography to propose.

### Tier 1 — Speed Differentials
Background/foreground layers moving at different scroll rates. Text sliding
against containers. Simple reveal offsets.

**Approach:** CSS-first. Use `transform: translate3d()` driven by CSS
`scroll-timeline` where browser support allows, otherwise a lightweight JS
scroll listener with `requestAnimationFrame`. No dependencies needed.

### Tier 2 — Progression Sequences
Multi-section journeys where elements enter, pin, transform, and exit in
coordinated phases as the user scrolls up and down. Includes sticky/pinned
sections and scroll-snap segments.

**Approach:** Hybrid CSS + JS. `IntersectionObserver` for triggering phases,
`requestAnimationFrame` for interpolating transforms. Consider GSAP/ScrollTrigger
if the sequence has >3 coordinated phases or needs scrub (scroll-linked timeline)
behavior — it dramatically reduces hand-rolled math.

### Tier 3 — Assembly / Disassembly
Elements converge from off-canvas positions to assemble a composite object (or
the reverse) as the user scrolls. Fully reversible — scrolling back up
disassembles.

**Approach:** JS-driven scroll controller with pinned viewport. GSAP/ScrollTrigger
recommended at this tier — the timeline scrubbing and pin mechanics are hard to
replicate reliably by hand. If zero-dependency is required, build a custom scroll
controller using a pinned container + progress ratio mapped to element transforms.

## Output Format

### Choosing the format
- **React artifact** — default when building for demonstration, prototyping, or
  when the user is working inside Claude's artifact environment.
- **Standalone HTML/CSS/JS** — when the user wants a droppable file, mentions
  vanilla JS, or needs something outside a React context.
- **Framework-agnostic snippets** — when the user explicitly asks for portable
  code or is integrating into an existing codebase. Provide the scroll controller
  logic and CSS separately so it can be adapted.

When unclear, default to React artifact.

### Code structure
For Tier 1, a single file is fine. For Tiers 2–3, organize the code with clear
separation even within a single artifact:

```
// — Scroll Controller (progress calculation, observer setup)
// — Animation Definitions (per-element transform maps)
// — Component / DOM Structure
// — Styles
```

Comment each section boundary. This makes extraction into a real codebase
straightforward.

## Dependency Decision Framework

Ask: "Can I deliver this effect reliably with <50 lines of scroll logic?"

- **Yes** → go zero-dependency. CSS `scroll-timeline` + fallback JS listener.
- **No, but it's close** → still go zero-dependency, but flag in comments where
  a library would simplify maintenance.
- **No, it's complex** → use GSAP. Explain the choice briefly to the user.
  - **Standalone HTML:** load from CDN — `<script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>` and the ScrollTrigger plugin from the same CDN path.
  - **React artifact:** GSAP is not bundled in Claude's artifact environment. Add the CDN script tag via a `useEffect` that injects a `<script>` element, or instruct the user they'll need `npm install gsap` for their own project.
  - Always check the artifact environment's available libraries list before importing. Only use what's confirmed available.

When adding any dependency, always check the available libraries list for the
artifact environment. Only import what's actually available.

## Choreography Design

When the user describes a specific choreography, implement it faithfully.

When the user describes the *goal* but not the motion (e.g., "I want a logo
that assembles on scroll"), **propose a choreography** before coding:

1. Break the composite into logical pieces (4–8 elements is a good default).
2. Assign each piece an entry vector (direction + distance) and timing offset.
3. Describe the sequence in plain language:
   > "The four quadrants of the logo enter from their respective corners,
   > traveling ~300px, converging between 20%–80% scroll progress. A subtle
   > rotation (15°→0°) and scale (0.8→1) accompany each piece."
4. Get confirmation or adjustments before building.

Design principles for proposed choreographies:
- **Symmetry and intention** — motion should feel deliberate, not random.
- **Staggered convergence** — don't land everything at the same moment. Offset
  arrival by 5–15% scroll progress for visual rhythm.
- **Secondary motion** — pair translation with subtle rotation or scale for
  dimensionality.
- **Reversibility** — every frame must work in both scroll directions. Design
  the "disassembly" to feel as intentional as the assembly.

## Adjacent Behaviors

These are in-scope and can be combined with parallax motion:

### Scroll-Snap Sections
Use `scroll-snap-type: y mandatory` (or `proximity` for softer feel) on the
scroll container with `scroll-snap-align: start` on sections. Combine with
parallax by running transforms within each snapped viewport.

### Sticky / Pinned Sections
`position: sticky` for CSS-only pins. For scroll-progress-linked pins (where
content transforms while pinned), use a wrapper pattern:

```
[tall wrapper — defines scroll runway]
  [sticky child — stays in viewport]
    [animated content — transforms based on wrapper scroll progress]
```

Wrapper height = viewport height × (1 + desired scroll duration as multiplier).

### Horizontal Scroll Transforms
Translate vertical scroll into horizontal element movement. Map scroll progress
of a pinned container to `translateX` of an inner track. Ensure the pinned
section's runway height matches the total horizontal content width for 1:1
scroll-to-horizontal-distance feel.

## Performance Rules

All transforms must be GPU-compositable. This means **only animate `transform`
and `opacity`**. Never animate `top`, `left`, `width`, `height`, `margin`, or
`padding` on scroll — these trigger layout recalculation.

Specific requirements:
- Use `transform: translate3d()` (not `translate()`) to force GPU layer.
- Use `will-change: transform` on animated elements, but apply it sparingly
  (not to dozens of elements simultaneously).
- Debounce scroll listeners is an anti-pattern for parallax — use `rAF`-gated
  updates instead:
  ```js
  let ticking = false;
  window.addEventListener('scroll', () => {
    if (!ticking) {
      requestAnimationFrame(() => { updateParallax(); ticking = false; });
      ticking = true;
    }
  });
  ```
- For >10 independently animated elements, batch DOM reads before writes.

### When to warn
If a user's request would require animating layout properties, or would put
>15 elements on separate GPU layers, or uses scroll listeners without rAF
gating, **warn explicitly**:

> "This approach would animate `top` on 12 elements per scroll frame, causing
> layout thrashing. I'd recommend converting to `transform: translateY()` for
> the same visual result with GPU acceleration. Here's how..."

Then provide the performant alternative.

## Accessibility

These aren't optional polish — build them into every output:

- **`prefers-reduced-motion`**: Wrap all scroll-driven motion in a media query
  check. When reduced motion is preferred, collapse parallax to static layout
  with no transform animations. Content must still be fully readable and
  navigable.
  ```css
  @media (prefers-reduced-motion: reduce) {
    .parallax-element { transform: none !important; transition: none !important; }
  }
  ```
  In JS, check `window.matchMedia('(prefers-reduced-motion: reduce)').matches`
  before registering scroll listeners.

- **Semantic structure**: Parallax layers are visual — don't let them break
  document flow or heading hierarchy. Use `aria-hidden="true"` on purely
  decorative parallax layers.

- **Keyboard/screen reader**: All content must be reachable without scrolling
  via mouse. Scroll-snap sections should be navigable with keyboard. Focus
  order must follow visual order after parallax transforms.

- **Content visibility**: Never let parallax motion permanently hide or obscure
  content. All text must reach a fully readable state at some scroll position.

## Implementation Checklist

Before delivering any parallax artifact, verify:

- [ ] Tier classified and approach matched
- [ ] `prefers-reduced-motion` handled (CSS + JS)
- [ ] Only `transform` and `opacity` animated on scroll
- [ ] `translate3d()` used for GPU compositing
- [ ] Scroll listener is rAF-gated (if JS-driven)
- [ ] Scroll direction is reversible (up and down both work)
- [ ] Decorative layers have `aria-hidden="true"`
- [ ] Content is readable at every scroll position
- [ ] Section boundaries commented for portability
- [ ] Dependency choice explained if non-zero

## Examples

### Tier 1 — Simple speed differential (React)

**User says:** "Make a hero section where the background image scrolls slower
than the text overlay."

**Approach:** CSS transforms driven by a scroll listener. Single `useEffect`
with rAF-gated scroll handler. Background gets `translateY(scrollY * 0.3)`,
foreground text gets `translateY(scrollY * 0.7)`.

**Starting point:** `references/parallax-scroll-patterns.md` → **Tier 1: Speed Differential → React** (`ParallaxHero` component). Adjust `bgSpeed`/`fgSpeed` props to taste.

---

### Tier 2 — Sticky progression (Standalone HTML)

**User says:** "I want three data points that pin to the screen one at a time
as I scroll, each with a chart that draws in."

**Approach:** Three sticky sections with scroll-progress-linked SVG path
animation. Each section wrapper is 200vh tall (100vh visible + 100vh runway).
`stroke-dashoffset` interpolated from scroll progress via `getStickyProgress()` +
rAF.

**Starting point:** `references/parallax-scroll-patterns.md` → **Tier 2: Sticky Section with Scroll-Linked Animation → Vanilla JS**. The `getStickyProgress()` function is reusable across all three sections.

---

### Tier 3 — Assembly (React)

**User says:** "Build a scroll experience where a smartphone assembles from
its parts — screen, frame, camera module, buttons — as you scroll down."

**Propose choreography first:**
> "Four parts enter from cardinal directions (screen from top, frame from
> bottom, camera from left, buttons from right). Each travels ~400px.
> Assembly window is 30%–85% scroll progress with 10% stagger between parts.
> Parts pick up subtle rotation (±20°→0°) and scale (0.85→1). A pinned
> viewport holds the assembly zone."

Then build on confirmation.

**Starting point:** `references/parallax-scroll-patterns.md` → **Tier 3: Assembly Scroll Controller → React Assembly Component** (`AssemblyScene`). Define the `parts` array from the confirmed choreography using the Part Definition Schema.
