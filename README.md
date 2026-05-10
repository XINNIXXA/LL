for my baby <3
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<title>For Lynna 🤍</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;1,300;1,400&family=Montserrat:wght@200;300;400&display=swap" rel="stylesheet">
<style>
  :root {
    --cream: #fdf6ee;
    --rose: #c9736a;
    --blush: #e8b4b0;
    --gold: #c9a96e;
    --deep: #2a1a1a;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html { scroll-behavior: smooth; }

  body {
    background: var(--deep);
    color: var(--cream);
    font-family: 'Cormorant Garamond', serif;
    overflow-x: hidden;
    min-height: 100dvh;
  }

  @media (hover: none) { .cursor, .cursor-trail { display: none; } }
  @media (hover: hover) { body { cursor: none; } }

  .cursor {
    position: fixed; width: 12px; height: 12px;
    background: var(--blush); border-radius: 50%;
    pointer-events: none; z-index: 9999;
    transform: translate(-50%,-50%); mix-blend-mode: screen;
  }
  .cursor-trail {
    position: fixed; width: 40px; height: 40px;
    border: 1px solid rgba(201,115,106,0.3); border-radius: 50%;
    pointer-events: none; z-index: 9998;
    transform: translate(-50%,-50%); transition: all 0.15s ease;
  }

  .stars { position: fixed; inset: 0; pointer-events: none; z-index: 0; overflow: hidden; }
  .star {
    position: absolute; width: 2px; height: 2px;
    background: rgba(253,246,238,0.5); border-radius: 50%;
    animation: twinkle ease infinite;
  }
  @keyframes twinkle { 0%,100%{opacity:.1;transform:scale(1)} 50%{opacity:.9;transform:scale(1.6)} }

  .petal {
    position: fixed; pointer-events: none;
    animation: petalFall linear infinite; opacity: 0; z-index: 1;
  }
  @keyframes petalFall {
    0%  { transform: translateY(-60px) rotate(0deg) translateX(0); opacity: 0; }
    10% { opacity: .7; }
    90% { opacity: .3; }
    100%{ transform: translateY(110vh) rotate(540deg) translateX(50px); opacity: 0; }
  }

  @keyframes fadeUp { from{opacity:0;transform:translateY(28px)} to{opacity:1;transform:translateY(0)} }
  @keyframes shake  { 0%,100%{transform:translateX(0)} 25%{transform:translateX(-7px)} 75%{transform:translateX(7px)} }
  @keyframes heartbeat { 0%,100%{transform:scale(1)} 15%{transform:scale(1.22)} 30%{transform:scale(1)} 45%{transform:scale(1.15)} 60%{transform:scale(1)} }
  @keyframes floatBob  { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-14px)} }
  @keyframes scrollPulse { 0%,100%{opacity:.3} 50%{opacity:1} }
  @keyframes rippleAnim { to{transform:scale(4);opacity:0} }

  /* ═══ INTRO ═══ */
  #intro {
    position: fixed; inset: 0; background: var(--deep); z-index: 100;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    padding: 2rem; text-align: center;
    transition: opacity 1s ease, transform 1s ease;
  }
  #intro.hidden { opacity: 0; transform: scale(1.04); pointer-events: none; }

  .intro-name {
    font-size: clamp(3.8rem, 20vw, 9rem); font-weight: 300; letter-spacing: .18em;
    color: var(--cream); animation: fadeUp 1.6s ease forwards; opacity: 0; line-height: 1;
  }
  .intro-sub {
    font-size: clamp(.6rem, 3.5vw, 1rem); font-family: 'Montserrat', sans-serif;
    font-weight: 200; letter-spacing: .45em; color: var(--blush);
    margin-top: 1.2rem; text-transform: uppercase;
    animation: fadeUp 1.6s .35s ease forwards; opacity: 0; padding: 0 1rem;
  }
  .intro-btn {
    margin-top: 2.5rem; padding: 1rem 2.8rem;
    border: 1px solid var(--gold); background: transparent; color: var(--gold);
    font-family: 'Montserrat', sans-serif; font-size: .75rem; letter-spacing: .35em;
    text-transform: uppercase; cursor: pointer;
    animation: fadeUp 1.6s .7s ease forwards; opacity: 0;
    transition: background .4s, color .4s;
    min-width: 180px; min-height: 52px; position: relative; overflow: hidden;
  }
  .intro-btn:active { background: var(--gold); color: var(--deep); }

  /* ═══ SITE ═══ */
  #site {
    opacity: 0; transition: opacity 1s ease .4s;
    pointer-events: none; position: relative; z-index: 2;
  }
  #site.visible { opacity: 1; pointer-events: all; }

  /* ═══ HERO ═══ */
  .hero {
    min-height: 100dvh;
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    padding: 3rem 1.5rem 4rem; text-align: center; position: relative; overflow: hidden;
  }
  .hero::before {
    content: ''; position: absolute; inset: 0; pointer-events: none;
    background: radial-gradient(ellipse at 50% 55%, rgba(201,115,106,.14) 0%, transparent 70%),
                radial-gradient(ellipse at 20% 25%, rgba(201,169,110,.09) 0%, transparent 60%);
  }
  .hero-eyebrow {
    font-family: 'Montserrat', sans-serif; font-weight: 200;
    font-size: clamp(.55rem, 2.8vw, .75rem); letter-spacing: .5em;
    text-transform: uppercase; color: var(--gold); margin-bottom: 1.8rem;
    animation: fadeUp 1s .2s both;
  }
  .hero-title {
    font-size: clamp(2.6rem, 11vw, 6.5rem); font-weight: 300; font-style: italic;
    line-height: 1.12; color: var(--cream); animation: fadeUp 1s .4s both;
  }
  .hero-title span { color: var(--blush); font-style: normal; }
  .hero-sub {
    margin-top: 1.8rem; font-size: clamp(1rem, 4vw, 1.2rem); font-weight: 300;
    color: rgba(253,246,238,.6); line-height: 1.85; animation: fadeUp 1s .6s both; max-width: 420px;
  }
  .scroll-hint {
    margin-top: 3.5rem; display: flex; flex-direction: column; align-items: center; gap: .5rem;
    animation: fadeUp 1s 1.1s both; color: rgba(253,246,238,.3);
    font-family: 'Montserrat', sans-serif; font-size: .6rem; letter-spacing: .4em; text-transform: uppercase;
  }
  .scroll-line {
    width: 1px; height: 44px;
    background: linear-gradient(to bottom, var(--gold), transparent);
    animation: scrollPulse 2s ease infinite;
  }

  /* ═══ SECTIONS ═══ */
  section { padding: 4.5rem 1.5rem; max-width: 680px; margin: 0 auto; }
  .section-label {
    font-family: 'Montserrat', sans-serif; font-size: .6rem; letter-spacing: .5em;
    text-transform: uppercase; color: var(--gold); margin-bottom: 1.2rem;
    opacity: 0; transform: translateY(18px); transition: all .7s ease;
  }
  .section-label.revealed { opacity: 1; transform: translateY(0); }
  .section-title {
    font-size: clamp(1.8rem, 7vw, 3rem); font-weight: 300; font-style: italic;
    line-height: 1.2; color: var(--cream); margin-bottom: 1.2rem;
    opacity: 0; transform: translateY(22px); transition: all .7s .1s ease;
  }
  .section-title.revealed { opacity: 1; transform: translateY(0); }
  .section-body {
    font-size: clamp(1rem, 3.8vw, 1.1rem); line-height: 1.95;
    color: rgba(253,246,238,.62); font-weight: 300;
    opacity: 0; transform: translateY(22px); transition: all .7s .2s ease;
  }
  .section-body.revealed { opacity: 1; transform: translateY(0); }

  .divider {
    width: 50px; height: 1px;
    background: linear-gradient(to right, transparent, var(--gold), transparent); margin: 0 auto;
  }
  .ornament {
    display: flex; align-items: center; gap: .8rem; justify-content: center;
    margin: 1.2rem 0; opacity: .4; font-size: .75rem; letter-spacing: .5em; color: var(--gold);
  }
  .ornament::before, .ornament::after { content: ''; flex: 1; height: 1px; background: var(--gold); max-width: 60px; }

  /* ═══ QUIZ ═══ */
  #quiz-section { padding: 4rem 1.5rem 5rem; text-align: center; }
  .quiz-container { max-width: 560px; margin: 0 auto; }
  .progress-bar-wrap {
    height: 2px; background: rgba(255,255,255,.08);
    border-radius: 99px; margin-bottom: 2.5rem; overflow: hidden;
  }
  .progress-bar {
    height: 100%; background: linear-gradient(to right, var(--rose), var(--gold));
    border-radius: 99px; transition: width .6s cubic-bezier(.4,0,.2,1); width: 0%;
  }
  .q-number {
    font-family: 'Montserrat', sans-serif; font-size: .6rem; letter-spacing: .5em;
    text-transform: uppercase; color: var(--gold); margin-bottom: .9rem;
  }
  .q-text {
    font-size: clamp(1.3rem, 5.5vw, 2rem); font-style: italic; font-weight: 300;
    line-height: 1.4; color: var(--cream); margin-bottom: 2rem; min-height: 72px;
  }
  .q-input {
    width: 100%; background: transparent;
    border: none; border-bottom: 1px solid rgba(201,169,110,.35);
    color: var(--cream); font-family: 'Cormorant Garamond', serif;
    font-style: italic; padding: .9rem 0; text-align: center; outline: none;
    transition: border-color .3s; letter-spacing: .05em;
    font-size: max(1.1rem, 16px); /* prevents iOS zoom */
    border-radius: 0; -webkit-appearance: none;
  }
  .q-input:focus { border-color: var(--gold); }
  .q-input::placeholder { color: rgba(253,246,238,.2); }
  .q-hint {
    margin-top: .6rem; font-family: 'Montserrat', sans-serif;
    font-size: .6rem; letter-spacing: .2em; color: rgba(253,246,238,.2); text-transform: uppercase;
  }
  .q-feedback {
    margin-top: .8rem; font-size: 1rem; min-height: 1.4rem;
    font-style: italic; letter-spacing: .04em; transition: all .3s;
  }
  .q-feedback.wrong { color: #e07070; }
  .q-feedback.right { color: var(--blush); }
  .shake { animation: shake .35s ease; }
  .q-btn {
    margin-top: 2rem; padding: 1rem 2.8rem;
    border: 1px solid var(--rose); background: transparent; color: var(--rose);
    font-family: 'Montserrat', sans-serif; font-size: .7rem; letter-spacing: .35em;
    text-transform: uppercase; cursor: pointer;
    transition: background .4s, color .4s;
    min-height: 52px; min-width: 160px; display: inline-block;
    position: relative; overflow: hidden;
  }
  .q-btn:active { background: var(--rose); color: var(--cream); }

  /* ═══ FINAL ═══ */
  #final {
    display: none; min-height: 100dvh;
    flex-direction: column; align-items: center; justify-content: center;
    text-align: center; padding: 4rem 1.5rem;
  }
  #final.show { display: flex; }
  .final-heart { font-size: 3.5rem; animation: heartbeat 1.5s ease infinite; margin-bottom: 1.8rem; }
  .final-title {
    font-size: clamp(2rem, 9vw, 5rem); font-weight: 300; font-style: italic;
    color: var(--cream); line-height: 1.15; margin-bottom: 1.5rem;
  }
  .final-body {
    font-size: clamp(1rem, 4vw, 1.15rem); color: rgba(253,246,238,.65);
    max-width: 440px; line-height: 1.9; margin-bottom: 2.5rem;
  }
  .yes-no-wrap { display: flex; flex-direction: column; gap: 1rem; align-items: center; width: 100%; }
  .btn-yes {
    padding: 1.1rem 3rem; border: 1px solid var(--gold); background: var(--gold); color: var(--deep);
    font-family: 'Montserrat', sans-serif; font-size: .75rem; letter-spacing: .35em;
    text-transform: uppercase; cursor: pointer; font-weight: 400;
    min-width: 220px; min-height: 56px;
    transition: transform .2s, box-shadow .3s;
    position: relative; overflow: hidden;
  }
  .btn-yes:active { transform: scale(.97); }
  .btn-no {
    padding: .9rem 2rem; border: 1px solid rgba(253,246,238,.12);
    background: transparent; color: rgba(253,246,238,.22);
    font-family: 'Montserrat', sans-serif; font-size: .62rem; letter-spacing: .35em;
    text-transform: uppercase; cursor: pointer;
    min-height: 48px; min-width: 120px;
    transition: all .3s; position: relative; overflow: hidden;
  }
  .btn-no.fleeing { transform: scale(.7); opacity: 0; pointer-events: none; }

  /* ═══ ANSWER ═══ */
  #answer {
    display: none; min-height: 100dvh;
    flex-direction: column; align-items: center; justify-content: center;
    text-align: center; padding: 4rem 1.5rem;
  }
  #answer.show { display: flex; }
  .answer-title {
    font-size: clamp(3rem, 14vw, 7rem); font-weight: 300; font-style: italic;
    color: var(--blush); margin-bottom: 1.5rem; animation: fadeUp 1s both;
  }
  .answer-msg {
    font-size: clamp(1rem, 4vw, 1.2rem); color: rgba(253,246,238,.68);
    max-width: 500px; line-height: 2; animation: fadeUp 1s .3s both;
  }
  .confetti-emoji {
    font-size: 2.8rem;
    animation: fadeUp 1s .6s both, floatBob 3s ease-in-out infinite;
    margin: 1.5rem 0;
  }

  footer {
    text-align: center; padding: 2.5rem 1.5rem;
    font-family: 'Montserrat', sans-serif; font-size: .58rem; letter-spacing: .38em;
    text-transform: uppercase; color: rgba(253,246,238,.18); line-height: 2;
  }
  footer span { color: var(--gold); }

  /* ripple */
  button { position: relative; overflow: hidden; }
  .ripple {
    position: absolute; border-radius: 50%; transform: scale(0);
    background: rgba(255,255,255,.15); animation: rippleAnim .55s linear; pointer-events: none;
  }
