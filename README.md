# Christmas-card-Here’s the updated standalone HTML. It adds animated snow, a click-to-toggle generated melody, local photo upload, PNG download, and PDF export through the browser’s print dialog. Photos stay on your device and aren’t included in the share link.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Merry Christmas Greeting Card</title>
  <style>
    :root {
      --bg-dark: #07131d;
      --bg-mid: #102a3c;
      --gold: #ffd166;
      --cream: #fff8eb;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      min-height: 100vh;
      font-family: system-ui, -apple-system, Segoe UI, Roboto, sans-serif;
      background: radial-gradient(circle at top, var(--bg-mid), var(--bg-dark) 75%);
      color: var(--cream);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 20px;
      overflow-x: hidden;
    }

    #snow {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 4;
    }

    .lights {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      display: flex;
      justify-content: space-around;
      padding: 8px 12px;
      pointer-events: none;
      z-index: 5;
    }

    .bulb {
      width: 12px;
      height: 18px;
      border-radius: 50%;
      animation: blink 1.6s infinite alternate;
    }

    .bulb:nth-child(4n+1) { background: #ff595e; box-shadow: 0 0 12px #ff595e; }
    .bulb:nth-child(4n+2) { background: #ffca3a; box-shadow: 0 0 12px #ffca3a; animation-delay: .3s; }
    .bulb:nth-child(4n+3) { background: #8ac926; box-shadow: 0 0 12px #8ac926; animation-delay: .6s; }
    .bulb:nth-child(4n) { background: #4cc9f0; box-shadow: 0 0 12px #4cc9f0; animation-delay: .9s; }

    @keyframes blink {
      from { opacity: .45; }
      to { opacity: 1; }
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
      justify-content: center;
      margin-bottom: 18px;
      z-index: 10;
    }

    button, a.btn {
      border: none;
      border-radius: 999px;
      padding: 10px 16px;
      font-weight: 600;
      cursor: pointer;
      text-decoration: none;
      font-size: 14px;
      transition: transform .15s ease, opacity .15s ease;
    }

    button:hover, a.btn:hover { transform: translateY(-1px); }
    button:focus-visible, a.btn:focus-visible, input:focus-visible {
      outline: 3px solid var(--gold);
      outline-offset: 3px;
    }

    .btn-gold { background: var(--gold); color: #1b1b1b; }
    .btn-green { background: #25d366; color: #082112; }
    .btn-ghost { background: rgba(255,255,255,.14); color: var(--cream); }

    .scene {
      width: min(440px, 95vw);
      perspective: 1200px;
      z-index: 6;
    }

    .card {
      background: linear-gradient(160deg, #163a2d, #0d221b);
      border: 2px solid rgba(255, 209, 102, .45);
      border-radius: 24px;
      padding: 28px 24px;
      box-shadow: 0 24px 60px rgba(0,0,0,.55);
      text-align: center;
      position: relative;
    }

    .decor {
      font-size: 32px;
      letter-spacing: 8px;
      margin-bottom: 10px;
    }

    .tree {
      font-size: 64px;
      line-height: 1;
      margin: 6px 0 12px;
      filter: drop-shadow(0 0 16px rgba(255, 209, 102, .45));
    }

    h1 {
      font-size: 28px;
      color: var(--gold);
      margin-bottom: 6px;
    }

    .recipient {
      font-size: 22px;
      font-weight: 700;
      margin-bottom: 12px;
      overflow-wrap: anywhere;
    }

    .photo-frame {
      display: none;
      margin: 0 auto 14px;
      width: min(100%, 300px);
      aspect-ratio: 4 / 3;
      overflow: hidden;
      border: 2px solid rgba(255, 209, 102, .65);
      border-radius: 14px;
      background: rgba(0,0,0,.2);
    }

    .photo-frame.visible { display: block; }

    .photo-frame img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .message {
      font-size: 15px;
      line-height: 1.6;
      color: var(--cream);
      background: rgba(0,0,0,.22);
      padding: 14px;
      border-radius: 14px;
      margin-bottom: 14px;
      overflow-wrap: anywhere;
    }

    .sender {
      font-size: 14px;
      opacity: .9;
      overflow-wrap: anywhere;
    }

    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0,0,0,.65);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 20;
    }

    .modal-backdrop.open { display: flex; }

    .modal {
      width: min(400px, 100%);
      background: #102430;
      border: 1px solid rgba(255,255,255,.2);
      border-radius: 18px;
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .modal label { font-size: 13px; opacity: .9; }

    .modal input, .modal textarea {
      width: 100%;
      padding: 10px 12px;
      border-radius: 10px;
      border: 1px solid rgba(255,255,255,.2);
      background: rgba(0,0,0,.3);
      color: #fff;
      font-family: inherit;
    }

    .photo-help {
      display: block;
      margin-top: 5px;
      font-size: 12px;
      opacity: .75;
    }

    .toast {
      position: fixed;
      bottom: 20px;
      background: #1f2937;
      color: #fff;
      padding: 10px 16px;
      border-radius: 999px;
      font-size: 13px;
      opacity: 0;
      transform: translateY(10px);
      transition: all .25s ease;
      z-index: 30;
      pointer-events: none;
    }

    .toast.show { opacity: 1; transform: translateY(0); }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after {
        animation-duration: .01ms !important;
        animation-iteration-count: 1 !important;
        scroll-behavior: auto !important;
        transition-duration: .01ms !important;
      }
    }

    @media print {
      @page { margin: 0.5in; }

      body {
        display: block;
        min-height: auto;
        padding: 0;
        color: #fff;
        background: #0d221b !important;
        print-color-adjust: exact;
        -webkit-print-color-adjust: exact;
      }

      .controls, .lights, #snow, .modal-backdrop, .toast { display: none !important; }

      .scene {
        width: 100%;
        max-width: 7in;
        margin: 0 auto;
      }

      .card {
        box-shadow: none;
        break-inside: avoid;
      }
    }
  </style>
</head>
<body>
  <canvas id="snow" aria-hidden="true"></canvas>
  <div class="lights" id="lights" aria-hidden="true"></div>

  <div class="controls">
    <button class="btn-gold" id="openEditor" type="button">Change Name</button>
    <button class="btn-ghost" id="photoBtn" type="button">Add Photo</button>
    <button class="btn-ghost" id="removePhotoBtn" type="button" hidden>Remove Photo</button>
    <button class="btn-ghost" id="musicBtn" type="button" aria-pressed="false">Play Music</button>
    <button class="btn-ghost" id="downloadBtn" type="button">Download PNG</button>
    <button class="btn-ghost" id="printBtn" type="button">Save as PDF</button>
    <button class="btn-ghost" id="copyBtn" type="button">Copy Link</button>
    <a class="btn btn-green" id="waBtn" target="_blank" rel="noopener">Share on WhatsApp</a>
    <input id="photoInput" type="file" accept="image/*" hidden />
  </div>

  <main class="scene">
    <section class="card" id="card">
      <div class="decor">🦌 🍬 🍭</div>
      <div class="tree">🎄</div>
      <h1>Merry Christmas</h1>
      <div class="recipient" id="toDisplay">Dear Friend</div>
      <div class="photo-frame" id="photoFrame">
        <img id="photoDisplay" alt="Photo added to the Christmas card" />
      </div>
      <p class="message" id="msgDisplay">
        May your days sparkle with warm lights, sweet candy canes, and endless joy.
      </p>
      <div class="sender" id="fromDisplay">With love, Someone Special</div>
    </section>
  </main>

  <div class="modal-backdrop" id="modal" role="dialog" aria-modal="true" aria-labelledby="modalTitle">
    <form class="modal" id="editorForm">
      <h3 id="modalTitle">Customize Card</h3>
      <div>
        <label for="toInput">Recipient Name</label>
        <input id="toInput" required maxlength="40" />
      </div>
      <div>
        <label for="fromInput">Your Name</label>
        <input id="fromInput" required maxlength="40" />
      </div>
      <div>
        <label for="msgInput">Message</label>
        <textarea id="msgInput" rows="3" maxlength="220"></textarea>
      </div>
      <div style="display:flex;gap:8px;justify-content:flex-end;">
        <button type="button" class="btn-ghost" id="closeEditor">Cancel</button>
        <button type="submit" class="btn-gold">Save &amp; Update Link</button>
      </div>
    </form>
  </div>

  <div class="toast" id="toast" role="status" aria-live="polite"></div>

  <script>
    const lightsEl = document.getElementById('lights');
    for (let i = 0; i < 18; i++) {
      const bulb = document.createElement('div');
      bulb.className = 'bulb';
      lightsEl.appendChild(bulb);
    }

    const defaults = {
      to: 'Dear Friend',
      from: 'Someone Special',
      msg: 'May your days sparkle with warm lights, sweet candy canes, and endless joy.'
    };

    function showToast(text) {
      const toast = document.getElementById('toast');
      toast.textContent = text;
      toast.classList.add('show');
      setTimeout(() => toast.classList.remove('show'), 2400);
    }

    function readState() {
      const rawHash = location.hash.startsWith('#') ? location.hash.slice(1) : '';
      const params = new URLSearchParams(rawHash || location.search);
      return {
        to: (params.get('to') || defaults.to).slice(0, 40),
        from: (params.get('from') || defaults.from).slice(0, 40),
        msg: (params.get('msg') || defaults.msg).slice(0, 220)
      };
    }

    function buildShareUrl(state) {
      const params = new URLSearchParams({
        to: state.to,
        from: state.from,
        msg: state.msg
      });
      const base = location.origin && location.origin !== 'null'
        ? `${location.origin}${location.pathname}`
        : location.href.split('#')[0].split('?')[0];
      return `${base}#${params.toString()}`;
    }

    function render(state) {
      document.getElementById('toDisplay').textContent = `Dear ${state.to}`;
      document.getElementById('fromDisplay').textContent = `With love, ${state.from}`;
      document.getElementById('msgDisplay').textContent = state.msg;

      const shareUrl = buildShareUrl(state);
      const waText = encodeURIComponent(`🎄 Merry Christmas ${state.to}! Open your card: ${shareUrl}`);
      document.getElementById('waBtn').href = `https://wa.me/?text=${waText}`;
    }

    async function copyText(text) {
      try {
        if (navigator.clipboard && window.isSecureContext) {
          await navigator.clipboard.writeText(text);
          return true;
        }
      } catch (_) {}

      const textarea = document.createElement('textarea');
      textarea.value = text;
      textarea.style.position = 'fixed';
      textarea.style.opacity = '0';
      document.body.appendChild(textarea);
      textarea.select();
      const copied = document.execCommand('copy');
      document.body.removeChild(textarea);
      return copied;
    }

    let currentState = readState();
    let photoDataUrl = '';
    render(currentState);

    const modal = document.getElementById('modal');
    const photoFrame = document.getElementById('photoFrame');
    const photoDisplay = document.getElementById('photoDisplay');

    document.getElementById('openEditor').onclick = () => {
      document.getElementById('toInput').value = currentState.to;
      document.getElementById('fromInput').value = currentState.from;
      document.getElementById('msgInput').value = currentState.msg;
      modal.classList.add('open');
      document.getElementById('toInput').focus();
    };

    document.getElementById('closeEditor').onclick = () => modal.classList.remove('open');

    modal.addEventListener('click', (event) => {
      if (event.target === modal) modal.classList.remove('open');
    });

    document.addEventListener('keydown', (event) => {
      if (event.key === 'Escape') modal.classList.remove('open');
    });

    document.getElementById('editorForm').onsubmit = (event) => {
      event.preventDefault();
      currentState = {
        to: document.getElementById('toInput').value.trim() || defaults.to,
        from: document.getElementById('fromInput').value.trim() || defaults.from,
        msg: document.getElementById('msgInput').value.trim() || defaults.msg
      };

      const nextUrl = buildShareUrl(currentState);
      try {
        history.replaceState(null, '', nextUrl);
      } catch (_) {
        location.hash = nextUrl.split('#')[1];
      }

      render(currentState);
      modal.classList.remove('open');
      showToast('Card updated!');
    };

    document.getElementById('copyBtn').onclick = async () => {
      const copied = await copyText(buildShareUrl(currentState));
      showToast(copied ? 'Link copied!' : 'Copy manually from address bar');
    };

    document.getElementById('photoBtn').onclick = () => {
      document.getElementById('photoInput').click();
    };

    document.getElementById('photoInput').addEventListener('change', (event) => {
      const file = event.target.files[0];
      if (!file) return;

      if (!file.type.startsWith('image/')) {
        showToast('Choose an image file.');
        event.target.value = '';
        return;
      }

      if (file.size > 8 * 1024 * 1024) {
        showToast('Choose an image smaller than 8 MB.');
        event.target.value = '';
        return;
      }

      const reader = new FileReader();
      reader.onload = () => {
        photoDataUrl = reader.result;
        photoDisplay.src = photoDataUrl;
        photoFrame.classList.add('visible');
        document.getElementById('removePhotoBtn').hidden = false;
        document.getElementById('photoBtn').textContent = 'Change Photo';
        showToast('Photo added to your card.');
      };
      reader.onerror = () => showToast('Could not read that image.');
      reader.readAsDataURL(file);
    });

    document.getElementById('removePhotoBtn').onclick = () => {
      photoDataUrl = '';
      photoDisplay.removeAttribute('src');
      photoFrame.classList.remove('visible');
      document.getElementById('removePhotoBtn').hidden = true;
      document.getElementById('photoBtn').textContent = 'Add Photo';
      document.getElementById('photoInput').value = '';
    };

    document.getElementById('printBtn').onclick = () => window.print();

    function drawWrappedText(ctx, text, x, y, maxWidth, lineHeight) {
      const words = text.split(/\s+/);
      let line = '';
      const lines = [];

      for (const word of words) {
        const testLine = line ? `${line} ${word}` : word;
        if (ctx.measureText(testLine).width > maxWidth && line) {
          lines.push(line);
          line = word;
        } else {
          line = testLine;
        }
      }
      if (line) lines.push(line);

      lines.forEach((item, index) => ctx.fillText(item, x, y + index * lineHeight));
      return y + lines.length * lineHeight;
    }

    function drawCoverImage(ctx, image, x, y, width, height) {
      const scale = Math.max(width / image.width, height / image.height);
      const sourceWidth = width / scale;
      const sourceHeight = height / scale;
      const sourceX = (image.width - sourceWidth) / 2;
      const sourceY = (image.height - sourceHeight) / 2;

      ctx.save();
      ctx.beginPath();
      ctx.roundRect(x, y, width, height, 18);
      ctx.clip();
      ctx.drawImage(image, sourceX, sourceY, sourceWidth, sourceHeight, x, y, width, height);
      ctx.restore();
    }

    document.getElementById('downloadBtn').onclick = () => {
      const canvas = document.createElement('canvas');
      canvas.width = 1000;
      canvas.height = 1200;
      const ctx = canvas.getContext('2d');

      const background = ctx.createLinearGradient(0, 0, 1000, 1200);
      background.addColorStop(0, '#163a2d');
      background.addColorStop(1, '#07131d');
      ctx.fillStyle = background;
      ctx.fillRect(0, 0, canvas.width, canvas.height);

      ctx.strokeStyle = 'rgba(255, 209, 102, .7)';
      ctx.lineWidth = 6;
      ctx.roundRect(35, 35, 930, 1130, 38);
      ctx.stroke();

      ctx.textAlign = 'center';
      ctx.fillStyle = '#fff8eb';
      ctx.font = '48px system-ui, sans-serif';
      ctx.fillText('🦌  🍬  🍭', 500, 140);
      ctx.font = '100px system-ui, sans-serif';
      ctx.fillText('🎄', 500, 270);

      ctx.fillStyle = '#ffd166';
      ctx.font = 'bold 58px system-ui, sans-serif';
      ctx.fillText('Merry Christmas', 500, 370);

      ctx.fillStyle = '#fff8eb';
      ctx.font = 'bold 42px system-ui, sans-serif';
      drawWrappedText(ctx, `Dear ${currentState.to}`, 500, 435, 820, 52);

      let contentY = 500;
      if (photoDataUrl) {
        const image = new Image();
        image.onload = () => {
          drawCoverImage(ctx, image, 225, contentY, 550, 310);
          finishPngExport(canvas);
        };
        image.onerror = () => showToast('Could not include the photo in the PNG.');
        image.src = photoDataUrl;
      } else {
        finishPngExport(canvas);
      }

      function finishPngExport(exportCanvas) {
        const exportCtx = exportCanvas.getContext('2d');
        let y = contentY;

        if (photoDataUrl) y += 350;

        exportCtx.fillStyle = 'rgba(0, 0, 0, .22)';
        exportCtx.roundRect(105, y, 790, 190, 22);
        exportCtx.fill();

        exportCtx.fillStyle = '#fff8eb';
        exportCtx.font = '30px system-ui, sans-serif';
        drawWrappedText(exportCtx, currentState.msg, 500, y + 55, 710, 42);

        exportCtx.font = '26px system-ui, sans-serif';
        exportCtx.fillStyle = '#fff8eb';
        drawWrappedText(exportCtx, `With love, ${currentState.from}`, 500, 1085, 820, 38);

        exportCanvas.toBlob((blob) => {
          if (!blob) {
            showToast('Could not create the PNG.');
            return;
          }
          const link = document.createElement('a');
          link.href = URL.createObjectURL(blob);
          link.download = 'christmas-greeting-card.png';
          link.click();
          URL.revokeObjectURL(link.href);
        }, 'image/png');
      }
    };

    let audioContext = null;
    let musicTimer = null;
    let noteIndex = 0;
    const melody = [523.25, 659.25, 783.99, 659.25, 587.33, 698.46, 783.99, 698.46,
                    523.25, 659.25, 783.99, 880, 783.99, 698.46, 659.25, 587.33];

    function playNote(frequency) {
      if (!audioContext || !frequency) return;

      const oscillator = audioContext.createOscillator();
      const gain = audioContext.createGain();
      const now = audioContext.currentTime;

      oscillator.type = 'sine';
      oscillator.frequency.value = frequency;
      gain.gain.setValueAtTime(0.0001, now);
      gain.gain.exponentialRampToValueAtTime(0.08, now + 0.03);
      gain.gain.exponentialRampToValueAtTime(0.0001, now + 0.34);

      oscillator.connect(gain);
      gain.connect(audioContext.destination);
      oscillator.start(now);
      oscillator.stop(now + 0.36);
    }

    async function toggleMusic() {
      const button = document.getElementById('musicBtn');

      if (musicTimer) {
        clearInterval(musicTimer);
        musicTimer = null;
        if (audioContext) {
          await audioContext.close();
          audioContext = null;
        }
        button.textContent = 'Play Music';
        button.setAttribute('aria-pressed', 'false');
        return;
      }

      const AudioContextClass = window.AudioContext || window.webkitAudioContext;
      if (!AudioContextClass) {
        showToast('Audio is not supported in this browser.');
        return;
      }

      try {
        audioContext = new AudioContextClass();
        await audioContext.resume();
        noteIndex = 0;
        playNote(melody[noteIndex++]);
        musicTimer = setInterval(() => {
          playNote(melody[noteIndex % melody.length]);
          noteIndex++;
        }, 400);
        button.textContent = 'Stop Music';
        button.setAttribute('aria-pressed', 'true');
      } catch (_) {
        if (audioContext) await audioContext.close();
        audioContext = null;
        showToast('Could not start music in this browser.');
      }
    }

    document.getElementById('musicBtn').onclick = toggleMusic;

    const snowCanvas = document.getElementById('snow');
    const snowCtx = snowCanvas.getContext('2d');
    const reducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
    let snowflakes = [];
    let snowFrame = 0;

    function resizeSnow() {
      const pixelRatio = Math.min(window.devicePixelRatio || 1, 2);
      snowCanvas.width = window.innerWidth * pixelRatio;
      snowCanvas.height = window.innerHeight * pixelRatio;
      snowCtx.setTransform(pixelRatio, 0, 0, pixelRatio, 0, 0);
      snowflakes = Array.from({ length: Math.min(90, Math.floor(window.innerWidth / 12)) }, () => ({
        x: Math.random() * window.innerWidth,
        y: Math.random() * window.innerHeight,
        radius: Math.random() * 2.5 + 1,
        speed: Math.random() * 1.1 + 0.4,
        drift: Math.random() * 0.6 - 0.3
      }));
    }

    function animateSnow() {
      snowCtx.clearRect(0, 0, window.innerWidth, window.innerHeight);
      snowCtx.fillStyle = 'rgba(255, 255, 255, .8)';

      for (const flake of snowflakes) {
        snowCtx.beginPath();
        snowCtx.arc(flake.x, flake.y, flake.radius, 0, Math.PI * 2);
        snowCtx.fill();
        flake.y += flake.speed;
        flake.x += flake.drift;

        if (flake.y > window.innerHeight + flake.radius) {
          flake.y = -flake.radius;
          flake.x = Math.random() * window.innerWidth;
        }
        if (flake.x < 0) flake.x = window.innerWidth;
        if (flake.x > window.innerWidth) flake.x = 0;
      }

      snowFrame = requestAnimationFrame(animateSnow);
    }

    if (!reducedMotion) {
      resizeSnow();
      animateSnow();
      window.addEventListener('resize', resizeSnow);
    }

    window.addEventListener('hashchange', () => {
      currentState = readState();
      render(currentState);
    });
  </script>
</body>
</html>
```
