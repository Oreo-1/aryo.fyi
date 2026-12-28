<script>
  import { onDestroy } from 'svelte';

  // corner sizes in px. widths / heights are in leftbar.css
  const SHAPE = {
    cardRadius: 10,   // same as --glass-radius
    tabRadius: 20,    // outer corners of the handle
    joinRadius: 5,   // inward curves where the handle grows out of the card
  };

  // measured from the page, so the shape always follows the css
  let cardW = 0, cardH = 0, tabW = 0, tabH = 0;

  // the card + handle as ONE svg path, clockwise from the top left. a single shape means a single
  // piece of glass, so there is no border or blur edge between them.
  // `i` insets the path: the outline is 1px wide, so it's drawn 0.5px inside the glass edge
  function outline(i) {
    const top = (cardH - tabH) / 2 + i, bottom = (cardH + tabH) / 2 - i; // of the handle
    const right = cardW - i, end = cardW + tabW - i;                     // of the card / the handle
    const R = SHAPE.cardRadius - i;
    const r = SHAPE.tabRadius - i;
    // smaller on very short screens, so it never runs into the card's own corner
    const j = Math.max(0, Math.min(SHAPE.joinRadius, (cardH - tabH) / 2 - SHAPE.cardRadius)) + i;
    const arc = (radius, sweep, x, y) => `A${radius} ${radius} 0 0 ${sweep} ${x} ${y}`;

    return [
      `M${i + R} ${i}`, `H${right - R}`, arc(R, 1, right, i + R),
      `V${top - j}`, arc(j, 0, right + j, top),
      `H${end - r}`, arc(r, 1, end, top + r),
      `V${bottom - r}`, arc(r, 1, end - r, bottom),
      `H${right + j}`, arc(j, 0, right, bottom + j),
      `V${cardH - i - R}`, arc(R, 1, right - R, cardH - i),
      `H${i + R}`, arc(R, 1, i, cardH - i - R),
      `V${i + R}`, arc(R, 1, i + R, i), 'Z',
    ].join(' ');
  }

  // cardW etc. are listed so svelte redraws when they change
  $: [glassPath, linePath] = cardW && tabW && cardH && tabH ? [outline(0), outline(0.5)] : ['', ''];

  // the card starts closed
  let open = false;

  function toggle() {
    open = !open;
  }

  function close() {
    open = false;
  }

  function onKeydown(e) {
    if (open && e.key === 'Escape') close();
  }

  // stop the page behind the card from scrolling while it's open
  $: if (typeof document !== 'undefined') {
    document.body.style.overflow = open ? 'hidden' : '';
  }

  onDestroy(() => {
    document.body.style.overflow = '';
  });
</script>

<svelte:window onkeydown={onKeydown} />

<!-- dims the page, clicking it closes the card -->
<div
    class="leftbar-overlay"
    class:is-open={open}
    onclick={close}
    aria-hidden="true"
></div>

<!-- the big card + its handle. everything in here slides together -->
<div class="leftbar-shell" class:is-open={open}>

    <!-- the handle, the only part still on screen when closed -->
    <button
        class="leftbar-tab"
        type="button"
        onclick={toggle}
        bind:offsetWidth={tabW}
        bind:offsetHeight={tabH}
        aria-expanded={open}
        aria-label={open ? 'Close leftbar' : 'Open leftbar'}
    >
        <span class="leftbar-tab-icon" aria-hidden="true">
            <span></span>
            <span></span>
            <span></span>
        </span>
    </button>

    <!-- the glass behind both, cut to one shape, and its outline -->
    {#if glassPath}
        <div class="leftbar-glass" style:clip-path={`path("${glassPath}")`}></div>
        <svg class="leftbar-outline" aria-hidden="true"><path d={linePath} /></svg>
    {/if}

    <!-- the card content -->
    <div
        class="leftbar-card"
        bind:offsetWidth={cardW}
        bind:offsetHeight={cardH}
        inert={open ? undefined : ''}
        role="dialog"
        aria-label="leftbar"
    >
        <!-- <button
            class="leftbar-close"
            type="button"
            onclick={close}
            aria-label="Close leftbar"
        >
            <svg viewBox="0 0 24 24" width="18" height="18" fill="none"
                stroke="currentColor" stroke-width="2" stroke-linecap="round" aria-hidden="true">
                <path d="M6 6l12 12M18 6L6 18" />
            </svg>
        </button> -->

        <div class="leftbar-body">
            <!-- ...there aint nothin here yet -->
        </div>
    </div>
</div>
