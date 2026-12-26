<script>
  // the page, top to bottom. one file per <section> in src/sections.
  // reorder / remove / add lines to change the page.
  
  // import fixed components
  import Navbar from './sections/Navbar.svelte';
  import Leftpane from './sections/Leftpane.svelte';
  import Background from './sections/alt/AltBackground3.svelte';

  // import page components
  import Hero from './sections/Hero.svelte';
  import Skills from './sections/Skills.svelte';
  import TechStack from './sections/TechStack.svelte';
  import Experience from './sections/Experience.svelte';
  import Projects from './sections/Projects.svelte';
  import ContactHeader from './sections/ContactHeader.svelte';
  import ContactForm from './sections/ContactForm.svelte';
  import Footer from './sections/Footer.svelte';

  // first animation on, dun have no html
  import Reveal from './sections/Reveal.svelte';
</script>

<!-- fixed components -->
<Navbar />
<Leftpane />
<Background />

<!-- page components -->
<Hero />
<Skills />
<TechStack />
<Experience />
<Projects />
<ContactHeader />
<ContactForm />

<!-- footer -->
<Footer />

<!-- fade in up on scroll -->
<Reveal />
