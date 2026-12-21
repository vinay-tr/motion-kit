# motion-kit

Copy-paste motion primitives for the web — entrance, stagger and scroll reveal — as plain CSS with a ~2 kB helper.

No framework, no build step, no dependency. Drop in two files and use the classes.

```bash
npm install motion-kit
```

```html
<link rel="stylesheet" href="node_modules/motion-kit/src/motion.css">

<div class="mk mk-fade-up">Fades up on mount</div>
```

```js
import { stagger, reveal } from "motion-kit";

stagger("#list", { step: 70, maxDelay: 280 });   // children animate in sequence
reveal("#sections > .card");                      // reveal on scroll
```

## What you get

| Class | Effect |
| --- | --- |
| `.mk-fade-in` | Opacity only — the least attention-seeking entrance |
| `.mk-fade-up` / `.mk-fade-down` | Opacity plus a short translate |
| `.mk-scale-in` | 0.94 → 1, for cards and dialogs |
| `.mk-blur-in` | Blur 8px → 0, for hero text and images |
| `.mk-reveal` + `.is-visible` | Transition-based scroll reveal (re-reveal is free) |
| `.mk-exit` | The same entrance played in reverse |
| `.mk-stagger` | Parent that spaces its children by `--mk-i` |

Retune anything per section instead of editing CSS:

```css
.hero { --mk-dur: 600ms; --mk-ease: cubic-bezier(.2,.7,.2,1); --mk-dist: 28px; }
```

## The two rules this library is built on

1. **Duration lives in a variable, not in a class name.** Twenty bespoke animations is how a design system rots; five primitives with tunable timing is how it survives.
2. **Reduced motion is not optional.** Every primitive collapses to its end state under `prefers-reduced-motion: reduce`, and `reveal()` skips the observer entirely.

## Helper API

```js
reveal(target, { threshold, rootMargin, once })  // returns a disconnect function
stagger(parent, { step, start, maxDelay })       // returns how many children were stamped
prefersReducedMotion()
progressOf(element)                              // 0..1 scroll progress
whenAnimated(element, { timeout })               // resolves on animationend
parseDuration("0.3s")                            // 300, throws instead of NaN
staggerDelays(6, { step: 60 })                   // [0, 60, 120, 180, 240, 300]
```

The pure helpers (`parseDuration`, `staggerDelays`, `staggerStyle`, `clamp`, `scrollProgress`) have no DOM dependency, so they also run on a server — useful to inline delays during SSR.

## Cap the delay of a long list

With 20 items and a 70 ms step, an uncapped list would wait 1,330 ms
before its last item starts. Set `maxDelay: 280` to keep it responsive:

```html
<ul id="notifications" class="mk-stagger"></ul>
<script type="module">
  import { stagger } from "motion-kit";

  const list = document.querySelector("#notifications");
  for (let index = 1; index <= 20; index++) {
    const item = document.createElement("li");
    item.className = "mk mk-fade-up";
    item.textContent = `Notification ${index}`;
    list.append(item);
  }

  stagger(list, { step: 70, maxDelay: 280 });
</script>
```

The first four items start at 0, 70, 140 and 210 ms. Items 5 through 20
start together at 280 ms. This caps the delay before an animation starts,
not its duration. Load the stylesheet as above; its reduced-motion rules
still apply.

## Demo

```bash
python3 -m http.server 8080     # then open demo.html
```

## Development

```bash
npm test        # node --test, zero dependencies
```

## Licence

MIT © Vinay Kumar
