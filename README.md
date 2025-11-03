# For-u
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width,initial-scale=1" />
<title>For Someone Special</title>
<meta name="description" content="A small page made with care." />
<style>
  :root{
    --bg:#fff8fb; --card:#ffffff; --accent:#ff6b92; --muted:#6b6b6b;
    --maxw:920px;
    font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
  }
  *{box-sizing:border-box}
  body{
    margin:0;
    background: linear-gradient(180deg, #fff8fb 0%, #fff0f5 100%);
    color:#222;
    -webkit-font-smoothing:antialiased;
    -moz-osx-font-smoothing:grayscale;
    padding:28px 16px;
    display:flex;
    justify-content:center;
  }
  .wrap{max-width:var(--maxw); width:100%;}
  header{
    display:flex;
    gap:18px;
    align-items:center;
    margin-bottom:18px;
  }
  .avatar{
    width:96px; height:96px; border-radius:16px; overflow:hidden;
    flex:0 0 96px; box-shadow:0 6px 20px rgba(0,0,0,0.08);
    border:4px solid rgba(255,255,255,0.6);
    background:linear-gradient(135deg,#ffd9e6,#fff);
    display:flex; align-items:center; justify-content:center;
  }
  .avatar img{width:100%; height:100%; object-fit:cover; display:block}
  h1{font-size:1.6rem; margin:0}
  p.lead{margin:6px 0 0; color:var(--muted)}
  .hero{
    display:grid; grid-template-columns: 1fr 320px; gap:18px; align-items:start;
  }
  @media (max-width:880px){ .hero{grid-template-columns:1fr} .avatar{width:84px;height:84px} }
  .card{
    background:var(--card); padding:18px; border-radius:14px; box-shadow:0 6px 20px rgba(0,0,0,0.06);
  }
  .about{line-height:1.5}
  .heart{
    display:inline-block; margin-left:8px; transform:translateY(2px);
    color:var(--accent); font-weight:700;
    animation:beat 1.2s infinite;
  }
  @keyframes beat{
    0%,100%{transform:scale(1)}
    50%{transform:scale(1.08)}
  }

  .info-grid{display:flex; gap:12px; margin-top:12px; flex-wrap:wrap}
  .pill{background:linear-gradient(90deg,#fff,#fff); padding:10px 12px; border-radius:999px; box-shadow:0 3px 10px rgba(0,0,0,0.04); color:var(--muted); font-weight:600; font-size:0.95rem;}

  .gallery{display:grid; grid-template-columns:repeat(3,1fr); gap:8px; margin-top:12px}
  .gallery img{width:100%; height:120px; object-fit:cover; border-radius:8px; display:block}
  @media (max-width:520px){ .gallery{grid-template-columns:repeat(2,1fr)} .gallery img{height:100px} }

  .cta-row{display:flex; gap:10px; margin-top:16px; flex-wrap:wrap}
  .btn{
    border:0; padding:10px 14px; border-radius:10px; font-weight:700; cursor:pointer;
    box-shadow:0 6px 16px rgba(0,0,0,0.06);
  }
  .btn-primary{background:linear-gradient(90deg,var(--accent),#ff8db3); color:white;}
  .btn-ghost{background:transparent; border:1px solid rgba(0,0,0,0.06); color:#333;}

  footer{margin-top:18px; color:var(--muted); font-size:0.9rem; text-align:center}

  /* small floating badge */
  .badge{
    display:inline-flex; gap:8px; align-items:center; padding:8px 12px; border-radius:999px; background:rgba(255,107,146,0.09); color:var(--accent); font-weight:700; font-size:0.95rem;
  }

  /* modal */
  .modal-backdrop{position:fixed; inset:0; background:rgba(0,0,0,0.35); display:none; align-items:center; justify-content:center; z-index:60}
  .modal{background:white; padding:18px; border-radius:12px; width:92%; max-width:520px; box-shadow:0 18px 60px rgba(0,0,0,0.2)}
  .form-row{display:flex; gap:8px; flex-direction:column}
  input[type="text"], textarea{
    padding:10px 12px; border-radius:8px; border:1px solid #eee; font-size:1rem; width:100%;
  }
  .tiny{font-size:0.85rem;color:var(--muted)}

  /* subtle floating hearts */
  .floating-hearts{position:fixed; right:18px; bottom:18px; pointer-events:none; z-index:20}
  .heart-bubble{font-size:22px; opacity:0.9; animation:floatUp 6s infinite;}
  .heart-bubble:nth-child(2){animation-delay:1.2s;font-size:18px}
  .heart-bubble:nth-child(3){animation-delay:2.2s;font-size:16px}
  @keyframes floatUp{
    0%{transform:translateY(0) scale(0.9); opacity:0.9}
    50%{opacity:1}
    100%{transform:translateY(-160px) scale(1.2); opacity:0}
  }

  /* accessibility focus */
  button:focus, a:focus, input:focus, textarea:focus{outline:3px solid rgba(255,107,146,0.18); outline-offset:3px}
</style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="avatar card" aria-hidden="true">
        <img src="https://images.unsplash.com/photo-1544005313-94ddf0286df2?w=800&q=80&auto=format&fit=crop" alt="Portrait placeholder">
      </div>
      <div style="flex:1">
        <h1 id="name">YOUR_CRUSH_NAME <span class="heart" aria-hidden="true">💗</span></h1>
        <p class="lead">A little page made just for you — full of tiny things I like about you.</p>
        <div style="margin-top:10px">
          <span class="badge">Made with care</span>
        </div>
      </div>
    </header>

    <section class="hero">
      <div class="card about" aria-labelledby="about-heading">
        <h2 id="about-heading" style="margin-top:0">About</h2>
        <p id="bio">She/He is warm, kind and makes ordinary days feel special. A little shy maybe, but with a laughter that's contagious. Replace this with 2–3 sincere lines that suit them.</p>

        <div class="info-grid" aria-hidden="false">
          <div class="pill">📍 City · PLACEHOLDER</div>
          <div class="pill">🎓 Hobby · PLACEHOLDER</div>
          <div class="pill">🎵 Fav Song · PLACEHOLDER</div>
        </div>

        <div class="cta-row">
          <button class="btn btn-primary" id="open-note">Send a sweet note</button>
          <button class="btn btn-ghost" id="surprise">Show a surprise</button>
        </div>

        <h3 style="margin-top:16px">Little gallery</h3>
        <div class="gallery" aria-label="Gallery of favorite moments">
          <img src="https://images.unsplash.com/photo-1503264116251-35a269479413?w=800&q=60&auto=format&fit=crop" alt="moment 1">
          <img src="https://images.unsplash.com/photo-1494790108377-be9c29b29330?w=800&q=60&auto=format&fit=crop" alt="moment 2">
          <img src="https://images.unsplash.com/photo-1504198458649-3128b932f49b?w=800&q=60&auto=format&fit=crop" alt="moment 3">
        </div>
      </div>

      <aside class="card" aria-label="Extras">
        <h3 style="margin-top:0">Favorites</h3>
        <ul style="padding-left:18px; margin-top:8px; color:var(--muted)">
          <li id="fav1">Coffee in the morning</li>
          <li id="fav2">Long walks</li>
          <li id="fav3">Little notes</li>
        </ul>

        <div style="margin-top:12px">
          <h4 style="margin:0 0 8px 0">Contact</h4>
          <p class="tiny">If you want them to be able to reply, a gentle option is to add a mailto or link to socials they control.</p>
          <div style="display:flex; gap:8px; margin-top:8px">
            <a class="btn btn-primary" href="mailto:your-email@example.com?subject=Hi%20%F0%9F%92%96">Say hello</a>
            <a class="btn btn-ghost" href="#" onclick="alert('Replace with their public social link')">Social</a>
          </div>
        </div>
      </aside>
    </section>

    <footer class="card" style="margin-top:16px">
      <div style="display:flex; justify-content:space-between; align-items:center; gap:12px; flex-wrap:wrap">
        <div class="tiny">Made by someone who cares • <span id="date"></span></div>
        <div class="tiny" style="color:var(--muted)">Please be kind: publish only with consent.</div>
      </div>
    </footer>
  </div>

  <!-- modal -->
  <div class="modal-backdrop" id="modal">
    <div class="modal" role="dialog" aria-modal="true" aria-labelledby="modal-title">
      <h3 id="modal-title">Write a short note</h3>
      <div class="form-row" style="margin-top:8px">
        <input type="text" id="sender" placeholder="Your name (optional)" />
        <textarea id="message" rows="5" placeholder="Say something kind — one or two lines are perfect."></textarea>
        <div style="display:flex; gap:8px; justify-content:flex-end">
          <button class="btn btn-ghost" id="close-modal">Cancel</button>
          <button class="btn btn-primary" id="send-note">Create message</button>
        </div>
        <div class="tiny" style="margin-top:6px">This will just create a short note you can copy — not send automatically.</div>
      </div>
    </div>
  </div>

  <div class="floating-hearts" aria-hidden="true">
    <div class="heart-bubble">💗</div>
    <div class="heart-bubble">💕</div>
    <div class="heart-bubble">💞</div>
  </div>

<script>
  // small utilities
  document.getElementById('date').textContent = new Date().toLocaleDateString();

  // modal open/close
  const modal = document.getElementById('modal');
  document.getElementById('open-note').addEventListener('click', ()=> modal.style.display = 'flex');
  document.getElementById('close-modal').addEventListener('click', ()=> modal.style.display = 'none');

  // create message and show as copyable alert (so nothing is sent behind the scenes)
  document.getElementById('send-note').addEventListener('click', ()=>{
    const sender = document.getElementById('sender').value.trim();
    const msg = document.getElementById('message').value.trim();
    if(!msg){ alert('Please write a short note first.'); return; }
    const full = (sender ? (sender + ' says:\\n') : '') + msg;
    // show in prompt for easy copy
    modal.style.display = 'none';
    const out = '--- Your note ---\\n' + full;
    // modern copy to clipboard
    if(navigator.clipboard){
      navigator.clipboard.writeText(full).then(()=>{
        alert('Your note is copied to clipboard! You can paste it where you like.');
      }).catch(()=>{ prompt('Copy your note:', full); });
    } else {
      prompt('Copy your note:', full);
    }
  });

  // surprise button updates page text with a gentle compliment
  const surprises = [
    "Your smile brightens small days.",
    "You make ordinary moments feel special.",
    "You have a quietly stunning kindness.",
    "Even your small gestures mean a lot."
  ];
  document.getElementById('surprise').addEventListener('click', ()=>{
    const s = surprises[Math.floor(Math.random()*surprises.length)];
    // temporarily highlight
    const bio = document.getElementById('bio');
    bio.textContent = s;
    bio.style.transition = 'background 0.6s';
    bio.style.background = 'linear-gradient(90deg,#fff4f8,#fff)';
    setTimeout(()=> bio.style.background = 'transparent', 1800);
  });

  // small example: allow quick inline edit of the name by double click
  const nameEl = document.getElementById('name');
  nameEl.title = "Double-click to edit the name";
  nameEl.addEventListener('dblclick', ()=>{
    const newName = prompt('Edit name', nameEl.textContent.replace('💗','').trim());
    if(newName) nameEl.childNodes[0].nodeValue = newName + ' ';
  });

  // Accessibility: close modal with Esc
  document.addEventListener('keydown', (e)=>{
    if(e.key === 'Escape') modal.style.display = 'none';
  });
</script>
</body>
</html>
