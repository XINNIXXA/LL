FOR MY BABY <3
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>For Lynna 🤍</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;1,300;1,400&family=Montserrat:wght@200;300;400&display=swap" rel="stylesheet">
<style>
  :root {
    --cream: #fdf6ee;
    --rose: #c9736a;
    --blush: #e8b4b0;
    --gold: #c9a96e;
    --deep: #2a1a1a;
    --soft: #f5e6e0;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    background: var(--deep);
    color: var(--cream);
    font-family: 'Cormorant Garamond', serif;
    overflow-x: hidden;
    cursor: none;
  }

  /* Custom cursor */
  .cursor {
    position: fixed;
    width: 12px;
    height: 12px;
    background: var(--blush);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9999;
    transform: translate(-50%, -50%);
    transition: transform 0.1s ease, width 0.3s ease, height 0.3s ease, opacity 0.3s ease;
    mix-blend-mode: screen;
  }
  .cursor-trail {
    position: fixed;
    width: 40px;
    height: 40px;
    border: 1px solid rgba(201,115,106,0.3);
    border-radius: 50%;
    pointer-events: none;
    z-index: 9998;
    transform: translate(-50%, -50%);
    transition: all 0.15s ease;
  }

  /* Floating petals */
  .petal {
    position: fixed;
    pointer-events: none;
    font-size: 1.2rem;
    animation: petalFall linear infinite;
    opacity: 0;
    z-index: 1;
  }

  @keyframes petalFall {
    0%   { transform: translateY(-60px) rotate(0deg) translateX(0px); opacity: 0; }
    10%  { opacity: 0.6; }
    90%  { opacity: 0.3; }
    100% { transform: translateY(110vh) rotate(720deg) translateX(80px); opacity: 0; }
  }

  /* INTRO SCREEN */
  #intro {
    position: fixed;
    inset: 0;
    background: var(--deep);
    z-index: 100;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    transition: opacity 1.2s ease, transform 1.2s ease;
  }
  #intro.hidden {
    opacity: 0;
    transform: scale(1.05);
    pointer-events: none;
  }

  .intro-name {
    font-size: clamp(4rem, 12vw, 9rem);
    font-weight: 300;
    letter-spacing: 0.2em;
    color: var(--cream);
    animation: fadeUp 1.8s ease forwards;
    opacity: 0;
  }
  .intro-sub {
    font-size: clamp(0.9rem, 2vw, 1.1rem);
    font-family: 'Montserrat', sans-serif;
    font-weight: 200;
    letter-spacing: 0.5em;
    color: var(--blush);
    margin-top: 1rem;
    text-transform: uppercase;
    animation: fadeUp 1.8s 0.4s ease forwards;
    opacity: 0;
  }
  .intro-btn {
    margin-top: 3rem;
    padding: 0.8rem 2.5rem;
    border: 1px solid var(--gold);
    background: transparent;
    color: var(--gold);
    font-family: 'Montserrat', sans-serif;
    font-size: 0.75rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    cursor: pointer;
    animation: fadeUp 1.8s 0.8s ease forwards;
    opacity: 0;
    transition: background 0.4s, color 0.4s;
  }
  .intro-btn:hover {
    background: var(--gold);
    color: var(--deep);
  }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(30px); }
    to   { opacity: 1; transform: translateY(0); }
  }

  /* MAIN SITE */
  #site {
    opacity: 0;
    transition: opacity 1.2s ease 0.5s;
    pointer-events: none;
  }
  #site.visible {
    opacity: 1;
    pointer-events: all;
  }

  /* HERO */
  .hero {
    min-height: 100vh;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
    overflow: hidden;
    padding: 2rem;
    text-align: center;
  }

  .hero::before {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(ellipse at 50% 60%, rgba(201,115,106,0.12) 0%, transparent 70%),
                radial-gradient(ellipse at 20% 30%, rgba(201,169,110,0.08) 0%, transparent 60%);
    pointer-events: none;
  }

  .hero-eyebrow {
    font-family: 'Montserrat', sans-serif;
    font-weight: 200;
    font-size: 0.7rem;
    letter-spacing: 0.6em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 2rem;
    animation: fadeUp 1s 0.2s both;
  }

  .hero-title {
    font-size: clamp(2.5rem, 8vw, 6.5rem);
    font-weight: 300;
    font-style: italic;
    line-height: 1.1;
    color: var(--cream);
    animation: fadeUp 1s 0.4s both;
    max-width: 800px;
  }

  .hero-title span {
    color: var(--blush);
    font-style: normal;
  }

  .hero-sub {
    margin-top: 2rem;
    font-size: clamp(1rem, 2vw, 1.3rem);
    font-weight: 300;
    color: rgba(253,246,238,0.6);
    max-width: 500px;
    line-height: 1.8;
    animation: fadeUp 1s 0.6s both;
  }

  .scroll-hint {
    margin-top: 4rem;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.5rem;
    animation: fadeUp 1s 1.2s both;
    color: rgba(253,246,238,0.35);
    font-family: 'Montserrat', sans-serif;
    font-size: 0.65rem;
    letter-spacing: 0.4em;
    text-transform: uppercase;
  }
  .scroll-line {
    width: 1px;
    height: 50px;
    background: linear-gradient(to bottom, var(--gold), transparent);
    animation: scrollPulse 2s ease infinite;
  }
  @keyframes scrollPulse {
    0%, 100% { opacity: 0.3; }
    50% { opacity: 1; }
  }

  /* SECTIONS */
  section {
    padding: 6rem 2rem;
    max-width: 900px;
    margin: 0 auto;
  }

  .section-label {
    font-family: 'Montserrat', sans-serif;
    font-size: 0.65rem;
    letter-spacing: 0.5em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1.5rem;
    opacity: 0;
    transform: translateY(20px);
    transition: all 0.8s ease;
  }
  .section-label.revealed { opacity: 1; transform: translateY(0); }

  .section-title {
    font-size: clamp(2rem, 5vw, 3.5rem);
    font-weight: 300;
    font-style: italic;
    line-height: 1.2;
    color: var(--cream);
    margin-bottom: 1.5rem;
    opacity: 0;
    transform: translateY(25px);
    transition: all 0.8s 0.1s ease;
  }
  .section-title.revealed { opacity: 1; transform: translateY(0); }

  .section-body {
    font-size: clamp(1rem, 2vw, 1.15rem);
    line-height: 2;
    color: rgba(253,246,238,0.65);
    font-weight: 300;
    opacity: 0;
    transform: translateY(25px);
    transition: all 0.8s 0.2s ease;
  }
  .section-body.revealed { opacity: 1; transform: translateY(0); }

  .divider {
    width: 60px;
    height: 1px;
    background: linear-gradient(to right, transparent, var(--gold), transparent);
    margin: 5rem auto;
  }

  /* QUIZ */
  #quiz-section {
    padding: 6rem 2rem;
    text-align: center;
  }
  .quiz-container {
    max-width: 700px;
    margin: 0 auto;
  }

  .progress-bar-wrap {
    height: 2px;
    background: rgba(255,255,255,0.08);
    border-radius: 99px;
    margin-bottom: 3rem;
    overflow: hidden;
  }
  .progress-bar {
    height: 100%;
    background: linear-gradient(to right, var(--rose), var(--gold));
    border-radius: 99px;
    transition: width 0.6s cubic-bezier(0.4,0,0.2,1);
    width: 0%;
  }

  .q-number {
    font-family: 'Montserrat', sans-serif;
    font-size: 0.65rem;
    letter-spacing: 0.5em;
    text-transform: uppercase;
    color: var(--gold);
    margin-bottom: 1rem;
  }

  .q-text {
    font-size: clamp(1.4rem, 4vw, 2.2rem);
    font-style: italic;
    font-weight: 300;
    line-height: 1.4;
    color: var(--cream);
    margin-bottom: 2.5rem;
    min-height: 80px;
  }

  .q-input {
    width: 100%;
    background: transparent;
    border: none;
    border-bottom: 1px solid rgba(201,169,110,0.35);
    color: var(--cream);
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.3rem;
    font-style: italic;
    padding: 0.8rem 0;
    text-align: center;
    outline: none;
    transition: border-color 0.3s;
    letter-spacing: 0.05em;
  }
  .q-input:focus { border-color: var(--gold); }
  .q-input::placeholder { color: rgba(253,246,238,0.2); }

  .q-hint {
    margin-top: 0.6rem;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.65rem;
    letter-spacing: 0.2em;
    color: rgba(253,246,238,0.2);
    text-transform: uppercase;
  }

  .q-btn {
    margin-top: 2.5rem;
    padding: 0.9rem 3rem;
    border: 1px solid var(--rose);
    background: transparent;
    color: var(--rose);
    font-family: 'Montserrat', sans-serif;
    font-size: 0.7rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    cursor: pointer;
    transition: background 0.4s, color 0.4s;
    display: inline-block;
  }
  .q-btn:hover {
    background: var(--rose);
    color: var(--cream);
  }

  .q-feedback {
    margin-top: 1rem;
    font-size: 1rem;
    min-height: 1.5rem;
    transition: all 0.3s;
    font-style: italic;
    letter-spacing: 0.05em;
  }
  .q-feedback.wrong { color: #e07070; }
  .q-feedback.right { color: var(--blush); }

  /* WRONG shake */
  @keyframes shake {
    0%,100% { transform: translateX(0); }
    25%  { transform: translateX(-8px); }
    75%  { transform: translateX(8px); }
  }
  .shake { animation: shake 0.35s ease; }

  /* FINAL SCREEN */
  #final {
    display: none;
    min-height: 100vh;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 4rem 2rem;
    position: relative;
  }
  #final.show { display: flex; }

  .final-heart {
    font-size: 4rem;
    animation: heartbeat 1.5s ease infinite;
    margin-bottom: 2rem;
  }
  @keyframes heartbeat {
    0%,100% { transform: scale(1); }
    15%     { transform: scale(1.2); }
    30%     { transform: scale(1); }
    45%     { transform: scale(1.15); }
    60%     { transform: scale(1); }
  }

  .final-title {
    font-size: clamp(2.5rem, 8vw, 6rem);
    font-weight: 300;
    font-style: italic;
    color: var(--cream);
    line-height: 1.1;
    margin-bottom: 1.5rem;
  }

  .final-body {
    font-size: clamp(1rem, 2vw, 1.2rem);
    color: rgba(253,246,238,0.65);
    max-width: 550px;
    line-height: 2;
    margin-bottom: 3rem;
  }

  .yes-no-wrap {
    display: flex;
    gap: 1.5rem;
    flex-wrap: wrap;
    justify-content: center;
  }

  .btn-yes {
    padding: 1rem 3.5rem;
    border: 1px solid var(--gold);
    background: var(--gold);
    color: var(--deep);
    font-family: 'Montserrat', sans-serif;
    font-size: 0.75rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    cursor: pointer;
    font-weight: 400;
    transition: transform 0.3s, box-shadow 0.3s;
  }
  .btn-yes:hover { transform: scale(1.05); box-shadow: 0 0 30px rgba(201,169,110,0.4); }

  .btn-no {
    padding: 1rem 2.5rem;
    border: 1px solid rgba(253,246,238,0.15);
    background: transparent;
    color: rgba(253,246,238,0.25);
    font-family: 'Montserrat', sans-serif;
    font-size: 0.65rem;
    letter-spacing: 0.35em;
    text-transform: uppercase;
    cursor: pointer;
    transition: all 0.2s;
    position: relative;
  }

  /* ANSWER SCREEN */
  #answer {
    display: none;
    min-height: 100vh;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    text-align: center;
    padding: 4rem 2rem;
  }
  #answer.show { display: flex; }

  .answer-title {
    font-size: clamp(3rem, 10vw, 8rem);
    font-weight: 300;
    font-style: italic;
    color: var(--blush);
    margin-bottom: 2rem;
    animation: fadeUp 1s both;
  }
  .answer-msg {
    font-size: clamp(1rem, 2.5vw, 1.4rem);
    color: rgba(253,246,238,0.7);
    max-width: 600px;
    line-height: 2;
    animation: fadeUp 1s 0.3s both;
  }
  .confetti-emoji {
    font-size: 3rem;
    animation: fadeUp 1s 0.6s both, float 3s ease-in-out infinite;
    margin-top: 2rem;
  }
  @keyframes float {
    0%,100% { transform: translateY(0); }
    50% { transform: translateY(-15px); }
  }

  /* FOOTER */
  footer {
    text-align: center;
    padding: 3rem 2rem;
    font-family: 'Montserrat', sans-serif;
    font-size: 0.6rem;
    letter-spacing: 0.4em;
    text-transform: uppercase;
    color: rgba(253,246,238,0.2);
  }
  footer span { color: var(--gold); }

  /* STARS BG */
  .stars {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 0;
    overflow: hidden;
  }
  .star {
    position: absolute;
    width: 2px;
    height: 2px;
    background: rgba(253,246,238,0.4);
    border-radius: 50%;
    animation: twinkle ease infinite;
  }
  @keyframes twinkle {
    0%,100% { opacity: 0.1; transform: scale(1); }
    50% { opacity: 0.8; transform: scale(1.5); }
  }

  /* Ornamental line */
  .ornament {
    display: flex;
    align-items: center;
    gap: 1rem;
    justify-content: center;
    margin: 1.5rem 0;
    opacity: 0.4;
    font-size: 0.8rem;
    letter-spacing: 0.5em;
    color: var(--gold);
  }
  .ornament::before, .ornament::after {
    content: '';
    flex: 1;
    height: 1px;
    background: var(--gold);
    max-width: 80px;
  }