</style>
</head>
<body>

<div class="stars" id="stars"></div>
<div class="cursor" id="cursor"></div>
<div class="cursor-trail" id="cursorTrail"></div>
<div id="petals"></div>

<!-- ═══ INTRO ═══ -->
<div id="intro">
  <div class="intro-name">Lynna</div>
  <div class="intro-sub">A message from someone who means it</div>
  <button class="intro-btn" onclick="enterSite(this)">Open ✦</button>
</div>

<!-- ═══ SITE ═══ -->
<div id="site">

  <div class="hero">
    <div class="hero-eyebrow">A question for the rest of forever</div>
    <h1 class="hero-title">Will you continue<br>this life<span> with me?</span></h1>
    <p class="hero-sub">
      Before you answer — I want you to remember everything.
      Where we started. How we grew. Why I'm still here, asking.
    </p>
    <div class="scroll-hint"><div class="scroll-line"></div>scroll</div>
  </div>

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

  <section style="text-align:center;">
    <div class="section-label reveal-el" style="text-align:center;">The Day the World Got Better</div>
    <h2 class="section-title reveal-el" style="font-size:clamp(2.2rem,12vw,6rem);color:var(--blush);text-align:center;">
      February 15,<br>2009
    </h2>
    <p class="section-body reveal-el" style="margin:0 auto;max-width:420px;text-align:center;">
      The day Lynna was born. I didn't know it then, but somewhere out there,
      my person was taking her very first breath.
      Every year since has just been the world getting ready to introduce us.
    </p>
  </section>

  <div class="divider"></div>

  <section style="text-align:center;">
    <div class="ornament">✦ ✦ ✦</div>
    <div class="section-label reveal-el" style="text-align:center;">What I know for certain</div>
    <h2 class="section-title reveal-el" style="text-align:center;font-size:clamp(1.8rem,8vw,4.5rem);">
      Yes — I love you.
    </h2>
    <p class="section-body reveal-el" style="margin:0 auto;text-align:center;max-width:400px;">
      Not the easy kind of love that floats on good days.
      The kind that shows up — quiet, stubborn, certain.
      The kind that doesn't need a reason because you <em>are</em> the reason.
    </p>
    <div class="ornament" style="margin-top:1.8rem;">✦ ✦ ✦</div>
  </section>

  <div class="divider"></div>

  <!-- QUIZ -->
  <div id="quiz-section">
    <div class="quiz-container">
      <div class="section-label" style="opacity:1;transform:none;text-align:center;">Before the big question —</div>
      <h2 class="section-title" style="opacity:1;transform:none;text-align:center;margin-bottom:2.5rem;">
        Prove you remember us.
      </h2>
      <div class="progress-bar-wrap"><div class="progress-bar" id="progressBar"></div></div>
      <div class="q-number" id="qNumber">Question 1 of 6</div>
      <div class="q-text" id="qText"></div>
      <input class="q-input" type="text" id="qInput"
        placeholder="your answer…"
        autocomplete="off" autocorrect="off"
        autocapitalize="off" spellcheck="false" />
      <div class="q-hint" id="qHint"></div>
      <div class="q-feedback" id="qFeedback"></div>
      <br>
      <button class="q-btn" onclick="checkAnswer()">Continue →</button>
    </div>
  </div>

  <!-- FINAL -->
  <div id="final">
    <div class="final-heart">🤍</div>
    <h2 class="final-title">Now, Lynna.<br>The only question<br>that matters.</h2>
    <p class="final-body">
      I'm not perfect. But I'm yours — completely, patiently, joyfully yours.
      Will you choose to keep walking this life with me?
      Whatever comes — sunsets, storms, ordinary Tuesdays — I want them all with you.
    </p>
    <div class="yes-no-wrap">
      <button class="btn-yes" onclick="sayYes(this)">Yes, always ✦</button>
      <button class="btn-no" id="noBtn" onclick="noTapped(this)">No</button>
    </div>
  </div>

  <!-- ANSWER -->
  <div id="answer">
    <div class="confetti-emoji">🌸</div>
    <div class="answer-title">She said Yes.</div>
    <p class="answer-msg">
      And just like that, the rest of our lives began. 🤍<br><br>
      I'll spend every day making sure you never regret it, Lynna.
      You are the name I want to say for the rest of my life.
    </p>
    <div class="confetti-emoji">🌸</div>
  </div>

  <footer>
    Made with every piece of me &nbsp;·&nbsp;
    Dev by <span>XINN</span> &nbsp;·&nbsp;
    For <span>Lynna</span>, always.
  </footer>

