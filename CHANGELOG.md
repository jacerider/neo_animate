# Changelog

## The animate props declare a `default`

The four animate prop-defs (`animate`, `animate_speed`, `animate_delay`, `animate_stagger`) add
`default:` with the value their `examples` already gave (`none`, `default`, `none`, `none`).
neo_alchemist now starts a placement from a prop's `default` and keeps prop-def examples for
previews, so without it a placement that stored nothing for an animate prop would start empty
instead of on its usual value. Nothing changes on a site whose neo_alchemist predates that.

## Reveals are held while an overlay covers the page

_Released in 1.0.11 — 2026-08-10._

**`IntersectionObserver` knows nothing about occlusion.** A splash screen, a
consent gate or an intro painted over the page does not change what intersects
the viewport, so every above-the-fold reveal fires behind the cover and is
finished before the visitor sees anything. The animations are not broken — they
are **spent**. The visitor arrives at a page whose entrance is already over, and
nothing in the markup or the configuration says why.

**Adding `neo-animate-hold` to `<html>` now parks those elements instead of
observing them.** Roots and stagger items that attach while the hold is on go
into a queue in attach order, and the queue drains — everything in it observed —
once the class comes off. The driver watches for the class leaving with a
`MutationObserver` rather than exposing a `release()` function to call: a class
on `<html>` can be set by an inline head script before first paint, so the thing
that covers the page and the thing that animates it need no agreement about
load order, and no handle on each other.

**Work is deferred, not repeated.** Nothing re-runs when the hold lifts. The
`IntersectionObserver`s are **not constructed at all** while the hold is on, so
a held page is not running reveal machinery whose results are thrown away — it
is running a queue and a class watcher, and the observers come into existence
when the queue drains.

**There is no timeout.** The hold lasts exactly as long as the class does, and
whatever sets the class owns removing it. A site that holds for a deliberately
long intro is doing so on purpose; expiring underneath it would be the bug
rather than the safety net. The corollary is the one thing to get right: an
overlay that fails to remove the class leaves the page held indefinitely.

**The class is absent by default.** A site that never sets it behaves exactly as
it did before — with no hold class the queue is never used and nothing is
deferred.

`IntersectionObserver` v2 (`trackVisibility`) would detect the cover natively
and make all of this unnecessary, but it is Chromium-only, so it would leave
Firefox and Safari wrong. The class is the portable answer.

## The edge observer no longer retracts an element it can see

_Released in 1.0.9 — 2026-08-03._

**Both observers shared one reveal handler, so the edge observer could tear down
a reveal the ratio observer had just armed.** The handler already carried a
comment saying the edge observer must not retract; it had no way to honour it.

**The edge observer's root is shrunk by the edge margin**, which means it
reports an intersection ratio of 0 for everything below its trigger line — the
bottom 12% of the viewport, which is plainly on screen. An element that armed in
that band was entered by the ratio observer and torn down by the edge observer
moments later. **Arming unobserves both observers**, so once the reveal had been
retracted nothing was left watching it: the element never revealed again, on
scroll or otherwise. The symptom was a single component invisible for good, and
which component it hit moved with the viewport height that decided who landed in
the band — so it reproduced at one window size and not the next.

**The same flaw sat in the stagger pair**, where the reset branch is gated on
`neo-animate-repeat`. There it did not hide anything permanently; it made a
repeat-marked item that came to rest in the band re-cascade on every frame it
spent there. One defect in two places, fixed in one change.

**The distinction is now passed in at construction.** An observer entry exposes
no handle on the observer that produced it, so a shared handler cannot ask which
one called it. The ratio observer is now built with retraction permitted and the
edge observer without it, and the handler takes that as an argument rather than
trying to infer it.

## A tall element reveals instead of staying blank forever

_Released in 1.0.8 — 2026-07-28._

**The ratio threshold asks whether 12% of the *element* is on screen — a
question tall elements cannot answer yes to.** Nothing taller than roughly eight
viewports can ever satisfy it: a 14,000px wrapper in a 1,000px viewport tops out
near 7% no matter where it is scrolled. The observer never fired, so
`neo-animate--animated` was never applied, so the pre-hide rule left the element
at `opacity: 0` **permanently**.

**On a long page that is the entire page.** A page whose wrapper grew past the
limit went blank below the fold, quietly, with nothing wrong with the markup or
the content and no error anywhere. It presents as a rendering failure with no
obvious cause, and the thing that triggers it is a content edit — a page growing
past a height nobody knew was a limit — rather than a code change.

**Measuring from the viewport edge instead is not a replacement, which is why
the obvious fix was rejected.** A negative bottom `rootMargin` asks "has the
element's top risen 12% of the *viewport* past the fold?", which any height can
satisfy — but it has the mirror blind spot. An element sitting in the last 12%
of viewport height at the bottom of the document can never cross that trigger
line, because there is no scroll left to give: verified at 800x1000 with a 60px
element whose top rests at 940px against a line at 880px. Swapping one rule for
the other trades a tall-element blind spot for a short-element one, and the
short-element case is the one a footer lands in.

**So both observers now watch every element and the first to fire wins.** Each
rule's blind spot is the other's easy case, and the `armed` guard that already
gated re-entry makes the second fire a no-op, so an element still animates
**exactly once** — confirmed by counting `animationstart` across repeated
down-and-up sweeps. Watching everything both ways also means nothing is
classified by height at attach time, which a resize or a rotate would
immediately invalidate.

