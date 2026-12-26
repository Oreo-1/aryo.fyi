<script>
  // fade in + slide up, once, the first time something is scrolled into view.
  // no html of its own: it only adds classes, the animation itself is in styles/reveal.css
  import { onMount } from 'svelte';

  const REVEAL = {
    stagger: 80,        // ms between items that come into view together
    maxDelay: 400,      // ms, the longest any item waits for its turn
    bottomOffset: 10,   // % of the screen height an item must rise above before it starts
  };

  // what to animate. the hero is left out.
  // always pick the glass card itself, never a parent of it: fading a parent turns the
  // card's blur off until the fade is done
  const SINGLES = [
    '.container-custom > :is(h1, h2, h4, p)',       // section headings
    '.mica-card',
    '.category-title', '.category-title + hr', '.tech-card',
    '.message-panel',
    '#contact-form-section .col-lg-5 :is(h2, p, .btn)',
  ];

  // [when this scrolls into view, animate these inside it]
  const GROUPS = [
    ['.timeline-item', '.timeline-marker, .timeline-card'],
    ['.marquee', '.card'],
  ];

  onMount(() => {
    if (matchMedia('(prefers-reduced-motion: reduce)').matches) return;

    const inSections = (selector) =>
      document.querySelectorAll(`section:not(#initial-pt) :is(${selector})`);

    const items = new Map(); // observed element -> elements to animate
    SINGLES.forEach((s) => inSections(s).forEach((el) => items.set(el, [el])));
    GROUPS.forEach(([s, inner]) =>
      inSections(s).forEach((el) => items.set(el, [...el.querySelectorAll(inner)]))
    );

    const clear = (el) => {
      el.classList.remove('reveal', 'is-visible');
      el.style.removeProperty('--reveal-delay');
    };

    const io = new IntersectionObserver((entries) => {
      // take turns in reading order: top to bottom, then left to right
      entries.sort(({ boundingClientRect: a }, { boundingClientRect: b }) => a.top - b.top || a.left - b.left);

      let order = 0;
      for (const { target, isIntersecting, boundingClientRect } of entries) {
        if (!isIntersecting) continue;
        io.unobserve(target);

        // already scrolled past (page jump, reload halfway down): just show it
        if (boundingClientRect.bottom < 0) {
          items.get(target).forEach(clear);
          continue;
        }

        const delay = Math.min(order++ * REVEAL.stagger, REVEAL.maxDelay);
        for (const el of items.get(target)) {
          el.style.setProperty('--reveal-delay', `${delay}ms`);
          el.classList.add('is-visible');
          el.addEventListener('animationend', function done(e) {
            if (e.target !== el) return; // bubbled up from something inside
            if (e.elapsedTime === 0) return; // setting the delay fires a fake "end" before it starts
            el.removeEventListener('animationend', done);
            clear(el);
          });
        }
      }
      // the huge top margin makes everything above the screen count as "in view" too
    }, { rootMargin: `100000px 0px -${REVEAL.bottomOffset}% 0px` });

    items.forEach((els, target) => {
      els.forEach((el) => el.classList.add('reveal'));
      io.observe(target);
    });

    return () => {
      io.disconnect();
      items.forEach((els) => els.forEach(clear));
    };
  });
</script>
