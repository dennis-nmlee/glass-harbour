<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, viewport-fit=cover" />
  <title>GLASS HARBOUR — Cinematic 3D Neo-Noir Thriller</title>
  <meta name="description" content="A 12-chapter interactive 3D neo-noir mystery set in a rain-slicked harbour metropolis where engineered Resonance Glass records human memory." />
  <style>
/* GLASS HARBOUR (玻璃港) — Neo-Noir Cinematic UI Stylesheet */
:root {
  --bg: #050a12;
  --panel: rgba(9, 17, 30, 0.86);
  --panel-strong: rgba(7, 13, 24, 0.95);
  --border: rgba(148, 163, 184, 0.22);
  --border-glow: rgba(34, 211, 238, 0.45);
  --text: #f8fafc;
  --muted: #94a3b8;
  --cyan: #22d3ee;
  --amber: #fbbf24;
  --emerald: #34d399;
  --rose: #fb7185;
  --safe-b: env(safe-area-inset-bottom, 0px);
  --safe-t: env(safe-area-inset-top, 0px);
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
  -webkit-tap-highlight-color: transparent;
}

html, body {
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: var(--bg);
  color: var(--text);
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'PingFang SC', 'PingFang HK', 'Microsoft YaHei', 'Segoe UI', Roboto, sans-serif;
  line-height: 1.5;
}

.hidden { display: none !important; }

/* Full-bleed 3D Viewport */
#viewport {
  position: fixed;
  inset: 0;
  z-index: 1;
  background: #040810;
}

#gameCanvas {
  display: block;
  width: 100%;
  height: 100%;
  touch-action: none;
  cursor: grab;
}

#gameCanvas:active { cursor: grabbing; }

/* Title Screen */
#titleScreen {
  position: fixed;
  inset: 0;
  z-index: 40;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: calc(20px + var(--safe-t)) 24px calc(28px + var(--safe-b));
  background-color: #050a12;
  background-size: cover;
  background-position: center;
  transition: opacity 0.55s ease;
}

#titleScreen::before {
  content: '';
  position: absolute;
  inset: 0;
  background: linear-gradient(180deg, rgba(5,10,18,0.28) 0%, rgba(5,10,18,0.62) 55%, rgba(5,10,18,0.96) 100%);
  pointer-events: none;
}

.title-top-bar {
  position: absolute;
  top: calc(16px + var(--safe-t));
  right: 20px;
  left: 20px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  z-index: 2;
}

.lang-switch {
  display: inline-flex;
  gap: 4px;
  background: rgba(9, 17, 30, 0.78);
  border: 1px solid var(--border);
  border-radius: 999px;
  padding: 3px;
  backdrop-filter: blur(10px);
}

.lang-pill {
  border: none;
  background: transparent;
  color: var(--muted);
  font-size: 0.78rem;
  font-weight: 600;
  padding: 5px 11px;
  border-radius: 999px;
  cursor: pointer;
  transition: all 0.15s ease;
}

.lang-pill.active {
  background: var(--cyan);
  color: #04101d;
}

.title-content {
  position: relative;
  z-index: 2;
  max-width: 680px;
  margin: 0 auto;
  width: 100%;
  text-align: left;
}

.title-kicker {
  font-size: 0.74rem;
  letter-spacing: 0.22em;
  text-transform: uppercase;
  color: var(--cyan);
  font-weight: 700;
  margin-bottom: 8px;
}

.title-logo {
  font-size: clamp(2.1rem, 6vw, 3.8rem);
  font-weight: 800;
  letter-spacing: 0.06em;
  line-height: 1.08;
  margin-bottom: 10px;
  background: linear-gradient(90deg, #ffffff 0%, #bae6fd 58%, #fbbf24 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}

.title-tagline {
  font-size: clamp(0.95rem, 2.2vw, 1.12rem);
  color: #cbd5e1;
  margin-bottom: 22px;
  max-width: 540px;
}

.title-actions {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

/* Buttons */
.btn-primary {
  padding: 12px 22px;
  border-radius: 12px;
  border: none;
  background: linear-gradient(135deg, #22d3ee, #0284c7);
  color: #04101d;
  font-weight: 700;
  font-size: 0.94rem;
  cursor: pointer;
  box-shadow: 0 8px 24px rgba(34, 211, 238, 0.32);
  transition: transform 0.12s ease, filter 0.15s ease;
}

.btn-primary:hover { filter: brightness(1.08); }
.btn-primary:active { transform: scale(0.97); }

.btn-ghost {
  padding: 11px 16px;
  border-radius: 12px;
  border: 1px solid var(--border);
  background: rgba(15, 23, 42, 0.78);
  color: var(--text);
  font-weight: 600;
  font-size: 0.88rem;
  cursor: pointer;
  backdrop-filter: blur(8px);
  transition: border-color 0.15s ease, background 0.15s ease, transform 0.12s ease;
}

.btn-ghost:hover {
  border-color: var(--border-glow);
  background: rgba(30, 41, 59, 0.9);
}
.btn-ghost:active { transform: scale(0.97); }

.btn-ghost.active-toggle {
  border-color: var(--cyan);
  background: rgba(34, 211, 238, 0.18);
  color: var(--cyan);
}

.btn-danger {
  padding: 10px 16px;
  border-radius: 10px;
  border: 1px solid rgba(251, 113, 133, 0.45);
  background: rgba(136, 19, 55, 0.35);
  color: #fecdd3;
  font-weight: 600;
  font-size: 0.86rem;
  cursor: pointer;
}

/* HUD Top Bar */
#hudTop {
  position: fixed;
  top: calc(10px + var(--safe-t));
  left: 12px;
  right: 12px;
  z-index: 15;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
  pointer-events: none;
}

.hud-group {
  display: flex;
  align-items: center;
  gap: 6px;
  pointer-events: auto;
}

.chapter-badge {
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 7px 12px;
  backdrop-filter: blur(10px);
  max-width: 58vw;
}

.chapter-meta {
  font-size: 0.66rem;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  color: var(--cyan);
  font-weight: 700;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.chapter-name {
  font-size: 0.92rem;
  font-weight: 700;
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.hud-chip {
  height: 36px;
  padding: 0 11px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: var(--panel);
  color: var(--text);
  font-size: 0.8rem;
  font-weight: 600;
  cursor: pointer;
  backdrop-filter: blur(10px);
  white-space: nowrap;
}

.hud-chip:hover { border-color: var(--border-glow); }

.fps-badge {
  font-size: 0.7rem;
  color: var(--muted);
  background: rgba(5, 10, 18, 0.65);
  border: 1px solid var(--border);
  border-radius: 8px;
  padding: 4px 8px;
  font-variant-numeric: tabular-nums;
}

/* Toast Notification */
#toast {
  position: fixed;
  top: calc(68px + var(--safe-t));
  left: 50%;
  transform: translateX(-50%) translateY(-10px);
  z-index: 35;
  padding: 8px 16px;
  border-radius: 999px;
  background: var(--panel-strong);
  border: 1px solid var(--cyan);
  color: var(--cyan);
  font-size: 0.8rem;
  font-weight: 700;
  letter-spacing: 0.05em;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.25s ease, transform 0.25s ease;
  max-width: 90vw;
  text-align: center;
}

#toast.show {
  opacity: 1;
  transform: translateX(-50%) translateY(0);
}

/* Bottom Interactive Dock + Narrative Card */
#bottomDock {
  position: fixed;
  left: 12px;
  right: 12px;
  bottom: calc(12px + var(--safe-b));
  z-index: 16;
  max-width: 820px;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 8px;
  pointer-events: none;
}

.action-strip {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 6px;
  flex-wrap: wrap;
  pointer-events: auto;
}

.tool-pills {
  display: flex;
  gap: 6px;
  flex-wrap: wrap;
}

.inspect-hint {
  font-size: 0.72rem;
  color: #cbd5e1;
  background: rgba(5, 10, 18, 0.68);
  padding: 4px 10px;
  border-radius: 999px;
  border: 1px solid rgba(148, 163, 184, 0.16);
}

.story-card {
  pointer-events: auto;
  background: var(--panel);
  border: 1px solid var(--border);
  border-radius: 16px;
  padding: 14px 16px;
  backdrop-filter: blur(14px);
  box-shadow: 0 14px 38px rgba(0, 0, 0, 0.55);
}

.dialogue-row {
  display: flex;
  gap: 14px;
  align-items: flex-start;
}

.speaker-portrait {
  width: 64px;
  height: 64px;
  border-radius: 12px;
  object-fit: cover;
  border: 1px solid var(--border-glow);
  flex-shrink: 0;
  background: #0f172a;
}

.dialogue-body {
  flex: 1;
  min-width: 0;
}

.speaker-name {
  font-size: 0.78rem;
  font-weight: 700;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  color: var(--amber);
  margin-bottom: 4px;
}

.dialogue-text {
  font-size: 0.94rem;
  color: var(--text);
  line-height: 1.52;
}

.choices-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
  margin-top: 12px;
}

.choice-btn {
  text-align: left;
  padding: 10px 14px;
  border-radius: 11px;
  border: 1px solid rgba(34, 211, 238, 0.35);
  background: rgba(15, 23, 42, 0.85);
  color: var(--text);
  font-size: 0.88rem;
  font-weight: 600;
  cursor: pointer;
  transition: all 0.15s ease;
}

.choice-btn:hover {
  background: rgba(34, 211, 238, 0.18);
  border-color: var(--cyan);
}

.story-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 10px;
  gap: 10px;
}

.clue-counter {
  font-size: 0.76rem;
  color: var(--muted);
  font-weight: 600;
}

/* Modal / Overlay Containers */
.modal-backdrop {
  position: fixed;
  inset: 0;
  z-index: 30;
  background: rgba(4, 8, 16, 0.82);
  backdrop-filter: blur(8px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 16px;
}

.modal-box {
  width: 100%;
  max-width: 680px;
  max-height: 88dvh;
  overflow-y: auto;
  background: var(--panel-strong);
  border: 1px solid var(--border-glow);
  border-radius: 18px;
  padding: 20px;
  box-shadow: 0 24px 60px rgba(0, 0, 0, 0.65);
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 14px;
}

.modal-title {
  font-size: 1.15rem;
  font-weight: 800;
  color: var(--text);
}

/* Cinematic Key Frame Insert */
.keyframe-img {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
  border-radius: 12px;
  border: 1px solid var(--border);
  margin-bottom: 12px;
  background: #0a1220;
}

/* Mechanic Panels */
.tuner-wave {
  width: 100%;
  height: 92px;
  border-radius: 12px;
  background: #040d18;
  border: 1px solid rgba(34, 211, 238, 0.3);
  margin: 12px 0;
  display: block;
}

.slider-row {
  margin-bottom: 12px;
}

.slider-label {
  display: flex;
  justify-content: space-between;
  font-size: 0.82rem;
  color: #cbd5e1;
  margin-bottom: 4px;
}

input[type="range"] {
  width: 100%;
  accent-color: var(--cyan);
  height: 26px;
}

/* Timing Ring Arena */
.timing-arena {
  position: relative;
  width: 190px;
  height: 190px;
  margin: 16px auto;
  display: flex;
  align-items: center;
  justify-content: center;
}

.timing-target {
  position: absolute;
  width: 96px;
  height: 96px;
  border-radius: 50%;
  border: 5px solid var(--amber);
  box-shadow: 0 0 18px rgba(251, 191, 36, 0.45);
}

.timing-ring {
  position: absolute;
  width: 180px;
  height: 180px;
  border-radius: 50%;
  border: 4px solid var(--cyan);
  box-shadow: 0 0 16px rgba(34, 211, 238, 0.55);
}

/* Deduction Options */
.deduction-grid {
  display: grid;
  gap: 8px;
  margin: 12px 0;
}

.deduction-item {
  padding: 10px 12px;
  border-radius: 10px;
  border: 1px solid var(--border);
  background: rgba(15, 23, 42, 0.7);
  color: var(--text);
  text-align: left;
  font-size: 0.86rem;
  cursor: pointer;
}

.deduction-item.selected {
  border-color: var(--cyan);
  background: rgba(34, 211, 238, 0.2);
}

/* Grids for Chapters, Cast, Clues, Endings */
.card-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 10px;
}

.info-card {
  background: rgba(15, 23, 42, 0.72);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 12px;
}

.info-card img {
  width: 100%;
  aspect-ratio: 16 / 9;
  object-fit: cover;
  border-radius: 8px;
  margin-bottom: 8px;
}

.cast-card {
  display: flex;
  gap: 10px;
  align-items: flex-start;
  background: rgba(15, 23, 42, 0.72);
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 10px;
}

.cast-card img {
  width: 58px;
  height: 58px;
  border-radius: 10px;
  object-fit: cover;
  flex-shrink: 0;
}

.trust-bar-wrap {
  height: 6px;
  background: rgba(148, 163, 184, 0.2);
  border-radius: 999px;
  overflow: hidden;
  margin-top: 6px;
}

.trust-bar-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--cyan), var(--amber));
}

/* Ending Screen */
#endingScreen {
  position: fixed;
  inset: 0;
  z-index: 45;
  background: rgba(4, 8, 16, 0.94);
  backdrop-filter: blur(12px);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.ending-card {
  max-width: 620px;
  width: 100%;
  background: var(--panel-strong);
  border: 1px solid var(--amber);
  border-radius: 20px;
  padding: 24px;
  text-align: center;
}

.ending-code {
  font-size: 0.75rem;
  letter-spacing: 0.16em;
  color: var(--amber);
  font-weight: 700;
  margin-bottom: 8px;
}

.ending-title {
  font-size: 1.85rem;
  font-weight: 800;
  margin-bottom: 14px;
}

.ending-text {
  font-size: 0.98rem;
  line-height: 1.68;
  color: #e2e8f0;
  margin-bottom: 20px;
  text-align: left;
}

@media (max-width: 640px) {
  .speaker-portrait { width: 52px; height: 52px; }
  .dialogue-text { font-size: 0.88rem; }
  .inspect-hint { display: none; }
  .fps-badge { display: none; }
  .hud-chip { padding: 0 8px; font-size: 0.74rem; height: 32px; }
}

  </style>
