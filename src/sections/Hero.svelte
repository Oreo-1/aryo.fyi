<script>
  import { onMount } from 'svelte';
  import { pb } from '../pocketbase.js';

  // ==================================================================
  //  PROFILE FRAME CONFIG
  // ==================================================================

  // triangle size, in % of the frame
  const TRI_R = 56;               // photo window: center to corner. bigger = more of the photo shows
  const TRI_GAP = 5;              // how much bigger the outline is than the photo window

  // rotation
  const ROTATE = true;            // false = the triangle stays still
  const ROTATE_SECONDS = 90;     // one full turn. lower = faster

  // entry animation: the frame starts as a circle and shrinks into the triangle once your photo is in
  const ENTRY = true;             // false = the frame shows up as a triangle right away
  const ENTRY_DELAY = 1;          // ms to hold the circle after your photo has faded in
  const ENTRY_DURATION = 1100;    // ms the circle -> triangle morph takes
  const ENTRY_EASE = [0.65, 0, 0.35, 1]; // cubic-bezier of the morph
  const ENTRY_TIMEOUT = 10000;    // ms. if your photo still isn't in by then, morph anyway on the placeholder
  const START_PHOTO_R = 46;       // radius of the starting photo circle, in % of the frame
  const START_RING_R = 50;        // radius of the starting outline ring, in % of the frame

  // photo loading (the placeholder gif is swapped for your pocketbase photo)
  const PHOTO_HOLD = 1500;        // ms the gif stays up once your photo is ready
  const PHOTO_FADE = 500;         // ms for each half of the gif -> photo crossfade

  // ==================================================================

  // a polygon can only morph into another polygon with the same number of points,
  // so the circle and the triangle are both built from STEPS points, one per angle.
  // STEPS is a multiple of 3 so the triangle's corners land exactly on a point
  const STEPS = 48;
  const angles = Array.from({ length: STEPS }, (_, i) => -Math.PI / 2 + (i * 2 * Math.PI) / STEPS);

  // distance from the center to the edge of a corner-up triangle (circumradius r) along angle a
  function triRadius(a, r) {
    const sector = (2 * Math.PI) / 3;
    let d = (((a - Math.PI / 2) % sector) + sector) % sector; // offset from the nearest side's normal
    if (d > sector / 2) d -= sector;
    return r / 2 / Math.cos(d);
  }

  // points in a 0..100 box centered on 50,50; boxR is the box's half-width in % of the frame
  function shape(radiusAt, boxR) {
    return angles.map((a) => {
      const r = (radiusAt(a) / boxR) * 50;
      return [50 + Math.cos(a) * r, 50 + Math.sin(a) * r].map((v) => v.toFixed(2));
    });
  }
  const asClip = (pts) => `polygon(${pts.map(([x, y]) => `${x}% ${y}%`).join(', ')})`;
  const asSvg = (pts) => pts.map(([x, y]) => `${x},${y}`).join(' ');

  const RING_BOX = TRI_R + TRI_GAP;
  const photoCircle = asClip(shape(() => START_PHOTO_R, TRI_R));
  const photoTri = asClip(shape((a) => triRadius(a, TRI_R), TRI_R));
  const ringCircle = asSvg(shape(() => START_RING_R, RING_BOX));
  const ringTri = asSvg(shape((a) => triRadius(a, RING_BOX), RING_BOX));
  // the outline morph is SMIL (svg points can't be animated from css)
  const ringKeySplines = ENTRY_EASE.join(' ');

  // the entry animation is skipped when ENTRY is off or the visitor asked for reduced motion:
  // the frame just shows up as a triangle
  const playEntry = ENTRY && !window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  // the outline's resting shape: a ring until the morph runs (it then freezes on the triangle)
  const ringStart = playEntry ? ringCircle : ringTri;
  // config the css needs (hero.css reads these)
  const frameStyle = `--tri-r: ${TRI_R}%; --tri-gap: ${TRI_GAP}%; --tri-spin: ${ROTATE_SECONDS}s; --photo-fade: ${PHOTO_FADE}ms;`;

  let triPhoto, ringMorph;

  onMount(() => {
    // entry animation: created paused, so the photo window holds the circle (its first keyframe)
    // until startEntry plays it. when it finishes, the css triangle takes over
    const photoMorph = playEntry ? triPhoto.animate(
      [{ clipPath: photoCircle }, { clipPath: photoTri }],
      { duration: ENTRY_DURATION, easing: `cubic-bezier(${ENTRY_EASE.join(', ')})` },
    ) : null;
    photoMorph?.pause();

    let entryTimer = null;
    function startEntry(delay) {
      if (!playEntry || entryTimer !== null) return; // only once
      entryTimer = setTimeout(() => {
        // the photo window and the outline start on the same frame, so they stay in step
        photoMorph.play();
        ringMorph.beginElement();
      }, delay);
    }
    const entryFallback = setTimeout(() => startEntry(0), ENTRY_TIMEOUT);

    (async () => {
      try { // 'aryofyi' collection, items[0].hero_image
        const { items } = await pb.collection('aryofyi').getList(1, 1);
        const photo = document.getElementById('profile-photo');
        if (!items.length || !photo) return startEntry(ENTRY_DELAY);

        const url = pb.files.getURL(items[0], items[0].hero_image, { thumb: '800x800' });

        // 1. download + decode the new image in the background (nothing visible changes yet)
        const next = new Image();
        next.src = url;
        await next.decode();
        
        await new Promise(resolve => setTimeout(resolve, PHOTO_HOLD));

        // 2. fade the current photo out
        photo.style.opacity = '0';

        // 3. when the fade-out is done, swap and fade back in
        setTimeout(() => {
          photo.onload = () => {
            photo.style.opacity = '1';
            photo.onload = null;
            // 4. once the fade-in is done, hold for ENTRY_DELAY, then shrink into the triangle
            startEntry(PHOTO_FADE + ENTRY_DELAY);
          };
          photo.src = url;
        }, PHOTO_FADE);
      } catch (err) {
        console.warn('pocketbase unavailable, keeping the local photo', err);
        startEntry(ENTRY_DELAY);
      }
    })();
 
    // ah yes, the cycling text
    const ctext = document.querySelectorAll("#initial-pt .cycling-text");
    let current = 0;
 
    function cycleText() {
      const currentText = ctext[current];
 
      currentText.classList.remove("c-active");
      currentText.classList.add("c-exit");
 
      current = (current + 1) % ctext.length;
 
      const nextText = ctext[current];
 
      nextText.classList.remove("c-exit");
 
      setTimeout(() => {
        nextText.classList.add("c-active");
      }, 100);
 
      setTimeout(() => {
        currentText.classList.remove("c-exit");
      }, 700);
    }
 
    const cycleTimer = setInterval(cycleText, 3200);
 
    // tilt handler (profile picture), settings come from the data-tilt-* attributes
    const orientationHandlers = [];
 
    document.querySelectorAll('[data-tilt]').forEach((card) => {
      const maxTilt = Number(card.dataset.tiltMax) || 12;
      const scaleOnHover = Number(card.dataset.tiltScale) || 1.02;
      const smooth = Number(card.dataset.tiltSmooth) || 0.12; // lerp factor
      let width = 0, height = 0;
      let cx = 0, cy = 0;
      let targetX = 0, targetY = 0, targetS = 1;
      let rafId = null;
      const cur = { x: 0, y: 0, s: 1 };
 
      function clamp(v, a, b) { return Math.max(a, Math.min(b, v)); }
      function lerp(a, b, t) { return a + (b - a) * t; }
 
      function onMove(e) {
        const rect = card.getBoundingClientRect();
        width = rect.width; height = rect.height;
        cx = rect.left + width / 2;
        cy = rect.top + height / 2;
        const x = (e.clientX - cx) / (width / 2); // -1 .. 1
        const y = (e.clientY - cy) / (height / 2); // -1 .. 1
        targetX = clamp(y * -maxTilt, -maxTilt, maxTilt);
        targetY = clamp(x * maxTilt, -maxTilt, maxTilt);
        targetS = scaleOnHover;
        if (!rafId) tick();
      }
 
      function tick() {
        rafId = requestAnimationFrame(() => {
          cur.x = lerp(cur.x, targetX, smooth);
          cur.y = lerp(cur.y, targetY, smooth);
          cur.s = lerp(cur.s, targetS, smooth);
          card.style.transform = `perspective(900px) rotateX(${cur.x}deg) rotateY(${cur.y}deg) scale(${cur.s})`;
 
          // stop RAF when near target to save work
          if (
            Math.abs(cur.x - targetX) < 0.01 &&
            Math.abs(cur.y - targetY) < 0.01 &&
            Math.abs(cur.s - targetS) < 0.001
          ) {
            rafId = null;
          } else {
            tick();
          }
        });
      }
 
      function onEnter() {
        card.classList.add('is-hovering');
        targetS = scaleOnHover;
        // kickstart smoothing
        if (!rafId) tick();
      }
 
      function onLeave() {
        // animate back to neutral smoothly
        targetX = 0; targetY = 0; targetS = 1;
        if (!rafId) tick();
        card.classList.remove('is-hovering');
      }
 
      card.addEventListener('mousemove', onMove, { passive: true });
      card.addEventListener('mouseenter', onEnter);
      card.addEventListener('mouseleave', onLeave);
 
      // optional: mobile tilt support (device orientation)
      if (window.DeviceOrientationEvent) {
        let enabled = false;
        function handleOrientation(ev) {
          if (!enabled) return;
          const gamma = ev.gamma || 0; // left-to-right tilt [-90,90]
          const beta = ev.beta || 0; // front-to-back tilt [-180,180]
          // normalize and map to small tilt values
          targetY = clamp((gamma / 45) * maxTilt, -maxTilt, maxTilt);
          targetX = clamp((beta / 45) * -maxTilt, -maxTilt, maxTilt);
          if (!rafId) tick();
        }
        // enable on first touch to avoid permission issues
        card.addEventListener('touchstart', () => { enabled = true; }, { once: true });
        window.addEventListener('deviceorientation', handleOrientation);
        orientationHandlers.push(handleOrientation);
      }
    });
 
    return () => {
      clearInterval(cycleTimer);
      clearTimeout(entryFallback);
      clearTimeout(entryTimer);
      orientationHandlers.forEach((h) => window.removeEventListener('deviceorientation', h));
    };
  });
