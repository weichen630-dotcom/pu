<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>HUNTR/X《Golden》小一雙語互動課（含注音）</title>
  <style>
    :root {
      --bg: #0f1021;
      --card: #1a1d36;
      --card-2: #242849;
      --gold: #f5c542;
      --gold-dark: #c99714;
      --pink: #ff6b9d;
      --mint: #4de2c2;
      --text: #f7f7fb;
      --muted: #b4b8d6;
    }

    * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "PingFang TC", "Microsoft JhengHei", sans-serif;
      background: radial-gradient(circle at top, #252954 0%, var(--bg) 55%);
      color: var(--text);
      min-height: 100dvh;
      padding: 12px 12px 32px;
      touch-action: manipulation;
    }

    /* 注音排版樣式 */
    ruby {
      ruby-position: over;
      ruby-align: center;
      line-height: 2.1;
    }
    rt {
      font-size: 0.56em;
      font-weight: 700;
      color: rgba(255, 255, 255, 0.88);
      letter-spacing: 0;
    }
    .gold-rt rt, .listen-btn rt, .tab-btn.active rt, .radar-gold rt {
      color: #2b2100;
    }

    .app { max-width: 760px; margin: 0 auto; }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }

    h1 { font-size: 1.15rem; margin: 0; color: var(--gold); }

    .pill-btn {
      border: none;
      border-radius: 999px;
      padding: 8px 14px;
      font-size: 0.88rem;
      font-weight: 700;
      cursor: pointer;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.12);
    }

    .pill-btn.gold { background: var(--gold); color: #1b1605; }

    .video-card {
      background: var(--card);
      border-radius: 18px;
      padding: 10px;
      border: 1px solid rgba(245, 197, 66, 0.28);
      margin-bottom: 12px;
      box-shadow: 0 10px 28px rgba(0,0,0,0.35);
    }

    .video-wrap {
      position: relative;
      width: 100%;
      padding-top: 56.25%;
      border-radius: 12px;
      overflow: hidden;
      background: #000;
    }

    .video-wrap iframe {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: 0;
    }

    .hint {
      margin: 8px 2px 0;
      font-size: 0.88rem;
      color: var(--muted);
      text-align: center;
      line-height: 2;
    }

    .tabs {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-bottom: 12px;
    }

    .tab-btn {
      border: none;
      border-radius: 14px;
      padding: 10px 4px;
      font-size: 0.92rem;
      font-weight: 800;
      cursor: pointer;
      background: var(--card);
      color: var(--muted);
      border-bottom: 4px solid #101224;
    }

    .tab-btn.active {
      background: var(--gold);
      color: #1c1604;
      border-bottom-color: var(--gold-dark);
    }

    .panel {
      display: none;
      background: var(--card);
      border-radius: 18px;
      padding: 14px;
      border: 1px solid rgba(255,255,255,0.08);
    }

    .panel.active { display: block; }

    .step-title {
      font-size: 1.05rem;
      font-weight: 800;
      color: var(--gold);
      margin: 0 0 8px;
      text-align: center;
      line-height: 2;
    }

    .learn-list {
      display: flex;
      flex-direction: column;
      gap: 10px;
      margin-top: 10px;
    }

    .learn-card {
      background: var(--card-2);
      border-radius: 16px;
      padding: 12px 14px;
      border: 2px solid rgba(255,255,255,0.1);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      cursor: pointer;
    }

    .learn-card.learned {
      border-color: var(--mint);
      background: rgba(77, 226, 194, 0.12);
    }

    .learn-left {
      display: flex;
      flex-direction: column;
      gap: 2px;
    }

    .learn-word {
      font-size: 1.35rem;
      font-weight: 900;
      color: var(--gold);
    }

    .learn-zh {
      font-size: 1.05rem;
      font-weight: 800;
      color: #fff;
    }

    .learn-action {
      font-size: 0.88rem;
      color: var(--muted);
    }

    .listen-btn {
      border: none;
      border-radius: 12px;
      padding: 10px 14px;
      font-size: 0.95rem;
      font-weight: 800;
      background: var(--gold);
      color: #1c1604;
      cursor: pointer;
      white-space: nowrap;
    }

    .next-btn {
      width: 100%;
      margin-top: 14px;
      border: none;
      border-radius: 14px;
      padding: 12px;
      font-size: 1rem;
      font-weight: 900;
      background: linear-gradient(90deg, var(--mint), #32b8d4);
      color: #092026;
      cursor: pointer;
    }
    .next-btn rt { color: #092026; }

    .energy-meta {
      display: flex;
      justify-content: space-between;
      font-size: 0.92rem;
      margin-bottom: 8px;
      color: var(--gold);
      font-weight: 700;
      align-items: center;
    }

    .energy-bar-wrap {
      background: #101224;
      border-radius: 999px;
      height: 16px;
      overflow: hidden;
      margin-bottom: 12px;
      border: 1px solid rgba(245, 197, 66, 0.35);
    }

    .energy-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--pink), var(--gold), var(--mint));
      transition: width 0.25s ease;
    }

    .radar-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }

    .radar-btn {
      border: none;
      border-radius: 18px;
      padding: 14px 6px;
      color: #fff;
      font-weight: 900;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 4px;
    }

    .radar-btn:active { transform: translateY(4px) scale(0.97); }
    .radar-up { background: linear-gradient(180deg, #4b8bff, #2d59c9); box-shadow: 0 6px 0 #1b3885; }
    .radar-shine { background: linear-gradient(180deg, #ff7eb3, #d93f7c); box-shadow: 0 6px 0 #8f224e; }
    .radar-gold { background: linear-gradient(180deg, #ffd859, #e3a712); color: #241900; box-shadow: 0 6px 0 #996e00; }

    .radar-word { font-size: 1.18rem; }
    .radar-sub { font-size: 0.92rem; font-weight: 800; }
    .radar-count {
      background: rgba(0,0,0,0.28);
      padding: 2px 10px;
      border-radius: 999px;
      font-size: 0.88rem;
      margin-top: 2px;
    }
    .radar-gold .radar-count { background: rgba(36,25,0,0.18); color: #241900; }

    .quiz-q {
      font-size: 1.25rem;
      font-weight: 900;
      margin: 8px 0 12px;
      text-align: center;
      line-height: 2.1;
    }

    .options {
      display: grid;
      grid-template-columns: 1fr;
      gap: 10px;
    }

    .opt-btn {
      border: none;
      border-radius: 14px;
      padding: 14px;
      font-size: 1.15rem;
      font-weight: 900;
      background: var(--card-2);
      color: var(--text);
      border-bottom: 4px solid #12152b;
      cursor: pointer;
    }

    .opt-btn.correct { background: #1f8a65; border-bottom-color: #135941; }
    .opt-btn.wrong { background: #a83c59; border-bottom-color: #6b2236; }

    .quiz-feedback {
      margin-top: 10px;
      text-align: center;
      font-size: 1.05rem;
      font-weight: 800;
      min-height: 2em;
      color: var(--gold);
    }

    .spark {
      position: fixed;
      pointer-events: none;
      font-size: 1.4rem;
      animation: fly 0.7s ease-out forwards;
      z-index: 99;
    }

    @keyframes fly {
      0% { opacity: 1; transform: translate(0,0) scale(1); }
      100% { opacity: 0; transform: translate(var(--dx), var(--dy)) scale(0.4); }
    }

    footer {
      margin-top: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.92rem;
      color: var(--muted);
      padding: 0 4px;
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <h1>《Golden》<ruby>小<rt>ㄒㄧㄠˇ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>雙<rt>ㄕㄨㄤ</rt></ruby><ruby>語<rt>ㄩˇ</rt></ruby><ruby>課<rt>ㄎㄜˋ</rt></ruby></h1>
      <button class="pill-btn gold gold-rt" onclick="testAudio()">
        <ruby>測<rt>ㄘㄜˋ</rt></ruby><ruby>試<rt>ㄕˋ</rt></ruby><ruby>聲<rt>ㄕㄥ</rt></ruby><ruby>音<rt>ㄧㄣ</rt></ruby>
      </button>
    </header>

    <section class="video-card">
      <div class="video-wrap">
        <iframe
          src="https://www.youtube.com/embed/yebNIHKAC4A?rel=0&playsinline=1"
          title="Golden Official Lyric Video"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>
      <p class="hint">
        <ruby>順<rt>ㄕㄨㄣˋ</rt></ruby><ruby>序<rt>ㄒㄩˋ</rt></ruby>：1 <ruby>先<rt>ㄒㄧㄢ</rt></ruby><ruby>認<rt>ㄖㄣˋ</rt></ruby><ruby>識<rt>ㄕˋ</rt></ruby> → 2 <ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>歌<rt>ㄍㄜ</rt></ruby><ruby>拍<rt>ㄆㄞ</rt></ruby><ruby>拍<rt>ㄆㄞ</rt></ruby> → 3 <ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>音<rt>ㄧㄣ</rt></ruby><ruby>找<rt>ㄓㄠˇ</rt></ruby><ruby>字<rt>ㄗˋ</rt></ruby>
      </p>
    </section>

    <nav class="tabs">
      <button class="tab-btn active" onclick="switchTab('learn', this)">
        1. <ruby>先<rt>ㄒㄧㄢ</rt></ruby><ruby>認<rt>ㄖㄣˋ</rt></ruby><ruby>識<rt>ㄕˋ</rt></ruby>
      </button>
      <button class="tab-btn" onclick="switchTab('radar', this)">
        2. <ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>歌<rt>ㄍㄜ</rt></ruby><ruby>拍<rt>ㄆㄞ</rt></ruby><ruby>拍<rt>ㄆㄞ</rt></ruby>
      </button>
      <button class="tab-btn" onclick="switchTab('quiz', this)">
        3. <ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>音<rt>ㄧㄣ</rt></ruby><ruby>找<rt>ㄓㄠˇ</rt></ruby><ruby>字<rt>ㄗˋ</rt></ruby>
      </button>
    </nav>

    <!-- 1. 先認識單字（含注音） -->
    <section id="tab-learn" class="panel active">
      <p class="step-title">
        <ruby>先<rt>ㄒㄧㄢ</rt></ruby><ruby>點<rt>ㄉㄧㄢˇ</rt></ruby> 3 <ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>字<rt>ㄗˋ</rt></ruby>，<ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>發<rt>ㄈㄚ</rt></ruby><ruby>音<rt>ㄧㄣ</rt></ruby>、<ruby>做<rt>ㄗㄨㄛˋ</rt></ruby><ruby>動<rt>ㄉㄨㄥˋ</rt></ruby><ruby>作<rt>ㄗㄨㄛˋ</rt></ruby>！
      </p>
      <div class="learn-list">
        <div class="learn-card" id="lc-up" onclick="learnWord('up')">
          <div class="learn-left">
            <span class="learn-word">UP</span>
            <span class="learn-zh"><ruby>往<rt>ㄨㄤˇ</rt></ruby><ruby>上<rt>ㄕㄤˋ</rt></ruby></span>
            <span class="learn-action"><ruby>動<rt>ㄉㄨㄥˋ</rt></ruby><ruby>作<rt>ㄗㄨㄛˋ</rt></ruby>：<ruby>雙<rt>ㄕㄨㄤ</rt></ruby><ruby>手<rt>ㄕㄡˇ</rt></ruby><ruby>舉<rt>ㄐㄩˇ</rt></ruby><ruby>高<rt>ㄍㄠ</rt></ruby>！</span>
          </div>
          <button class="listen-btn">🔊 <ruby>聽<rt>ㄊㄧㄥ</rt></ruby></button>
        </div>

        <div class="learn-card" id="lc-shine" onclick="learnWord('shine')">
          <div class="learn-left">
            <span class="learn-word">SHININ'</span>
            <span class="learn-zh"><ruby>閃<rt>ㄕㄢˇ</rt></ruby><ruby>亮<rt>ㄌㄧㄤˋ</rt></ruby><ruby>亮<rt>ㄌㄧㄤˋ</rt></ruby></span>
            <span class="learn-action"><ruby>動<rt>ㄉㄨㄥˋ</rt></ruby><ruby>作<rt>ㄗㄨㄛˋ</rt></ruby>：<ruby>雙<rt>ㄕㄨㄤ</rt></ruby><ruby>手<rt>ㄕㄡˇ</rt></ruby><ruby>打<rt>ㄉㄚˇ</rt></ruby><ruby>開<rt>ㄎㄞ</rt></ruby><ruby>像<rt>ㄒㄧㄤˋ</rt></ruby><ruby>星<rt>ㄒㄧㄥ</rt></ruby><ruby>星<rt>ㄒㄧㄥ</rt></ruby>！</span>
          </div>
          <button class="listen-btn">🔊 <ruby>聽<rt>ㄊㄧㄥ</rt></ruby></button>
        </div>

        <div class="learn-card" id="lc-gold" onclick="learnWord('gold')">
          <div class="learn-left">
            <span class="learn-word">GOLDEN</span>
            <span class="learn-zh"><ruby>金<rt>ㄐㄧㄣ</rt></ruby><ruby>色<rt>ㄙㄜˋ</rt></ruby></span>
            <span class="learn-action"><ruby>動<rt>ㄉㄨㄥˋ</rt></ruby><ruby>作<rt>ㄗㄨㄛˋ</rt></ruby>：<ruby>雙<rt>ㄕㄨㄤ</rt></ruby><ruby>手<rt>ㄕㄡˇ</rt></ruby><ruby>比<rt>ㄅㄧˇ</rt></ruby><ruby>愛<rt>ㄞˋ</rt></ruby><ruby>心<rt>ㄒㄧㄣ</rt></ruby>！</span>
          </div>
          <button class="listen-btn">🔊 <ruby>聽<rt>ㄊㄧㄥ</rt></ruby></button>
        </div>
      </div>

      <button class="next-btn" onclick="goRadar()">
        <ruby>去<rt>ㄑㄩˋ</rt></ruby>「2. <ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>歌<rt>ㄍㄜ</rt></ruby><ruby>拍<rt>ㄆㄞ</rt></ruby><ruby>拍<rt>ㄆㄞ</rt></ruby>」▶
      </button>
    </section>

    <!-- 2. 聽歌搶拍 -->
    <section id="tab-radar" class="panel">
      <div class="energy-meta">
        <span><ruby>能<rt>ㄋㄥˊ</rt></ruby><ruby>量<rt>ㄌㄧㄤˋ</rt></ruby>：<span id="totalEnergy">0</span> / 10</span>
        <span id="goalText"><ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>到<rt>ㄉㄠˋ</rt></ruby><ruby>就<rt>ㄐㄧㄡˋ</rt></ruby><ruby>拍<rt>ㄆㄞ</rt></ruby>！</span>
      </div>
      <div class="energy-bar-wrap">
        <div id="energyBar" class="energy-bar"></div>
      </div>

      <div class="radar-grid">
        <button class="radar-btn radar-up" onclick="hitWord('up', this, event)">
          <span class="radar-word">UP</span>
          <span class="radar-sub"><ruby>往<rt>ㄨㄤˇ</rt></ruby><ruby>上<rt>ㄕㄤˋ</rt></ruby></span>
          <span class="radar-count" id="cnt-up">0</span>
        </button>
        <button class="radar-btn radar-shine" onclick="hitWord('shine', this, event)">
          <span class="radar-word">SHININ'</span>
          <span class="radar-sub"><ruby>閃<rt>ㄕㄢˇ</rt></ruby><ruby>亮<rt>ㄌㄧㄤˋ</rt></ruby></span>
          <span class="radar-count" id="cnt-shine">0</span>
        </button>
        <button class="radar-btn radar-gold" onclick="hitWord('gold', this, event)">
          <span class="radar-word">GOLDEN</span>
          <span class="radar-sub"><ruby>金<rt>ㄐㄧㄣ</rt></ruby><ruby>色<rt>ㄙㄜˋ</rt></ruby></span>
          <span class="radar-count" id="cnt-gold">0</span>
        </button>
      </div>
    </section>

    <!-- 3. 聽音找字（15 題隨機洗牌） -->
    <section id="tab-quiz" class="panel">
      <p class="step-title" id="quizTag">第 1 / 15 題</p>
      <div class="quiz-q" id="quizQ"></div>
      <div style="text-align:center; margin-bottom:12px;">
        <button class="pill-btn gold gold-rt" onclick="speakQuiz()">
          🔊 <ruby>再<rt>ㄗㄞˋ</rt></ruby><ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>次<rt>ㄘˋ</rt></ruby>
        </button>
      </div>
      <div class="options" id="quizOpts"></div>
      <div class="quiz-feedback" id="quizFeedback"></div>
    </section>

    <footer>
      <span><ruby>星<rt>ㄒㄧㄥ</rt></ruby><ruby>星<rt>ㄒㄧㄥ</rt></ruby>：<strong id="starCount" style="color:var(--gold);">0</strong> <ruby>顆<rt>ㄎㄜ</rt></ruby></span>
      <button class="pill-btn" onclick="resetAll()">
        <ruby>重<rt>ㄔㄨㄥˊ</rt></ruby><ruby>新<rt>ㄒㄧㄣ</rt></ruby><ruby>開<rt>ㄎㄞ</rt></ruby><ruby>始<rt>ㄕˇ</rt></ruby>
      </button>
    </footer>
  </div>

  <script>
    let audioCtx = null;
    function ensureAudio() {
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        if (AC) audioCtx = new AC();
      }
      if (audioCtx && audioCtx.state === 'suspended') audioCtx.resume();
    }

    function beep(freq = 523.25, dur = 0.14, type = 'triangle', vol = 0.25) {
      ensureAudio();
      if (!audioCtx) return;
      const osc = audioCtx.createOscillator();
      const gain = audioCtx.createGain();
      osc.type = type;
      osc.frequency.value = freq;
      gain.gain.setValueAtTime(vol, audioCtx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + dur);
      osc.connect(gain);
      gain.connect(audioCtx.destination);
      osc.start();
      osc.stop(audioCtx.currentTime + dur);
    }

    function playWin() {
      beep(523.25, 0.12);
      setTimeout(() => beep(659.25, 0.12), 90);
      setTimeout(() => beep(783.99, 0.2), 180);
    }

    function speak(text, lang = 'en-US') {
      if (!('speechSynthesis' in window)) return;
      window.speechSynthesis.cancel();
      const u = new SpeechSynthesisUtterance(text);
      u.lang = lang;
      u.rate = 0.85;
      u.pitch = 1.0;
      window.speechSynthesis.speak(u);
    }

    function testAudio() {
      playWin();
      speak('準備好了嗎？我們先認識三個字！', 'zh-TW');
    }

    let stars = Number(localStorage.getItem('golden_stars_v4') || 0);
    document.getElementById('starCount').textContent = stars;
    function addStar() {
      stars++;
      localStorage.setItem('golden_stars_v4', stars);
      document.getElementById('starCount').textContent = stars;
    }

    function switchTab(name, btn) {
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
      document.getElementById('tab-' + name).classList.add('active');
      if (name === 'quiz') { renderQuiz(); speakQuiz(); }
    }

    function goRadar() {
      const btn = document.querySelectorAll('.tab-btn')[1];
      switchTab('radar', btn);
      playWin();
    }

    // 1. 先認識
    const learned = { up: false, shine: false, gold: false };
    function learnWord(key) {
      beep(659.25, 0.1);
      speak(key === 'shine' ? 'shining' : key === 'gold' ? 'golden' : 'up', 'en-US');
      if (!learned[key]) {
        learned[key] = true;
        document.getElementById('lc-' + key).classList.add('learned');
        addStar();
      }
    }

    // 2. 聽歌拍拍
    let counts = { up: 0, shine: 0, gold: 0 };
    let goalDone = false;

    function spawnSparks(x, y) {
      for (let i = 0; i < 6; i++) {
        const el = document.createElement('span');
        el.className = 'spark';
        el.textContent = i % 2 === 0 ? '★' : '♪';
        el.style.color = i % 2 === 0 ? '#f5c542' : '#ff8fb8';
        el.style.left = x + 'px';
        el.style.top = y + 'px';
        const a = (Math.PI * 2 * i) / 6;
        el.style.setProperty('--dx', `${Math.cos(a) * 55}px`);
        el.style.setProperty('--dy', `${Math.sin(a) * 55 - 15}px`);
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 700);
      }
    }

    function hitWord(key, btn, e) {
      counts[key]++;
      const freqs = { up: 523.25, shine: 659.25, gold: 783.99 };
      beep(freqs[key], 0.14);
      const r = btn.getBoundingClientRect();
      spawnSparks(e.clientX || r.left + r.width / 2, e.clientY || r.top + r.height / 2);

      document.getElementById('cnt-' + key).textContent = counts[key];
      const total = counts.up + counts.shine + counts.gold;
      document.getElementById('totalEnergy').textContent = total;
      document.getElementById('energyBar').style.width = `${Math.min(100, (total / 10) * 100)}%`;

      if (total >= 10 && !goalDone) {
        goalDone = true;
        document.getElementById('goalText').innerHTML = '<ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>棒<rt>ㄅㄤˋ</rt></ruby>！<ruby>去<rt>ㄑㄩˋ</rt></ruby><ruby>玩<rt>ㄨㄢˊ</rt></ruby> 3！';
        playWin();
        addStar();
      }
    }

    // 3. 聽音找字（15 題完整題庫：含英文單字＋小一注音辨音）
    const quizData = [
      {
        qHtml: '<ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby>「<ruby>往<rt>ㄨㄤˇ</rt></ruby><ruby>上<rt>ㄕㄤˋ</rt></ruby>」？',
        say: 'up', lang: 'en-US', opts: ['UP', 'GOLDEN', "SHININ'"], ans: 0
      },
      {
        qHtml: '<ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby>「<ruby>閃<rt>ㄕㄢˇ</rt></ruby><ruby>亮<rt>ㄌㄧㄤˋ</rt></ruby><ruby>亮<rt>ㄌㄧㄤˋ</rt></ruby>」？',
        say: 'shining', lang: 'en-US', opts: ['UP', "SHININ'", 'GOLDEN'], ans: 1
      },
      {
        qHtml: '<ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby>「<ruby>金<rt>ㄐㄧㄣ</rt></ruby><ruby>色<rt>ㄙㄜˋ</rt></ruby>」？',
        say: 'golden', lang: 'en-US', opts: ['UP', "SHININ'", 'GOLDEN'], ans: 2
      },
      {
        qHtml: '「UP」<ruby>是<rt>ㄕˋ</rt></ruby><ruby>什<rt>ㄕㄣˊ</rt></ruby><ruby>麼<rt>ㄇㄜ˙</rt></ruby><ruby>意<rt>ㄧˋ</rt></ruby><ruby>思<rt>ㄙ</rt></ruby>？',
        say: 'up', lang: 'en-US', opts: ['往上', '金色', '閃亮'], ans: 0
      },
      {
        qHtml: '「GOLDEN」<ruby>是<rt>ㄕˋ</rt></ruby><ruby>什<rt>ㄕㄣˊ</rt></ruby><ruby>麼<rt>ㄇㄜ˙</rt></ruby><ruby>意<rt>ㄧˋ</rt></ruby><ruby>思<rt>ㄙ</rt></ruby>？',
        say: 'golden', lang: 'en-US', opts: ['往上', '金色', '不要'], ans: 1
      },
      {
        qHtml: '「NO」<ruby>在<rt>ㄗㄞˋ</rt></ruby><ruby>歌<rt>ㄍㄜ</rt></ruby><ruby>裡<rt>ㄌㄧˇ</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby><ruby>什<rt>ㄕㄣˊ</rt></ruby><ruby>麼<rt>ㄇㄜ˙</rt></ruby><ruby>意<rt>ㄧˋ</rt></ruby><ruby>思<rt>ㄙ</rt></ruby>？',
        say: 'no', lang: 'en-US', opts: ['不要／沒有', '星星', '出發'], ans: 0
      },
      {
        qHtml: '<ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>下<rt>ㄒㄧㄚˋ</rt></ruby>，<ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby>「<ruby>星<rt>ㄒㄧㄥ</rt></ruby><ruby>星<rt>ㄒㄧㄥ</rt></ruby>」？',
        say: 'star', lang: 'en-US', opts: ['STAR', 'GO', 'UP'], ans: 0
      },
      {
        qHtml: '<ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>下<rt>ㄒㄧㄚˋ</rt></ruby>，<ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby>「<ruby>出<rt>ㄔㄨ</rt></ruby><ruby>發<rt>ㄈㄚ</rt></ruby>／<ruby>走<rt>ㄗㄡˇ</rt></ruby>」？',
        say: 'go', lang: 'en-US', opts: ['NO', 'GO', 'UP'], ans: 1
      },
      {
        qHtml: 'golden <ruby>跟<rt>ㄍㄣ</rt></ruby><ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>開<rt>ㄎㄞ</rt></ruby><ruby>頭<rt>ㄊㄡˊ</rt></ruby><ruby>音<rt>ㄧㄣ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>樣<rt>ㄧㄤˋ</rt></ruby>？',
        say: 'golden. go, up, no', lang: 'en-US', opts: ['GO', 'UP', 'NO'], ans: 0
      },
      {
        qHtml: 'shinin’ <ruby>跟<rt>ㄍㄣ</rt></ruby><ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>聲<rt>ㄕㄥ</rt></ruby><ruby>音<rt>ㄧㄣ</rt></ruby><ruby>最<rt>ㄗㄨㄟˋ</rt></ruby><ruby>像<rt>ㄒㄧㄤˋ</rt></ruby>？',
        say: 'star. go, star, no', lang: 'en-US', opts: ['GO', 'STAR', 'NO'], ans: 1
      },
      {
        qHtml: '「<ruby>金<rt>ㄐㄧㄣ</rt></ruby><ruby>色<rt>ㄙㄜˋ</rt></ruby>」<ruby>的<rt>ㄉㄜ˙</rt></ruby>「<ruby>金<rt>ㄐㄧㄣ</rt></ruby>」<ruby>是<rt>ㄕˋ</rt></ruby><ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>音<rt>ㄧㄣ</rt></ruby>？',
        say: '金色的金，ㄐㄧㄣ', lang: 'zh-TW', opts: ['ㄣ（前音）', 'ㄥ（後音）'], ans: 0
      },
      {
        qHtml: '「<ruby>星<rt>ㄒㄧㄥ</rt></ruby><ruby>星<rt>ㄒㄧㄥ</rt></ruby>」<ruby>的<rt>ㄉㄜ˙</rt></ruby>「<ruby>星<rt>ㄒㄧㄥ</rt></ruby>」<ruby>是<rt>ㄕˋ</rt></ruby><ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby><ruby>音<rt>ㄧㄣ</rt></ruby>？',
        say: '星星的星，ㄒㄧㄥ', lang: 'zh-TW', opts: ['ㄣ（前音）', 'ㄥ（後音）'], ans: 1
      },
      {
        qHtml: '「<ruby>往<rt>ㄨㄤˇ</rt></ruby><ruby>上<rt>ㄕㄤˋ</rt></ruby>」<ruby>的<rt>ㄉㄜ˙</rt></ruby>「<ruby>上<rt>ㄕㄤˋ</rt></ruby>」<ruby>開<rt>ㄎㄞ</rt></ruby><ruby>頭<rt>ㄊㄡˊ</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby><ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby>？',
        say: '往上的上，ㄕㄤˋ', lang: 'zh-TW', opts: ['ㄕ（捲舌）', 'ㄙ（平舌）'], ans: 0
      },
      {
        qHtml: '「<ruby>閃<rt>ㄕㄢˇ</rt></ruby><ruby>亮<rt>ㄌㄧㄤˋ</rt></ruby>」<ruby>的<rt>ㄉㄜ˙</rt></ruby>「<ruby>閃<rt>ㄕㄢˇ</rt></ruby>」<ruby>結<rt>ㄐㄧㄝˊ</rt></ruby><ruby>尾<rt>ㄨㄟˇ</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby>？',
        say: '閃亮的閃，ㄕㄢˇ', lang: 'zh-TW', opts: ['ㄢ', 'ㄤ'], ans: 0
      },
      {
        qHtml: '「<ruby>金<rt>ㄐㄧㄣ</rt></ruby><ruby>色<rt>ㄙㄜˋ</rt></ruby>」<ruby>的<rt>ㄉㄜ˙</rt></ruby>「<ruby>色<rt>ㄙㄜˋ</rt></ruby>」<ruby>開<rt>ㄎㄞ</rt></ruby><ruby>頭<rt>ㄊㄡˊ</rt></ruby><ruby>是<rt>ㄕˋ</rt></ruby><ruby>哪<rt>ㄋㄚˇ</rt></ruby><ruby>個<rt>ㄍㄜ˙</rt></ruby>？',
        say: '金色的色，ㄙㄜˋ', lang: 'zh-TW', opts: ['ㄕ（捲舌）', 'ㄙ（平舌）'], ans: 1
      }
    ];

    function shuffle(arr) {
      for (let i = arr.length - 1; i > 0; i--) {
        const j = Math.floor(Math.random() * (i + 1));
        [arr[i], arr[j]] = [arr[j], arr[i]];
      }
    }
    shuffle(quizData);

    let qIdx = 0;
    let locked = false;

    function renderQuiz() {
      const item = quizData[qIdx];
      document.getElementById('quizTag').innerHTML = `<ruby>第<rt>ㄉㄧˋ</rt></ruby> ${qIdx + 1} / ${quizData.length} <ruby>題<rt>ㄊㄧˊ</rt></ruby>`;
      document.getElementById('quizQ').innerHTML = item.qHtml;
      document.getElementById('quizFeedback').textContent = '';
      locked = false;

      const wrap = document.getElementById('quizOpts');
      wrap.innerHTML = '';
      item.opts.forEach((label, idx) => {
        const b = document.createElement('button');
        b.className = 'opt-btn';
        b.textContent = label;
        b.onclick = () => checkAns(idx, b);
        wrap.appendChild(b);
      });
    }

    function speakQuiz() {
      const item = quizData[qIdx];
      speak(item.say, item.lang);
    }

    function checkAns(idx, btn) {
      if (locked) return;
      const item = quizData[qIdx];
      const fb = document.getElementById('quizFeedback');
      if (idx === item.ans) {
        locked = true;
        btn.classList.add('correct');
        playWin();
        fb.innerHTML = '<ruby>答<rt>ㄉㄚˊ</rt></ruby><ruby>對<rt>ㄉㄨㄟˋ</rt></ruby><ruby>了<rt>ㄌㄜ˙</rt></ruby>！<ruby>好<rt>ㄏㄠˇ</rt></ruby><ruby>棒<rt>ㄅㄤˋ</rt></ruby>！';
        addStar();
        setTimeout(() => {
          qIdx = (qIdx + 1) % quizData.length;
          renderQuiz();
          speakQuiz();
        }, 1050);
      } else {
        btn.classList.add('wrong');
        beep(240, 0.14, 'sawtooth', 0.12);
        fb.innerHTML = '<ruby>再<rt>ㄗㄞˋ</rt></ruby><ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>一<rt>ㄧ</rt></ruby><ruby>次<rt>ㄘˋ</rt></ruby><ruby>喔<rt>ㄛ</rt></ruby>！';
        speakQuiz();
        setTimeout(() => btn.classList.remove('wrong'), 500);
      }
    }

    function resetAll() {
      counts = { up: 0, shine: 0, gold: 0 };
      goalDone = false;
      ['up', 'shine', 'gold'].forEach(k => {
        document.getElementById('cnt-' + k).textContent = 0;
        learned[k] = false;
        document.getElementById('lc-' + k).classList.remove('learned');
      });
      document.getElementById('totalEnergy').textContent = 0;
      document.getElementById('energyBar').style.width = '0%';
      document.getElementById('goalText').innerHTML = '<ruby>聽<rt>ㄊㄧㄥ</rt></ruby><ruby>到<rt>ㄉㄠˋ</rt></ruby><ruby>就<rt>ㄐㄧㄡˋ</rt></ruby><ruby>拍<rt>ㄆㄞ</rt></ruby>！';
      stars = 0;
      localStorage.setItem('golden_stars_v4', 0);
      document.getElementById('starCount').textContent = 0;
      shuffle(quizData);
      qIdx = 0;
    }
  </script>
</body>
</html>