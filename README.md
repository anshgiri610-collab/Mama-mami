# Mama-mami<!--
File: Mama-Mami-Anniversary-Website.html
How to use:
1) Replace the placeholder images in the `images/` folder (or point the <img> src to your URLs).
2) Replace `audio/shayari.mp3` with your recorded shayari (MP3). If autoplay is blocked by browser, user can click the big play button.
3) Edit the PERSONAL MESSAGE and SHAYARI_TEXT below inside the <section id="message">.
4) To publish: create a GitHub repo named <username>.github.io, add this file as index.html and push. GitHub Pages will serve it at https://<username>.github.io

Notes:
- Browsers often block autoplay with sound. The page shows a large play button if autoplay is blocked.
- Keep audio file <= 5MB for fast loading.
-->

<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>Happy Anniversary — मामा & मामी</title>
  <style>
    :root{--accent:#ff6b81;--bg:#0f1724}
    *{box-sizing:border-box}
    body{margin:0;font-family:system-ui,-apple-system,'Segoe UI',Roboto,'Noto Sans',"Helvetica Neue",Arial;background:linear-gradient(180deg,#071019 0%, #0f1724 100%);color:#fff;min-height:100vh;display:grid;place-items:center;padding:20px}
    .card{width:100%;max-width:980px;background:linear-gradient(180deg, rgba(255,255,255,0.03), rgba(255,255,255,0.02));border-radius:14px;box-shadow:0 10px 30px rgba(2,6,23,0.7);overflow:hidden;display:grid;grid-template-columns:1fr 420px;gap:0}
    .left{padding:36px 40px;display:flex;flex-direction:column;gap:20px}
    .right{background:url('images/placeholder-couple.jpg') center/cover no-repeat;min-height:420px}
    h1{margin:0;font-size:28px;letter-spacing:0.2px}
    p.lead{margin:0;font-size:16px;opacity:0.95}
    .message{background:rgba(255,255,255,0.02);padding:18px;border-radius:10px}
    .meta{display:flex;gap:12px;align-items:center}
    .meta .badge{background:linear-gradient(90deg,var(--accent),#ff9aa2);padding:8px 12px;border-radius:999px;font-weight:700}
    .gallery{display:flex;gap:10px;flex-wrap:wrap}
    .gallery img{width:calc(50% - 5px);height:80px;object-fit:cover;border-radius:8px}
    .footer{display:flex;align-items:center;justify-content:space-between;margin-top:6px}
    .playbtn{background:var(--accent);border:none;padding:14px 20px;border-radius:999px;font-weight:700;color:#111;cursor:pointer}
    .small{font-size:13px;opacity:0.9}
    /* Responsive */
    @media (max-width:880px){
      .card{grid-template-columns:1fr;}
      .right{min-height:240px}
      .gallery img{height:72px}
    }
    /* Center overlay play if autoplay blocked */
    .overlay-play{position:absolute;inset:0;display:grid;place-items:center;background:linear-gradient(180deg, rgba(2,6,23,0.5), rgba(2,6,23,0.35));}
    .big-play{background:rgba(255,255,255,0.06);border:2px solid rgba(255,255,255,0.08);padding:24px;border-radius:999px;cursor:pointer}
    .big-play h2{margin:0;font-size:18px}
  </style>
</head>
<body>
  <div class="card" id="card">
    <div class="left">
      <div class="meta">
        <div class="badge">Happy Anniversary</div>
        <div class="small">For: मामा ❤️ मामी</div>
      </div>

      <h1>आपकी कहानी, हमारी दुआ — Anniversary मुबारक हो</h1>
      <p class="lead">नीचे मेरा छोटा सा digital letter और शायरी है — प्ले बटन दबाकर सुनिएगा।</p>

      <div class="message">
        <!-- EDIT THIS MESSAGE -->
        <p id="message">मामा–मामी, आपकी जोड़ी हम सब के लिए inspiration है। आपकी हँसी, आपका साथ और आपकी दोस्ती हमेशा हमारे दिल को गर्म रखती है।
        आज के इस ख़ास दिन की ढेरों शुभकामनाएँ — हमेशा यूँ ही हँसते रहिए और साथ निभाते रहिए।</p>

        <!-- SHAYARI TEXT (displayed) -->
        <blockquote id="shayari" style="margin:14px 0 0 0;padding-left:12px;border-left:3px solid rgba(255,255,255,0.04);opacity:0.95">
          "तेरी हर एक मुस्कान मेरी दुनिया रोशन कर दे,\nतेरे साथ हर सुबह मेरे लिए ही खास हो जाए।"
          <div style="margin-top:8px;font-size:13px;opacity:0.85">— With love, Ashvin</div>
        </blockquote>
      </div>

      <div style="display:flex;gap:12px;align-items:center;margin-top:8px">
        <button class="playbtn" id="playBtn">Play Shayari</button>
        <div class="small">Autoplay may be blocked on some browsers — use the Play button.</div>
      </div>

      <div style="margin-top:12px">
        <div class="small" style="opacity:0.9;margin-bottom:8px">Photo Gallery</div>
        <div class="gallery">
          <img src="images/photo1.jpg" alt="photo1">
          <img src="images/photo2.jpg" alt="photo2">
          <img src="images/photo3.jpg" alt="photo3">
          <img src="images/photo4.jpg" alt="photo4">
        </div>
      </div>

      <div class="footer">
        <div class="small">Presented with ❤️ by Ashvin</div>
        <div class="small">Anniversary • <span id="year"></span></div>
      </div>
    </div>

    <div class="right" id="rightCol">
      <!-- right side shows large photo. overlay used if autoplay blocked -->
      <div class="overlay-play" id="overlay" style="display:none">
        <div style="text-align:center">
          <div class="big-play" id="bigPlay">
            <h2>Play Shayari</h2>
            <div style="margin-top:6px;font-size:13px;opacity:0.9">(Click to start the audio)</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- AUDIO: replace audio/shayari.mp3 with your file -->
  <audio id="audio" src="audio/shayari.mp3" preload="auto"></audio>

  <script>
    // Populate year
    document.getElementById('year').textContent = new Date().getFullYear();

    const audio = document.getElementById('audio');
    const playBtn = document.getElementById('playBtn');
    const overlay = document.getElementById('overlay');
    const bigPlay = document.getElementById('bigPlay');

    // Try autoplay, fallback to showing overlay
    function tryAutoplay(){
      const playPromise = audio.play();
      if(playPromise !== undefined){
        playPromise.then(()=>{
          // autoplay worked
          overlay.style.display='none';
          playBtn.textContent='Playing...';
        }).catch(()=>{
          // blocked — show overlay and rely on user-click
          overlay.style.display='grid';
          playBtn.textContent='Play Shayari';
        });
      }
    }

    // On page load, try autoplay after small delay
    window.addEventListener('load', ()=>{ setTimeout(tryAutoplay, 250); });

    function startAudio(){
      audio.play().then(()=>{
        overlay.style.display='none';
        playBtn.textContent='Playing...';
      }).catch(()=>{
        overlay.style.display='grid';
      });
    }

    playBtn.addEventListener('click', ()=>{
      startAudio();
    });
    bigPlay.addEventListener('click', ()=>{
      startAudio();
    });

    // Pause/resume toggle on audio end
    audio.addEventListener('ended', ()=>{ playBtn.textContent='Play Shayari'; });
  </script>
</body>
</html>
