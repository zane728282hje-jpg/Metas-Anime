# Metas-Anime

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Metas de Animes — Zane 2026</title>
  <style>
    :root {
      --bg: #0b0f19;
      --panel: #131a2a;
      --card: #182136;
      --border: #2a3756;
      --text: #eef2ff;
      --muted: #9fb0d3;
      --accent: #6366f1;
      --accent-2: #22d3ee;
      --ok: #22c55e;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: var(--bg);
      color: var(--text);
      padding: 20px;
      position: relative;
      overflow-x: hidden;
    }

    .watermark-layer {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
      opacity: 0.055;
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 48px;
      padding: 32px;
      transform: rotate(-18deg) scale(1.15);
    }
    .watermark-item {
      font-size: 20px;
      font-weight: 800;
      letter-spacing: 0.14em;
      text-align: center;
      user-select: none;
      white-space: nowrap;
    }

    .app {
      position: relative;
      z-index: 1;
      max-width: 1080px;
      margin: 0 auto;
    }

    .topbar {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 16px;
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      align-items: center;
      justify-content: space-between;
      margin-bottom: 14px;
    }

    .title-wrap h1 { margin: 0; font-size: 22px; }
    .title-wrap p { margin: 4px 0 0; color: var(--muted); font-size: 13px; }

    .auth-box, .audio-box {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
    }

    input, button, label.btn {
      border-radius: 9px;
      border: 1px solid var(--border);
      font-size: 13px;
      padding: 8px 12px;
      color: var(--text);
      background: var(--card);
    }

    input[type="password"], input[type="text"] { min-width: 180px; }

    button, label.btn {
      cursor: pointer;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      text-decoration: none;
    }
    button.primary { background: var(--accent); border-color: transparent; }
    button.ok { background: #14532d; border-color: #22c55e55; }
    button:disabled, label.btn.disabled {
      opacity: 0.45;
      cursor: not-allowed;
      pointer-events: none;
    }

    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      align-items: center;
      margin-bottom: 14px;
    }

    .deco-strip {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      align-items: center;
      justify-content: center;
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 10px 14px;
      margin-bottom: 14px;
    }
    .deco-strip img {
      height: 44px;
      width: auto;
      object-fit: contain;
      border-radius: 8px;
      background: #0d1322;
      padding: 4px;
      border: 1px solid #24314f;
    }

    .progress-card {
      background: var(--panel);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 14px 16px;
      margin-bottom: 18px;
    }
    .progress-head {
      display: flex;
      justify-content: space-between;
      font-size: 13px;
      margin-bottom: 8px;
      color: var(--muted);
    }
    .bar {
      height: 10px;
      background: #0d1322;
      border-radius: 999px;
      overflow: hidden;
    }
    .bar > div {
      height: 100%;
      width: 0%;
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      transition: width 0.25s ease;
    }

    .section-title {
      margin: 22px 0 12px;
      font-size: 16px;
      color: var(--accent-2);
      border-bottom: 1px solid var(--border);
      padding-bottom: 6px;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .section-title img {
      height: 26px;
      object-fit: contain;
      border-radius: 6px;
      background: #0d1322;
      padding: 2px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(310px, 1fr));
      gap: 14px;
    }

    .card {
      position: relative;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }

    .cover-wrap {
      position: relative;
      height: 170px;
      background: #0c1220;
      overflow: hidden;
    }
    .cover-wrap img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      display: block;
    }

    .hud-row {
      position: absolute;
      top: 10px;
      left: 10px;
      right: 10px;
      z-index: 2;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 8px;
    }

    .status-badge, .lock-badge {
      padding: 4px 9px;
      border-radius: 999px;
      font-size: 11px;
      font-weight: 700;
      background: rgba(11, 15, 25, 0.9);
      border: 1px solid var(--border);
      white-space: nowrap;
    }
    .status-badge.done { color: #86efac; border-color: #22c55e88; }
    .status-badge.doing { color: #67e8f9; border-color: #22d3ee88; }
    .lock-badge.unlocked { color: #86efac; border-color: #22c55e88; }
    .lock-badge.locked { color: #fcd34d; border-color: #f59e0b88; }

    .card-body {
      padding: 14px;
      display: flex;
      flex-direction: column;
      gap: 10px;
      flex: 1;
    }

    .check-row {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      gap: 6px;
    }
    .check-line {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
    }
    .check-line input[type="checkbox"] {
      width: 18px;
      height: 18px;
      accent-color: var(--ok);
    }
    .anime-title { font-weight: 700; font-size: 15px; }
    .anime-goal { font-size: 12px; color: var(--muted); }

    .ep-box {
      background: #101728;
      border: 1px solid #24314f;
      border-radius: 10px;
      padding: 10px;
    }
    .ep-top {
      display: flex;
      justify-content: space-between;
      font-size: 12px;
      color: var(--accent-2);
      font-weight: 700;
      margin-bottom: 8px;
    }
    .ep-controls {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 8px;
      margin-bottom: 8px;
    }
    .ep-controls label {
      display: flex;
      flex-direction: column;
      gap: 4px;
      font-size: 11px;
      color: var(--muted);
    }
    .ep-controls input[type="number"] {
      width: 100%;
      padding: 6px 8px;
      min-width: 0;
    }
    .ep-buttons {
      display: flex;
      gap: 6px;
      align-items: center;
    }
    .ep-buttons input[type="range"] {
      flex: 1;
      padding: 0;
      border: 0;
      background: transparent;
    }

    .cover-actions {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      margin-top: auto;
    }
    .cover-actions input[type="text"] {
      flex: 1;
      min-width: 120px;
      padding: 6px 8px;
      font-size: 12px;
    }

    .status-msg {
      margin-top: 12px;
      font-size: 13px;
      color: var(--accent-2);
      min-height: 20px;
    }

    .footer-wm {
      margin-top: 24px;
      text-align: center;
      font-size: 12px;
      color: var(--muted);
      letter-spacing: 0.08em;
    }

    @media print {
      body { background: #fff; color: #111; padding: 8px; }
      .auth-box, .toolbar, .cover-actions, .ep-buttons, .audio-box { display: none !important; }
      .card, .progress-card, .topbar, .ep-box, .deco-strip { background: #fff; border-color: #ccc; color: #111; }
      .hud-row { display: none; }
      .watermark-layer { opacity: 0.12; color: #111; }
    }
  </style>
</head>
<body>
  <div class="watermark-layer" aria-hidden="true">
    <div class="watermark-item">ZANE 2026</div>
    <div class="watermark-item">GEMINI 2026</div>
    <div class="watermark-item">ZANE 2026</div>
    <div class="watermark-item">GEMINI 2026</div>
    <div class="watermark-item">ZANE 2026</div>
    <div class="watermark-item">GEMINI 2026</div>
    <div class="watermark-item">ZANE 2026</div>
    <div class="watermark-item">GEMINI 2026</div>
    <div class="watermark-item">ZANE 2026</div>
  </div>

  <div class="app">
    <div class="topbar">
      <div class="title-wrap">
        <h1>Metas de Animes</h1>
        <p>Visualizacao livre • Edicao protegida por senha (7865) • Backup JSON vinculado</p>
      </div>
      <div class="auth-box">
        <input id="passwordInput" type="password" placeholder="Digite a senha para editar" />
        <button id="unlockBtn" class="primary" type="button">Desbloquear</button>
        <button id="lockBtn" type="button" style="display:none;">Bloquear</button>
      </div>
    </div>

    <div class="toolbar">
      <button id="linkBackupBtn" type="button">Vincular / Abrir Backup JSON</button>
      <button id="createBackupBtn" type="button">Criar Novo Backup JSON</button>
      <label class="btn" id="importLabel" for="importFile">Importar JSON</label>
      <input id="importFile" type="file" accept="application/json" style="display:none;" />
      <button id="addAnimeBtn" class="primary" type="button">+ Adicionar Novo Anime</button>
      <button id="printBtn" class="ok" type="button">Salvar como PDF / Imprimir</button>
      <div class="audio-box">
        <button id="audioToggleBtn" type="button">Tocar Musica</button>
        <label class="btn" for="audioFile">Carregar MP3</label>
        <input id="audioFile" type="file" accept="audio/*" style="display:none;" />
        <input id="audioVolume" type="range" min="0" max="1" step="0.05" value="0.5" title="Volume" />
      </div>
    </div>

    <div class="deco-strip" aria-label="Decoracao">
      <img src="./imagens/280193.jpg" alt="Livro" onerror="this.style.display='none'" />
      <img src="./imagens/280191.jpg" alt="Coroa" onerror="this.style.display='none'" />
      <img src="./imagens/280190.jpg" alt="Exclamacao" onerror="this.style.display='none'" />
      <img src="./imagens/280189.jpg" alt="Rei" onerror="this.style.display='none'" />
      <img src="./imagens/280192.jpg" alt="Coracao" onerror="this.style.display='none'" />
    </div>

    <div class="progress-card">
      <div class="progress-head">
        <span id="progressLabel">0 de 6 concluidos</span>
        <span id="progressPct">0%</span>
      </div>
      <div class="bar"><div id="progressBar"></div></div>
    </div>

    <h2 class="section-title">
      <img src="./imagens/280191.jpg" alt="" onerror="this.style.display='none'" />
      Metas Principais
    </h2>
    <div id="mainGrid" class="grid"></div>

    <h2 class="section-title">
      <img src="./imagens/280193.jpg" alt="" onerror="this.style.display='none'" />
      Meta Bonus (Talvez)
    </h2>
    <div id="bonusGrid" class="grid"></div>

    <div id="statusMsg" class="status-msg"></div>
    <div class="footer-wm">ZANE 2026 • GEMINI 2026</div>
  </div>

  <audio id="bgAudio" loop preload="none">
    <source src="./musica.mp3" type="audio/mpeg" />
  </audio>

  <script>
    const PASS_CODE = "7865";
    const STORAGE_KEY = "metas_animes_gh_pages_v2";
    const BACKUP_FILENAME = "metas_animes_backup.json";

    function makeSvgCover(title, subtitle, c1, c2) {
      const svg = `<svg xmlns="http://www.w3.org/2000/svg" width="600" height="320" viewBox="0 0 600 320">
        <defs>
          <linearGradient id="g" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stop-color="${c1}"/>
            <stop offset="100%" stop-color="${c2}"/>
          </linearGradient>
        </defs>
        <rect width="600" height="320" fill="url(#g)"/>
        <circle cx="510" cy="65" r="95" fill="#ffffff" fill-opacity="0.08"/>
        <text x="32" y="150" fill="#ffffff" font-family="system-ui,sans-serif" font-size="34" font-weight="800">${title}</text>
        <text x="32" y="192" fill="#e2e8f0" font-family="system-ui,sans-serif" font-size="18">${subtitle}</text>
        <text x="32" y="288" fill="#ffffff" fill-opacity="0.55" font-family="system-ui,sans-serif" font-size="13">ZANE 2026 • GEMINI 2026</text>
      </svg>`;
      return "data:image/svg+xml;charset=UTF-8," + encodeURIComponent(svg);
    }

    const DEFAULT_ITEMS = [
      {
        id: "gachiakuta",
        section: "main",
        title: "Gachiakuta",
        goal: "T1 E11 ao T1 E24 — Concluido",
        checked: true,
        season: 1,
        episode: 24,
        cover: "./imagens/gachiakuta.jpg",
        fallback: makeSvgCover("GACHIAKUTA", "Meta Concluida • T1 E24", "#312e81", "#0f766e")
      },
      {
        id: "demon-slayer",
        section: "main",
        title: "Demon Slayer (Kimetsu no Yaiba)",
        goal: "T4 E01 ao T5 E08",
        checked: false,
        season: 4,
        episode: 1,
        cover: "./imagens/demon-slayer.jpg",
        fallback: makeSvgCover("DEMON SLAYER", "Meta: T4 E01 ao T5 E08", "#7f1d1d", "#1e1b4b")
      },
      {
        id: "vinland-saga",
        section: "main",
        title: "Vinland Saga",
        goal: "T1 E11 ao T2 E24",
        checked: false,
        season: 1,
        episode: 11,
        cover: "./imagens/vinland-saga.jpg",
        fallback: makeSvgCover("VINLAND SAGA", "Meta: T1 E11 ao T2 E24", "#0f766e", "#1e293b")
      },
      {
        id: "record-of-ragnarok",
        section: "main",
        title: "Record of Ragnarok (Shuumatsu no Valkyrie)",
        goal: "T2 E11 ao T3 E15",
        checked: false,
        season: 2,
        episode: 11,
        cover: "./imagens/record-of-ragnarok.jpg",
        fallback: makeSvgCover("RECORD OF RAGNAROK", "Meta: T2 E11 ao T3 E15", "#78350f", "#172554")
      },
      {
        id: "bleach-tybw",
        section: "main",
        title: "Bleach: Thousand-Year Blood War",
        goal: "T3 E01 ao T4 E10",
        checked: false,
        season: 3,
        episode: 1,
        cover: "./imagens/bleach-tybw.jpg",
        fallback: makeSvgCover("BLEACH TYBW", "Meta: T3 E01 ao T4 E10", "#1e3a8a", "#090d16")
      },
      {
        id: "fire-force",
        section: "bonus",
        title: "Fire Force (Enen no Shouboutai)",
        goal: "T1 E05 ao T3 E25 (Opcional)",
        checked: false,
        season: 1,
        episode: 5,
        cover: "./imagens/fire-force.jpg",
        fallback: makeSvgCover("FIRE FORCE", "Bonus: T1 E05 ao T3 E25", "#9a3412", "#311042")
      }
    ];

    let isUnlocked = false;
    let state = loadState();
    let backupFileHandle = null;

    function cloneDefaults() {
      return DEFAULT_ITEMS.map(d => ({ ...d }));
    }

    function loadState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return cloneDefaults();
        const parsed = JSON.parse(raw);
        if (!Array.isArray(parsed) || !parsed.length) return cloneDefaults();
        return parsed.map(x => {
          const def = DEFAULT_ITEMS.find(d => d.id === x.id);
          return {
            id: x.id || ("custom-" + Math.random().toString(36).slice(2, 8)),
            section: x.section === "bonus" ? "bonus" : "main",
            title: x.title || (def ? def.title : "Anime"),
            goal: x.goal || (def ? def.goal : "Meta personalizada"),
            checked: Boolean(x.checked),
            season: Number(x.season ?? 0),
            episode: Number(x.episode ?? 0),
            cover: x.cover || (def ? def.cover : makeSvgCover(x.title || "ANIME", "Capa", "#1e293b", "#0f172a")),
            fallback: def ? def.fallback : makeSvgCover(x.title || "ANIME", "ZANE 2026", "#1e293b", "#0f172a")
          };
        });
      } catch {
        return cloneDefaults();
      }
    }

    async function writeLinkedBackup() {
      if (!backupFileHandle) return;
      try {
        const writable = await backupFileHandle.createWritable();
        await writable.write(JSON.stringify(state, null, 2));
        await writable.close();
      } catch {
        setStatus("Nao foi possivel gravar automaticamente no arquivo vinculado.");
      }
    }

    function saveState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      } catch {
        setStatus("Aviso: limite do localStorage atingido.");
      }
      if (backupFileHandle) {
        writeLinkedBackup();
      }
    }

    function setStatus(msg) {
      document.getElementById("statusMsg").textContent = msg;
    }

    function clamp(val, min, max) {
      const n = Number(val);
      if (Number.isNaN(n)) return min;
      return Math.max(min, Math.min(max, Math.round(n)));
    }

    function compressImageFile(file, callback) {
      const reader = new FileReader();
      reader.onload = () => {
        const img = new Image();
        img.onload = () => {
          const maxW = 640;
          const scale = img.width > maxW ? maxW / img.width : 1;
          const canvas = document.createElement("canvas");
          canvas.width = Math.max(1, Math.round(img.width * scale));
          canvas.height = Math.max(1, Math.round(img.height * scale));
          const ctx = canvas.getContext("2d");
          ctx.drawImage(img, 0, 0, canvas.width, canvas.height);
          callback(canvas.toDataURL("image/jpeg", 0.78));
        };
        img.onerror = () => callback(String(reader.result || ""));
        img.src = String(reader.result || "");
      };
      reader.readAsDataURL(file);
    }

    function updateProgress() {
      const total = state.length;
      const done = state.filter(x => x.checked).length;
      const pct = total ? Math.round((done / total) * 100) : 0;
      document.getElementById("progressLabel").textContent = `${done} de ${total} concluidos`;
      document.getElementById("progressPct").textContent = `${pct}%`;
      document.getElementById("progressBar").style.width = `${pct}%`;
    }

    function renderCard(item) {
      const card = document.createElement("article");
      card.className = "card";

      const coverWrap = document.createElement("div");
      coverWrap.className = "cover-wrap";

      const hud = document.createElement("div");
      hud.className = "hud-row";

      const statusBadge = document.createElement("div");
      statusBadge.className = `status-badge ${item.checked ? "done" : "doing"}`;
      statusBadge.textContent = item.checked ? "Concluido" : "Em andamento";

      const lockBadge = document.createElement("div");
      lockBadge.className = `lock-badge ${isUnlocked ? "unlocked" : "locked"}`;
      lockBadge.textContent = isUnlocked ? "Editavel" : "Bloqueado";

      hud.append(statusBadge, lockBadge);
      coverWrap.appendChild(hud);

      const img = document.createElement("img");
      img.src = item.cover;
      img.alt = `Capa de ${item.title}`;
      img.onerror = () => {
        if (item.fallback && img.src !== item.fallback) img.src = item.fallback;
      };
      coverWrap.appendChild(img);
      card.appendChild(coverWrap);

      const body = document.createElement("div");
      body.className = "card-body";

      const checkRow = document.createElement("div");
      checkRow.className = "check-row";

      const checkLine = document.createElement("div");
      checkLine.className = "check-line";

      const cb = document.createElement("input");
      cb.type = "checkbox";
      cb.checked = Boolean(item.checked);
      cb.disabled = !isUnlocked;
      cb.addEventListener("change", () => {
        item.checked = cb.checked;
        saveState();
        renderAll();
      });

      const titleEl = document.createElement("div");
      titleEl.className = "anime-title";
      titleEl.textContent = item.title;
      checkLine.append(cb, titleEl);

      const goalEl = document.createElement("div");
      goalEl.className = "anime-goal";
      goalEl.textContent = item.goal;

      checkRow.append(checkLine, goalEl);
      body.appendChild(checkRow);

      const epBox = document.createElement("div");
      epBox.className = "ep-box";
      epBox.innerHTML = `
        <div class="ep-top">
          <span>Onde parei</span>
          <span class="ep-readout">T${item.season} • E${String(item.episode).padStart(2, "0")} / 100</span>
        </div>
      `;

      const controls = document.createElement("div");
      controls.className = "ep-controls";

      const sLabel = document.createElement("label");
      sLabel.textContent = "Temporada (0-50)";
      const sInput = document.createElement("input");
      sInput.type = "number";
      sInput.min = 0;
      sInput.max = 50;
      sInput.value = item.season;
      sInput.disabled = !isUnlocked;

      const eLabel = document.createElement("label");
      eLabel.textContent = "Episodio (0-100)";
      const eInput = document.createElement("input");
      eInput.type = "number";
      eInput.min = 0;
      eInput.max = 100;
      eInput.value = item.episode;
      eInput.disabled = !isUnlocked;

      sLabel.appendChild(sInput);
      eLabel.appendChild(eInput);
      controls.append(sLabel, eLabel);
      epBox.appendChild(controls);

      const btnRow = document.createElement("div");
      btnRow.className = "ep-buttons";
      const minusBtn = document.createElement("button");
      minusBtn.type = "button";
      minusBtn.textContent = "-";
      minusBtn.disabled = !isUnlocked;

      const slider = document.createElement("input");
      slider.type = "range";
      slider.min = 0;
      slider.max = 100;
      slider.value = item.episode;
      slider.disabled = !isUnlocked;

      const plusBtn = document.createElement("button");
      plusBtn.type = "button";
      plusBtn.textContent = "+";
      plusBtn.disabled = !isUnlocked;

      const readout = epBox.querySelector(".ep-readout");
      function syncEp(newSeason, newEp) {
        item.season = clamp(newSeason, 0, 50);
        item.episode = clamp(newEp, 0, 100);
        sInput.value = item.season;
        eInput.value = item.episode;
        slider.value = item.episode;
        readout.textContent = `T${item.season} • E${String(item.episode).padStart(2, "0")} / 100`;
        saveState();
      }

      sInput.addEventListener("change", () => syncEp(sInput.value, item.episode));
      eInput.addEventListener("change", () => syncEp(item.season, eInput.value));
      slider.addEventListener("input", () => syncEp(item.season, slider.value));
      minusBtn.addEventListener("click", () => syncEp(item.season, item.episode - 1));
      plusBtn.addEventListener("click", () => syncEp(item.season, item.episode + 1));

      btnRow.append(minusBtn, slider, plusBtn);
      epBox.appendChild(btnRow);
      body.appendChild(epBox);

      const coverActions = document.createElement("div");
      coverActions.className = "cover-actions";
      const urlInput = document.createElement("input");
      urlInput.type = "text";
      urlInput.placeholder = "URL da capa...";
      urlInput.disabled = !isUnlocked;

      const applyUrlBtn = document.createElement("button");
      applyUrlBtn.type = "button";
      applyUrlBtn.textContent = "Aplicar";
      applyUrlBtn.disabled = !isUnlocked;
      applyUrlBtn.addEventListener("click", () => {
        const val = urlInput.value.trim();
        if (!val) return;
        item.cover = val;
        img.src = val;
        saveState();
        setStatus(`Capa de ${item.title} atualizada.`);
      });

      const fileId = `file-${item.id}`;
      const fileLabel = document.createElement("label");
      fileLabel.className = `btn ${isUnlocked ? "" : "disabled"}`;
      fileLabel.htmlFor = fileId;
      fileLabel.textContent = "Trocar capa";

      const fileInput = document.createElement("input");
      fileInput.type = "file";
      fileInput.accept = "image/*";
      fileInput.id = fileId;
      fileInput.style.display = "none";
      fileInput.disabled = !isUnlocked;
      fileInput.addEventListener("change", () => {
        const f = fileInput.files && fileInput.files[0];
        if (!f) return;
        compressImageFile(f, dataUrl => {
          if (!dataUrl) return;
          item.cover = dataUrl;
          img.src = dataUrl;
          saveState();
          setStatus(backupFileHandle ? `Foto salva no arquivo vinculado (${item.title}).` : `Imagem salva em ${item.title}.`);
        });
      });

      coverActions.append(urlInput, applyUrlBtn, fileLabel, fileInput);
      body.appendChild(coverActions);

      card.appendChild(body);
      return card;
    }

    function renderAll() {
      const mainGrid = document.getElementById("mainGrid");
      const bonusGrid = document.getElementById("bonusGrid");
      mainGrid.innerHTML = "";
      bonusGrid.innerHTML = "";

      state.forEach(item => {
        const el = renderCard(item);
        if (item.section === "bonus") bonusGrid.appendChild(el);
        else mainGrid.appendChild(el);
      });

      document.getElementById("addAnimeBtn").disabled = !isUnlocked;
      document.getElementById("importFile").disabled = !isUnlocked;
      document.getElementById("importLabel").classList.toggle("disabled", !isUnlocked);
      document.getElementById("lockBtn").style.display = isUnlocked ? "inline-flex" : "none";
      document.getElementById("unlockBtn").style.display = isUnlocked ? "none" : "inline-flex";

      updateProgress();
    }

    document.getElementById("unlockBtn").addEventListener("click", () => {
      const val = document.getElementById("passwordInput").value.trim();
      if (val === PASS_CODE) {
        isUnlocked = true;
        setStatus("Desbloqueado para edicao.");
        renderAll();
      } else {
        setStatus("Senha incorreta.");
      }
    });

    document.getElementById("lockBtn").addEventListener("click", () => {
      isUnlocked = false;
      document.getElementById("passwordInput").value = "";
      setStatus("Modo privado ativado (somente leitura).");
      renderAll();
    });

    document.getElementById("linkBackupBtn").addEventListener("click", async () => {
      if (window.showOpenFilePicker) {
        try {
          const [handle] = await window.showOpenFilePicker({
            types: [{ description: "JSON Backup", accept: { "application/json": [".json"] } }]
          });
          backupFileHandle = handle;
          const file = await handle.getFile();
          const text = await file.text();
          const parsed = JSON.parse(text);
          if (Array.isArray(parsed) && parsed.length) {
            state = parsed;
            localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
            renderAll();
          }
          setStatus(`Vinculado a ${file.name}. Alteracoes salvas sempre nele.`);
          return;
        } catch {
          setStatus("Selecao de arquivo cancelada.");
          return;
        }
      }
      document.getElementById("importFile").click();
    });

    document.getElementById("createBackupBtn").addEventListener("click", async () => {
      if (window.showSaveFilePicker) {
        try {
          const handle = await window.showSaveFilePicker({
            suggestedName: BACKUP_FILENAME,
            types: [{ description: "JSON Backup", accept: { "application/json": [".json"] } }]
          });
          backupFileHandle = handle;
          await writeLinkedBackup();
          setStatus(`Arquivo ${handle.name} criado e vinculado.`);
          return;
        } catch {
          setStatus("Criacao cancelada.");
          return;
        }
      }
      const blob = new Blob([JSON.stringify(state, null, 2)], { type: "application/json" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = BACKUP_FILENAME;
      document.body.appendChild(a);
      a.click();
      a.remove();
      setTimeout(() => URL.revokeObjectURL(url), 1000);
      setStatus("Backup JSON baixado.");
    });

    document.getElementById("importFile").addEventListener("change", e => {
      if (!isUnlocked) return;
      const f = e.target.files && e.target.files[0];
      if (!f) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(String(reader.result || "[]"));
          if (!Array.isArray(parsed)) throw new Error();
          state = parsed;
          saveState();
          renderAll();
          setStatus("Backup JSON importado.");
        } catch {
          setStatus("Arquivo JSON invalido.");
        }
      };
      reader.readAsText(f);
    });

    document.getElementById("addAnimeBtn").addEventListener("click", () => {
      if (!isUnlocked) return;
      const title = prompt("Nome do novo anime:");
      if (!title || !title.trim()) return;
      const goal = prompt("Meta (ex: T1 E01 ao T1 E12):") || "Meta personalizada";
      const section = confirm("OK = Metas Principais | Cancelar = Meta Bonus") ? "main" : "bonus";
      const newItem = {
        id: "anime-" + Date.now(),
        section,
        title: title.trim(),
        goal: goal.trim(),
        checked: false,
        season: 1,
        episode: 1,
        cover: makeSvgCover(title.trim().toUpperCase(), goal.trim(), "#1e1b4b", "#0f766e"),
        fallback: makeSvgCover(title.trim().toUpperCase(), "ZANE 2026", "#1e1b4b", "#0f766e")
      };
      state.push(newItem);
      saveState();
      renderAll();
      setStatus(`Anime "${newItem.title}" adicionado.`);
    });

    document.getElementById("printBtn").addEventListener("click", () => {
      window.print();
    });

    const bgAudio = document.getElementById("bgAudio");
    const audioToggleBtn = document.getElementById("audioToggleBtn");
    const audioVolume = document.getElementById("audioVolume");
    bgAudio.volume = Number(audioVolume.value);

    audioToggleBtn.addEventListener("click", async () => {
      if (bgAudio.paused) {
        try {
          await bgAudio.play();
          audioToggleBtn.textContent = "Pausar Musica";
        } catch {
          setStatus("Coloque musica.mp3 na pasta ou use 'Carregar MP3'.");
        }
      } else {
        bgAudio.pause();
        audioToggleBtn.textContent = "Tocar Musica";
      }
    });

    document.getElementById("audioFile").addEventListener("change", e => {
      const f = e.target.files && e.target.files[0];
      if (!f) return;
      bgAudio.src = URL.createObjectURL(f);
      bgAudio.play().then(() => {
        audioToggleBtn.textContent = "Pausar Musica";
      }).catch(() => {});
    });

    audioVolume.addEventListener("input", () => {
      bgAudio.volume = Number(audioVolume.value);
    });

    renderAll();
  </script>
</body>
</html>