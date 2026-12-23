<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#f5f2e9">
  <meta name="description" content="A playful, game-inspired personal portfolio.">
  <link rel="icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 64 64'%3E%3Crect x='5' y='5' width='54' height='54' rx='15' fill='%23c9ef81' stroke='%23202b29' stroke-width='5'/%3E%3Ctext x='32' y='43' text-anchor='middle' font-size='36' fill='%23202b29'%3E%E2%9C%A6%3C/text%3E%3C/svg%3E">
  <title>Your Name — Player Profile</title>
  <style>
    :root {
      color-scheme: light;
      --ink: #202b29;
      --muted: #64736d;
      --paper: #f5f2e9;
      --panel: #fffdf6;
      --line: #d9dfd2;
      --green: #c9ef81;
      --green-dark: #50773d;
      --orange: #ff9a69;
      --blue: #a9d8e6;
      --shadow: 0 12px 0 rgba(32, 43, 41, .08);
      font-family: "Trebuchet MS", "Segoe UI", sans-serif;
    }

    * { box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      margin: 0;
      min-width: 320px;
      color: var(--ink);
      background:
        radial-gradient(circle at 8% 12%, rgba(201, 239, 129, .23), transparent 19rem),
        radial-gradient(circle at 92% 38%, rgba(169, 216, 230, .28), transparent 23rem),
        var(--paper);
    }

    button, a { font: inherit; }
    a { color: inherit; }
    button:focus-visible, a:focus-visible {
      outline: 3px solid #e37243;
      outline-offset: 4px;
    }

    .page { width: min(1120px, calc(100% - 40px)); margin: 0 auto; }

    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      min-height: 76px;
      gap: 20px;
    }

    .brand {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      text-decoration: none;
      font-weight: 900;
      letter-spacing: -.04em;
    }

    .brand-mark {
      display: grid;
      place-items: center;
      width: 34px;
      height: 34px;
      border: 2px solid var(--ink);
      border-radius: 11px;
      background: var(--green);
      box-shadow: 3px 3px 0 var(--ink);
      transform: rotate(-5deg);
    }

    .top-link {
      color: var(--muted);
      font-size: .9rem;
      font-weight: 800;
      text-decoration-thickness: 2px;
      text-underline-offset: 4px;
    }

    .hero {
      position: relative;
      display: grid;
      grid-template-columns: 1.08fr .92fr;
      align-items: center;
      gap: 36px;
      min-height: 550px;
      padding: 48px 0 58px;
    }

    .eyebrow, .section-kicker {
      margin: 0 0 14px;
      color: var(--green-dark);
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: .76rem;
      font-weight: 900;
      letter-spacing: .13em;
      text-transform: uppercase;
    }

    h1, h2, h3, p { margin-top: 0; }

    h1 {
      max-width: 640px;
      margin-bottom: 20px;
      font-size: clamp(3rem, 7vw, 5.7rem);
      line-height: .96;
      letter-spacing: -.075em;
    }

    h1 .highlight {
      position: relative;
      display: inline-block;
      z-index: 0;
      white-space: nowrap;
    }

    h1 .highlight::after {
      position: absolute;
      z-index: -1;
      right: -3px;
      bottom: 3px;
      left: -3px;
      height: .3em;
      border-radius: 5px;
      background: var(--green);
      content: "";
      transform: rotate(-1deg);
    }

    .intro {
      max-width: 490px;
      margin-bottom: 27px;
      color: var(--muted);
      font-size: clamp(1rem, 1.8vw, 1.16rem);
      line-height: 1.7;
    }

    .hero-actions { display: flex; flex-wrap: wrap; align-items: center; gap: 14px; }

    .button {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 9px;
      min-height: 48px;
      padding: 0 19px;
      border: 2px solid var(--ink);
      border-radius: 14px;
      background: var(--green);
      box-shadow: 4px 4px 0 var(--ink);
      color: var(--ink);
      font-weight: 900;
      text-decoration: none;
      transition: transform .15s ease, box-shadow .15s ease;
    }

    .button:hover { box-shadow: 2px 2px 0 var(--ink); transform: translate(2px, 2px); }
    .button.secondary { background: var(--panel); }

    .helper {
      color: var(--muted);
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: .76rem;
    }

    .profile-card {
      position: relative;
      max-width: 420px;
      justify-self: end;
      width: 100%;
      padding: 18px;
      border: 2px solid var(--ink);
      border-radius: 24px;
      background: var(--panel);
      box-shadow: 8px 8px 0 var(--ink);
      transform: rotate(1.3deg);
    }

    .card-top, .card-bottom {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .card-top {
      padding: 0 3px 14px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: .72rem;
      font-weight: 900;
      letter-spacing: .07em;
      text-transform: uppercase;
    }

    .online { display: inline-flex; align-items: center; gap: 7px; color: var(--green-dark); }
    .online::before { width: 8px; height: 8px; border-radius: 50%; background: #71b957; content: ""; }

    .avatar-scene {
      position: relative;
      display: grid;
      min-height: 260px;
      overflow: hidden;
      place-items: center;
      border: 2px solid var(--ink);
      border-radius: 16px;
      background:
        linear-gradient(180deg, transparent 70%, rgba(32, 43, 41, .06) 70%),
        repeating-linear-gradient(90deg, transparent 0 38px, rgba(32, 43, 41, .035) 39px 40px),
        #dff0dc;
    }

    .sun {
      position: absolute;
      top: 24px;
      right: 34px;
      width: 49px;
      height: 49px;
      border: 2px solid var(--ink);
      border-radius: 50%;
      background: #ffd475;
      box-shadow: 3px 3px 0 var(--ink);
    }

    .cloud {
      position: absolute;
      top: 56px;
      left: 36px;
      width: 63px;
      height: 17px;
      border: 2px solid var(--ink);
      border-radius: 20px;
      background: #fffdf6;
    }

    .cloud::before, .cloud::after {
      position: absolute;
      bottom: 3px;
      border: 2px solid var(--ink);
      border-bottom: 0;
      border-radius: 50% 50% 0 0;
      background: #fffdf6;
      content: "";
    }

    .cloud::before { left: 9px; width: 19px; height: 15px; }
    .cloud::after { left: 26px; width: 22px; height: 22px; }

    .avatar {
      position: relative;
      z-index: 1;
      display: grid;
      width: 142px;
      height: 142px;
      place-items: center;
      border: 3px solid var(--ink);
      border-radius: 35% 35% 42% 42%;
      background: var(--orange);
      box-shadow: 7px 7px 0 rgba(32, 43, 41, .2);
      font-size: 4.7rem;
      transform: rotate(-4deg);
    }

    .avatar::after {
      position: absolute;
      right: -24px;
      bottom: -7px;
      width: 42px;
      height: 42px;
      border: 2px solid var(--ink);
      border-radius: 14px;
      background: var(--blue);
      content: "✦";
      display: grid;
      place-items: center;
      font-size: 1.45rem;
      transform: rotate(10deg);
    }

    .floating-tag {
      position: absolute;
      z-index: 2;
      right: 21px;
      bottom: 28px;
      padding: 9px 12px;
      border: 2px solid var(--ink);
      border-radius: 12px;
      background: #fffdf6;
      box-shadow: 3px 3px 0 var(--ink);
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: .72rem;
      font-weight: 900;
      transform: rotate(3deg);
    }

    .card-bottom { padding: 15px 3px 0; }
    .player-name { margin: 0; font-size: 1.13rem; font-weight: 900; }
    .player-class { margin: 4px 0 0; color: var(--muted); font-size: .86rem; }
    .level-badge {
      padding: 7px 10px;
      border: 1px solid var(--line);
      border-radius: 10px;
      background: #f7f8ef;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: .72rem;
      font-weight: 900;
      white-space: nowrap;
    }

    .spark {
      position: absolute;
      color: #e88750;
      font-size: 1.5rem;
      animation: bob 2.8s ease-in-out infinite;
    }
    .spark.one { top: 34px; right: 0; }
    .spark.two { bottom: 38px; left: 2px; animation-delay: .6s; }
    @keyframes bob { 50% { transform: translateY(-8px) rotate(10deg); } }

    .status-strip {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      margin: 4px 0 82px;
      padding: 14px 18px;
      border: 1.5px dashed #a9b5a6;
      border-radius: 16px;
      color: var(--muted);
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: .77rem;
    }
    .status-strip strong { color: var(--ink); }
    .status-left { display: flex; flex-wrap: wrap; gap: 10px 24px; }

    section.content-section { padding: 0 0 86px; scroll-margin-top: 24px; }

    .section-heading {
      display: flex;
      align-items: end;
      justify-content: space-between;
      gap: 24px;
      margin-bottom: 25px;
    }

    .section-heading h2 {
      margin: 0;
      font-size: clamp(2rem, 4vw, 3rem);
      letter-spacing: -.06em;
    }
    .section-note { margin: 0 0 4px; color: var(--muted); font-size: .9rem; }

    .quest-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 16px; }

    .quest-card {
      display: flex;
      min-height: 218px;
      flex-direction: column;
      padding: 19px;
      border: 2px solid var(--ink);
      border-radius: 19px;
      background: var(--panel);
      box-shadow: var(--shadow);
      text-decoration: none;
      transition: transform .18s ease, box-shadow .18s ease;
    }
    .quest-card:hover { box-shadow: 4px 4px 0 rgba(32, 43, 41, .18); transform: translateY(-4px); }
    .quest-card:nth-child(2) { background: #edf6e3; }
    .quest-card:nth-child(3) { background: #fff0e7; }
    .quest-icon {
      display: grid;
      width: 44px;
      height: 44px;
      margin-bottom: 17px;
      place-items: center;
      border: 1.5px solid var(--ink);
      border-radius: 13px;
      background: white;
      font-size: 1.3rem;
    }
    .quest-meta {
      display: flex;
      justify-content: space-between;
      margin-bottom: 9px;
      color: var(--muted);
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: .68rem;
      font-weight: 900;
      letter-spacing: .04em;
      text-transform: uppercase;
    }
    .quest-card h3 { margin-bottom: 7px; font-size: 1.2rem; letter-spacing: -.03em; }
    .quest-card p { margin-bottom: 15px; color: var(--muted); font-size: .88rem; line-height: 1.55; }
    .quest-arrow { margin-top: auto; font-size: .86rem; font-weight: 900; }

    .about-panel {
      display: grid;
      grid-template-columns: 1fr 1fr;
      overflow: hidden;
      border: 2px solid var(--ink);
      border-radius: 22px;
      background: var(--panel);
      box-shadow: var(--shadow);
    }
    .about-copy { padding: clamp(22px, 5vw, 40px); }
    .about-copy h3 { margin-bottom: 13px; font-size: 1.65rem; letter-spacing: -.05em; }
    .about-copy p { margin-bottom: 0; color: var(--muted); line-height: 1.75; }
    .stats {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 12px;
      align-content: center;
      padding: 24px;
      background: #eaf3e3;
    }
    .stat {
      min-height: 96px;
      padding: 15px;
      border: 1.5px solid rgba(32, 43, 41, .19);
      border-radius: 15px;
      background: rgba(255, 253, 246, .78);
    }
    .stat span { display: block; margin-bottom: 9px; color: var(--muted); font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: .68rem; font-weight: 900; text-transform: uppercase; }
    .stat strong { font-size: 1rem; }

    .contact-card {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 25px;
      padding: clamp(22px, 5vw, 38px);
      border: 2px solid var(--ink);
      border-radius: 22px;
      background: #dff0f2;
      box-shadow: var(--shadow);
    }
    .contact-card h2 { margin-bottom: 8px; font-size: clamp(1.8rem, 4vw, 2.6rem); letter-spacing: -.06em; }
    .contact-card p { margin-bottom: 0; color: var(--muted); }
    .contact-actions { display: flex; flex-wrap: wrap; gap: 12px; }

    footer {
      display: flex;
      justify-content: space-between;
      gap: 15px;
      padding: 23px 0 32px;
      border-top: 1px solid var(--line);
      color: var(--muted);
      font-size: .79rem;
    }
    footer p { margin: 0; }

    .toast {
      position: fixed;
      z-index: 10;
      right: 20px;
      bottom: 20px;
      max-width: calc(100% - 40px);
      padding: 13px 17px;
      border: 2px solid var(--ink);
      border-radius: 13px;
      background: var(--green);
      box-shadow: 4px 4px 0 var(--ink);
      font-size: .9rem;
      font-weight: 900;
      opacity: 0;
      pointer-events: none;
      transform: translateY(12px);
      transition: opacity .2s ease, transform .2s ease;
    }
    .toast.visible { opacity: 1; transform: translateY(0); }

    @media (max-width: 760px) {
      .hero { grid-template-columns: 1fr; gap: 34px; padding-top: 38px; }
      .profile-card { justify-self: center; max-width: 440px; }
      .spark.one { right: 8%; }
      .spark.two { left: 8%; }
      .quest-grid { grid-template-columns: 1fr; }
      .quest-card { min-height: 190px; }
      .about-panel { grid-template-columns: 1fr; }
      .stats { padding: 18px; }
      .status-strip { align-items: flex-start; flex-direction: column; }
      .section-heading { align-items: flex-start; flex-direction: column; gap: 8px; }
      .contact-card { align-items: flex-start; flex-direction: column; }
    }

    @media (max-width: 420px) {
      .page { width: min(100% - 28px, 1120px); }
      .topbar { min-height: 66px; }
      .top-link { font-size: .8rem; }
      h1 { font-size: clamp(2.75rem, 14vw, 4rem); }
      .hero { min-height: auto; }
      .avatar-scene { min-height: 225px; }
      .avatar { width: 122px; height: 122px; font-size: 4rem; }
      .status-strip { margin-bottom: 62px; }
      .stats { grid-template-columns: 1fr 1fr; }
      footer { flex-direction: column; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        scroll-behavior: auto !important;
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        transition-duration: .01ms !important;
      }
    }
  </style>
</head>
<body>
  <header class="page topbar">
    <a class="brand" href="#" aria-label="Your Name home">
      <span class="brand-mark" aria-hidden="true">✦</span>
      <span>PLAYER PROFILE</span>
    </a>
    <a class="top-link" href="#quests">Explore the map ↓</a>
  </header>

  <main>
    <section class="page hero" aria-labelledby="hero-title">
      <div>
        <p class="eyebrow">Hey there, player one <span aria-hidden="true">✷</span></p>
        <h1 id="hero-title">I'm <span class="highlight">Your Name</span>.<br>Let's play.</h1>
        <p class="intro">Curious human, creative problem-solver, and enthusiastic side-quest taker. This is my little corner of the internet — part introduction, part adventure map.</p>
        <div class="hero-actions">
          <a class="button" href="#quests">Start the tour <span aria-hidden="true">↗</span></a>
          <a class="button secondary" href="#about">Meet the player</a>
        </div>
      </div>

      <div class="profile-card" aria-label="Player profile card">
        <div class="card-top">
          <span>Character card</span>
          <span class="online">online</span>
        </div>
        <div class="avatar-scene">
          <span class="sun" aria-hidden="true"></span>
          <span class="cloud" aria-hidden="true"></span>
          <div class="avatar" aria-hidden="true">🧑‍🚀</div>
          <span class="floating-tag">✦ ready for anything</span>
        </div>
        <div class="card-bottom">
          <div>
            <p class="player-name">Your Name</p>
            <p class="player-class">Curious Creator · Level 01</p>
          </div>
          <span class="level-badge">XP 100</span>
        </div>
        <span class="spark one" aria-hidden="true">✦</span>
        <span class="spark two" aria-hidden="true">✧</span>
      </div>
    </section>

    <div class="page status-strip" aria-label="Player status">
      <div class="status-left">
        <span><strong>Current quest:</strong> figuring it out</span>
        <span><strong>Party status:</strong> open to good people</span>
      </div>
      <span>✦ always gaining XP</span>
    </div>

    <section class="page content-section" id="quests" aria-labelledby="quests-title">
      <div class="section-heading">
        <div>
          <p class="section-kicker">Choose your path</p>
          <h2 id="quests-title">The quest board</h2>
        </div>
        <p class="section-note">Pick a portal to learn a little more about me.</p>
      </div>
      <div class="quest-grid">
        <a class="quest-card" href="#about">
          <span class="quest-icon" aria-hidden="true">🗺️</span>
          <span class="quest-meta"><span>Main story</span><span>01</span></span>
          <h3>My origin story</h3>
          <p>A quick snapshot of who I am and what makes me tick.</p>
          <span class="quest-arrow">Enter the level →</span>
        </a>
        <a class="quest-card" href="#skills">
          <span class="quest-icon" aria-hidden="true">🧰</span>
          <span class="quest-meta"><span>Inventory</span><span>02</span></span>
          <h3>My toolkit</h3>
          <p>Favorite skills, useful powers, and things I'm learning.</p>
          <span class="quest-arrow">Check my stats →</span>
        </a>
        <a class="quest-card" href="#contact">
          <span class="quest-icon" aria-hidden="true">💌</span>
          <span class="quest-meta"><span>Bonus level</span><span>03</span></span>
          <h3>Say hello</h3>
          <p>Every great adventure starts with a friendly message.</p>
          <span class="quest-arrow">Send a signal →</span>
        </a>
      </div>
    </section>

    <section class="page content-section" id="about" aria-labelledby="about-title">
      <div class="section-heading">
        <div>
          <p class="section-kicker">Level 01 · Player bio</p>
          <h2 id="about-title">A little about me</h2>
        </div>
        <p class="section-note">The lore, in a nutshell.</p>
      </div>
      <div class="about-panel">
        <div class="about-copy">
          <h3>Currently exploring the world.</h3>
          <p>I'm someone who loves learning new things, making ideas real, and finding the fun in everyday life. When I'm not busy with a project, you might find me collecting playlists, trying a new hobby, or planning a trip that starts with “what if?”</p>
        </div>
        <div class="stats" id="skills" aria-label="Player stats and skills">
          <div class="stat"><span>Creative energy</span><strong>★★★★★</strong></div>
          <div class="stat"><span>Curiosity</span><strong>MAXED OUT</strong></div>
          <div class="stat"><span>Current skill</span><strong>Learning as I go</strong></div>
          <div class="stat"><span>Favorite quest</span><strong>Making cool stuff</strong></div>
        </div>
      </div>
    </section>

    <section class="page content-section" id="contact" aria-labelledby="contact-title">
      <div class="contact-card">
        <div>
          <p class="section-kicker">End of demo · Your turn</p>
          <h2 id="contact-title">Got a quest for me?</h2>
          <p>Swap in your email or social link and let people reach you.</p>
        </div>
        <div class="contact-actions">
          <a class="button" href="mailto:hello@example.com?subject=Let%27s%20team%20up">Let's team up <span aria-hidden="true">↗</span></a>
          <button class="button secondary" id="surprise-button" type="button">Surprise me ✨</button>
        </div>
      </div>
    </section>
  </main>

  <footer class="page">
    <p>© <span id="year"></span> Your Name · Made with curiosity and a little XP.</p>
    <p>Thanks for stopping by, traveler ✦</p>
  </footer>

  <div class="toast" id="toast" role="status" aria-live="polite"></div>
  <script>
    const toast = document.querySelector("#toast");
    const surpriseButton = document.querySelector("#surprise-button");
    const year = document.querySelector("#year");
    const surprises = [
      "Achievement unlocked: you found the secret button! ✨",
      "Side quest accepted: have a lovely day 🌱",
      "You gained +10 friendship points. Thanks for visiting! 💛"
    ];
    let toastTimer;

    year.textContent = new Date().getFullYear();

    surpriseButton.addEventListener("click", () => {
      toast.textContent = surprises[Math.floor(Math.random() * surprises.length)];
      toast.classList.add("visible");
      window.clearTimeout(toastTimer);
      toastTimer = window.setTimeout(() => toast.classList.remove("visible"), 2800);
    });
  </script>
</body>
</html>

