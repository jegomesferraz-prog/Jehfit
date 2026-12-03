# Jehfit
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>FitLog Pro — Desafio de Branco (Avançado Hipertrofia)</title>
  <style>
    /* ==================== VARIÁVEIS DE TEMA E RESET ==================== */
    :root {
      --bg-main: #0f172a;
      --bg-surface: #1e293b;
      --bg-surface-alt: #0b1120;
      --border-color: #334155;
      --text-main: #f8fafc;
      --text-muted: #94a3b8;
      --accent-green: #10b981;
      --accent-amber: #f59e0b;
      --accent-red: #ef4444;
      --accent-violet: #8b5cf6;
      --accent-cyan: #06b6d4;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      background-color: var(--bg-main);
      color: var(--text-main);
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      font-size: 15px;
      line-height: 1.45;
      min-height: 100vh;
      overflow-x: hidden;
    }

    button, input, select {
      font-family: inherit;
      color: inherit;
    }

    button {
      cursor: pointer;
      border: none;
      background: none;
      touch-action: manipulation;
    }

    button:active {
      transform: scale(0.97);
    }

    input[type="number"]::-webkit-inner-spin-button,
    input[type="number"]::-webkit-outer-spin-button {
      -webkit-appearance: none;
      margin: 0;
    }

    input[type="number"] {
      -moz-appearance: textfield;
    }

    /* ==================== CABEÇALHO SUPERIOR ==================== */
    .app-header {
      position: sticky;
      top: 0;
      z-index: 30;
      background-color: rgba(15, 23, 42, 0.96);
      border-bottom: 1px solid var(--border-color);
      padding: 12px 14px 10px;
    }

    .header-inner {
      max-width: 780px;
      margin: 0 auto;
    }

    .header-top-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }

    .brand-title {
      font-size: 1.15rem;
      font-weight: 800;
      letter-spacing: -0.02em;
      color: var(--text-main);
      display: flex;
      align-items: center;
      gap: 6px;
    }

    .brand-badge {
      font-size: 0.65rem;
      font-weight: 800;
      text-transform: uppercase;
      background-color: rgba(16, 185, 129, 0.18);
      color: var(--accent-green);
      border: 1px solid rgba(16, 185, 129, 0.4);
      padding: 2px 6px;
      border-radius: 6px;
    }

    .brand-sub {
      font-size: 0.72rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .session-controls {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-wrap: wrap;
    }

    .session-clock {
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 6px 10px;
      font-variant-numeric: tabular-nums;
      font-weight: 800;
      font-size: 0.92rem;
      color: var(--accent-green);
      min-width: 78px;
      text-align: center;
    }

    .btn-sm {
      padding: 7px 10px;
      border-radius: 9px;
      font-size: 0.76rem;
      font-weight: 700;
      border: 1px solid var(--border-color);
      background-color: var(--bg-surface);
      color: var(--text-main);
      min-height: 34px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 4px;
    }

    .btn-primary {
      background-color: var(--accent-green);
      color: #052e16;
      border-color: var(--accent-green);
      font-weight: 800;
    }

    .btn-amber {
      background-color: var(--accent-amber);
      color: #1c1917;
      border-color: var(--accent-amber);
      font-weight: 800;
    }

    /* ==================== NAVEGAÇÃO PRINCIPAL E DIAS ==================== */
    .main-nav {
      display: flex;
      gap: 8px;
      margin-top: 10px;
    }

    .nav-tab {
      flex: 1;
      padding: 8px 12px;
      border-radius: 10px;
      font-size: 0.82rem;
      font-weight: 800;
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      color: var(--text-muted);
      text-align: center;
    }

    .nav-tab.active {
      background-color: var(--bg-surface);
      border-color: var(--accent-green);
      color: var(--accent-green);
    }

    .days-bar {
      display: grid;
      grid-template-columns: repeat(6, 1fr);
      gap: 5px;
      margin-top: 8px;
    }

    .day-btn {
      padding: 7px 4px;
      border-radius: 9px;
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      color: var(--text-muted);
      font-size: 0.74rem;
      font-weight: 800;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 2px;
    }

    .day-btn.active {
      background-color: rgba(16, 185, 129, 0.16);
      border-color: var(--accent-green);
      color: var(--text-main);
    }

    .day-abd-dot {
      font-size: 0.58rem;
      font-weight: 800;
      color: var(--accent-amber);
      letter-spacing: 0.02em;
    }

    /* ==================== CONTEÚDO PRINCIPAL ==================== */
    .main-container {
      max-width: 780px;
      margin: 0 auto;
      padding: 14px 14px 190px;
    }

    .day-hero {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 13px 14px;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      flex-wrap: wrap;
    }

    .day-hero-title {
      font-size: 1.05rem;
      font-weight: 800;
      color: var(--text-main);
    }

    .day-hero-sub {
      font-size: 0.78rem;
      color: var(--accent-green);
      font-weight: 700;
    }

    .progress-pill {
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      border-radius: 999px;
      padding: 5px 11px;
      font-size: 0.74rem;
      font-weight: 800;
      color: var(--text-muted);
    }

    /* ==================== CARDS DE SEÇÃO E EXERCÍCIOS ==================== */
    .card {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 12px;
    }

    .card-warmup {
      border-left: 4px solid var(--accent-amber);
    }

    .card-abs {
      border-left: 4px solid var(--accent-violet);
    }

    .card-cardio {
      border-left: 4px solid var(--accent-cyan);
    }

    .section-header {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 10px;
    }

    .section-tag {
      font-size: 0.68rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--accent-amber);
      margin-bottom: 3px;
    }

    .section-tag.cyan {
      color: var(--accent-cyan);
    }

    .section-tag.violet {
      color: #a78bfa;
    }

    .section-desc {
      font-size: 0.85rem;
      color: var(--text-main);
    }

    .check-box-btn {
      min-width: 40px;
      height: 40px;
      border-radius: 10px;
      border: 2px solid var(--border-color);
      background-color: var(--bg-surface-alt);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-size: 1.05rem;
      font-weight: 900;
      color: transparent;
      flex-shrink: 0;
    }

    .check-box-btn.checked {
      background-color: var(--accent-green);
      border-color: var(--accent-green);
      color: #052e16;
    }

    /* Exercício individual */
    .ex-header {
      display: flex;
      align-items: flex-start;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 8px;
    }

    .ex-title-wrap {
      flex: 1;
      min-width: 0;
    }

    .ex-badges {
      display: flex;
      flex-wrap: wrap;
      gap: 5px;
      margin-bottom: 5px;
    }

    .tech-badge {
      font-size: 0.66rem;
      font-weight: 800;
      text-transform: uppercase;
      padding: 2px 7px;
      border-radius: 6px;
      background-color: rgba(245, 158, 11, 0.16);
      color: var(--accent-amber);
      border: 1px solid rgba(245, 158, 11, 0.38);
    }

    .tech-badge.sub {
      background-color: rgba(16, 185, 129, 0.16);
      color: var(--accent-green);
      border-color: rgba(16, 185, 129, 0.38);
    }

    .ex-name {
      font-size: 0.98rem;
      font-weight: 800;
      color: var(--text-main);
    }

    .ex-prev-load {
      font-size: 0.72rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .ex-actions-top {
      display: flex;
      align-items: center;
      gap: 6px;
      flex-shrink: 0;
    }

    .btn-rest-pill {
      background-color: rgba(16, 185, 129, 0.14);
      border: 1px solid rgba(16, 185, 129, 0.45);
      color: var(--accent-green);
      font-size: 0.73rem;
      font-weight: 800;
      padding: 6px 9px;
      border-radius: 9px;
      min-height: 34px;
    }

    .btn-swap-icon {
      min-width: 38px;
      height: 34px;
      border-radius: 9px;
      background-color: rgba(139, 92, 246, 0.18);
      border: 1px solid rgba(139, 92, 246, 0.5);
      color: #ddd6fe;
      font-size: 1rem;
      font-weight: 900;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0 8px;
    }

    .ex-instruction {
      background-color: var(--bg-surface-alt);
      border: 1px solid rgba(51, 65, 85, 0.8);
      border-radius: 10px;
      padding: 8px 10px;
      font-size: 0.8rem;
      color: #cbd5e1;
      margin-bottom: 10px;
    }

    /* Lista de séries */
    .sets-list {
      display: flex;
      flex-direction: column;
      gap: 7px;
    }

    .set-row {
      display: grid;
      grid-template-columns: 32px 1fr 72px 106px 40px;
      align-items: center;
      gap: 6px;
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 7px 8px;
    }

    .set-row.done {
      border-color: rgba(16, 185, 129, 0.55);
      background-color: rgba(16, 185, 129, 0.08);
    }

    @media (max-width: 520px) {
      .set-row {
        grid-template-columns: 28px 1fr 64px 40px;
        grid-template-areas:
          "num weight reps chk"
          "num type type chk";
        row-gap: 6px;
      }
      .set-num { grid-area: num; }
      .weight-group { grid-area: weight; }
      .reps-group { grid-area: reps; }
      .type-select { grid-area: type; width: 100%; }
      .set-chk { grid-area: chk; justify-self: end; }
    }

    .set-num {
      font-size: 0.76rem;
      font-weight: 800;
      color: var(--text-muted);
      text-align: center;
    }

    .weight-group {
      display: flex;
      align-items: center;
      gap: 4px;
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: 8px;
      padding: 3px 4px;
    }

    .step-btn {
      min-width: 30px;
      height: 30px;
      border-radius: 6px;
      background-color: var(--bg-surface-alt);
      color: var(--text-main);
      font-size: 0.72rem;
      font-weight: 800;
    }

    .num-input {
      width: 100%;
      min-width: 38px;
      background: transparent;
      border: none;
      text-align: center;
      font-size: 0.86rem;
      font-weight: 800;
      color: var(--text-main);
    }

    .unit-label {
      font-size: 0.68rem;
      color: var(--text-muted);
      padding-right: 3px;
      font-weight: 700;
    }

    .reps-group {
      display: flex;
      align-items: center;
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: 8px;
      padding: 3px 5px;
      height: 38px;
    }

    .type-select {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: 8px;
      padding: 7px 6px;
      font-size: 0.74rem;
      font-weight: 700;
      color: var(--text-main);
      height: 38px;
    }

    .ex-footer-btns {
      display: flex;
      gap: 8px;
      margin-top: 10px;
      flex-wrap: wrap;
    }

    /* Bloco de Abdominais */
    .abs-list {
      margin: 10px 0;
      padding-left: 18px;
      font-size: 0.82rem;
      color: #e2e8f0;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .abs-controls {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 10px;
    }

    .abs-timer-readout {
      font-size: 1.05rem;
      font-weight: 900;
      font-variant-numeric: tabular-nums;
      color: #c4b5fd;
    }

    /* Cardio alternância */
    .cardio-toggle-row {
      display: flex;
      gap: 6px;
      margin-top: 10px;
    }

    .cardio-mode-btn {
      flex: 1;
      padding: 7px 8px;
      border-radius: 8px;
      border: 1px solid var(--border-color);
      background-color: var(--bg-surface-alt);
      font-size: 0.74rem;
      font-weight: 700;
      color: var(--text-muted);
    }

    .cardio-mode-btn.active {
      border-color: var(--accent-cyan);
      color: var(--accent-cyan);
      background-color: rgba(6, 182, 212, 0.14);
    }

    /* ==================== HISTÓRICO E BANNER DE RESUMO ==================== */
    .summary-banner {
      background-color: rgba(16, 185, 129, 0.16);
      border: 1px solid var(--accent-green);
      border-radius: 14px;
      padding: 13px 14px;
      margin-bottom: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
    }

    .history-card {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: 14px;
      padding: 14px;
      margin-bottom: 10px;
    }

    .history-stats {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 8px;
      margin-top: 10px;
    }

    .stat-box {
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 8px;
      text-align: center;
    }

    .stat-val {
      font-size: 0.92rem;
      font-weight: 800;
      color: var(--accent-green);
    }

    .stat-lbl {
      font-size: 0.68rem;
      color: var(--text-muted);
    }

    .prev-loads-box {
      margin-top: 10px;
      padding-top: 10px;
      border-top: 1px solid var(--border-color);
      display: flex;
      flex-direction: column;
      gap: 4px;
      font-size: 0.78rem;
      color: #cbd5e1;
    }

    /* ==================== MODAL DE SUBSTITUIÇÃO (⇄) ==================== */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      z-index: 60;
      background-color: rgba(2, 6, 23, 0.84);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 14px;
    }

    .modal-backdrop.open {
      display: flex;
    }

    .modal-sheet {
      width: 100%;
      max-width: 540px;
      max-height: 86vh;
      overflow-y: auto;
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: 16px;
      padding: 16px;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.65);
    }

    .modal-top {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      margin-bottom: 10px;
    }

    .modal-title {
      font-size: 1rem;
      font-weight: 800;
      color: var(--text-main);
    }

    .modal-current {
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-bottom: 12px;
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 8px 10px;
    }

    .swap-section-label {
      font-size: 0.7rem;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.04em;
      color: var(--accent-amber);
      margin: 10px 0 6px;
    }

    .swap-options-grid {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .swap-option-btn {
      width: 100%;
      text-align: left;
      padding: 10px 12px;
      border-radius: 10px;
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      font-size: 0.84rem;
      font-weight: 700;
    }

    .swap-option-btn:hover {
      border-color: var(--accent-green);
    }

    .opt-tag {
      font-size: 0.65rem;
      font-weight: 800;
      padding: 2px 7px;
      border-radius: 999px;
      background-color: rgba(16, 185, 129, 0.16);
      color: var(--accent-green);
      border: 1px solid rgba(16, 185, 129, 0.4);
      flex-shrink: 0;
    }

    .opt-tag.opt2 {
      background-color: rgba(148, 163, 184, 0.16);
      color: #cbd5e1;
      border-color: rgba(148, 163, 184, 0.35);
    }

    .custom-swap-row {
      display: flex;
      gap: 6px;
      margin-top: 6px;
    }

    .custom-swap-input {
      flex: 1;
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      border-radius: 9px;
      padding: 8px 10px;
      font-size: 0.84rem;
      color: var(--text-main);
    }

    /* ==================== BARRA INFERIOR FIXA DE DESCANSO ==================== */
    .rest-footer {
      position: fixed;
      bottom: 0;
      left: 0;
      right: 0;
      z-index: 40;
      background-color: rgba(15, 23, 42, 0.98);
      border-top: 2px solid var(--border-color);
      padding: 10px 12px 12px;
      transition: background-color 0.2s ease, border-color 0.2s ease;
    }

    @keyframes flashAlert {
      0%, 100% {
        background-color: rgba(16, 185, 129, 0.28);
        border-top-color: var(--accent-green);
      }
      50% {
        background-color: rgba(245, 158, 11, 0.32);
        border-top-color: var(--accent-amber);
      }
    }

    .rest-footer.alert-flash {
      animation: flashAlert 0.7s infinite;
    }

    .rest-inner {
      max-width: 780px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .rest-top-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
      flex-wrap: wrap;
    }

    .rest-display-wrap {
      display: flex;
      align-items: center;
      gap: 10px;
      min-width: 0;
    }

    .rest-clock {
      background-color: var(--bg-surface-alt);
      border: 1px solid var(--border-color);
      border-radius: 10px;
      padding: 6px 12px;
      font-size: 1.25rem;
      font-weight: 900;
      font-variant-numeric: tabular-nums;
      color: var(--text-main);
      min-width: 84px;
      text-align: center;
    }

    .rest-footer.alert-flash .rest-clock {
      background-color: var(--accent-green);
      color: #052e16;
      border-color: var(--accent-green);
    }

    .rest-meta {
      min-width: 0;
    }

    .rest-status-text {
      font-size: 0.76rem;
      font-weight: 700;
      color: var(--text-muted);
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    .auto-label {
      display: inline-flex;
      align-items: center;
      gap: 5px;
      font-size: 0.72rem;
      font-weight: 700;
      color: #cbd5e1;
      margin-top: 2px;
      cursor: pointer;
    }

    .audio-controls {
      display: flex;
      align-items: center;
      gap: 5px;
      flex-shrink: 0;
    }

    .rest-presets-row {
      display: grid;
      grid-template-columns: repeat(7, 1fr);
      gap: 4px;
    }

    .preset-btn {
      background-color: var(--bg-surface);
      border: 1px solid var(--border-color);
      border-radius: 8px;
      padding: 7px 2px;
      font-size: 0.72rem;
      font-weight: 800;
      color: var(--text-main);
      text-align: center;
    }

    .preset-btn.selected {
      border-color: var(--accent-green);
      color: var(--accent-green);
      background-color: rgba(16, 185, 129, 0.14);
    }

    .rest-actions-row {
      display: grid;
      grid-template-columns: 1.3fr 1fr 1fr;
      gap: 6px;
    }
  </style>
</head>
<body>
  <!-- Elemento HTML5 Audio nativo alimentado por WAV sintetizado em memória -->
  <audio id="nativeBeepAudio" preload="auto" playsinline></audio>

  <!-- Cabeçalho já visível imediatamente antes da execução do JS -->
  <header class="app-header">
    <div class="header-inner">
      <div class="header-top-row">
        <div>
          <div class="brand-title">
            FitLog Pro <span class="brand-badge">Desafio de Branco</span>
          </div>
          <div class="brand-sub">Avançado Hipertrofia • Cargas, Séries &amp; Tempo</div>
        </div>

        <div class="session-controls">
          <div id="sessionClock" class="session-clock">00:00:00</div>
          <button type="button" id="btnSessionToggle" data-action="toggle-session" class="btn-sm btn-primary">Iniciar</button>
          <button type="button" data-action="reset-session" class="btn-sm">Zerar</button>
          <button type="button" data-action="finish-workout" class="btn-sm btn-amber">Finalizar Treino</button>
        </div>
      </div>

      <nav class="main-nav" aria-label="Navegação principal">
        <button type="button" id="tabWorkout" data-action="switch-tab" data-tab="workout" class="nav-tab active">Treino</button>
        <button type="button" id="tabHistory" data-action="switch-tab" data-tab="history" class="nav-tab">Histórico &amp; Evolução (<span id="historyCount">0</span>)</button>
      </nav>

      <div id="daysBar" class="days-bar" aria-label="Dias da semana">
        <button type="button" data-action="select-day" data-day="segunda" class="day-btn active">SEG</button>
        <button type="button" data-action="select-day" data-day="terca" class="day-btn">TER<span class="day-abd-dot">+ABD</span></button>
        <button type="button" data-action="select-day" data-day="quarta" class="day-btn">QUA</button>
        <button type="button" data-action="select-day" data-day="quinta" class="day-btn">QUI<span class="day-abd-dot">+ABD</span></button>
        <button type="button" data-action="select-day" data-day="sexta" class="day-btn">SEX</button>
        <button type="button" data-action="select-day" data-day="sabado" class="day-btn">SÁB</button>
      </div>
    </div>
  </header>

  <!-- Área principal preenchida imediatamente com conteúdo inicial visível -->
  <main id="mainContent" class="main-container">
    <div class="day-hero">
      <div>
        <div class="day-hero-title">Segunda-feira — Ênfase em Quadríceps</div>
        <div class="day-hero-sub">Desafio de Branco • Avançado Hipertrofia</div>
      </div>
      <div class="progress-pill">Carregando séries...</div>
    </div>
  </main>

  <!-- Modal de Substituição de Exercícios (⇄) -->
  <div id="swapModalBackdrop" class="modal-backdrop" role="dialog" aria-modal="true" aria-labelledby="swapModalTitle">
    <div id="swapModalContent" class="modal-sheet"></div>
  </div>

  <!-- Barra fixa inferior de timer de descanso -->
  <footer id="restFooter" class="rest-footer">
    <div class="rest-inner">
      <div class="rest-top-row">
        <div class="rest-display-wrap">
          <div id="restClock" class="rest-clock">01:30</div>
          <div class="rest-meta">
            <div id="restStatusText" class="rest-status-text">Descanso pronto (90s)</div>
            <label class="auto-label">
              <input type="checkbox" id="chkAutoRest" data-action="toggle-auto-rest" checked />
              Auto-timer ao concluir série
            </label>
          </div>
        </div>

        <div class="audio-controls">
          <button type="button" data-action="test-sound" class="btn-sm btn-amber">🔊 Testar Som</button>
          <button type="button" id="btnSoundToggle" data-action="toggle-sound" class="btn-sm btn-primary">🔊 Som Ativo</button>
        </div>
      </div>

      <div class="rest-presets-row" id="restPresetsRow">
        <button type="button" data-action="set-rest" data-sec="15" class="preset-btn">15s</button>
        <button type="button" data-action="set-rest" data-sec="30" class="preset-btn">30s</button>
        <button type="button" data-action="set-rest" data-sec="40" class="preset-btn">40s</button>
        <button type="button" data-action="set-rest" data-sec="45" class="preset-btn">45s</button>
        <button type="button" data-action="set-rest" data-sec="60" class="preset-btn">60s</button>
        <button type="button" data-action="set-rest" data-sec="90" class="preset-btn selected">90s</button>
        <button type="button" data-action="set-rest" data-sec="120" class="preset-btn">120s</button>
      </div>

      <div class="rest-actions-row">
        <button type="button" id="btnRestToggle" data-action="toggle-rest" class="btn-sm btn-primary">Iniciar Descanso</button>
        <button type="button" data-action="add-rest" data-sec="15" class="btn-sm">+15s</button>
        <button type="button" data-action="reset-rest" class="btn-sm">Resetar</button>
      </div>
    </div>
  </footer>

  <script>
    (function () {
      'use strict';

      /* ==================== ARMAZENAMENTO SEGURO (LOCALSTORAGE + MEMÓRIA) ==================== */
      var memoryStore = {};

      function safeGetItem(key) {
        try {
          if (window.localStorage) {
            var val = window.localStorage.getItem(key);
            if (val !== null) {
              memoryStore[key] = val;
              return val;
            }
          }
        } catch (e) {
          /* Fallback em memória */
        }
        return Object.prototype.hasOwnProperty.call(memoryStore, key) ? memoryStore[key] : null;
      }

      function safeSetItem(key, value) {
        memoryStore[key] = value;
        try {
          if (window.localStorage) {
            window.localStorage.setItem(key, value);
          }
        } catch (e) {
          /* Fallback em memória */
        }
      }

      function loadJSON(key, fallback) {
        var raw = safeGetItem(key);
        if (!raw) return fallback;
        try {
          return JSON.parse(raw);
        } catch (e) {
          return fallback;
        }
      }

      function saveJSON(key, obj) {
        try {
          safeSetItem(key, JSON.stringify(obj));
        } catch (e) {
          /* Ignora falha de escrita */
        }
      }

      var STORAGE_KEYS = {
        WORKOUTS: 'fitlog_pro_branco_workouts_v4',
        HISTORY: 'fitlog_pro_branco_history_v4',
        SETTINGS: 'fitlog_pro_branco_settings_v4'
      };

      /* ==================== MOTOR DE ÁUDIO HÍBRIDO (WAV DATA URI + WEB AUDIO API) ==================== */
      var wavDataUriCache = null;
      var audioUnlocked = false;

      function buildFourBeepWavDataUri() {
        if (wavDataUriCache) return wavDataUriCache;
        try {
          var sampleRate = 22050;
          var durationSec = 0.88;
          var numSamples = Math.floor(sampleRate * durationSec);
          var dataSize = numSamples * 2; // 16-bit mono
          var buffer = new ArrayBuffer(44 + dataSize);
          var view = new DataView(buffer);

          function writeStr(offset, str) {
            for (var i = 0; i < str.length; i++) {
              view.setUint8(offset + i, str.charCodeAt(i));
            }
          }

          writeStr(0, 'RIFF');
          view.setUint32(4, 36 + dataSize, true);
          writeStr(8, 'WAVE');
          writeStr(12, 'fmt ');
          view.setUint32(16, 16, true); // PCM
          view.setUint16(20, 1, true);  // Linear PCM
          view.setUint16(22, 1, true);  // Mono
          view.setUint32(24, sampleRate, true);
          view.setUint32(28, sampleRate * 2, true);
          view.setUint16(32, 2, true);
          view.setUint16(34, 16, true);
          writeStr(36, 'data');
          view.setUint32(40, dataSize, true);

          // 4 bipes nítidos ascendentes (980Hz, 1100Hz, 1220Hz, 1360Hz)
          var notes = [
            { start: 0.00, end: 0.13, freq: 980 },
            { start: 0.18, end: 0.31, freq: 1100 },
            { start: 0.36, end: 0.49, freq: 1220 },
            { start: 0.54, end: 0.84, freq: 1360 }
          ];

          for (var s = 0; s < numSamples; s++) {
            var t = s / sampleRate;
            var sampleVal = 0;

            for (var n = 0; n < notes.length; n++) {
              var note = notes[n];
              if (t >= note.start && t <= note.end) {
                var localT = t - note.start;
                var noteLen = note.end - note.start;
                var env = 1.0;
                if (localT < 0.01) env = localT / 0.01;
                else if (localT > noteLen - 0.025) env = Math.max(0, (noteLen - localT) / 0.025);

                // Combinação fundamental + harmônico suave para máxima clareza em alto-falantes de celular
                var wave = Math.sin(2 * Math.PI * note.freq * t) * 0.72 +
                           Math.sin(2 * Math.PI * (note.freq * 2) * t) * 0.25;
                sampleVal = wave * env * 0.95;
                break;
              }
            }

            var intSample = Math.max(-32767, Math.min(32767, Math.round(sampleVal * 32767)));
            view.setInt16(44 + s * 2, intSample, true);
          }

          var bytes = new Uint8Array(buffer);
          var binary = '';
          var chunk = 8192;
          for (var offset = 0; offset < bytes.length; offset += chunk) {
            binary += String.fromCharCode.apply(null, bytes.subarray(offset, offset + chunk));
          }
          wavDataUriCache = 'data:audio/wav;base64,' + window.btoa(binary);
          return wavDataUriCache;
        } catch (e) {
          return '';
        }
      }

      function initNativeAudioElement() {
        var el = document.getElementById('nativeBeepAudio');
        if (!el) return null;
        if (!el.src) {
          var uri = buildFourBeepWavDataUri();
          if (uri) el.src = uri;
        }
        el.volume = 1.0;
        return el;
      }

      function unlockHybridAudio() {
        try {
          var AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (AudioCtx) {
            if (!state.audioCtx) {
              state.audioCtx = new AudioCtx();
            }
            if (state.audioCtx.state === 'suspended') {
              state.audioCtx.resume();
            }
            // Pulso inaudível para acordar o AudioContext no iOS/Android
            var buf = state.audioCtx.createBuffer(1, 1, 22050);
            var src = state.audioCtx.createBufferSource();
            src.buffer = buf;
            src.connect(state.audioCtx.destination);
            src.start(0);
          }
        } catch (e) {
          /* Ignora */
        }

        if (!audioUnlocked) {
          try {
            var audioEl = initNativeAudioElement();
            if (audioEl) {
              audioEl.muted = true;
              var p = audioEl.play();
              if (p && typeof p.then === 'function') {
                p.then(function () {
                  audioEl.pause();
                  audioEl.currentTime = 0;
                  audioEl.muted = false;
                  audioUnlocked = true;
                }).catch(function () {
                  audioEl.muted = false;
                });
              } else {
                audioEl.pause();
                audioEl.currentTime = 0;
                audioEl.muted = false;
                audioUnlocked = true;
              }
            }
          } catch (e) {
            /* Ignora */
          }
        }
      }

      function playWebAudioFallback() {
        try {
          var AudioCtx = window.AudioContext || window.webkitAudioContext;
          if (!AudioCtx) return;
          if (!state.audioCtx) state.audioCtx = new AudioCtx();
          if (state.audioCtx.state === 'suspended') state.audioCtx.resume();

          var ctx = state.audioCtx;
          var freqs = [980, 1100, 1220, 1360];
          for (var i = 0; i < freqs.length; i++) {
            var start = ctx.currentTime + i * 0.18;
            var dur = i === 3 ? 0.28 : 0.13;
            var osc = ctx.createOscillator();
            var gain = ctx.createGain();

            osc.type = 'square';
            osc.frequency.setValueAtTime(freqs[i], start);

            gain.gain.setValueAtTime(0.001, start);
            gain.gain.exponentialRampToValueAtTime(0.32, start + 0.015);
            gain.gain.exponentialRampToValueAtTime(0.001, start + dur);

            osc.connect(gain);
            gain.connect(ctx.destination);
            osc.start(start);
            osc.stop(start + dur + 0.02);
          }
        } catch (e) {
          /* Ignora */
        }
      }

      function playHybridAlertSound(force) {
        if (!state.soundOn && !force) return;

        // 1. Toca o elemento HTML5 <audio> nativo com WAV em memória
        try {
          var audioEl = initNativeAudioElement();
          if (audioEl) {
            audioEl.muted = false;
            audioEl.volume = 1.0;
            audioEl.currentTime = 0;
            var playPromise = audioEl.play();
            if (playPromise && typeof playPromise.catch === 'function') {
              playPromise.catch(function () {
                playWebAudioFallback();
              });
            }
          }
        } catch (e) {
          /* Fallback abaixo */
        }

        // 2. Reforço paralelo via Web Audio API
        playWebAudioFallback();

        // 3. Vibração tátil em dispositivos móveis compatíveis
        try {
          if (navigator.vibrate) {
            navigator.vibrate([200, 90, 200, 90, 300]);
          }
        } catch (e) {
          /* Ignora */
        }
      }

      /* ==================== TABELAS OFICIAIS DE SUBSTITUIÇÃO ==================== */
      var OFFICIAL_SWAPS = [
        // Superiores
        { keys: ['crucifixo cross', 'crucifixo no cross'], opt1: 'Crucifixo 45 Halter', opt2: 'Voador Peitoral' },
        { keys: ['supino cross'], opt1: 'Supino Halter', opt2: 'Supino Barra' },
        { keys: ['voador peitoral'], opt1: 'Crucifixo Halter', opt2: 'Supino Reto Cross' },
        { keys: ['supino reto'], opt1: 'Supino Reto Halter', opt2: 'Supino Reto Cross' },
        { keys: ['supino 45'], opt1: 'Supino 45 Halter', opt2: 'Crucifixo Cross' },
        { keys: ['remada baixa c/ rotacao no cross', 'remada baixa com rotacao no cross', 'remada baixa c/ rotação no cross'], opt1: 'Remada c/ Rotação Halter', opt2: null },
        { keys: ['remada aberta barra', 'remada aberta com remada alta', 'remada aberta'], opt1: 'Puxada Aberta Cross', opt2: 'Pull Down' },
        { keys: ['puxada aberta'], opt1: 'Pull Down', opt2: 'Puxada Alta na Corda no Cross' },
        { keys: ['puxada alta na corda no cross', 'pull down', 'puxada fechada'], opt1: 'Remada Fechada Máquina', opt2: 'Remada Fechada Halter' },
        { keys: ['voador dorsal', 'crucifixo invertido no banco', 'crucifixo invertido'], opt1: 'Crucifixo Invertido Cross', opt2: 'Crucifixo Invertido Halter' },
        { keys: ['biceps direto cross', 'bíceps direto cross', 'biceps direto na barra', 'bíceps direto na barra', 'biceps no cross', 'bíceps no cross'], opt1: 'Bíceps Direto Barra', opt2: 'Bíceps Direto Halter' },
        { keys: ['triceps corda cross', 'tríceps corda cross'], opt1: 'Tríceps Francês', opt2: 'Tríceps Mergulho' },
        { keys: ['triceps testa cross', 'tríceps testa cross'], opt1: 'Tríceps Testa Banco', opt2: 'Tríceps Mergulho' },
        { keys: ['triceps direto cross', 'tríceps direto cross', 'triceps barra + mergulho', 'tríceps barra + mergulho', 'triceps barra', 'tríceps barra'], opt1: 'Tríceps Testa Banco', opt2: 'Tríceps Coice Halter' },
        { keys: ['elevacao frontal cross', 'elevação frontal cross'], opt1: 'Elevação Frontal Barra/Halter', opt2: 'Desenvolvimento Aberto Barra' },

        // Inferiores
        { keys: ['leg horizontal'], opt1: 'Leg 90', opt2: 'Agachamento Smith' },
        { keys: ['leg 90'], opt1: 'Leg Horizontal', opt2: 'Agachamento Smith' },
        { keys: ['cadeira flexora'], opt1: 'Mesa Flexora', opt2: 'Stiff' },
        { keys: ['mesa flexora'], opt1: 'Cadeira Flexora', opt2: 'Stiff' },
        { keys: ['flexora em pe maquina', 'flexora em pé máquina', 'flexora em pe', 'flexora em pé'], opt1: 'Flexora em Pé Caneleira', opt2: 'Mesa Flexora' },
        { keys: ['hack', 'agachamento taca', 'agachamento taça'], opt1: 'Agachamento Smith', opt2: 'Agachamento Livre' },
        { keys: ['agachamento livre'], opt1: 'Agachamento Smith', opt2: 'Hack' },
        { keys: ['agachamento smith'], opt1: 'Agachamento Livre', opt2: 'Hack' },
        { keys: ['cadeira abdutora', 'cadeira abdutora tronco inclinado'], opt1: 'Abdução Polia', opt2: 'Abdução Caneleira' },
        { keys: ['gluteo 90 caneleira', 'glúteo 90 caneleira', 'gluteo coice + 90 + bulgaro', 'glúteo coice + 90 + búlgaro', 'gluteo coice', 'glúteo coice'], opt1: 'Glúteo Coice Polia', opt2: 'Elevação Pélvica' },
        { keys: ['cadeira adutora'], opt1: 'Adução na Caneleira', opt2: 'Sumô' },
        { keys: ['leg 45'], opt1: 'Leg Horizontal', opt2: 'Hack' },
        { keys: ['sissy'], opt1: 'Agachamento Livre', opt2: null },
        { keys: ['gluteo coice caneleira', 'glúteo coice caneleira'], opt1: 'Glúteo Coice Cross', opt2: 'Elevação Pélvica' },
        { keys: ['gluteo estendido caneleira', 'glúteo estendido caneleira', 'gluteo estendido na polia + abducao', 'glúteo estendido na polia + abdução', 'gluteo estendido', 'glúteo estendido'], opt1: 'Glúteo Estendido Cross', opt2: 'Elevação Pélvica' },
        { keys: ['gluteo cachorrinho caneleira', 'glúteo cachorrinho caneleira'], opt1: 'Cadeira Abdutora', opt2: 'Abdução Cross' },
        { keys: ['gluteo estendido lateral caneleira', 'glúteo estendido lateral caneleira'], opt1: 'Abdução Cross', opt2: 'Cadeira Abdutora' },
        { keys: ['elevacao pelvica maquina', 'elevação pélvica máquina'], opt1: 'Elevação Pélvica Livre', opt2: null },
        { keys: ['pendulo', 'pêndulo'], opt1: 'Hack', opt2: 'Smith / Smith Calcanhar Elevado' },
        { keys: ['flexao de quadril em pe caneleira', 'flexão de quadril em pé caneleira'], opt1: 'Flexão de Quadril Elástico', opt2: 'Flexão de Quadril Cross' },
        { keys: ['terra sumo', 'terra sumô', 'elevacao pelvica', 'elevação pélvica'], opt1: 'Agachamento Sumô Belt', opt2: 'Agachamento Sumô Smith' }
      ];

      function normalizeText(str) {
        return String(str || '')
          .toLowerCase()
          .normalize('NFD')
          .replace(/[\u0300-\u036f]/g, '')
          .trim();
      }

      function findOfficialSwap(ex) {
        var candidates = [normalizeText(ex.name), normalizeText(ex.originalName), normalizeText(ex.replacedFrom)];
        for (var c = 0; c < candidates.length; c++) {
          var cand = candidates[c];
          if (!cand) continue;
          for (var i = 0; i < OFFICIAL_SWAPS.length; i++) {
            var entry = OFFICIAL_SWAPS[i];
            for (var k = 0; k < entry.keys.length; k++) {
              var keyNorm = normalizeText(entry.keys[k]);
              if (cand === keyNorm || cand.indexOf(keyNorm) !== -1) {
                return entry;
              }
            }
          }
        }
        return null;
      }

      /* ==================== DADOS COMPLETOS DO TREINO ==================== */
      var ABDOMINAIS_TEMPLATE = {
        roundsTotal: 4,
        roundsDone: 0,
        exercises: [
          '1. Abdominal alternado puxando as pernas e braços (30 seg - 15s cada lado)',
          '2. Abdominal supra completo (30 seg)',
          '3. Abdominal climber (30 seg)',
          '4. Abdominal alternado e supra (30 seg)'
        ]
      };

      function cloneObj(o) {
        return JSON.parse(JSON.stringify(o));
      }

      var INITIAL_WORKOUTS = [
        {
          id: 'segunda',
          short: 'SEG',
          dayName: 'Segunda-feira',
          focus: 'Ênfase em Quadríceps',
          warmup: {
            text: 'Mobilidade de quadríceps + 3x15 com carga moderada na cadeira extensora.',
            done: false
          },
          hasAbd: false,
          cardio: {
            protocol: '15 min de escada em velocidade moderada (vel. 8) + 5 min de HIIT na escada (40s vel. 13 e 20s vel. 6) OU 20 min de transport com carga moderada/alta.',
            collective: 'Aula Coletiva: Jump ou Spinning (conforme disponibilidade da academia).',
            mode: 'protocol',
            done: false
          },
          exercises: [
            {
              id: 'seg-1',
              originalName: 'Agachamento livre',
              name: 'Agachamento livre',
              tag: 'Progressão de Carga',
              replacedFrom: '',
              rest: 120,
              execution: '1x 10 reps + 1x 8 reps + 2x 6 reps + 10seg de isometria final livre (em cada série)',
              sets: [
                { weight: 40, reps: 10, type: 'Normal', done: false },
                { weight: 50, reps: 8, type: 'Normal', done: false },
                { weight: 60, reps: 6, type: 'Normal', done: false },
                { weight: 60, reps: 6, type: 'Normal', done: false }
              ]
            },
            {
              id: 'seg-2',
              originalName: 'Agachamento taça',
              name: 'Agachamento taça',
              tag: 'Substituição: Hack',
              replacedFrom: 'Hack',
              rest: 90,
              execution: '5 repetições lentas + 5 repetições diretas + 10 curtas finais',
              sets: [
                { weight: 20, reps: 20, type: 'Normal', done: false },
                { weight: 20, reps: 20, type: 'Normal', done: false },
                { weight: 20, reps: 20, type: 'Normal', done: false }
              ]
            },
            {
              id: 'seg-3',
              originalName: 'Leg 45',
              name: 'Leg 45',
              tag: 'Cluster',
              replacedFrom: '',
              rest: 120,
              execution: '2x 6 reps bombeando 2 curtas embaixo + 6 reps direto + 1x CLUSTER 6+6+6 (descanso de 20seg)',
              sets: [
                { weight: 140, reps: 12, type: 'Normal', done: false },
                { weight: 140, reps: 12, type: 'Normal', done: false },
                { weight: 140, reps: 18, type: 'Cluster', done: false }
              ]
            },
            {
              id: 'seg-4',
              originalName: 'Leg 90',
              name: 'Leg 90',
              tag: '',
              replacedFrom: '',
              rest: 120,
              execution: '6 repetições tirando da inércia + 6 repetições direto',
              sets: [
                { weight: 100, reps: 12, type: 'Normal', done: false },
                { weight: 100, reps: 12, type: 'Normal', done: false }
              ]
            },
            {
              id: 'seg-5',
              originalName: 'Cadeira extensora',
              name: 'Cadeira extensora',
              tag: '',
              replacedFrom: '',
              rest: 90,
              execution: '6 repetições progressivas + 6 repetições direto',
              sets: [
                { weight: 45, reps: 12, type: 'Normal', done: false },
                { weight: 50, reps: 12, type: 'Normal', done: false },
                { weight: 55, reps: 12, type: 'Normal', done: false }
              ]
            },
            {
              id: 'seg-6',
              originalName: 'Panturrilha',
              name: 'Panturrilha',
              tag: '',
              replacedFrom: '',
              rest: 60,
              execution: '6 repetições subindo em 2t + 8 repetições direto',
              sets: [
                { weight: 40, reps: 14, type: 'Normal', done: false },
                { weight: 40, reps: 14, type: 'Normal', done: false },
                { weight: 40, reps: 14, type: 'Normal', done: false }
              ]
            }
          ]
        },
        {
          id: 'terca',
          short: 'TER',
          dayName: 'Terça-feira',
          focus: 'Costas, Bíceps e Posterior de Ombro',
          warmup: {
            text: 'Mobilidade de superior + 3x15 na puxada aberta no gráviton.',
            done: false
          },
          hasAbd: true,
          abd: cloneObj(ABDOMINAIS_TEMPLATE),
          cardio: {
            protocol: '3 min caminhada na esteira (vel. 5) + 2 min trote (vel. 9) + 15 min HIIT na esteira: correr 30s e parar 30s (vel. mínima 12).',
            collective: 'Aula Coletiva: Jump ou Spinning (conforme disponibilidade da academia).',
            mode: 'protocol',
            done: false
          },
          exercises: [
            {
              id: 'ter-1',
              originalName: 'Puxada aberta',
              name: 'Puxada aberta',
              tag: 'Progressão de Carga',
              replacedFrom: '',
              rest: 90,
              execution: '1x 10 repetições + 1x 8 repetições + 2x 6 repetições',
              sets: [
                { weight: 35, reps: 10, type: 'Normal', done: false },
                { weight: 40, reps: 8, type: 'Normal', done: false },
                { weight: 45, reps: 6, type: 'Normal', done: false },
                { weight: 45, reps: 6, type: 'Normal', done: false }
              ]
            },
            {
              id: 'ter-2',
              originalName: 'Puxada fechada',
              name: 'Puxada fechada',
              tag: 'Drop Set',
              replacedFrom: '',
              rest: 60,
              execution: '2x 12 reps parando 2seg embaixo a cada rep + 1x DROP SET 6/8/10',
              sets: [
                { weight: 40, reps: 12, type: 'Normal', done: false },
                { weight: 40, reps: 12, type: 'Normal', done: false },
                { weight: 45, reps: 24, type: 'Drop-set', done: false }
              ]
            },
            {
              id: 'ter-3',
              originalName: 'Pull down + Remada aberta',
              name: 'Pull down + Remada aberta',
              tag: 'Bi/Tri-Set',
              replacedFrom: '',
              rest: 90,
              execution: '1x12, 1x10, 1x8 no Pull down + 12 repetições na remada aberta',
              sets: [
                { weight: 25, reps: 12, type: 'Bi/Tri-Set', done: false },
                { weight: 30, reps: 10, type: 'Bi/Tri-Set', done: false },
                { weight: 35, reps: 8, type: 'Bi/Tri-Set', done: false }
              ]
            },
            {
              id: 'ter-4',
              originalName: 'Crucifixo invertido no banco + Bíceps com rotação',
              name: 'Crucifixo invertido no banco + Bíceps com rotação',
              tag: 'Conjugado',
              replacedFrom: '',
              rest: 90,
              execution: '12 repetições crucifixo + 8 repetições bíceps com rotação',
              sets: [
                { weight: 8, reps: 12, type: 'Normal', done: false },
                { weight: 8, reps: 12, type: 'Normal', done: false },
                { weight: 8, reps: 12, type: 'Normal', done: false }
              ]
            },
            {
              id: 'ter-5',
              originalName: 'Bíceps no cross',
              name: 'Bíceps no cross',
              tag: 'Cluster',
              replacedFrom: '',
              rest: 15,
              execution: '6 repetições + 4 repetições + 4 repetições (cluster)',
              sets: [
                { weight: 20, reps: 14, type: 'Cluster', done: false },
                { weight: 20, reps: 14, type: 'Cluster', done: false }
              ]
            },
            {
              id: 'ter-6',
              originalName: 'Bíceps direto na barra',
              name: 'Bíceps direto na barra',
              tag: '',
              replacedFrom: '',
              rest: 60,
              execution: '6 repetições parando 2seg em cima + 6 repetições direto',
              sets: [
                { weight: 15, reps: 12, type: 'Normal', done: false },
                { weight: 15, reps: 12, type: 'Normal', done: false }
              ]
            }
          ]
        },
        {
          id: 'quarta',
          short: 'QUA',
          dayName: 'Quarta-feira',
          focus: 'Ênfase em Glúteo e Posterior',
          warmup: {
            text: 'Mobilidade de glúteo + 2x12 pré-ativação passada lateral com mini band + 2x10-12 carga moderada na elevação pélvica.',
            done: false
          },
          hasAbd: false,
          cardio: {
            protocol: '10 min caminhada na esteira inclinada (inclinação 3-4) + 10 min escada velocidade moderada (vel. 8-9) OU transport com carga moderada/alta.',
            collective: 'Aula Coletiva: Jump ou Spinning (conforme disponibilidade da academia).',
            mode: 'protocol',
            done: false
          },
          exercises: [
            {
              id: 'qua-1',
              originalName: 'Elevação pélvica',
              name: 'Elevação pélvica',
              tag: '',
              replacedFrom: '',
              rest: 120,
              execution: '8 repetições parando 2seg em cima + 5 repetições curtas no final',
              sets: [
                { weight: 80, reps: 13, type: 'Normal', done: false },
                { weight: 90, reps: 13, type: 'Normal', done: false },
                { weight: 90, reps: 13, type: 'Normal', done: false }
              ]
            },
            {
              id: 'qua-2',
              originalName: 'Terra sumô + Sumô com band',
              name: 'Terra sumô + Sumô com band',
              tag: 'Bi/Tri-Set',
              replacedFrom: '',
              rest: 120,
              execution: '1x12 + 1x10 + 1x8 no Terra sumô + 12 repetições curtas no sumô com band',
              sets: [
                { weight: 40, reps: 12, type: 'Bi/Tri-Set', done: false },
                { weight: 50, reps: 10, type: 'Bi/Tri-Set', done: false },
                { weight: 60, reps: 8, type: 'Bi/Tri-Set', done: false }
              ]
            },
            {
              id: 'qua-3',
              originalName: 'Glúteo coice + 90 + Búlgaro',
              name: 'Glúteo coice + 90 + Búlgaro',
              tag: 'Bi/Tri-Set',
              replacedFrom: '',
              rest: 90,
              execution: '8 reps parando 2s em cima no coice + 10 reps no 90 + 10 reps no búlgaro',
              sets: [
                { weight: 15, reps: 28, type: 'Bi/Tri-Set', done: false },
                { weight: 15, reps: 28, type: 'Bi/Tri-Set', done: false },
                { weight: 15, reps: 28, type: 'Bi/Tri-Set', done: false }
              ]
            },
            {
              id: 'qua-4',
              originalName: 'Cadeira abdutora tronco inclinado',
              name: 'Cadeira abdutora tronco inclinado',
              tag: 'Carga Progressiva',
              replacedFrom: '',
              rest: 60,
              execution: '6 repetições bombeando 3 curtas atrás e na frente + 8 repetições direto',
              sets: [
                { weight: 50, reps: 14, type: 'Normal', done: false },
                { weight: 60, reps: 14, type: 'Normal', done: false }
              ]
            },
            {
              id: 'qua-5',
              originalName: 'Flexora em pé',
              name: 'Flexora em pé',
              tag: '',
              replacedFrom: '',
              rest: 60,
              execution: '5 repetições subida em 2t + 5 repetições direto',
              sets: [
                { weight: 20, reps: 10, type: 'Normal', done: false },
                { weight: 25, reps: 10, type: 'Normal', done: false }
              ]
            },
            {
              id: 'qua-6',
              originalName: 'Cadeira flexora',
              name: 'Cadeira flexora',
              tag: '',
              replacedFrom: '',
              rest: 90,
              execution: '6 repetições bombeando 3 curtas embaixo + 6 repetições direto',
              sets: [
                { weight: 35, reps: 12, type: 'Normal', done: false },
                { weight: 40, reps: 12, type: 'Normal', done: false },
                { weight: 40, reps: 12, type: 'Normal', done: false }
              ]
            }
          ]
        },
        {
          id: 'quinta',
          short: 'QUI',
          dayName: 'Quinta-feira',
          focus: 'Peito, Tríceps e Ombro',
          warmup: {
            text: 'Mobilidade de superior + 2x12 com carga moderada no desenvolvimento aberto.',
            done: false
          },
          hasAbd: true,
          abd: cloneObj(ABDOMINAIS_TEMPLATE),
          cardio: {
            protocol: '3 min caminhada na esteira (vel. 5) + 2 min trote (vel. 9) + 15 min HIIT na esteira: correr 30s e parar 30s (vel. mínima 12).',
            collective: 'Aula Coletiva: Jump ou Spinning (conforme disponibilidade da academia).',
            mode: 'protocol',
            done: false
          },
          exercises: [
            {
              id: 'qui-1',
              originalName: 'Desenvolvimento aberto na máquina',
              name: 'Desenvolvimento aberto na máquina',
              tag: '',
              replacedFrom: '',
              rest: 90,
              execution: '10 repetições + 6 repetições com carga mais alta',
              sets: [
                { weight: 25, reps: 16, type: 'Normal', done: false },
                { weight: 25, reps: 16, type: 'Normal', done: false },
                { weight: 30, reps: 16, type: 'Normal', done: false }
              ]
            },
            {
              id: 'qui-2',
              originalName: 'Elevação lateral',
              name: 'Elevação lateral',
              tag: '',
              replacedFrom: '',
              rest: 90,
              execution: '10 repetições + 6 repetições com carga mais alta',
              sets: [
                { weight: 8, reps: 16, type: 'Normal', done: false },
                { weight: 8, reps: 16, type: 'Normal', done: false },
                { weight: 10, reps: 16, type: 'Normal', done: false }
              ]
            },
            {
              id: 'qui-3',
              originalName: 'Desenvolvimento neutro + Arnold',
              name: 'Desenvolvimento neutro + Arnold',
              tag: 'Bi/Tri-Set',
              replacedFrom: '',
              rest: 90,
              execution: '8 repetições desenvolvimento neutro + 8 repetições Arnold',
              sets: [
                { weight: 10, reps: 16, type: 'Bi/Tri-Set', done: false },
                { weight: 10, reps: 16, type: 'Bi/Tri-Set', done: false },
                { weight: 10, reps: 16, type: 'Bi/Tri-Set', done: false }
              ]
            },
            {
              id: 'qui-4',
              originalName: 'Supino 45',
              name: 'Supino 45',
              tag: '',
              replacedFrom: '',
              rest: 90,
              execution: '8-10 repetições',
              sets: [
                { weight: 25, reps: 10, type: 'Normal', done: false },
                { weight: 30, reps: 9, type: 'Normal', done: false },
                { weight: 30, reps: 8, type: 'Normal', done: false }
              ]
            },
            {
              id: 'qui-5',
              originalName: 'Crucifixo no cross',
              name: 'Crucifixo no cross',
              tag: '',
              replacedFrom: '',
              rest: 90,
              execution: '8 repetições parando 2seg + 6 repetições direto',
              sets: [
                { weight: 15, reps: 14, type: 'Normal', done: false },
                { weight: 15, reps: 14, type: 'Normal', done: false },
                { weight: 15, reps: 14, type: 'Normal', done: false }
              ]
            },
            {
              id: 'qui-6',
              originalName: 'Tríceps barra + Mergulho',
              name: 'Tríceps barra + Mergulho',
              tag: 'Bi/Tri-Set',
              replacedFrom: '',
              rest: 90,
              execution: '6 reps + 6 reps com carga mais alta na barra + 10 repetições no mergulho',
              sets: [
                { weight: 25, reps: 22, type: 'Bi/Tri-Set', done: false },
                { weight: 25, reps: 22, type: 'Bi/Tri-Set', done: false },
                { weight: 30, reps: 22, type: 'Bi/Tri-Set', done: false }
              ]
            }
          ]
        },
        {
          id: 'sexta',
          short: 'SEX',
          dayName: 'Sexta-feira',
          focus: 'Glúteo Isolado e Posterior',
          warmup: {
            text: 'Mobilidade de glúteo + 2x10 pré-ativação passada lateral com mini band + 2x12 carga moderada no agachamento afundo no smith com step.',
            done: false
          },
          hasAbd: false,
          cardio: {
            protocol: '10 min caminhada na esteira inclinada (inclinação 3-4) + 10 min escada velocidade moderada (vel. 8-9) OU transport com carga moderada/alta.',
            collective: 'Aula Coletiva: Jump ou Spinning (conforme disponibilidade da academia).',
            mode: 'protocol',
            done: false
          },
          exercises: [
            {
              id: 'sex-1',
              originalName: 'Elevação pélvica',
              name: 'Elevação pélvica',
              tag: '',
              replacedFrom: '',
              rest: 90,
              execution: '10-12 repetições com 2seg de contração',
              sets: [
                { weight: 80, reps: 12, type: 'Normal', done: false },
                { weight: 85, reps: 12, type: 'Normal', done: false }
              ]
            },
            {
              id: 'sex-2',
              originalName: 'Cadeira abdutora',
              name: 'Cadeira abdutora',
              tag: 'Carga Progressiva',
              replacedFrom: '',
              rest: 40,
              execution: '10 repetições bombeando 2 curtas atrás a cada repetição',
              sets: [
                { weight: 50, reps: 10, type: 'Normal', done: false },
                { weight: 55, reps: 10, type: 'Normal', done: false },
                { weight: 60, reps: 10, type: 'Normal', done: false }
              ]
            },
            {
              id: 'sex-3',
              originalName: 'Glúteo estendido na polia + Abdução',
              name: 'Glúteo estendido na polia + Abdução',
              tag: 'Bi/Tri-Set',
              replacedFrom: '',
              rest: 60,
              execution: '12 repetições com descida slow + 12 repetições na abdução',
              sets: [
                { weight: 15, reps: 24, type: 'Bi/Tri-Set', done: false },
                { weight: 15, reps: 24, type: 'Bi/Tri-Set', done: false }
              ]
            },
            {
              id: 'sex-4',
              originalName: 'Flexora em pé',
              name: 'Flexora em pé',
              tag: '',
              replacedFrom: '',
              rest: 60,
              execution: '10 repetições + 10 curtas no final',
              sets: [
                { weight: 20, reps: 20, type: 'Normal', done: false },
                { weight: 20, reps: 20, type: 'Normal', done: false },
                { weight: 20, reps: 20, type: 'Normal', done: false }
              ]
            },
            {
              id: 'sex-5',
              originalName: 'Mesa flexora',
              name: 'Mesa flexora',
              tag: '',
              replacedFrom: '',
              rest: 60,
              execution: '8 repetições + 6 repetições com carga mais alta',
              sets: [
                { weight: 35, reps: 14, type: 'Normal', done: false },
                { weight: 35, reps: 14, type: 'Normal', done: false },
                { weight: 40, reps: 14, type: 'Normal', done: false }
              ]
            }
          ]
        },
        {
          id: 'sabado',
          short: 'SÁB',
          dayName: 'Sábado',
          focus: 'Full Body Híbrido',
          warmup: {
            text: 'Mobilidade de inferior + 2x12 com carga moderada no agachamento smith.',
            done: false
          },
          hasAbd: false,
          cardio: {
            protocol: '15 minutos de escada ou transport com carga em velocidade moderada/alta (vel. 7-8) OU aula coletiva (Jump ou Spinning).',
            collective: 'Aula Coletiva: Jump ou Spinning (conforme disponibilidade da academia).',
            mode: 'protocol',
            done: false
          },
          exercises: [
            {
              id: 'sab-1',
              originalName: 'Circuito 1: Agachamento smith + Agachamento com salto + Desenvolvimento arnold + Prancha tocando ombro',
              name: 'Circuito 1: Agachamento smith + Agachamento com salto + Desenvolvimento arnold + Prancha tocando ombro',
              tag: 'Circuito',
              replacedFrom: '',
              rest: 60,
              execution: '10 reps agach. smith + 8 reps agach. salto + 10 reps arnold + 8 reps prancha tocando ombro',
              sets: [
                { weight: 30, reps: 36, type: 'Normal', done: false },
                { weight: 30, reps: 36, type: 'Normal', done: false },
                { weight: 30, reps: 36, type: 'Normal', done: false }
              ]
            },
            {
              id: 'sab-2',
              originalName: 'Escada ou transport com carga (Bloco 1)',
              name: 'Escada ou transport com carga (Bloco 1)',
              tag: '',
              replacedFrom: '',
              rest: 60,
              execution: '5 minutos (30seg de intensidade alta + 30seg moderada até completar 5min)',
              sets: [
                { weight: 0, reps: 5, type: 'Normal', done: false }
              ]
            },
            {
              id: 'sab-3',
              originalName: 'Circuito 2: Avanço com desenv. neutro + Agachamento com elevação frontal + Elevação lateral completa + Abdominal remador',
              name: 'Circuito 2: Avanço com desenv. neutro + Agachamento com elevação frontal + Elevação lateral completa + Abdominal remador',
              tag: 'Circuito',
              replacedFrom: '',
              rest: 60,
              execution: '6 reps avanço + 8 reps agach. elev. frontal + 8 reps elev. lateral + 15 reps abd. remador',
              sets: [
                { weight: 8, reps: 37, type: 'Normal', done: false },
                { weight: 8, reps: 37, type: 'Normal', done: false },
                { weight: 8, reps: 37, type: 'Normal', done: false }
              ]
            },
            {
              id: 'sab-4',
              originalName: 'Escada ou transport com carga (Bloco 2)',
              name: 'Escada ou transport com carga (Bloco 2)',
              tag: '',
              replacedFrom: '',
              rest: 60,
              execution: '5 minutos (30seg de intensidade alta + 30seg moderada até completar 5min)',
              sets: [
                { weight: 0, reps: 5, type: 'Normal', done: false }
              ]
            },
            {
              id: 'sab-5',
              originalName: 'Circuito 3: Remada aberta com remada alta + Flexão + Tríceps mergulho + Mountain climber',
              name: 'Circuito 3: Remada aberta com remada alta + Flexão + Tríceps mergulho + Mountain climber',
              tag: 'Circuito',
              replacedFrom: '',
              rest: 60,
              execution: '10 reps remada + 8 reps flexão + 10 reps tríceps mergulho + 20 corridas mountain climber',
              sets: [
                { weight: 10, reps: 48, type: 'Normal', done: false },
                { weight: 10, reps: 48, type: 'Normal', done: false },
                { weight: 10, reps: 48, type: 'Normal', done: false }
              ]
            }
          ]
        }
      ];

      /* ==================== ESTADO GLOBAL ==================== */
      var savedSettings = loadJSON(STORAGE_KEYS.SETTINGS, { autoRest: true, soundOn: true });
      var state = {
        workouts: loadJSON(STORAGE_KEYS.WORKOUTS, cloneObj(INITIAL_WORKOUTS)),
        history: loadJSON(STORAGE_KEYS.HISTORY, []),
        activeTab: 'workout',
        activeDayId: 'segunda',
        swapModalExId: null,
        lastSummary: null,

        sessionSec: 0,
        sessionRunning: false,
        sessionTimer: null,

        restSec: 90,
        restSelectedPreset: 90,
        restRunning: false,
        restAlert: false,
        restStatus: 'Descanso pronto (90s)',
        restTimer: null,

        absSec: 30,
        absRunning: false,
        absTimer: null,

        autoRest: savedSettings && typeof savedSettings.autoRest === 'boolean' ? savedSettings.autoRest : true,
        soundOn: savedSettings && typeof savedSettings.soundOn === 'boolean' ? savedSettings.soundOn : true,
        audioCtx: null
      };

      if (!Array.isArray(state.workouts) || state.workouts.length !== 6) {
        state.workouts = cloneObj(INITIAL_WORKOUTS);
      }
      if (!Array.isArray(state.history)) {
        state.history = [];
      }

      function persistState() {
        saveJSON(STORAGE_KEYS.WORKOUTS, state.workouts);
        saveJSON(STORAGE_KEYS.HISTORY, state.history);
        saveJSON(STORAGE_KEYS.SETTINGS, {
          autoRest: state.autoRest,
          soundOn: state.soundOn
        });
      }

      /* ==================== FORMATAÇÃO ==================== */
      function escapeHTML(str) {
        return String(str || '')
          .replace(/&/g, '&amp;')
          .replace(/</g, '&lt;')
          .replace(/>/g, '&gt;')
          .replace(/"/g, '&quot;');
      }

      function pad2(n) {
        return n < 10 ? '0' + n : String(n);
      }

      function formatHMS(sec) {
        var s = Math.max(0, Math.floor(sec || 0));
        var h = Math.floor(s / 3600);
        var m = Math.floor((s % 3600) / 60);
        var r = s % 60;
        return pad2(h) + ':' + pad2(m) + ':' + pad2(r);
      }

      function formatMS(sec) {
        var s = Math.max(0, Math.floor(sec || 0));
        var m = Math.floor(s / 60);
        var r = s % 60;
        return pad2(m) + ':' + pad2(r);
      }

      /* ==================== CRONÔMETROS ==================== */
      function startSessionTimer() {
        if (state.sessionRunning) return;
        state.sessionRunning = true;
        updateHeaderTimers();
        state.sessionTimer = setInterval(function () {
          state.sessionSec += 1;
          var el = document.getElementById('sessionClock');
          if (el) el.textContent = formatHMS(state.sessionSec);
        }, 1000);
      }

      function pauseSessionTimer() {
        state.sessionRunning = false;
        if (state.sessionTimer) {
          clearInterval(state.sessionTimer);
          state.sessionTimer = null;
        }
        updateHeaderTimers();
      }

      function resetSessionTimer() {
        pauseSessionTimer();
        state.sessionSec = 0;
        updateHeaderTimers();
      }

      function updateHeaderTimers() {
        var clock = document.getElementById('sessionClock');
        var btn = document.getElementById('btnSessionToggle');
        if (clock) clock.textContent = formatHMS(state.sessionSec);
        if (btn) {
          btn.textContent = state.sessionRunning ? 'Pausar' : 'Iniciar';
          btn.className = state.sessionRunning ? 'btn-sm btn-amber' : 'btn-sm btn-primary';
        }
      }

      function startRestCountdown(seconds, customLabel) {
        unlockHybridAudio();
        if (state.restTimer) {
          clearInterval(state.restTimer);
          state.restTimer = null;
        }
        if (typeof seconds === 'number' && seconds > 0) {
          state.restSec = Math.round(seconds);
          state.restSelectedPreset = state.restSec;
        } else if (state.restSec <= 0) {
          state.restSec = state.restSelectedPreset || 90;
        }
        state.restAlert = false;
        state.restRunning = true;
        state.restStatus = customLabel || ('Descansando (' + state.restSec + 's)...');
        updateFooterUI();

        state.restTimer = setInterval(function () {
          if (state.restSec <= 1) {
            state.restSec = 0;
            state.restRunning = false;
            state.restAlert = true;
            state.restStatus = 'Tempo esgotado! Próxima série!';
            clearInterval(state.restTimer);
            state.restTimer = null;
            playHybridAlertSound(false);
            updateFooterUI();
          } else {
            state.restSec -= 1;
            var clockEl = document.getElementById('restClock');
            if (clockEl) clockEl.textContent = formatMS(state.restSec);
          }
        }, 1000);
      }

      function pauseRestCountdown() {
        state.restRunning = false;
        if (state.restTimer) {
          clearInterval(state.restTimer);
          state.restTimer = null;
        }
        state.restStatus = 'Descanso pausado (' + formatMS(state.restSec) + ')';
        updateFooterUI();
      }

      function resetRestCountdown() {
        if (state.restTimer) {
          clearInterval(state.restTimer);
          state.restTimer = null;
        }
        state.restRunning = false;
        state.restAlert = false;
        state.restSec = state.restSelectedPreset || 90;
        state.restStatus = 'Descanso pronto (' + state.restSec + 's)';
        updateFooterUI();
      }

      function toggleAbs30Timer() {
        unlockHybridAudio();
        if (state.absRunning) {
          state.absRunning = false;
          if (state.absTimer) {
            clearInterval(state.absTimer);
            state.absTimer = null;
          }
          renderApp();
          return;
        }
        if (state.absSec <= 0) state.absSec = 30;
        state.absRunning = true;
        renderApp();

        state.absTimer = setInterval(function () {
          if (state.absSec <= 1) {
            state.absSec = 30;
            state.absRunning = false;
            clearInterval(state.absTimer);
            state.absTimer = null;
            playHybridAlertSound(false);
            renderApp();
          } else {
            state.absSec -= 1;
            var absEl = document.getElementById('absTimerDisplay');
            if (absEl) absEl.textContent = formatMS(state.absSec);
          }
        }, 1000);
      }

      /* ==================== HISTÓRICO E SUBSTITUIÇÕES ==================== */
      function getPreviousLoadsForExercise(exerciseName) {
        var normTarget = normalizeText(exerciseName);
        for (var i = 0; i < state.history.length; i++) {
          var session = state.history[i];
          if (!Array.isArray(session.exerciseLoads)) continue;
          for (var j = 0; j < session.exerciseLoads.length; j++) {
            var item = session.exerciseLoads[j];
            if (normalizeText(item.name) === normTarget) {
              return {
                dateStr: session.dateStr,
                setsSummary: item.setsSummary
              };
            }
          }
        }
        return null;
      }

      function applyExerciseReplacement(day, ex, newName, isRestore) {
        var trimmed = String(newName || '').trim();
        if (!trimmed) return;

        if (!ex.originalName) {
          ex.originalName = ex.name;
        }

        if (isRestore) {
          ex.name = ex.originalName;
          ex.replacedFrom = '';
          ex.tag = ex.id === 'seg-1' ? 'Progressão de Carga' : '';
        } else {
          if (!ex.replacedFrom) {
            ex.replacedFrom = ex.originalName || ex.name;
          }
          ex.name = trimmed;
          ex.tag = 'Substituição: ' + ex.replacedFrom;
        }
        state.swapModalExId = null;
        persistState();
        renderApp();
      }

      /* ==================== RENDERIZAÇÃO ==================== */
      function getCurrentDay() {
        for (var i = 0; i < state.workouts.length; i++) {
          if (state.workouts[i].id === state.activeDayId) {
            return state.workouts[i];
          }
        }
        return state.workouts[0];
      }

      function findExerciseById(day, exId) {
        for (var i = 0; i < day.exercises.length; i++) {
          if (day.exercises[i].id === exId) return day.exercises[i];
        }
        return null;
      }

      function updateFooterUI() {
        var footer = document.getElementById('restFooter');
        var clock = document.getElementById('restClock');
        var status = document.getElementById('restStatusText');
        var toggleBtn = document.getElementById('btnRestToggle');
        var soundBtn = document.getElementById('btnSoundToggle');
        var autoChk = document.getElementById('chkAutoRest');

        if (footer) {
          footer.className = state.restAlert ? 'rest-footer alert-flash' : 'rest-footer';
        }
        if (clock) clock.textContent = formatMS(state.restSec);
        if (status) status.textContent = state.restStatus;
        if (toggleBtn) {
          toggleBtn.textContent = state.restRunning ? 'Pausar' : 'Iniciar Descanso';
          toggleBtn.className = state.restRunning ? 'btn-sm btn-amber' : 'btn-sm btn-primary';
        }
        if (soundBtn) {
          soundBtn.textContent = state.soundOn ? '🔊 Som Ativo' : '🔇 Mudo';
          soundBtn.className = state.soundOn ? 'btn-sm btn-primary' : 'btn-sm';
        }
        if (autoChk) autoChk.checked = state.autoRest;

        var presets = document.querySelectorAll('#restPresetsRow .preset-btn');
        for (var i = 0; i < presets.length; i++) {
          var sec = parseInt(presets[i].getAttribute('data-sec'), 10);
          presets[i].className = sec === state.restSelectedPreset ? 'preset-btn selected' : 'preset-btn';
        }
      }

      function renderSwapModal() {
        var backdrop = document.getElementById('swapModalBackdrop');
        var sheet = document.getElementById('swapModalContent');
        if (!backdrop || !sheet) return;

        if (!state.swapModalExId) {
          backdrop.className = 'modal-backdrop';
          sheet.innerHTML = '';
          return;
        }

        var day = getCurrentDay();
        var ex = findExerciseById(day, state.swapModalExId);
        if (!ex) {
          state.swapModalExId = null;
          backdrop.className = 'modal-backdrop';
          return;
        }

        var official = findOfficialSwap(ex);
        var html = '';
        html +=
          '<div class="modal-top">' +
            '<div id="swapModalTitle" class="modal-title">⇄ Substituir Exercício</div>' +
            '<button type="button" data-action="close-swap-modal" class="btn-sm">✕ Fechar</button>' +
          '</div>' +
          '<div class="modal-current">Atual: <strong>' + escapeHTML(ex.name) + '</strong> • Séries e cargas serão preservadas</div>';

        html += '<div class="swap-section-label">Opções Oficiais (Superiores / Inferiores)</div>';
        html += '<div class="swap-options-grid">';

        if (official && official.opt1) {
          html +=
            '<button type="button" data-action="select-swap-option" data-ex-id="' + ex.id + '" data-new-name="' + escapeHTML(official.opt1) + '" class="swap-option-btn">' +
              '<span>' + escapeHTML(official.opt1) + '</span>' +
              '<span class="opt-tag">Opção 1 • Preferência</span>' +
            '</button>';
        }

        if (official && official.opt2) {
          html +=
            '<button type="button" data-action="select-swap-option" data-ex-id="' + ex.id + '" data-new-name="' + escapeHTML(official.opt2) + '" class="swap-option-btn">' +
              '<span>' + escapeHTML(official.opt2) + '</span>' +
              '<span class="opt-tag opt2">Opção 2</span>' +
            '</button>';
        }

        if (!official) {
          html +=
            '<div style="font-size:0.78rem;color:#94a3b8;padding:6px 2px;">Nenhuma correspondência direta na tabela fixa para este item. Use o campo personalizado abaixo:</div>';
        }

        html += '</div>';

        html += '<div class="swap-section-label">Exercício Personalizado</div>';
        html +=
          '<div class="custom-swap-row">' +
            '<input type="text" id="customSwapInput" class="custom-swap-input" placeholder="Digite o nome do exercício..." />' +
            '<button type="button" data-action="apply-custom-swap" data-ex-id="' + ex.id + '" class="btn-sm btn-primary">Aplicar</button>' +
          '</div>';

        var orig = ex.originalName || ex.name;
        if (ex.name !== orig || ex.replacedFrom) {
          html +=
            '<div style="margin-top:12px;padding-top:10px;border-top:1px solid #334155;">' +
              '<button type="button" data-action="restore-original-ex" data-ex-id="' + ex.id + '" class="btn-sm btn-amber" style="width:100%;">↺ Restaurar Original (' + escapeHTML(orig) + ')</button>' +
            '</div>';
        }

        sheet.innerHTML = html;
        backdrop.className = 'modal-backdrop open';
      }

      function renderApp() {
        updateHeaderTimers();
        updateFooterUI();
        renderSwapModal();

        var histCount = document.getElementById('historyCount');
        if (histCount) histCount.textContent = String(state.history.length);

        var tabW = document.getElementById('tabWorkout');
        var tabH = document.getElementById('tabHistory');
        var daysBar = document.getElementById('daysBar');

        if (tabW) tabW.className = state.activeTab === 'workout' ? 'nav-tab active' : 'nav-tab';
        if (tabH) tabH.className = state.activeTab === 'history' ? 'nav-tab active' : 'nav-tab';
        if (daysBar) daysBar.style.display = state.activeTab === 'workout' ? 'grid' : 'none';

        var dayBtns = document.querySelectorAll('#daysBar .day-btn');
        for (var i = 0; i < dayBtns.length; i++) {
          var dId = dayBtns[i].getAttribute('data-day');
          dayBtns[i].className = dId === state.activeDayId ? 'day-btn active' : 'day-btn';
        }

        var container = document.getElementById('mainContent');
        if (!container) return;

        if (state.activeTab === 'history') {
          container.innerHTML = renderHistoryHTML();
        } else {
          container.innerHTML = renderWorkoutHTML();
        }
      }

      function renderWorkoutHTML() {
        var day = getCurrentDay();
        var totalSets = 0;
        var doneSets = 0;
        for (var i = 0; i < day.exercises.length; i++) {
          var sList = day.exercises[i].sets;
          totalSets += sList.length;
          for (var j = 0; j < sList.length; j++) {
            if (sList[j].done) doneSets += 1;
          }
        }

        var html = '';

        if (state.lastSummary) {
          html +=
            '<div class="summary-banner">' +
              '<div>' +
                '<div style="font-weight:800;font-size:0.9rem;color:#10b981;">Treino Salvo no Histórico!</div>' +
                '<div style="font-size:0.78rem;color:#e2e8f0;margin-top:2px;">' +
                  escapeHTML(state.lastSummary.dayName) + ' • Tempo: ' + escapeHTML(state.lastSummary.duration) +
                  ' • Volume Total: <strong>' + state.lastSummary.volume.toLocaleString('pt-BR') + ' kg</strong>' +
                '</div>' +
              '</div>' +
              '<button type="button" data-action="close-summary" class="btn-sm">OK</button>' +
            '</div>';
        }

        html +=
          '<div class="day-hero">' +
            '<div>' +
              '<div class="day-hero-title">' + escapeHTML(day.dayName) + ' — ' + escapeHTML(day.focus) + '</div>' +
              '<div class="day-hero-sub">Descanso recomendado: até 2 min entre séries</div>' +
            '</div>' +
            '<div class="progress-pill">' + doneSets + '/' + totalSets + ' séries concluídas</div>' +
          '</div>';

        // Aquecimento
        html +=
          '<section class="card card-warmup">' +
            '<div class="section-header">' +
              '<div>' +
                '<div class="section-tag">Aquecimento &amp; Mobilidade</div>' +
                '<div class="section-desc">' + escapeHTML(day.warmup.text) + '</div>' +
              '</div>' +
              '<button type="button" data-action="toggle-warmup" class="check-box-btn ' + (day.warmup.done ? 'checked' : '') + '" aria-label="Concluir aquecimento">✓</button>' +
            '</div>' +
          '</section>';

        // Exercícios principais
        for (var eIdx = 0; eIdx < day.exercises.length; eIdx++) {
          var ex = day.exercises[eIdx];
          var prev = getPreviousLoadsForExercise(ex.name);

          html += '<article class="card">';
          html += '<div class="ex-header">';
          html += '<div class="ex-title-wrap">';

          if (ex.tag || ex.replacedFrom) {
            html += '<div class="ex-badges">';
            if (ex.tag) {
              var isSub = ex.tag.indexOf('Substituição') !== -1;
              html += '<span class="tech-badge ' + (isSub ? 'sub' : '') + '">' + escapeHTML(ex.tag) + '</span>';
            }
            if (ex.replacedFrom && (!ex.tag || ex.tag.indexOf('Substituição') === -1)) {
              html += '<span class="tech-badge sub">Substituição: ' + escapeHTML(ex.replacedFrom) + '</span>';
            }
            html += '</div>';
          }

          html += '<div class="ex-name">' + (eIdx + 1) + '. ' + escapeHTML(ex.name) + '</div>';
          if (prev) {
            html += '<div class="ex-prev-load">Anterior (' + escapeHTML(prev.dateStr) + '): <strong>' + escapeHTML(prev.setsSummary) + '</strong></div>';
          }
          html += '</div>';

          html +=
            '<div class="ex-actions-top">' +
              '<button type="button" data-action="start-ex-rest" data-sec="' + ex.rest + '" data-name="' + escapeHTML(ex.name) + '" class="btn-rest-pill">Pausa: ' + ex.rest + 's</button>' +
              '<button type="button" data-action="open-swap-modal" data-ex-id="' + ex.id + '" class="btn-swap-icon" title="Substituir exercício" aria-label="Substituir exercício">⇄</button>' +
            '</div>';
          html += '</div>';

          html += '<div class="ex-instruction">' + escapeHTML(ex.execution) + '</div>';

          html += '<div class="sets-list">';
          var setTypes = ['Normal', 'Drop-set', 'Falha', 'Aquecimento', 'Cluster', 'Bi/Tri-Set'];
          for (var sIdx = 0; sIdx < ex.sets.length; sIdx++) {
            var st = ex.sets[sIdx];
            var optionsHTML = '';
            for (var t = 0; t < setTypes.length; t++) {
              var opt = setTypes[t];
              optionsHTML += '<option value="' + opt + '"' + (st.type === opt ? ' selected' : '') + '>' + opt + '</option>';
            }

            html +=
              '<div class="set-row ' + (st.done ? 'done' : '') + '">' +
                '<div class="set-num">#' + (sIdx + 1) + '</div>' +
                '<div class="weight-group">' +
                  '<button type="button" data-action="step-weight" data-ex-id="' + ex.id + '" data-set-idx="' + sIdx + '" data-delta="-2.5" class="step-btn">-2.5</button>' +
                  '<input type="number" step="0.5" min="0" data-change="weight" data-ex-id="' + ex.id + '" data-set-idx="' + sIdx + '" value="' + st.weight + '" class="num-input" aria-label="Carga em kg" />' +
                  '<span class="unit-label">kg</span>' +
                  '<button type="button" data-action="step-weight" data-ex-id="' + ex.id + '" data-set-idx="' + sIdx + '" data-delta="2.5" class="step-btn">+2.5</button>' +
                '</div>' +
                '<div class="reps-group">' +
                  '<input type="number" min="1" data-change="reps" data-ex-id="' + ex.id + '" data-set-idx="' + sIdx + '" value="' + st.reps + '" class="num-input" aria-label="Repetições" />' +
                  '<span class="unit-label">rep</span>' +
                '</div>' +
                '<select data-change="type" data-ex-id="' + ex.id + '" data-set-idx="' + sIdx + '" class="type-select" aria-label="Tipo de série">' +
                  optionsHTML +
                '</select>' +
                '<button type="button" data-action="toggle-set" data-ex-id="' + ex.id + '" data-set-idx="' + sIdx + '" class="check-box-btn set-chk ' + (st.done ? 'checked' : '') + '" aria-label="Concluir série">✓</button>' +
              '</div>';
          }
          html += '</div>';

          html +=
            '<div class="ex-footer-btns">' +
              '<button type="button" data-action="add-set" data-ex-id="' + ex.id + '" class="btn-sm">+ Série</button>' +
              '<button type="button" data-action="add-dropset" data-ex-id="' + ex.id + '" class="btn-sm btn-amber">+ Drop-set (-25%)</button>' +
            '</div>';

          html += '</article>';
        }

        // Abdominais (Terça e Quinta)
        if (day.hasAbd && day.abd) {
          var abdListHTML = '';
          for (var a = 0; a < day.abd.exercises.length; a++) {
            abdListHTML += '<li>' + escapeHTML(day.abd.exercises[a]) + '</li>';
          }
          html +=
            '<section class="card card-abs">' +
              '<div class="section-header">' +
                '<div>' +
                  '<div class="section-tag violet">Série de Abdominais • 4 Rodadas</div>' +
                  '<div class="section-desc">30 seg de cada exercício • 30 seg de descanso entre rodadas</div>' +
                '</div>' +
                '<div class="progress-pill">Rodada ' + day.abd.roundsDone + '/' + day.abd.roundsTotal + '</div>' +
              '</div>' +
              '<ul class="abs-list">' + abdListHTML + '</ul>' +
              '<div class="abs-controls">' +
                '<div style="display:flex;align-items:center;gap:8px;">' +
                  '<span id="absTimerDisplay" class="abs-timer-readout">' + formatMS(state.absSec) + '</span>' +
                  '<button type="button" data-action="toggle-abs-timer" class="btn-sm ' + (state.absRunning ? 'btn-amber' : 'btn-primary') + '">' +
                    (state.absRunning ? 'Pausar 30s' : 'Timer 30s') +
                  '</button>' +
                '</div>' +
                '<div style="display:flex;gap:6px;">' +
                  '<button type="button" data-action="complete-abs-round" class="btn-sm btn-primary">Concluir Rodada (+30s)</button>' +
                  '<button type="button" data-action="reset-abs-rounds" class="btn-sm">Zerar</button>' +
                '</div>' +
              '</div>' +
            '</section>';
        }

        // Cardio Pós-Treino
        var cardioText = day.cardio.mode === 'collective' ? day.cardio.collective : day.cardio.protocol;
        html +=
          '<section class="card card-cardio">' +
            '<div class="section-header">' +
              '<div>' +
                '<div class="section-tag cyan">Cardio (Sempre Após o Treino)</div>' +
                '<div class="section-desc">' + escapeHTML(cardioText) + '</div>' +
              '</div>' +
              '<button type="button" data-action="toggle-cardio" class="check-box-btn ' + (day.cardio.done ? 'checked' : '') + '" aria-label="Concluir cardio">✓</button>' +
            '</div>' +
            '<div class="cardio-toggle-row">' +
              '<button type="button" data-action="set-cardio-mode" data-mode="protocol" class="cardio-mode-btn ' + (day.cardio.mode === 'protocol' ? 'active' : '') + '">Protocolo Esteira / Escada</button>' +
              '<button type="button" data-action="set-cardio-mode" data-mode="collective" class="cardio-mode-btn ' + (day.cardio.mode === 'collective' ? 'active' : '') + '">Aula Coletiva (Jump / Spinning)</button>' +
            '</div>' +
          '</section>';

        return html;
      }

      function renderHistoryHTML() {
        if (!state.history.length) {
          return (
            '<div class="card" style="text-align:center;padding:28px 16px;">' +
              '<div style="font-size:1rem;font-weight:800;margin-bottom:6px;">Nenhuma sessão registrada ainda</div>' +
              '<div style="font-size:0.82rem;color:#94a3b8;">Marque as séries feitas e clique em <strong>Finalizar Treino</strong> no topo para salvar o volume total e o histórico de cargas.</div>' +
            '</div>'
          );
        }

        var html = '<div style="margin-bottom:10px;font-weight:800;font-size:0.95rem;">Histórico &amp; Evolução (' + state.history.length + ')</div>';
        for (var i = 0; i < state.history.length; i++) {
          var item = state.history[i];
          var loadsHTML = '';
          if (Array.isArray(item.exerciseLoads) && item.exerciseLoads.length > 0) {
            for (var j = 0; j < item.exerciseLoads.length; j++) {
              var exL = item.exerciseLoads[j];
              loadsHTML += '<div>• <strong>' + escapeHTML(exL.name) + ':</strong> ' + escapeHTML(exL.setsSummary) + '</div>';
            }
          }

          html +=
            '<div class="history-card">' +
              '<div style="display:flex;justify-content:space-between;align-items:center;gap:8px;">' +
                '<div style="font-weight:800;font-size:0.94rem;">' + escapeHTML(item.dayName) + ' — ' + escapeHTML(item.focus) + '</div>' +
                '<div style="font-size:0.72rem;color:#94a3b8;">' + escapeHTML(item.dateStr) + '</div>' +
              '</div>' +
              '<div class="history-stats">' +
                '<div class="stat-box"><div class="stat-val">' + escapeHTML(item.duration) + '</div><div class="stat-lbl">Tempo</div></div>' +
                '<div class="stat-box"><div class="stat-val">' + Number(item.volume || 0).toLocaleString('pt-BR') + ' kg</div><div class="stat-lbl">Volume Total</div></div>' +
                '<div class="stat-box"><div class="stat-val">' + item.setsDone + '</div><div class="stat-lbl">Séries Feitas</div></div>' +
              '</div>' +
              (loadsHTML ? '<div class="prev-loads-box">' + loadsHTML + '</div>' : '') +
            '</div>';
        }
        return html;
      }

      /* ==================== DESBLOQUEIO GLOBAL + DELEGAÇÃO DE EVENTOS ==================== */
      document.addEventListener('pointerdown', unlockHybridAudio, { once: true });
      document.addEventListener('touchstart', unlockHybridAudio, { once: true });

      document.addEventListener('click', function (e) {
        unlockHybridAudio();

        var target = e.target;
        if (target && target.id === 'swapModalBackdrop') {
          state.swapModalExId = null;
          renderSwapModal();
          return;
        }

        while (target && target !== document && !target.getAttribute('data-action')) {
          target = target.parentElement;
        }
        if (!target || target === document) return;

        var action = target.getAttribute('data-action');
        var day = getCurrentDay();

        if (action === 'toggle-session') {
          if (state.sessionRunning) pauseSessionTimer();
          else startSessionTimer();
          return;
        }

        if (action === 'reset-session') {
          resetSessionTimer();
          return;
        }

        if (action === 'finish-workout') {
          var volume = 0;
          var setsDone = 0;
          var exerciseLoads = [];

          for (var i = 0; i < day.exercises.length; i++) {
            var exObj = day.exercises[i];
            var exVol = 0;
            var parts = [];
            for (var j = 0; j < exObj.sets.length; j++) {
              var s = exObj.sets[j];
              if (s.done) {
                setsDone += 1;
                var w = Number(s.weight) || 0;
                var r = Number(s.reps) || 0;
                exVol += w * r;
                parts.push(w + 'kg×' + r + (s.type && s.type !== 'Normal' ? ' (' + s.type + ')' : ''));
              }
            }
            volume += exVol;
            if (parts.length > 0) {
              exerciseLoads.push({
                name: exObj.name,
                setsSummary: parts.join(' | ')
              });
            }
          }

          var now = new Date();
          var dateStr = pad2(now.getDate()) + '/' + pad2(now.getMonth() + 1) + '/' + now.getFullYear() +
            ' ' + pad2(now.getHours()) + ':' + pad2(now.getMinutes());
          var durationStr = formatHMS(state.sessionSec);

          var record = {
            dayName: day.dayName,
            focus: day.focus,
            dateStr: dateStr,
            duration: durationStr,
            volume: Math.round(volume),
            setsDone: setsDone,
            exerciseLoads: exerciseLoads
          };
          state.history.unshift(record);
          state.lastSummary = record;
          pauseSessionTimer();
          persistState();
          renderApp();
          return;
        }

        if (action === 'close-summary') {
          state.lastSummary = null;
          renderApp();
          return;
        }

        if (action === 'switch-tab') {
          state.activeTab = target.getAttribute('data-tab') || 'workout';
          renderApp();
          return;
        }

        if (action === 'select-day') {
          state.activeDayId = target.getAttribute('data-day') || 'segunda';
          state.swapModalExId = null;
          renderApp();
          return;
        }

        if (action === 'toggle-warmup') {
          day.warmup.done = !day.warmup.done;
          if (day.warmup.done && !state.sessionRunning) startSessionTimer();
          persistState();
          renderApp();
          return;
        }

        if (action === 'start-ex-rest') {
          var restSec = parseInt(target.getAttribute('data-sec'), 10) || 90;
          var exName = target.getAttribute('data-name') || 'Exercício';
          startRestCountdown(restSec, 'Pausa: ' + exName + ' (' + restSec + 's)');
          return;
        }

        if (action === 'open-swap-modal') {
          state.swapModalExId = target.getAttribute('data-ex-id');
          renderSwapModal();
          var inp = document.getElementById('customSwapInput');
          if (inp) inp.focus();
          return;
        }

        if (action === 'close-swap-modal') {
          state.swapModalExId = null;
          renderSwapModal();
          return;
        }

        if (action === 'select-swap-option') {
          var sExId = target.getAttribute('data-ex-id');
          var newOpt = target.getAttribute('data-new-name');
          var targetEx = findExerciseById(day, sExId);
          if (targetEx && newOpt) {
            applyExerciseReplacement(day, targetEx, newOpt, false);
          }
          return;
        }

        if (action === 'apply-custom-swap') {
          var cExId = target.getAttribute('data-ex-id');
          var cInput = document.getElementById('customSwapInput');
          var customVal = cInput ? cInput.value.trim() : '';
          var cEx = findExerciseById(day, cExId);
          if (cEx && customVal) {
            applyExerciseReplacement(day, cEx, customVal, false);
          }
          return;
        }

        if (action === 'restore-original-ex') {
          var rExId = target.getAttribute('data-ex-id');
          var rEx = findExerciseById(day, rExId);
          if (rEx) {
            applyExerciseReplacement(day, rEx, rEx.originalName || rEx.name, true);
          }
          return;
        }

        if (action === 'step-weight') {
          var wExId = target.getAttribute('data-ex-id');
          var wIdx = parseInt(target.getAttribute('data-set-idx'), 10);
          var delta = parseFloat(target.getAttribute('data-delta')) || 0;
          var wEx = findExerciseById(day, wExId);
          if (wEx && wEx.sets[wIdx]) {
            var curW = Number(wEx.sets[wIdx].weight) || 0;
            wEx.sets[wIdx].weight = Math.max(0, Math.round((curW + delta) * 10) / 10);
            persistState();
            renderApp();
          }
          return;
        }

        if (action === 'toggle-set') {
          var tExId = target.getAttribute('data-ex-id');
          var tIdx = parseInt(target.getAttribute('data-set-idx'), 10);
          var tEx = findExerciseById(day, tExId);
          if (tEx && tEx.sets[tIdx]) {
            var setObj = tEx.sets[tIdx];
            setObj.done = !setObj.done;
            if (setObj.done) {
              if (!state.sessionRunning) startSessionTimer();
              if (state.autoRest && tEx.rest > 0) {
                startRestCountdown(tEx.rest, 'Descanso: ' + tEx.name + ' (' + tEx.rest + 's)');
              }
            }
            persistState();
            renderApp();
          }
          return;
        }

        if (action === 'add-set' || action === 'add-dropset') {
          var addExId = target.getAttribute('data-ex-id');
          var isDrop = action === 'add-dropset';
          var addEx = findExerciseById(day, addExId);
          if (addEx) {
            var list = addEx.sets;
            var last = list.length > 0 ? list[list.length - 1] : { weight: 20, reps: 10, type: 'Normal' };
            var nextWeight = isDrop ? Math.max(0, Math.round(last.weight * 0.75 * 2) / 2) : last.weight;
            list.push({
              weight: nextWeight,
              reps: last.reps,
              type: isDrop ? 'Drop-set' : 'Normal',
              done: false
            });
            persistState();
            renderApp();
          }
          return;
        }

        if (action === 'toggle-abs-timer') {
          toggleAbs30Timer();
          return;
        }

        if (action === 'complete-abs-round') {
          if (day.abd) {
            if (day.abd.roundsDone < day.abd.roundsTotal) {
              day.abd.roundsDone += 1;
            }
            if (!state.sessionRunning) startSessionTimer();
            startRestCountdown(30, 'Descanso entre rodadas de abdômen (30s)');
            persistState();
            renderApp();
          }
          return;
        }

        if (action === 'reset-abs-rounds') {
          if (day.abd) {
            day.abd.roundsDone = 0;
            persistState();
            renderApp();
          }
          return;
        }

        if (action === 'toggle-cardio') {
          day.cardio.done = !day.cardio.done;
          if (day.cardio.done && !state.sessionRunning) startSessionTimer();
          persistState();
          renderApp();
          return;
        }

        if (action === 'set-cardio-mode') {
          day.cardio.mode = target.getAttribute('data-mode') === 'collective' ? 'collective' : 'protocol';
          persistState();
          renderApp();
          return;
        }

        if (action === 'set-rest') {
          var pSec = parseInt(target.getAttribute('data-sec'), 10) || 90;
          state.restSelectedPreset = pSec;
          startRestCountdown(pSec, 'Descansando (' + pSec + 's)...');
          return;
        }

        if (action === 'toggle-rest') {
          if (state.restRunning) {
            pauseRestCountdown();
          } else {
            startRestCountdown(state.restSec || state.restSelectedPreset, 'Descansando (' + (state.restSec || state.restSelectedPreset) + 's)...');
          }
          return;
        }

        if (action === 'add-rest') {
          var addS = parseInt(target.getAttribute('data-sec'), 10) || 15;
          state.restAlert = false;
          state.restSec += addS;
          state.restStatus = 'Descanso ajustado (' + formatMS(state.restSec) + ')';
          updateFooterUI();
          return;
        }

        if (action === 'reset-rest') {
          resetRestCountdown();
          return;
        }

        if (action === 'test-sound') {
          playHybridAlertSound(true);
          return;
        }

        if (action === 'toggle-sound') {
          state.soundOn = !state.soundOn;
          if (state.soundOn) unlockHybridAudio();
          persistState();
          updateFooterUI();
          return;
        }
      });

      document.addEventListener('change', function (e) {
        var target = e.target;
        if (!target) return;

        if (target.getAttribute('data-action') === 'toggle-auto-rest') {
          state.autoRest = Boolean(target.checked);
          persistState();
          return;
        }

        var changeType = target.getAttribute('data-change');
        if (!changeType) return;

        var day = getCurrentDay();
        var exId = target.getAttribute('data-ex-id');
        var sIdx = parseInt(target.getAttribute('data-set-idx'), 10);
        var exObj = findExerciseById(day, exId);

        if (exObj && exObj.sets[sIdx]) {
          var sObj = exObj.sets[sIdx];
          if (changeType === 'weight') {
            sObj.weight = Math.max(0, parseFloat(target.value) || 0);
          } else if (changeType === 'reps') {
            sObj.reps = Math.max(1, parseInt(target.value, 10) || 1);
          } else if (changeType === 'type') {
            sObj.type = target.value || 'Normal';
          }
          persistState();
        }
      });

      // Inicializa o elemento de áudio WAV em memória e renderiza imediatamente
      initNativeAudioElement();
      renderApp();
    })();
  </script>
</body>
</html>