</div>

<script>
const isTouch = ('ontouchstart' in window) || navigator.maxTouchPoints > 0;

/* Stars */
const starsEl = document.getElementById('stars');
for (let i = 0; i < (isTouch ? 60 : 120); i++) {
  const s = document.createElement('div');
  s.className = 'star';
  s.style.cssText = `left:${Math.random()*100}%;top:${Math.random()*100}%;animation-duration:${2+Math.random()*4}s;animation-delay:${Math.random()*5}s;opacity:${Math.random()*.5};`;
  starsEl.appendChild(s);
}

/* Petals */
const petalsEl = document.getElementById('petals');
const petalEmojis = ['🌸','✿','❀','🌺','✦'];
function spawnPetal() {
  const p = document.createElement('div');
  p.className = 'petal';
  p.textContent = petalEmojis[Math.floor(Math.random()*petalEmojis.length)];
  p.style.cssText = `left:${Math.random()*100}vw;animation-duration:${7+Math.random()*9}s;animation-delay:${Math.random()*2}s;font-size:${.8+Math.random()}rem;`;
  petalsEl.appendChild(p);
  setTimeout(() => p.remove(), 20000);
}
setInterval(spawnPetal, isTouch ? 2000 : 1200);

/* Desktop cursor */
if (!isTouch) {
  const cur = document.getElementById('cursor'), curT = document.getElementById('cursorTrail');
  document.addEventListener('mousemove', e => {
    cur.style.left = e.clientX+'px'; cur.style.top = e.clientY+'px';
    setTimeout(() => { curT.style.left = e.clientX+'px'; curT.style.top = e.clientY+'px'; }, 80);
  });
}

