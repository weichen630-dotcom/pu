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
      text-align: center