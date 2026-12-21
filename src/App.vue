<template>
  <div class="page">
    <div class="glow glow--top" />
    <div class="glow glow--side" />

    <header class="nav">
      <a class="brand" href="/" aria-label="Nakuru Labs">
        <span class="brand-name">Nakuru Labs</span>
      </a>
      <a class="nav-link" href="mailto:contact@nakurulabs.com">Contact</a>
    </header>

    <main>
      <!-- Studio hero -->
      <section class="hero">
        <div class="hero-mark" aria-hidden="true">
          <span class="hero-mark-halo" />
          <BrandMark />
        </div>
        <p class="eyebrow">Tools for game developers</p>
        <h1>We build tools that <span class="accent">game developers</span> use every day.</h1>
        <p class="lead">
          Nakuru Labs is a small studio that makes practical tools for Unity developers.
          We build what we need ourselves: simple to add, honest about what it does and
          supported with real documentation.
        </p>
      </section>

      <!-- Product -->
      <section class="section">
        <p class="eyebrow center">Our product</p>
        <article class="product">
          <div class="product-text">
            <h2>FludeX</h2>
            <p class="tagline">Runtime debug platform for Unity</p>
            <p>
              A debug tool that runs inside your game, on the device. Find the slow frame and
              its likely cause, read logs, check device details and tweak values without the Editor.
            </p>
            <div class="cta-row cta-row--left">
              <a class="btn btn--primary" :href="links.site" target="_blank" rel="noopener" @click="track('product_site')">
                Explore FludeX
              </a>
              <a class="btn" :href="links.store" target="_blank" rel="noopener" @click="track('product_store')">
                Asset Store
              </a>
            </div>
          </div>
          <a :href="links.site" target="_blank" rel="noopener" class="product-img-wrap" @click="track('product_image')">
            <img class="product-img" src="/img/frame-pulse.png" alt="FludeX Frame Pulse: a chart of frame times with slow frames marked" />
          </a>
        </article>
      </section>

      <!-- Approach -->
      <section class="section">
        <h2 class="center">How we work</h2>
        <div class="grid grid--3">
          <article class="card" v-for="w in approach" :key="w.title">
            <h3>{{ w.title }}</h3>
            <p>{{ w.text }}</p>
          </article>
        </div>
      </section>

      <!-- Contact -->
      <section class="final">
        <h2>Questions or ideas?</h2>
        <p class="lead">Write to us. We read every message.</p>
        <div class="cta-row">
          <a class="btn btn--primary" href="mailto:contact@nakurulabs.com" @click="track('contact')">
            contact@nakurulabs.com
          </a>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div>
        <strong>Nakuru Labs</strong>
        <span>We make tools for game developers.</span>
      </div>
      <nav>
        <a :href="links.site" target="_blank" rel="noopener">FludeX</a>
        <a :href="links.store" target="_blank" rel="noopener">Asset Store</a>
        <a href="mailto:contact@nakurulabs.com">contact@nakurulabs.com</a>
      </nav>
      <small>© {{ year }} Nakuru Labs</small>
    </footer>
  </div>
</template>

<script setup>
import BrandMark from './components/BrandMark.vue'

const year = new Date().getFullYear()

const links = {
  site: 'https://fludex.dev/?utm_source=nakurulabs&utm_medium=site&utm_campaign=studio',
  store: 'https://u3d.as/3TW4',
}

const approach = [
  { title: 'Made by developers', text: 'We write the tools we wish we had while shipping games, and we test them on real devices.' },
  { title: 'Simple to adopt', text: 'Add only what you need. Modules do not depend on each other, so nothing forces a big rewrite.' },
  { title: 'Documented and supported', text: 'Clear docs, a live demo and skills that help AI coding agents use our tools correctly.' },
]

// gtag is defined by index.html on every host; it is a no-op on localhost
function track(place) {
  window.gtag?.('event', 'cta_click', { place })
}
</script>

<style scoped>
.page { position: relative; overflow: hidden; }