/* Ripple */
function addRipple(btn, e) {
  const r = document.createElement('span');
  r.className = 'ripple';
  const rect = btn.getBoundingClientRect();
  const size = Math.max(rect.width, rect.height);
  const x = (e && e.clientX ? e.clientX : rect.left+rect.width/2) - rect.left - size/2;
  const y = (e && e.clientY ? e.clientY : rect.top+rect.height/2) - rect.top  - size/2;
  r.style.cssText = `width:${size}px;height:${size}px;left:${x}px;top:${y}px`;
  btn.appendChild(r);
  setTimeout(() => r.remove(), 600);
}
document.querySelectorAll('button').forEach(btn => btn.addEventListener('click', e => addRipple(btn, e)));

/* Intro */
function enterSite() {
  document.getElementById('intro').classList.add('hidden');
  setTimeout(() => document.getElementById('site').classList.add('visible'), 400);
}

/* Scroll reveal */
const obs = new IntersectionObserver(entries => {
  entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('revealed'); });
}, { threshold: .12 });
document.querySelectorAll('.reveal-el').forEach(el => obs.observe(el));

/* Quiz */
const questions = [
  { q:"When did we first talk to each other?",       hint:"think about the month…",                   answer:["ramadan","رمضان","ramadhan","ramzan"] },
  { q:"Where did we start chatting?",                hint:"it wasn't texting…",                        answer:["discord"] },
  { q:"How old am I?",                               hint:"a number between 20 and 22…",               answer:["21","twenty one","twenty-one"] },
  { q:"When is your birthday?",                      hint:"day / month / year",                        answer:["15/2/2009","15-2-2009","15.2.2009","february 15 2009","15 february 2009","2009/2/15","15/02/2009"] },
  { q:"Finish this sentence: Yes, I _____ you.",     hint:"three letters, all the meaning in the world", answer:["love","love you","yes i love you","i love you"] },
  { q:"What is the name of the love of my life?",   hint:"it's the one reading this right now…",      answer:["lynna","lyna","لينا","linna"] },
];

