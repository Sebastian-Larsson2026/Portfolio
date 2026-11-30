---
layout: null
title: Sebastian Larsson | IT-säkerhet
linkedin: "linkedin.com/in/sebastian-l-070984383"
---
<!doctype html>
<html lang="sv">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#09111c">
  <meta name="description" content="Sebastian Larsson studerar till IT-säkerhetsspecialist i Stockholm. Här visar han sina labbar inom Windows, Linux, Python och nätverk.">
  <title>{{ page.title }}</title>

  <style>
    :root {
      color-scheme: dark;
      --bakgrund: #09111c;
      --panel: #101a26;
      --text: #f7f3eb;
      --is: #a9ddfa;
      --linje: #405564;
      --gul: #ffba43;
      --mono: ui-monospace, Consolas, monospace;
      --serif: Georgia, "Times New Roman", serif;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      background: var(--bakgrund);
      color: var(--text);
      font: 1.12rem/1.55 var(--serif);
    }

    .ram {
      width: min(91%, 1240px);
      margin-inline: auto;
    }

    a { color: inherit; text-underline-offset: .28em; }
    a:hover { color: var(--is); }
    a:focus-visible { outline: 2px solid var(--gul); outline-offset: 6px; }

    .meny, .menylankar, .kursrad {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 1.5rem;
    }

    .meny {
      padding-block: 1.15rem;
      border-bottom: 1px solid var(--linje);
    }

    .signatur, .etikett, .terminal, .resultat {
      font-family: var(--mono);
    }

    .signatur, .etikett {
      font-size: .79rem;
      letter-spacing: .16em;
      text-transform: uppercase;
    }

    .meny a, .kursrad a { text-decoration: none; }
    .meny a:hover, .kursrad a:hover { text-decoration: underline; }

    .intro, .projekt {
      display: grid;
      align-items: center;
      gap: clamp(2rem, 5vw, 5rem);
    }

    .intro {
      grid-template-columns: 1fr 1.05fr;
      padding-block: clamp(3rem, 7vw, 6rem);
    }

    .terminal {
      display: block;
      width: max-content;
      color: var(--is);
      font-size: 1.1rem;
      line-height: 1.3;
    }

    h1 {
      margin: .22em 0;
      font: bold clamp(3.8rem, 8.3vw, 7.5rem)/.93 var(--serif);
      letter-spacing: -.055em;
    }

    h1 span { display: block; color: var(--is); }

    .presentation {
      max-width: 39ch;
      margin: 1.3rem 0;
      font-size: clamp(1.15rem, 1.8vw, 1.5rem);
      line-height: 1.4;
    }

    .lia { font-size: 1rem; margin: 1.5rem 0 0; }

    .lia::before {
      content: "";
      display: inline-block;
      width: .6rem;
      height: .6rem;
      border-radius: 50%;
      margin-right: .65rem;
      background: var(--gul);
    }

    .ritning { display: block; width: 100%; height: auto; }
    .ritning text { fill: var(--is); font: 13px var(--mono); letter-spacing: 2px; }
    .signal { opacity: 0; }

    .projektband {
      background: var(--panel);
      border-block: 1px solid var(--linje);
    }

    .projekt {
      grid-template-columns: 1.15fr 1fr;
      padding-block: clamp(2.2rem, 4vw, 4rem);
    }

    .etikett { color: var(--is); margin: 0 0 .85rem; }

    h2 {
      margin: 0 0 .55rem;
      font: bold clamp(2rem, 4vw, 3.8rem)/1.07 var(--serif);
      letter-spacing: -.045em;
    }

    .projekttext { margin: 0; max-width: 49ch; }
    .test { border-left: 1px solid var(--linje); padding-left: 2rem; }
    .resultat { margin: 0; font-size: clamp(.85rem, 1.4vw, 1.05rem); }

    .resultat div {
      display: flex;
      justify-content: space-between;
      gap: .75rem;
      padding: .8rem 0;
      border-bottom: 1px solid var(--linje);
    }

    .resultat dd { margin: 0; }
    .markering { color: var(--gul); }

    .kursrad { padding-block: 1.7rem; }
    .kursrad .etikett { margin: 0; }
    .pil { color: var(--gul); }

    @media (prefers-reduced-motion: no-preference) {
      .terminal {
        box-sizing: content-box;
        white-space: nowrap;
        overflow: hidden;
        border-right: 2px solid var(--is);
        animation: skriv 10s steps(8, end) infinite;
      }

      h1 { animation: namn 10s ease-out infinite; }

      .signal {
        offset-path: path("M 422 237 C 422 286 389 294 349 294 H 244 C 206 294 192 280 192 249");
        animation: paket 10s linear infinite;
      }

      @keyframes skriv {
        0% { width: 0; }
        8%, 100% { width: 8ch; }
      }

      @keyframes namn {
        0%, 8% { opacity: 0; transform: translateX(-14px); }
        16%, 96% { opacity: 1; transform: translateX(0); }
        100% { opacity: 0; }
      }

      @keyframes paket {
        0%, 17% { opacity: 0; offset-distance: 0%; }
        19% { opacity: 1; offset-distance: 0%; }
        40% { opacity: 1; offset-distance: 100%; }
        43%, 100% { opacity: 0; offset-distance: 100%; }
      }
    }

    @media (max-width: 720px) {
      .intro, .projekt { grid-template-columns: 1fr; }
      .intro { padding-block: 2.8rem 1.4rem; gap: .75rem; }
      .ritning { max-width: 460px; margin-inline: auto; }
      .projekt { gap: 1.5rem; }
      .test { border-left: 0; padding-left: 0; }
      .meny, .menylankar, .kursrad { gap: .85rem; flex-wrap: wrap; }
      .menylankar { font-size: 1rem; }
      .signatur, .etikett { font-size: .71rem; }
    }
  </style>