.glow { position: absolute; border-radius: 50%; pointer-events: none; z-index: 0; filter: blur(110px); }
.glow--top { width: 700px; height: 420px; top: -120px; left: 50%; transform: translateX(-50%); background: #7c3aed; opacity: .22; }
.glow--side { width: 360px; height: 360px; top: 900px; right: -140px; background: #5b21b6; opacity: .16; }

main, .nav, .footer { position: relative; z-index: 1; max-width: 1080px; margin: 0 auto; padding-left: 24px; padding-right: 24px; }

/* Nav */
.nav { display: flex; align-items: center; justify-content: space-between; padding-top: 20px; padding-bottom: 20px; }
.brand { display: flex; align-items: center; gap: 14px; }
.brand-name { font-size: .78rem; letter-spacing: .34em; text-transform: uppercase; color: var(--text); }
.nav-link { font-size: .72rem; letter-spacing: .14em; text-transform: uppercase; color: var(--muted); padding: 12px 4px; transition: color .2s; }
.nav-link:hover { color: var(--text); }

/* Hero */
.hero { text-align: center; padding-top: 48px; }
.hero-mark { position: relative; width: 104px; height: 104px; margin: 0 auto 36px; }
.hero-mark-halo { position: absolute; inset: -28px; border-radius: 50%; background: radial-gradient(circle, rgba(162,89,255,.16), rgba(124,58,237,.04) 55%, transparent 72%); filter: blur(12px); }
.hero-mark :deep(.mark) { position: relative; filter: drop-shadow(0 0 10px rgba(162,89,255,.18)); }
.hero-mark :deep(.mark-gem) { animation: gem 5s ease-in-out infinite; }
@keyframes gem { 0%, 100% { transform: scale(1); } 50% { transform: scale(1.14); } }
.eyebrow { font-size: .7rem; letter-spacing: .24em; text-transform: uppercase; color: var(--muted); }
h1 { font-family: var(--font-display); font-weight: 400; font-size: clamp(2.8rem, 8vw, 5.4rem); line-height: 1; letter-spacing: .02em; margin: 18px auto 20px; max-width: 14em; }
.accent { color: var(--accent); }
.lead { max-width: 38em; margin: 0 auto; font-size: 1rem; line-height: 1.7; color: #b5aecb; }

.cta-row { display: flex; gap: 12px; justify-content: center; flex-wrap: wrap; margin-top: 32px; }
.btn {
  display: inline-flex; align-items: center; justify-content: center; min-height: 48px; padding: 0 24px;
  border: 1px solid rgba(255,255,255,.16); border-radius: 10px;
  font-size: .78rem; letter-spacing: .12em; text-transform: uppercase; color: #fff;
  transition: background .2s, border-color .2s, transform .15s;
}
.btn:hover { border-color: var(--accent); }
.btn:active { transform: scale(.97); }
.btn--primary { background: var(--accent-dim); border-color: var(--accent-dim); }
.btn--primary:hover { background: var(--accent); border-color: var(--accent); }
:focus-visible { outline: 2px solid var(--accent); outline-offset: 3px; }

/* Sections */
.section { padding-top: 96px; }
h2 { font-family: var(--font-display); font-weight: 400; font-size: clamp(2rem, 5vw, 3rem); letter-spacing: .03em; text-align: center; }
.sub { text-align: center; margin-top: 10px; color: var(--muted); font-size: .85rem; }

.grid { display: grid; gap: 16px; margin-top: 36px; }
.grid--3 { grid-template-columns: repeat(3, 1fr); }
.card { padding: 24px; border: 1px solid var(--border); border-radius: 14px; background: rgba(255,255,255,.02); }
.card h3 { font-size: .95rem; font-weight: 400; color: #fff; margin-bottom: 10px; }
.card p { font-size: .82rem; line-height: 1.7; color: #9d95b5; }

/* Product */
.center { text-align: center; }
.product { display: grid; grid-template-columns: 1fr 1.1fr; gap: 40px; align-items: center; margin-top: 20px; padding: 40px; border: 1px solid rgba(162,89,255,.3); border-radius: 20px; background: radial-gradient(ellipse at top left, rgba(124,58,237,.18), transparent 70%); }
.product h2 { text-align: left; font-size: clamp(2.4rem, 5vw, 3.4rem); }
.tagline { margin: 6px 0 16px; font-size: .68rem; letter-spacing: .22em; text-transform: uppercase; color: var(--accent); }
.product-text p { font-size: .9rem; line-height: 1.75; color: #b5aecb; }
.cta-row--left { justify-content: flex-start; }
.product-img-wrap { display: block; }
.product-img { display: block; width: 100%; max-width: 440px; margin: 0 auto; border-radius: 14px; transition: transform .3s; }
.product-img-wrap:hover .product-img { transform: scale(1.02); }

/* Final */
.final { text-align: center; margin: 112px 0 40px; padding: 56px 24px; border: 1px solid rgba(162,89,255,.3); border-radius: 20px; background: radial-gradient(ellipse at top, rgba(124,58,237,.22), transparent 70%); }
.final .lead { margin-top: 12px; }

/* Footer */
.footer { display: flex; flex-wrap: wrap; gap: 20px 40px; align-items: center; justify-content: space-between; padding-top: 32px; padding-bottom: 40px; border-top: 1px solid var(--border); font-size: .72rem; color: var(--muted); }
.footer strong { display: block; color: var(--text); font-weight: 400; margin-bottom: 4px; }
.footer nav { display: flex; gap: 20px; flex-wrap: wrap; }
.footer a { padding: 8px 0; transition: color .2s; }
.footer a:hover { color: var(--text); }

@media (max-width: 820px) {
  .grid--3 { grid-template-columns: 1fr; }
  .product { grid-template-columns: 1fr; padding: 24px; gap: 24px; }
  .section { padding-top: 72px; }
}
@media (prefers-reduced-motion: reduce) { .btn { transition: none; } .hero-mark :deep(.mark-gem) { animation: none; } }
</style>
