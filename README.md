# timer_management
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Temporizador</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link href="https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600&family=DM+Mono:wght@500&display=swap" rel="stylesheet" />
  <style>
    :root {
      --blue-dark:   #0D47A1;
      --blue-mid:    #1565C0;
      --blue-light:  #E3EDF7;
      --amber:       #F59E0B;
      --red:         #DC2626;
      --green:       #16A34A;
      --green-bg:    #DCFCE7;
      --green-border:#86EFAC;
      --bg:          #F0F4F8;
      --surface:     #FFFFFF;
      --border:      #D1DBE8;
      --text-main:   #0F172A;
      --text-muted:  #64748B;
      --text-hint:   #94A3B8;
      --radius-sm:   8px;
      --radius-md:   14px;
      --radius-lg:   22px;
      --shadow:      0 2px 12px rgba(21,101,192,0.10);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

    body {
      font-family: 'DM Sans', sans-serif;
      background: var(--bg);
      min-height: 100vh;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 24px 16px;
    }

    .card {
      background: var(--surface);
      border-radius: var(--radius-lg);
      border: 1px solid var(--border);
      box-shadow: var(--shadow);
      width: 100%;
      max-width: 380px;
      padding: 28px 24px 24px;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 22px;
    }

    /* ── Header ─────────────────────────────────── */
    .header {
      width: 100%;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .header-icon {
      width: 36px; height: 36px;
      background: var(--blue-light);
      border-radius: var(--radius-sm);
      display: flex; align-items: center; justify-content: center;
    }
    .header-icon svg { width: 18px; height: 18px; stroke: var(--blue-mid); fill: none; stroke-width: 2; stroke-linecap: round; stroke-linejoin: round; }
    .header-title { font-size: 16px; font-weight: 600; color: var(--text-main); }
    .header-sub   { font-size: 12px; color: var(--text-muted); margin-top: 1px; }

    /* ── Config panel ───────────────────────────── */
    .config-section {
      width: 100%;
    }
    .config-label {
      font-size: 11px; font-weight: 600; text-transform: uppercase;
      letter-spacing: 0.8px; color: var(--text-hint);
      margin-bottom: 10px;
    }
    .presets {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 8px;
    }
    .preset-btn {
      padding: 10px 4px;
      border-radius: var(--radius-sm);
      border: 1.5px solid var(--border);
      background: var(--surface);
      color: var(--text-muted);
      font-family: 'DM Sans', sans-serif;
      font-size: 13px; font-weight: 500;
      cursor: pointer;
      transition: all 0.15s ease;
      text-align: center;
      line-height: 1.3;
    }
    .preset-btn span {
      display: block;
      font-size: 11px;
      color: var(--text-hint);
      font-weight: 400;
    }
    .preset-btn:hover {
      border-color: var(--blue-mid);
      color: var(--blue-mid);
    }
    .preset-btn.active {
      background: var(--blue-mid);
      border-color: var(--blue-mid);
      color: #fff;
    }
    .preset-btn.active span { color: rgba(255,255,255,0.7); }

    .custom-row {
      display: flex; align-items: center; gap: 8px;
      margin-top: 10px;
    }
    .custom-row label {
      font-size: 12px; color: var(--text-muted); flex-shrink: 0;
    }
    .custom-input {
      width: 70px; padding: 8px 10px;
      border-radius: var(--radius-sm);
      border: 1.5px solid var(--border);
      background: var(--surface);
      font-family: 'DM Mono', monospace;
      font-size: 14px; font-weight: 500;
      color: var(--text-main); text-align: center;
      outline: none; transition: border 0.15s;
    }
    .custom-input:focus { border-color: var(--blue-mid); }
    .apply-btn {
      flex: 1; padding: 8px 12px;
      border-radius: var(--radius-sm);
      border: 1.5px solid var(--border);
      background: var(--surface);
      font-family: 'DM Sans', sans-serif;
      font-size: 13px; font-weight: 500;
      color: var(--text-muted); cursor: pointer;
      transition: all 0.15s;
    }
    .apply-btn:hover {
      border-color: var(--blue-mid); color: var(--blue-mid);
    }

    /* ── Ring ───────────────────────────────────── */
    .ring-wrap {
      position: relative;
      display: flex; align-items: center; justify-content: center;
    }
    .ring-svg { display: block; }
    .ring-track   { fill: none; stroke: var(--blue-light); stroke-width: 14; }
    .ring-progress {
      fill: none;
      stroke: var(--blue-mid);
      stroke-width: 14;
      stroke-linecap: round;
      stroke-dasharray: 534.07;
      stroke-dashoffset: 0;
      transform: rotate(-90deg);
      transform-origin: 95px 95px;
      transition: stroke-dashoffset 1s linear, stroke 0.5s ease;
    }
    .ring-center {
      position: absolute;
      display: flex; flex-direction: column;
      align-items: center; justify-content: center;
      gap: 2px;
    }
    .ring-time {
      font-family: 'DM Mono', monospace;
      font-size: 36px; font-weight: 500;
      color: var(--text-main);
      letter-spacing: 1px;
      line-height: 1;
    }
    .ring-sublabel {
      font-size: 12px; color: var(--text-hint);
    }

    /* ── Status bar ─────────────────────────────── */
    .status-bar {
      width: 100%;
      background: var(--bg);
      border-radius: var(--radius-sm);
      padding: 10px 14px;
      display: flex; align-items: center; justify-content: space-between;
    }
    .status-left { display: flex; align-items: center; gap: 8px; }
    .status-dot {
      width: 8px; height: 8px; border-radius: 50%;
      background: var(--text-hint);
      transition: background 0.3s;
    }
    .status-dot.running { background: var(--green); box-shadow: 0 0 0 3px rgba(22,163,74,0.15); }
    .status-dot.paused  { background: var(--amber); }
    .status-dot.done    { background: var(--red); }
    .status-text { font-size: 13px; color: var(--text-muted); }
    .status-time { font-size: 12px; color: var(--text-hint); font-family: 'DM Mono', monospace; }

    /* ── Alert banner ───────────────────────────── */
    .alert-banner {
      display: none; width: 100%;
      background: var(--green-bg);
      border: 1px solid var(--green-border);
      border-radius: var(--radius-md);
      padding: 14px 16px;
      text-align: center;
      font-size: 15px; font-weight: 600; color: var(--green);
    }

    /* ── Buttons ────────────────────────────────── */
    .btn-primary {
      width: 100%; padding: 14px;
      border-radius: var(--radius-md);
      background: var(--blue-mid);
      color: white; border: none; cursor: pointer;
      font-family: 'DM Sans', sans-serif;
      font-size: 15px; font-weight: 600;
      display: flex; align-items: center; justify-content: center; gap: 8px;
      transition: background 0.15s, transform 0.1s;
    }
    .btn-primary:hover  { background: var(--blue-dark); }
    .btn-primary:active { transform: scale(0.98); }
    .btn-primary svg { width: 18px; height: 18px; stroke: white; fill: none; stroke-width: 2.2; stroke-linecap: round; stroke-linejoin: round; }

    .btn-row { display: flex; gap: 8px; width: 100%; }
    .btn-secondary {
      flex: 1; padding: 12px;
      border-radius: var(--radius-md);
      border: 1.5px solid var(--border);
      background: var(--surface);
      font-family: 'DM Sans', sans-serif;
      font-size: 14px; font-weight: 500;
      color: var(--text-muted); cursor: pointer;
      display: flex; align-items: center; justify-content: center; gap: 6px;
      transition: all 0.15s;
    }
    .btn-secondary:hover { border-color: var(--text-muted); color: var(--text-main); }
    .btn-secondary.danger { color: var(--red); border-color: #FECACA; }
    .btn-secondary.danger:hover { border-color: var(--red); background: #FEF2F2; }
    .btn-secondary svg { width: 16px; height: 16px; stroke: currentColor; fill: none; stroke-width: 2.2; stroke-linecap: round; stroke-linejoin: round; }

    /* ── States ─────────────────────────────────── */
    .state-stopped  .btn-row-running  { display: none; }
    .state-stopped  .btn-primary      { display: flex; }
    .state-stopped  .config-section   { display: block; }

    .state-running  .btn-primary      { display: none; }
    .state-running  .btn-row-running  { display: flex; }
    .state-running  .config-section   { display: none; }

    .state-paused   .btn-primary      { display: flex; }
    .state-paused   .btn-primary      { background: var(--amber); }
    .state-paused   .btn-primary:hover{ background: #D97706; }
    .state-paused   .btn-row-running  { display: flex; }
    .state-paused   .config-section   { display: none; }

    .state-done     .btn-primary      { display: flex; }
    .state-done     .btn-primary      { background: var(--green); }
    .state-done     .btn-primary:hover{ background: #15803D; }
    .state-done     .btn-row-running  { display: none; }
    .state-done     .config-section   { display: none; }
    .state-done     .alert-banner     { display: block; }
  </style>
</head>
<body>
<div class="card state-stopped" id="card">

  <!-- Header -->
  <div class="header">
    <div class="header-icon">
      <svg viewBox="0 0 24 24"><circle cx="12" cy="12" r="9"/><polyline points="12 7 12 12 15 15"/></svg>
    </div>
    <div>
      <div class="header-title">Temporizador de sesión</div>
      <div class="header-sub" id="header-sub">Configura y comienza</div>
    </div>
  </div>

  <!-- Config -->
  <div class="config-section">
    <div class="config-label">Duración</div>
    <div class="presets">
      <button class="preset-btn" onclick="setPreset(10,  this)">10<span>min</span></button>
      <button class="preset-btn" onclick="setPreset(20,  this)">20<span>min</span></button>
      <button class="preset-btn active" onclick="setPreset(60,  this)">60<span>min</span></button>
      <button class="preset-btn" onclick="setPreset(90,  this)">90<span>min</span></button>
    </div>
    <div class="custom-row">
      <label>Personalizar:</label>
      <input class="custom-input" type="number" id="custom-min" value="60" min="1" max="999" />
      <span style="font-size:12px;color:var(--text-muted);">min</span>
      <button class="apply-btn" onclick="applyCustom()">Aplicar</button>
    </div>
  </div>

  <!-- Ring -->
  <div class="ring-wrap">
    <svg class="ring-svg" width="190" height="190" viewBox="0 0 190 190">
      <circle class="ring-track" cx="95" cy="95" r="85"/>
      <circle class="ring-progress" id="ring-progress" cx="95" cy="95" r="85"/>
    </svg>
    <div class="ring-center">
      <div class="ring-time" id="ring-time">60:00</div>
      <div class="ring-sublabel" id="ring-sublabel">selecciona duración</div>
    </div>
  </div>

  <!-- Status -->
  <div class="status-bar">
    <div class="status-left">
      <div class="status-dot" id="status-dot"></div>
      <span class="status-text" id="status-text">Listo para iniciar</span>
    </div>
    <span class="status-time" id="status-time">--:--</span>
  </div>

  <!-- Alert -->
  <div class="alert-banner" id="alert-banner">⏰ ¡Sesión completada!</div>

  <!-- Botón principal -->
  <button class="btn-primary" id="btn-main" onclick="handleMain()">
    <svg viewBox="0 0 24 24"><polygon points="5 3 19 12 5 21 5 3"/></svg>
    <span id="btn-main-label">Iniciar sesión</span>
  </button>

  <!-- Botones corriendo/pausa -->
  <div class="btn-row btn-row-running">
    <button class="btn-secondary danger" onclick="stopTimer()">
      <svg viewBox="0 0 24 24"><rect x="3" y="3" width="18" height="18" rx="2"/></svg>
      Detener
    </button>
    <button class="btn-secondary" onclick="resetTimer()">
      <svg viewBox="0 0 24 24"><polyline points="1 4 1 10 7 10"/><path d="M3.51 15a9 9 0 1 0 .49-3.48"/></svg>
      Reiniciar
    </button>
  </div>

</div>

<script>
  /* ── Constantes ─────────────────────────────── */
  const CIRC = 2 * Math.PI * 85;   // 534.07
  const ring = document.getElementById('ring-progress');

  /* ── Estado ─────────────────────────────────── */
  let TOTAL     = 60 * 60;
  let remaining = TOTAL;
  let interval  = null;
  let startTime = null;
  let appState  = 'stopped'; // stopped | running | paused | done

  /* ── Utilidades ──────────────────────────────── */
  function fmt(s) {
    const m   = Math.floor(s / 60).toString().padStart(2, '0');
    const sec = (s % 60).toString().padStart(2, '0');
    return m + ':' + sec;
  }

  function timeNow() {
    const d = new Date();
    return d.getHours().toString().padStart(2,'0') + ':' +
           d.getMinutes().toString().padStart(2,'0');
  }

  function setState(s) {
    appState = s;
    const card = document.getElementById('card');
    card.className = 'card state-' + s;
  }

  /* ── Anillo ─────────────────────────────────── */
  function updateRing() {
    const pct    = remaining / TOTAL;
    const offset = CIRC * (1 - pct);
    ring.style.strokeDashoffset = offset.toFixed(2);

    if (pct > 0.5)      ring.style.stroke = '#1565C0';
    else if (pct > 0.2) ring.style.stroke = '#F59E0B';
    else                ring.style.stroke = '#DC2626';

    document.getElementById('ring-time').textContent     = fmt(remaining);
    document.getElementById('ring-sublabel').textContent =
      appState === 'running' ? 'restante' :
      appState === 'paused'  ? 'en pausa' :
      appState === 'done'    ? '¡listo!'  : 'selecciona duración';
  }

  /* ── Status bar ─────────────────────────────── */
  function updateStatus(text, dotClass) {
    document.getElementById('status-text').textContent = text;
    const dot = document.getElementById('status-dot');
    dot.className = 'status-dot ' + (dotClass || '');
    if (startTime)
      document.getElementById('status-time').textContent = 'inicio ' + startTime;
    else
      document.getElementById('status-time').textContent = '--:--';
  }

  /* ── Presets ────────────────────────────────── */
  function setPreset(minutes, btn) {
    if (appState !== 'stopped') return;
    document.querySelectorAll('.preset-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    document.getElementById('custom-min').value = minutes;
    TOTAL     = minutes * 60;
    remaining = TOTAL;
    ring.style.strokeDashoffset = 0;
    ring.style.stroke = '#1565C0';
    document.getElementById('ring-time').textContent = fmt(remaining);
    document.getElementById('header-sub').textContent =
      'Sesión de ' + minutes + ' minutos';
    updateStatus('Listo para iniciar', '');
  }

  function applyCustom() {
    if (appState !== 'stopped') return;
    const val = parseInt(document.getElementById('custom-min').value) || 60;
    const clamped = Math.min(Math.max(val, 1), 999);
    document.getElementById('custom-min').value = clamped;
    document.querySelectorAll('.preset-btn').forEach(b => b.classList.remove('active'));
    TOTAL     = clamped * 60;
    remaining = TOTAL;
    ring.style.strokeDashoffset = 0;
    ring.style.stroke = '#1565C0';
    document.getElementById('ring-time').textContent = fmt(remaining);
    document.getElementById('header-sub').textContent =
      'Sesión de ' + clamped + ' minutos';
    updateStatus('Listo para iniciar', '');
  }

  /* ── Botón principal (play / reanudar / nueva sesión) ── */
  function handleMain() {
    if (appState === 'stopped') {
      startTimer();
    } else if (appState === 'paused') {
      resumeTimer();
    } else if (appState === 'done') {
      resetTimer();
    }
  }

  /* ── Timer ──────────────────────────────────── */
  function startTimer() {
    startTime = timeNow();
    setState('running');
    document.getElementById('btn-main-label').textContent = 'Pausar';
    document.getElementById('header-sub').textContent = 'Sesión en curso…';
    updateStatus('Sesión en curso', 'running');

    interval = setInterval(() => {
      remaining = Math.max(remaining - 1, 0);
      updateRing();
      if (remaining === 0) {
        clearInterval(interval);
        interval = null;
        onFinish();
      }
    }, 1000);

    updateRing();
  }

  function stopTimer() {
    clearInterval(interval);
    interval = null;
    setState('paused');
    document.getElementById('btn-main-label').textContent = 'Reanudar';
    document.getElementById('header-sub').textContent = 'Sesión en pausa';
    updateStatus('En pausa', 'paused');
    updateRing();
  }

  function resumeTimer() {
    setState('running');
    document.getElementById('btn-main-label').textContent = 'Pausar';
    document.getElementById('header-sub').textContent = 'Sesión en curso…';
    updateStatus('Sesión en curso', 'running');

    interval = setInterval(() => {
      remaining = Math.max(remaining - 1, 0);
      updateRing();
      if (remaining === 0) {
        clearInterval(interval);
        interval = null;
        onFinish();
      }
    }, 1000);
  }

  function resetTimer() {
    clearInterval(interval);
    interval = null;
    startTime = null;
    remaining = TOTAL;
    setState('stopped');
    ring.style.strokeDashoffset = 0;
    ring.style.stroke = '#1565C0';
    document.getElementById('ring-time').textContent     = fmt(remaining);
    document.getElementById('ring-sublabel').textContent = 'selecciona duración';
    document.getElementById('btn-main-label').textContent = 'Iniciar sesión';
    document.getElementById('header-sub').textContent    = 'Configura y comienza';
    document.getElementById('alert-banner').style.display = 'none';
    document.getElementById('status-time').textContent   = '--:--';
    updateStatus('Listo para iniciar', '');
  }

  function onFinish() {
    setState('done');
    document.getElementById('btn-main-label').textContent = 'Nueva sesión';
    document.getElementById('header-sub').textContent = '¡Sesión completada!';
    updateStatus('Completado', 'done');
    ring.style.stroke = '#DC2626';

    // Notificación del navegador
    const notify = () => new Notification('⏰ ¡Tiempo agotado!', {
      body: 'Tu sesión ha concluido.',
      icon: 'https://cdn-icons-png.flaticon.com/512/2972/2972531.png'
    });

    if (Notification.permission === 'granted') {
      notify();
    } else if (Notification.permission !== 'denied') {
      Notification.requestPermission().then(p => { if (p === 'granted') notify(); });
    }
  }

  /* ── Init ───────────────────────────────────── */
  updateRing();
</script>
</body>
</html>
