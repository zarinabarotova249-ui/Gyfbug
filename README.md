<!DOCTYPE html>
<html lang="tg">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no" />
  <title>Air Mouse Pro — Камераи Тоза ва Равшан</title>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/camera_utils/camera_utils.js" crossorigin="anonymous"></script>
  <script src="https://cdn.jsdelivr.net/npm/@mediapipe/hands/hands.js" crossorigin="anonymous"></script>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; font-family: system-ui, -apple-system, sans-serif; }
    body {
      background: #0b1120;
      color: #f8fafc;
      height: 100vh;
      overflow: hidden;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      padding: 14px;
    }
    header {
      text-align: center;
      z-index: 10;
    }
    header h1 {
      font-size: 1.15rem;
      color: #38bdf8;
      margin-bottom: 6px;
    }
    #status {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      background: #1e293b;
      font-size: 0.85rem;
      color: #e2e8f0;
      border: 1px solid #334155;
      max-width: 95%;
    }
    .controls {
      display: flex;
      justify-content: center;
      gap: 8px;
      margin-top: 8px;
      flex-wrap: wrap;
    }
    .ctrl-btn {
      background: #1e293b;
      color: #cbd5e1;
      border: 1px solid #475569;
      padding: 6px 12px;
      border-radius: 10px;
      font-size: 0.8rem;
      cursor: pointer;
    }
    .ctrl-btn.active {
      background: #0284c7;
      border-color: #38bdf8;
      color: #fff;
      font-weight: 600;
    }
    .grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 14px;
      max-width: 420px;
      width: 100%;
      margin: auto;
      z-index: 10;
    }
    .app-btn {
      background: #1e293b;
      border: 2px solid #334155;
      border-radius: 18px;
      padding: 22px 12px;
      text-align: center;
      font-size: 1rem;
      font-weight: 600;
      color: #e2e8f0;
      transition: transform 0.12s, border-color 0.12s, background 0.12s;
      user-select: none;
    }
    .app-btn.hovered {
      border-color: #38bdf8;
      background: rgba(2, 132, 199, 0.28);
      transform: scale(1.04);
    }
    .app-btn.clicked {
      background: #22c55e;
      border-color: #4ade80;
      color: #052e16;
      transform: scale(0.96);
    }
    .app-icon {
      font-size: 2rem;
      display: block;
      margin-bottom: 6px;
    }
    #log {
      text-align: center;
      font-size: 0.85rem;
      color: #cbd5e1;
      background: #1e293b;
      padding: 10px;
      border-radius: 12px;
      border: 1px solid #334155;
      z-index: 10;
    }
    .cam-box {
      position: fixed;
      bottom: 66px;
      right: 12px;
      width: 120px;
      height: 160px;
      border-radius: 14px;
      border: 2px solid #38bdf8;
      overflow: hidden;
      z-index: 20;
      background: #000;
      box-shadow: 0 6px 20px rgba(0, 0, 0, 0.6);
    }
    #processed-canvas {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transform: scaleX(-1);
      display: block;
    }
    #raw-video {
      display: none;
    }
    #air-cursor {
      position: fixed;
      top: 50%;
      left: 50%;
      width: 30px;
      height: 30px;
      border-radius: 50%;
      background: rgba(56, 189, 248, 0.35);
      border: 3px solid #38bdf8;
      transform: translate(-50%, -50%);
      pointer-events: none;
      z-index: 9999;
      transition: width 0.08s, height 0.08s, background 0.08s, border-color 0.08s;
    }
    #air-cursor.pinched {
      width: 24px;
      height: 24px;
      background: rgba(250, 204, 21, 0.7);
      border-color: #facc15;
      box-shadow: 0 0 16px #facc15;
    }
    #air-cursor.click-flash {
      background: rgba(34, 197, 94, 0.95);
      border-color: #22c55e;
      transform: translate(-50%, -50%) scale(1.45);
    }
  </style>
