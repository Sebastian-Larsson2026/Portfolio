---
layout: default
title: Sebastian Larsson
---

<style>
  body {
    margin: 0;
    background: #0b1120;
    color: #e8efff;
    font: 17px/1.65 system-ui, sans-serif;
  }
  body > header { display: none; }
  .container { width: min(90%, 980px); max-width: 980px; margin: auto; }
  #main_content { margin: 0; padding: 0; }
  .portfolio, .portfolio * { box-sizing: border-box; }
  .portfolio { padding-bottom: 3rem; }
  .portfolio a { color: #9abcff; text-shadow: none; }
  .portfolio nav {
    display: flex; align-items: center; justify-content: space-between;
    gap: 1rem; flex-wrap: wrap; padding: 1rem 0;
    border-bottom: 1px solid #2a3852;
  }
  .portfolio nav a { font-size: 1rem; }
  .portfolio .prompt, .portfolio .label {
    color: #90b5ff; font: 1rem/1.5 monospace;
  }
  .portfolio .hero {
    padding: clamp(3rem, 9vw, 6.5rem) 0;
    background-image: linear-gradient(#748eb312 1px, transparent 1px),
                      linear-gradient(90deg, #748eb312 1px, transparent 1px);
    background-size: 48px 48px;
  }
  .portfolio h1, .portfolio h2 {
    color: #edf3ff; font-family: system-ui, sans-serif;
    text-shadow: none; letter-spacing: -.035em;
  }
  .portfolio h1 {
    font-size: clamp(2.8rem, 8vw, 5.5rem);
    line-height: 1.05; margin: .35em 0;
  }
  .portfolio h2 { font-size: 1.5rem; margin: .4rem 0; }
  .portfolio p { max-width: 58ch; }
  .portfolio .button {
    display: inline-block; background: #a6c3ff; color: #101a30;
    border-radius: 8px; padding: .65rem 1.1rem;
    font-weight: 650; text-decoration: none; margin-top: .5rem;
  }
  .portfolio .card {
    border-left: 3px solid #709fff; padding: .5rem 1.3rem;
    margin-top: 2rem; background: #121d32;
  }
  .portfolio a:focus-visible { outline: 3px solid white; outline-offset: 4px; }
  @media (prefers-reduced-motion: no-preference) {
    .portfolio .prompt {
      display: inline-block; white-space: nowrap; overflow: hidden;
      width: 8ch; border-right: 2px solid;
      animation: typing .8s steps(8) both;
    }
    @keyframes typing { from { width: 0; } to { width: 8ch; } }
  }
  @media (prefers-reduced-motion: no-preference) {
  .portfolio .hero .prompt {
    display: inline-block;
    box-sizing: content-box;
    white-space: nowrap;
    overflow: hidden;
    border-right: 2px solid currentColor;
    animation: skriv-kommando 10s steps(8, end) infinite;
  }

  .portfolio .hero h1 {
    animation: visa-namn 10s ease-out infinite;
  }

  @keyframes skriv-kommando {
    0%       { width: 0; }
    8%, 100% { width: 8ch; }
  }

  @keyframes visa-namn {
    0%, 8%   { opacity: 0; transform: translateX(-14px); }
    16%, 96% { opacity: 1; transform: translateX(0); }
    100%     { opacity: 0; transform: translateX(0); }
  }
}
</style>

<div class="portfolio">
  <nav aria-label="Huvudmeny">
    <span class="label">~/sebastian</span>
    <a href="kurser.html">Kursöverblick</a>
  </nav>

  <section class="hero">
    <span class="prompt">$ whoami</span>
    <h1>Sebastian Larsson</h1>
    <p>Jag studerar till IT-säkerhetsspecialist på IT-Högskolan i Stockholm.
    Här samlar jag mina labbar inom Windows, Linux, Python och nätverk.
    Jag söker en LIA-plats där jag får arbeta med infrastruktur och säkerhet.</p>
    <a class="button" href="kurser.html">Utforska mina kurser</a>
  </section>

  <section class="card">
    <span class="label">Pågår nu / Nätverk</span>
    <h2>Hur hittar ett paket rätt väg?</h2>
    <p>Just nu lär jag mig läsa routingtabeller och förstå hur routrar
    väljer nästa steg på vägen till ett annat nätverk.</p>
  </section>
</div>
