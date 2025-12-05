<!doctype html>
<html lang="id">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Mini JUM'SCRE</title>
<style>
  :root {
    --bg:#f3f3f3;
  }
  html,body { height:100%; margin:0; font-family:system-ui,Segoe UI,Roboto,Arial; background:var(--bg); }
  .center {
    height:100%; display:flex; align-items:center; justify-content:center; gap:18px; flex-direction:column;
  }

  .card {
    background: white;
    padding:18px 22px;
    border-radius:12px;
    box-shadow: 0 6px 20px rgba(0,0,0,.12);
    text-align:center;
    width:min(420px,90%);
  }
  .fake-btn {
    display:inline-block;
    margin-top:12px;
    padding:10px 18px;
    border-radius:8px;
    cursor:pointer;
    user-select:none;
    background:#0ea5a4;
    color:white;
    font-weight:600;
  }
  .hint { font-size:13px; color:#555; margin-top:8px; }

  #scare {
    position:fixed; inset:0; display:none;
    align-items:center; justify-content:center;
    background:black; z-index:9999;
    overflow:hidden;
  }
  #scare img {
    max-width:150%;
    max-height:150%;
    transform:scale(1.05);
    transition: transform .25s ease;
    filter: drop-shadow(0 10px 20px rgba(0,0,0,.7));
  }

  #scare.show img {
    animation: scareZoom .35s ease forwards;
  }
  @keyframes scareZoom {
    0% { transform: scale(0.6) rotate(-6deg); opacity:0; }
    60% { transform: scale(1.15) rotate(3deg); opacity:1; }
    100% { transform: scale(1) rotate(0deg); opacity:1; }
  }

  .controls {
    position:fixed; top:10px; right:10px; z-index:10010;
  }
  .controls button {
    background:rgba(255,255,255,.12);
    color:white; border:0; padding:8px 10px; border-radius:6px; cursor:pointer;
  }

  footer { position:fixed; bottom:12px; left:12px; font-size:12px; color:#666; }
</style>
</head>
<body>

<div class="center">
  <div class="card" id="card">
    <h2>Mini Game: Tebak Gambar</h2>
    <p>Klik tombol di bawah untuk mulai. (Tampilan sederhana — tapi ada kejutan)</p>

    <div class="fake-btn" id="startBtn">Mulai Tebak</div>
    <div class="hint">Klik sekali lalu tunggu sebentar... atau klik lagi untuk mempercepat.</div>

    <div style="margin-top:12px; font-size:13px; color:#888">Ganti file gambar & audio untuk efek maksimal.</div>
  </div>
</div>

<div id="scare" aria-hidden="true">
  <div class="controls">
    <button id="stopBtn">Stop</button>
  </div>

  <img id="scareImg" src="scary.jpg" alt="scary" />

  <audio id="scream" src="scream.mp3" preload="auto"></audio>
</div>

<footer>Tip: pastikan file scary.jpg & scream.mp3 ada di folder yang sama.</footer>

<script>
(() => {
  const startBtn = document.getElementById('startBtn');
  const scare = document.getElementById('scare');
  const scream = document.getElementById('scream');
  const scareImg = document.getElementById('scareImg');
  const stopBtn = document.getElementById('stopBtn');

  const MIN_DELAY = 800;
  const MAX_DELAY = 3500;

  let timer = null;
  let shown = false;

  function randomDelay(min, max){
    return Math.floor(Math.random() * (max - min + 1)) + min;
  }

  function showScare() {
    if (shown) return;
    shown = true;

    scare.style.display = 'flex';

    requestAnimationFrame(() => {
      scare.classList.add('show');
      scream.currentTime = 0;

      const playPromise = scream.play();
      if (playPromise && playPromise.catch) {
        playPromise.catch(()=>{});
      }
    });

    setTimeout(hideScare, 4000);
  }

  function hideScare(){
    scare.classList.remove('show');
    setTimeout(() => {
      scare.style.display = 'none';
      scream.pause();
      shown = false;
    }, 350);
  }

  startBtn.addEventListener('click', () => {
    if (timer) {
      clearTimeout(timer);
      timer = null;
      showScare();
      return;
    }

    const delay = randomDelay(MIN_DELAY, MAX_DELAY);
    startBtn.textContent = 'Sedang menebak...';
    startBtn.style.opacity = '0.85';

    timer = setTimeout(() => {
      timer = null;
      startBtn.textContent = 'Mulai Tebak';
      showScare();
    }, delay);
  });

  scare.addEventListener('click', hideScare);
  stopBtn.addEventListener('click', hideScare);

  document.addEventListener('keydown', (ev) => {
    if (ev.key === 'Escape') {
      if (timer) { clearTimeout(timer); timer = null; startBtn.textContent='Mulai Tebak'; }
      hideScare();
    }
  });

  scareImg.addEventListener('error', () => {
    scareImg.style.display = 'none';
    scare.style.background = 'black';
  });

})();
</script>

</body>
</html>