</head>
<body>

  <header>
    <h1>Air Mouse Pro — Камераи Тоза</h1>
    <div id="status">Камераи баландсифат омода мешавад...</div>
    <div class="controls">
      <button id="btn-boost" class="ctrl-btn active">☀️ Равшании баланд: ФАЪОЛ</button>
      <button id="btn-mode" class="ctrl-btn">🤏 Реҷа: Часпидан + Сар додан</button>
    </div>
  </header>

  <div class="grid">
    <div class="app-btn" data-name="Барномаи 1 (Камера)">
      <span class="app-icon">📷</span>Барномаи 1
    </div>
    <div class="app-btn" data-name="Барномаи 2 (Паёмҳо)">
      <span class="app-icon">💬</span>Барномаи 2
    </div>
    <div class="app-btn" data-name="Барномаи 3 (Танзимот)">
      <span class="app-icon">⚙️</span>Барномаи 3
    </div>
    <div class="app-btn" data-name="Барномаи 4 (Мусиқӣ)">
      <span class="app-icon">🎵</span>Барномаи 4
    </div>
  </div>

  <div id="log">Ду ангуштро (калон ва ишорат) часпонед, курсорро баред ва сар диҳед!</div>

  <div class="cam-box">
    <video id="raw-video" playsinline autoplay muted></video>
    <canvas id="processed-canvas"></canvas>
  </div>

  <div id="air-cursor"></div>

  <script>
    const videoEl = document.getElementById('raw-video');
    const canvasEl = document.getElementById('processed-canvas');
    const ctx = canvasEl.getContext('2d');
    const cursorEl = document.getElementById('air-cursor');
    const statusEl = document.getElementById('status');
    const logEl = document.getElementById('log');
    const btnBoost = document.getElementById('btn-boost');
    const btnMode = document.getElementById('btn-mode');
    const buttons = document.querySelectorAll('.app-btn');

    let lowLightBoost = true;
    let alwaysFollowMode = false;
    let isPinching = false;
    let smoothX = window.innerWidth / 2;
    let smoothY = window.innerHeight / 2;
    let clickCount = 0;

    const PINCH_START = 0.068;
    const PINCH_RELEASE = 0.085;

    btnBoost.addEventListener('click', () => {
      lowLightBoost = !lowLightBoost;
      btnBoost.classList.toggle('active', lowLightBoost);
      btnBoost.textContent = lowLightBoost
        ? '☀️ Равшании баланд: ФАЪОЛ'
        : '🌙 Равшании баланд: ХОМӮШ';
    });

    btnMode.addEventListener('click', () => {
      alwaysFollowMode = !alwaysFollowMode;
      btnMode.classList.toggle('active', alwaysFollowMode);
      btnMode.textContent = alwaysFollowMode
        ? '☝️ Реҷа: Ҳамеша ҳаракат + Клик'
        : '🤏 Реҷа: Часпидан + Сар додан';
    });

    function getHoveredButton(x, y) {
      let found = null;
      buttons.forEach(btn => {
        const rect = btn.getBoundingClientRect();
        if (x >= rect.left && x <= rect.right && y >= rect.top && y <= rect.bottom) {
          btn.classList.add('hovered');
          found = btn;
        } else {
          btn.classList.remove('hovered');
        }
      });
      return found;
    }

    function triggerClick(x, y) {
      cursorEl.classList.add('click-flash');
      setTimeout(() => cursorEl.classList.remove('click-flash'), 180);

      const targetBtn = getHoveredButton(x, y);
      if (targetBtn) {
        clickCount++;
        const name = targetBtn.getAttribute('data-name');
        targetBtn.classList.add('clicked');
        setTimeout(() => targetBtn.classList.remove('clicked'), 350);
        logEl.innerHTML = `✅ Клик шуд: <b>${name}</b> (Кликҳо: ${clickCount})`;
      } else {
        logEl.textContent = `Клик дар нуқтаи (${Math.round(x)}, ${Math.round(y)})`;
      }
    }

    function drawHandGuide(landmarks, pinched) {
      const w = canvasEl.width;
      const h = canvasEl.height;
      const thumb = landmarks[4];
      const index = landmarks[8];

      ctx.lineWidth = 3;
      ctx.strokeStyle = pinched ? '#facc15' : '#38bdf8';
      ctx.beginPath();
      ctx.moveTo(thumb.x * w, thumb.y * h);
      ctx.lineTo(index.x * w, index.y * h);
      ctx.stroke();

      [thumb, index].forEach(pt => {
        ctx.fillStyle = pinched ? '#22c55e' : '#f43f5e';
        ctx.beginPath();
        ctx.arc(pt.x * w, pt.y * h, 6, 0, Math.PI * 2);
        ctx.fill();
      });
    }

    let lastLandmarks = null;

    function onResults(results) {
      if (!results.multiHandLandmarks || results.multiHandLandmarks.length === 0) {
        lastLandmarks = null;
        statusEl.textContent = '✋ Дастро ба пеши камераи равшан нишон диҳед';
        return;
      }

      const landmarks = results.multiHandLandmarks[0];
      lastLandmarks = landmarks;

      const thumbTip = landmarks[4];
      const indexTip = landmarks[8];

      const distance = Math.hypot(thumbTip.x - indexTip.x, thumbTip.y - indexTip.y);

      const rawX = 1 - (thumbTip.x + indexTip.x) / 2;
      const rawY = (thumbTip.y + indexTip.y) / 2;
      const normX = Math.min(1, Math.max(0, (rawX - 0.15) / 0.70));
      const normY = Math.min(1, Math.max(0, (rawY - 0.15) / 0.70));

      const targetX = normX * window.innerWidth;
      const targetY = normY * window.innerHeight;

      const currentlyPinched = isPinching
        ? distance < PINCH_RELEASE
        : distance < PINCH_START;

      if (alwaysFollowMode) {
        smoothX += (targetX - smoothX) * 0.35;
        smoothY += (targetY - smoothY) * 0.35;
        cursorEl.style.left = `${smoothX}px`;
        cursorEl.style.top = `${smoothY}px`;
        getHoveredButton(smoothX, smoothY);
      }

      if (currentlyPinched) {
        if (!isPinching) {
          isPinching = true;
          cursorEl.classList.add('pinched');
          statusEl.textContent = '🟡 Ангуштон часпиданд — курсорро ҳаракат диҳед';
        }
        smoothX += (targetX - smoothX) * 0.35;
        smoothY += (targetY - smoothY) * 0.35;
        cursorEl.style.left = `${smoothX}px`;
        cursorEl.style.top = `${smoothY}px`;
        getHoveredButton(smoothX, smoothY);
      } else {
        if (isPinching) {
          isPinching = false;
          cursorEl.classList.remove('pinched');
          statusEl.textContent = '🟢 Сар дода шуд — КЛИК!';
          triggerClick(smoothX, smoothY);
        } else {
          statusEl.textContent = '✅ Даст шинохта шуд — ду ангуштро часпонед';
        }
      }
    }

    const hands = new Hands({
      locateFile: (file) => `https://cdn.jsdelivr.net/npm/@mediapipe/hands/${file}`
    });

    hands.setOptions({
      maxNumHands: 1,
      modelComplexity: 1,
      minDetectionConfidence: 0.45,
      minTrackingConfidence: 0.45
    });

    hands.onResults(onResults);

    async function startCleanCamera() {
      try {
        const stream = await navigator.mediaDevices.getUserMedia({
          audio: false,
          video: {
            facingMode: 'user',
            width: { ideal: 1280 },
            height: { ideal: 720 },
            frameRate: { ideal: 30 }
          }
        });

        videoEl.srcObject = stream;
        await videoEl.play();

        const track = stream.getVideoTracks()[0];
        if (track && track.getCapabilities) {
          const caps = track.getCapabilities();
          const advanced = [];
          if (caps.focusMode && caps.focusMode.includes('continuous')) {
            advanced.push({ focusMode: 'continuous' });
          }
          if (caps.exposureMode && caps.exposureMode.includes('continuous')) {
            advanced.push({ exposureMode: 'continuous' });
          }
          if (caps.whiteBalanceMode && caps.whiteBalanceMode.includes('continuous')) {
            advanced.push({ whiteBalanceMode: 'continuous' });
          }
          if (advanced.length > 0) {
            track.applyConstraints({ advanced }).catch(() => {});
          }
        }

        statusEl.textContent = 'Камераи HD фаъол шуд! Дастро нишон диҳед.';

        let busy = false;
        async function processFrame() {
          if (videoEl.readyState >= 2) {
            if (canvasEl.width !== videoEl.videoWidth || canvasEl.height !== videoEl.videoHeight) {
              canvasEl.width = videoEl.videoWidth || 640;
              canvasEl.height = videoEl.videoHeight || 480;
            }

            ctx.save();
            ctx.filter = lowLightBoost
              ? 'brightness(1.35) contrast(1.22) saturate(1.1)'
              : 'none';
            ctx.drawImage(videoEl, 0, 0, canvasEl.width, canvasEl.height);
            ctx.restore();

            if (lastLandmarks) {
              drawHandGuide(lastLandmarks, isPinching);
            }

            if (!busy) {
              busy = true;
              try {
                await hands.send({ image: canvasEl });
              } catch (e) {}
              busy = false;
            }
          }
          requestAnimationFrame(processFrame);
        }

        requestAnimationFrame(processFrame);
      } catch (err) {
        statusEl.textContent = '❌ Хатогии камера: ' + err.message;
        logEl.textContent = 'Боварӣ ҳосил кунед, ки саҳифа бо HTTPS кушода шудааст ва иҷозати камера фаъол аст.';
      }
    }

    startCleanCamera();
  </script>
</body>
</html>
