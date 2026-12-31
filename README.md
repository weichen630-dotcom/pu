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