**Exit handling moved to `intersectionRatio === 0` in the same change.** The
edge observer reports "not intersecting" for anything below its trigger line,
so without that gate it would tear down a reveal on an element that is plainly
on screen. Retraction now requires the element to have actually left the
viewport rather than merely to have fallen short of a rule.

## Stagger items are observed independently

_Released in 1.0.7 — 2026-07-09._

**Stagger items now arm when *they* enter the viewport, not when the component
root does.** Each `neo-animate-item` gets its own observation, so a slow
scroller always sees the cascade: previously a root that crossed the fold
started the whole cascade at once, and by the time the items below it were on
screen the animation had already played.

**Items crossing in the same frame form one batch.** A horizontal card row
enters together and cascades together, with incremental delays applied in DOM
order — 100ms by default, tunable with `data-neo-animate-stagger="<ms>"` on the
stagger container. Items entering at separate scroll moments each start a
**fresh cascade** rather than continuing the previous one's delay ramp, so a
vertical list does not accumulate a delay that grows the further down you read.
The animation name for a batch is read from the stagger container's enter class,
and repeat-marked items reset offscreen so they can cascade again on the next
entry.

**Root enter and leave are now gated on the `neo-animate` class.** A root that
carries `neo-animate-stagger` but no reveal of its own no longer runs the root
reveal path — a stagger-only container is a container, not something that
animates.

**The pitfall to know about is placement.** The enter class
(`neo-animate-enter--*`) and `neo-animate-stagger` must sit on the **same
element**, and that element must be an **ancestor** of the `neo-animate-item`
children. The driver reads the animation name off the stagger container, so a
container with no enter class makes the cascade a **silent no-op** — and the
item pre-hide rule
(`[class*='neo-animate-enter--'].neo-animate-stagger .neo-animate-item`) does not
match either, so everything simply appears at once with no error to point at.
This bites most often on a component that paints a background, where the reveal
is deliberately moved off the coloured root onto an inner content wrapper:
`animate_stagger` has to move with it. Never split the reveal from the stagger.
Editors turning stagger on for a component with no item markers at all remains a
harmless no-op.

## AOS is gone; the engine is native

_Released in 1.0.6 — 2026-07-07._

**The bundled AOS library is replaced by an `IntersectionObserver` driver over
the existing `neo/animate` keyframe catalog.** There is no external animation
library any more. The mental model the rest of this file assumes is worth
stating once: authors write **marker classes** — `neo-animate`,
`neo-animate-enter--<name>`, `neo-animate-exit--<name>`, `neo-animate-repeat`,
`neo-animate-stagger`, `neo-animate-item` — and those classes carry **no
animation CSS of their own**. Only the driver ever writes
`neo-animate--animated` and the raw catalog class names, and only at the moment
the element earns them. Speed and delay come from the catalog's compound
modifiers (`neo-animate--fast`, `neo-animate--delay-slow`), which are inert
until the element is armed. Queued reveals are pre-hidden by **opacity alone** —
never `display` or `visibility`, so layout, anchor targets and preview overlays
are unaffected — and that pre-hide sits behind an `html.neo-animate-ready` gate
added by an inline head script, which is skipped for `prefers-reduced-motion`.
No-JS visitors and reduced-motion users therefore never end up looking at
hidden content. The library attaches globally on non-admin routes via
`hook_page_attachments()`, which is why the Twig filters need no attach of their
own. Inside the Alchemist preview iframe the driver runs in demo mode —
animations play immediately on load instead of waiting for an intersection —
which is why a component being edited previews its reveal rather than sitting
pre-hidden.

**Four Alchemist props arrived with it**: `animate`, `animate_speed`,
`animate_delay` and `animate_stagger`, defined in
`neo_animate.neo_component_prop_defs.yml`. With `apply: true` the chosen classes
land on the component root, so the common case needs no twig at all; stagger
needs one addition, `neo-animate-item` on the repeating element.

**Scroll-driven parallax arrived too**, as `data-neo-parallax="<speed>"` handled
by a small rAF loop in `src/js/neo-parallax.ts`.

**The demo was rebuilt as a playground and gallery**, grouping the catalog's
animations with live speed and delay controls, so the available animations can
be seen rather than read.

### BREAKING

- The `neo_animate_attribute` Twig filter is now **`neo_animate`**, and
  `neo_animate_children` emits `neo-animate-*` marker classes rather than
  rendering children itself.
- The `neo_animate.settings` config and the `neo_animate.settings` service are
  **removed**, along with `src/Animate.php` and
  `src/Settings/AnimateSettings.php`. There is nothing to configure: behaviour
  comes from the marker classes on the element.
- The bundled `library.aos` library and the `dist/` assets are **removed**.

### Before you update a site

The demo moved from `/admin/config/neo/neo-animate/demo` to
**`/admin/config/neo/animate`**, and it is gated by a new **`access neo_animate
demo`** permission that replaces `administer neo_animate`. **A role holding the
old permission has no access until the new one is granted.** That is the only
operator action in this file — grant `access neo_animate demo` to whichever
roles had `administer neo_animate`.

## Releases before 1.0.6 are not recorded

This file starts at 1.0.6 deliberately, and the omission is not a truncation.
That release replaced the module wholesale — a different engine, a different
class API, different Twig filters and no shared configuration — so the history
before it describes a module that no longer exists here. Summarising it would
produce entries about behaviour no current site can observe, which is worse than
saying plainly that it is not covered.
