<!DOCTYPE html>
<html lang="kk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>8 Наурыз Шақыру</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;700&display=swap');

  * { margin: 0; padding: 0; box-sizing: border-box; }

  body {
    min-height: 100vh;
    background: radial-gradient(ellipse at center, #1a0030 0%, #0d001a 100%);
    display: flex;
    align-items: center;
    justify-content: center;
    font-family: 'Dancing Script', cursive;
    overflow: hidden;
  }

  /* ── Жұлдыздар ── */
  .star {
    position: fixed;
    border-radius: 50%;
    background: white;
    animation: twinkle linear infinite;
    pointer-events: none;
    z-index: 0;
  }

  @keyframes twinkle {
    0%,100% { opacity: 0.2; transform: scale(0.8); }
    50%      { opacity: 1;   transform: scale(1.4); }
  }

  /* ── Лепестки ── */
  .petal {
    position: fixed;
    border-radius: 50% 0 50% 0;
    animation: petalFall linear infinite;
    pointer-events: none;
    z-index: 0;
  }

  @keyframes petalFall {
    0%   { transform: translateY(-40px) rotate(0deg)   translateX(0);    opacity: 0.8; }
    50%  { transform: translateY(50vh)  rotate(180deg) translateX(30px);  opacity: 0.5; }
    100% { transform: translateY(110vh) rotate(360deg) translateX(-20px); opacity: 0;   }
  }

  /* ══════════════════════════════
     КОНВЕРТ
  ══════════════════════════════ */
  #envelope-stage {
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 32px;
    z-index: 1;
    transition: opacity 0.8s ease;
  }

  .envelope-scene {
    position: relative;
    width: 340px;
    height: 240px;
    cursor: pointer;
    filter: drop-shadow(0 18px 50px rgba(255,100,180,0.5));
    animation: float 3s ease-in-out infinite;
    transition: filter 0.3s;
  }

  .envelope-scene:hover {
    filter: drop-shadow(0 24px 64px rgba(255,100,180,0.8));
    animation-play-state: paused;
    transform: scale(1.06);
  }

  @keyframes float {
    0%,100% { transform: translateY(0px); }
    50%      { transform: translateY(-16px); }
  }

  .env-body {
    position: absolute;
    bottom: 0;
    width: 340px;
    height: 200px;
    background: linear-gradient(155deg, #fff5f9, #ffe8f0);
    border: 2px solid #f48fb1;
    border-radius: 4px 4px 16px 16px;
  }

  .env-left {
    position: absolute; bottom: 0; left: 0;
    border-style: solid;
    border-width: 120px 170px 0 0;
    border-color: #fad5e5 transparent transparent transparent;
  }

  .env-right {
    position: absolute; bottom: 0; right: 0;
    border-style: solid;
    border-width: 120px 0 0 170px;
    border-color: #fad5e5 transparent transparent transparent;
  }

  .env-vl {
    position: absolute; bottom: 0; left: 0;
    border-style: solid;
    border-width: 0 0 120px 170px;
    border-color: transparent transparent #fce4ec transparent;
    z-index: 2;
  }

  .env-vr {
    position: absolute; bottom: 0; right: 0;
    border-style: solid;
    border-width: 0 170px 120px 0;
    border-color: transparent transparent #fce4ec transparent;
    z-index: 2;
  }

  .env-flap {
    position: absolute; top: 0; left: 0;
    border-style: solid;
    border-width: 150px 170px 0 170px;
    border-color: #f06292 transparent transparent transparent;
    transform-origin: 50% 0%;
    transition: transform 1s cubic-bezier(0.4, 0, 0.2, 1);
    z-index: 5;
  }

  .env-flap.open { transform: rotateX(180deg); }

  .seal {
    position: absolute;
    top: 82px; left: 50%;
    transform: translateX(-50%);
    font-size: 44px;
    z-index: 6;
    animation: heartbeat 1.5s ease-in-out infinite;
    transition: opacity 0.4s;
  }

  @keyframes heartbeat {
    0%,100% { transform: translateX(-50%) scale(1);   }
    50%      { transform: translateX(-50%) scale(1.3); }
  }

  .call-text {
    font-size: 26px;
    color: #ffb3d1;
    text-align: center;
    letter-spacing: 1px;
    animation: glow 2s ease-in-out infinite;
  }

  @keyframes glow {
    0%,100% { text-shadow: 0 0 10px rgba(255,150,200,0.4); }
    50%      { text-shadow: 0 0 30px rgba(255,100,180,0.9), 0 0 60px rgba(255,100,180,0.4); }
  }

  /* ══════════════════════════════
     ХАТТЫҢ ТОЛЫҚ ЭКРАНЫ
  ══════════════════════════════ */
  #letter-stage {
    display: none;
    position: fixed;
    inset: 0;
    z-index: 10;
    overflow-y: auto;
    background: radial-gradient(ellipse at center, #1a0030 0%, #0d001a 100%);
    opacity: 0;
    transition: opacity 0.9s ease;
    padding: 30px 20px;
  }

  .letter-inner {
    max-width: 680px;
    margin: 0 auto;
    min-height: 100%;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 20px 0;
  }

  .letter-paper {
    width: 100%;
    background: linear-gradient(160deg, #fffbfc, #fff0f5);
    border-radius: 24px;
    padding: 60px 54px 54px;
    box-shadow:
      0 0 0 1.5px #f8bbd0,
      0 40px 120px rgba(233,30,99,0.25),
      0 0 80px rgba(255,100,180,0.15);
    position: relative;
    overflow: hidden;
  }

  /* Радуга полоса сверху */
  .letter-paper::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 8px;
    background: linear-gradient(90deg, #f48fb1, #ce93d8, #80cbc4, #ffcc80, #f48fb1);
    background-size: 300%;
    animation: rainbowBar 3s linear infinite;
    border-radius: 24px 24px 0 0;
  }

  @keyframes rainbowBar {
    0%   { background-position: 0%; }
    100% { background-position: 300%; }
  }

  /* Фон гүл */
  .letter-paper::after {
    content: '🌸';
    position: absolute;
    font-size: 280px;
    opacity: 0.03;
    top: 50%; left: 50%;
    transform: translate(-50%, -50%);
    pointer-events: none;
  }

  /* Сызықтар */
  .ruled {
    position: absolute; inset: 0;
    background-image: repeating-linear-gradient(
      transparent, transparent 48px,
      rgba(244,143,177,0.2) 48px, rgba(244,143,177,0.2) 49px
    );
    border-radius: 24px;
    pointer-events: none;
  }

  .letter-content { position: relative; z-index: 1; }

  /* Жолдар */
  .line {
    font-family: 'Dancing Script', cursive;
    font-size: 22px;
    color: #6a0032;
    line-height: 2.2;
    min-height: 14px;
    opacity: 0;
  }

  .line.visible { opacity: 1; }

  .line.typing::after {
    content: '|';
    color: #e91e8c;
    animation: blink 0.65s step-end infinite;
  }

  @keyframes blink { 50% { opacity: 0; } }

  .line.header {
    text-align: center;
    font-size: 28px;
    font-weight: 700;
    color: #ad1457;
    margin-bottom: 10px;
  }

  .line.footer { text-align: right; }

  /* Гүлдер төменде */
  .flowers {
    display: flex;
    justify-content: center;
    gap: 12px;
    margin-top: 28px;
    font-size: 28px;
    opacity: 0;
    transition: opacity 1.4s ease;
  }

  /* ── Конфетти ── */
  .confetti {
    position: fixed;
    width: 10px;
    height: 10px;
    top: -20px;
    opacity: 0;
    animation: confettiFall linear forwards;
    pointer-events: none;
    z-index: 20;
    border-radius: 2px;
  }

  @keyframes confettiFall {
    0%   { transform: translateY(0) rotate(0deg)   translateX(0);    opacity: 1;   }
    80%  { opacity: 1; }
    100% { transform: translateY(105vh) rotate(720deg) translateX(var(--dx)); opacity: 0; }
  }
</style>
</head>
<body>

<!-- ═══ КОНВЕРТ ═══ -->
<div id="envelope-stage">
  <div class="envelope-scene" id="envScene">
    <div class="env-body">
      <div class="env-left"></div>
      <div class="env-right"></div>
      <div class="env-vl"></div>
      <div class="env-vr"></div>
    </div>
    <div class="env-flap" id="envFlap"></div>
    <div class="seal" id="seal">💌</div>
  </div>
  <div class="call-text">✨ Хатты ашыңыз ✨</div>
</div>

<!-- ═══ ТОЛЫҚ ЭКРАН ХАТ ═══ -->
<div id="letter-stage">
  <div class="letter-inner">
    <div class="letter-paper">
      <div class="ruled"></div>
      <div class="letter-content" id="letterContent"></div>
      <div class="flowers" id="flowers">🌷 🌸 💐 🌺 🌸 🌷</div>
    </div>
  </div>
</div>

<script>
  /* ── Жұлдыздар ── */
  for (let i = 0; i < 120; i++) {
    const s = document.createElement('div');
    s.className = 'star';
    const size = 1 + Math.random() * 3;
    s.style.cssText = `
      left: ${Math.random() * 100}vw;
      top:  ${Math.random() * 100}vh;
      width: ${size}px;
      height: ${size}px;
      animation-duration: ${1.5 + Math.random() * 4}s;
      animation-delay: ${-Math.random() * 5}s;
    `;
    document.body.appendChild(s);
  }

  /* ── Лепестки ── */
  const petalColors = ['#ff9eb5','#f48fb1','#ce93d8','#ffcdd2','#ff80ab','#f8bbd0'];
  for (let i = 0; i < 22; i++) {
    const p = document.createElement('div');
    p.className = 'petal';
    const size = 7 + Math.random() * 13;
    p.style.cssText = `
      left: ${Math.random() * 100}vw;
      top:  ${Math.random() * -30}vh;
      width: ${size}px; height: ${size}px;
      background: ${petalColors[Math.floor(Math.random() * petalColors.length)]};
      animation-duration: ${5 + Math.random() * 8}s;
      animation-delay: ${-Math.random() * 12}s;
    `;
    document.body.appendChild(p);
  }

  /* ── Конфетти ── */
  function launchConfetti() {
    const colors = ['#f48fb1','#ce93d8','#80cbc4','#ffcc80','#ff80ab','#b39ddb','#fff176'];
    for (let i = 0; i < 140; i++) {
      setTimeout(() => {
        const c = document.createElement('div');
        c.className = 'confetti';
        const dx = (Math.random() - 0.5) * 200;
        c.style.cssText = `
          left: ${Math.random() * 100}vw;
          background: ${colors[Math.floor(Math.random() * colors.length)]};
          width: ${6 + Math.random() * 10}px;
          height: ${6 + Math.random() * 10}px;
          border-radius: ${Math.random() > 0.5 ? '50%' : '2px'};
          animation-duration: ${2 + Math.random() * 3}s;
          animation-delay: ${Math.random() * 0.5}s;
          --dx: ${dx}px;
        `;
        document.body.appendChild(c);
        setTimeout(() => c.remove(), 6000);
      }, i * 20);
    }
  }

  /* ── Хат мәтіні ── */
  const lines = [
    { t: "Құрметті 9 «Д» сыныбының ару қыздары! 🌷", c: "header" },
    { t: "" },
    { t: "Сіздерді 8 наурыз –" },
    { t: "Халықаралық әйелдер мерекесіне арналған" },
    { t: "мерекелік кешке шақырамыз!" },
    { t: "" },
    { t: "🗓 Кеш 6 наурыз күні сағат 18:00-де" },
    { t: "📍 Мирастың үйінде өтеді." },
    { t: "" },
    { t: "Сіздердің күлімсіреген жүздеріңіз" },
    { t: "кешімізді одан әрі жарқын етеді!" },
    { t: "" },
    { t: "Келулеріңізді асыға күтеміз! 💐" },
    { t: "" },
    { t: "Ізгі ниетпен,", c: "footer" },
    { t: "9 «Д» сыныбының жігіттері 💙", c: "footer" },
  ];

  const envScene      = document.getElementById('envScene');
  const envFlap       = document.getElementById('envFlap');
  const seal          = document.getElementById('seal');
  const envelopeStage = document.getElementById('envelope-stage');
  const letterStage   = document.getElementById('letter-stage');
  const letterContent = document.getElementById('letterContent');
  const flowersDiv    = document.getElementById('flowers');

  let opened = false;

  envScene.addEventListener('click', () => {
    if (opened) return;
    opened = true;

    envFlap.classList.add('open');
    setTimeout(() => { seal.style.opacity = '0'; }, 350);

    setTimeout(() => {
      envelopeStage.style.opacity = '0';
      setTimeout(() => {
        envelopeStage.style.display = 'none';
        letterStage.style.display = 'block';

        setTimeout(() => {
          letterStage.style.opacity = '1';
          launchConfetti();
          setTimeout(buildAndType, 400);
        }, 60);
      }, 800);
    }, 900);
  });

  function buildAndType() {
    const elements = lines.map(l => {
      const div = document.createElement('div');
      div.className = 'line ' + (l.c || '');
      div.classList.add('visible');
      letterContent.appendChild(div);
      return { el: div, text: l.t };
    });

    let idx = 0;

    function typeNext() {
      if (idx >= elements.length) {
        setTimeout(() => { flowersDiv.style.opacity = '1'; }, 500);
        return;
      }

      const { el, text } = elements[idx++];

      if (!text) {
        el.style.height = '12px';
        setTimeout(typeNext, 100);
        return;
      }

      el.classList.add('typing');
      let ci = 0;
      const speed = text.length > 28 ? 36 : 50;

      const timer = setInterval(() => {
        ci++;
        el.textContent = text.slice(0, ci);
        if (ci >= text.length) {
          clearInterval(timer);
          el.classList.remove('typing');
          setTimeout(typeNext, 200);
        }
      }, speed);
    }

    typeNext();
  }
</script>
</body>
</html>
