# Scroll Patterns Reference

Implementation templates for parallax-craft. Load the relevant section based on
the classified tier. Each pattern is production-ready — adapt values, don't
reinvent the controller.

---

## Core: rAF-Gated Scroll Controller

Used by all tiers. Never attach raw scroll listeners without this gate.

```js
// Vanilla JS — reuse across all tiers
function createScrollController(updateFn) {
  let ticking = false;
  const handler = () => {
    if (!ticking) {
      requestAnimationFrame(() => {
        updateFn();
        ticking = false;
      });
      ticking = true;
    }
  };
  window.addEventListener('scroll', handler, { passive: true });
  return () => window.removeEventListener('scroll', handler);
}

// React hook equivalent
function useScrollController(updateFn, deps = []) {
  useEffect(() => {
    let ticking = false;
    const handler = () => {
      if (!ticking) {
        requestAnimationFrame(() => {
          updateFn();
          ticking = false;
        });
        ticking = true;
      }
    };
    window.addEventListener('scroll', handler, { passive: true });
    return () => window.removeEventListener('scroll', handler);
  }, deps);
}
```

---

## Core: Reduced Motion Guard

Wrap all scroll-driven motion setup in this check.

```js
const prefersReducedMotion =
  window.matchMedia('(prefers-reduced-motion: reduce)').matches;

// Gate setup
if (!prefersReducedMotion) {
  createScrollController(updateParallax);
}
```

```css
@media (prefers-reduced-motion: reduce) {
  .parallax-element {
    transform: none !important;
    transition: none !important;
  }
}
```

```jsx
// React: hook for reduced motion
function usePrefersReducedMotion() {
  const [reduced, setReduced] = useState(
    () => window.matchMedia('(prefers-reduced-motion: reduce)').matches
  );
  useEffect(() => {
    const mq = window.matchMedia('(prefers-reduced-motion: reduce)');
    const handler = (e) => setReduced(e.matches);
    mq.addEventListener('change', handler);
    return () => mq.removeEventListener('change', handler);
  }, []);
  return reduced;
}
```

---

## Tier 1: Speed Differential

Two layers scrolling at different rates relative to viewport scroll.

### Vanilla JS

```html
<div class="parallax-hero" style="position:relative;height:100vh;overflow:hidden;">
  <div class="parallax-bg" aria-hidden="true"
       style="position:absolute;inset:-20%;will-change:transform;">
    <!-- Background content -->
  </div>
  <div class="parallax-fg" style="position:relative;z-index:2;will-change:transform;">
    <!-- Foreground content -->
  </div>
</div>
```

```js
// Speed multipliers: lower = slower scroll. 0 = fixed, 1 = normal scroll speed.
const BG_SPEED = 0.3;
const FG_SPEED = 0.7;

function updateParallax() {
  const scrollY = window.scrollY;
  const hero = document.querySelector('.parallax-hero');
  const heroBottom = hero.offsetTop + hero.offsetHeight;

  // Only compute when hero is in view
  if (scrollY < heroBottom) {
    const bg = hero.querySelector('.parallax-bg');
    const fg = hero.querySelector('.parallax-fg');
    bg.style.transform = `translate3d(0, ${scrollY * BG_SPEED}px, 0)`;
    fg.style.transform = `translate3d(0, ${scrollY * FG_SPEED}px, 0)`;
  }
}

createScrollController(updateParallax);
```

### React

```jsx
function ParallaxHero({ bgSpeed = 0.3, fgSpeed = 0.7, children, background }) {
  const [offset, setOffset] = useState(0);
  const heroRef = useRef(null);
  const reducedMotion = usePrefersReducedMotion();

  useScrollController(() => {
    if (!heroRef.current) return;
    const rect = heroRef.current.getBoundingClientRect();
    if (rect.bottom > 0) setOffset(window.scrollY);
  }, []);

  const bgY = reducedMotion ? 0 : offset * bgSpeed;
  const fgY = reducedMotion ? 0 : offset * fgSpeed;

  return (
    <div ref={heroRef} style={{ position: 'relative', height: '100vh', overflow: 'hidden' }}>
      <div aria-hidden="true" style={{
        position: 'absolute', inset: '-20%',
        transform: `translate3d(0, ${bgY}px, 0)`, willChange: 'transform'
      }}>
        {background}
      </div>
      <div style={{
        position: 'relative', zIndex: 2,
        transform: `translate3d(0, ${fgY}px, 0)`, willChange: 'transform'
      }}>
        {children}
      </div>
    </div>
  );
}
```

---

## Tier 2: Sticky Section with Scroll-Linked Animation

A section that pins to the viewport while internal content animates based on
scroll progress through the wrapper.

### Wrapper Pattern