</style>
</head>
<body>

<div class="stars" id="stars"></div>
<div class="cursor" id="cursor"></div>
<div class="cursor-trail" id="cursorTrail"></div>

<!-- Petals container -->
<div id="petals"></div>

<!-- INTRO -->
<div id="intro">
  <div class="intro-name">Lynna</div>
  <div class="intro-sub">A message from someone who means it</div>
  <button class="intro-btn" onclick="enterSite()">Open ✦</button>
</div>

<!-- MAIN SITE -->
<div id="site">

  <!-- HERO -->
  <div class="hero">
    <div class="hero-eyebrow">A question for the rest of forever</div>
    <h1 class="hero-title">
      Will you continue this life<br>
      <span>with me?</span>
    </h1>
    <p class="hero-sub">
      Before you answer — I want you to remember everything. Where we started. How we grew.
      Why I'm still here, asking.
    </p>
    <div class="scroll-hint">
      <div class="scroll-line"></div>
      scroll
    </div>
  </div>

  <!-- SECTION 1 -->
  <section>
    <div class="section-label reveal-el">Chapter One</div>
    <h2 class="section-title reveal-el">It started with a holy month.</h2>
    <p class="section-body reveal-el">
      Of all the moments in all the days of the year — you first heard my voice during Ramadan.
      A month of patience, of stillness, of something sacred in the air.
      Maybe it wasn't coincidence. Maybe the universe was setting a mood
      it knew we'd spend the rest of our lives trying to live up to.
    </p>
  </section>

  <div class="divider"></div>

  <!-- SECTION 2 -->
  <section>
    <div class="section-label reveal-el">Chapter Two</div>
    <h2 class="section-title reveal-el">Two strangers typing into the night.</h2>
    <p class="section-body reveal-el">
      Discord. Of all the places love could bloom — it chose pixels and server pings.
      We talked about everything and nothing, and somewhere between the late-night
      voice calls and the random texts, I realized I was looking forward to you
      more than anything else in my day.
    </p>
  </section>

  <div class="divider"></div>

  <!-- SECTION 3 -->
  <section>
    <div class="section-label reveal-el">About Him</div>
    <h2 class="section-title reveal-el">Twenty-one years and finally making sense.</h2>
    <p class="section-body reveal-el">
      I've been on this earth for 21 years. Spent most of them searching, restless,
      wondering what it all meant. And then you happened — and everything clicked.
      I don't have all the answers, but I know I want to figure them out with you.
    </p>
  </section>

  <div class="divider"></div>

  <!-- SECTION 4 — Birthday -->
  <section style="text-align:center;">
    <div class="section-label reveal-el" style="text-align:center;">The Day the World Got Better</div>
    <h2 class="section-title reveal-el" style="font-size: clamp(3rem,10vw,7rem); color: var(--blush);">February 15, 2009</h2>
    <p class="section-body reveal-el" style="margin:0 auto; max-width:500px; text-align:center;">
      The day Lynna was born. I didn't know it then, but somewhere out there,
      my person was taking her very first breath.
      Every year since has just been the world getting ready to introduce us.
    </p>
  </section>

  <div class="divider"></div>

  <!-- SECTION 5 — Love -->
  <section style="text-align:center;">
    <div class="ornament">✦ ✦ ✦</div>
    <div class="section-label reveal-el" style="text-align:center;">What I know for certain</div>
    <h2 class="section-title reveal-el" style="text-align:center; font-size:clamp(2rem,7vw,5rem);">
      Yes — I love you.
    </h2>
    <p class="section-body reveal-el" style="margin:0 auto; text-align:center; max-width:500px;">
      Not the easy kind of love that floats on good days.
      The kind that shows up — quiet, stubborn, certain.
      The kind that doesn't need a reason because you <em>are</em> the reason.
    </p>
    <div class="ornament" style="margin-top:2rem;">✦ ✦ ✦</div>
  </section>

  <div class="divider"></div>

  <!-- QUIZ -->
  <div id="quiz-section">
    <div class="quiz-container">
      <div class="section-label" style="opacity:1;">Before the big question —</div>
      <h2 class="section-title" style="opacity:1; transform:none; margin-bottom:3rem;">
        Prove you remember us.
      </h2>

      <div class="progress-bar-wrap">
        <div class="progress-bar" id="progressBar"></div>
      </div>

      <div class="q-number" id="qNumber">Question 1 of 6</div>
      <div class="q-text" id="qText"></div>
      <input class="q-input" type="text" id="qInput" placeholder="your answer..." autocomplete="off" />
      <div class="q-hint" id="qHint"></div>
      <div class="q-feedback" id="qFeedback"></div>
      <button class="q-btn" onclick="checkAnswer()">Continue →</button>
    </div>
  </div>

  <!-- FINAL QUESTION -->
  <div id="final">
    <div class="final-heart">🤍</div>
    <h2 class="final-title">
      Now, Lynna.<br>The only question<br>that matters.
    </h2>
    <p class="final-body">
      I'm not perfect. But I'm yours — completely, patiently, joyfully yours.
      Will you choose to keep walking this life with me?
      Whatever comes — sunsets, storms, ordinary Tuesdays — I want them all with you.
    </p>
    <div class="yes-no-wrap">
      <button class="btn-yes" onclick="sayYes()">Yes, always ✦</button>
      <button class="btn-no" id="noBtn" onmousemove="runAway(event, this)" onclick="runAway(null, this)">No</button>
    </div>
  </div>

  <!-- ANSWER SCREEN -->
  <div id="answer">
    <div class="confetti-emoji">🌸</div>
    <div class="answer-title">She said Yes.</div>
    <p class="answer-msg">
      And just like that, the rest of our lives began. 🤍<br><br>
      I'll spend every day making sure you never regret it, Lynna.
      You are the name I want to say for the rest of my life.
    </p>
    <div class="confetti-emoji" style="margin-top:1rem;">🌸</div>
  </div>

  <footer>
    <p>Made with every piece of me &nbsp;·&nbsp; Dev by <span>XINN</span> &nbsp;·&nbsp; For <span>Lynna</span>, always.</p>
  </footer>