</head>
<body>
  <header class="ram">
    <nav class="meny" aria-label="Huvudmeny">
      <a class="signatur" href="./" aria-label="Sebastian Larsson, startsida">SL / Portfolio</a>
      <div class="menylankar">
        <a href="kurser.html">Kursöverblick</a>
        {% if page.linkedin and page.linkedin != "" %}
        <a href="{{ page.linkedin | escape }}">LinkedIn ↗</a>
        {% else %}
        <a href="https://github.com/Sebastian-Larsson2026">GitHub ↗</a>
        {% endif %}
      </div>
    </nav>
  </header>

  <main>
    <section class="ram intro" aria-labelledby="namn">
      <div>
        <span class="terminal" aria-hidden="true">$ whoami</span>
        <h1 id="namn">Sebastian <span>Larsson.</span></h1>
        <p class="presentation">Jag studerar till IT-säkerhetsspecialist på IT-Högskolan i Stockholm. Här visar jag vad jag bygger, testar och lär mig.</p>
        <p class="lia">Söker LIA inom infrastruktur och säkerhet</p>
      </div>

      <svg class="ritning" viewBox="0 0 560 335" role="img" aria-labelledby="ritning-titel" xmlns="http://www.w3.org/2000/svg">
        <title id="ritning-titel">Nordkap-labben: Ubuntu ansluter till filservern på Windows för att testa åtkomst.</title>
        <defs>
          <pattern id="punkter" width="13" height="13" patternUnits="userSpaceOnUse">
            <circle cx="2" cy="2" r="1" fill="#466171"/>
          </pattern>
          <g id="server" stroke="#abd8eb" stroke-width="1.4" stroke-linejoin="round">
            <path d="M0 29 60 0 118 26 58 56Z" fill="#192b3a"/>
            <path d="M0 29 58 56V198L0 169Z" fill="#101d2b"/>
            <path d="M58 56 118 26V167L58 198Z" fill="#152535"/>
            <g fill="#09121d">
              <path d="m66 65 44-21v16L66 81Z"/>
              <path d="m66 91 44-21v16l-44 21Z"/>
              <path d="m66 117 44-21v16l-44 21Z"/>
            </g>
            <g stroke="#66879a">
              <path d="m12 60 33 16m-33-9 33 16m-33-9 33 16"/>
              <path d="m12 131 23 11m-23-4 23 11"/>
            </g>
            <path d="m99 138 8-4v7l-8 4Z" fill="#ffba43" stroke="none"/>
          </g>
        </defs>

        <path d="M17 250 300 181 552 260 316 329Z" fill="url(#punkter)" opacity=".55"/>
        <g fill="none" stroke="#536f81" stroke-width="1.2">
          <path d="m62 232 101-49 100 46-100 49Z"/>
          <path d="m342 227 72-36 81 36-77 38Z"/>
        </g>

        <use href="#server" transform="translate(95 49)"/>
        <use href="#server" transform="translate(375 112) scale(.72)"/>

        <g fill="none" stroke="#a9ddfa" stroke-width="1.4">
          <path d="M 422 237 C 422 286 389 294 349 294 H 244 C 206 294 192 280 192 249"/>
          <path d="m297 289-7 5 7 5"/>
          <path d="m150 65 29-34h79"/>
          <path d="m418 125 29-43h63"/>
        </g>
        <text x="179" y="23">WINDOWS SERVER</text>
        <text x="448" y="74">UBUNTU</text>
        <circle class="signal" r="4" fill="#ffba43"/>
      </svg>
    </section>

    <section class="projektband" aria-labelledby="projekt-titel">
      <div class="ram projekt">
        <div>
          <p class="etikett">01 / Utvalt kursprojekt</p>
          <h2 id="projekt-titel">Vem får öppna mappen?</h2>
          <p class="projekttext">I kursprojektet Nordkap Konsult AB satte jag upp en filserver i Windows. Från Ubuntu testade jag samma delade mapp med två olika konton för att kontrollera att behörigheterna fungerade.</p>
        </div>
        <div class="test">
          <p class="etikett">Åtkomsttest / Resultat</p>
          <dl class="resultat">
            <div>
              <dt>Ekonomikonto</dt>
              <dd>Tillåten <span class="markering" aria-hidden="true">✓</span></dd>
            </div>
            <div>
              <dt>Konsultkonto</dt>
              <dd>Nekad <span class="markering" aria-hidden="true">×</span></dd>
            </div>
          </dl>
        </div>
      </div>
    </section>

    <div class="ram kursrad">
      <p class="etikett">02 / Pågående kurs</p>
      <a href="kurser.html">Nätverk och routing <span class="pil">→</span></a>
    </div>
  </main>
</body>
</html>
