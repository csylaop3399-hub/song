<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FIRST TRACK — 올해 첫곡 큐레이션</title>
  <style>
    /* ==========================================================================
       1. Dynamic Theme Variables (Dark Streaming Glassmorphism + Vibrant Themes)
       ========================================================================== */
    :root,
    body[data-theme="신나는"] {
      --bg-base: #0a080d;
      --bg-elevated: rgba(255, 255, 255, 0.045);
      --bg-card: rgba(24, 20, 32, 0.72);
      --bg-card-hover: rgba(34, 28, 46, 0.85);
      --border-glass: rgba(255, 255, 255, 0.11);
      --border-accent: rgba(255, 94, 58, 0.55);
      --text-primary: #f8f7fc;
      --text-secondary: #b9b5c9;
      --text-muted: #7f7a94;
      --accent-1: #ff5e3a;
      --accent-2: #ff2a85;
      --accent-3: #ffb800;
      --orb-1: rgba(255, 94, 58, 0.34);
      --orb-2: rgba(255, 42, 133, 0.28);
      --orb-3: rgba(255, 184, 0, 0.2);
      --glow-shadow: 0 12px 36px -8px rgba(255, 94, 58, 0.42);
      --pill-active-text: #ffffff;
    }

    body[data-theme="감성"] {
      --bg-base: #070913;
      --bg-elevated: rgba(255, 255, 255, 0.04);
      --bg-card: rgba(17, 21, 42, 0.72);
      --bg-card-hover: rgba(24, 30, 58, 0.86);
      --border-glass: rgba(255, 255, 255, 0.1);
      --border-accent: rgba(124, 92, 255, 0.55);
      --text-primary: #f4f6ff;
      --text-secondary: #aeb6d9;
      --text-muted: #737ca6;
      --accent-1: #7c5cff;
      --accent-2: #3b82f6;
      --accent-3: #c084fc;
      --orb-1: rgba(124, 92, 255, 0.34);
      --orb-2: rgba(59, 130, 246, 0.28);
      --orb-3: rgba(192, 132, 252, 0.22);
      --glow-shadow: 0 12px 36px -8px rgba(124, 92, 255, 0.45);
      --pill-active-text: #ffffff;
    }

    body[data-theme="설렘"] {
      --bg-base: #0f070c;
      --bg-elevated: rgba(255, 255, 255, 0.045);
      --bg-card: rgba(34, 17, 27, 0.72);
      --bg-card-hover: rgba(46, 23, 37, 0.85);
      --border-glass: rgba(255, 255, 255, 0.11);
      --border-accent: rgba(255, 77, 141, 0.55);
      --text-primary: #fff5f8;
      --text-secondary: #d4b4c2;
      --text-muted: #967283;
      --accent-1: #ff4d8d;
      --accent-2: #fb7185;
      --accent-3: #fdba74;
      --orb-1: rgba(255, 77, 141, 0.34);
      --orb-2: rgba(251, 113, 133, 0.26);
      --orb-3: rgba(253, 186, 116, 0.2);
      --glow-shadow: 0 12px 36px -8px rgba(255, 77, 141, 0.42);
      --pill-active-text: #ffffff;
    }

    body[data-theme="휴식"] {
      --bg-base: #060e0c;
      --bg-elevated: rgba(255, 255, 255, 0.04);
      --bg-card: rgba(14, 31, 27, 0.72);
      --bg-card-hover: rgba(20, 44, 38, 0.85);
      --border-glass: rgba(255, 255, 255, 0.1);
      --border-accent: rgba(16, 185, 129, 0.55);
      --text-primary: #f2fbf8;
      --text-secondary: #a8cfc3;
      --text-muted: #699487;
      --accent-1: #10b981;
      --accent-2: #34d399;
      --accent-3: #6ee7b7;
      --orb-1: rgba(16, 185, 129, 0.32);
      --orb-2: rgba(52, 211, 153, 0.24);
      --orb-3: rgba(110, 231, 183, 0.18);
      --glow-shadow: 0 12px 36px -8px rgba(16, 185, 129, 0.4);
      --pill-active-text: #041d15;
    }

    body[data-theme="여행"] {
      --bg-base: #060b12;
      --bg-elevated: rgba(255, 255, 255, 0.04);
      --bg-card: rgba(14, 27, 44, 0.72);
      --bg-card-hover: rgba(20, 38, 62, 0.85);
      --border-glass: rgba(255, 255, 255, 0.11);
      --border-accent: rgba(14, 165, 233, 0.55);
      --text-primary: #f2f9ff;
      --text-secondary: #a8c7e0;
      --text-muted: #6889a6;
      --accent-1: #0ea5e9;
      --accent-2: #38bdf8;
      --accent-3: #22d3ee;
      --orb-1: rgba(14, 165, 233, 0.34);
      --orb-2: rgba(56, 189, 248, 0.26);
      --orb-3: rgba(34, 211, 238, 0.2);
      --glow-shadow: 0 12px 36px -8px rgba(14, 165, 233, 0.42);
      --pill-active-text: #041926;
    }

    /* ==========================================================================
       2. Reset & Base Streaming Layout
       ========================================================================== */
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
      -webkit-tap-highlight-color: transparent;
    }

    body {
      background-color: var(--bg-base);
      color: var(--text-primary);
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Pretendard", "Malgun Gothic", "Segoe UI", sans-serif;
      min-height: 100vh;
      line-height: 1.55;
      overflow-x: hidden;
      position: relative;
      transition: background-color 0.75s cubic-bezier(0.22, 1, 0.36, 1), color 0.5s ease;
    }

    /* Ambient Floating Gradient Orbs */
    .ambient-stage {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }

    .ambient-orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(110px);
      transition: background 0.85s ease;
      animation: floatOrb 18s ease-in-out infinite alternate;
    }

    .orb-1 {
      width: 52vw;
      height: 52vw;
      max-width: 680px;
      max-height: 680px;
      top: -14%;
      left: -10%;
      background: radial-gradient(circle, var(--orb-1), transparent 70%);
    }

    .orb-2 {
      width: 48vw;
      height: 48vw;
      max-width: 620px;
      max-height: 620px;
      top: 28%;
      right: -12%;
      background: radial-gradient(circle, var(--orb-2), transparent 70%);
      animation-delay: -6s;
    }

    .orb-3 {
      width: 46vw;
      height: 46vw;
      max-width: 580px;
      max-height: 580px;
      bottom: -16%;
      left: 22%;
      background: radial-gradient(circle, var(--orb-3), transparent 70%);
      animation-delay: -11s;
    }

    @keyframes floatOrb {
      0% { transform: translate(0, 0) scale(1); }
      50% { transform: translate(24px, -18px) scale(1.06); }
      100% { transform: translate(-18px, 22px) scale(0.96); }
    }

    .app-shell {
      position: relative;
      z-index: 1;
      max-width: 1160px;
      margin: 0 auto;
      padding: 0 clamp(16px, 3.5vw, 36px) 72px;
    }

    /* ==========================================================================
       3. Streaming Top Navigation & Editorial Hero
       ========================================================================== */
    .topbar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 22px 0;
      border-bottom: 1px solid var(--border-glass);
      gap: 12px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 11px;
      text-decoration: none;
      color: var(--text-primary);
    }

    .brand-mark {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--accent-1), var(--accent-2));
      display: grid;
      place-items: center;
      box-shadow: var(--glow-shadow);
      transition: background 0.6s ease, box-shadow 0.6s ease;
    }

    .brand-name {
      font-size: 1.02rem;
      font-weight: 800;
      letter-spacing: 0.06em;
    }

    .brand-badge {
      font-size: 0.68rem;
      font-weight: 700;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      padding: 5px 11px;
      border-radius: 999px;
      background: var(--bg-elevated);
      border: 1px solid var(--border-glass);
      color: var(--text-secondary);
    }

    .hero {
      padding: clamp(32px, 5vw, 54px) 0 clamp(24px, 4vw, 36px);
      text-align: center;
    }

    .hero-kicker {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      font-size: 0.74rem;
      font-weight: 700;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: var(--accent-2);
      background: var(--bg-elevated);
      border: 1px solid var(--border-glass);
      padding: 6px 14px;
      border-radius: 999px;
      margin-bottom: 16px;
      transition: color 0.5s ease;
    }

    .kicker-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: var(--accent-1);
      box-shadow: 0 0 10px var(--accent-1);
    }

    .hero-title {
      font-size: clamp(1.95rem, 4.5vw, 3.15rem);
      font-weight: 800;
      letter-spacing: -0.03em;
      line-height: 1.18;
      margin-bottom: 14px;
      word-break: keep-all;
    }

    .hero-title span {
      background: linear-gradient(120deg, var(--accent-1), var(--accent-2), var(--accent-3));
      -webkit-background-clip: text;
      background-clip: text;
      color: transparent;
    }

    .hero-subtitle {
      max-width: 580px;
      margin: 0 auto;
      font-size: clamp(0.92rem, 1.6vw, 1.05rem);
      color: var(--text-secondary);
      line-height: 1.65;
      word-break: keep-all;
    }

    /* ==========================================================================
       4. Glassmorphism Curation Studio (3-Step Filter Panel)
       ========================================================================== */
    .studio-panel {
      background: var(--bg-card);
      backdrop-filter: blur(22px);
      -webkit-backdrop-filter: blur(22px);
      border: 1px solid var(--border-glass);
      border-radius: 24px;
      padding: clamp(20px, 3.5vw, 34px);
      box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
      margin-bottom: 44px;
      transition: background-color 0.6s ease, border-color 0.6s ease;
    }

    .step-block {
      padding-bottom: 24px;
      margin-bottom: 24px;
      border-bottom: 1px solid var(--border-glass);
    }

    .step-block:last-of-type {
      padding-bottom: 0;
      margin-bottom: 0;
      border-bottom: none;
    }

    .step-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 14px;
      flex-wrap: wrap;
    }

    .step-title-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
    }

    .step-pill {
      font-size: 0.68rem;
      font-weight: 800;
      letter-spacing: 0.08em;
      padding: 4px 9px;
      border-radius: 6px;
      background: linear-gradient(135deg, var(--accent-1), var(--accent-2));
      color: var(--pill-active-text);
    }

    .step-title {
      font-size: 1rem;
      font-weight: 700;
      color: var(--text-primary);
    }

    .step-hint {
      font-size: 0.8rem;
      color: var(--text-muted);
      font-weight: 500;
    }

    .pill-row {
      display: flex;
      flex-wrap: wrap;
      gap: 9px;
    }

    .filter-chip {
      appearance: none;
      border: 1px solid var(--border-glass);
      background: var(--bg-elevated);
      color: var(--text-secondary);
      font-family: inherit;
      font-size: 0.86rem;
      font-weight: 600;
      padding: 9px 16px;
      border-radius: 999px;
      cursor: pointer;
      transition: all 0.22s ease;
      user-select: none;
    }

    .filter-chip:hover {
      border-color: rgba(255, 255, 255, 0.28);
      color: var(--text-primary);
      transform: translateY(-1px);
    }

    .filter-chip.active {
      background: linear-gradient(135deg, var(--accent-1), var(--accent-2));
      border-color: transparent;
      color: var(--pill-active-text);
      box-shadow: var(--glow-shadow);
    }

    /* Theme Cards Row (5 Themes: 신나는, 감성, 설렘, 휴식, 여행) */
    .theme-grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 10px;
    }

    @media (max-width: 760px) {
      .theme-grid {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    @media (max-width: 440px) {
      .theme-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .theme-card-btn {
      appearance: none;
      border: 1px solid var(--border-glass);
      background: var(--bg-elevated);
      color: var(--text-secondary);
      font-family: inherit;
      padding: 13px 14px;
      border-radius: 16px;
      cursor: pointer;
      text-align: left;
      display: flex;
      flex-direction: column;
      gap: 6px;
      transition: all 0.24s ease;
    }

    .theme-card-btn:hover {
      border-color: rgba(255, 255, 255, 0.28);
      transform: translateY(-2px);
      color: var(--text-primary);
    }

    .theme-card-btn.active {
      border-color: var(--border-accent);
      background: linear-gradient(145deg, rgba(255, 255, 255, 0.11), rgba(255, 255, 255, 0.03));
      color: var(--text-primary);
      box-shadow: var(--glow-shadow);
    }

    .theme-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      width: 100%;
    }

    .theme-swatch {
      width: 12px;
      height: 12px;
      border-radius: 50%;
      box-shadow: 0 0 10px currentColor;
    }

    .theme-name {
      font-size: 0.94rem;
      font-weight: 700;
    }

    .theme-sub {
      font-size: 0.74rem;
      color: var(--text-muted);
      line-height: 1.35;
    }

    .theme-card-btn.active .theme-sub {
      color: var(--text-secondary);
    }

    .studio-actions {
      margin-top: 26px;
      padding-top: 22px;
      border-top: 1px solid var(--border-glass);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 14px;
      flex-wrap: wrap;
    }

    .toast-inline {
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--accent-3);
      min-height: 20px;
      opacity: 0;
      transition: opacity 0.25s ease;
    }

    .toast-inline.visible {
      opacity: 1;
    }

    .cta-primary {
      appearance: none;
      border: none;
      background: linear-gradient(135deg, var(--accent-1), var(--accent-2));
      color: var(--pill-active-text);
      font-family: inherit;
      font-size: 0.95rem;
      font-weight: 800;
      padding: 14px 28px;
      border-radius: 999px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 9px;
      box-shadow: var(--glow-shadow);
      transition: transform 0.2s ease, box-shadow 0.3s ease;
    }

    .cta-primary:hover {
      transform: translateY(-2px) scale(1.01);
    }

    .cta-primary:active {
      transform: scale(0.98);
    }

    /* ==========================================================================
       5. Curation Results Section & 5 Real Album Cover Cards
       ========================================================================== */
    .results-header {
      display: flex;
      align-items: flex-end;
      justify-content: space-between;
      gap: 18px;
      margin-bottom: 24px;
      flex-wrap: wrap;
    }

    .results-eyebrow {
      font-size: 0.75rem;
      font-weight: 800;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--accent-2);
      margin-bottom: 6px;
    }

    .results-title {
      font-size: clamp(1.35rem, 2.8vw, 1.85rem);
      font-weight: 800;
      letter-spacing: -0.02em;
      margin-bottom: 10px;
    }

    .active-filters-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 7px;
    }

    .summary-badge {
      font-size: 0.76rem;
      font-weight: 600;
      padding: 5px 11px;
      border-radius: 999px;
      background: var(--bg-elevated);
      border: 1px solid var(--border-glass);
      color: var(--text-secondary);
    }

    .reroll-btn {
      appearance: none;
      border: 1px solid var(--border-accent);
      background: rgba(255, 255, 255, 0.06);
      backdrop-filter: blur(12px);
      color: var(--text-primary);
      font-family: inherit;
      font-size: 0.88rem;
      font-weight: 700;
      padding: 12px 20px;
      border-radius: 999px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 8px;
      transition: all 0.22s ease;
    }

    .reroll-btn:hover {
      background: linear-gradient(135deg, var(--accent-1), var(--accent-2));
      border-color: transparent;
      color: var(--pill-active-text);
      box-shadow: var(--glow-shadow);
    }

    .reroll-icon {
      display: inline-block;
      transition: transform 0.5s cubic-bezier(0.22, 1, 0.36, 1);
    }

    .reroll-btn.spinning .reroll-icon {
      transform: rotate(360deg);
    }

    /* 5 Track Cards Grid */
    .cards-grid {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 16px;
    }

    @media (max-width: 1060px) {
      .cards-grid {
        grid-template-columns: repeat(3, 1fr);
      }
    }

    @media (max-width: 680px) {
      .cards-grid {
        grid-template-columns: repeat(2, 1fr);
        gap: 12px;
      }
    }

    @media (max-width: 420px) {
      .cards-grid {
        grid-template-columns: 1fr;
      }
    }

    .music-card {
      background: var(--bg-card);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid var(--border-glass);
      border-radius: 20px;
      padding: 14px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      transition: transform 0.26s ease, border-color 0.26s ease, background-color 0.26s ease, box-shadow 0.26s ease;
      opacity: 0;
      transform: translateY(16px);
      animation: cardReveal 0.48s cubic-bezier(0.22, 1, 0.36, 1) forwards;
    }

    .music-card:hover {
      transform: translateY(-5px);
      background: var(--bg-card-hover);
      border-color: var(--border-accent);
      box-shadow: 0 18px 40px rgba(0, 0, 0, 0.48);
    }

    @keyframes cardReveal {
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Square Real Album Jacket Container */
    .album-jacket {
      position: relative;
      width: 100%;
      aspect-ratio: 1 / 1;
      border-radius: 14px;
      overflow: hidden;
      margin-bottom: 14px;
      background: linear-gradient(135deg, rgba(255, 255, 255, 0.08), rgba(255, 255, 255, 0.02));
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    /* Shimmer Loading State before cover arrives */
    .album-jacket.loading::after {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(
        110deg,
        transparent 25%,
        rgba(255, 255, 255, 0.09) 45%,
        transparent 65%
      );
      background-size: 200% 100%;
      animation: shimmer 1.4s infinite linear;
      z-index: 1;
      pointer-events: none;
    }

    @keyframes shimmer {
      0% { background-position: 200% 0; }
      100% { background-position: -200% 0; }
    }

    /* Bespoke SVG Vinyl Fallback if offline or unavailable */
    .jacket-fallback {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 14px;
      text-align: center;
      background: radial-gradient(circle at 30% 25%, rgba(255, 255, 255, 0.12), rgba(10, 10, 18, 0.92));
      color: var(--text-primary);
    }

    .jacket-fallback svg {
      width: 52%;
      height: 52%;
      margin-bottom: 8px;
      color: var(--accent-2);
    }

    .jacket-fallback-label {
      font-size: 0.7rem;
      font-weight: 700;
      color: var(--text-secondary);
      max-width: 92%;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .album-cover-img {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      opacity: 0;
      transition: opacity 0.45s ease, transform 0.45s ease;
      z-index: 2;
    }

    .album-cover-img.loaded {
      opacity: 1;
    }

    .music-card:hover .album-cover-img.loaded {
      transform: scale(1.04);
    }

    .track-badge {
      position: absolute;
      top: 9px;
      left: 9px;
      z-index: 3;
      font-size: 0.68rem;
      font-weight: 800;
      letter-spacing: 0.06em;
      padding: 4px 9px;
      border-radius: 999px;
      background: rgba(10, 10, 16, 0.76);
      backdrop-filter: blur(8px);
      color: #ffffff;
      border: 1px solid rgba(255, 255, 255, 0.16);
    }

    .genre-badge {
      position: absolute;
      bottom: 9px;
      right: 9px;
      z-index: 3;
      font-size: 0.64rem;
      font-weight: 700;
      padding: 3px 8px;
      border-radius: 6px;
      background: rgba(10, 10, 16, 0.78);
      backdrop-filter: blur(8px);
      color: var(--accent-3);
      border: 1px solid rgba(255, 255, 255, 0.12);
    }

    .track-title {
      font-size: 0.98rem;
      font-weight: 800;
      color: var(--text-primary);
      line-height: 1.32;
      margin-bottom: 3px;
      word-break: keep-all;
    }

    .track-artist {
      font-size: 0.82rem;
      font-weight: 600;
      color: var(--accent-2);
      margin-bottom: 2px;
    }

    .track-album {
      font-size: 0.72rem;
      color: var(--text-muted);
      margin-bottom: 10px;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    .track-reason {
      font-size: 0.81rem;
      color: var(--text-secondary);
      line-height: 1.56;
      background: rgba(255, 255, 255, 0.035);
      border: 1px solid rgba(255, 255, 255, 0.06);
      padding: 10px 11px;
      border-radius: 12px;
      word-break: keep-all;
      flex: 1;
    }

    .track-tags {
      margin-top: 11px;
      padding-top: 9px;
      border-top: 1px solid rgba(255, 255, 255, 0.07);
      display: flex;
      flex-wrap: wrap;
      gap: 5px;
    }

    .mini-tag {
      font-size: 0.68rem;
      font-weight: 600;
      color: var(--text-muted);
      background: rgba(255, 255, 255, 0.04);
      padding: 2px 7px;
      border-radius: 6px;
    }

    .mini-tag.matched {
      color: var(--text-primary);
      background: rgba(255, 255, 255, 0.1);
    }

    /* Footer Note */
    .footer-note {
      margin-top: 48px;
      padding-top: 22px;
      border-top: 1px solid var(--border-glass);
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 12px;
      font-size: 0.78rem;
      color: var(--text-muted);
    }
  </style>
</head>
<body data-theme="신나는">

  <!-- Ambient Background Glow Orbs -->
  <div class="ambient-stage" aria-hidden="true">
    <div class="ambient-orb orb-1"></div>
    <div class="ambient-orb orb-2"></div>
    <div class="ambient-orb orb-3"></div>
  </div>

  <div class="app-shell">
    <!-- Top Streaming Header -->
    <header class="topbar">
      <a href="#" class="brand">
        <span class="brand-mark" aria-hidden="true">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#ffffff" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round">
            <path d="M9 18V5l12-2v13"/>
            <circle cx="6" cy="18" r="3"/>
            <circle cx="18" cy="16" r="3"/>
          </svg>
        </span>
        <span class="brand-name">FIRST TRACK</span>
      </a>
      <span class="brand-badge">NEW YEAR SOUND CURATION</span>
    </header>

    <!-- Editorial Hero -->
    <section class="hero">
      <div class="hero-kicker">
        <span class="kicker-dot" aria-hidden="true"></span>
        <span>YOUR FIRST SONG OF THE YEAR</span>
      </div>
      <h1 class="hero-title">
        새해의 첫 순간을 여는<br />
        <span>나만의 첫 곡 큐레이션</span>
      </h1>
      <p class="hero-subtitle">
        내년에 품고 싶은 마음가짐과 원하는 음악 분위기, 그리고 공간의 테마를 선택해 보세요.
        당신의 한 해를 상징할 실존 명곡 5곡을 실제 음반 표지와 함께 제안합니다.
      </p>
    </section>

    <!-- 3-Step Interactive Filter Studio -->
    <section class="studio-panel" aria-label="첫 곡 추천 조건 설정">
      <!-- STEP 01 -->
      <div class="step-block">
        <div class="step-header">
          <div class="step-title-wrap">
            <span class="step-pill">STEP 01</span>
            <h2 class="step-title">내년의 마음가짐 해시태그</h2>
          </div>
          <span class="step-hint">최대 3개 선택 (<span id="selectedTagCount">1</span>/3)</span>
        </div>
        <div class="pill-row" id="hashtagList"></div>
      </div>

      <!-- STEP 02 -->
      <div class="step-block">
        <div class="step-header">
          <div class="step-title-wrap">
            <span class="step-pill">STEP 02</span>
            <h2 class="step-title">원하는 음악 분위기 · 장르</h2>
          </div>
          <span class="step-hint">1개 선택</span>
        </div>
        <div class="pill-row" id="genreList"></div>
      </div>

      <!-- STEP 03 -->
      <div class="step-block">
        <div class="step-header">
          <div class="step-title-wrap">
            <span class="step-pill">STEP 03</span>
            <h2 class="step-title">테마 선택 (화면 분위기 전환)</h2>
          </div>
          <span class="step-hint" id="currentThemeHint">선택된 테마: 신나는</span>
        </div>
        <div class="theme-grid" id="themeList"></div>
      </div>

      <div class="studio-actions">
        <span class="toast-inline" id="inlineToast" role="status"></span>
        <button type="button" class="cta-primary" id="curateBtn">
          <span>올해 첫곡 5곡 추천받기</span>
          <span aria-hidden="true">→</span>
        </button>
      </div>
    </section>

    <!-- Recommendation Results -->
    <section id="resultsSection" aria-live="polite">
      <div class="results-header">
        <div>
          <div class="results-eyebrow" id="resultsEyebrow">CURATED FOR · 신나는</div>
          <h2 class="results-title" id="resultsTitle">당신의 새해를 열어줄 5개의 첫 트랙</h2>
          <div class="active-filters-bar" id="activeFiltersBar"></div>
        </div>

        <button type="button" class="reroll-btn" id="rerollBtn">
          <span class="reroll-icon" aria-hidden="true">↻</span>
          <span>다시 추천받기</span>
        </button>
      </div>

      <div class="cards-grid" id="cardsGrid"></div>
    </section>

    <footer class="footer-note">
      <span>FIRST TRACK — Editorial Music Curation</span>
      <span>음원 재생 없이 곡 탐색과 큐레이션에 집중한 감상 가이드입니다.</span>
    </footer>
  </div>

  <script>
    /* ==========================================================================
       1. Filter Metadata (5 Themes: 신나는, 감성, 설렘, 휴식, 여행)
       ========================================================================== */
    const HASHTAGS = [
      "#새로운시작",
      "#대박기원",
      "#갓생살기",
      "#나를사랑하기",
      "#평온한일상",
      "#용기있는도전",
      "#행운가득",
      "#자유로운영혼"
    ];

    const GENRES = [
      { id: "ALL", label: "전체 (All Mix)" },
      { id: "K-Pop", label: "K-Pop" },
      { id: "Pop", label: "Pop" },
      { id: "Indie / Band", label: "Indie / Band" },
      { id: "R&B / Soul", label: "R&B / Soul" },
      { id: "J-Pop / OST", label: "J-Pop / OST" }
    ];

    const THEMES = [
      {
        id: "신나는",
        color: "#ff5e3a",
        desc: "에너지가 터지는 경쾌한 출발"
      },
      {
        id: "감성",
        color: "#7c5cff",
        desc: "깊은 여운과 서정적인 새벽 공기"
      },
      {
        id: "설렘",
        color: "#ff4d8d",
        desc: "심장이 뛰는 기분 좋은 예감"
      },
      {
        id: "휴식",
        color: "#10b981",
        desc: "마음을 비우고 채우는 평온함"
      },
      {
        id: "여행",
        color: "#0ea5e9",
        desc: "낯선 곳으로 향하는 자유와 해방감"
      }
    ];

    /* ==========================================================================
       2. Real Song Database (45+ Real Tracks across all 5 Themes & Genres)
       ========================================================================== */
    const SONG_DATABASE = [
      // --- K-Pop ---
      {
        title: "이루리 (As You Wish)",
        artist: "우주소녀 (WJSN)",
        album: "As You Wish",
        query: "우주소녀 이루리 As You Wish",
        genre: "K-Pop",
        themes: ["신나는", "설렘"],
        tags: ["#대박기원", "#행운가득", "#새로운시작"],
        reason: "새해 첫 곡의 영원한 상징 같은 트랙입니다. '모두 다 이뤄질 거야'라는 주문 같은 후렴구가 올해 당신이 바라는 모든 목표를 현실로 이끌어 줍니다."
      },
      {
        title: "파이팅 해야지 (Feat. 이영지)",
        artist: "부석순 (SEVENTEEN)",
        album: "SECOND WIND",
        query: "부석순 파이팅 해야지",
        genre: "K-Pop",
        themes: ["신나는"],
        tags: ["#갓생살기", "#대박기원", "#용기있는도전"],
        reason: "지치기 쉬운 아침을 단숨에 깨우는 폭발적인 에너지가 담겨 있습니다. 올해 세운 계획을 끝까지 밀고 나갈 유쾌한 추진력이 필요할 때 최고의 선택입니다."
      },
      {
        title: "음악의 신 (God of Music)",
        artist: "세븐틴 (SEVENTEEN)",
        album: "SEVENTEENTH HEAVEN",
        query: "세븐틴 음악의 신 God of Music",
        genre: "K-Pop",
        themes: ["신나는", "설렘"],
        tags: ["#대박기원", "#행운가득", "#자유로운영혼"],
        reason: "경쾌한 브라스와 축제 같은 리듬이 듣는 순간 기분을 최고조로 끌어올립니다. 올 한 해 매일이 기분 좋은 축제가 되길 바라는 마음을 담았습니다."
      },
      {
        title: "Supernova",
        artist: "aespa (에스파)",
        album: "Armageddon",
        query: "aespa Supernova",
        genre: "K-Pop",
        themes: ["신나는"],
        tags: ["#대박기원", "#용기있는도전", "#새로운시작"],
        reason: "초신성처럼 폭발하는 강렬한 비트와 당당한 에너지가 압도적입니다. 한계를 깨고 누구보다 눈부신 한 해를 만들고 싶을 때 완벽한 첫 트랙입니다."
      },
      {
        title: "I AM",
        artist: "IVE (아이브)",
        album: "I've IVE",
        query: "IVE I AM",
        genre: "K-Pop",
        themes: ["신나는", "설렘"],
        tags: ["#나를사랑하기", "#갓생살기", "#대박기원"],
        reason: "어제와는 다른 나만의 길을 당당히 걸어가겠다는 메시지가 시원한 고음과 함께 펼쳐집니다. 주체적이고 흔들림 없는 한 해의 태도를 만들어 줍니다."
      },
      {
        title: "Super Shy",
        artist: "NewJeans (뉴진스)",
        album: "Get Up",
        query: "NewJeans Super Shy",
        genre: "K-Pop",
        themes: ["신나는", "설렘", "여행"],
        tags: ["#갓생살기", "#자유로운영혼", "#새로운시작"],
        reason: "경쾌한 저지 클럽 비트가 발걸음을 가볍게 만들어 줍니다. 새해 첫 산책이나 러닝을 시작하며 상쾌한 에너지를 채우기에 더없이 좋습니다."
      },
      {
        title: "사건의 지평선",
        artist: "윤하 (YOUNHA)",
        album: "END THEORY : Final Edition",
        query: "윤하 사건의 지평선",
        genre: "K-Pop",
        themes: ["신나는", "여행"],
        tags: ["#새로운시작", "#용기있는도전", "#자유로운영혼"],
        reason: "지난 시간의 끝을 새로운 시작의 경계선으로 정의하는 벅찬 밴드 사운드입니다. 과거를 멋지게 갈무리하고 새 출발선에 설 용기를 불어넣습니다."
      },
      {
        title: "Ditto",
        artist: "NewJeans (뉴진스)",
        album: "OMG",
        query: "NewJeans Ditto",
        genre: "K-Pop",
        themes: ["감성", "설렘"],
        tags: ["#평온한일상", "#나를사랑하기"],
        reason: "겨울의 차가운 공기와 포근한 아날로그 감성이 절묘하게 어우러집니다. 새해를 맞이하는 고요한 순간에 몽글몽글하고 아련한 여운을 선사합니다."
      },
      {
        title: "밤편지",
        artist: "아이유 (IU)",
        album: "Palette",
        query: "아이유 밤편지",
        genre: "K-Pop",
        themes: ["감성", "휴식"],
        tags: ["#평온한일상", "#나를사랑하기"],
        reason: "어쿠스틱 기타 선율 위로 흐르는 진심 어린 고백이 마음을 차분히 가라앉힙니다. 소중한 사람과 나 자신에게 가장 따뜻한 안부를 전하며 한 해를 시작해 보세요."
      },
      {
        title: "행운을 빌어줘",
        artist: "원필 (DAY6)",
        album: "Pilmography",
        query: "원필 행운을 빌어줘",
        genre: "K-Pop",
        themes: ["감성", "여행"],
        tags: ["#행운가득", "#용기있는도전", "#새로운시작"],
        reason: "낯선 길 앞에 선 이들에게 건네는 가장 다정한 응원가입니다. 새로운 도전을 앞둔 당신의 모든 발걸음에 기분 좋은 행운이 깃들길 축복합니다."
      },
      {
        title: "Happy",
        artist: "태연 (TAEYEON)",
        album: "Happy",
        query: "태연 Happy",
        genre: "K-Pop",
        themes: ["설렘", "휴식"],
        tags: ["#나를사랑하기", "#평온한일상", "#행운가득"],
        reason: "나 자신을 아끼고 사랑하는 순간 찾아오는 소소한 행복의 온도를 담았습니다. 세련된 R&B 팝 선율이 올해의 일상을 다정하게 감싸 안아 줍니다."
      },
      {
        title: "여행",
        artist: "볼빨간사춘기",
        album: "Red Diary Page.2",
        query: "볼빨간사춘기 여행",
        genre: "K-Pop",
        themes: ["여행", "신나는", "설렘"],
        tags: ["#자유로운영혼", "#새로운시작", "#행운가득"],
        reason: "청량한 기타 리프와 해방감 넘치는 멜로디가 일상의 답답함을 단번에 날려버립니다. 올 한 해 어디로든 떠날 수 있는 설레는 모험심을 깨워줍니다."
      },

      // --- Indie / Band ---
      {
        title: "한 페이지가 될 수 있게",
        artist: "DAY6 (데이식스)",
        album: "The Book of Us : Gravity",
        query: "DAY6 한 페이지가 될 수 있게",
        genre: "Indie / Band",
        themes: ["신나는", "설렘", "여행"],
        tags: ["#새로운시작", "#갓생살기", "#용기있는도전"],
        reason: "'지금 이 순간이 우리의 한 페이지가 될 수 있게'라는 가사가 가슴을 뛰게 합니다. 올해를 인생에서 가장 빛나는 청춘의 기록으로 채우고 싶을 때 완벽합니다."
      },
      {
        title: "WELCOME TO THE SHOW",
        artist: "DAY6 (데이식스)",
        album: "Fourever",
        query: "DAY6 Welcome to the Show",
        genre: "Indie / Band",
        themes: ["신나는", "설렘"],
        tags: ["#대박기원", "#새로운시작", "#용기있는도전"],
        reason: "새해라는 거대한 무대의 막이 오르는 순간에 어울리는 웅장한 밴드 사운드입니다. 망설임 없이 무대 위로 걸어 나가 주인공이 된 기분을 만끽해 보세요."
      },
      {
        title: "고민중독",
        artist: "QWER",
        album: "MANITO",
        query: "QWER 고민중독",
        genre: "Indie / Band",
        themes: ["신나는", "설렘"],
        tags: ["#갓생살기", "#용기있는도전", "#대박기원"],
        reason: "복잡한 고민을 떨쳐내고 좋아하는 것을 향해 직진하는 청춘 록 사운드입니다. 망설임보다 행동이 필요한 한 해에 경쾌한 에너지를 불어넣어 줍니다."
      },
      {
        title: "옥탑방 (Rooftop)",
        artist: "엔플라잉 (N.Flying)",
        album: "FLY HIGH PROJECT #2 '옥탑방'",
        query: "엔플라잉 옥탑방 Rooftop",
        genre: "Indie / Band",
        themes: ["신나는", "감성", "설렘"],
        tags: ["#행운가득", "#새로운시작", "#자유로운영혼"],
        reason: "밤하늘 아래서 꿈을 꾸던 낭만과 경쾌한 밴드 리듬이 기분 좋은 설렘을 전합니다. 소박하지만 확실한 행복과 행운을 맞이하고 싶은 새해에 잘 어울립니다."
      },
      {
        title: "HAPPY",
        artist: "DAY6 (데이식스)",
        album: "Fourever",
        query: "DAY6 HAPPY",
        genre: "Indie / Band",
        themes: ["감성", "휴식"],
        tags: ["#나를사랑하기", "#평온한일상", "#행운가득"],
        reason: "진짜 행복의 의미를 묻는 솔직한 노랫말과 희망찬 선율이 깊은 울림을 줍니다. 남들의 기준이 아닌 나만의 행복을 찾아가는 한 해의 길잡이가 되어줍니다."
      },
      {
        title: "사랑하게 될 거야",
        artist: "한로로",
        album: "이상비행",
        query: "한로로 사랑하게 될 거야",
        genre: "Indie / Band",
        themes: ["감성", "설렘"],
        tags: ["#용기있는도전", "#나를사랑하기", "#새로운시작"],
        reason: "불안과 두려움마저 결국 사랑하게 될 것이라는 단단한 외침이 마음을 울립니다. 새로운 도전을 앞두고 흔들리는 마음을 가장 든든하게 붙잡아 줍니다."
      },
      {
        title: "산책",
        artist: "백예린 (Yerin Baek)",
        album: "선물",
        query: "백예린 산책",
        genre: "Indie / Band",
        themes: ["휴식", "감성"],
        tags: ["#평온한일상", "#나를사랑하기"],
        reason: "잔잔한 피아노와 투명한 음색이 바쁜 마음을 고요하게 멈춰 세웁니다. 새해 첫날 느긋한 산책길을 걷는 듯한 평화로운 휴식을 선물합니다."
      },
      {
        title: "Vancouver",
        artist: "BIG Naughty (서동현)",
        album: "호프리스 로맨틱",
        query: "BIG Naughty Vancouver",
        genre: "Indie / Band",
        themes: ["여행", "감성"],
        tags: ["#자유로운영혼", "#용기있는도전", "#새로운시작"],
        reason: "낯선 도시의 공기를 품은 감각적인 기타 사운드가 설렘을 자극합니다. 더 넓은 세상으로 나아가고 싶은 자유로운 영혼들에게 완벽한 출발곡입니다."
      },
      {
        title: "주저하는 연인들을 위해",
        artist: "잔나비",
        album: "전설",
        query: "잔나비 주저하는 연인들을 위해",
        genre: "Indie / Band",
        themes: ["감성", "휴식"],
        tags: ["#나를사랑하기", "#평온한일상"],
        reason: "빈티지한 스트링과 서정적인 가사가 한 편의 고전 영화처럼 펼쳐집니다. 지나온 시간을 아름답게 배웅하고 차분한 마음으로 새 페이지를 열게 합니다."
      },

      // --- Pop ---
      {
        title: "Happy",
        artist: "Pharrell Williams",
        album: "G I R L",
        query: "Pharrell Williams Happy",
        genre: "Pop",
        themes: ["신나는"],
        tags: ["#행운가득", "#갓생살기", "#자유로운영혼"],
        reason: "박수 소리와 함께 시작되는 경쾌한 리듬이 이유 없는 미소를 짓게 만듭니다. 올 한 해 어떤 일이 찾아와도 긍정적인 에너지로 이겨낼 수 있는 힘을 줍니다."
      },
      {
        title: "Uptown Funk (feat. Bruno Mars)",
        artist: "Mark Ronson",
        album: "Uptown Special",
        query: "Mark Ronson Uptown Funk",
        genre: "Pop",
        themes: ["신나는"],
        tags: ["#대박기원", "#갓생살기", "#자유로운영혼"],
        reason: "첫 비트부터 어깨를 들썩이게 만드는 펑키한 브라스 사운드가 압권입니다. 새해 첫날부터 텐션을 최고치로 끌어올려 활기찬 기운을 채워줍니다."
      },
      {
        title: "Levitating",
        artist: "Dua Lipa",
        album: "Future Nostalgia",
        query: "Dua Lipa Levitating",
        genre: "Pop",
        themes: ["신나는", "설렘", "여행"],
        tags: ["#대박기원", "#자유로운영혼", "#새로운시작"],
        reason: "우주를 유영하는 듯한 반짝이는 디스코 팝 사운드가 황홀한 해방감을 줍니다. 중력을 거스르듯 가볍고 눈부신 도약을 꿈꾸는 한 해에 제격입니다."
      },
      {
        title: "24K Magic",
        artist: "Bruno Mars",
        album: "24K Magic",
        query: "Bruno Mars 24K Magic",
        genre: "Pop",
        themes: ["신나는"],
        tags: ["#대박기원", "#행운가득", "#자유로운영혼"],
        reason: "황금빛 파티의 시작을 알리는 화려하고 에너지 넘치는 펑크 트랙입니다. 올해 당신의 모든 순간이 순금처럼 반짝이고 풍요롭길 바라는 마음을 담았습니다."
      },
      {
        title: "Viva La Vida",
        artist: "Coldplay",
        album: "Viva La Vida or Death and All His Friends",
        query: "Coldplay Viva La Vida",
        genre: "Pop",
        themes: ["신나는", "여행", "설렘"],
        tags: ["#대박기원", "#새로운시작", "#용기있는도전"],
        reason: "웅장한 스트링과 승리의 찬가 같은 멜로디가 가슴 깊은 곳을 울립니다. 올해 당신이 맞이할 빛나는 성취와 영광을 미리 축하해 주는 명곡입니다."
      },
      {
        title: "Good Life",
        artist: "OneRepublic",
        album: "Waking Up",
        query: "OneRepublic Good Life",
        genre: "Pop",
        themes: ["신나는", "여행"],
        tags: ["#갓생살기", "#대박기원", "#행운가득"],
        reason: "'정말 멋진 인생이야'라고 외치는 휘파람과 경쾌한 비트가 기분 좋은 예감을 줍니다. 올해의 매일을 감사와 활기로 채우고 싶을 때 추천합니다."
      },
      {
        title: "Steal The Show",
        artist: "Lauv",
        album: "Elemental (Original Motion Picture Soundtrack)",
        query: "Lauv Steal The Show",
        genre: "Pop",
        themes: ["설렘", "여행"],
        tags: ["#새로운시작", "#자유로운영혼", "#행운가득"],
        reason: "영화 '엘리멘탈'의 감동을 담은 로맨틱한 신스 팝 사운드입니다. 예상치 못한 새로운 인연과 기적 같은 순간들이 찾아올 것만 같은 설렘을 안겨줍니다."
      },
      {
        title: "Sunday Morning",
        artist: "Maroon 5",
        album: "Songs About Jane",
        query: "Maroon 5 Sunday Morning",
        genre: "Pop",
        themes: ["휴식", "감성"],
        tags: ["#평온한일상", "#자유로운영혼"],
        reason: "느긋한 일요일 아침의 따스한 햇살을 닮은 재지한 그루브가 매력적입니다. 조급함을 내려놓고 여유로운 호흡으로 한 해를 즐길 수 있도록 이끌어 줍니다."
      },
      {
        title: "Vienna",
        artist: "Billy Joel",
        album: "The Stranger",
        query: "Billy Joel Vienna",
        genre: "Pop",
        themes: ["휴식", "감성"],
        tags: ["#나를사랑하기", "#평온한일상"],
        reason: "'너무 서두르지 마, 네 꿈은 널 기다리고 있어'라는 가사가 깊은 위로를 건넵니다. 완벽해야 한다는 압박에서 벗어나 나만의 속도로 걸어갈 용기를 줍니다."
      },

      // --- R&B / Soul ---
      {
        title: "Rush Hour (Feat. j-hope of BTS)",
        artist: "Crush (크러쉬)",
        album: "Rush Hour",
        query: "Crush Rush Hour j-hope",
        genre: "R&B / Soul",
        themes: ["신나는"],
        tags: ["#대박기원", "#갓생살기", "#자유로운영혼"],
        reason: "리드미컬한 펑크 소울 비트와 두 아티스트의 유쾌한 시너지가 폭발합니다. 새해의 시작을 가장 멋지고 그루비한 에너지로 열어젖히고 싶을 때 완벽합니다."
      },
      {
        title: "Leave The Door Open",
        artist: "Silk Sonic",
        album: "An Evening With Silk Sonic",
        query: "Silk Sonic Leave The Door Open",
        genre: "R&B / Soul",
        themes: ["설렘", "감성"],
        tags: ["#대박기원", "#자유로운영혼", "#행운가득"],
        reason: "황금빛 빈티지 소울의 풍성하고 감미로운 사운드가 공간을 가득 채웁니다. 새해의 문을 활짝 열어젖히며 기분 좋은 행운과 낭만을 초대하는 곡입니다."
      },
      {
        title: "Square (2017)",
        artist: "백예린 (Yerin Baek)",
        album: "Every letter I sent you.",
        query: "백예린 Square 2017",
        genre: "R&B / Soul",
        themes: ["여행", "설렘", "휴식"],
        tags: ["#자유로운영혼", "#나를사랑하기", "#행운가득"],
        reason: "푸른 잔디 위를 거니는 듯한 자유롭고 산뜻한 사운드가 마음을 환기시킵니다. 새해의 발걸음을 한결 가볍고 우아하게 만들어 주는 마법 같은 트랙입니다."
      },
      {
        title: "한숨 (BREATHE)",
        artist: "이하이 (LeeHi)",
        album: "SEOULITE",
        query: "이하이 한숨 BREATHE",
        genre: "R&B / Soul",
        themes: ["휴식", "감성"],
        tags: ["#나를사랑하기", "#평온한일상"],
        reason: "지난 한 해 수고한 나에게 깊은 숨을 내쉴 여유를 허락하는 곡입니다. 마음의 무거운 짐을 내려놓고 가장 편안한 상태로 새해를 맞이하게 해줍니다."
      },
      {
        title: "Best Part (feat. H.E.R.)",
        artist: "Daniel Caesar",
        album: "Freudian",
        query: "Daniel Caesar Best Part",
        genre: "R&B / Soul",
        themes: ["휴식", "감성", "설렘"],
        tags: ["#나를사랑하기", "#평온한일상", "#행운가득"],
        reason: "따뜻한 어쿠스틱 소울 선율이 삶에서 가장 소중한 존재와 순간들을 떠올리게 합니다. 잔잔하지만 깊은 온기로 한 해의 평온을 지켜주는 명곡입니다."
      },
      {
        title: "양화대교",
        artist: "Zion.T (자이언티)",
        album: "양화대교",
        query: "Zion.T 양화대교",
        genre: "R&B / Soul",
        themes: ["감성", "휴식"],
        tags: ["#행운가득", "#평온한일상", "#대박기원"],
        reason: "'행복하자, 아프지 말고'라는 진심 어린 후렴구가 새해 최고의 덕담이 되어줍니다. 소중한 가족과 나 자신의 건강과 행복을 기원하며 듣기에 더없이 좋습니다."
      },
      {
        title: "Peaches (feat. Daniel Caesar, Giveon)",
        artist: "Justin Bieber",
        album: "Justice",
        query: "Justin Bieber Peaches",
        genre: "R&B / Soul",
        themes: ["신나는", "여행", "휴식"],
        tags: ["#자유로운영혼", "#평온한일상", "#갓생살기"],
        reason: "햇살 가득한 여유를 담은 세련된 R&B 그루브가 기분을 산뜻하게 풀어줍니다. 억지스러운 긴장 대신 긍정적이고 쿨한 태도로 한 해를 시작하게 돕습니다."
      },

      // --- J-Pop / OST ---
      {
        title: "アイドル (Idol)",
        artist: "YOASOBI (요아소비)",
        album: "THE BOOK 3",
        query: "YOASOBI Idol",
        genre: "J-Pop / OST",
        themes: ["신나는", "설렘"],
        tags: ["#대박기원", "#갓생살기", "#용기있는도전"],
        reason: "화려하고 역동적인 전개가 듣는 이의 심박수를 단숨에 끌어올립니다. 올 한 해 어디서든 주인공처럼 눈부시게 활약하고 싶은 당신의 에너지를 깨워줍니다."
      },
      {
        title: "ダンスホール (Dance Hall)",
        artist: "Mrs. GREEN APPLE",
        album: "Unity",
        query: "Mrs. GREEN APPLE Dance Hall",
        genre: "J-Pop / OST",
        themes: ["신나는", "설렘"],
        tags: ["#행운가득", "#갓생살기", "#대박기원"],
        reason: "'언제든 괜찮아, 이 세계는 댄스홀'이라는 긍정적인 메시지와 상쾌한 브라스 사운드가 빛납니다. 올 한 해 어떤 순간도 즐거운 춤처럼 누릴 수 있게 해줍니다."
      },
      {
        title: "Kirari (きらり)",
        artist: "Fujii Kaze (후지이 카제)",
        album: "LOVE ALL SERVE ALL",
        query: "Fujii Kaze Kirari",
        genre: "J-Pop / OST",
        themes: ["신나는", "여행", "설렘"],
        tags: ["#자유로운영혼", "#새로운시작", "#갓생살기"],
        reason: "바람을 가르며 달리는 듯한 경쾌한 비트와 '모든 것이 반짝인다'는 가사가 인상적입니다. 새 출발의 해방감과 상쾌한 바람을 온몸으로 느끼게 해줍니다."
      },
      {
        title: "Night Dancer",
        artist: "imase",
        album: "BONSAI",
        query: "imase Night Dancer",
        genre: "J-Pop / OST",
        themes: ["신나는", "설렘"],
        tags: ["#자유로운영혼", "#갓생살기", "#대박기원"],
        reason: "중독성 있는 리듬과 세련된 시티팝 감성이 일상의 공기를 바꿉니다. 평범한 하루마저 리듬을 타며 즐기고 싶은 특별한 무대로 만들어 줍니다."
      },
      {
        title: "인생의 회전목마 (Merry-Go-Round of Life)",
        artist: "Joe Hisaishi (히사이시 조)",
        album: "Howl's Moving Castle (Original Soundtrack)",
        query: "Joe Hisaishi Merry Go Round of Life",
        genre: "J-Pop / OST",
        themes: ["여행", "감성"],
        tags: ["#행운가득", "#자유로운영혼", "#새로운시작"],
        reason: "마법처럼 펼쳐지는 우아한 왈츠 선율이 설레는 상상을 불러일으킵니다. 올해 당신의 인생이 한 편의 환상적인 모험처럼 펼쳐질 것임을 예고합니다."
      },
      {
        title: "스즈메 (Suzume feat. Toaka)",
        artist: "RADWIMPS",
        album: "Suzume (Motion Picture Soundtrack)",
        query: "RADWIMPS Suzume",
        genre: "J-Pop / OST",
        themes: ["여행", "감성"],
        tags: ["#용기있는도전", "#새로운시작", "#자유로운영혼"],
        reason: "새로운 문을 열고 미지의 세계로 나아가는 서사적 사운드가 깊은 전율을 줍니다. 새해라는 낯선 문턱을 넘는 순간 가장 드라마틱한 배경음악이 되어줍니다."
      },
      {
        title: "Summer",
        artist: "Joe Hisaishi (히사이시 조)",
        album: "Kikujiro (Original Soundtrack)",
        query: "Joe Hisaishi Summer",
        genre: "J-Pop / OST",
        themes: ["휴식", "여행"],
        tags: ["#평온한일상", "#행운가득", "#자유로운영혼"],
        reason: "맑고 투명한 피아노 선율이 계절을 뛰어넘는 순수한 기쁨을 전합니다. 복잡했던 마음을 씻어내고 맑고 평화로운 에너지로 새해를 채워줍니다."
      },
      {
        title: "베텔기우스 (BETELGEUSE)",
        artist: "Yuuri (유우리)",
        album: "壱 (Ichi)",
        query: "Yuuri Betelgeuse",
        genre: "J-Pop / OST",
        themes: ["감성", "여행"],
        tags: ["#용기있는도전", "#행운가득", "#새로운시작"],
        reason: "어두운 밤하늘에서도 서로를 비추는 별처럼 변치 않을 빛과 희망을 노래합니다. 새해에도 소중한 인연들과 함께 빛나며 나아갈 용기를 전해줍니다."
      }
    ];

    /* ==========================================================================
       3. State & Official Album Cover Cache
       ========================================================================== */
    const state = {
      selectedTags: ["#새로운시작"],
      selectedGenre: "ALL",
      selectedTheme: "신나는",
      currentPlaylist: [],
      previousTitles: new Set()
    };

    const albumCoverCache = new Map();

    /* ==========================================================================
       4. DOM Elements
       ========================================================================== */
    const hashtagListEl = document.getElementById("hashtagList");
    const genreListEl = document.getElementById("genreList");
    const themeListEl = document.getElementById("themeList");
    const selectedTagCountEl = document.getElementById("selectedTagCount");
    const currentThemeHintEl = document.getElementById("currentThemeHint");
    const inlineToastEl = document.getElementById("inlineToast");
    const curateBtnEl = document.getElementById("curateBtn");
    const rerollBtnEl = document.getElementById("rerollBtn");
    const resultsSectionEl = document.getElementById("resultsSection");
    const resultsEyebrowEl = document.getElementById("resultsEyebrow");
    const resultsTitleEl = document.getElementById("resultsTitle");
    const activeFiltersBarEl = document.getElementById("activeFiltersBar");
    const cardsGridEl = document.getElementById("cardsGrid");

    let toastTimeout = null;

    function showToast(message) {
      clearTimeout(toastTimeout);
      inlineToastEl.textContent = message;
      inlineToastEl.classList.add("visible");
      toastTimeout = setTimeout(() => {
        inlineToastEl.classList.remove("visible");
      }, 2600);
    }

    /* ==========================================================================
       5. Fetch Real Album Artwork (with Shimmer & Bespoke SVG Vinyl Fallback)
       ========================================================================== */
    async function getAlbumCoverUrl(song) {
      if (albumCoverCache.has(song.title)) {
        return albumCoverCache.get(song.title);
      }

      try {
        const url = `https://itunes.apple.com/search?term=${encodeURIComponent(song.query)}&media=music&entity=song&limit=1`;
        const res = await fetch(url);
        if (!res.ok) throw new Error("Artwork lookup failed");
        const data = await res.json();

        if (data.results && data.results.length > 0 && data.results[0].artworkUrl100) {
          const highRes = data.results[0].artworkUrl100.replace("100x100bb", "600x600bb");
          albumCoverCache.set(song.title, highRes);
          return highRes;
        }
      } catch (err) {
        // Offline or network restricted: cleanly keeps SVG vinyl jacket fallback
      }

      albumCoverCache.set(song.title, null);
      return null;
    }

    function attachAlbumArtwork(song, jacketEl, imgEl) {
      getAlbumCoverUrl(song).then((artUrl) => {
        if (!artUrl || !imgEl) {
          jacketEl.classList.remove("loading");
          return;
        }
        imgEl.src = artUrl;
        imgEl.onload = () => {
          imgEl.classList.add("loaded");
          jacketEl.classList.remove("loading");
        };
        imgEl.onerror = () => {
          jacketEl.classList.remove("loading");
          imgEl.remove();
        };
      });
    }

    /* ==========================================================================
       6. Render Filter Controls & Theme Switching
       ========================================================================== */
    function renderFilters() {
      // STEP 01: Hashtags (Multi-select up to 3)
      hashtagListEl.innerHTML = "";
      HASHTAGS.forEach((tag) => {
        const btn = document.createElement("button");
        btn.type = "button";
        const isActive = state.selectedTags.includes(tag);
        btn.className = "filter-chip" + (isActive ? " active" : "");
        btn.textContent = tag;
        btn.setAttribute("aria-pressed", isActive);

        btn.addEventListener("click", () => {
          const index = state.selectedTags.indexOf(tag);
          if (index > -1) {
            if (state.selectedTags.length === 1) {
              showToast("최소 1개의 마음가짐 해시태그를 선택해 주세요.");
              return;
            }
            state.selectedTags.splice(index, 1);
          } else {
            if (state.selectedTags.length >= 3) {
              showToast("마음가짐 해시태그는 최대 3개까지 선택할 수 있어요.");
              return;
            }
            state.selectedTags.push(tag);
          }
          selectedTagCountEl.textContent = state.selectedTags.length;
          renderFilters();
        });

        hashtagListEl.appendChild(btn);
      });

      // STEP 02: Genres (Single select)
      genreListEl.innerHTML = "";
      GENRES.forEach((genre) => {
        const btn = document.createElement("button");
        btn.type = "button";
        const isActive = state.selectedGenre === genre.id;
        btn.className = "filter-chip" + (isActive ? " active" : "");
        btn.textContent = genre.label;
        btn.setAttribute("aria-pressed", isActive);

        btn.addEventListener("click", () => {
          state.selectedGenre = genre.id;
          renderFilters();
        });

        genreListEl.appendChild(btn);
      });

      // STEP 03: Themes (신나는, 감성, 설렘, 휴식, 여행)
      themeListEl.innerHTML = "";
      THEMES.forEach((theme) => {
        const btn = document.createElement("button");
        btn.type = "button";
        const isActive = state.selectedTheme === theme.id;
        btn.className = "theme-card-btn" + (isActive ? " active" : "");
        btn.setAttribute("aria-pressed", isActive);
        btn.innerHTML = `
          <div class="theme-top">
            <span class="theme-name">${theme.id}</span>
            <span class="theme-swatch" style="background:${theme.color}; color:${theme.color};"></span>
          </div>
          <span class="theme-sub">${theme.desc}</span>
        `;

        btn.addEventListener("click", () => {
          state.selectedTheme = theme.id;
          document.body.setAttribute("data-theme", theme.id);
          currentThemeHintEl.textContent = `선택된 테마: ${theme.id}`;
          renderFilters();
          curateTracks(true, false);
        });

        themeListEl.appendChild(btn);
      });
    }

    /* ==========================================================================
       7. Smart Curation Engine (Always Picks 5 Distinct Real Tracks)
       ========================================================================== */
    function computeMatchScore(song, isReroll) {
      let score = 0;

      // Genre alignment
      if (state.selectedGenre === "ALL") {
        score += 18;
      } else if (song.genre === state.selectedGenre) {
        score += 60;
      } else {
        score -= 40;
      }

      // Theme alignment
      if (song.themes.includes(state.selectedTheme)) {
        score += 42;
      }

      // Hashtag overlap
      const matchedCount = song.tags.filter((t) => state.selectedTags.includes(t)).length;
      score += matchedCount * 24;

      // Avoid repeating previous 5 songs on re-recommend
      if (isReroll && state.previousTitles.has(song.title)) {
        score -= 55;
      }

      // Controlled randomness for fresh discovery
      score += Math.random() * 22;
      return score;
    }

    function curateTracks(isReroll = false, scrollToResults = false) {
      const scored = SONG_DATABASE.map((song) => ({
        song,
        score: computeMatchScore(song, isReroll)
      })).sort((a, b) => b.score - a.score);

      const chosen = [];
      const seenArtists = new Set();

      // Prioritize artist diversity first
      for (const item of scored) {
        if (chosen.length >= 5) break;
        if (!seenArtists.has(item.song.artist)) {
          chosen.push(item.song);
          seenArtists.add(item.song.artist);
        }
      }

      // Fill remaining slots if narrow filter needs same artist
      if (chosen.length < 5) {
        for (const item of scored) {
          if (chosen.length >= 5) break;
          if (!chosen.includes(item.song)) {
            chosen.push(item.song);
          }
        }
      }

      state.currentPlaylist = chosen;
      state.previousTitles = new Set(chosen.map((s) => s.title));

      renderResults();

      if (scrollToResults) {
        resultsSectionEl.scrollIntoView({ behavior: "smooth", block: "start" });
      }
    }

    /* ==========================================================================
       8. Render 5 Music Cards with Real Album Covers (No Audio Playback)
       ========================================================================== */
    function renderResults() {
      const themeInfo = THEMES.find((t) => t.id === state.selectedTheme) || THEMES[0];
      const genreInfo = GENRES.find((g) => g.id === state.selectedGenre) || GENRES[0];

      resultsEyebrowEl.textContent = `CURATED FOR · ${themeInfo.id}`;
      resultsTitleEl.textContent = `'${themeInfo.id}' 무드로 여는 올해의 첫 5곡`;

      // Render active filter badges
      activeFiltersBarEl.innerHTML = "";
      state.selectedTags.forEach((tag) => {
        const badge = document.createElement("span");
        badge.className = "summary-badge";
        badge.textContent = tag;
        activeFiltersBarEl.appendChild(badge);
      });

      const genreBadge = document.createElement("span");
      genreBadge.className = "summary-badge";
      genreBadge.textContent = `장르: ${genreInfo.label}`;
      activeFiltersBarEl.appendChild(genreBadge);

      const themeBadge = document.createElement("span");
      themeBadge.className = "summary-badge";
      themeBadge.textContent = `테마: ${themeInfo.id}`;
      activeFiltersBarEl.appendChild(themeBadge);

      // Render 5 Cards
      cardsGridEl.innerHTML = "";
      state.currentPlaylist.forEach((song, index) => {
        const card = document.createElement("article");
        card.className = "music-card";
        card.style.animationDelay = `${index * 0.065}s`;

        const trackNumber = String(index + 1).padStart(2, "0");

        const sortedTags = [
          ...song.tags.filter((t) => state.selectedTags.includes(t)),
          ...song.tags.filter((t) => !state.selectedTags.includes(t))
        ];

        const tagsHtml = sortedTags
          .map((t) => {
            const isMatched = state.selectedTags.includes(t);
            return `<span class="mini-tag${isMatched ? " matched" : ""}">${t}</span>`;
          })
          .join("");

        card.innerHTML = `
          <div>
            <div class="album-jacket loading">
              <span class="track-badge">TRACK ${trackNumber}</span>
              <span class="genre-badge">${song.genre}</span>
              <div class="jacket-fallback" aria-hidden="true">
                <svg viewBox="0 0 64 64" fill="none" stroke="currentColor" stroke-width="2">
                  <circle cx="32" cy="32" r="26" />
                  <circle cx="32" cy="32" r="18" stroke-opacity="0.45" />
                  <circle cx="32" cy="32" r="9" />
                  <circle cx="32" cy="32" r="2.5" fill="currentColor" />
                </svg>
                <span class="jacket-fallback-label">${song.album}</span>
              </div>
              <img class="album-cover-img" alt="${song.title} - ${song.artist} 공식 음반 표지" loading="lazy" />
            </div>

            <h3 class="track-title">${song.title}</h3>
            <div class="track-artist">${song.artist}</div>
            <div class="track-album">${song.album}</div>
            <p class="track-reason">${song.reason}</p>
          </div>

          <div class="track-tags">${tagsHtml}</div>
        `;

        const jacketEl = card.querySelector(".album-jacket");
        const imgEl = card.querySelector(".album-cover-img");
        attachAlbumArtwork(song, jacketEl, imgEl);

        cardsGridEl.appendChild(card);
      });
    }

    /* ==========================================================================
       9. Event Listeners & Initial Render
       ========================================================================== */
    curateBtnEl.addEventListener("click", () => {
      curateTracks(false, true);
    });

    rerollBtnEl.addEventListener("click", () => {
      rerollBtnEl.classList.remove("spinning");
      void rerollBtnEl.offsetWidth;
      rerollBtnEl.classList.add("spinning");
      curateTracks(true, false);
    });

    renderFilters();
    curateTracks(false, false);
  </script>
</body>
</html>
