<!DOCTYPE html>
<html lang="tg">
<head>
  <!-- Танзимоти рамзгузорӣ ва мутобиқшавӣ ба экранҳои мобилӣ -->
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Air Mouse — Санҷиши Ишораи Даст дар Браузер</title>

  <!-- Пайваст кардани Tailwind CSS барои ороиши муосир ва мутобиқшаванда -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Пайваст кардани шрифи Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet" />

  <!-- Китобхонаҳои MediaPipe Hands ва Camera Utils барои шинохти даст дар браузер -->
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>

  <style>
    /* Услубҳои иловагӣ барои аниматсия, курсор ва оинаи камера */
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      overscroll-behavior: none;
      touch-action: none;
    }

    /* Оинаи зиндаи камераи пеш дар кунҷи экран */
    #video-preview {
      transform: scaleX(-1);
    }

    /* Курсори шинокунандаи ҳавоӣ */
    #air-cursor {
      position: fixed;
      top: 50%;
      left: 50%;
      width: 30px;
      height: 30px;
      border-radius: 9999px;
      background: rgba(56, 189, 248, 0.32);
      border: 3px solid #38bdf8;
      transform: translate(-50%, -50%);
      pointer-events: none;
      z-index: 9999;
      box-shadow: 0 0 18px rgba(56, 189, 248, 0.45);
      transition: width 0.12s ease, height 0.12s ease, background-color 0.12s ease, border-color 0.12s ease, box-shadow 0.12s ease, transform 0.12s ease;
    }

    /* Ҳолати часпидани ду ангушт (Pinch) */
    #air-cursor.pinched {
      width: 24px;
      height: 24px;
      background: rgba(250, 204, 21, 0.72);
      border-color: #facc15;
      box-shadow: 0 0 22px rgba(250, 204, 21, 0.85);
    }

    /* Дурахши сабз ҳангоми сар додан ва клик шудан */
    #air-cursor.click-flash {
      background: rgba(34, 197, 94, 0.92);
      border-color: #4ade80;
      box-shadow: 0 0 26px rgba(34, 197, 94, 0.95);
      transform: translate(-50%, -50%) scale(1.45);
    }

    /* Ҳолати ишора ба тугма (Hover) */
    .app-card.hovered {
      border-color: #38bdf8;
      background-color: rgba(2, 132, 199, 0.22);
      transform: scale(1.03);
      box-shadow: 0 10px 25px -5px rgba(56, 189, 248, 0.25);
    }

    /* Ҳолати пахшшуда / кликшуда (Clicked) */
    .app-card.clicked {
      background-color: rgba(34, 197, 94, 0.28);
      border-color: #4ade80;
      transform: scale(0.97);
      box-shadow: 0 10px 25px -5px rgba(74, 222, 128, 0.35);
    }
  </style>