```
[tall wrapper — defines scroll runway]
  [sticky child — stays in viewport while wrapper scrolls]
    [animated content — transforms mapped to progress 0→1]
```

**Runway height** = `100vh + (100vh × scroll_duration_multiplier)`.
A multiplier of 2 gives 2 viewport-heights of scroll travel while pinned.

### Vanilla JS

```html
<div class="sticky-wrapper" style="height:300vh;">
  <div class="sticky-child" style="position:sticky;top:0;height:100vh;
       display:flex;align-items:center;justify-content:center;">
    <div class="animated-content">
      <!-- Content that transforms on scroll -->
    </div>
  </div>
</div>
```

```js
function getStickyProgress(wrapperEl) {
  const rect = wrapperEl.getBoundingClientRect();
  const wrapperHeight = wrapperEl.offsetHeight;
  const viewportH = window.innerHeight;
  const scrolled = -rect.top;
  const maxScroll = wrapperHeight - viewportH;
  return Math.max(0, Math.min(1, scrolled / maxScroll));
}

function updateStickySection() {
  const wrapper = document.querySelector('.sticky-wrapper');
  const content = wrapper.querySelector('.animated-content');
  const progress = getStickyProgress(wrapper);

  // Map progress to transforms — customize per use case
  content.style.transform = `translate3d(0, 0, 0) scale(${0.8 + 0.2 * progress})`;
  content.style.opacity = progress;
}

createScrollController(updateStickySection);
```

### React

```jsx
function StickyProgressSection({ scrollMultiplier = 2, children, renderContent }) {
  const wrapperRef = useRef(null);
  const [progress, setProgress] = useState(0);
  const reducedMotion = usePrefersReducedMotion();

  useScrollController(() => {
    if (!wrapperRef.current) return;
    const rect = wrapperRef.current.getBoundingClientRect();
    const maxScroll = wrapperRef.current.offsetHeight - window.innerHeight;
    setProgress(Math.max(0, Math.min(1, -rect.top / maxScroll)));
  }, []);

  const runwayHeight = `${100 + 100 * scrollMultiplier}vh`;

  return (
    <div ref={wrapperRef} style={{ height: runwayHeight }}>
      <div style={{ position: 'sticky', top: 0, height: '100vh',
                    display: 'flex', alignItems: 'center', justifyContent: 'center' }}>
        {renderContent(reducedMotion ? 1 : progress)}
      </div>
    </div>
  );
}
```

---

## Tier 2: Scroll-Snap Sections with IntersectionObserver

Sections that snap into place, triggering animations per section.

```html
<div class="snap-container"
     style="scroll-snap-type:y mandatory;overflow-y:auto;height:100vh;">
  <section class="snap-section"
           style="scroll-snap-align:start;height:100vh;">
    <!-- Section content -->
  </section>
  <!-- Repeat -->
</div>
```

```js
function observeSnapSections(container, onEnter, onExit) {
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        onEnter(entry.target);
      } else {
        onExit(entry.target);
      }
    });
  }, { root: container, threshold: 0.6 });

  container.querySelectorAll('.snap-section').forEach(s => observer.observe(s));
  return observer;
}
```

---

## Tier 2: Horizontal Scroll Transform

Vertical scroll mapped to horizontal element movement within a pinned section.

```html
<div class="hscroll-wrapper" style="height:400vh;">
  <div class="hscroll-pinned" style="position:sticky;top:0;height:100vh;overflow:hidden;">
    <div class="hscroll-track" style="display:flex;height:100%;will-change:transform;">
      <div class="hscroll-panel" style="min-width:100vw;height:100%;">Panel 1</div>
      <div class="hscroll-panel" style="min-width:100vw;height:100%;">Panel 2</div>
      <div class="hscroll-panel" style="min-width:100vw;height:100%;">Panel 3</div>
      <div class="hscroll-panel" style="min-width:100vw;height:100%;">Panel 4</div>
    </div>
  </div>
</div>
```

```js
// Wrapper height should equal: 100vh + total horizontal width of all panels
// For 4 panels at 100vw each: 400vh gives 1:1 scroll-to-horizontal mapping

function updateHorizontalScroll() {
  const wrapper = document.querySelector('.hscroll-wrapper');
  const track = wrapper.querySelector('.hscroll-track');
  const progress = getStickyProgress(wrapper); // reuse from sticky pattern

  const totalPanelWidth = track.scrollWidth - window.innerWidth;
  const tx = -progress * totalPanelWidth;
  track.style.transform = `translate3d(${tx}px, 0, 0)`;
}

createScrollController(updateHorizontalScroll);
```

---

## Tier 3: Assembly Scroll Controller

Elements converge from off-canvas positions to assemble a composite. Fully
reversible. Uses pinned viewport with progress-mapped transforms.

