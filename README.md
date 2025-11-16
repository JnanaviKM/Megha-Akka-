<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>Happy Birthday Megha Akka 🎂✨</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;600;700&family=Sacramento&display=swap" rel="stylesheet">
<style>
  :root{
    --bg1: #fff0fb;
    --bg2: #54319f;
    --accent: #3b292d;
    --accent-2: #463139;
    --gold: #544c3b;
    --glass: rgba(255,255,255,0.35);
  }
  *{box-sizing:border-box}
  html,body{height:100%;margin:0;font-family:Poppins,system-ui,Arial;background:linear-gradient(135deg,var(--bg1),var(--bg2));}
  body{display:flex;align-items:center;justify-content:center;padding:30px;overflow:hidden}

  /* container */
  .card{
    width:min(980px,96%);
    background:linear-gradient(180deg,rgba(255,255,255,0.55),rgba(255,255,255,0.25));
    border-radius:20px;
    padding:28px;
    position:relative;
    box-shadow:0 20px 50px rgba(200,120,160,0.15);
    backdrop-filter: blur(6px) saturate(120%);
    border:1px solid rgba(255,255,255,0.6);
    overflow:hidden;
  }

  /* sparkling frame */
  .card:before{
    content:'';position:absolute;inset:-2px;background:conic-gradient(from 120deg,#ffd0ea, #ffe7f3, #ffd0ea 40%, transparent 60%);
    filter:blur(30px);opacity:0.6;z-index:0;
  }
  .card-inner{position:relative;z-index:2;display:grid;grid-template-columns: 1fr 380px;gap:20px;align-items:center}

  /* left */
  .left{padding:18px}
  h1{font-size:2.6rem;margin:0 0 8px;color:#fff;text-shadow:0 6px 18px rgba(255,133,162,0.35);font-weight:700}
  .subtitle{font-family:'Sacramento',cursive;font-size:1.4rem;color:#fff;margin-bottom:14px;text-shadow:0 6px 16px rgba(255,181,208,0.2)}

  .message{background:linear-gradient(180deg,rgba(255,255,255,0.08),rgba(200, 168, 12, 0.03));padding:18px;border-radius:14px;border:1px solid rgba(255,255,255,0.35);color:#fff;line-height:1.5}
  .message p{margin:0}
  .cta-row{display:flex;gap:12px;margin-top:16px}
  .btn{padding:10px 16px;border-radius:30px;border:none;cursor:pointer;font-weight:600}
  .btn-pink{background:linear-gradient(90deg,var(--accent),var(--accent-2));color:rgb(28, 23, 23);box-shadow:0 8px 22px rgba(255,133,162,0.28)}
  .btn-soft{background:rgba(255,255,255,0.12);color:rgb(24, 9, 9);border:1px solid rgba(255,255,255,0.2)}

  /* right column - cake + balloons */
  .right{display:flex;flex-direction:column;align-items:center}
  .cake{
    width:240px;height:240px;border-radius:20px;background:linear-gradient(180deg,#fff,#ffeef7);display:flex;align-items:center;justify-content:center;position:relative;box-shadow:0 18px 40px rgba(255,150,180,0.12);
  }
  /* layers */
  .cake .plate{position:absolute;bottom:-18px;width:320px;height:60px;background:linear-gradient(180deg,#fff7f9,#ffdbe6);border-radius:40px}
  .cake .layer{width:170px;height:32px;background:linear-gradient(180deg,#ffe6f1,#ffd4e8);border-radius:12px;position:absolute;left:50%;transform:translateX(-50%)}
  .cake .l1{bottom:46px}
  .cake .l2{bottom:78px;width:150px}
  .cake .l3{bottom:106px;width:130px}
  .frosting{position:absolute;bottom:118px;width:190px;height:22px;background:linear-gradient(90deg,#fff,#fff0);border-radius:12px;left:50%;transform:translateX(-50%);box-shadow:inset 0 6px 8px rgba(255,255,255,0.45)}
  .candles{position:absolute;bottom:140px;display:flex;gap:10px}
  .candle{width:8px;height:28px;background:linear-gradient(180deg,#ffdcef,#ffb5d0);border-radius:4px;position:relative}
  .flame{position:absolute;top:-12px;left:50%;transform:translateX(-50%);width:14px;height:14px;border-radius:50%;background:radial-gradient(circle at 40% 35%,#fff,#ffd36e 30%,#ff7aa0 70%);filter:drop-shadow(0 4px 8px rgba(255,150,170,0.35))}
  .sparkle{position:absolute;top:10px;right:12px;width:18px;height:18px;border-radius:50%;background:radial-gradient(circle,#fff,#ffc0db);opacity:0.9;animation:twinkle 3s infinite}
  @keyframes twinkle{0%{transform:scale(1);opacity:1}50%{transform:scale(1.3);opacity:0.5}100%{transform:scale(1);opacity:1}}

  /* balloons */
  .balloons{position:absolute;left:26px;top:12px;display:flex;flex-direction:column;gap:12px;transform:rotate(-8deg)}
  .balloon{width:86px;height:110px;border-radius:50% 50% 46% 46%;display:flex;align-items:center;justify-content:center;font-size:28px;color:#fff;font-weight:700;position:relative}
  .balloon:after{content:'';position:absolute;bottom:-18px;left:50%;width:2px;height:22px;background:linear-gradient(#e6a, #f08);transform:translateX(-50%)}
  .balloon.b1{background:linear-gradient(180deg,#ff9ecb,#ff668f);animation:float 6s ease-in-out infinite}
  .balloon.b2{background:linear-gradient(180deg,#ffd1f0,#ffb5e0);animation:float 5.5s ease-in-out infinite .2s}
  .balloon.b3{background:linear-gradient(180deg,#ffd8e8,#ff9ecb);animation:float 6.3s ease-in-out infinite .1s}
  @keyframes float{0%{transform:translateY(0)}50%{transform:translateY(-16px)}100%{transform:translateY(0)}}

  /* floating hearts and stars (keeps original) */
  .float-item{position:absolute;font-size:20px;opacity:0.9;animation:rise 6s linear infinite}
  @keyframes rise{0%{transform:translateY(0) scale(1);opacity:1}100%{transform:translateY(-900px) scale(1.6);opacity:0}}

  /* fireworks canvas fullscreen in card */
  #fireworks{position:absolute;inset:0;pointer-events:none;z-index:1}

  /* typewriter */
  .typewriter{margin-top:12px;color:#6f5555;font-weight:600;min-height:36px}
  .cursor{display:inline-block;width:6px;height:20px;background:#121010;margin-left:6px;border-radius:4px;animation:blink 1s steps(2) infinite}
  @keyframes blink{50%{opacity:0}}

  /* music player */
  .player{margin-top:12px;display:flex;gap:10px;align-items:center}
  .player audio{outline:none}

  /* responsive */
  @media (max-width:880px){
    .card-inner{grid-template-columns:1fr}
    .right{order:-1;margin-bottom:12px}
    .balloons{display:none}
  }

  /* modal */
  .modal{position:fixed;inset:0;background:rgba(10,6,12,0.6);display:flex;align-items:center;justify-content:center;z-index:9999;opacity:0;pointer-events:none;transition:0.25s}
  .modal.show{opacity:1;pointer-events:auto}
  .modal-card{background:linear-gradient(180deg,#fff,rgba(43, 68, 108, 0));padding:20px;border-radius:14px;max-width:520px;width:92%;text-align:center}
  .modal-card h2{margin:0;color:#ff668f}

</style>
</head>
<body>
  <div class="card" id="card">
    <canvas id="fireworks"></canvas>
    <div class="balloons" aria-hidden>
      <div class="balloon b1">💗</div>
      <div class="balloon b2">🌸</div>
      <div class="balloon b3">✨</div>
    </div>

    <div class="card-inner">
      <div class="left">
        <h1>🎂 Happy Birthday Megha Akka</h1>
        <div class="subtitle">May your day be soft, sparkly and filled with giggles ✨</div>

        <div class="message" id="message">
          <p>Dear Cutie Akka,<br>
          Happy Birthday to my wonderful Akka.I’m so lucky to have a sister like you, Your smile makes even the toughest days feel easier, and your kindness inspires everyone around you. I’m truly blessed to have an Akka who understands me, guides me, and loves me unconditionally. On your special day, Thank you for loving me more than anyone else,
And guiding me with your pure heart.Wishing you a beautiful birthday, my sweet Akka!LOTZZ OF LOVE FROM UR CUTIEPIE LITTLE SISTER JANUUU 🎂💖✨ 🎉</p>
        </div>

        <div class="typewriter" id="typewriter"><span id="tw-text"></span><span class="cursor"></span></div>

        <div class="cta-row">
          <button class="btn btn-pink" id="surpriseBtn">Click for Surprise 💝</button>
          <button class="btn btn-soft" id="wishBtn">Play Wishes ✨</button>
        </div>

        <div class="player">
          <audio id="music" src="https://cdn.pixabay.com/download/audio/2023/03/14/audio_fa7b8b0d2c.mp3?filename=happy-birthday-to-you-14082.mp3"></audio>
          <button class="btn btn-soft" id="playToggle">Play Music ▶️</button>
          <div style="flex:1"></div>
        </div>
      </div>

      <div class="right">
        <div class="cake" aria-hidden>
          <div class="plate"></div>
          <div class="layer l1"></div>
          <div class="layer l2"></div>
          <div class="layer l3"></div>
          <div class="frosting"></div>
          <div class="candles" id="candles">
            <div class="candle"><div class="flame"></div></div>
            <div class="candle"><div class="flame"></div></div>
            <div class="candle"><div class="flame"></div></div>
          </div>
          <div class="sparkle"></div>
        </div>

        <div style="margin-top:12px;color:#ad5353;opacity:0.95;font-weight:600">You are loved today and always 💕</div>
      </div>

    </div>
  </div>

  <!-- floating hearts + confetti -->
  <div id="float-area" aria-hidden></div>

  <!-- modal -->
  <div class="modal" id="modal">
    <div class="modal-card">
      <h2>Surprise! 🎉</h2>
      <p style="color:#333">Megha Akka, you're an amazing sister — here’s a little wish from the heart. Have the most magical birthday!I love you choo much ✨</p>
      <div style="margin-top:12px"><button class="btn btn-pink" id="closeModal">Aww, thanks 💖</button></div>
    </div>
  </div>

<script>
// small helpers
const rand = (a,b)=> Math.random()*(b-a)+a;

// ===== typewriter =====
const messages = [
  "You make ordinary days feel special.",
  "May your year be filled with love, laughter, and tiny adventures.",
  "Always know you are treasured — today and every day."
];
let i=0, j=0, out='';
const twText = document.getElementById('tw-text');
function typeOnce(){
  const txt = messages[i];
  if(j<txt.length){ out += txt[j++]; twText.textContent = out; setTimeout(typeOnce, 45);
  } else { setTimeout(()=>{ out=''; j=0; i=(i+1)%messages.length; setTimeout(typeOnce,900); },2200); }
}
setTimeout(typeOnce,800);

// ===== floating hearts & confetti (keeps original feel but prettier) =====
const floatArea = document.getElementById('float-area');
function createFloat(){
  const el = document.createElement('div');
  el.className='float-item';
  const kind = Math.random()>0.5? '💖':'✨';
  el.textContent = kind;
  el.style.left = rand(6,94)+'%';
  el.style.top = rand(60,95)+'vh';
  el.style.fontSize = rand(14,28)+'px';
  el.style.animationDuration = rand(5,11)+'s';
  el.style.opacity = rand(0.6,1);
  floatArea.appendChild(el);
  setTimeout(()=> el.remove(),12000);
}
setInterval(createFloat,420);

// ===== fireworks on canvas =====
const canvas = document.getElementById('fireworks');
const ctx = canvas.getContext('2d');
function resize(){canvas.width = document.getElementById('card').clientWidth; canvas.height = document.getElementById('card').clientHeight}
window.addEventListener('resize', resize); resize();

class Particle{constructor(x,y,color,vel){this.x=x;this.y=y;this.v=vel;this.alpha=1;this.color=color}
  step(){this.x+=this.v.x; this.y+=this.v.y; this.v.y+=0.06; this.alpha-=0.01}
  draw(){ctx.globalAlpha=this.alpha; ctx.fillStyle=this.color; ctx.beginPath(); ctx.arc(this.x,this.y,2.4,0,Math.PI*2); ctx.fill(); ctx.globalAlpha=1}
}

let particles = [];
function spawnFirework(x,y){
  const h = Math.floor(rand(0,360));
  for(let k=0;k<80;k++){
    const ang = Math.random()*Math.PI*2; const speed = rand(1.4,4.6);
    particles.push(new Particle(x,y,`hsl(${h} ${70}% ${60}%)`,{x:Math.cos(ang)*speed,y:Math.sin(ang)*speed}));
  }
}

function loop(){
  ctx.clearRect(0,0,canvas.width,canvas.height);
  particles.forEach((p,i)=>{p.step(); p.draw(); if(p.alpha<=0) particles.splice(i,1)});
  requestAnimationFrame(loop);
}
loop();

// random fireworks every so often
setInterval(()=>{spawnFirework(rand(120, canvas.width-120), rand(60, canvas.height-60));},2200);

// ===== surprise modal and music controls =====
const modal = document.getElementById('modal');
const surpriseBtn = document.getElementById('surpriseBtn');
const closeModal = document.getElementById('closeModal');
surpriseBtn.addEventListener('click', ()=>{ modal.classList.add('show'); // gentle fireworks
  for(let n=0;n<3;n++){ setTimeout(()=> spawnFirework(rand(120, canvas.width-120), rand(40, canvas.height-40)), n*260); }
});
closeModal.addEventListener('click', ()=> modal.classList.remove('show'));

// music
const music = document.getElementById('music');
const playToggle = document.getElementById('playToggle');
playToggle.addEventListener('click', ()=>{
  if(music.paused){ music.play(); playToggle.textContent='Pause Music ⏸️'; }
  else { music.pause(); playToggle.textContent='Play Music ▶️'; }
});

// play wishes — small confetti burst + typed extra message
const wishBtn = document.getElementById('wishBtn');
wishBtn.addEventListener('click', ()=>{
  // confetti burst
  for(let c=0;c<32;c++){
    const el = document.createElement('div'); el.className='float-item'; el.textContent = ['🎉','✨','💖','🌸'][Math.floor(Math.random()*4)]; el.style.left = rand(20,80)+'%'; el.style.top = rand(30,70)+'vh'; el.style.fontSize = rand(16,30)+'px'; el.style.animationDuration = rand(3,6)+'s'; floatArea.appendChild(el);
    setTimeout(()=>el.remove(),6500);
  }
  // small typed message
  messages.splice(1,0,'Wishing you a day as sweet as you are!');
});

// small accessibility: allow keyboard to open modal with Enter on surprise
surpriseBtn.addEventListener('keyup',(e)=>{ if(e.key==='Enter') surpriseBtn.click(); });

// initial gentle sparks on load
for(let t=0;t<6;t++) setTimeout(()=> spawnFirework(rand(120, canvas.width-120), rand(40, canvas.height-40)), t*240);

</script>
</body>
</html>