</div>

<script>
  /* ---- STARS ---- */
  const starsEl = document.getElementById('stars');
  for (let i = 0; i < 120; i++) {
    const s = document.createElement('div');
    s.className = 'star';
    s.style.left = Math.random() * 100 + '%';
    s.style.top  = Math.random() * 100 + '%';
    s.style.animationDuration = (2 + Math.random() * 4) + 's';
    s.style.animationDelay   = (Math.random() * 5) + 's';
    s.style.opacity = Math.random() * 0.5;
    starsEl.appendChild(s);
  }

  /* ---- PETALS ---- */
  const petalsEl = document.getElementById('petals');
  const petalEmojis = ['🌸','✿','❀','🌺','✦'];
  function spawnPetal() {
    const p = document.createElement('div');
    p.className = 'petal';
    p.textContent = petalEmojis[Math.floor(Math.random() * petalEmojis.length)];
    p.style.left = Math.random() * 100 + 'vw';
    p.style.animationDuration = (6 + Math.random() * 8) + 's';
    p.style.animationDelay   = (Math.random() * 3) + 's';
    p.style.fontSize = (0.8 + Math.random() * 1.2) + 'rem';
    petalsEl.appendChild(p);
    setTimeout(() => p.remove(), 18000);
  }
  setInterval(spawnPetal, 1200);

  /* ---- CURSOR ---- */
  const cur = document.getElementById('cursor');
  const curT = document.getElementById('cursorTrail');
  let mx = 0, my = 0;
  document.addEventListener('mousemove', e => {
    mx = e.clientX; my = e.clientY;
    cur.style.left = mx + 'px'; cur.style.top = my + 'px';
    setTimeout(() => { curT.style.left = mx + 'px'; curT.style.top = my + 'px'; }, 80);
  });

  /* ---- INTRO ---- */
  function enterSite() {
    document.getElementById('intro').classList.add('hidden');
    const site = document.getElementById('site');
    site.classList.add('visible');
    setTimeout(() => site.style.pointerEvents = 'all', 1500);
  }

  /* ---- SCROLL REVEAL ---- */
  const revealEls = document.querySelectorAll('.reveal-el');
  const obs = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('revealed'); });
  }, { threshold: 0.2 });
  revealEls.forEach(el => obs.observe(el));

  /* ---- QUIZ ---- */
  const questions = [
    {
      q: "When did we first talk to each other?",
      hint: "think about the month...",
      answer: ["ramadan", "رمضان", "ramadhan", "ramzan"]
    },
    {
      q: "Where did we start chatting?",
      hint: "it wasn't texting...",
      answer: ["discord"]
    },
    {
      q: "How old am I?",
      hint: "a number between 20 and 22...",
      answer: ["21", "twenty one", "twenty-one"]
    },
    {
      q: "When is your birthday?",
      hint: "day / month / year",
      answer: ["15/2/2009", "15-2-2009", "15.2.2009", "february 15 2009", "15 february 2009", "2009/2/15", "15/02/2009"]
    },
    {
      q: "Finish this sentence: Yes, I _____ you.",
      hint: "three letters, all the meaning in the world",
      answer: ["love", "love you", "yes i love you", "i love you"]
    },
    {
      q: "What is the name of the love of my life?",
      hint: "it's the one who's reading this right now...",
      answer: ["lynna", "lyna", "لينا", "linna"]
    }
  ];

  let qi = 0;

  function loadQuestion() {
    const q = questions[qi];
    document.getElementById('qNumber').textContent = `Question ${qi + 1} of ${questions.length}`;
    document.getElementById('qText').textContent = q.q;
    document.getElementById('qHint').textContent = q.hint;
    document.getElementById('qInput').value = '';
    document.getElementById('qFeedback').textContent = '';
    document.getElementById('qFeedback').className = 'q-feedback';
    document.getElementById('progressBar').style.width = (qi / questions.length * 100) + '%';
    document.getElementById('qInput').focus();
  }
  loadQuestion();

  function checkAnswer() {
    const val = document.getElementById('qInput').value.trim().toLowerCase();
    const correct = questions[qi].answer.some(a => val.includes(a) || a.includes(val) && val.length > 2);
    if (!val) return;

    if (correct) {
      const fb = document.getElementById('qFeedback');
      const affirm = ["That's right 🤍", "You remember 🌸", "Of course you do ✦", "Yes, exactly 🤍", "And I meant every word 🌸", "Lynna 🤍"];
      fb.textContent = affirm[qi] || "Yes ✦";
      fb.className = 'q-feedback right';
      setTimeout(() => {
        qi++;
        if (qi >= questions.length) {
          document.getElementById('quiz-section').style.display = 'none';
          const final = document.getElementById('final');
          final.classList.add('show');
          final.scrollIntoView({ behavior: 'smooth' });
        } else {
          loadQuestion();
        }
      }, 1200);
    } else {
      const fb = document.getElementById('qFeedback');
      fb.textContent = "Try again, love...";
      fb.className = 'q-feedback wrong';
      document.getElementById('qInput').classList.add('shake');
      setTimeout(() => document.getElementById('qInput').classList.remove('shake'), 400);
    }
  }

  document.getElementById('qInput').addEventListener('keydown', e => {
    if (e.key === 'Enter') checkAnswer();
  });

  /* ---- NO BUTTON RUNAWAY ---- */
  let noMoves = 0;
  function runAway(e, btn) {
    noMoves++;
    const vw = window.innerWidth, vh = window.innerHeight;
    let nx, ny;
    if (e) {
      nx = e.clientX > vw / 2 ? 20 : vw - 120;
      ny = e.clientY > vh / 2 ? 20 : vh - 80;
    } else {
      nx = Math.random() * (vw - 120);
      ny = Math.random() * (vh - 80);
    }
    btn.style.position = 'fixed';
    btn.style.left = nx + 'px';
    btn.style.top  = ny + 'px';
    btn.style.zIndex = 999;
    if (noMoves >= 5) {
      btn.style.opacity = '0';
      btn.style.pointerEvents = 'none';
    }
  }

  /* ---- YES ---- */
  function sayYes() {
    document.getElementById('final').classList.remove('show');
    const ans = document.getElementById('answer');
    ans.classList.add('show');
    ans.scrollIntoView({ behavior: 'smooth' });
    // burst petals
    for (let i = 0; i < 10; i++) setTimeout(spawnPetal, i * 150);
  }
</script>
</body>
</html>