let qi = 0;
function loadQuestion() {
  const q = questions[qi];
  document.getElementById('qNumber').textContent   = `Question ${qi+1} of ${questions.length}`;
  document.getElementById('qText').textContent     = q.q;
  document.getElementById('qHint').textContent     = q.hint;
  document.getElementById('qInput').value          = '';
  document.getElementById('qFeedback').textContent = '';
  document.getElementById('qFeedback').className   = 'q-feedback';
  document.getElementById('progressBar').style.width = (qi/questions.length*100)+'%';
  if (!isTouch) document.getElementById('qInput').focus();
}
loadQuestion();

function checkAnswer() {
  const val = document.getElementById('qInput').value.trim().toLowerCase();
  if (!val) return;
  const correct = questions[qi].answer.some(a => val.includes(a) || (a.includes(val) && val.length > 2));
  const fb = document.getElementById('qFeedback');
  if (correct) {
    const affirm = ["That's right 🤍","You remember 🌸","Of course you do ✦","Yes, exactly 🤍","And I meant every word 🌸","Lynna 🤍"];
    fb.textContent = affirm[qi] || "Yes ✦";
    fb.className = 'q-feedback right';
    document.getElementById('qInput').blur();
    setTimeout(() => {
      qi++;
      if (qi >= questions.length) {
        document.getElementById('quiz-section').style.display = 'none';
        const fin = document.getElementById('final');
        fin.classList.add('show');
        fin.scrollIntoView({ behavior:'smooth', block:'start' });
      } else { loadQuestion(); }
    }, 1300);
  } else {
    fb.textContent = "Try again, love…";
    fb.className = 'q-feedback wrong';
    const inp = document.getElementById('qInput');
    inp.classList.add('shake');
    setTimeout(() => inp.classList.remove('shake'), 380);
  }
}
document.getElementById('qInput').addEventListener('keydown', e => { if (e.key === 'Enter') { e.preventDefault(); checkAnswer(); } });