</head>
<body class="bg-slate-950 text-slate-100 min-h-screen flex flex-col justify-between p-4 sm:p-6 select-none overflow-x-hidden">

  <!-- Сарлавҳа ва нишондиҳандаи вазъ -->
  <header class="w-full max-w-2xl mx-auto text-center space-y-2.5 z-10">
    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-sky-500/10 border border-sky-400/20 text-sky-300 text-xs font-medium">
      <span>✋</span>
      <span>Реҷаи санҷишии браузер (Бе насб кардани барнома)</span>
    </div>
    <h1 class="text-xl sm:text-2xl font-bold tracking-tight text-white">
      Air Mouse — Идоракунӣ бо ангуштон
    </h1>
    <div
      id="status"
      role="status"
      aria-live="polite"
      class="inline-flex items-center justify-center gap-2 px-4 py-2 rounded-2xl bg-slate-900/90 border border-slate-800 text-xs sm:text-sm text-slate-300 shadow-sm max-w-full"
    >
      <span id="status-dot" class="w-2.5 h-2.5 rounded-full bg-amber-400 animate-pulse shrink-0"></span>
      <span id="status-text">Камера фаъол шуда истодааст...</span>
    </div>
  </header>

  <!-- Шабакаи 2x2 аз барномаҳои озмоишӣ -->
  <main class="w-full max-w-xl mx-auto my-auto py-4 z-10">
    <div class="grid grid-cols-2 gap-3.5 sm:gap-5">
      <button
        type="button"
        data-name="Барномаи 1 (Камера)"
        class="app-card group flex flex-col items-center justify-center rounded-2xl bg-slate-900/90 border-2 border-slate-800 p-5 sm:p-7 text-center transition-all duration-150 focus:outline-none"
      >
        <span class="text-3xl sm:text-4xl mb-2.5 transition-transform duration-150 group-hover:scale-110" aria-hidden="true">📷</span>
        <span class="font-semibold text-sm sm:text-base text-slate-100">Барномаи 1</span>
        <span class="text-xs text-slate-400 mt-0.5">Камера</span>
      </button>

      <button
        type="button"
        data-name="Барномаи 2 (Паёмҳо)"
        class="app-card group flex flex-col items-center justify-center rounded-2xl bg-slate-900/90 border-2 border-slate-800 p-5 sm:p-7 text-center transition-all duration-150 focus:outline-none"
      >
        <span class="text-3xl sm:text-4xl mb-2.5 transition-transform duration-150 group-hover:scale-110" aria-hidden="true">💬</span>
        <span class="font-semibold text-sm sm:text-base text-slate-100">Барномаи 2</span>
        <span class="text-xs text-slate-400 mt-0.5">Паёмҳо</span>
      </button>

      <button
        type="button"
        data-name="Барномаи 3 (Танзимот)"
        class="app-card group flex flex-col items-center justify-center rounded-2xl bg-slate-900/90 border-2 border-slate-800 p-5 sm:p-7 text-center transition-all duration-150 focus:outline-none"
      >
        <span class="text-3xl sm:text-4xl mb-2.5 transition-transform duration-150 group-hover:scale-110" aria-hidden="true">⚙️</span>
        <span class="font-semibold text-sm sm:text-base text-slate-100">Барномаи 3</span>
        <span class="text-xs text-slate-400 mt-0.5">Танзимот</span>
      </button>

      <button
        type="button"
        data-name="Барномаи 4 (Мусиқӣ)"
        class="app-card group flex flex-col items-center justify-center rounded-2xl bg-slate-900/90 border-2 border-slate-800 p-5 sm:p-7 text-center transition-all duration-150 focus:outline-none"
      >
        <span class="text-3xl sm:text-4xl mb-2.5 transition-transform duration-150 group-hover:scale-110" aria-hidden="true">🎵</span>
        <span class="font-semibold text-sm sm:text-base text-slate-100">Барномаи 4</span>
        <span class="text-xs text-slate-400 mt-0.5">Мусиқӣ</span>
      </button>
    </div>

    <!-- Панели роҳнамо ва хатогиҳои эҳтимолии камера -->
    <div id="permission-help" class="hidden mt-4 rounded-2xl bg-rose-950/50 border border-rose-500/30 p-4 text-xs sm:text-sm text-rose-200 space-y-1.5">
      <div class="font-semibold text-rose-300">Чаро камера кушода нашуд?</div>
      <p id="error-detail" class="text-rose-200/90"></p>
      <p class="text-rose-300/80 text-xs">
        Боварӣ ҳосил кунед, ки саҳифа тавассути <b>HTTPS</b> ё <b>localhost</b> кушода шудааст ва дастрасӣ ба камераро дар танзимоти браузер иҷозат додаед.
      </p>
    </div>
  </main>

  <!-- Сабти амалҳо ва дастури кӯтоҳ дар поён -->
  <footer class="w-full max-w-2xl mx-auto z-10 pr-24 sm:pr-28">
    <div
      id="log"
      class="rounded-2xl bg-slate-900/90 border border-slate-800 px-4 py-3 text-xs sm:text-sm text-slate-300 leading-relaxed shadow-sm"
    >
      Ангушти калон ва ангушти ишоратро ба ҳам часпонед, курсорро ба болои тугма баред ва барои клик сар диҳед.
    </div>
  </footer>

  <!-- Пешнамоиши зиндаи камераи пеш дар кунҷи поёни рост -->
  <div class="fixed bottom-4 right-4 z-20 flex flex-col items-end gap-1">
    <video
      id="video-preview"
      playsinline
      autoplay
      muted
      class="w-20 h-28 sm:w-24 sm:h-32 rounded-2xl border-2 border-slate-700 object-cover bg-black shadow-xl"
    ></video>
    <span class="text-[10px] font-medium px-2 py-0.5 rounded-full bg-slate-900/90 text-slate-400 border border-slate-800">
      Камераи пеш
    </span>
  </div>

  <!-- Курсори шинокунандаи рӯи экран -->
  <div id="air-cursor" aria-hidden="true"></div>

  <script>
    // Гирифтани унсурҳои асосии DOM
    const videoEl = document.getElementById('video-preview');
    const cursorEl = document.getElementById('air-cursor');
    const statusDotEl = document.getElementById('status-dot');
    const statusTextEl = document.getElementById('status-text');
    const logEl = document.getElementById('log');
    const permissionHelpEl = document.getElementById('permission-help');
    const errorDetailEl = document.getElementById('error-detail');
    const cards = Array.from(document.querySelectorAll('.app-card'));

    // Тағйирёбандаҳои ҳолат барои идоракунии курсор ва клик
    let isPinching = false;
    let smoothX = window.innerWidth / 2;
    let smoothY = window.innerHeight / 2;
    const PINCH_THRESHOLD = 0.055; // Ҳадди фосилаи часпидани нӯги ду ангушт
    const SMOOTHING_FACTOR = 0.35; // Нармсозии ҳаракати курсор
    let clickCount = 0;

    // Ҷойгиркунии аввалияи курсор дар маркази экран
    cursorEl.style.left = `${smoothX}px`;
    cursorEl.style.top = `${smoothY}px`;

    /**
     * Навсозии матн ва ранги нишондиҳандаи вазъ
     */
    function setStatus(text, dotClass = 'bg-sky-400') {
      statusTextEl.textContent = text;
      statusDotEl.className = `w-2.5 h-2.5 rounded-full shrink-0 ${dotClass}`;
    }

    /**
     * Санҷидани он ки курсор дар болои кадом тугмаи шабака қарор дорад
     */
    function updateHoveredCard(x, y) {
      let hoveredCard = null;
      for (const card of cards) {
        const rect = card.getBoundingClientRect();
        const isInside = x >= rect.left && x <= rect.right && y >= rect.top && y <= rect.bottom;
        if (isInside) {
          card.classList.add('hovered');
          hoveredCard = card;
        } else {
          card.classList.remove('hovered');
        }
      }
      return hoveredCard;
    }

    /**
     * Иҷрои амали клик бо дурахши сабз ва сабти натиҷа дар лог
     */
    function performClick(x, y) {
      cursorEl.classList.add('click-flash');
      setTimeout(() => {
        cursorEl.classList.remove('click-flash');
      }, 200);

      const targetCard = updateHoveredCard(x, y);
      if (targetCard) {
        clickCount += 1;
        const appName = targetCard.getAttribute('data-name') || 'Барнома';
        targetCard.classList.add('clicked');
        setTimeout(() => {
          targetCard.classList.remove('clicked');
        }, 350);

        logEl.innerHTML = `✅ Клик анҷом ёфт: <strong class="text-emerald-400">${appName}</strong> · Шумораи кликҳо: <strong class="text-white">${clickCount}</strong>`;
      } else {
        logEl.innerHTML = `🖱️ Клик дар нуқтаи холӣ (<span class="text-slate-200">${Math.round(x)}, ${Math.round(y)}</span>) · Шумораи кликҳо: <strong class="text-white">${clickCount}</strong>`;
      }
    }

    /**
     * Коркарди натиҷаҳои MediaPipe Hands барои ҳар фрейми камера
     */
    function onHandResults(results) {
      try {
        const landmarksList = results.multiHandLandmarks;
        if (!landmarksList || landmarksList.length === 0) {
          if (isPinching) {
            isPinching = false;
            cursorEl.classList.remove('pinched');
          }
          updateHoveredCard(-999, -999);
          setStatus('Даст дида намешавад — дастро ба камераи пеш наздик кунед', 'bg-amber-400');
          return;
        }

        const landmarks = landmarksList[0];
        const thumbTip = landmarks[4]; // Нӯги ангушти калон (Landmark 4)
        const indexTip = landmarks[8]; // Нӯги ангушти ишорат (Landmark 8)

        if (!thumbTip || !indexTip) return;

        // Ҳисоб кардани фосилаи байни нӯги ду ангушт
        const dx = thumbTip.x - indexTip.x;
        const dy = thumbTip.y - indexTip.y;
        const distance = Math.hypot(dx, dy);

        // Нуқтаи миёнаи байни ду ангушт (бо оинакунии уфуқӣ барои мувофиқати табиӣ)
        const midNormalizedX = 1 - ((thumbTip.x + indexTip.x) / 2);
        const midNormalizedY = (thumbTip.y + indexTip.y) / 2;

        const targetX = Math.min(Math.max(midNormalizedX * window.innerWidth, 0), window.innerWidth);
        const targetY = Math.min(Math.max(midNormalizedY * window.innerHeight, 0), window.innerHeight);

        const pinchActive = distance < PINCH_THRESHOLD;

        if (pinchActive) {
          if (!isPinching) {
            isPinching = true;
            cursorEl.classList.add('pinched');
          }

          // Ҳаракати нарми курсор танҳо ҳангоми часпидани ду ангушт
          smoothX += (targetX - smoothX) * SMOOTHING_FACTOR;
          smoothY += (targetY - smoothY) * SMOOTHING_FACTOR;

          cursorEl.style.left = `${smoothX}px`;
          cursorEl.style.top = `${smoothY}px`;

          const activeCard = updateHoveredCard(smoothX, smoothY);
          if (activeCard) {
            const name = activeCard.getAttribute('data-name');
            setStatus(`🟡 Дар болои ${name} — барои клик сар диҳед`, 'bg-yellow-400');
          } else {
            setStatus('🟡 Ангуштон часпиданд — курсорро ба болои тугма баред', 'bg-yellow-400');
          }
        } else {
          if (isPinching) {
            // Сар додани ду ангушт пас аз часпидан -> Клик дар мавқеи ҷорӣ
            isPinching = false;
            cursorEl.classList.remove('pinched');
            setStatus('🟢 Сар дода шуд — Клик иҷро гардид!', 'bg-emerald-400');
            performClick(smoothX, smoothY);
          } else {
            updateHoveredCard(-999, -999);
            setStatus('✋ Даст шинохта шуд — ду ангуштро ба ҳам часпонед', 'bg-sky-400');
          }
        }
      } catch (err) {
        console.error('Хатогӣ ҳангоми коркарди даст:', err);
        setStatus('Хатогӣ ҳангоми таҳлили тасвир', 'bg-rose-500');
      }
    }

    /**
     * Оғоз кардани MediaPipe Hands ва камераи пеш
     */
    async function initAirMouse() {
      try {
        if (typeof Hands === 'undefined' || typeof Camera === 'undefined') {
          throw new Error('Китобхонаҳои MediaPipe бор нашуданд. Пайвасти интернетро санҷед.');
        }

        const hands = new Hands({
          locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
        });

        hands.setOptions({
          maxNumHands: 1,
          modelComplexity: 0,
          minDetectionConfidence: 0.6,
          minTrackingConfidence: 0.6
        });

        hands.onResults(onHandResults);

        const camera = new Camera(videoEl, {
          onFrame: async () => {
            try {
              await hands.send({ image: videoEl });
            } catch (frameErr) {
              console.warn('Хатогии фрейми камера:', frameErr);
            }
          },
          width: 480,
          height: 640,
          facingMode: 'user'
        });

        await camera.start();
        permissionHelpEl.classList.add('hidden');
        setStatus('Камера омода аст! Дастро ба камера нишон диҳед.', 'bg-emerald-400');
      } catch (err) {
        console.error('Хатогии оғози камера:', err);
        const message = err && err.message ? err.message : 'Дастрасӣ ба камера рад карда шуд ё дастнорас аст.';
        setStatus('❌ Камера дастнорас аст', 'bg-rose-500');
        errorDetailEl.textContent = `Тафсилот: ${message}`;
        permissionHelpEl.classList.remove('hidden');
        logEl.innerHTML = `<span class="text-rose-300">⚠️ Камера фаъол нашуд.</span> Барои санҷиши дастӣ метавонед тугмаҳоро бо ангушт ё муш низ пахш кунед.`;
      }
    }

    // Дастгирии клики муқаррарӣ бо ангушт/муш ҳамчун санҷиши иловагӣ
    cards.forEach((card) => {
      card.addEventListener('click', () => {
        clickCount += 1;
        const appName = card.getAttribute('data-name') || 'Барнома';
        card.classList.add('clicked');
        setTimeout(() => card.classList.remove('clicked'), 250);
        logEl.innerHTML = `✅ Клик анҷом ёфт: <strong class="text-emerald-400">${appName}</strong> · Шумораи кликҳо: <strong class="text-white">${clickCount}</strong>`;
      });
    });

    // Нигоҳ доштани курсор дар ҳудуди экран ҳангоми тағйири андозаи равзана
    window.addEventListener('resize', () => {
      smoothX = Math.min(Math.max(smoothX, 0), window.innerWidth);
      smoothY = Math.min(Math.max(smoothY, 0), window.innerHeight);
      cursorEl.style.left = `${smoothX}px`;
      cursorEl.style.top = `${smoothY}px`;
    });

    window.addEventListener('load', () => {
      initAirMouse();
    });
  </script>
</body>
</html>
```
