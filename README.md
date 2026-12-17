<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>🎁 SECRET NEW YEAR FRIEND 2027</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <style>
    :root {
      --bg-deep: #07050d;
      --bg-purple: #1b0c30;
      --bg-card: rgba(18, 12, 32, 0.84);
      --gold-light: #fff0b3;
      --gold-main: #e5b84b;
      --gold-dark: #a67c1e;
      --purple-glow: #9333ea;
      --purple-soft: #c084fc;
      --white: #ffffff;
      --text-muted: #c8bddf;
      --border-gold: rgba(229, 184, 75, 0.35);
      --shadow-gold: 0 0 35px rgba(229, 184, 75, 0.2);
      --shadow-purple: 0 20px 60px rgba(109, 40, 217, 0.35);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      min-height: 100%;
      font-family: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
      background: radial-gradient(circle at 50% 0%, #2a114d 0%, #120822 45%, #07050d 100%);
      color: var(--white);
      overflow-x: hidden;
    }

    /* Fullscreen Fireworks & Confetti Canvas */
    #fx-canvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 10;
    }

    /* Subtle Ambient Sparkles */
    .ambient-glow {
      position: fixed;
      border-radius: 50%;
      filter: blur(90px);
      pointer-events: none;
      z-index: 0;
      opacity: 0.45;
    }

    .glow-1 {
      width: 360px;
      height: 360px;
      background: radial-gradient(circle, rgba(147, 51, 234, 0.5), transparent 70%);
      top: -100px;
      left: -80px;
      animation: floatGlow 10s ease-in-out infinite alternate;
    }

    .glow-2 {
      width: 400px;
      height: 400px;
      background: radial-gradient(circle, rgba(229, 184, 75, 0.3), transparent 70%);
      bottom: -120px;
      right: -80px;
      animation: floatGlow 12s ease-in-out infinite alternate-reverse;
    }

    @keyframes floatGlow {
      from { transform: translate(0, 0) scale(1); }
      to { transform: translate(30px, 25px) scale(1.12); }
    }

    /* Main Layout */
    .page-shell {
      position: relative;
      z-index: 2;
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: space-between;
      padding: 20px 16px 28px;
    }

    /* Top Header & Countdown */
    .top-bar {
      width: 100%;
      max-width: 720px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      margin-bottom: 18px;
    }

    .brand-pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 7px 16px;
      border-radius: 999px;
      background: linear-gradient(135deg, rgba(229, 184, 75, 0.16), rgba(147, 51, 234, 0.2));
      border: 1px solid var(--border-gold);
      font-size: 0.78rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--gold-light);
      box-shadow: 0 4px 20px rgba(0, 0, 0, 0.3);
    }

    .countdown-strip {
      display: flex;
      align-items: center;
      justify-content: center;
      flex-wrap: wrap;
      gap: 10px;
      width: 100%;
    }

    .countdown-box {
      background: rgba(15, 10, 28, 0.75);
      border: 1px solid rgba(229, 184, 75, 0.28);
      backdrop-filter: blur(12px);
      border-radius: 12px;
      padding: 8px 14px;
      min-width: 68px;
      text-align: center;
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
    }

    .countdown-num {
      display: block;
      font-family: 'Cinzel', serif;
      font-size: 1.25rem;
      font-weight: 700;
      background: linear-gradient(180deg, var(--white), var(--gold-main));
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      line-height: 1.1;
    }

    .countdown-label {
      font-size: 0.65rem;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--text-muted);
    }

    .countdown-celebrate {
      font-family: 'Cinzel', serif;
      font-size: 1.05rem;
      font-weight: 700;
      color: var(--gold-light);
      padding: 8px 18px;
      border-radius: 999px;
      border: 1px solid var(--border-gold);
      background: rgba(229, 184, 75, 0.14);
    }

    /* Main Glass Card */
    .main-card {
      width: 100%;
      max-width: 560px;
      background: var(--bg-card);
      backdrop-filter: blur(22px);
      -webkit-backdrop-filter: blur(22px);
      border: 1px solid var(--border-gold);
      border-radius: 28px;
      padding: 36px 28px;
      box-shadow: var(--shadow-purple), var(--shadow-gold), inset 0 1px 0 rgba(255, 255, 255, 0.12);
      position: relative;
      overflow: hidden;
      transition: transform 0.35s ease, opacity 0.35s ease;
    }

    .main-card::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(135deg, rgba(229, 184, 75, 0.08) 0%, transparent 40%, rgba(147, 51, 234, 0.08) 100%);
      pointer-events: none;
    }

    .card-content {
      position: relative;
      z-index: 2;
      text-align: center;
    }

    /* Animated CSS Gift Box */
    .gift-stage {
      height: 112px;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-bottom: 18px;
      perspective: 600px;
    }

    .gift-box {
      position: relative;
      width: 78px;
      height: 68px;
      animation: giftFloat 3.2s ease-in-out infinite;
    }

    .gift-box.shaking {
      animation: giftShake 0.55s ease-in-out infinite;
    }

    .gift-box.opened .gift-lid {
      transform: translateY(-38px) rotate(-14deg) scale(1.04);
      opacity: 0;
    }

    .gift-box.opened .gift-rays {
      opacity: 1;
      transform: scale(1.4);
    }

    .gift-body {
      position: absolute;
      bottom: 0;
      left: 4px;
      width: 70px;
      height: 52px;
      background: linear-gradient(145deg, #7e22ce, #4c1d95);
      border: 1.5px solid rgba(255, 240, 179, 0.45);
      border-radius: 8px;
      box-shadow: 0 14px 28px rgba(0, 0, 0, 0.55), 0 0 22px rgba(147, 51, 234, 0.45);
    }

    .gift-ribbon-v {
      position: absolute;
      left: 50%;
      top: 0;
      transform: translateX(-50%);
      width: 14px;
      height: 100%;
      background: linear-gradient(180deg, var(--gold-light), var(--gold-main), var(--gold-dark));
    }

    .gift-lid {
      position: absolute;
      top: 2px;
      left: 0;
      width: 78px;
      height: 20px;
      background: linear-gradient(145deg, #9333ea, #5b21b6);
      border: 1.5px solid rgba(255, 240, 179, 0.55);
      border-radius: 6px;
      box-shadow: 0 6px 14px rgba(0, 0, 0, 0.4);
      transition: transform 0.55s cubic-bezier(0.22, 1, 0.36, 1), opacity 0.45s ease;
      z-index: 3;
    }

    .gift-lid::after {
      content: "";
      position: absolute;
      left: 50%;
      top: 0;
      transform: translateX(-50%);
      width: 14px;
      height: 100%;
      background: linear-gradient(180deg, var(--gold-light), var(--gold-main));
    }

    .gift-bow {
      position: absolute;
      top: -12px;
      left: 50%;
      transform: translateX(-50%);
      width: 34px;
      height: 14px;
    }

    .gift-bow::before,
    .gift-bow::after {
      content: "";
      position: absolute;
      width: 16px;
      height: 13px;
      border: 3px solid var(--gold-light);
      border-radius: 50% 50% 0 50%;
      background: rgba(229, 184, 75, 0.25);
    }

    .gift-bow::before {
      left: 0;
      transform: rotate(-18deg);
    }

    .gift-bow::after {
      right: 0;
      border-radius: 50% 50% 50% 0;
      transform: rotate(18deg);
    }

    .gift-rays {
      position: absolute;
      inset: -25px;
      background: radial-gradient(circle, rgba(255, 240, 179, 0.85) 0%, rgba(229, 184, 75, 0.25) 45%, transparent 70%);
      border-radius: 50%;
      opacity: 0;
      transition: all 0.5s ease;
      pointer-events: none;
    }

    @keyframes giftFloat {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-8px); }
    }

    @keyframes giftShake {
      0%, 100% { transform: rotate(0deg) scale(1.04); }
      20% { transform: rotate(-8deg) scale(1.08); }
      40% { transform: rotate(8deg) scale(1.08); }
      60% { transform: rotate(-6deg) scale(1.06); }
      80% { transform: rotate(6deg) scale(1.06); }
    }

    /* Typography */
    h1.hero-title {
      font-family: 'Cinzel', serif;
      font-size: clamp(1.65rem, 4.5vw, 2.35rem);
      font-weight: 800;
      line-height: 1.2;
      margin-bottom: 10px;
      background: linear-gradient(135deg, #ffffff 10%, var(--gold-light) 50%, var(--gold-main) 95%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      text-shadow: 0 4px 30px rgba(229, 184, 75, 0.15);
    }

    .hero-subtitle {
      font-size: 0.96rem;
      line-height: 1.6;
      color: var(--text-muted);
      max-width: 440px;
      margin: 0 auto 24px;
    }

    .status-chip {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid rgba(255, 255, 255, 0.12);
      font-size: 0.8rem;
      color: var(--gold-light);
      margin-bottom: 22px;
    }

    /* Form Controls */
    .form-group {
      text-align: left;
      margin-bottom: 18px;
    }

    .form-label {
      display: block;
      font-size: 0.82rem;
      font-weight: 600;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: var(--gold-light);
      margin-bottom: 8px;
    }

    .select-wrap {
      position: relative;
    }

    .select-wrap::after {
      content: "▾";
      position: absolute;
      right: 18px;
      top: 50%;
      transform: translateY(-50%);
      color: var(--gold-main);
      font-size: 1.1rem;
      pointer-events: none;
    }

    select.name-select {
      width: 100%;
      appearance: none;
      -webkit-appearance: none;
      background: rgba(9, 6, 18, 0.88);
      border: 1.5px solid rgba(229, 184, 75, 0.4);
      border-radius: 14px;
      padding: 15px 44px 15px 18px;
      font-size: 1rem;
      font-family: inherit;
      font-weight: 600;
      color: var(--white);
      cursor: pointer;
      transition: border-color 0.25s ease, box-shadow 0.25s ease;
    }

    select.name-select:focus {
      outline: none;
      border-color: var(--gold-light);
      box-shadow: 0 0 0 4px rgba(229, 184, 75, 0.18);
    }

    select.name-select option {
      background: #140b26;
      color: var(--white);
    }

    .select-error {
      animation: nudge 0.35s ease;
      border-color: #fb7185 !important;
    }

    @keyframes nudge {
      0%, 100% { transform: translateX(0); }
      25% { transform: translateX(-6px); }
      75% { transform: translateX(6px); }
    }

    /* Buttons */
    .btn-primary {
      width: 100%;
      min-height: 54px;
      border: none;
      border-radius: 14px;
      padding: 15px 24px;
      font-family: inherit;
      font-size: 1.05rem;
      font-weight: 700;
      letter-spacing: 0.02em;
      color: #160926;
      background: linear-gradient(135deg, var(--gold-light) 0%, var(--gold-main) 55%, #f59e0b 100%);
      box-shadow: 0 10px 28px rgba(229, 184, 75, 0.35), inset 0 1px 0 rgba(255, 255, 255, 0.65);
      cursor: pointer;
      position: relative;
      overflow: hidden;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-primary::after {
      content: "";
      position: absolute;
      top: 0;
      left: -100%;
      width: 60%;
      height: 100%;
      background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.45), transparent);
      transform: skewX(-20deg);
      animation: btnShine 3.6s infinite;
    }

    @keyframes btnShine {
      0%, 75% { left: -100%; }
      100% { left: 160%; }
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 14px 34px rgba(229, 184, 75, 0.48);
    }

    .btn-primary:active {
      transform: translateY(0);
    }

    .btn-secondary {
      width: 100%;
      min-height: 46px;
      border-radius: 12px;
      padding: 11px 18px;
      font-family: inherit;
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--white);
      background: rgba(255, 255, 255, 0.08);
      border: 1px solid rgba(255, 255, 255, 0.18);
      cursor: pointer;
      transition: background 0.2s ease, border-color 0.2s ease;
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.14);
      border-color: var(--border-gold);
    }

    .btn-purple {
      width: 100%;
      min-height: 48px;
      border-radius: 12px;
      padding: 12px 18px;
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 700;
      color: var(--white);
      background: linear-gradient(135deg, #7e22ce, #581c87);
      border: 1px solid rgba(192, 132, 252, 0.4);
      cursor: pointer;
      transition: transform 0.2s ease, box-shadow 0.2s ease;
    }

    .btn-purple:hover {
      transform: translateY(-1px);
      box-shadow: 0 8px 22px rgba(147, 51, 234, 0.4);
    }

    .privacy-note {
      margin-top: 16px;
      font-size: 0.8rem;
      color: var(--text-muted);
      line-height: 1.5;
    }

    /* Secret Gift Card Reveal View */
    .reveal-view {
      display: none;
      animation: cardPopIn 0.65s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .reveal-view.active {
      display: block;
    }

    @keyframes cardPopIn {
      0% { opacity: 0; transform: scale(0.9) translateY(18px); }
      100% { opacity: 1; transform: scale(1) translateY(0); }
    }

    .secret-gift-card {
      position: relative;
      background: linear-gradient(155deg, rgba(44, 17, 82, 0.95) 0%, rgba(15, 9, 28, 0.98) 65%, rgba(61, 41, 12, 0.65) 100%);
      border: 2px solid var(--gold-main);
      border-radius: 22px;
      padding: 28px 20px;
      margin: 8px 0 20px;
      box-shadow: 0 0 40px rgba(229, 184, 75, 0.22), inset 0 0 30px rgba(147, 51, 234, 0.25);
      overflow: hidden;
    }

    .secret-gift-card::before {
      content: "✨ 2027 ✨";
      position: absolute;
      top: 12px;
      right: 16px;
      font-size: 0.72rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      color: var(--gold-light);
      opacity: 0.75;
    }

    .card-from {
      font-size: 0.82rem;
      text-transform: uppercase;
      letter-spacing: 0.14em;
      color: var(--purple-soft);
      margin-bottom: 10px;
    }

    .card-prompt {
      font-size: 0.98rem;
      color: var(--text-muted);
      margin-bottom: 8px;
    }

    .friend-name-display {
      font-family: 'Cinzel', serif;
      font-size: clamp(1.85rem, 6vw, 2.55rem);
      font-weight: 800;
      line-height: 1.2;
      margin: 10px 0 14px;
      background: linear-gradient(135deg, #ffffff 0%, #fff0b3 45%, #e5b84b 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      filter: drop-shadow(0 4px 18px rgba(229, 184, 75, 0.35));
      word-break: break-word;
    }

    .card-wish {
      font-size: 0.88rem;
      line-height: 1.55;
      color: #e4dcf5;
      background: rgba(255, 255, 255, 0.05);
      border-radius: 12px;
      padding: 12px 14px;
      border: 1px solid rgba(255, 255, 255, 0.08);
    }

    .reveal-actions {
      display: grid;
      grid-template-columns: 1fr;
      gap: 10px;
    }

    @media (min-width: 480px) {
      .reveal-actions {
        grid-template-columns: 1fr 1fr;
      }
    }

    /* Ticket Direct Greeting Banner */
    .ticket-banner {
      display: none;
      background: rgba(229, 184, 75, 0.12);
      border: 1px solid var(--border-gold);
      border-radius: 14px;
      padding: 12px 16px;
      margin-bottom: 18px;
      font-size: 0.94rem;
      color: var(--gold-light);
    }

    .ticket-banner strong {
      color: var(--white);
    }

    /* Modals */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(4, 2, 10, 0.82);
      backdrop-filter: blur(8px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 50;
    }

    .modal-backdrop.open {
      display: flex;
      animation: fadeIn 0.2s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    .modal-box {
      width: 100%;
      max-width: 440px;
      background: #140b24;
      border: 1px solid var(--border-gold);
      border-radius: 22px;
      padding: 26px 22px;
      box-shadow: 0 24px 70px rgba(0, 0, 0, 0.75);
      text-align: center;
      max-height: 90vh;
      overflow-y: auto;
    }

    .modal-title {
      font-family: 'Cinzel', serif;
      font-size: 1.3rem;
      font-weight: 700;
      color: var(--gold-light);
      margin-bottom: 10px;
    }

    .modal-desc {
      font-size: 0.9rem;
      line-height: 1.55;
      color: var(--text-muted);
      margin-bottom: 18px;
    }

    .pin-input {
      width: 100%;
      text-align: center;
      letter-spacing: 0.45em;
      font-size: 1.5rem;
      font-weight: 700;
      padding: 13px 16px;
      border-radius: 12px;
      background: rgba(7, 5, 13, 0.9);
      border: 1.5px solid var(--border-gold);
      color: var(--gold-light);
      margin-bottom: 10px;
    }

    .pin-input:focus {
      outline: none;
      border-color: var(--gold-light);
      box-shadow: 0 0 0 4px rgba(229, 184, 75, 0.16);
    }

    .error-text {
      color: #fb7185;
      font-size: 0.84rem;
      min-height: 20px;
      margin-bottom: 12px;
    }

    .modal-actions {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    /* Organizer List */
    .organizer-list {
      text-align: left;
      max-height: 270px;
      overflow-y: auto;
      margin: 14px 0;
      padding-right: 4px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .org-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      background: rgba(255, 255, 255, 0.04);
      border: 1px solid rgba(255, 255, 255, 0.09);
      border-radius: 10px;
      padding: 8px 12px;
      font-size: 0.86rem;
    }

    .org-badge {
      font-size: 0.72rem;
      padding: 3px 8px;
      border-radius: 999px;
      font-weight: 600;
    }

    .org-badge.done {
      background: rgba(34, 197, 94, 0.18);
      color: #86efac;
    }

    .org-badge.pending {
      background: rgba(229, 184, 75, 0.15);
      color: var(--gold-light);
    }

    .copy-mini-btn {
      border: 1px solid var(--border-gold);
      background: rgba(229, 184, 75, 0.14);
      color: var(--gold-light);
      border-radius: 8px;
      padding: 5px 10px;
      font-size: 0.76rem;
      font-weight: 600;
      cursor: pointer;
    }

    .copy-mini-btn:hover {
      background: rgba(229, 184, 75, 0.28);
    }

    /* Footer */
    .footer {
      margin-top: 20px;
      text-align: center;
      font-size: 0.78rem;
      color: rgba(200, 189, 223, 0.65);
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 8px;
    }

    .footer-link {
      background: none;
      border: none;
      color: rgba(229, 184, 75, 0.75);
      font-size: 0.78rem;
      cursor: pointer;
      text-decoration: underline;
      font-family: inherit;
    }

    .footer-link:hover {
      color: var(--gold-light);
    }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 22px;
      left: 50%;
      transform: translateX(-50%) translateY(20px);
      background: rgba(18, 12, 32, 0.96);
      border: 1px solid var(--gold-main);
     
