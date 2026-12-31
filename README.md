<!DOCTYPE html>
<html lang="zh-Hant">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, viewport-fit=cover" />
  <title>HUNTR/X《Golden》邊聽邊學任務板</title>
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

    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      margin: 0;
      font-family: -apple-system, BlinkMacSystemFont, "PingFang TC", "Microsoft JhengHei", sans-serif;
      background: radial-gradient(circle at top, #252954 0%, var(--bg) 55%);
      color: var(--text);
      min-height: 100dvh;
      padding: 12px 12px 32px;
      touch-action: manipulation;
    }

    .app {
      max-width: 760px;
      margin: 0 auto;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 10px;
      flex-wrap: wrap;
    }

    h1 {
      font-size: 1.15rem;
      margin: 0;
      color: var(--gold);
      letter-spacing: 0.5px;
    }

    .top-actions {
      display: flex;
      gap: 8px;
    }

    .pill-btn {
      border: none;
      border-radius: 999px;
      padding: 8px 12px;
      font-size: 0.85rem;
      font-weight: 700;
      cursor: pointer;
      background: var(--card-2);
      color: var(--text);
      border: 1px solid rgba(255,255,255,0.12);
    }

    .pill-btn.gold {
      background: var(--gold);
      color: #1b1605;
    }

    .video-card {
      background: var(--card);
      border-radius: 18px;
      padding: 10px;
      border: 1px solid rgba(245, 197, 66, 0.28);
      margin-bottom: 12px;
      box-shadow: 0 10px 28px rgba(0, 0, 0, 0.35);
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

    .ver-row {
      display: flex;
      gap: 6px;
      margin-top: 8px;
      overflow-x: auto;
      padding-bottom: 2px;
    }

    .ver-btn {
      flex: 1;
      white-space: nowrap;
      border: 1px solid rgba(255,255,255,0.14);
      background: var(--card-2);
      color: var(--muted);
      padding: 7px 10px;
      border-radius: 10px;
      font-size: 0.8rem;
      font-weight: 600;
      cursor: pointer;
    }

    .ver-btn.active {
      background: rgba(245, 197, 66, 0.18);
      border-color: var(--gold);
      color: var(--gold);
    }

    .hint {
      margin: 8px 2px 0;
      font-size: 0.82rem;
      color: var(--muted);
      text-align: center;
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
      padding: 12px 6px;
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

    .panel.active {
      display: block;
    }

    /* 分頁一：關鍵字雷達 */
    .energy-bar-wrap {
      background: #101224;
      border-radius: 999px;
      height: 18px;
      overflow: hidden;
      margin-bottom: 10px;
      border: 1px solid rgba(245, 197, 66, 0.35);
    }

    .energy-bar {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--pink), var(--gold), var(--mint));
      transition: width 0.25s ease;
    }

    .energy-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.88rem;
      margin-bottom: 12px;
      color: var(--gold);
      font-weight: 700;
    }

    .radar-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }

    .radar-btn {
      position: relative;
      border: none;
      border-radius: 18px;
      padding: 16px 8px;
      color: #fff;
      font-weight: 900;
      cursor: pointer;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 6px;
      transition: transform 0.08s ease;
    }

    .radar-btn:active {
      transform: translateY(4px) scale(0.97);
    }

    .radar-up {
      background: linear-gradient(180deg, #4b8bff, #2d59c9);
      box-shadow: 0 6px 0 #1b3885;
    }

    .radar-shine {
      background: linear-gradient(180deg, #ff7eb3, #d93f7c);
      box-shadow: 0 6px 0 #8f224e;
    }

    .radar-gold {
      background: linear-gradient(180deg, #ffd859, #e3a712);
      color: #241900;
      box-shadow: 0 6px 0 #996e00;
    }

    .radar-word {
      font-size: 1.25rem;
      letter-spacing: 0.5px;
    }

    .radar-sub {
      font-size: 0.78rem;
      font-weight: 700;
      opacity: 0.92;
      text-align: center;
    }

    .radar-count {
      background: rgba(0, 0, 0, 0.28);
      color: #fff;
      padding: 2px 10px;
      border-radius: 999px;
      font-size: 0.9rem;
    }

    .radar-gold .radar-count {
      background: rgba(36, 25, 0, 0.18);
      color: #241900;
    }

    .banner {
      display: none;
      margin-top: 12px;
      padding: 10px;
      border-radius: 12px;
      background: rgba(245, 197, 66, 0.16);
      border: 1px solid var(--gold);
      color: var(--gold);
      text-align: center;
      font-weight: 800;
      font-size: 1rem;
    }

    .banner.show {
      display: block;
    }

    .spark {
      position: fixed;
      pointer-events: none;
      font-size: 1.4rem;
      animation: fly 0.7s ease-out forwards;
      z-index: 99;
    }

    @keyframes fly {
      0% { opacity: 1; transform: translate(0, 0) scale(1); }
      100% { opacity: 0; transform: translate(var(--dx), var(--dy)) scale(0.4); }
    }

    /* 分頁二：小測驗 */
    .quiz-tag {
      display: inline-block;
      background: rgba(77, 226, 194, 0.18);
      color: var(--mint);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 0.78rem;
      font-weight: 700;
      margin-bottom: 8px;
    }

    .quiz-q {
      font-size: 1.15rem;
      font-weight: 800;
      margin: 6px 0 12px;
      line-height: 1.45;
    }

    .speak-row {
      margin-bottom: 12px;
    }

    .options {
      display: grid;
      grid-template-columns: 1fr;
      gap: 9px;
    }

    .opt-btn {
      border: none;
      border-radius: 14px;
      padding: 13px 14px;
      font-size: 1.05rem;
      font-weight: 800;
      background: var(--card-2);
      color: var(--text);
      border-bottom: 4px solid #12152b;
      cursor: pointer;
      text-align: left;
    }

    .opt-btn.correct {
      background: #1f8a65;
      border-bottom-color: #135941;
    }

    .opt-btn.wrong {
      background: #a83c59;
      border-bottom-color: #6b2236;
    }

    .quiz-feedback {
      margin-top: 10px;
      font-size: 0.95rem;
      font-weight: 700;
      min-height: 1.4em;
      color: var(--gold);
    }

    /* 分頁三：換我考爸媽 */
    .flip-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 10px;
    }

    .flip-card {
      background: var(--card-2);
      border-radius: 16px;
      padding: 16px 8px;
      text-align: center;
      border: 2px solid rgba(245, 197, 66, 0.35);
      cursor: pointer;
      min-height: 140px;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      gap: 8px;
    }

    .flip-card.flipped {
      background: #2b2447;
      border-color: var(--mint);
    }

    .flip-main {
      font-size: 1.25rem;
      font-weight: 900;
      color: var(--gold);
    }

    .flip-sub {
      font-size: 0.85rem;
      color: var(--text);
      line-height: 1.35;
    }

    .mini-speak {
      border: none;
      border-radius: 999px;
      padding: 5px 10px;
      font-size: 0.78rem;
      font-weight: 700;
      background: rgba(255,255,255,0.14);
      color: #fff;
      cursor: pointer;
    }

    footer {
      margin-top: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-size: 0.88rem;
      color: var(--muted);
      padding: 0 4px;
    }

    @media (max-width: 440px) {
      .radar-word { font-size: 1.05rem; }
      .radar-btn { padding: 14px 4px; }
      .flip-main { font-size: 1.08rem; }
    }
  </style>
</head>
<body>
  <div class="app">
    <header>
      <h1>HUNTR/X《Golden》邊聽邊學任務板</h1>
      <div class="top-actions">
        <button class="pill-btn gold" onclick="testAudio()">測試音效</button>
        <button class="pill-btn" onclick="resetRadar()">歸零</button>
      </div>
    </header>

    <section class="video-card">
      <div class="video-wrap">
        <iframe
          id="ytPlayer"
          src="https://www.youtube.com/embed/yebNIHKAC4A?rel=0&playsinline=1"
          title="Golden Official Lyric Video"
          allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
          allowfullscreen>
        </iframe>
      </div>
      <div class="ver-row">
        <button class="ver-btn active" onclick="switchVideo('yebNIHKAC4A', this)">官方完整歌詞版 (3:19)</button>
        <button class="ver-btn" onclick="switchVideo('JPVwrfEznak', this)">英文短版滾動 (0:34)</button>
        <button class="ver-btn" onclick="switchVideo('ZNkho7myX8Y', this)">韓中字單詞版 (3:32)</button>
      </div>
      <p class="hint">按上方播放鍵聽原唱，聽到關鍵字立刻拍下面大按鈕！（iPhone 請先關閉側邊靜音鍵）</p>
    </section>

    <nav class="tabs">
      <button class="tab-btn active" onclick="switchTab('radar', this)">關鍵字雷達</button>
      <button class="tab-btn" onclick="switchTab('quiz', this)">Phonics 小測驗</button>
      <button class="tab-btn" onclick="switchTab('flip', this)">換我考爸媽</button>
    </nav>

    <!-- 分頁一：關鍵字雷達 -->
    <section id="tab-radar" class="panel active">
      <div class="energy-meta">
        <span>燦金能量：<span id="totalEnergy">0</span> / 15</span>
        <span id="comboText">連擊 Combo：0</span>
      </div>
      <div class="energy-bar-wrap">
        <div id="energyBar" class="energy-bar"></div>
      </div>

      <div class="radar-grid">
        <button class="radar-btn radar-up" onclick="hitWord('up', this, event)">
          <span class="radar-word">UP</span>
          <span class="radar-sub">往上 / 舉高雙手</span>
          <span class="radar-count" id="cnt-up">0</span>
        </button>
        <button class="radar-btn radar-shine" onclick="hitWord('shine', this, event)">
          <span class="radar-word">SHININ'</span>
          <span class="radar-sub">閃亮 / 雙手發光</span>
          <span class="radar-count" id="cnt-shine">0</span>
        </button>
        <button class="radar-btn radar-gold" onclick="hitWord('gold', this, event)">
          <span class="radar-word">GOLDEN</span>
          <span class="radar-sub">燦金 / 比愛心</span>
          <span class="radar-count" id="cnt-gold">0</span>
        </button>
      </div>

      <div id="goalBanner" class="banner">黃金舞台達成！可以切到「Phonics 小測驗」挑戰囉！</div>
    </section>

    <!-- 分頁二：Phonics 與 ㄣ/ㄥ 延伸小測驗 -->
    <section id="tab-quiz" class="panel">
      <div class="quiz-tag" id="quizTag">第 1 / 6 題</div>
      <div class="quiz-q" id="quizQ">載入中...</div>
      <div class="speak-row">
        <button class="pill-btn gold" onclick="speakQuiz()">再聽一次題目發音</button>
      </div>
      <div class="options" id="quizOpts"></div>
      <div class="quiz-feedback" id="quizFeedback"></div>
    </section>

    <!-- 分頁三：換我考爸媽 -->
    <section id="tab-flip" class="panel">
      <p class="hint" style="margin:0 0 12px;">歌播完後點卡片翻面，換你當小老師考爸媽！</p>
      <div class="flip-grid">
        <div class="flip-card" onclick="toggleFlip(this, 0)">
          <div class="flip-main">UP</div>
          <div class="flip-sub">點我翻面看答案</div>
          <button class="mini-speak" onclick="event.stopPropagation(); speak('up', 'en-US')">聽發音</button>
        </div>
        <div class="flip-card" onclick="toggleFlip(this, 1)">
          <div class="flip-main">SHININ'</div>
          <div class="flip-sub">點我翻面看答案</div>
          <button class="mini-speak" onclick="event.stopPropagation(); speak('shining', 'en-US')">聽發音</button>
        </div>
        <div class="flip-card" onclick="toggleFlip(this, 2)">
          <div class="flip-main">GOLDEN</div>
          <div class="flip-sub">點我翻面看答案</div>
          <button class="mini-speak" onclick="event.stopPropagation(); speak('golden', 'en-US')">聽發音</button>
        </div>
      </div>
    </section>

    <footer>
      <span>今日累積星星：<strong id="starCount" style="color:var(--gold);">0</strong> 顆</span>
      <button class="pill-btn" onclick="clearStars()">清除紀錄</button>
    </footer>
  </div>

  <script>
    // ---- Audio (Web Audio 合成音效) ----
    let audioCtx = null;
    function ensureAudio() {
      if (!audioCtx) {
        const AC = window.AudioContext || window.webkitAudioContext;
        if (AC) audioCtx = new AC();
      }
      if (audioCtx && audioCtx.state === 'suspended') {
        audioCtx.resume();
      }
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
      beep(523.25, 0.12, 'triangle', 0.25);
      setTimeout(() => beep(659.25, 0.12, 'triangle', 0.25), 90);
      setTimeout(() => beep(783.99, 0.22, 'triangle', 0.28), 180);
    }

    function testAudio() {
      playWin();
      speak('Golden ready! 準備好了嗎？', 'en-US');
    }

    // ---- Web Speech 清晰標準音（固定 pitch=1.0） ----
    function speak(text, lang = 'en-US') {
      if (!('speechSynthesis' in window)) return;
      window.speechSynthesis.cancel();
      const u = new SpeechSynthesisUtterance(text);
      u.lang = lang;
      u.rate = 0.9;
      u.pitch = 1.0;
      window.speechSynthesis.speak(u);
    }

    // ---- 切換影片與分頁 ----
    function switchVideo(id, btn) {
      document.getElementById('ytPlayer').src =
        `https://www.youtube.com/embed/${id}?rel=0&playsinline=1`;
      document.querySelectorAll('.ver-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
    }

    function switchTab(name, btn) {
      document.querySelectorAll('.tab-btn').forEach(b => b.classList.remove('active'));
      btn.classList.add('active');
      document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
      document.getElementById('tab-' + name).classList.add('active');
      if (name === 'quiz') renderQuiz();
    }

    // ---- 星星紀錄 ----
    let stars = Number(localStorage.getItem('golden_stars') || 0);
    document.getElementById('starCount').textContent = stars;

    function addStar(n = 1) {
      stars += n;
      localStorage.setItem('golden_stars', stars);
      document.getElementById('starCount').textContent = stars;
    }

    function clearStars() {
      stars = 0;
      localStorage.setItem('golden_stars', 0);
      document.getElementById('starCount').textContent = 0;
    }

    // ---- 分頁一：關鍵字雷達 ----
    let counts = { up: 0, shine: 0, gold: 0 };
    let combo = 0;
    let goalAwarded = false;

    function spawnSparks(x, y) {
      const icons = ['★', '✦', '♪', '◆'];
      for (let i = 0; i < 6; i++) {
        const el = document.createElement('span');
        el.className = 'spark';
        el.textContent = icons[i % icons.length];
        el.style.color = i % 2 === 0 ? '#f5c542' : '#ff8fb8';
        el.style.left = x + 'px';
        el.style.top = y + 'px';
        const angle = (Math.PI * 2 * i) / 6;
        const dist = 40 + Math.random() * 40;
        el.style.setProperty('--dx', `${Math.cos(angle) * dist}px`);
        el.style.setProperty('--dy', `${Math.sin(angle) * dist - 20}px`);
        document.body.appendChild(el);
        setTimeout(() => el.remove(), 750);
      }
    }

    function hitWord(key, btn, e) {
      counts[key]++;
      combo++;
      const freqs = { up: 523.25, shine: 659.25, gold: 783.99 };
      beep(freqs[key], 0.14, 'triangle', 0.28);

      const rect = btn.getBoundingClientRect();
      spawnSparks(e.clientX || rect.left + rect.width / 2, e.clientY || rect.top + rect.height / 2);

      document.getElementById('cnt-' + key).textContent = counts[key];
      const total = counts.up + counts.shine + counts.gold;
      document.getElementById('totalEnergy').textContent = total;
      document.getElementById('comboText').textContent = `連擊 Combo：${combo}`;
      document.getElementById('energyBar').style.width = `${Math.min(100, (total / 15) * 100)}%`;

      if (total >= 15 && !goalAwarded) {
        goalAwarded = true;
        document.getElementById('goalBanner').classList.add('show');
        playWin();
        addStar(1);
      }
    }

    function resetRadar() {
      counts = { up: 0, shine: 0, gold: 0 };
      combo = 0;
      goalAwarded = false;
      ['up', 'shine', 'gold'].forEach(k => document.getElementById('cnt-' + k).textContent = 0);
      document.getElementById('totalEnergy').textContent = 0;
      document.getElementById('comboText').textContent = '連擊 Combo：0';
      document.getElementById('energyBar').style.width = '0%';
      document.getElementById('goalBanner').classList.remove('show');
    }

    // ---- 分頁二：Phonics 與 ㄣ/ㄥ 小測驗 ----
    const quizData = [
      {
        q: 'gold 的開頭音是 /g/，下面哪個字也是 /g/ 開頭？',
        say: 'gold. go, sun, cup',
        lang: 'en-US',
        opts: ['go（走）', 'sun（太陽）', 'cup（杯子）'],
        ans: 0
      },
      {
        q: 'up 的押韻字是 -up，哪一個跟 up 押韻？',
        say: 'up. cup, ten, fish',
        lang: 'en-US',
        opts: ['ten（十）', 'cup（杯子）', 'fish（魚）'],
        ans: 1
      },
      {
        q: 'shinin’ 就像閃亮的 star！哪個字跟 star 一樣是 /s/ 開頭？',
        say: 'star. hat, dog, sock',
        lang: 'en-US',
        opts: ['hat（帽子）', 'dog（小狗）', 'sock（襪子）'],
        ans: 2
      },
      {
        q: '【國語 ㄣ／ㄥ】「金黃」的「金（ㄐㄧㄣ）」結尾是哪一個？',
        say: '金黃的金，ㄐㄧㄣ',
        lang: 'zh-TW',
        opts: ['ㄣ（前音）', 'ㄥ（後音）'],
        ans: 0
      },
      {
        q: '【國語 ㄣ／ㄥ】「星星」的「星（ㄒㄧㄥ）」結尾是哪一個？',
        say: '星星的星，ㄒㄧㄥ',
        lang: 'zh-TW',
        opts: ['ㄣ（前音）', 'ㄥ（後音）'],
        ans: 1
      },
      {
        q: '歌詞一直唱「Gonna be golden」，golden 是什麼意思？',
        say: 'golden',
        lang: 'en-US',
        opts: ['往上', '燦金／金色', '睡覺'],
        ans: 1
      }
    ];

    let qIdx = 0;
    let locked = false;

    function renderQuiz() {
      const item = quizData[qIdx];
      document.getElementById('quizTag').textContent = `第 ${qIdx + 1} / ${quizData.length} 題`;
      document.getElementById('quizQ').textContent = item.q;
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
        fb.textContent = '答對了！太厲害了！';
        addStar(1);
        setTimeout(() => {
          qIdx = (qIdx + 1) % quizData.length;
          renderQuiz();
        }, 1050);
      } else {
        btn.classList.add('wrong');
        beep(240, 0.16, 'sawtooth', 0.12);
        fb.textContent = '再聽一次喔，你可以的！';
        setTimeout(() => btn.classList.remove('wrong'), 550);
      }
    }

    // ---- 分頁三：換我考爸媽翻轉卡 ----
    const cardData = [
      { front: 'UP', back: '往上\n動作：舉高雙手跳一下' },
      { front: "SHININ'", back: '閃亮亮\n動作：雙手打開像發光' },
      { front: 'GOLDEN', back: '燦金／金色\n動作：雙手比愛心' }
    ];

    function toggleFlip(card, i) {
      const flipped = card.classList.toggle('flipped');
      const sub = card.querySelector('.flip-sub');
      sub.textContent = flipped ? cardData[i].back : '點我翻面看答案';
      beep(flipped ? 600 : 420, 0.08, 'triangle', 0.15);
    }
  </script>
</body>
</html>