</script>


<!-- lowkey a bit hacky -->
<section class="vh-100 d-flex align-items-center justify-content-center text-center" id="initial-pt">

    <div class="container"> 
        <div class="row align-items-center justify-content-center text-md-start">
            <div class="col-12 col-md-5">
                <h1 class="display-2 fw-bold kewl-gradient-text">Aryo Karel M.</h1>
                <!-- <p class="fs-4 fw-bold">Operating System | Fullstack Developer | UI/UX Designer</p> -->
                <div class="cycling-text-wrapper">
                    <p class="display-4 kewl-gradient-text cycling-text c-active">System Administration</p>
                    <p class="display-4 kewl-gradient-text cycling-text">DevOps</p>
                    <p class="display-4 kewl-gradient-text cycling-text">Operating System</p>
                    <p class="display-4 kewl-gradient-text cycling-text">Linux Enthusiast</p>
                    <p class="display-4 kewl-gradient-text cycling-text">Mobile Development</p>
                    <p class="display-4 kewl-gradient-text cycling-text">Web Development</p>
                </div>

                <!-- <hr class="border-2 opacity-25"> -->

                <p class="fs-5">
                    Informatics student with interests in system administration,
                    DevOps, and full-stack development.
                    <!-- I primarily develop in linux. -->
                </p>

                <p class="fs-3 fw-bold mt-5">Find me on</p>
                <div class="d-flex justify-content-center justify-content-md-start gap-3 mt-3 social-icons-wrapper">
                    <a href="https://www.linkedin.com/in/aryo-karel-merentek/" target="_blank" class="social-icon">
                        <img src="/assets/icons/linkedin-icon.svg" alt="linkedin-icon">
                    </a>
                    <a href="https://instagram.com/aryo.km" target="_blank" class="social-icon">
                        <img src="/assets/icons/Instagram_logo_2016.svg" alt="instagram-icon">
                    </a>
                    <a href="https://github.com/Oreo-1" target="_blank" class="social-icon">
                        <img src="/assets/icons/github-icon.svg" class="invert-color" alt="github-icon">
                    </a>
                </div>
            </div>
            <!-- profile frame: direct children can use translateZ for parallax when tilting -->
            <div class="col-12 col-md-4 profile-frame tilt-card"
                class:no-spin={!ROTATE}
                style={frameStyle}
                data-tilt
                data-tilt-max="14"
                data-tilt-scale="1.04"
                data-tilt-smooth="0.12">

                <!-- outline: a slightly bigger triangle that turns with the photo window.
                     it starts as a ring and morphs into the triangle once your photo is in (startEntry) -->
                <div class="tri-outline" aria-hidden="true">
                    <svg viewBox="0 0 100 100">
                        <polygon points={ringStart}>
                            <animate bind:this={ringMorph} attributeName="points"
                                values="{ringCircle}; {ringTri}"
                                keyTimes="0; 1" calcMode="spline" keySplines={ringKeySplines}
                                dur="{ENTRY_DURATION}ms" begin="indefinite" fill="freeze" />
                        </polygon>
                    </svg>
                </div>

                <!-- photo window: the triangle turns, the photo inside turns back the other way
                     at the same speed, so the photo stays still and the corners sweep over it -->
                <div class="tri-photo" bind:this={triPhoto}>
                    <img id="profile-photo" src="/assets/cat-loading-hgb.gif" alt="me">
                </div>
            </div>
        </div>
    </div>

</section>