### Part Definition Schema

```js
// Each part: element reference, entry vector, timing window, secondary motion
const parts = [
  {
    el: document.getElementById('part-body'),
    dx: 0,           // horizontal entry distance (px, 0 = enters vertically)
    dy: 400,          // vertical entry distance (positive = from below)
    rot: 10,          // starting rotation (degrees, eases to 0)
    startPct: 0.10,   // scroll progress when this part begins moving
    endPct: 0.55,     // scroll progress when it reaches final position
  },
  {
    el: document.getElementById('part-lens'),
    dx: -400,         // enters from left
    dy: 0,
    rot: -25,
    startPct: 0.15,
    endPct: 0.65,
  },
  // ... additional parts
];
```

### Stagger Guidelines
- Space `startPct` values 8–15% apart for visual rhythm
- Earlier parts should have wider windows (endPct - startPct) for smoother motion
- Last part should end at 0.80–0.90 to leave breathing room

### Easing

```js
function easeOutCubic(t) { return 1 - Math.pow(1 - t, 3); }
function easeInOutCubic(t) {
  return t < 0.5 ? 4 * t * t * t : 1 - Math.pow(-2 * t + 2, 3) / 2;
}
// easeOutCubic is the default — smooth deceleration into final position.
// easeInOutCubic for more dramatic arrivals.
```

### Assembly Update Loop

```js
function updateAssembly() {
  const wrapper = document.querySelector('.assembly-runway');
  const rect = wrapper.getBoundingClientRect();
  const maxScroll = wrapper.offsetHeight - window.innerHeight;
  const progress = Math.max(0, Math.min(1, -rect.top / maxScroll));

  parts.forEach(part => {
    let local;
    if (progress < part.startPct) {
      local = 0;
    } else if (progress > part.endPct) {
      local = 1;
    } else {
      local = (progress - part.startPct) / (part.endPct - part.startPct);
    }

    const eased = easeOutCubic(local);
    const tx = part.dx * (1 - eased);
    const ty = part.dy * (1 - eased);
    const rot = part.rot * (1 - eased);
    const scale = 0.8 + 0.2 * eased;
    const opacity = 0.2 + 0.8 * eased;

    part.el.style.transform =
      `translate3d(${tx}px, ${ty}px, 0) rotate(${rot}deg) scale(${scale})`;
    part.el.style.opacity = opacity;
  });
}

createScrollController(updateAssembly);
```

### React Assembly Component

```jsx
function AssemblyScene({ parts, runwayMultiplier = 3 }) {
  const wrapperRef = useRef(null);
  const [progress, setProgress] = useState(0);
  const reducedMotion = usePrefersReducedMotion();

  useScrollController(() => {
    if (!wrapperRef.current) return;
    const rect = wrapperRef.current.getBoundingClientRect();
    const max = wrapperRef.current.offsetHeight - window.innerHeight;
    setProgress(Math.max(0, Math.min(1, -rect.top / max)));
  }, []);

  const runwayHeight = `${100 * runwayMultiplier}vh`;

  return (
    <div ref={wrapperRef} style={{ height: runwayHeight }}>
      <div style={{ position: 'sticky', top: 0, height: '100vh',
                    display: 'flex', alignItems: 'center', justifyContent: 'center' }}>
        <div style={{ position: 'relative' }}>
          {parts.map((part, i) => {
            let local = 0;
            if (!reducedMotion) {
              if (progress >= part.endPct) local = 1;
              else if (progress > part.startPct)
                local = (progress - part.startPct) / (part.endPct - part.startPct);
            } else {
              local = 1; // show assembled in reduced motion
            }
            const eased = easeOutCubic(local);
            return (
              <div key={i} aria-hidden="true" style={{
                position: 'absolute', ...part.style,
                transform: `translate3d(${part.dx * (1 - eased)}px, ${part.dy * (1 - eased)}px, 0)
                            rotate(${part.rot * (1 - eased)}deg) scale(${0.8 + 0.2 * eased})`,
                opacity: 0.2 + 0.8 * eased,
                willChange: 'transform, opacity',
              }}>
                {part.content}
              </div>
            );
          })}
        </div>
      </div>
    </div>
  );
}
```

---

## Combining Patterns

These patterns compose. Common combinations:

- **Tier 1 + Scroll-Snap**: Hero with speed differential, then snapped content sections below
- **Sticky + Horizontal**: Pinned section that scrolls content horizontally
- **Assembly + Sticky Stats**: Camera assembles, then stats about it animate in a subsequent pinned section

When combining, ensure each pattern's scroll controller reads from the correct
wrapper element, not the global scroll position (unless Tier 1). Nested scroll
contexts (snap containers) need their own observers separate from the window
scroll listener.