/* No button */
let noTaps = 0;
function noTapped(btn) {
  noTaps++;
  if (isTouch) {
    btn.style.transition = 'all .3s';
    btn.style.transform  = `scale(${Math.max(.3, 1 - noTaps*.15)})`;
    btn.style.opacity    = `${Math.max(0, 1 - noTaps*.25)}`;
    if (noTaps >= 4) btn.style.pointerEvents = 'none';
  }
}
if (!isTouch) {
  document.getElementById('noBtn').addEventListener('mousemove', function(e) {
    noTaps++;
    const vw = window.innerWidth, vh = window.innerHeight;
    this.style.position = 'fixed';
    this.style.left = (e.clientX > vw/2 ? 20 : vw-130)+'px';
    this.style.top  = (e.clientY > vh/2 ? 20 : vh-80)+'px';
    this.style.zIndex = 999;
    if (noTaps >= 6) { this.style.opacity = '0'; this.style.pointerEvents = 'none'; }
  });
}

/* Yes */
function sayYes(btn) {
  addRipple(btn, {});
  document.getElementById('final').classList.remove('show');
  const ans = document.getElementById('answer');
  ans.classList.add('show');
  ans.scrollIntoView({ behavior:'smooth', block:'start' });
  for (let i = 0; i < 14; i++) setTimeout(spawnPetal, i*100);
}
</script>
</body>
</html>