</head>
<body>
  <div id="viewport">
    <canvas id="gameCanvas" aria-label="Glass Harbour 3D Interactive Scene"></canvas>
  </div>

  <section id="titleScreen" style="background-image:url('cover.jpg')">
    <div class="title-top-bar">
      <div class="lang-switch" role="group" aria-label="Language selection">
        <button class="lang-pill active" data-lang="en" type="button">EN</button>
        <button class="lang-pill" data-lang="zh-CN" type="button">简体中文</button>
        <button class="lang-pill" data-lang="zh-HK" type="button">香港粵語</button>
      </div>
      <button class="hud-chip" id="titleSettingsBtn" type="button">Settings</button>
    </div>

    <div class="title-content">
      <div class="title-kicker">12 CHAPTERS &bull; 6 ENDINGS &bull; REAL-TIME 3D</div>
      <h1 class="title-logo" id="titleLogo">GLASS HARBOUR</h1>
      <p class="title-tagline" id="titleTagline">Every skyscraper remembers what the rain tries to wash away.</p>
      <div class="title-actions">
        <button class="btn-primary" id="newGameBtn" type="button">Begin Investigation</button>
        <button class="btn-ghost hidden" id="continueGameBtn" type="button">Resume Chapter</button>
        <button class="btn-ghost" id="titleChaptersBtn" type="button">Chapters</button>
        <button class="btn-ghost" id="titleEndingsBtn" type="button">Endings</button>
      </div>
    </div>
  </section>

  <header id="hudTop" class="hidden">
    <div class="hud-group">
      <div class="chapter-badge">
        <div class="chapter-meta" id="hudChapterMeta">CH 1 • 22:14</div>
        <div class="chapter-name" id="hudChapterName">Pier 7 Ferry Terminal</div>
      </div>
      <span class="fps-badge" id="fpsBadge">60 FPS</span>
    </div>
    <div class="hud-group">
      <button class="hud-chip" id="dossierBtn" type="button">Dossier</button>
      <button class="hud-chip" id="chaptersBtn" type="button">Chapters</button>
      <button class="hud-chip" id="settingsBtn" type="button">Settings</button>
    </div>
  </header>

  <div id="toast" role="status" aria-live="polite"></div>

  <section id="bottomDock" class="hidden">
    <div class="action-strip">
      <div class="tool-pills">
        <button class="btn-ghost" id="resonanceBtn" type="button">Resonance Vision</button>
        <button class="btn-ghost" id="sonarBtn" type="button">Sonar Pulse</button>
        <button class="btn-ghost" id="cinematicBtn" type="button">Key Frame</button>
        <button class="btn-primary hidden" id="mechanicTriggerBtn" type="button">Calibrate</button>
      </div>
      <div class="inspect-hint" id="inspectHint">Drag to orbit 3D scene • Tap glowing prisms to investigate</div>
    </div>

    <div class="story-card">
      <div class="dialogue-row">
        <img class="speaker-portrait" id="speakerPortrait" src="cover.jpg" alt="Character portrait" />
        <div class="dialogue-body">
          <div class="speaker-name" id="speakerName">Julian Lam</div>
          <div class="dialogue-text" id="dialogueText"></div>
        </div>
      </div>
      <div class="choices-list hidden" id="choicesList"></div>
      <div class="story-footer">
        <span class="clue-counter" id="clueCounter">Clues: 0 / 3</span>
        <button class="btn-primary" id="nextDialogueBtn" type="button">Continue</button>
      </div>
    </div>
  </section>

  <div id="modalBackdrop" class="modal-backdrop hidden" role="dialog" aria-modal="true">
    <div class="modal-box">
      <div class="modal-header">
        <h2 class="modal-title" id="modalTitle">Modal</h2>
        <button class="hud-chip" id="modalCloseBtn" type="button">Close</button>
      </div>
      <div id="modalBody"></div>
    </div>
  </div>

  <section id="endingScreen" class="hidden">
    <div class="ending-card">
      <img class="keyframe-img" id="endingImg" src="ch12.jpg" alt="Ending scene" />
      <div class="ending-code" id="endingCode">528 Hz</div>
      <h2 class="ending-title" id="endingTitle">The Open Sky</h2>
      <p class="ending-text" id="endingText"></p>
      <div class="title-actions" style="justify-content:center;">
        <button class="btn-primary" id="endingReturnBtn" type="button">Return to Title</button>
        <button class="btn-ghost" id="endingCodexBtn" type="button">Endings</button>
      </div>
    </div>
  </section>

  <script>
  (function () {
// GLASS HARBOUR (玻璃港) — Complete 12-Chapter Trilingual Narrative, Cast, Mechanics & 6 Endings
// Languages: 'en' (English), 'zh-CN' (简体中文), 'zh-HK' (香港粵語)

const UI_TEXT = {
  en: {
    gameTitle: 'GLASS HARBOUR',
    tagline: 'Every skyscraper remembers what the rain tries to wash away.',
    newGame: 'Begin Investigation',
    continueGame: 'Resume Chapter',
    chapters: 'Chapters',
    dossier: 'Dossier',
    endings: 'Endings',
    settings: 'Settings',
    close: 'Close',
    next: 'Continue',
    inspectHint: 'Drag to orbit 3D scene • Tap glowing prisms to investigate',
    resonanceBtn: 'Resonance Vision',
    sonarBtn: 'Sonar Pulse',
    cinematicBtn: 'Key Frame',
    clueFound: 'CLUE RECORDED',
    mechanicComplete: 'SYNCHRONIZED',
    trustLabel: 'Trust Matrix',
    cluesLabel: 'Collected Evidence',
    chapterSelectTitle: 'Chapter Replay',
    endingsTitle: 'Endings Codex',
    settingsTitle: 'Audio, Visuals & Language',
    languageLabel: 'Language / 语言 / 語言',
    qualityLabel: '3D Graphics Quality',
    masterVol: 'Master Volume',
    musicVol: 'Music & Ambience',
    sfxVol: 'Effects & Voices',
    muteAudio: 'Mute All Audio',
    unmuteAudio: 'Unmute Audio',
    resetSave: 'Reset All Progress',
    resetConfirm: 'Tap again to confirm full reset',
    locked: 'Locked',
    unlocked: 'Unlocked',
    playChapter: 'Play',
    replayEnding: 'Return to Title',
    tunerTitle: 'Harmonic Phase-Tuner',
    tunerDesc: 'Match both frequency and phase to peel back the acoustic imprint.',
    tunerLock: 'Lock Frequency',
    timingTitle: 'Timed Resonance Window',
    timingDesc: 'Tap LOCK when the shrinking cyan ring enters the amber target zone.',
    timingLock: 'LOCK NOW',
    deductionTitle: 'Forensic Triangulation',
    deductionDesc: 'Select the two evidence leads that expose the contradiction.',
    deductionSubmit: 'Verify Link',
    sonarPrompt: 'Emit Sonar Pulses into the flooded chamber to reveal the hidden route.',
    resonancePrompt: 'Activate Resonance Vision in the bottom bar to reveal the thermal-optical echo.',
    finalChoiceTitle: 'THE RESONANCE CORE — FINAL PROTOCOL',
    finalChoiceDesc: 'Your alliances and discoveries across the harbour converge here. Choose the city\'s fate.'
  },
  'zh-CN': {
    gameTitle: '玻璃港',
    tagline: '每一座玻璃摩天楼，都记住了暴雨试图冲刷的秘密。',
    newGame: '开始调查',
    continueGame: '继续进度',
    chapters: '章节回放',
    dossier: '档案与人物',
    endings: '结局图鉴',
    settings: '设置',
    close: '关闭',
    next: '继续',
    inspectHint: '拖动旋转 3D 场景 • 点击发光棱镜调查线索',
    resonanceBtn: '共鸣视界',
    sonarBtn: '声呐脉冲',
    cinematicBtn: '电影剧照',
    clueFound: '已收录线索',
    mechanicComplete: '同步完成',
    trustLabel: '人物信任矩阵',
    cluesLabel: '已收集证据',
    chapterSelectTitle: '章节选择',
    endingsTitle: '六重结局图鉴',
    settingsTitle: '音频、画质与语言',
    languageLabel: 'Language / 语言 / 語言',
    qualityLabel: '3D 画面品质',
    masterVol: '主音量',
    musicVol: '配乐与环境音',
    sfxVol: '音效与人声提示',
    muteAudio: '静音',
    unmuteAudio: '取消静音',
    resetSave: '重置所有进度',
    resetConfirm: '再次点击以确认完全重置',
    locked: '未解锁',
    unlocked: '已解锁',
    playChapter: '进入章节',
    replayEnding: '返回主界面',
    tunerTitle: '谐波相位调谐器',
    tunerDesc: '校准频率与相位，剥离玻璃中封存的声学残影。',
    tunerLock: '锁定频率',
    timingTitle: '限时共鸣窗口',
    timingDesc: '当收缩的青色光环进入琥珀色目标区时，立即点击锁定。',
    timingLock: '立即锁定',
    deductionTitle: '法证线索三角核验',
    deductionDesc: '选出两条能够揭穿证词矛盾的关键证据。',
    deductionSubmit: '核验关联',
    sonarPrompt: '向积水隧道发射声呐脉冲，以探测隐藏通道。',
    resonancePrompt: '开启底部「共鸣视界」，显影隐藏的热光学记忆残影。',
    finalChoiceTitle: '共鸣核心 — 终极协议',
    finalChoiceDesc: '你在整座海港建立的信任与真相汇聚于此。决定这座城市的未来。'
  },
  'zh-HK': {
    gameTitle: '玻璃港',
    tagline: '每一座玻璃幕牆大廈，都記住咗暴雨想沖走嘅秘密。',
    newGame: '開始調查',
    continueGame: '繼續進度',
    chapters: '章節重溫',
    dossier: '檔案同人物',
    endings: '結局圖鑑',
    settings: '設定',
    close: '關閉',
    next: '繼續',
    inspectHint: '拖動轉動 3D 場景 • 撳發光棱鏡調查線索',
    resonanceBtn: '共鳴視界',
    sonarBtn: '聲納脈衝',
    cinematicBtn: '電影劇照',
    clueFound: '已收錄線索',
    mechanicComplete: '同步完成',
    trustLabel: '人物信任度',
    cluesLabel: '已收集證據',
    chapterSelectTitle: '章節重溫',
    endingsTitle: '六重結局圖鑑',
    settingsTitle: '音效、畫質同語言',
    languageLabel: 'Language / 语言 / 語言',
    qualityLabel: '3D 畫質設定',
    masterVol: '總音量',
    musicVol: '配樂同環境聲',
    sfxVol: '音效同人聲提示',
    muteAudio: '靜音',
    unmuteAudio: '恢復聲音',
    resetSave: '重設所有進度',
    resetConfirm: '再撳多一次確認重設',
    locked: '未解鎖',
    unlocked: '已解鎖',
    playChapter: '進入章節',
    replayEnding: '返回主畫面',
    tunerTitle: '諧波相位調諧器',
    tunerDesc: '校準頻率同相位，還原封存喺玻璃入面嘅聲學殘影。',
    tunerLock: '鎖定頻率',
    timingTitle: '限時共鳴窗口',
    timingDesc: '當收縮緊嘅青色光圈入到琥珀目標區，即刻撳鎖定。',
    timingLock: '即刻鎖定',
    deductionTitle: '法證線索核對',
    deductionDesc: '揀出兩條可以拆穿口供破綻嘅關鍵證據。',
    deductionSubmit: '核對關聯',
    sonarPrompt: '向水浸隧道發射聲納脈衝，探測隱藏路線。',
    resonancePrompt: '開啟下面嘅「共鳴視界」，睇穿隱藏嘅熱光學記憶殘影。',
    finalChoiceTitle: '共鳴核心 — 最終協議',
    finalChoiceDesc: '你成晚喺海港搵到嘅真相兼建立嘅信任都喺度匯合。決定呢座城市嘅命運。'
  }
};

const CAST = {
  clara: {
    id: 'clara',
    portrait: 'char_clara.jpg',
    name: { en: 'Dr. Clara Lam', 'zh-CN': '林清岚博士', 'zh-HK': '林清嵐博士' },
    role: { en: 'Lead Acoustic Physicist (Missing)', 'zh-CN': '首席声学物理学家（失踪）', 'zh-HK': '首席聲學物理學家（失蹤）' },
    bio: {
      en: 'Julian’s estranged sister and architect of the Resonance Glass alloy. Vanished 72 hours ago after sending a voice memo timestamped 14 minutes in the future.',
      'zh-CN': '林致远疏远多年的妹妹，共鸣玻璃合金的核心发明人。72小时前失踪，仅留下一条时间戳超前14分钟的语音备忘录。',
      'zh-HK': '致遠疏遠咗好多年嘅妹妹，亦係共鳴玻璃核心研發者。72個鐘前失蹤，淨係留低一條時間戳早過現實14分鐘嘅語音。'
    }
  },
  evelyn: {
    id: 'evelyn',
    portrait: 'char_evelyn.jpg',
    name: { en: 'Evelyn Kwok', 'zh-CN': '郭咏琳', 'zh-HK': '郭詠琳' },
    role: { en: 'Chief Risk Officer, Vespera Glassworks', 'zh-CN': '维斯佩拉玻璃集团首席风控官', 'zh-HK': '維斯佩拉玻璃集團首席風控官' },
    bio: {
      en: 'Measured, razor-sharp, and always three steps ahead. Protects the city’s financial stability with velvet steel—yet secretly funded Clara’s containment failsafe.',
      'zh-CN': '冷静克制、深谋远虑的金融与工业风险操盘手。表面维护集团秩序，暗中却为清岚的熔断机制提供了资金。',
      'zh-HK': '冷靜犀利、永遠快人三步嘅集團高層。表面上死守維斯佩拉嘅利益，但暗地裡竟然資助過清嵐整保險裝置。'
    }
  },
  sora: {
    id: 'sora',
    portrait: 'char_sora.jpg',
    name: { en: 'Sora Takahashi', 'zh-CN': '高桥空', 'zh-HK': '高橋空' },
    role: { en: 'Nocturnal Sound Artist & Pirate Radio Engineer', 'zh-CN': '夜间声音艺术家 / 地下电台工程师', 'zh-HK': '深夜聲音藝術家／地下電台工程師' },
    bio: {
      en: 'Runs a warm analog tape workshop in Sheung Wan. Listens to the harbour’s forgotten frequencies and trusts craftsmanship over institutions.',
      'zh-CN': '在上环经营一间温暖的模拟磁带工坊。她倾听海港被遗忘的频率，信任手艺远胜于权威机构。',
      'zh-HK': '喺上環開咗間充滿舊磁帶機嘅聲學閣樓。佢成日聽住海港啲冷門頻率，信手藝多過信大機構。'
    }
  },
  chau: {
    id: 'chau',
    portrait: 'char_chau.jpg',
    name: { en: 'Inspector Mei-Ling Chau', 'zh-CN': '周美玲督察', 'zh-HK': '周美玲督察' },
    role: { en: 'Marine Police Cyber-Forensics Lead', 'zh-CN': '水警网络法证科主管', 'zh-HK': '水警網絡法證科主管' },
    bio: {
      en: 'Dry-humored, incorruptible, and relentlessly thorough. Distrusts corporate cover-ups and vigilantes alike—only verifiable chain-of-custody earns her backing.',
      'zh-CN': '冷面幽默、铁面无私的水警法证主管。她既不轻信财团公关，也不纵容私力救济——唯有完整的证据链能赢得她的支持。',
      'zh-HK': '冷面幽默、一板一眼嘅水警法證主管。佢唔信大財團公關，亦唔信私自查案——只有齊全嘅證據鏈先可以說服佢。'
    }
  },
  julian: {
    id: 'julian',
    portrait: 'cover.jpg',
    name: { en: 'Julian Lam', 'zh-CN': '林致远', 'zh-HK': '林致遠' },
    role: { en: 'Forensic Acoustic Architect', 'zh-CN': '法证声学建筑师', 'zh-HK': '法證聲學建築師' },
    bio: { en: 'Protagonist.', 'zh-CN': '主角。', 'zh-HK': '主角。' }
  }
};

const CHAPTERS = [
  {
    id: 'ch01',
    num: 1,
    art: 'ch01.jpg',
    time: '22:14 • TYPHOON SIGNAL NO. 8',
    title: { en: 'Pier 7 Ferry Terminal', 'zh-CN': '七号码头', 'zh-HK': '七號碼頭' },
    location: { en: 'Central Waterfront', 'zh-CN': '中环海滨', 'zh-HK': '中環海濱' },
    hotspots: [
      {
        pos: [-2.4, 1.4, 2.2],
        clueId: 'clue_lens',
        title: { en: 'Cracked Prism Lens', 'zh-CN': '裂纹棱镜镜片', 'zh-HK': '裂紋棱鏡鏡片' },
        text: {
          en: 'Clara’s calibration prism, wedged under a timber bollard. Etched along the rim: "432 Hz — Do not trust the Atrium feed."',
          'zh-CN': '清岚的校准棱镜卡在木质系缆桩下，边缘刻着小字：“432 Hz — 勿信中庭信号。”',
          'zh-HK': '清嵐嘅校準棱鏡攝咗喺木樁下面，邊位刻住行細字：「432 Hz — 唔好信中庭個訊號。」'
        }
      },
      {
        pos: [2.2, 1.1, -3.5],
        clueId: 'clue_ferry_manifest',
        title: { en: 'Last Ferry Log', 'zh-CN': '末班渡轮日志', 'zh-HK': '尾班渡輪日誌' },
        text: {
          en: 'The 22:00 Star Ferry crossed empty except for one passenger carrying a brass hydrophone case—matching Clara’s Observatory gear.',
          'zh-CN': '22:00 的渡轮几乎空无一人，唯有一名提着黄铜水听器箱的乘客——与清岚气象台的设备完全一致。',
          'zh-HK': '22:00 班渡輪差唔多冇人，得一個拎住黃銅水聽器箱嘅乘客——同清嵐氣象台嗰套裝備一模一樣。'
        }
      },
      {
        pos: [0.2, 2.2, 0.5],
        clueId: 'clue_timestamp',
        title: { en: 'Future-Stamped Memo', 'zh-CN': '超前时间戳语音', 'zh-HK': '超前時間戳語音' },
        text: {
          en: 'Your phone’s encrypted voicemail arrived at 22:14, yet its acoustic carrier header is stamped 22:28—a 14-minute glass-delay anomaly.',
          'zh-CN': '手机加密语音在22:14送达，但声学载波头却标注为22:28——整整14分钟的玻璃延迟异常。',
          'zh-HK': '電話嘅加密語音喺 22:14 收到，但聲學載波標記竟然係 22:28——足足早咗14分鐘嘅玻璃延遲異常。'
        }
      }
    ],
    mechanic: {
      type: 'tuner',
      targetFreq: 432,
      targetPhase: 68,
      tolerance: 12,
      prompt: {
        en: 'Tune Clara’s Harmonic Prism to 432 Hz / 68% Phase to decode the pier’s glass reflection.',
        'zh-CN': '将清岚的谐波棱镜调谐至 432 Hz / 68% 相位，解码码头玻璃中的声学残影。',
        'zh-HK': '將清嵐嘅諧波棱鏡調去 432 Hz / 68% 相位，解開碼頭玻璃入面嘅聲學殘影。'
      }
    },
    dialogue: [
      {
        speaker: 'julian',
        text: {
          en: 'Rain sheets across Pier 7 like static on an old monitor. Three years without a word from Clara—and tonight she leaves me a prism and a voice message from fourteen minutes in the future.',
          'zh-CN': '暴雨像老式监视器的雪花噪点一样扑打在七号码头上。清岚三年音讯全无，今晚却留给我一枚棱镜，还有一条来自十四分钟后的语音。',
          'zh-HK': '大雨好似舊電視雪花咁打落七號碼頭。清嵐三年冇聯絡我，今晚竟然留低一塊棱鏡，仲有一條來自十四分鐘後嘅語音。'
        }
      },
      {
        speaker: 'clara',
        text: {
          en: '[Echo Playback] "Julian, if the pier glass is singing, you’re already late. Vespera didn’t stop at soundproofing the skyline. Take the prism to Sora in Sheung Wan—before Chau seals the harbour."',
          'zh-CN': '【残影回放】“致远，如果码头的玻璃开始共鸣，说明你已经迟了。维斯佩拉绝不只是给摩天楼做隔音。带着棱镜去上环找高桥空——趁周督察封锁海港之前。”',
          'zh-HK': '【殘影回放】「致遠，如果碼頭塊玻璃開始響，即係你已經遲咗。維斯佩拉唔止係幫大廈做隔音咁簡單。拎住塊棱鏡去上環搵高橋空——趁周督察封港之前。」'
        }
      },
      {
        speaker: 'chau',
        text: {
          en: 'A patrol launch spotlights the wet planks. Inspector Mei-Ling Chau steps off the gangway, collar raised against the wind. "Mr. Lam. Funny how acoustic engineers always turn up when a missing physicist’s badge pings our pier."',
          'zh-CN': '巡逻艇的探照灯扫过湿滑的木板。周美玲督察立起风衣领口走上栈桥：“林先生，真巧，失踪物理学家的门禁刚在码头响起，声学工程师就现身了。”',
          'zh-HK': '水警巡邏艇支射燈掃過濕淋淋嘅木板。周美玲督察反起風褸領行上嚟：「林生，咁啱嘅？失蹤物理學家張證啱啱喺碼頭響警號，聲學工程師就出現。」'
        },
        choices: [
          {
            label: { en: 'Show her the cracked prism honestly', 'zh-CN': '坦诚出示裂纹棱镜', 'zh-HK': '老實畀佢睇塊裂紋棱鏡' },
            effects: { chau: 2, truth: 1 },
            reply: {
              speaker: 'chau',
              text: {
                en: 'Chau studies the prism’s faint cyan sheen. "Vespera proprietary silicate. Keep your phone on, Lam. If you find Clara before I do, call me—not her lawyers."',
                'zh-CN': '周美玲端详着棱镜微弱的青光：“维斯佩拉的专利硅酸盐。保持手机开机，林致远。要是你先找到清岚，打给我，别打给她的律师。”',
                'zh-HK': '周美玲望住塊棱鏡微弱嘅青光：「維斯佩拉嘅專利矽酸鹽。開住電話呀林致遠。如果你搵到清嵐先，打畀我，唔好搵佢啲律師。」'
              }
            }
          },
          {
            label: { en: 'Pocket the prism and claim it’s a family errand', 'zh-CN': '收起棱镜，称只是家事', 'zh-HK': '收埋棱鏡，話淨係屋企事' },
            effects: { chau: -1, sora: 1 },
            reply: {
              speaker: 'chau',
              text: {
                en: 'Her eyes narrow just a fraction. "Nobody crosses the harbour in a Signal 8 storm for a family chat. Stay out of restricted water, Mr. Lam."',
                'zh-CN': '她微微眯起眼：“没人会顶着八号风球渡海只为叙旧。离管制水域远点，林先生。”',
                'zh-HK': '佢微微瞇起雙眼：「冇人會頂住八號風球過海齋傾家常。行遠啲唔好入管制水域呀，林生。」'
              }
            }
          }
        ]
      }
    ]
  },
  {
    id: 'ch02',
    num: 2,
    art: 'ch02.jpg',
    time: '22:48 • SHEUNG WAN',
    title: { en: 'Sheung Wan Acoustic Loft', 'zh-CN': '上环声学阁楼', 'zh-HK': '上環聲學閣樓' },
    location: { en: 'Upper Lascar Row', 'zh-CN': '摩罗上街', 'zh-HK': '摩羅上街' },
    hotspots: [
      {
        pos: [-1.8, 1.8, -1.0],
        clueId: 'clue_oscilloscope',
        title: { en: 'Amber Oscilloscope Trace', 'zh-CN': '琥珀色示波器波形', 'zh-HK': '琥珀色示波器波形' },
        text: {
          en: 'A clean 528 Hz carrier wave hides a second sub-audible layer: heartbeat rhythms recorded through office glass.',
          'zh-CN': '清晰的 528 Hz 载波下藏着次声层：透过写字楼玻璃录下的真实心跳节律。',
          'zh-HK': '清晰嘅 528 Hz 載波下面收埋咗次聲層：隔住寫字樓玻璃錄落嚟嘅真實心跳聲。'
        }
      },
      {
        pos: [1.6, 2.0, -1.1],
        clueId: 'clue_reel_tape',
        title: { en: 'Master Tape #19', 'zh-CN': '19号母带', 'zh-HK': '19號母帶' },
        text: {
          en: 'Labeled "Project Mnemosyne — Pilot." Clara’s handwriting notes that Resonance Glass retains 14 minutes of thermal-optical memory.',
          'zh-CN': '标着“记忆女神计划——试运行”。清岚的字迹写明：共鸣玻璃能留存14分钟的热光学记忆。',
          'zh-HK': '貼住「記憶女神計劃——試行」。清嵐手寫記低：共鳴玻璃可以留住14分鐘嘅熱光學記憶。'
        }
      },
      {
        pos: [0.0, 1.7, -0.8],
        clueId: 'clue_tram_ticket',
        title: { en: 'Stamped Tram Token', 'zh-CN': '打孔电车筹码', 'zh-HK': '打窿電車籌碼' },
        text: {
          en: 'A midnight Western Market tram pass tucked inside Clara’s prism velvet pouch, dusted with copper filings.',
          'zh-CN': '塞在清岚棱镜丝绒袋里的午夜西港城电车票，边缘沾着铜屑。',
          'zh-HK': '攝喺清嵐棱鏡絲絨袋入面嘅午夜西港城電車飛，邊位仲沾住銅粉。'
        }
      }
    ],
    mechanic: {
      type: 'tuner',
      targetFreq: 528,
      targetPhase: 34,
      tolerance: 12,
      prompt: {
        en: 'Match Sora’s reel-to-reel deck to 528 Hz / 34% Phase to strip the corporate encryption.',
        'zh-CN': '将高桥空的开盘机调谐至 528 Hz / 34% 相位，剥离集团加密层。',
        'zh-HK': '將高橋空部開盤機校到 528 Hz / 34% 相位，拆開集團嘅加密層。'
      }
    },
    dialogue: [
      {
        speaker: 'sora',
        text: {
          en: 'Sora slides her studio headphones off with a wry grin, soldering iron still glowing amber. "So you’re the famous brother. Clara said you’d stare at the ceiling acoustics before saying hello."',
          'zh-CN': '高桥空摘下监听耳机，带着促狭的微笑，电烙铁还泛着琥珀微光：“你就是那位大名鼎鼎的哥哥。清岚说你进门一定会先打量天花板的吸音结构，再打招呼。”',
          'zh-HK': '高橋空除低耳筒笑住講，支辣雞仲發住暖光：「你就係傳說中嘅阿哥？清嵐話你一入嚟實會望天花板啲吸音結構先，再同人打招呼。」'
        }
      },
      {
        speaker: 'sora',
        text: {
          en: '"Listen close. Every curtain-wall tower Vespera built since 2027 is a microphone AND a camera. When the typhoon pressure drops, the glass starts leaking memories onto the harbour airwaves."',
          'zh-CN': '“听好了。维斯佩拉自2027年起建的每一座幕墙大厦，既是麦克风也是摄像头。一旦台风气压骤降，玻璃里封存的记忆就会顺着海港电波外泄。”',
          'zh-HK': '「聽真啲。維斯佩拉自2027年起嘅每一座玻璃幕牆大廈，既係咪高峰又係鏡頭。一到打風氣壓跌，玻璃封存嘅記憶就會漏晒落海港電波度。」'
        },
        choices: [
          {
            label: { en: 'Promise Sora you’ll expose the entire network', 'zh-CN': '向高桥空承诺彻底曝光整个网络', 'zh-HK': '應承高橋空會徹底踢爆成個網絡' },
            effects: { sora: 2, truth: 1 },
            reply: {
              speaker: 'sora',
              text: {
                en: 'She hands you a pocket copper transceiver. "Good. Catch the midnight tram east—a Vespera courier rides the upper deck every storm night. Intercept their glass reflection."',
                'zh-CN': '她递给你一枚袖珍铜制收发器：“好。搭午夜东行电车——每个风暴夜，维斯佩拉的信使都会坐在上层。截获他们的玻璃反射信号。”',
                'zh-HK': '佢遞個袖珍銅製收發器畀你：「爽快。搭午夜東行電車——每次打風，維斯佩拉個信差都會坐上層。攔截佢哋塊玻璃反射訊號。」'
              }
            }
          },
          {
            label: { en: 'Ask if Clara is truly safe before taking sides', 'zh-CN': '先确认清岚的安危，再决定立场', 'zh-HK': '問清楚清嵐安唔安全先決定企邊邊' },
            effects: { clara: 1, sora: 1, stability: 1 },
            reply: {
              speaker: 'sora',
              text: {
                en: 'Sora’s smile softens. "Fair. Clara’s alive—she’s hiding inside a blind spot in the grid. Follow the midnight tram east; it leads straight to Evelyn Kwok’s meeting."',
                'zh-CN': '高桥空的笑意柔和下来：“合情合理。清岚还活着，她藏在网格的盲区里。乘午夜东行电车，它会把你引向郭咏琳的密会。”',
                'zh-HK': '高橋空收起啲玩笑：「公道。清嵐仲安全，佢匿埋喺網絡盲區入面。搭午夜東行電車，會直接帶你搵到郭詠琳嘅密會。」'
              }
            }
          }
        ]
      }
    ]
  },
  {
    id: 'ch03',
    num: 3,
    art: 'ch03.jpg',
    time: '23:19 • DES VOEUX ROAD',
    title: { en: 'The Night Tramway', 'zh-CN': '深夜电车轨', 'zh-HK': '深夜電車軌' },
    location: { en: 'Upper Deck — Tram #168', 'zh-CN': '168号电车上层', 'zh-HK': '168號電車上層' },
    hotspots: [
      {
        pos: [-2.1, 2.0, 1.2],
        clueId: 'clue_neon_mirror',
        title: { en: 'Wet Window Reflection', 'zh-CN': '雨窗倒影', 'zh-HK': '雨窗倒影' },
        text: {
          en: 'A black sedan paces the tram below—Evelyn Kwok’s Vespera security escort, tracking the same acoustic signal.',
          'zh-CN': '一辆黑色轿车在下方与电车并排行驶——是郭咏琳的安保护卫，也在追踪同一道声学信号。',
          'zh-HK': '下面有架黑車同電車並行緊——係郭詠琳嘅保安車隊，佢哋都追緊同一條聲學訊號。'
        }
      },
      {
        pos: [2.0, 2.2, 1.0],
        clueId: 'clue_brass_handrail',
        title: { en: 'Resonant Brass Rail', 'zh-CN': '共鸣黄铜扶手', 'zh-HK': '共鳴黃銅扶手' },
        text: {
          en: 'The tram’s vibration hums in sympathetic resonance whenever we pass a Vespera-glazed bank tower.',
          'zh-CN': '每当电车经过维斯佩拉玻璃银行大厦，扶手便会发出同步共振的微鸣。',
          'zh-HK': '每當電車經過維斯佩拉玻璃幕牆大廈，條黃銅扶手就會跟住震兼發出低鳴。'
        }
      },
      {
        pos: [0.0, 1.8, -1.8],
        clueId: 'clue_courier_case',
        title: { en: 'Courier’s Cipher Slip', 'zh-CN': '信使密码纸', 'zh-HK': '信差密碼紙' },
        text: {
          en: 'Left tucked beneath the front bench: "Jade Teahouse, Booth 4 — 23:45. Bring the containment key."',
          'zh-CN': '夹在前排木椅下的字条：“翡翠茶楼四号卡座——23:45。带上熔断密钥。”',
          'zh-HK': '攝喺前排木凳底嘅紙仔：「翡翠茶樓四號卡位——23:45。帶埋保險密鑰。」'
        }
      }
    ],
    mechanic: {
      type: 'timing',
      prompt: {
        en: 'Capture the Vespera Tower reflection burst as the tram glides past the intersection!',
        'zh-CN': '趁电车驶过路口的一瞬，精准捕获维斯佩拉大厦的反射脉冲！',
        'zh-HK': '趁電車駛過十字路口嗰一秒，準確鎖定維斯佩拉大廈嘅反射脈衝！'
      }
    },
    dialogue: [
      {
        speaker: 'julian',
        text: {
          en: 'Steel wheels sing on wet tracks. Cyan and magenta signs blur into liquid ribbons across the upper-deck glass. For one electric second, Clara’s silhouette flickers in the rain-streaked pane.',
          'zh-CN': '钢轮在湿滑的轨道上低吟。青色与品红霓虹在车窗上拉成流动的光带。电光火石之间，清岚的轮廓在雨窗中闪现了一瞬。',
          'zh-HK': '鋼轆喺濕路軌上面磨出低鳴。青色同桃紅霓虹喺車窗拉成光帶。電光火石之間，清嵐個剪影竟然喺雨窗入面閃過咗一秒。'
        }
      },
      {
        speaker: 'clara',
        text: {
          en: '[Window Echo] "Evelyn isn’t the monster you think, Julian—she’s terrified of what the Board built beneath the harbour. Meet her at the old teahouse. Listen to what she doesn’t say."',
          'zh-CN': '【窗影回响】“致远，郭咏琳并非你以为的怪物——她也在害怕董事会在海港下建成的东西。去旧茶楼见她，听清她没说出口的话。”',
          'zh-HK': '【窗影回響】「致遠，郭詠琳唔係你諗咁嘅怪物——佢自己都驚緊董事局喺海港底起咗嘅嘢。去舊茶樓見佢，聽清楚佢冇講出口嗰啲話。」'
        }
      }
    ]
  },
  {
    id: 'ch04',
    num: 4,
    art: 'ch04.jpg',
    time: '23:46 • WAN CHAI BACKSTREET',
    title: { en: 'Old Teahouse Backroom', 'zh-CN': '旧茶楼密室', 'zh-HK': '舊茶樓密室' },
    location: { en: 'Jade Lantern Teahouse', 'zh-CN': '翠灯茶楼', 'zh-HK': '翠燈茶樓' },
    hotspots: [
      {
        pos: [-1.1, 1.8, -0.8],
        clueId: 'clue_jade_lamp',
        title: { en: 'Jade Banker Lamp', 'zh-CN': '翠玉台灯', 'zh-HK': '翠玉檯燈' },
        text: {
          en: 'A micro-jammer is taped beneath the brass base—Evelyn swept this room to keep Vespera’s own glass from listening.',
          'zh-CN': '黄铜底座下贴着微型干扰器——郭咏琳特意屏蔽了这间屋子，不让维斯佩拉自家的玻璃窃听。',
          'zh-HK': '黃銅燈座底貼住個微型干擾器——郭詠琳特登屏蔽咗呢間房，唔畀維斯佩拉自家玻璃偷聽。'
        }
      },
      {
        pos: [0.3, 1.5, -0.8],
        clueId: 'clue_ledger_page',
        title: { en: 'Redacted Board Memo', 'zh-CN': '涂黑的董事会备忘录', 'zh-HK': '塗黑咗嘅董事局備忘錄' },
        text: {
          en: 'Shows Evelyn personally authorized 14M HKD for an "Acoustic Failsafe" at the Kowloon Observatory—without Board sign-off.',
          'zh-CN': '显示郭咏琳绕过董事会，私自批准了1400万港元用于九龙气象台的“声学熔断装置”。',
          'zh-HK': '顯示郭詠琳瞞住董事局，私自批咗1400萬港元畀九龍氣象台整「聲學保險裝置」。'
        }
      },
      {
        pos: [2.4, 2.1, -2.5],
        clueId: 'clue_lattice_glass',
        title: { en: 'Untreated Vintage Lattice', 'zh-CN': '老式非共鸣花窗', 'zh-HK': '舊式非共鳴花窗' },
        text: {
          en: '1968 float glass—completely blind to Vespera’s network. One of the last unrecorded rooms in the district.',
          'zh-CN': '1968年的老式浮法玻璃，完全处于维斯佩拉监控网络之外。这是这一带最后几间无法被记录的房间之一。',
          'zh-HK': '1968年嘅舊式玻璃，完全唔受維斯佩拉網絡監控。呢區最後幾間唔會留低紀錄嘅房之一。'
        }
      }
    ],
    mechanic: {
      type: 'deduction',
      options: [
        { id: 'a', text: { en: 'Evelyn’s micro-jammer blocks Vespera’s own glass', 'zh-CN': '郭咏琳用干扰器屏蔽了自家集团的玻璃', 'zh-HK': '郭詠琳用干擾器擋住自家集團嘅玻璃' }, correct: true },
        { id: 'b', text: { en: 'The teahouse serves oolong tea after midnight', 'zh-CN': '茶楼午夜后仍供应乌龙茶', 'zh-HK': '茶樓過咗十二點仲有烏龍茶飲' }, correct: false },
        { id: 'c', text: { en: 'She secretly funded Clara’s Observatory failsafe', 'zh-CN': '她私自出资支持了清岚的熔断装置', 'zh-HK': '佢暗地裡出錢支持清嵐整保險裝置' }, correct: true },
        { id: 'd', text: { en: 'The tram runs until 01:00 on storm nights', 'zh-CN': '风暴夜电车营运至凌晨一点', 'zh-HK': '打風夜晚電車開到凌晨一點' }, correct: false }
      ]
    },
    dialogue: [
      {
        speaker: 'evelyn',
        text: {
          en: 'Evelyn pours pale oolong with steady hands, her reflection sharp in the mahogany table. "You have your sister’s stubborn posture, Julian. Tell me—did Sora send you here to indict me, or to save Clara?"',
          'zh-CN': '郭咏琳稳稳斟上一杯淡乌龙，深色红木桌面映出她冷峻的轮廓：“你和你妹妹一样固执，致远。告诉我——高桥空让你来，是为了定我的罪，还是为了救清岚？”',
          'zh-HK': '郭詠琳好穩陣咁斟咗杯烏龍茶，深色酸枝檯面映出佢冷靜嘅眼神：「你同你阿妹一樣咁硬頸，致遠。講真——高橋空叫你嚟，係想砌我生豬肉，定係想救清嵐？」'
        },
        choices: [
          {
            label: { en: 'Accept her temporary alliance to reach Vespera Atrium', 'zh-CN': '接受她的临时结盟，潜入维斯佩拉中庭', 'zh-HK': '接受佢嘅臨時合作，入維斯佩拉中庭' },
            effects: { evelyn: 2, stability: 1 },
            reply: {
              speaker: 'evelyn',
              text: {
                en: 'She slides a brushed-titanium keycard across the table. "Smart. The Atrium security cameras are optical—but the suspended prisms record everything. Move when the chimes shift."',
                'zh-CN': '她将一张拉丝钛金属门禁卡推过桌面：“明智。中庭摄像头只拍画面，但悬空棱镜会录下一切。趁钟声换频时行动。”',
                'zh-HK': '佢推張鈦金屬門卡過嚟：「聰明。中庭鏡頭只係影相，但半空啲棱鏡會錄低所有嘢。趁換頻嗰陣行動。」'
              }
            }
          },
          {
            label: { en: 'Refuse her deal—take the keycard only as leverage', 'zh-CN': '拒绝交易，只将门禁卡作为筹码', 'zh-HK': '唔受佢嗰套，攞張卡純粹做籌碼' },
            effects: { evelyn: -1, truth: 2 },
            reply: {
              speaker: 'evelyn',
              text: {
                en: 'A flicker of weary respect crosses her eyes. "Then see the Atrium with your own eyes, Mr. Lam. Once you hear what the glass holds, we’ll talk about leverage again."',
                'zh-CN': '她眼底闪过一丝疲惫的敬意：“那就亲眼去看看中庭吧，林先生。等你听见玻璃里封存的声音，我们再谈筹码。”',
                'zh-HK': '佢眼底閃過一絲疲倦嘅欣賞：「咁你自己親眼去中庭睇下啦，林生。等你聽到玻璃入面啲聲，我哋再傾籌碼。」'
              }
            }
          }
        ]
      }
    ]
  },
  {
    id: 'ch05',
    num: 5,
    art: 'ch05.jpg',
    time: '00:22 • CENTRAL FINANCIAL CORE',
    title: { en: 'Vespera Glass Atrium', 'zh-CN': '维斯佩拉玻璃中庭', 'zh-HK': '維斯佩拉玻璃中庭' },
    location: { en: 'Vespera Tower — Level 1', 'zh-CN': '维斯佩拉大厦一层', 'zh-HK': '維斯佩拉大廈一樓' },
    hotspots: [
      {
        pos: [0.0, 3.8, -2.2],
        clueId: 'clue_atrium_monolith',
        title: { en: 'Central Crystal Monolith', 'zh-CN': '中央晶体巨碑', 'zh-HK': '中央晶體巨碑' },
        text: {
          en: 'Not art—an acoustic relay antenna beaming every conversation in Central down to an under-harbour vault.',
          'zh-CN': '这根本不是雕塑，而是声学中继天线，将中环的每一段密谈实时传往海底地库。',
          'zh-HK': '呢件根本唔係藝術品，而係聲學中繼天線，將中環每一段對話即時傳去海底地庫。'
        }
      },
      {
        pos: [-3.5, 2.8, -2.0],
        clueId: 'clue_pool_reflection',
        title: { en: 'Black Marble Reflecting Pool', 'zh-CN': '黑大理石倒影池', 'zh-HK': '黑雲石倒影池' },
        text: {
          en: 'Under Resonance Vision, the water shows Clara standing here three nights ago—arguing fiercely with Vespera’s Chairman.',
          'zh-CN': '在共鸣视界下，水面浮现出三夜前的清岚——她正与维斯佩拉董事长激烈争执。',
          'zh-HK': '喺共鳴視界下面，水面浮現出三晚前嘅清嵐——佢正同維斯佩拉董事長拗到面紅耳熱。'
        }
      },
      {
        pos: [3.5, 2.8, -2.0],
        clueId: 'clue_observatory_route',
        title: { en: 'Maintenance Lift Log', 'zh-CN': '维修电梯记录', 'zh-HK': '維修𨋢紀錄' },
        text: {
          en: 'Clara rerouted the Atrium relay uplink to the Kowloon Typhoon Observatory before triggering the emergency blackout.',
          'zh-CN': '清岚在触发紧急停电前，将中庭的上行链路改道至九龙台风气象台。',
          'zh-HK': '清嵐喺觸發緊急停電之前，將中庭條訊號線轉咗去九龍颱風氣象台。'
        }
      }
    ],
    mechanic: {
      type: 'resonance',
      prompt: {
        en: 'Activate RESONANCE VISION to peel back the Atrium’s corporate facade and witness Clara’s hidden echo.',
        'zh-CN': '开启「共鸣视界」，剥开中庭华丽的表象，重现清岚留下的隐藏残影。',
        'zh-HK': '開啟「共鳴視界」，睇穿中庭華麗外表下面，清嵐留低嘅隱藏殘影。'
      }
    },
    dialogue: [
      {
        speaker: 'clara',
        text: {
          en: '[Atrium Echo] "You told the city it was green thermal glazing! Every merger, every whispered hospital bedside goodbye, every private tear—you’re archiving a living city without consent!"',
          'zh-CN': '【中庭残影】“你们对市民宣称这是环保隔热玻璃！每一笔并购密谋、每一句病榻前的告别、每一滴私密的眼泪——你们在未经许可的情况下归档整座活生生的城市！”',
          'zh-HK': '【中庭殘影】「你哋同市民講係環保隔熱玻璃！每一單商業秘密、每一句醫院病床前嘅道別——你哋未經同意就將成座城市嘅記憶錄晒入庫！」'
        }
      },
      {
        speaker: 'julian',
        text: {
          en: 'The crystal monolith hums in my teeth. Clara didn’t run away—she redirected the city’s acoustic backbone up to the Typhoon Observatory dome, where the storm itself could mask her broadcast.',
          'zh-CN': '头顶的晶体巨碑震得我牙关发麻。清岚不是逃跑——她把整座城市的声学主干转接到了台风气象台圆顶，借着风暴掩护她的信号。',
          'zh-HK': '頭頂嚿巨型晶體震到我牙骹都痺。清嵐唔係走佬——佢將成座城市嘅聲學主線駁咗上颱風氣象台圓頂，借場大風遮住佢嘅訊號。'
        }
      }
    ]
  },
  {
    id: 'ch06',
    num: 6,
    art: 'ch06.jpg',
    time: '01:05 • KOWLOON HILLTOP',
    title: { en: 'Typhoon Observatory Dome', 'zh-CN': '台风气象台圆顶', 'zh-HK': '颱風氣象台圓頂' },
    location: { en: 'Meridian Ridge', 'zh-CN': '子午岭', 'zh-HK': '子午嶺' },
    hotspots: [
      {
        pos: [2.1, 2.9, -2.0],
        clueId: 'clue_brass_dish',
        title: { en: 'Acoustic Parabolic Dish', 'zh-CN': '声学抛物面天线', 'zh-HK': '聲學拋物面天線' },
        text: {
          en: 'Pointed straight down into the harbour seabed—not at the sky. Something vast beneath the water is answering back.',
          'zh-CN': '天线并未指向天空，而是笔直瞄准海底——水下某个庞大的构造正在回应它的频率。',
          'zh-HK': '支天線根本唔係對住個天，而係直指海底——水底有個好龐大嘅設施回應緊佢。'
        }
      },
      {
        pos: [-1.8, 1.5, 1.2],
        clueId: 'clue_barometer',
        title: { en: 'Barometric Radar Console', 'zh-CN': '气压雷达控制台', 'zh-HK': '氣壓雷達控制台' },
        text: {
          en: 'Typhoon eye passes overhead at 02:30. When atmospheric pressure hits 948 hPa, the undersea Resonance Chamber unseals.',
          'zh-CN': '台风眼将于02:30过境。当气压降至948百帕，海底共鸣圣殿的减压闸门将自动解锁。',
          'zh-HK': '颱風眼會喺 02:30 經過頭頂。氣壓一跌到 948 百帕，海底共鳴聖殿道減壓閘就會自動解鎖。'
        }
      },
      {
        pos: [0.0, 2.2, -3.5],
        clueId: 'clue_clara_coat',
        title: { en: 'Clara’s Field Notebook', 'zh-CN': '清岚的实验笔记', 'zh-HK': '清嵐嘅實驗筆記' },
        text: {
          en: 'The final twist in Clara’s margin notes: the Resonance Core doesn’t just store voices—it preserved our mother’s final evening in 2024.',
          'zh-CN': '清岚在页边写下的惊人真相：共鸣核心不只是存储声音——它还封存了2024年母亲离世前最后的夜晚。',
          'zh-HK': '清嵐喺筆記邊位寫低嘅震撼真相：共鳴核心唔單止儲存聲音——仲保留咗2024年阿媽臨走前最後一晚嘅記憶。'
        }
      }
    ],
    mechanic: {
      type: 'tuner',
      targetFreq: 396,
      targetPhase: 52,
      tolerance: 12,
      prompt: {
        en: 'Lock the Observatory dish to 396 Hz / 52% Phase against the gale to pinpoint the undersea chamber.',
        'zh-CN': '顶着狂风将气象台天线校准至 396 Hz / 52% 相位，精确定位海底圣殿坐标。',
        'zh-HK': '頂住狂風將氣象台天線校去 396 Hz / 52% 相位，精準鎖定海底聖殿嘅坐標。'
      }
    },
    dialogue: [
      {
        speaker: 'sora',
        text: {
          en: '[Radio Crackling] "Julian! Lightning just lit up the harbour grid—I’ve got your dish coordinates. There’s an abandoned Cross-Harbour Service Tunnel right below Pier 7. And heads up: Inspector Chau’s boat is heading there too."',
          'zh-CN': '【无线电滋滋作响】“致远！闪电照亮了海港网格，我收到你的天线坐标了。七号码头正下方有一条废弃的海底维修隧道。小心，周督察的警艇也朝那边去了。”',
          'zh-HK': '【無線電沙沙聲】「致遠！頭先道閃電照亮咗海港網格，我收到你個坐標啦。七號碼頭正下方有條廢棄海底維修隧道。小心啲，周督察隻水警輪都過去緊！」'
        },
        choices: [
          {
            label: { en: 'Share the tunnel coordinates with Inspector Chau', 'zh-CN': '将隧道坐标同步给周美玲督察', 'zh-HK': '將隧道坐標發埋畀周美玲督察' },
            effects: { chau: 2, truth: 1 },
            reply: {
              speaker: 'chau',
              text: {
                en: '[Encrypted Channel] "Received, Lam. Finally someone plays straight. Meet me past the third bulkhead—don’t touch the pressure valves until I’m on your six."',
                'zh-CN': '【加密频道】“收到，林致远。总算有人肯走正道了。在第三道防洪闸后汇合，在我赶到前别动泄压阀。”',
                'zh-HK': '【加密頻道】「收到，林致遠。終於有人肯光明正大合作。喺第三道防洪閘後面等，我未到之前唔好亂郁減壓閥。」'
              }
            }
          },
          {
            label: { en: 'Keep radio silence and descend alone via Sora’s relay', 'zh-CN': '保持无线电静默，独自潜入隧道', 'zh-HK': '保持無線電靜默，自己一個落隧道' },
            effects: { sora: 2, clara: 1 },
            reply: {
              speaker: 'sora',
              text: {
                en: '"Copy that, ghost mode. I’ll keep your sonar ping clean from the loft. Watch your footing down there."',
                'zh-CN': '“收到，幽灵模式启动。我在阁楼帮你稳住声呐信号。下面路滑，当心脚下。”',
                'zh-HK': '「收到，隱形模式。我喺閣樓幫你睇實聲納訊號。下面濕滑，行小心啲呀。」'
              }
            }
          }
        ]
      }
    ]
  },
  {
    id: 'ch07',
    num: 7,
    art: 'ch07.jpg',
    time: '01:28 • 42 METERS BELOW HARBOUR',
    title: { en: 'Cross-Harbour Service Tunnel', 'zh-CN': '海底维修隧道', 'zh-HK': '海底維修隧道' },
    location: { en: 'Subsea Bore #3', 'zh-CN': '海底三号钻孔隧道', 'zh-HK': '海底三號隧道' },
    hotspots: [
      {
        pos: [-3.2, 2.0, 0.5],
        clueId: 'clue_valve_seal',
        title: { en: 'Broken Vespera Valve Seal', 'zh-CN': '被撬开的维斯佩拉封条', 'zh-HK': '撬開咗嘅維斯佩拉封條' },
        text: {
          en: 'Fresh tool marks from less than an hour ago—Clara passed through here carrying portable acoustic charges.',
          'zh-CN': '不到一小时前留下的新鲜撬痕——清岚带着便携式声学脉冲弹从这里经过。',
          'zh-HK': '唔夠一個鐘前留低嘅新鮮撬痕——清嵐帶住手提聲學脈衝裝置由呢度行過。'
        }
      },
      {
        pos: [0.0, 0.8, -4.5],
        clueId: 'clue_cable_bundle',
        title: { en: 'Optical Fiber Trunk', 'zh-CN': '主干光纤束', 'zh-HK': '主幹光纖束' },
        text: {
          en: 'Twelve thick translucent conduits pulsing cyan beneath the water—carrying live memory streams from every district.',
          'zh-CN': '十二根粗大的半透明导管在水下闪烁青光，正源源不断输送全城各区的实时记忆流。',
          'zh-HK': '十二條粗大嘅半透明導管喺水底閃住青光，不斷傳送緊全城各區嘅即時記憶流。'
        }
      },
      {
        pos: [3.1, 2.2, -2.5],
        clueId: 'clue_clock_key',
        title: { en: 'Brass Clocktower Hatch', 'zh-CN': '黄铜钟楼检修门', 'zh-HK': '黃銅鐘樓檢修門' },
        text: {
          en: 'An old colonial drainage shaft leading up into the foundations of the Sunken Clocktower.',
          'zh-CN': '一条古老的殖民时期排水竖井，直通沉没钟楼的地基内部。',
          'zh-HK': '一條舊式排水豎井，直接通去沉沒鐘樓嘅地底內部。'
        }
      }
    ],
    mechanic: {
      type: 'sonar',
      pulsesRequired: 3,
      prompt: {
        en: 'Emit 3 SONAR PULSES to map the flooded subsea tunnel and locate Clara’s bypass hatch.',
        'zh-CN': '发射 3 次「声呐脉冲」，扫描积水的海底隧道，定位清岚留下的密道入口。',
        'zh-HK': '發射 3 次「聲納脈衝」，掃描水浸嘅海底隧道，搵出清嵐條秘道入口。'
      }
    },
    dialogue: [
      {
        speaker: 'julian',
        text: {
          en: 'Forty-two meters of harbour water press against the concrete ribs overhead. Every sonar ping blooms across the flooded walkway like a heartbeat—and far ahead, brass gears answer with a slow, unmistakable chime.',
          'zh-CN': '头顶四十二米深的海水沉重地压在混凝土拱肋上。每一次声呐脉冲都在积水通道上如心跳般扩散——而前方深处，黄铜齿轮竟回以一声缓慢而清晰的钟鸣。',
          'zh-HK': '頭頂四十二米深嘅海水壓住啲石屎拱頂。每次聲納脈衝都喺水浸路面好似心跳咁散開——前面深處，竟然傳嚟一聲好清晰嘅黃銅鐘鳴。'
        }
      }
    ]
  },
  {
    id: 'ch08',
    num: 8,
    art: 'ch08.jpg',
    time: '01:51 • OLD WATERFRONT',
    title: { en: 'The Sunken Clocktower', 'zh-CN': '沉没钟楼', 'zh-HK': '沉沒鐘樓' },
    location: { en: 'Submerged Bell Chamber', 'zh-CN': '水浸钟室', 'zh-HK': '水浸鐘室' },
    hotspots: [
      {
        pos: [-2.4, 3.2, -4.5],
        clueId: 'clue_clock_glass',
        title: { en: '1915 Frosted Clockface', 'zh-CN': '1915年磨砂钟面', 'zh-HK': '1915年磨砂鐘面' },
        text: {
          en: 'Lightning backlights the Roman numerals. Someone replaced the IX pane with modern Resonance Glass—it acts as a hidden lens.',
          'zh-CN': '闪电勾勒出罗马数字。有人用现代共鸣玻璃替换了九点钟的玻璃板，把它改造成了隐秘透镜。',
          'zh-HK': '閃電照亮啲羅馬數字。有人用現代共鳴玻璃換咗九點鐘嗰塊玻璃，將佢改成秘密透鏡。'
        }
      },
      {
        pos: [1.2, 2.4, -2.2],
        clueId: 'clue_pendulum_weight',
        title: { en: 'Brass Pendulum Core', 'zh-CN': '黄铜钟摆核心', 'zh-HK': '黃銅鐘擺核心' },
        text: {
          en: 'Each swing generates a steady 0.6 Hz mechanical clock—synchronizing the city’s glass archive without digital footprints.',
          'zh-CN': '每一次摆动都产生稳定的 0.6 Hz 机械时钟，让整座城市的玻璃档案在毫无数字痕迹的情况下同步。',
          'zh-HK': '每擺動一次就產生穩定嘅 0.6 Hz 機械節拍，令成個城市嘅玻璃檔案唔使經電腦都可以同步。'
        }
      },
      {
        pos: [2.8, 1.4, 1.5],
        clueId: 'clue_clara_drive',
        title: { en: 'Waterproof Forensic Cylinder', 'zh-CN': '防水法证存储筒', 'zh-HK': '防水法證儲存筒' },
        text: {
          en: 'Contains the raw audit trail of Project Mnemosyne—names, signatures, and the exact night our mother’s hospital window was harvested.',
          'zh-CN': '里面保存着记忆女神计划的原始审计记录——姓名、签名，以及母亲当年病房玻璃被采集的确切夜晚。',
          'zh-HK': '入面有記憶女神計劃嘅原始審計紀錄——人名、簽名，同埋當年阿媽間病房玻璃被採集嘅確實時間。'
        }
      }
    ],
    mechanic: {
      type: 'timing',
      prompt: {
        en: 'Synchronize your Prism Lens with the swinging brass pendulum at meridian zero!',
        'zh-CN': '在巨大的黄铜钟摆经过子午零点的一刻，同步你的棱镜！',
        'zh-HK': '趁支巨型黃銅鐘擺經過正中零點嗰一秒，同步你塊棱鏡！'
      }
    },
    dialogue: [
      {
        speaker: 'clara',
        text: {
          en: 'A lantern clicks on along the stone gallery above the dark water. Clara steps into the moonlight—exhausted, rain-soaked, unmistakably real. "I knew you’d follow the pendulum, Julian."',
          'zh-CN': '水面上的石廊亮起一盏提灯。清岚步入月光之中——疲惫、浑身湿透，却真实无比：“我就知道你会顺着钟摆找过来，致远。”',
          'zh-HK': '水面上嘅石廊著起一盞燈。清嵐行入月光下面——好攰、成身濕晒，但真係佢本人：「我一早知你會跟住個鐘擺搵到嚟，致遠。」'
        }
      },
      {
        speaker: 'clara',
        text: {
          en: '"When Mom died in 2024, Vespera’s prototype glass in her room recorded her last words. I joined them to erase it—then I heard her laugh again inside the Chamber. I couldn’t pull the plug."',
          'zh-CN': '“2024年妈妈走的时候，病房里维斯佩拉的试验玻璃录下了她最后的话。我加入他们本想彻底销毁它——可我在圣殿里又听见了她的笑声。我下不了手。”',
          'zh-HK': '「2024年阿媽走嗰晚，病房塊維斯佩拉試驗玻璃錄低咗佢最後啲說話。我入佢哋公司原本係想親手毀咗佢——但喺聖殿入面，我又聽番阿媽把笑聲。我真係落唔到手。」'
        },
        choices: [
          {
            label: { en: 'Tell her you understand—let’s face the truth together', 'zh-CN': '告诉她你理解她的挣扎，一起面对真相', 'zh-HK': '話佢知你明白佢嘅掙扎，一齊面對真相' },
            effects: { clara: 2, truth: 1 },
            reply: {
              speaker: 'clara',
              text: {
                en: 'Her eyes glisten beneath the pale clockface. "Thank you. Take the audit cylinder to Inspector Chau’s vault first—we need an ironclad record before we climb to the Foundry."',
                'zh-CN': '苍白的钟面下，她眼眶微红：“谢谢你。先把审计筒带去周督察的证物库——在去铸造厂之前，我们需要一份无可动摇的铁证。”',
                'zh-HK': '慘白嘅鐘面下面，佢眼眶紅咗：「多謝你。拎個審計筒去周督察個證物庫先——上鑄造廠之前，我哋需要一份推翻唔到嘅鐵證。」'
              }
            }
          },
          {
            label: { en: 'Warn her that holding onto ghosts puts the whole city at risk', 'zh-CN': '提醒她执念会让整座城市陷入险境', 'zh-HK': '提醒佢唔可以為咗執念令成座城市陷入危險' },
            effects: { clara: -1, stability: 2 },
            reply: {
              speaker: 'clara',
              text: {
                en: 'She draws a sharp breath and nods. "You’re right. No one should own memory—not Vespera, and not me. Let’s take the evidence to Chau’s vault and end this cleanly."',
                'zh-CN': '她深吸一口气，缓缓点头：“你说得对。没人有资格占有记忆——维斯佩拉不行，我也不行。带证据去周督察的证物库，把这件事彻底了结。”',
                'zh-HK': '佢深呼吸一口氣，點點頭：「你講得啱。冇人有資格佔有記憶——維斯佩拉唔得，我都唔得。拎證據去周督察個證物庫，徹底了結佢。」'
              }
            }
          }
        ]
      }
    ]
  },
  {
    id: 'ch09',
    num: 9,
    art: 'ch09.jpg',
    time: '02:06 • MARINE POLICE HQ',
    title: { en: 'Marine Police Evidence Vault', 'zh-CN': '水警证物库', 'zh-HK': '水警證物庫' },
    location: { en: 'Sub-Level B2 Forensics', 'zh-CN': '地下二层法证库', 'zh-HK': '地庫二層法證庫' },
    hotspots: [
      {
        pos: [0.0, 1.5, -1.2],
        clueId: 'clue_holo_grid',
        title: { en: 'Holographic Harbour Map', 'zh-CN': '全息海港地图', 'zh-HK': '全息海港地圖' },
        text: {
          en: 'All 42 Resonance Glass towers converge on two nodes: the Glass Kiln Foundry and the Meridian Spire Skybridge.',
          'zh-CN': '全城42座共鸣玻璃大厦的链路汇聚于两个节点：玻璃窑铸造厂与子午线天桥。',
          'zh-HK': '全城42座共鳴玻璃大廈嘅訊號全部匯聚喺兩個點：玻璃窯鑄造廠同子午線天橋。'
        }
      },
      {
        pos: [-4.4, 2.2, -1.5],
        clueId: 'clue_locker_07',
        title: { en: 'Seized Prism Locker #07', 'zh-CN': '七号查扣棱镜柜', 'zh-HK': '七號扣押棱鏡櫃' },
        text: {
          en: 'Three shattered prisms recovered from harbour divers—Vespera tried to sink the prototype batches before audit.',
          'zh-CN': '水警潜水员打捞出的三枚碎裂棱镜——维斯佩拉曾试图在审计前沉海销毁试产批次。',
          'zh-HK': '水警潛水員撈上嚟嘅三塊碎裂棱鏡——維斯佩拉曾經想喺審計之前將試產貨沉落海毀屍滅跡。'
        }
      },
      {
        pos: [4.4, 2.2, -1.5],
        clueId: 'clue_warrant_draft',
        title: { en: 'Pending Arrest Warrant', 'zh-CN': '待签发逮捕令', 'zh-HK': '待簽發拘捕令' },
        text: {
          en: 'Chau has prepared warrants for Vespera’s Board—requiring one final physical calibration match from the Foundry kiln.',
          'zh-CN': '周督察已起草对维斯佩拉董事会的逮捕令，只差铸造厂玻璃窑的最后一份物理校准比对。',
          'zh-HK': '周督察已經寫好拘捕維斯佩拉董事局嘅手令，淨係差鑄造廠玻璃窯最後一份物理校準比對。'
        }
      }
    ],
    mechanic: {
      type: 'deduction',
      options: [
        { id: 'a', text: { en: 'Audit Cylinder proves unauthorized hospital harvesting', 'zh-CN': '审计筒证实未经授权的病房采集行为', 'zh-HK': '審計筒證實未經授權嘅病房採集行為' }, correct: true },
        { id: 'b', text: { en: 'Seized seabed prisms match Vespera Foundry batch codes', 'zh-CN': '海底打捞棱镜与铸造厂批次号吻合', 'zh-HK': '海底撈出嚟嘅棱鏡同鑄造廠批次號吻合' }, correct: true },
        { id: 'c', text: { en: 'Typhoon Signal 8 suspended ferry service at 22:00', 'zh-CN': '八号风球导致渡轮在22:00停航', 'zh-HK': '八號風球搞到渡輪 22:00 停航' }, correct: false },
        { id: 'd', text: { en: 'Sora collects vintage 1970s microphones', 'zh-CN': '高桥空收藏七十年代老式麦克风', 'zh-HK': '高橋空儲埋唔少七十年代舊咪' }, correct: false }
      ]
    },
    dialogue: [
      {
        speaker: 'chau',
        text: {
          en: 'Inspector Chau taps the glowing harbour map, her voice crisp in the sterile vault. "This audit cylinder is dynamite, Julian. Give me the Foundry kiln calibration sample, and I’ll put Vespera’s Board in cuffs before sunrise."',
          'zh-CN': '周美玲轻敲全息海港图，在寂静的证物库里字字铿锵：“这枚审计筒就是重磅炸弹，林致远。只要拿到铸造厂的窑炉校准样本，天亮前我就把维斯佩拉董事会铐起来。”',
          'zh-HK': '周美玲輕輕敲下張全息海港地圖，喺靜局嘅證物庫入面字字鏗鏘：「呢個審計筒係重磅炸彈，林致遠。只要攞埋鑄造廠個窯爐校準樣本，天光前我就鎖晒維斯佩拉成班董事。」'
        },
        choices: [
          {
            label: { en: 'Commit to delivering the legal chain of custody to Chau', 'zh-CN': '承诺将完整法律证据链交给周督察', 'zh-HK': '應承將完整法律證據鏈交畀周督察' },
            effects: { chau: 2, truth: 1 },
            reply: {
              speaker: 'chau',
              text: {
                en: 'Chau nods once—rare warmth breaking through her armor. "Good. My tactical boat will hold off Pier 7. Go get that kiln sample."',
                'zh-CN': '周美玲干脆地点头，冷峻的神情难得松动：“好。我的警艇会在七号码头待命。去拿样本吧。”',
                'zh-HK': '周美玲爽快點頭，難得露出一絲暖意：「好。我隻警艇會喺七號碼頭候命。去攞樣本啦。」'
              }
            }
          },
          {
            label: { en: 'Keep your options open—Evelyn and Sora may have another path', 'zh-CN': '保留余地——郭咏琳与高桥空或许另有出路', 'zh-HK': '留返啲餘地——郭詠琳同高橋空可能仲有第二條路' },
            effects: { evelyn: 1, sora: 1 },
            reply: {
              speaker: 'chau',
              text: {
                en: '"Just don’t let corporate poetry talk you out of justice, Lam. The law is slow, but it doesn’t erase people."',
                'zh-CN': '“别让财团的漂亮话动摇了你的底线，林致远。法律虽然慢，但至少不会抹杀活生生的人。”',
                'zh-HK': '「唔好畀大財團啲靚口號氹掂呀，林致遠。法律係慢，但起碼唔會抹殺活生生嘅人。」'
              }
            }
          }
        ]
      }
    ]
  },
  {
    id: 'ch10',
    num: 10,
    art: 'ch10.jpg',
    time: '02:19 • TSING YI INDUSTRIAL SHORE',
    title: { en: 'The Glass Kiln Foundry', 'zh-CN': '玻璃窑铸造厂', 'zh-HK': '玻璃窯鑄造廠' },
    location: { en: 'Vespera Furnace Hall 4', 'zh-CN': '维斯佩拉四号熔炉厅', 'zh-HK': '維斯佩拉四號熔爐廳' },
    hotspots: [
      {
        pos: [1.6, 3.3, -1.8],
        clueId: 'clue_molten_monolith',
        title: { en: 'Suspended Molten Monolith', 'zh-CN': '悬空熔融玻璃巨块', 'zh-HK': '半空熔融玻璃巨塊' },
        text: {
          en: 'A 12-ton Resonance Core replacement—Vespera is preparing to wipe the current chamber and install a locked military-grade core.',
          'zh-CN': '一块重达12吨的新共鸣核心——维斯佩拉正准备清空现有圣殿，换装完全封闭的军用级核心。',
          'zh-HK': '一嚿十二噸重嘅新共鳴核心——維斯佩拉準備清空依家個聖殿，換裝完全封閉嘅軍用級核心。'
        }
      },
      {
        pos: [-3.2, 2.0, -1.5],
        clueId: 'clue_kiln_formula',
        title: { en: 'Annealing Frequency Chart', 'zh-CN': '退火频率表', 'zh-HK': '退火頻率表' },
        text: {
          en: 'Confirms the Resonance Core can be safely shattered at 741 Hz, broadcast at 528 Hz, or stabilized at 432 Hz.',
          'zh-CN': '证实共鸣核心可在 741 Hz 安全粉碎、在 528 Hz 全城广播，或在 432 Hz 稳态封存。',
          'zh-HK': '證實共鳴核心可以喺 741 Hz 安全粉碎、喺 528 Hz 全城廣播，或者喺 432 Hz 穩態封存。'
        }
      },
      {
        pos: [3.2, 1.5, 1.2],
        clueId: 'clue_evelyn_override',
        title: { en: 'Evelyn’s Skybridge Override', 'zh-CN': '郭咏琳的天桥通行码', 'zh-HK': '郭詠琳嘅天橋通行碼' },
        text: {
          en: 'Evelyn left a live biometric bypass on the foundry console: "The Chairman locked Clara inside the Meridian Spire. Meet me on the Skybridge."',
          'zh-CN': '郭咏琳在控制台留下了生物通行码：“董事长把清岚锁在了子午线尖塔内。来天桥见我。”',
          'zh-HK': '郭詠琳喺控制台留低咗生物通行碼：「董事長鎖咗清嵐喺子午線尖塔入面。上天橋見我。」'
        }
      }
    ],
    mechanic: {
      type: 'resonance',
      prompt: {
        en: 'Activate RESONANCE VISION beside the molten monolith to replay the Chairman’s secret order.',
        'zh-CN': '在熔融巨块旁开启「共鸣视界」，重现董事长秘密下达的指令。',
        'zh-HK': '喺熔融巨塊隔離開啟「共鳴視界」，重現董事長秘密落達嘅指令。'
      }
    },
    dialogue: [
      {
        speaker: 'evelyn',
        text: {
          en: '[Kiln Thermal Echo] "You can’t wipe the Chamber while Clara is still tuned to the floor sensors—she’ll suffer catastrophic acoustic feedback!" A cold male voice replies: "Then seal the Spire before the typhoon eye hits."',
          'zh-CN': '【熔炉热光学残影】“清岚还在圣殿传感器上，现在清空会引发致命声学反噬！”一个冰冷的男声回应：“那就在台风眼过境前封死尖塔。”',
          'zh-HK': '【熔爐熱光學殘影】「清嵐仲喺聖殿感應器度，而家清空會引發致命聲學反噬！」一把冷冰冰嘅男聲答：「咁就喺颱風眼過境前封死座尖塔。」'
        }
      },
      {
        speaker: 'julian',
        text: {
          en: 'Sparks drift like orange snow. Evelyn stood up to her own Chairman for Clara—and now the clock is down to minutes before the Meridian Spire seals.',
          'zh-CN': '火星如橘色飞雪般飘落。郭咏琳为了清岚公然顶撞了董事长——而距离子午线尖塔彻底封锁，只剩最后几分钟。',
          'zh-HK': '火花好似橙色雪花咁飄落。郭詠琳為咗清嵐公然頂撞董事長——距離子午線尖塔完全封鎖，淨係得返最後幾分鐘。'
        }
      }
    ]
  },
  {
    id: 'ch11',
    num: 11,
    art: 'ch11.jpg',
    time: '02:27 • 300 METERS ABOVE HARBOUR',
    title: { en: 'Meridian Spire Skybridge', 'zh-CN': '子午线天桥', 'zh-HK': '子午線天橋' },
    location: { en: 'Twin Towers — Level 74', 'zh-CN': '双子塔74层', 'zh-HK': '雙子塔74樓' },
    hotspots: [
      {
        pos: [0.0, 0.9, -2.5],
        clueId: 'clue_glass_floor',
        title: { en: 'Flexing Glass Deck', 'zh-CN': '震颤的玻璃桥面', 'zh-HK': '震動緊嘅玻璃橋面' },
        text: {
          en: 'Three hundred meters below, the entire harbour shimmers like a circuit board under the typhoon’s violet eye.',
          'zh-CN': '三百米之下，整座海港在紫色台风眼映照下宛如一块发光的电路板。',
          'zh-HK': '三百米下面，成個海港喺紫色颱風眼照耀下好似一塊發光嘅電路板。'
        }
      },
      {
        pos: [-2.2, 2.2, -5.5],
        clueId: 'clue_truss_beacon',
        title: { en: 'Sora’s Pirate Relay Dish', 'zh-CN': '高桥空的地下中继器', 'zh-HK': '高橋空嘅地下中繼器' },
        text: {
          en: 'Sora climbed out in a Signal 10 gale to clamp her copper relay onto the steel truss—giving you a live broadcast uplink.',
          'zh-CN': '高桥空竟冒着十号风球爬上钢桁架，架设了铜制中继器——为你接通了全城广播上行链路。',
          'zh-HK': '高橋空竟然冒住十號風球爬上鋼架，裝咗個銅製中繼器——幫你駁通全城廣播上行線路。'
        }
      },
      {
        pos: [2.2, 2.2, -5.5],
        clueId: 'clue_spire_hatch',
        title: { en: 'Chamber Express Elevator', 'zh-CN': '圣殿直达电梯', 'zh-HK': '聖殿直達𨋢' },
        text: {
          en: 'Drops 340 meters straight from the skybridge to the subterranean Resonance Chamber beneath the harbour.',
          'zh-CN': '从天桥垂直下坠340米，直抵海港之下的共鸣圣殿。',
          'zh-HK': '由天橋垂直落340米，直達海港地底嘅共鳴聖殿。'
        }
      }
    ],
    mechanic: {
      type: 'timing',
      prompt: {
        en: 'Cross the storm-lashed glass skybridge during the wind-shear lull!',
        'zh-CN': '抓住狂风切变的间隙，冲过暴雨肆虐的玻璃天桥！',
        'zh-HK': '捉住強風空檔，衝過暴雨橫掃嘅玻璃天橋！'
      }
    },
    dialogue: [
      {
        speaker: 'evelyn',
        text: {
          en: 'Rain whips sideways across the glass truss. Evelyn stands beside the elevator doors, hair loose in the gale, holding them open. "Sora’s uplink is live and Chau’s boats are five minutes out. Whatever you decide down there, Julian—make sure Clara walks out alive."',
          'zh-CN': '暴雨横扫玻璃钢架。郭咏琳长发在狂风中散开，死死抵住电梯门：“高桥空的广播链路已接通，周督察的警艇五分钟后抵达。无论你在下面做什么决定，致远——一定要带清岚活着出来。”',
          'zh-HK': '大雨橫掃過玻璃鋼架。郭詠琳頭髮畀風吹散晒，頂住道𨋢門大聲講：「高橋空條廣播線通咗，周督察隻警艇五分鐘後到。無論你落去點決定，致遠——一定要帶清嵐活生生出嚟！」'
        }
      }
    ]
  },
  {
    id: 'ch12',
    num: 12,
    art: 'ch12.jpg',
    time: '02:31 • EYE OF THE TYPHOON',
    title: { en: 'The Resonance Chamber', 'zh-CN': '共鸣圣殿', 'zh-HK': '共鳴聖殿' },
    location: { en: 'Sub-Harbour Core Vault', 'zh-CN': '海底核心圣殿', 'zh-HK': '海底核心聖殿' },
    hotspots: [
      {
        pos: [0.0, 3.2, -1.5],
        clueId: 'clue_harmonic_core',
        title: { en: 'The Living Harmonic Core', 'zh-CN': '活态谐波核心', 'zh-HK': '活態諧波核心' },
        text: {
          en: 'Thousands of voices—laughter on ferries, quiet promises in rain, corporate betrayals, and your mother’s final lullaby—hum inside the crystal.',
          'zh-CN': '成千上万段声音——渡轮上的笑声、雨中的低语、财团的背叛，还有母亲最后的摇篮曲——都在晶体中轻轻共鸣。',
          'zh-HK': '千千萬萬段聲音——渡輪上面嘅笑聲、雨中嘅承諾、財團嘅背叛，仲有阿媽最後哼嘅歌——全部喺晶體入面輕輕共鳴。'
        }
      },
      {
        pos: [-3.4, 2.0, -0.5],
        clueId: 'clue_mirror_wall',
        title: { en: 'Spherical Mirror Array', 'zh-CN': '球形镜面阵列', 'zh-HK': '球形鏡面陣列' },
        text: {
          en: 'Every angled prism reflects a different district of the harbour. One command here rewrites the city’s future.',
          'zh-CN': '每一面棱镜都折射着海港的不同街区。此处下达的一道指令，将改写整座城市的未来。',
          'zh-HK': '每一塊棱鏡都折射緊海港唔同嘅區域。喺呢度落嘅一個決定，會改寫成座城市嘅未來。'
        }
      },
      {
        pos: [3.4, 2.0, -0.5],
        clueId: 'clue_chamber_console',
        title: { en: 'Final Synthesis Console', 'zh-CN': '终极合成控制台', 'zh-HK': '最終合成控制台' },
        text: {
          en: 'Six harmonic protocols stand armed: Broadcast, Reform, Shatter, Underground Relay, Police Seizure, or Phase Immersion.',
          'zh-CN': '六套谐波协议已待命：全城公开、受控改革、彻底粉碎、地下频段、警方查封，或相位潜入。',
          'zh-HK': '六套諧波協議已經就緒：全城公開、受控改革、徹底粉碎、地下頻段、警方查封，或者相位潛入。'
        }
      }
    ],
    mechanic: {
      type: 'synthesis',
      prompt: {
        en: 'The Resonance Core awaits your final command. Choose one of six irreversible protocols.',
        'zh-CN': '共鸣核心等待你的最终指令。从六项不可逆的终极协议中做出抉择。',
        'zh-HK': '共鳴核心等緊你嘅最終指令。喺六項不可逆轉嘅協議入面做決定。'
      }
    },
    dialogue: [
      {
        speaker: 'clara',
        text: {
          en: 'Silence falls inside the eye of the typhoon. Thousands of crystalline facets catch the cyan glow of the levitating Core. Clara places her hand beside yours on the console. "The city is listening, Julian. What should the glass remember?"',
          'zh-CN': '台风眼过境，世界骤然寂静。数千面水晶棱镜映照着悬浮核心的青色光辉。清岚将手轻放在控制台上你的手旁：“整座城市都在倾听，致远。你希望玻璃记住什么？”',
          'zh-HK': '颱風眼經過，成個世界突然靜晒。幾千塊水晶鏡面映住半空核心嘅青光。清嵐將隻手輕輕放喺控制台你隻手隔離：「成座城市都聽緊，致遠。你想呢度啲玻璃記住啲乜嘢？」'
        }
      }
    ]
  }
];

const ENDINGS = [
  {
    id: 'open_sky',
    num: 1,
    code: '528 Hz • GLOBAL BROADCAST',
    title: { en: 'The Open Sky', 'zh-CN': '晴空解密', 'zh-HK': '晴空解密' },
    choiceLabel: {
      en: '1. Broadcast the uncut archive across the harbour (Truth)',
      'zh-CN': '1. 向全港公开未删减的原始档案（真相）',
      'zh-HK': '1. 向全港公開未刪減嘅原始檔案（真相）'
    },
    epilogue: {
      en: 'At 02:34, every skyscraper curtain wall around the harbour flickers gold and speaks. Vespera’s secret surveillance collapses overnight. By dawn, the storm clears into blinding blue sky; Clara walks out into the open air beside you, free of hiding, as the city begins the painful, honest work of rebuilding trust.',
      'zh-CN': '02:34，海港两岸所有摩天楼的玻璃幕墙同时泛起金光，向全城播放真相。维斯佩拉的秘密监控体系一夜崩塌。黎明时分暴雨初歇、晴空万里，清岚与你并肩走出阴影，整座城市在阵痛中重新学会坦诚。',
      'zh-HK': '02:34，維港兩岸所有玻璃幕牆同時閃起金光，向全城播出真相。維斯佩拉嘅秘密監控一夜瓦解。天光嗰陣雨過天青，清嵐同你一齊行出陽光下面，成座城市喺陣痛之中重新學識坦誠。'
    }
  },
  {
    id: 'velvet_accord',
    num: 2,
    code: '432 Hz • REGULATED TRUST',
    title: { en: 'The Velvet Accord', 'zh-CN': '天鹅绒协议', 'zh-HK': '天鵝絨協議' },
    choiceLabel: {
      en: '2. Broker Evelyn’s reform & lock the Core under civic oversight',
      'zh-CN': '2. 采纳郭咏琳的改革方案，将核心置于公共监管之下',
      'zh-HK': '2. 採納郭詠琳嘅改革方案，將核心交畀獨立監管'
    },
    epilogue: {
      en: 'You lock the Core at 432 Hz and sign Evelyn’s emergency charter. Vespera’s Chairman is ousted by morning without triggering a financial panic. Resonance Glass is stripped of covert recording and repurposed for earthquake and typhoon acoustics—a quiet compromise kept honest only because Clara and Evelyn watch each other closely.',
      'zh-CN': '你将核心锁定在 432 Hz，签下郭咏琳的紧急宪章。次日清晨，董事长在未引发金融动荡的情况下被罢免。共鸣玻璃彻底剥离窃听功能，转作台风与地震预警——这是一场克制的妥协，而清岚与郭咏琳彼此制衡，守住底线。',
      'zh-HK': '你將核心鎖定喺 432 Hz，簽咗郭詠琳份緊急憲章。第二朝，董事長喺冇引起金融震盪之下被踢走。共鳴玻璃徹底刪走監控功能，改做颱風同地震預警——係一個克制嘅妥協，靠清嵐同郭詠琳互相制衡守住底線。'
    }
  },
  {
    id: 'quiet_harbour',
    num: 3,
    code: '741 Hz • HARMONIC SHATTER',
    title: { en: 'The Quiet Harbour', 'zh-CN': '静谧海港', 'zh-HK': '靜謐海港' },
    choiceLabel: {
      en: '3. Shatter the Resonance Core forever (End surveillance & echoes)',
      'zh-CN': '3. 永久粉碎共鸣核心（终结监控，也放下逝去的回响）',
      'zh-HK': '3. 永久粉碎共鳴核心（終結監控，亦放低過去嘅回響）'
    },
    epilogue: {
      en: 'A single crystalline note rings across the chamber—and the levitating Core fractures into harmless luminous dust. Every stored memory dissolves into the typhoon rain, including your mother’s last lullaby. Clara weeps softly, then squeezes your hand. For the first time in years, the harbour’s glass is just glass.',
      'zh-CN': '一声清越的晶鸣荡过圣殿，悬浮核心化作无数无害的流光微尘。所有封存的记忆——包括母亲最后的摇篮曲——都融进了暴雨之中。清岚轻声落泪，随后紧握你的手。多年来头一次，海港的玻璃终于只是玻璃。',
      'zh-HK': '一聲清脆嘅晶鳴響徹聖殿，半空個核心碎成無數無害嘅光塵。所有封存嘅記憶——包括阿媽最後哼嘅歌——全部化入大雨入面。清嵐輕輕喊咗出聲，然後握緊你隻手。咁多年嚟第一次，海港嘅玻璃終於只係玻璃。'
    }
  },
  {
    id: 'ghost_frequency',
    num: 4,
    code: '639 Hz • PIRATE RELAY',
    title: { en: 'The Ghost Frequency', 'zh-CN': '幽灵频率', 'zh-HK': '幽靈頻率' },
    choiceLabel: {
      en: '4. Route the harmless human echoes into Sora’s pirate radio',
      'zh-CN': '4. 将纯净的人间记忆导入高桥空的地下电台',
      'zh-HK': '4. 將純淨嘅人間記憶駁去高橋空嘅地下電台'
    },
    epilogue: {
      en: 'You purge Vespera’s corporate blackmail files and stream the city’s tender, anonymous echoes into Sora’s nocturnal FM loop. Late-night ferry commuters and insomniacs now tune to 108.7 MHz during rainstorms to hear strangers’ forgotten lullabies, laughter, and forgiveness drifting across the water.',
      'zh-CN': '你抹除了维斯佩拉所有的商业黑料，将城市里温柔而匿名的记忆片段导入高桥空的深夜电台。此后每逢雨夜，晚归的渡轮乘客调至 108.7 MHz，便能听见陌生人遗落的摇篮曲、笑声与宽恕在海面轻柔回荡。',
      'zh-HK': '你刪晒維斯佩拉所有商業黑材料，將城市入面溫柔又匿名嘅記憶片段駁去高橋空個深夜電台。之後每逢落雨夜晚，搭尾班船嘅人調去 108.7 MHz，就會聽到陌生人遺落嘅歌聲、笑聲同原諒喺海面輕輕飄過。'
    }
  },
  {
    id: 'iron_ledger',
    num: 5,
    code: '396 Hz • CHAIN OF CUSTODY',
    title: { en: 'The Iron Ledger', 'zh-CN': '铁证如山', 'zh-HK': '鐵證如山' },
    choiceLabel: {
      en: '5. Seal the Chamber for Inspector Chau’s forensic seizure',
      'zh-CN': '5. 封存圣殿，交由周美玲督察依法查封起诉',
      'zh-HK': '5. 封存聖殿，交畀周美玲督察依法查封起訴'
    },
    epilogue: {
      en: 'You freeze the Core in read-only forensic lock just as Marine Police launches breach Pier 7. Inspector Chau’s ironclad indictment dismantles Vespera’s Board in open court. Months later, she meets you and Clara for morning dim sum—no longer chasing ghosts, just sharing tea beneath an ordinary sky.',
      'zh-CN': '你在水警快艇抵达七号码头的一刻将核心锁定为只读法证模式。周美玲督察以铁证如山的起诉书在公开法庭瓦解了维斯佩拉董事会。数月后，她在清晨约你和清岚喝早茶——不再追逐幽灵，只在寻常晴空下共饮一壶好茶。',
      'zh-HK': '你喺水警快艇衝入七號碼頭嗰一秒，將核心鎖死做唯讀法證模式。周美玲督察憑鐵證如山嘅證據喺法庭徹底瓦解維斯佩拉董事局。幾個月後，佢約你同清嵐飲早茶——唔使再追幽靈，只係喺平凡天色下嘆一壺靚茶。'
    }
  },
  {
    id: 'glass_mirror',
    num: 6,
    code: '963 Hz • PHASE IMMERSION',
    title: { en: 'The Glass Mirror', 'zh-CN': '玻璃之镜', 'zh-HK': '玻璃之鏡' },
    choiceLabel: {
      en: '6. Over-tune the Chamber to step inside the 2024 memory itself',
      'zh-CN': '6. 超频调谐圣殿，亲自步入2024年的记忆深处',
      'zh-HK': '6. 超頻調諧聖殿，親身行入2024年嘅記憶深處'
    },
    epilogue: {
      en: 'You push the crystal past 963 Hz. The spherical walls dissolve into warm rain and hospital light—and suddenly it is autumn 2024 again, with time enough to say everything left unsaid. Outside, the typhoon passes and the Chamber stands empty, save for two reflections still smiling in the dark mirror pool.',
      'zh-CN': '你将晶体推过 963 Hz。球形镜墙化作温热的雨幕与医院柔光——转瞬之间又回到2024年秋夜，有足够的时间说出所有未竟之言。外界台风过境，圣殿空无一人，唯有漆黑的倒影池中，两个身影仍在静静微笑。',
      'zh-HK': '你將晶體推過 963 Hz。球形鏡牆化開做溫暖嘅雨景同醫院燈光——一轉眼返咗去2024年秋夜，終於有時間講晒所有未講出口嘅話。外面風球過境，聖殿空無一人，得返漆黑嘅倒影池入面，兩個倒影仲靜靜笑緊。'
    }
  }
];


// GLASS HARBOUR — Procedural Web Audio Engine
// Zero external audio files required; 100% self-contained & iOS Safari safe.

const CHAPTER_THEMES = [
  { root: 146.83, scale: [0, 3, 5, 7, 10, 12], noise: 'rain', foghorn: true, pulse: 0.42 },   // Ch1 Pier 7
  { root: 164.81, scale: [0, 2, 3, 7, 9, 12],  noise: 'warm', foghorn: false, pulse: 0.55 },  // Ch2 Loft
  { root: 130.81, scale: [0, 3, 7, 10, 14, 15],noise: 'rail', foghorn: false, pulse: 0.78 },  // Ch3 Tram
  { root: 174.61, scale: [0, 2, 5, 7, 9, 12],  noise: 'rain', foghorn: false, pulse: 0.36 },  // Ch4 Teahouse
  { root: 196.00, scale: [0, 2, 6, 7, 11, 14], noise: 'glass',foghorn: false, pulse: 0.52 },  // Ch5 Atrium
  { root: 123.47, scale: [0, 1, 5, 7, 8, 12],  noise: 'gale', foghorn: false, pulse: 0.90 },  // Ch6 Observatory
  { root: 110.00, scale: [0, 3, 6, 7, 10, 12], noise: 'sub',  foghorn: false, pulse: 0.48 },  // Ch7 Tunnel
  { root: 138.59, scale: [0, 2, 3, 7, 8, 12],  noise: 'tick', foghorn: false, pulse: 0.62 },  // Ch8 Clocktower
  { root: 155.56, scale: [0, 3, 5, 8, 10, 12], noise: 'hum',  foghorn: false, pulse: 0.44 },  // Ch9 Vault
  { root: 116.54, scale: [0, 1, 4, 7, 8, 12],  noise: 'kiln', foghorn: false, pulse: 0.72 },  // Ch10 Foundry
  { root: 130.81, scale: [0, 2, 3, 6, 7, 11],  noise: 'gale', foghorn: true,  pulse: 0.96 },  // Ch11 Skybridge
  { root: 146.83, scale: [0, 2, 4, 7, 9, 12],  noise: 'choir',foghorn: false, pulse: 0.50 }   // Ch12 Resonance Chamber
];

const VOICE_PROFILES = {
  clara:  { base: 330, type: 'sine',     ratio: 1.18, dur: 0.11 },
  evelyn: { base: 246, type: 'triangle', ratio: 0.94, dur: 0.13 },
  sora:   { base: 392, type: 'triangle', ratio: 1.25, dur: 0.09 },
  chau:   { base: 218, type: 'sine',     ratio: 0.89, dur: 0.12 },
  julian: { base: 185, type: 'sine',     ratio: 1.05, dur: 0.10 },
  echo:   { base: 440, type: 'sine',     ratio: 1.50, dur: 0.18 }
};

class AudioDirector {
  constructor() {
    this.ctx = null;
    this.masterGain = null;
    this.musicGain = null;
    this.sfxGain = null;
    this.compressor = null;
    this.unlocked = false;
    this.muted = false;
    this.masterVol = 0.78;
    this.musicVol = 0.65;
    this.sfxVol = 0.85;
    this.currentChapter = 0;
    this.resonanceMode = false;

    this._droneNodes = [];
    this._noiseNode = null;
    this._noiseFilter = null;
    this._motifTimer = null;
    this._step = 0;
  }

  unlock() {
    if (!this.ctx) {
      const AC = window.AudioContext || window.webkitAudioContext;
      if (!AC) return false;
      this.ctx = new AC();
      this.compressor = this.ctx.createDynamicsCompressor();
      this.compressor.threshold.value = -14;
      this.compressor.knee.value = 18;
      this.compressor.ratio.value = 6;
      this.compressor.attack.value = 0.005;
      this.compressor.release.value = 0.18;

      this.masterGain = this.ctx.createGain();
      this.musicGain = this.ctx.createGain();
      this.sfxGain = this.ctx.createGain();

      this.musicGain.connect(this.compressor);
      this.sfxGain.connect(this.compressor);
      this.compressor.connect(this.masterGain);
      this.masterGain.connect(this.ctx.destination);
      this._applyVolumes();
    }
    if (this.ctx.state === 'suspended') {
      this.ctx.resume().catch(() => {});
    }
    if (!this.unlocked) {
      this.unlocked = true;
      this.startChapterAmbience(this.currentChapter);
    }
    return true;
  }

  _applyVolumes() {
    if (!this.ctx || !this.masterGain) return;
    const now = this.ctx.currentTime;
    const m = this.muted ? 0.0001 : this.masterVol;
    this.masterGain.gain.setTargetAtTime(m, now, 0.04);
    this.musicGain.gain.setTargetAtTime(this.musicVol, now, 0.05);
    this.sfxGain.gain.setTargetAtTime(this.sfxVol, now, 0.05);
  }

  setMuted(flag) {
    this.muted = !!flag;
    this._applyVolumes();
  }

  setVolumes({ master, music, sfx }) {
    if (typeof master === 'number') this.masterVol = Math.max(0, Math.min(1, master));
    if (typeof music === 'number') this.musicVol = Math.max(0, Math.min(1, music));
    if (typeof sfx === 'number') this.sfxVol = Math.max(0, Math.min(1, sfx));
    this._applyVolumes();
  }

  setResonanceMode(active) {
    this.resonanceMode = !!active;
    if (!this.ctx || !this._noiseFilter) return;
    const now = this.ctx.currentTime;
    this._noiseFilter.frequency.setTargetAtTime(active ? 2200 : 850, now, 0.25);
    if (active) {
      this.playChord([523.25, 659.25, 783.99, 1046.5], 0.45, 0.09);
    }
  }

  stopAmbience() {
    if (this._motifTimer) {
      clearInterval(this._motifTimer);
      this._motifTimer = null;
    }
    for (const n of this._droneNodes) {
      try { n.stop(); } catch (_) {}
      try { n.disconnect(); } catch (_) {}
    }
    this._droneNodes = [];
    if (this._noiseNode) {
      try { this._noiseNode.stop(); } catch (_) {}
      try { this._noiseNode.disconnect(); } catch (_) {}
      this._noiseNode = null;
    }
  }

  startChapterAmbience(chapterIdx) {
    this.currentChapter = Math.max(0, Math.min(CHAPTER_THEMES.length - 1, chapterIdx));
    if (!this.ctx || !this.unlocked) return;
    this.stopAmbience();

    const theme = CHAPTER_THEMES[this.currentChapter];
    const now = this.ctx.currentTime;

    // 1. Warm sub + fifth harmonic pad
    [1, 1.5, 2.003].forEach((mult, idx) => {
      const osc = this.ctx.createOscillator();
      const filter = this.ctx.createBiquadFilter();
      const gain = this.ctx.createGain();
      osc.type = idx === 0 ? 'sine' : 'triangle';
      osc.frequency.setValueAtTime(theme.root * mult * 0.5, now);
      filter.type = 'lowpass';
      filter.frequency.setValueAtTime(idx === 0 ? 280 : 620, now);
      gain.gain.setValueAtTime(0.0001, now);
      gain.gain.linearRampToValueAtTime(idx === 0 ? 0.14 : 0.045, now + 1.8);
      osc.connect(filter);
      filter.connect(gain);
      gain.connect(this.musicGain);
      osc.start(now);
      this._droneNodes.push(osc);
    });

    // 2. Procedural environmental noise layer (rain / wind / kiln / hum)
    const bufferSize = this.ctx.sampleRate * 2;
    const noiseBuffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
    const out = noiseBuffer.getChannelData(0);
    let lastOut = 0;
    for (let i = 0; i < bufferSize; i++) {
      const white = Math.random() * 2 - 1;
      out[i] = (lastOut + 0.03 * white) / 1.03;
      lastOut = out[i];
      out[i] *= 2.6;
    }
    const noise = this.ctx.createBufferSource();
    noise.buffer = noiseBuffer;
    noise.loop = true;

    const filter = this.ctx.createBiquadFilter();
    filter.type = theme.noise === 'gale' ? 'bandpass' : 'lowpass';
    filter.frequency.value = theme.noise === 'gale' ? 540 : theme.noise === 'sub' ? 240 : 900;
    filter.Q.value = theme.noise === 'gale' ? 2.2 : 0.8;

    const nGain = this.ctx.createGain();
    nGain.gain.setValueAtTime(0.0001, now);
    const targetNoise = theme.noise === 'gale' ? 0.14 : theme.noise === 'kiln' ? 0.12 : 0.075;
    nGain.gain.linearRampToValueAtTime(targetNoise, now + 1.4);

    noise.connect(filter);
    filter.connect(nGain);
    nGain.connect(this.musicGain);
    noise.start(now);
    this._noiseNode = noise;
    this._noiseFilter = filter;

    // 3. Generative neo-noir melodic arpeggio / motif pulse
    const intervalMs = Math.round(1600 / theme.pulse);
    this._step = 0;
    this._motifTimer = setInterval(() => {
      if (!this.ctx || this.muted || this.ctx.state !== 'running') return;
      const deg = theme.scale[(this._step * 2 + (this._step % 3)) % theme.scale.length];
      const oct = this.resonanceMode ? 2 : (this._step % 4 === 0 ? 2 : 1);
      const freq = theme.root * Math.pow(2, deg / 12) * oct;
      this._playNote(freq, 1.35, this.resonanceMode ? 'sine' : 'triangle', 0.055, this.musicGain);

      // Clocktower tick or distant harbour foghorn
      if (theme.noise === 'tick') {
        this._playNote(this._step % 2 === 0 ? 880 : 660, 0.045, 'square', 0.025, this.sfxGain);
      } else if (theme.foghorn && this._step % 8 === 3) {
        this._playNote(92.5, 2.4, 'sawtooth', 0.032, this.musicGain, 260);
      }
      this._step += 1;
    }, intervalMs);
  }

  _playNote(freq, dur, type, vol, dest, lowpass = 1800) {
    if (!this.ctx) return;
    try {
      const now = this.ctx.currentTime;
      const osc = this.ctx.createOscillator();
      const flt = this.ctx.createBiquadFilter();
      const g = this.ctx.createGain();
      osc.type = type || 'sine';
      osc.frequency.setValueAtTime(freq, now);
      flt.type = 'lowpass';
      flt.frequency.setValueAtTime(lowpass, now);
      g.gain.setValueAtTime(0.0001, now);
      g.gain.linearRampToValueAtTime(vol, now + 0.03);
      g.gain.exponentialRampToValueAtTime(0.0001, now + dur);
      osc.connect(flt);
      flt.connect(g);
      g.connect(dest || this.sfxGain);
      osc.start(now);
      osc.stop(now + dur + 0.05);
    } catch (_) {}
  }

  playChord(freqs, dur = 0.5, vol = 0.07) {
    if (!this.ctx || this.muted) return;
    freqs.forEach((f, i) => {
      setTimeout(() => this._playNote(f, dur, 'sine', vol, this.sfxGain, 2400), i * 35);
    });
  }

  playUI(kind = 'tap') {
    if (!this.ctx || this.muted) return;
    if (kind === 'tap') {
      this._playNote(587.33, 0.07, 'sine', 0.08, this.sfxGain);
    } else if (kind === 'clue') {
      this.playChord([523.25, 659.25, 783.99], 0.35, 0.09);
    } else if (kind === 'sonar') {
      this._playNote(1320, 0.65, 'sine', 0.12, this.sfxGain, 3200);
      setTimeout(() => this._playNote(660, 0.75, 'sine', 0.07, this.sfxGain, 1600), 110);
    } else if (kind === 'lock') {
      this.playChord([440, 554.37, 659.25, 880], 0.55, 0.10);
    } else if (kind === 'error') {
      this._playNote(185, 0.22, 'sawtooth', 0.09, this.sfxGain, 600);
    } else if (kind === 'chapter') {
      this.playChord([293.66, 440, 587.33, 659.25], 0.9, 0.08);
    }
  }

  playVoiceCue(speakerId) {
    if (!this.ctx || this.muted) return;
    const p = VOICE_PROFILES[speakerId] || VOICE_PROFILES.julian;
    this._playNote(p.base, p.dur, p.type, 0.055, this.sfxGain, 1600);
    setTimeout(() => {
      this._playNote(p.base * p.ratio, p.dur * 1.15, p.type, 0.04, this.sfxGain, 1500);
    }, 65);
  }
}



// GLASS HARBOUR — Zero-Dependency Real-Time 3D Perspective Stage Engine
const CHAPTER_PRESETS = [
  { bg: '#06101c', accent: '#22d3ee', warm: '#fbbf24', weather: 'rain',  wind: 0.6,  core: 'prism' },
  { bg: '#0d0b0a', accent: '#f59e0b', warm: '#38bdf8', weather: 'dust',  wind: 0.12, core: 'rings' },
  { bg: '#070b18', accent: '#f472b6', warm: '#22d3ee', weather: 'rain',  wind: -1.5, core: 'prism' },
  { bg: '#0b0f0e', accent: '#34d399', warm: '#fbbf24', weather: 'dust',  wind: 0.08, core: 'rings' },
  { bg: '#060d18', accent: '#38bdf8', warm: '#e0f2fe', weather: 'dust',  wind: 0.15, core: 'monolith' },
  { bg: '#080c1c', accent: '#a78bfa', warm: '#38bdf8', weather: 'storm', wind: 2.1,  core: 'radar' },
  { bg: '#040910', accent: '#22d3ee', warm: '#f59e0b', weather: 'dust',  wind: 0.08, core: 'rings' },
  { bg: '#070d16', accent: '#93c5fd', warm: '#fbbf24', weather: 'rain',  wind: 0.35, core: 'pendulum' },
  { bg: '#050e15', accent: '#22d3ee', warm: '#fbbf24', weather: 'dust',  wind: 0.06, core: 'radar' },
  { bg: '#140905', accent: '#f97316', warm: '#fef08a', weather: 'embers',wind: -0.25,core: 'monolith' },
  { bg: '#050b18', accent: '#38bdf8', warm: '#fbbf24', weather: 'storm', wind: 2.4,  core: 'prism' },
  { bg: '#040914', accent: '#22d3ee', warm: '#fbbf24', weather: 'dust',  wind: 0.12, core: 'core' }
];

class World3D {
  constructor(canvas, onHotspotSelect) {
    this.canvas = canvas;
    this.ctx = canvas.getContext('2d');
    this.onHotspotSelect = onHotspotSelect;
    this.quality = 'auto';
    this.effectiveQuality = 'high';
    this.resonanceMode = false;
    this.chapterIdx = 0;

    this.width = window.innerWidth;
    this.height = window.innerHeight;
    this.dpr = 1;
    this.orbitYaw = 0;
    this.orbitPitch = 0;
    this.targetYaw = 0;
    this.targetPitch = 0;

    this.bgImg = null;
    this.bgReady = false;
    this.hotspots = [];
    this.particles = [];
    this.sonarRings = [];
    this._dragging = false;
    this._dragDist = 0;
    this._lastX = 0;
    this._lastY = 0;

    this.fps = 60;
    this._frames = 0;
    this._fpsTimer = performance.now();
    this._lastTime = performance.now();

    this._detectInitialQuality();
    this._bindEvents();
    this.resize();
    this._startLoop();
  }

  _detectInitialQuality() {
    const isMobile = /iPhone|iPad|iPod|Android/i.test(navigator.userAgent);
    const cores = navigator.hardwareConcurrency || 4;
    this.effectiveQuality = (isMobile && cores <= 4) ? 'low' : isMobile ? 'medium' : 'high';
    this._applyQuality();
  }

  setQuality(mode) {
    this.quality = mode;
    if (mode === 'auto') this._detectInitialQuality();
    else {
      this.effectiveQuality = mode;
      this._applyQuality();
    }
    this.resize();
  }

  _applyQuality() {
    const dprMax = this.effectiveQuality === 'low' ? 1.0 : this.effectiveQuality === 'medium' ? 1.5 : 2.0;
    this.dpr = Math.min(window.devicePixelRatio || 1, dprMax);
  }

  resize() {
    this.width = this.canvas.clientWidth || window.innerWidth || 1280;
    this.height = this.canvas.clientHeight || window.innerHeight || 720;
    this.canvas.width = Math.floor(this.width * this.dpr);
    this.canvas.height = Math.floor(this.height * this.dpr);
    this.ctx.setTransform(this.dpr, 0, 0, this.dpr, 0, 0);
  }

  _bindEvents() {
    const onDown = (x, y) => {
      this._dragging = true;
      this._dragDist = 0;
      this._lastX = x;
      this._lastY = y;
    };
    const onMove = (x, y) => {
      if (!this._dragging) return;
      const dx = x - this._lastX;
      const dy = y - this._lastY;
      this._dragDist += Math.hypot(dx, dy);
      this._lastX = x;
      this._lastY = y;
      this.targetYaw = Math.max(-1, Math.min(1, this.targetYaw - dx * 0.0045));
      this.targetPitch = Math.max(-1, Math.min(1, this.targetPitch - dy * 0.0045));
    };
    const onUp = (x, y) => {
      if (!this._dragging) return;
      this._dragging = false;
      if (this._dragDist < 12) this._pickHotspot(x, y);
    };
    this.canvas.addEventListener('pointerdown', (e) => onDown(e.clientX, e.clientY));
    window.addEventListener('pointermove', (e) => onMove(e.clientX, e.clientY));
    window.addEventListener('pointerup', (e) => onUp(e.clientX, e.clientY));
    window.addEventListener('resize', () => this.resize());
  }

  _projectHotspot(h, elapsed) {
    const px = this.width * (0.5 + h.nx * 0.36) - this.orbitYaw * 48 * h.depth;
    const py = this.height * (0.46 - h.ny * 0.24) - this.orbitPitch * 28 * h.depth + Math.sin(elapsed * 2.4 + h.index) * 6;
    return { x: px, y: py, r: Math.max(22, Math.min(30, this.width * 0.024)) };
  }

  _pickHotspot(clientX, clientY) {
    const rect = this.canvas.getBoundingClientRect();
    const x = clientX - rect.left;
    const y = clientY - rect.top;
    const elapsed = performance.now() * 0.001;
    for (let i = 0; i < this.hotspots.length; i++) {
      const p = this._projectHotspot(this.hotspots[i], elapsed);
      if (Math.hypot(x - p.x, y - p.y) <= p.r + 18) {
        if (typeof this.onHotspotSelect === 'function') this.onHotspotSelect(i);
        return;
      }
    }
  }

  setResonanceMode(active) {
    this.resonanceMode = !!active;
  }

  triggerSonarPulse() {
    this.sonarRings.push({ age: 0, maxAge: 1.9 });
  }

  markHotspotInspected(index) {
    if (this.hotspots[index]) this.hotspots[index].inspected = true;
  }

  loadChapter(idx, hotspotPositions, artUrl) {
    this.chapterIdx = idx;
    this.orbitYaw = 0;
    this.orbitPitch = 0;
    this.targetYaw = 0;
    this.targetPitch = 0;
    this.sonarRings = [];

    this.bgReady = false;
    if (artUrl) {
      const img = new Image();
      img.onload = () => {
        if (this.chapterIdx === idx) {
          this.bgImg = img;
          this.bgReady = true;
        }
      };
      img.src = artUrl;
    }

    this.hotspots = (hotspotPositions || []).map((p, i) => ({
      index: i,
      nx: Math.max(-0.85, Math.min(0.85, p[0] / 4.2)),
      ny: Math.max(-0.5, Math.min(0.75, (p[1] - 2.0) / 2.2)),
      depth: 0.75 + (i % 3) * 0.25,
      inspected: false
    }));

    const preset = CHAPTER_PRESETS[idx] || CHAPTER_PRESETS[0];
    const mult = this.effectiveQuality === 'low' ? 0.45 : this.effectiveQuality === 'medium' ? 0.75 : 1.0;
    const count = Math.floor((preset.weather === 'storm' ? 180 : preset.weather === 'rain' ? 130 : 70) * mult);
    this.particles = [];
    for (let i = 0; i < count; i++) {
      this.particles.push({
        x: Math.random(),
        y: Math.random(),
        z: 0.4 + Math.random() * 0.9,
        len: 8 + Math.random() * 14
      });
    }
  }

  _drawWireframeCrystal(ctx, cx, cy, size, t, accent, warm) {
    const verts = [
      [0, -1.25, 0], [1, 0, 0], [0, 0, 1], [-1, 0, 0], [0, 0, -1], [0, 1.25, 0]
    ];
    const edges = [
      [0,1],[0,2],[0,3],[0,4],[5,1],[5,2],[5,3],[5,4],[1,2],[2,3],[3,4],[4,1]
    ];
    const cosY = Math.cos(t * 0.8), sinY = Math.sin(t * 0.8);
    const cosX = Math.cos(t * 0.4), sinX = Math.sin(t * 0.4);
    const proj = verts.map(([x, y, z]) => {
      const rx = x * cosY - z * sinY;
      const rz = x * sinY + z * cosY;
      const ry = y * cosX - rz * sinX;
      const rz2 = y * sinX + rz * cosX + 3.2;
      const s = (size * 2.4) / rz2;
      return [cx + rx * s, cy + ry * s];
    });
    ctx.save();
    ctx.strokeStyle = accent;
    ctx.lineWidth = 1.6;
    ctx.globalAlpha = 0.85;
    ctx.beginPath();
    edges.forEach(([a, b]) => {
      ctx.moveTo(proj[a][0], proj[a][1]);
      ctx.lineTo(proj[b][0], proj[b][1]);
    });
    ctx.stroke();

    ctx.strokeStyle = warm;
    ctx.lineWidth = 2;
    ctx.beginPath();
    ctx.ellipse(cx, cy, size * 1.35, size * 0.42, Math.sin(t * 0.5) * 0.5, 0, Math.PI * 2);
    ctx.stroke();
    ctx.restore();
  }

  _startLoop() {
    const tick = (now) => {
      requestAnimationFrame(tick);
      const dt = Math.min(0.05, (now - this._lastTime) / 1000);
      this._lastTime = now;
      const elapsed = now * 0.001;

      this.orbitYaw += (this.targetYaw - this.orbitYaw) * 0.08;
      this.orbitPitch += (this.targetPitch - this.orbitPitch) * 0.08;

      const ctx = this.ctx;
      const W = this.width, H = this.height;
      const preset = CHAPTER_PRESETS[this.chapterIdx] || CHAPTER_PRESETS[0];

      ctx.fillStyle = preset.bg;
      ctx.fillRect(0, 0, W, H);

      // 1. Panoramic 3D parallax stage image with subtle breathing zoom
      if (this.bgReady && this.bgImg) {
        const iw = this.bgImg.naturalWidth || 1280;
        const ih = this.bgImg.naturalHeight || 720;
        const scale = Math.max(W / iw, H / ih) * 1.12;
        const dw = iw * scale;
        const dh = ih * scale;
        const ox = (W - dw) / 2 - this.orbitYaw * (dw - W) * 0.42 + Math.sin(elapsed * 0.45) * 5;
        const oy = (H - dh) / 2 - this.orbitPitch * (dh - H) * 0.42 + Math.cos(elapsed * 0.55) * 3;
        ctx.drawImage(this.bgImg, ox, oy, dw, dh);
      }

      // 2. Resonance Vision spectral overlay + 3D wireframe crystal
      if (this.resonanceMode) {
        ctx.fillStyle = 'rgba(6, 52, 78, 0.48)';
        ctx.fillRect(0, 0, W, H);
        // Subtle harmonic scanlines
        ctx.strokeStyle = 'rgba(56, 189, 248, 0.14)';
        ctx.lineWidth = 1;
        for (let y = (elapsed * 24) % 28; y < H; y += 28) {
          ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y); ctx.stroke();
        }
        this._drawWireframeCrystal(ctx, W * 0.5 - this.orbitYaw * 36, H * 0.44 - this.orbitPitch * 22, Math.min(W, H) * 0.14, elapsed, preset.accent, preset.warm);
      } else {
        // Soft cinematic vignette
        const vig = ctx.createRadialGradient(W * 0.5, H * 0.45, W * 0.18, W * 0.5, H * 0.5, W * 0.72);
        vig.addColorStop(0, 'rgba(0,0,0,0)');
        vig.addColorStop(1, 'rgba(4,8,16,0.52)');
        ctx.fillStyle = vig;
        ctx.fillRect(0, 0, W, H);
      }

      // 3. Real-time atmospheric particles (rain / storm / embers / dust)
      ctx.save();
      for (let i = 0; i < this.particles.length; i++) {
        const pt = this.particles[i];
        const vy = preset.weather === 'embers' ? -0.14 : preset.weather === 'dust' ? 0.04 : 0.92;
        pt.y += vy * dt * pt.z;
        pt.x += preset.wind * 0.12 * dt * pt.z;
        if (pt.y > 1.05) { pt.y = -0.05; pt.x = Math.random(); }
        if (pt.y < -0.05) { pt.y = 1.05; pt.x = Math.random(); }
        if (pt.x > 1.05) pt.x = -0.05;
        if (pt.x < -0.05) pt.x = 1.05;

        const sx = pt.x * W - this.orbitYaw * 35 * pt.z;
        const sy = pt.y * H;
        if (preset.weather === 'rain' || preset.weather === 'storm') {
          ctx.strokeStyle = 'rgba(186, 230, 253, 0.34)';
          ctx.lineWidth = 1.1;
          ctx.beginPath();
          ctx.moveTo(sx, sy);
          ctx.lineTo(sx + preset.wind * 5, sy + pt.len * pt.z);
          ctx.stroke();
        } else {
          ctx.fillStyle = preset.weather === 'embers' ? 'rgba(251, 146, 60, 0.72)' : 'rgba(253, 230, 138, 0.42)';
          ctx.beginPath();
          ctx.arc(sx, sy, 1.8 * pt.z, 0, Math.PI * 2);
          ctx.fill();
        }
      }
      ctx.restore();

      // 4. Expanding Sonar Pulse rings
      for (let i = this.sonarRings.length - 1; i >= 0; i--) {
        const sr = this.sonarRings[i];
        sr.age += dt;
        const p = sr.age / sr.maxAge;
        if (p >= 1) {
          this.sonarRings.splice(i, 1);
        } else {
          ctx.save();
          ctx.strokeStyle = `rgba(34, 211, 238, ${(1 - p) * 0.9})`;
          ctx.lineWidth = 3 * (1 - p) + 1;
          ctx.beginPath();
          ctx.arc(W * 0.5, H * 0.46, 20 + p * Math.max(W, H) * 0.62, 0, Math.PI * 2);
          ctx.stroke();
          ctx.restore();
        }
      }

      // 5. Interactive glowing 3D prism hotspots
      for (let i = 0; i < this.hotspots.length; i++) {
        const h = this.hotspots[i];
        const p = this._projectHotspot(h, elapsed);
        const pulse = 1 + Math.sin(elapsed * 3.2 + i) * 0.1;
        const ringCol = h.inspected ? '#34d399' : '#22d3ee';
        const coreCol = h.inspected ? '#34d399' : '#fbbf24';

        ctx.save();
        ctx.strokeStyle = ringCol;
        ctx.lineWidth = 2.6;
        ctx.shadowColor = ringCol;
        ctx.shadowBlur = 12;
        ctx.beginPath();
        ctx.arc(p.x, p.y, p.r * pulse, 0, Math.PI * 2);
        ctx.stroke();

        // Rotating diamond prism core
        ctx.translate(p.x, p.y);
        ctx.fillStyle = coreCol;
        ctx.shadowColor = coreCol;
        ctx.beginPath();
        const d = p.r * 0.36;
        ctx.moveTo(0, -d); ctx.lineTo(d * 0.72, 0); ctx.lineTo(0, d); ctx.lineTo(-d * 0.72, 0);
        ctx.closePath();
        ctx.fill();
        ctx.restore();
      }

      // FPS counter
      this._frames += 1;
      if (now - this._fpsTimer >= 1000) {
        this.fps = Math.round((this._frames * 1000) / (now - this._fpsTimer));
        this._frames = 0;
        this._fpsTimer = now;
      }
    };
    requestAnimationFrame(tick);
  }
}


// GLASS HARBOUR (玻璃港) — Main Game Controller, State Engine & UI Orchestrator


const SAVE_KEY = 'glass_harbour_save_v1';

const defaultState = () => ({
  lang: 'en',
  quality: 'auto',
  chapterIndex: 0,
  highestChapter: 0,
  dialogueIndex: 0,
  mechanicDone: {},
  clues: {},
  trust: { clara: 5, evelyn: 5, sora: 5, chau: 5 },
  truth: 0,
  stability: 0,
  unlockedEndings: [],
  hasStarted: false
});

let state = defaultState();
let pendingReply = null;
let sonarCount = 0;
let timingRaf = null;
let resetArmed = false;

const audio = new AudioDirector();
let world = null;

// DOM refs
const $ = (id) => document.getElementById(id);
const titleScreen = $('titleScreen');
const hudTop = $('hudTop');
const bottomDock = $('bottomDock');
const modalBackdrop = $('modalBackdrop');
const modalTitle = $('modalTitle');
const modalBody = $('modalBody');
const endingScreen = $('endingScreen');
const toastEl = $('toast');

let toastTimer = null;
function showToast(msg) {
  toastEl.textContent = msg;
  toastEl.classList.add('show');
  if (toastTimer) clearTimeout(toastTimer);
  toastTimer = setTimeout(() => toastEl.classList.remove('show'), 2400);
}

function t(key) {
  const dict = UI_TEXT[state.lang] || UI_TEXT.en;
  return dict[key] || UI_TEXT.en[key] || key;
}

function loc(obj) {
  if (!obj) return '';
  if (typeof obj === 'string') return obj;
  return obj[state.lang] || obj.en || '';
}

function loadSave() {
  try {
    const raw = localStorage.getItem(SAVE_KEY);
    if (!raw) return;
    const parsed = JSON.parse(raw);
    if (parsed && typeof parsed === 'object') {
      state = Object.assign(defaultState(), parsed);
      state.trust = Object.assign({ clara: 5, evelyn: 5, sora: 5, chau: 5 }, parsed.trust || {});
      state.mechanicDone = parsed.mechanicDone || {};
      state.clues = parsed.clues || {};
      state.unlockedEndings = Array.isArray(parsed.unlockedEndings) ? parsed.unlockedEndings : [];
    }
  } catch (_) {
    state = defaultState();
  }
}

function persistSave() {
  try {
    localStorage.setItem(SAVE_KEY, JSON.stringify(state));
  } catch (_) {}
}

function preloadChapterArt(idx) {
  const ch = CHAPTERS[idx];
  if (!ch) return;
  const img = new Image();
  img.src = ch.art;
}

function updateStaticLabels() {
  $('titleLogo').textContent = t('gameTitle');
  $('titleTagline').textContent = t('tagline');
  $('newGameBtn').textContent = t('newGame');
  $('continueGameBtn').textContent = `${t('continueGame')} (${state.chapterIndex + 1}/12)`;
  $('continueGameBtn').classList.toggle('hidden', !state.hasStarted);
  $('titleChaptersBtn').textContent = t('chapters');
  $('titleEndingsBtn').textContent = t('endings');
  $('titleSettingsBtn').textContent = t('settings');

  $('dossierBtn').textContent = t('dossier');
  $('chaptersBtn').textContent = t('chapters');
  $('settingsBtn').textContent = t('settings');
  $('resonanceBtn').textContent = t('resonanceBtn');
  $('sonarBtn').textContent = t('sonarBtn');
  $('cinematicBtn').textContent = t('cinematicBtn');
  $('inspectHint').textContent = t('inspectHint');
  $('modalCloseBtn').textContent = t('close');
  $('endingReturnBtn').textContent = t('replayEnding');
  $('endingCodexBtn').textContent = t('endings');

  document.querySelectorAll('.lang-pill').forEach((btn) => {
    btn.classList.toggle('active', btn.dataset.lang === state.lang);
  });

  if (!hudTop.classList.contains('hidden')) {
    renderChapterHUD();
    renderDialogue();
  }
}

function setLanguage(lang) {
  if (!UI_TEXT[lang]) return;
  state.lang = lang;
  persistSave();
  updateStaticLabels();
}

function openModal(titleText, htmlOrBuilder) {
  closeTimingLoop();
  modalTitle.textContent = titleText;
  modalBody.innerHTML = '';
  if (typeof htmlOrBuilder === 'string') {
    modalBody.innerHTML = htmlOrBuilder;
  } else if (typeof htmlOrBuilder === 'function') {
    htmlOrBuilder(modalBody);
  }
  modalBackdrop.classList.remove('hidden');
}

function closeModal() {
  closeTimingLoop();
  modalBackdrop.classList.add('hidden');
  resetArmed = false;
}

function closeTimingLoop() {
  if (timingRaf) {
    cancelAnimationFrame(timingRaf);
    timingRaf = null;
  }
}

function enterChapter(idx, showKeyframe = true) {
  const safeIdx = Math.max(0, Math.min(CHAPTERS.length - 1, idx));
  state.chapterIndex = safeIdx;
  if (safeIdx > state.highestChapter) state.highestChapter = safeIdx;
  state.dialogueIndex = 0;
  state.hasStarted = true;
  pendingReply = null;
  sonarCount = 0;
  persistSave();

  const ch = CHAPTERS[safeIdx];
  titleScreen.classList.add('hidden');
  endingScreen.classList.add('hidden');
  hudTop.classList.remove('hidden');
  bottomDock.classList.remove('hidden');

  if (world) {
    world.setResonanceMode(false);
    $('resonanceBtn').classList.remove('active-toggle');
    world.loadChapter(safeIdx, ch.hotspots.map((h) => h.pos), ch.art);
    ch.hotspots.forEach((h, i) => {
      if (state.clues[h.clueId]) world.markHotspotInspected(i);
    });
  }

  audio.setResonanceMode(false);
  audio.startChapterAmbience(safeIdx);
  audio.playUI('chapter');

  renderChapterHUD();
  renderDialogue();
  preloadChapterArt(safeIdx + 1);

  if (showKeyframe) {
    showChapterKeyFrame(ch);
  }
}

function showChapterKeyFrame(ch) {
  openModal(`${ch.num}. ${loc(ch.title)}`, (body) => {
    const img = document.createElement('img');
    img.className = 'keyframe-img';
    img.src = ch.art;
    img.alt = loc(ch.title);
    const meta = document.createElement('p');
    meta.style.cssText = 'font-size:0.82rem;color:#22d3ee;letter-spacing:0.08em;font-weight:700;margin-bottom:6px;';
    meta.textContent = `${ch.time} • ${loc(ch.location)}`;
    const desc = document.createElement('p');
    desc.style.cssText = 'font-size:0.94rem;color:#e2e8f0;margin-bottom:14px;';
    desc.textContent = loc(ch.dialogue[0].text);
    const btn = document.createElement('button');
    btn.className = 'btn-primary';
    btn.style.width = '100%';
    btn.textContent = t('next');
    btn.addEventListener('click', () => {
      audio.unlock();
      audio.playUI('tap');
      closeModal();
    });
    body.append(img, meta, desc, btn);
  });
}

function renderChapterHUD() {
  const ch = CHAPTERS[state.chapterIndex];
  $('hudChapterMeta').textContent = `CH ${ch.num}/12 • ${ch.time}`;
  $('hudChapterName').textContent = `${loc(ch.title)} — ${loc(ch.location)}`;

  const foundCount = ch.hotspots.filter((h) => state.clues[h.clueId]).length;
  $('clueCounter').textContent = `${t('cluesLabel')}: ${foundCount} / ${ch.hotspots.length}`;

  const mechDone = !!state.mechanicDone[ch.id];
  const trig = $('mechanicTriggerBtn');
  if (!mechDone) {
    trig.classList.remove('hidden');
    if (ch.mechanic.type === 'tuner') trig.textContent = t('tunerTitle');
    else if (ch.mechanic.type === 'timing') trig.textContent = t('timingTitle');
    else if (ch.mechanic.type === 'deduction') trig.textContent = t('deductionTitle');
    else if (ch.mechanic.type === 'sonar') trig.textContent = `${t('sonarBtn')} (${sonarCount}/${ch.mechanic.pulsesRequired})`;
    else if (ch.mechanic.type === 'resonance') trig.textContent = t('resonanceBtn');
    else if (ch.mechanic.type === 'synthesis') trig.textContent = t('finalChoiceTitle');
  } else {
    trig.classList.add('hidden');
  }
}

function renderDialogue() {
  const ch = CHAPTERS[state.chapterIndex];
  const beat = pendingReply || ch.dialogue[Math.min(state.dialogueIndex, ch.dialogue.length - 1)];
  const sp = CAST[beat.speaker] || CAST.julian;

  $('speakerPortrait').src = sp.portrait;
  $('speakerName').textContent = loc(sp.name);
  $('dialogueText').textContent = loc(beat.text);

  const choicesEl = $('choicesList');
  const nextBtn = $('nextDialogueBtn');
  choicesEl.innerHTML = '';

  if (!pendingReply && Array.isArray(beat.choices) && beat.choices.length > 0) {
    choicesEl.classList.remove('hidden');
    nextBtn.classList.add('hidden');
    beat.choices.forEach((choice) => {
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'choice-btn';
      btn.textContent = loc(choice.label);
      btn.addEventListener('click', () => {
        audio.unlock();
        audio.playUI('tap');
        applyEffects(choice.effects);
        pendingReply = choice.reply;
        if (choice.reply && choice.reply.speaker) audio.playVoiceCue(choice.reply.speaker);
        renderDialogue();
      });
      choicesEl.appendChild(btn);
    });
  } else {
    choicesEl.classList.add('hidden');
    nextBtn.classList.remove('hidden');
    const isLastBeat = pendingReply || state.dialogueIndex >= ch.dialogue.length - 1;
    const mechDone = !!state.mechanicDone[ch.id];
    if (isLastBeat && !mechDone) {
      nextBtn.textContent = ch.mechanic.type === 'synthesis' ? t('finalChoiceTitle') : `${t('next')} →`;
    } else if (isLastBeat && mechDone && state.chapterIndex < CHAPTERS.length - 1) {
      nextBtn.textContent = `${t('next')} — CH ${state.chapterIndex + 2}`;
    } else {
      nextBtn.textContent = t('next');
    }
  }
}

function applyEffects(effects) {
  if (!effects) return;
  ['clara', 'evelyn', 'sora', 'chau'].forEach((k) => {
    if (typeof effects[k] === 'number') {
      state.trust[k] = Math.max(0, Math.min(10, state.trust[k] + effects[k]));
    }
  });
  if (typeof effects.truth === 'number') state.truth += effects.truth;
  if (typeof effects.stability === 'number') state.stability += effects.stability;
  persistSave();
}

function advanceDialogue() {
  audio.unlock();
  const ch = CHAPTERS[state.chapterIndex];
  const isLastBeat = pendingReply || state.dialogueIndex >= ch.dialogue.length - 1;

  if (!isLastBeat) {
    state.dialogueIndex += 1;
    const nextBeat = ch.dialogue[state.dialogueIndex];
    if (nextBeat && nextBeat.speaker) audio.playVoiceCue(nextBeat.speaker);
    persistSave();
    renderDialogue();
    return;
  }

  pendingReply = null;
  if (!state.mechanicDone[ch.id]) {
    launchChapterMechanic(ch);
    return;
  }

  if (state.chapterIndex + 1 < CHAPTERS.length) {
    enterChapter(state.chapterIndex + 1, true);
  } else {
    openFinalSynthesis();
  }
}

function handleHotspotSelect(idx) {
  audio.unlock();
  const ch = CHAPTERS[state.chapterIndex];
  const h = ch.hotspots[idx];
  if (!h) return;

  const isNew = !state.clues[h.clueId];
  state.clues[h.clueId] = {
    chapter: ch.num,
    title: h.title,
    text: h.text
  };
  if (world) world.markHotspotInspected(idx);
  audio.playUI('clue');
  persistSave();
  renderChapterHUD();
  if (isNew) showToast(`${t('clueFound')}: ${loc(h.title)}`);

  openModal(loc(h.title), (body) => {
    const p = document.createElement('p');
    p.style.cssText = 'font-size:0.95rem;color:#e2e8f0;line-height:1.6;margin-bottom:16px;';
    p.textContent = loc(h.text);
    const btn = document.createElement('button');
    btn.className = 'btn-primary';
    btn.textContent = t('close');
    btn.addEventListener('click', closeModal);
    body.append(p, btn);
  });
}

function completeChapterMechanic(ch) {
  state.mechanicDone[ch.id] = true;
  persistSave();
  audio.playUI('lock');
  showToast(`${t('mechanicComplete')} — ${loc(ch.title)}`);
  closeModal();
  renderChapterHUD();
  renderDialogue();
}

function launchChapterMechanic(ch) {
  const m = ch.mechanic;
  if (m.type === 'tuner') openTunerMechanic(ch);
  else if (m.type === 'timing') openTimingMechanic(ch);
  else if (m.type === 'deduction') openDeductionMechanic(ch);
  else if (m.type === 'sonar') {
    showToast(loc(m.prompt));
    triggerSonarAction();
  } else if (m.type === 'resonance') {
    toggleResonanceAction();
  } else if (m.type === 'synthesis') {
    openFinalSynthesis();
  }
}

function openTunerMechanic(ch) {
  const m = ch.mechanic;
  openModal(t('tunerTitle'), (body) => {
    const desc = document.createElement('p');
    desc.style.cssText = 'font-size:0.88rem;color:#cbd5e1;margin-bottom:8px;';
    desc.textContent = loc(m.prompt);

    const wave = document.createElement('canvas');
    wave.className = 'tuner-wave';
    wave.width = 560;
    wave.height = 92;

    const freqWrap = document.createElement('div');
    freqWrap.className = 'slider-row';
    freqWrap.innerHTML = `<div class="slider-label"><span>Frequency</span><strong id="tunerFreqVal">350 Hz</strong></div><input id="tunerFreqInput" type="range" min="300" max="600" value="350" />`;

    const phaseWrap = document.createElement('div');
    phaseWrap.className = 'slider-row';
    phaseWrap.innerHTML = `<div class="slider-label"><span>Phase</span><strong id="tunerPhaseVal">20%</strong></div><input id="tunerPhaseInput" type="range" min="0" max="100" value="20" />`;

    const lockBtn = document.createElement('button');
    lockBtn.className = 'btn-primary';
    lockBtn.style.width = '100%';
    lockBtn.textContent = t('tunerLock');

    body.append(desc, wave, freqWrap, phaseWrap, lockBtn);

    const fIn = body.querySelector('#tunerFreqInput');
    const pIn = body.querySelector('#tunerPhaseInput');
    const fVal = body.querySelector('#tunerFreqVal');
    const pVal = body.querySelector('#tunerPhaseVal');
    const wctx = wave.getContext('2d');

    const drawWave = () => {
      const freq = Number(fIn.value);
      const phase = Number(pIn.value);
      fVal.textContent = `${freq} Hz (Target: ${m.targetFreq} Hz)`;
      pVal.textContent = `${phase}% (Target: ${m.targetPhase}%)`;
      const aligned = Math.abs(freq - m.targetFreq) <= m.tolerance && Math.abs(phase - m.targetPhase) <= m.tolerance;

      wctx.clearRect(0, 0, wave.width, wave.height);
      // Target amber wave
      wctx.strokeStyle = 'rgba(251,191,36,0.55)';
      wctx.lineWidth = 2;
      wctx.beginPath();
      for (let x = 0; x < wave.width; x++) {
        const y = 46 + Math.sin((x / 24) * (m.targetFreq / 400) + m.targetPhase * 0.06) * 26;
        x === 0 ? wctx.moveTo(x, y) : wctx.lineTo(x, y);
      }
      wctx.stroke();

      // Player cyan/emerald wave
      wctx.strokeStyle = aligned ? '#34d399' : '#22d3ee';
      wctx.lineWidth = 2.5;
      wctx.beginPath();
      for (let x = 0; x < wave.width; x++) {
        const y = 46 + Math.sin((x / 24) * (freq / 400) + phase * 0.06) * 26;
        x === 0 ? wctx.moveTo(x, y) : wctx.lineTo(x, y);
      }
      wctx.stroke();
    };

    fIn.addEventListener('input', drawWave);
    pIn.addEventListener('input', drawWave);
    drawWave();

    lockBtn.addEventListener('click', () => {
      const freq = Number(fIn.value);
      const phase = Number(pIn.value);
      if (Math.abs(freq - m.targetFreq) <= m.tolerance && Math.abs(phase - m.targetPhase) <= m.tolerance) {
        completeChapterMechanic(ch);
      } else {
        audio.playUI('error');
        showToast(`${m.targetFreq} Hz / ${m.targetPhase}%`);
      }
    });
  });
}

function openTimingMechanic(ch) {
  openModal(t('timingTitle'), (body) => {
    const desc = document.createElement('p');
    desc.style.cssText = 'font-size:0.88rem;color:#cbd5e1;text-align:center;';
    desc.textContent = loc(ch.mechanic.prompt);

    const arena = document.createElement('div');
    arena.className = 'timing-arena';
    arena.innerHTML = `<div class="timing-target"></div><div class="timing-ring" id="timingRing"></div>`;

    const lockBtn = document.createElement('button');
    lockBtn.className = 'btn-primary';
    lockBtn.style.width = '100%';
    lockBtn.textContent = t('timingLock');

    body.append(desc, arena, lockBtn);

    const ringEl = body.querySelector('#timingRing');
    let phase = 0;
    const step = () => {
      phase = (phase + 0.015) % 1;
      const size = 184 - phase * 136; // passes through 96px target smoothly
      ringEl.style.width = `${size}px`;
      ringEl.style.height = `${size}px`;
      timingRaf = requestAnimationFrame(step);
    };
    timingRaf = requestAnimationFrame(step);

    lockBtn.addEventListener('click', () => {
      const currentSize = parseFloat(ringEl.style.width);
      if (Math.abs(currentSize - 96) <= 28) {
        completeChapterMechanic(ch);
      } else {
        audio.playUI('error');
        showToast(t('timingDesc'));
      }
    });
  });
}

function openDeductionMechanic(ch) {
  const selected = new Set();
  openModal(t('deductionTitle'), (body) => {
    const desc = document.createElement('p');
    desc.style.cssText = 'font-size:0.88rem;color:#cbd5e1;';
    desc.textContent = t('deductionDesc');

    const grid = document.createElement('div');
    grid.className = 'deduction-grid';

    ch.mechanic.options.forEach((opt) => {
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'deduction-item';
      btn.textContent = loc(opt.text);
      btn.addEventListener('click', () => {
        audio.playUI('tap');
        if (selected.has(opt.id)) {
          selected.delete(opt.id);
          btn.classList.remove('selected');
        } else {
          selected.add(opt.id);
          btn.classList.add('selected');
        }
      });
      grid.appendChild(btn);
    });

    const submit = document.createElement('button');
    submit.className = 'btn-primary';
    submit.style.width = '100%';
    submit.textContent = t('deductionSubmit');
    submit.addEventListener('click', () => {
      const correctIds = ch.mechanic.options.filter((o) => o.correct).map((o) => o.id);
      const ok = selected.size === correctIds.length && correctIds.every((id) => selected.has(id));
      if (ok) {
        completeChapterMechanic(ch);
      } else {
        audio.playUI('error');
        showToast(t('deductionDesc'));
      }
    });

    body.append(desc, grid, submit);
  });
}

function toggleResonanceAction() {
  audio.unlock();
  const next = !(world && world.resonanceMode);
  if (world) world.setResonanceMode(next);
  audio.setResonanceMode(next);
  $('resonanceBtn').classList.toggle('active-toggle', next);

  const ch = CHAPTERS[state.chapterIndex];
  if (next && ch.mechanic.type === 'resonance' && !state.mechanicDone[ch.id]) {
    completeChapterMechanic(ch);
  }
}

function triggerSonarAction() {
  audio.unlock();
  if (world) world.triggerSonarPulse();
  audio.playUI('sonar');
  const ch = CHAPTERS[state.chapterIndex];
  if (ch.mechanic.type === 'sonar' && !state.mechanicDone[ch.id]) {
    sonarCount += 1;
    renderChapterHUD();
    if (sonarCount >= ch.mechanic.pulsesRequired) {
      completeChapterMechanic(ch);
    }
  }
}

function openFinalSynthesis() {
  openModal(t('finalChoiceTitle'), (body) => {
    const desc = document.createElement('p');
    desc.style.cssText = 'font-size:0.9rem;color:#cbd5e1;margin-bottom:14px;';
    desc.textContent = t('finalChoiceDesc');

    const list = document.createElement('div');
    list.className = 'choices-list';
    ENDINGS.forEach((ending) => {
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'choice-btn';
      btn.innerHTML = `<div style="color:#fbbf24;font-size:0.72rem;letter-spacing:0.08em;">${ending.code}</div><div>${loc(ending.choiceLabel)}</div>`;
      btn.addEventListener('click', () => {
        triggerEnding(ending.id);
      });
      list.appendChild(btn);
    });
    body.append(desc, list);
  });
}

function triggerEnding(endingId) {
  const ending = ENDINGS.find((e) => e.id === endingId) || ENDINGS[0];
  state.mechanicDone.ch12 = true;
  if (!state.unlockedEndings.includes(ending.id)) {
    state.unlockedEndings.push(ending.id);
  }
  persistSave();
  closeModal();
  audio.playUI('chapter');

  $('endingImg').src = 'ch12.jpg';
  $('endingCode').textContent = `ENDING ${ending.num} / 6 • ${ending.code}`;
  $('endingTitle').textContent = loc(ending.title);
  $('endingText').textContent = loc(ending.epilogue);
  endingScreen.classList.remove('hidden');
}

function openDossierModal() {
  openModal(t('dossier'), (body) => {
    const castHdr = document.createElement('h3');
    castHdr.style.cssText = 'font-size:0.86rem;color:#22d3ee;letter-spacing:0.08em;text-transform:uppercase;margin-bottom:10px;';
    castHdr.textContent = t('trustLabel');
    body.appendChild(castHdr);

    const castGrid = document.createElement('div');
    castGrid.className = 'card-grid';
    ['clara', 'evelyn', 'sora', 'chau'].forEach((id) => {
      const c = CAST[id];
      const trustPct = Math.round((state.trust[id] / 10) * 100);
      const card = document.createElement('div');
      card.className = 'cast-card';
      card.innerHTML = `
        <img src="${c.portrait}" alt="${loc(c.name)}" />
        <div style="flex:1;min-width:0;">
          <div style="font-weight:700;font-size:0.9rem;">${loc(c.name)}</div>
          <div style="font-size:0.74rem;color:#fbbf24;margin-bottom:4px;">${loc(c.role)}</div>
          <div style="font-size:0.76rem;color:#cbd5e1;line-height:1.4;">${loc(c.bio)}</div>
          <div class="trust-bar-wrap"><div class="trust-bar-fill" style="width:${trustPct}%"></div></div>
        </div>
      `;
      castGrid.appendChild(card);
    });
    body.appendChild(castGrid);

    const clueHdr = document.createElement('h3');
    clueHdr.style.cssText = 'font-size:0.86rem;color:#22d3ee;letter-spacing:0.08em;text-transform:uppercase;margin:16px 0 8px;';
    clueHdr.textContent = `${t('cluesLabel')} (${Object.keys(state.clues).length} / 36)`;
    body.appendChild(clueHdr);

    const clueList = document.createElement('div');
    clueList.className = 'card-grid';
    Object.values(state.clues).forEach((cl) => {
      const div = document.createElement('div');
      div.className = 'info-card';
      div.innerHTML = `<div style="font-size:0.72rem;color:#22d3ee;">CH ${cl.chapter}</div><div style="font-weight:700;font-size:0.86rem;margin-bottom:4px;">${loc(cl.title)}</div><div style="font-size:0.78rem;color:#cbd5e1;">${loc(cl.text)}</div>`;
      clueList.appendChild(div);
    });
    body.appendChild(clueList);
  });
}

function openChaptersModal() {
  openModal(t('chapterSelectTitle'), (body) => {
    const grid = document.createElement('div');
    grid.className = 'card-grid';
    CHAPTERS.forEach((ch, idx) => {
      const card = document.createElement('div');
      card.className = 'info-card';
      card.innerHTML = `
        <img src="${ch.art}" alt="${loc(ch.title)}" loading="lazy" />
        <div style="font-size:0.7rem;color:#22d3ee;font-weight:700;">CH ${ch.num} • ${ch.time}</div>
        <div style="font-weight:700;font-size:0.92rem;margin:2px 0 8px;">${loc(ch.title)}</div>
      `;
      const btn = document.createElement('button');
      btn.type = 'button';
      btn.className = 'btn-ghost';
      btn.style.width = '100%';
      btn.textContent = t('playChapter');
      btn.addEventListener('click', () => {
        audio.unlock();
        closeModal();
        enterChapter(idx, false);
      });
      card.appendChild(btn);
      grid.appendChild(card);
    });
    body.appendChild(grid);
  });
}

function openEndingsModal() {
  openModal(t('endingsTitle'), (body) => {
    const grid = document.createElement('div');
    grid.className = 'card-grid';
    ENDINGS.forEach((end) => {
      const unlocked = state.unlockedEndings.includes(end.id);
      const card = document.createElement('div');
      card.className = 'info-card';
      card.innerHTML = `
        <div style="font-size:0.7rem;color:${unlocked ? '#34d399' : '#94a3b8'};font-weight:700;">#${end.num} • ${unlocked ? t('unlocked') : t('locked')}</div>
        <div style="font-weight:700;font-size:0.95rem;margin:4px 0;">${loc(end.title)}</div>
        <div style="font-size:0.78rem;color:#cbd5e1;">${unlocked ? loc(end.epilogue) : end.code}</div>
      `;
      grid.appendChild(card);
    });
    body.appendChild(grid);
  });
}

function openSettingsModal() {
  resetArmed = false;
  openModal(t('settingsTitle'), (body) => {
    body.innerHTML = `
      <div class="slider-row">
        <div class="slider-label"><span>${t('languageLabel')}</span></div>
        <div class="tool-pills" id="setLangRow"></div>
      </div>
      <div class="slider-row">
        <div class="slider-label"><span>${t('qualityLabel')}</span><strong id="setQualVal">${state.quality.toUpperCase()}</strong></div>
        <div class="tool-pills" id="setQualRow"></div>
      </div>
      <div class="slider-row">
        <div class="slider-label"><span>${t('masterVol')}</span><strong id="mVolTxt">${Math.round(audio.masterVol * 100)}%</strong></div>
        <input id="mVolIn" type="range" min="0" max="100" value="${Math.round(audio.masterVol * 100)}" />
      </div>
      <div class="slider-row">
        <div class="slider-label"><span>${t('musicVol')}</span><strong id="muVolTxt">${Math.round(audio.musicVol * 100)}%</strong></div>
        <input id="muVolIn" type="range" min="0" max="100" value="${Math.round(audio.musicVol * 100)}" />
      </div>
      <div class="slider-row">
        <div class="slider-label"><span>${t('sfxVol')}</span><strong id="sVolTxt">${Math.round(audio.sfxVol * 100)}%</strong></div>
        <input id="sVolIn" type="range" min="0" max="100" value="${Math.round(audio.sfxVol * 100)}" />
      </div>
      <div style="display:flex;gap:10px;flex-wrap:wrap;margin-top:16px;">
        <button class="btn-ghost" id="muteToggleBtn" type="button">${audio.muted ? t('unmuteAudio') : t('muteAudio')}</button>
        <button class="btn-danger" id="resetSaveBtn" type="button">${t('resetSave')}</button>
      </div>
    `;

    const langRow = body.querySelector('#setLangRow');
    [['en', 'English'], ['zh-CN', '简体中文'], ['zh-HK', '香港粵語']].forEach(([code, label]) => {
      const b = document.createElement('button');
      b.type = 'button';
      b.className = `btn-ghost ${state.lang === code ? 'active-toggle' : ''}`;
      b.textContent = label;
      b.addEventListener('click', () => {
        setLanguage(code);
        openSettingsModal();
      });
      langRow.appendChild(b);
    });

    const qualRow = body.querySelector('#setQualRow');
    ['auto', 'low', 'medium', 'high'].forEach((q) => {
      const b = document.createElement('button');
      b.type = 'button';
      b.className = `btn-ghost ${state.quality === q ? 'active-toggle' : ''}`;
      b.textContent = q.toUpperCase();
      b.addEventListener('click', () => {
        state.quality = q;
        if (world) world.setQuality(q);
        persistSave();
        openSettingsModal();
      });
      qualRow.appendChild(b);
    });

    body.querySelector('#mVolIn').addEventListener('input', (e) => {
      const v = Number(e.target.value) / 100;
      audio.setVolumes({ master: v });
      body.querySelector('#mVolTxt').textContent = `${e.target.value}%`;
    });
    body.querySelector('#muVolIn').addEventListener('input', (e) => {
      const v = Number(e.target.value) / 100;
      audio.setVolumes({ music: v });
      body.querySelector('#muVolTxt').textContent = `${e.target.value}%`;
    });
    body.querySelector('#sVolIn').addEventListener('input', (e) => {
      const v = Number(e.target.value) / 100;
      audio.setVolumes({ sfx: v });
      body.querySelector('#sVolTxt').textContent = `${e.target.value}%`;
    });
    body.querySelector('#muteToggleBtn').addEventListener('click', (e) => {
      audio.setMuted(!audio.muted);
      e.target.textContent = audio.muted ? t('unmuteAudio') : t('muteAudio');
    });
    body.querySelector('#resetSaveBtn').addEventListener('click', (e) => {
      if (!resetArmed) {
        resetArmed = true;
        e.target.textContent = t('resetConfirm');
        return;
      }
      try { localStorage.removeItem(SAVE_KEY); } catch (_) {}
      const keepLang = state.lang;
      state = defaultState();
      state.lang = keepLang;
      persistSave();
      closeModal();
      hudTop.classList.add('hidden');
      bottomDock.classList.add('hidden');
      endingScreen.classList.add('hidden');
      titleScreen.classList.remove('hidden');
      updateStaticLabels();
      showToast('Progress Reset');
    });
  });
}

// --- Boot & Event Wiring ---
function init() {
  loadSave();
  world = new World3D($('gameCanvas'), handleHotspotSelect);
  world.setQuality(state.quality);
  world.loadChapter(0, CHAPTERS[0].hotspots.map((h) => h.pos), CHAPTERS[0].art);

  updateStaticLabels();
  preloadChapterArt(0);

  document.querySelectorAll('.lang-pill').forEach((btn) => {
    btn.addEventListener('click', () => {
      audio.unlock();
      audio.playUI('tap');
      setLanguage(btn.dataset.lang);
    });
  });

  $('newGameBtn').addEventListener('click', () => {
    audio.unlock();
    const keepLang = state.lang;
    const keepEndings = state.unlockedEndings;
    state = defaultState();
    state.lang = keepLang;
    state.unlockedEndings = keepEndings;
    enterChapter(0, true);
  });

  $('continueGameBtn').addEventListener('click', () => {
    audio.unlock();
    enterChapter(state.chapterIndex, false);
  });

  $('titleChaptersBtn').addEventListener('click', () => { audio.unlock(); openChaptersModal(); });
  $('titleEndingsBtn').addEventListener('click', () => { audio.unlock(); openEndingsModal(); });
  $('titleSettingsBtn').addEventListener('click', () => { audio.unlock(); openSettingsModal(); });

  $('dossierBtn').addEventListener('click', () => { audio.playUI('tap'); openDossierModal(); });
  $('chaptersBtn').addEventListener('click', () => { audio.playUI('tap'); openChaptersModal(); });
  $('settingsBtn').addEventListener('click', () => { audio.playUI('tap'); openSettingsModal(); });
  $('modalCloseBtn').addEventListener('click', () => { audio.playUI('tap'); closeModal(); });

  $('resonanceBtn').addEventListener('click', toggleResonanceAction);
  $('sonarBtn').addEventListener('click', triggerSonarAction);
  $('cinematicBtn').addEventListener('click', () => showChapterKeyFrame(CHAPTERS[state.chapterIndex]));
  $('mechanicTriggerBtn').addEventListener('click', () => launchChapterMechanic(CHAPTERS[state.chapterIndex]));
  $('nextDialogueBtn').addEventListener('click', advanceDialogue);

  $('endingReturnBtn').addEventListener('click', () => {
    endingScreen.classList.add('hidden');
    hudTop.classList.add('hidden');
    bottomDock.classList.add('hidden');
    titleScreen.classList.remove('hidden');
    updateStaticLabels();
  });
  $('endingCodexBtn').addEventListener('click', () => {
    endingScreen.classList.add('hidden');
    openEndingsModal();
  });

  setInterval(() => {
    if (world) $('fpsBadge').textContent = `${world.fps} FPS (${world.effectiveQuality.toUpperCase()})`;
  }, 1000);

  // QA Telemetry & Automated Verification Hook
  window.__GLASS_HARBOUR_QA__ = {
    getState: () => ({
      lang: state.lang,
      chapterIndex: state.chapterIndex,
      chaptersTotal: CHAPTERS.length,
      endingsTotal: ENDINGS.length,
      unlockedEndings: state.unlockedEndings,
      cluesCount: Object.keys(state.clues).length,
      fps: world ? world.fps : 0,
      quality: world ? world.effectiveQuality : 'none',
      audioUnlocked: audio.unlocked
    }),
    jumpChapter: (i, showKf = false) => enterChapter(i, showKf),
    setLang: (l) => setLanguage(l),
    triggerEnding: (id) => triggerEnding(id),
    inspectHotspot: (i) => handleHotspotSelect(i),
    toggleResonance: () => toggleResonanceAction(),
    sonar: () => triggerSonarAction(),
    closeModal
  };
}

if (document.readyState === 'loading') { window.addEventListener('DOMContentLoaded', init); } else { init(); }
  })();
  </script>
</body>
</html>
