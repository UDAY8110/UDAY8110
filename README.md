<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Uday Kumar — Profile</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@400;500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap" rel="stylesheet">
<style>
  :root{
    --bg: #0A101C;
    --panel: #111A2B;
    --panel-2: #0D1524;
    --line: #1D2A40;
    --copper: #F0A857;
    --copper-dim: #7A5A2E;
    --teal: #4FD6C4;
    --text: #E7ECF3;
    --text-dim: #8B96A8;
    --led: #59E37B;
  }
  *{box-sizing:border-box;}
  body{
    margin:0;
    background:
      radial-gradient(1200px 500px at 80% -10%, rgba(79,214,196,0.07), transparent 60%),
      radial-gradient(900px 400px at -10% 110%, rgba(240,168,87,0.06), transparent 60%),
      var(--bg);
    color:var(--text);
    font-family:'Inter', sans-serif;
    padding:40px 20px;
    min-height:100vh;
  }
  .wrap{max-width:1120px;margin:0 auto;}
  .grid{
    display:grid;
    grid-template-columns:280px 1fr;
    gap:24px;
  }
  .card{
    background:var(--panel);
    border:1px solid var(--line);
    border-radius:14px;
    position:relative;
  }
  /* --- circuit corner trace, signature detail --- */
  .card::before{
    content:"";
    position:absolute;
    top:14px; left:-1px;
    width:6px;height:6px;
    border-radius:50%;
    background:var(--copper);
    box-shadow:0 0 6px 1px rgba(240,168,87,0.6);
  }

  /* Sidebar */
  .sidebar{padding:28px 22px;height:fit-content;}
  .avatar{
    width:92px;height:92px;border-radius:50%;
    background:linear-gradient(145deg,#16233A,#0C1522);
    border:1px solid var(--line);
    display:flex;align-items:center;justify-content:center;
    margin-bottom:16px;
  }
  .chip{width:44px;height:44px;}
  .name{font-family:'Space Grotesk',sans-serif;font-size:22px;font-weight:600;margin:0;}
  .handle{color:var(--text-dim);font-size:13px;margin:2px 0 12px;font-family:'JetBrains Mono',monospace;}
  .role-tag{
    display:inline-block;font-size:12px;color:var(--copper);
    border:1px solid var(--copper-dim);background:rgba(240,168,87,0.06);
    padding:4px 10px;border-radius:20px;margin-bottom:14px;
    font-family:'JetBrains Mono',monospace;
  }
  .bio{font-size:13.5px;line-height:1.6;color:var(--text-dim);margin-bottom:18px;}
  .meta{list-style:none;padding:0;margin:0 0 18px;font-size:13px;color:var(--text-dim);}
  .meta li{display:flex;gap:8px;align-items:center;padding:5px 0;}
  .meta svg{flex-shrink:0;opacity:0.8;}
  .divider{height:1px;background:var(--line);margin:16px 0;position:relative;}
  .divider::after{
    content:"";position:absolute;top:-2px;left:30%;width:6px;height:5px;
    background:var(--panel);border-left:1px solid var(--line);border-right:1px solid var(--line);
  }
  .connect-label{font-size:11px;letter-spacing:0.08em;color:var(--text-dim);text-transform:uppercase;margin-bottom:10px;font-family:'JetBrains Mono',monospace;}
  .socials{display:flex;gap:10px;}
  .socials a{
    width:36px;height:36px;border-radius:9px;
    background:var(--panel-2);border:1px solid var(--line);
    display:flex;align-items:center;justify-content:center;
    color:var(--text);text-decoration:none;transition:.15s;
  }
  .socials a:hover{border-color:var(--copper);color:var(--copper);transform:translateY(-2px);}

  /* Hero */
  .hero{
    padding:32px 32px 28px;
    background:
      radial-gradient(500px 220px at 100% 0%, rgba(79,214,196,0.10), transparent 70%),
      var(--panel);
    overflow:hidden;
  }
  .hero-top{display:flex;align-items:center;gap:8px;color:var(--text-dim);font-size:14px;margin-bottom:4px;}
  .led-dot{width:7px;height:7px;border-radius:50%;background:var(--led);box-shadow:0 0 6px 1px rgba(89,227,123,0.7);display:inline-block;}
  h1.display{
    font-family:'Space Grotesk',sans-serif;font-weight:700;
    font-size:44px;line-height:1.05;margin:6px 0 8px;
    background:linear-gradient(90deg,#fff,#cfe0ff 60%,var(--teal));
    -webkit-background-clip:text;background-clip:text;color:transparent;
  }
  .subtitle{font-family:'JetBrains Mono',monospace;font-size:14px;color:var(--teal);margin-bottom:14px;}
  .subtitle .sep{color:var(--copper);margin:0 6px;}
  .tagline{
    font-size:14px;color:var(--text-dim);font-style:italic;
    border-left:2px solid var(--copper-dim);padding-left:12px;max-width:460px;
  }

  /* Nav tabs */
  .tabs{display:flex;gap:10px;margin:26px 0 0;flex-wrap:wrap;}
  .tab-btn{
    display:flex;align-items:center;gap:8px;
    background:var(--panel-2);border:1px solid var(--line);color:var(--text-dim);
    padding:10px 16px;border-radius:10px;font-size:13.5px;cursor:pointer;
    font-family:'Inter',sans-serif;transition:.15s;
  }
  .tab-btn svg{opacity:0.75;}
  .tab-btn.active{color:var(--text);border-color:var(--teal);background:rgba(79,214,196,0.08);}
  .tab-btn.active svg{opacity:1;stroke:var(--teal);}
  .tab-btn:hover{color:var(--text);}

  .panels{margin-top:18px;display:grid;grid-template-columns:1fr 1fr;gap:16px;}
  .panel{display:none;}
  .panel.active{display:block;grid-column:1/-1;}
  .content-card{
    background:var(--panel);border:1px solid var(--line);border-radius:14px;
    padding:22px 24px;
  }
  .content-card h3{
    font-family:'Space Grotesk',sans-serif;font-size:15px;margin:0 0 12px;
    display:flex;align-items:center;gap:8px;
  }
  .content-card h3 svg{stroke:var(--copper);}
  .content-card p{font-size:13.8px;line-height:1.7;color:var(--text-dim);margin:0 0 10px;}
  .content-card ul{margin:0;padding-left:0;list-style:none;}
  .content-card ul li{
    font-size:13.8px;color:var(--text-dim);line-height:1.6;
    padding:7px 0 7px 20px;position:relative;border-bottom:1px dashed var(--line);
  }
  .content-card ul li:last-child{border-bottom:none;}
  .content-card ul li::before{
    content:"";position:absolute;left:0;top:15px;width:8px;height:1px;background:var(--copper);
  }
  .content-card ul li::after{
    content:"";position:absolute;left:0;top:12px;width:5px;height:5px;border-radius:50%;
    border:1px solid var(--copper);
  }
  .callout{
    margin-top:14px;background:rgba(79,214,196,0.06);border:1px solid rgba(79,214,196,0.25);
    border-radius:10px;padding:12px 14px;font-size:13px;color:var(--teal);display:flex;gap:10px;
  }

  /* Tech stack */
  .stack-group{margin-bottom:18px;}
  .stack-group:last-child{margin-bottom:0;}
  .stack-label{font-size:11.5px;letter-spacing:0.06em;text-transform:uppercase;color:var(--text-dim);margin-bottom:8px;font-family:'JetBrains Mono',monospace;}
  .pills{display:flex;flex-wrap:wrap;gap:8px;}
  .pill{
    display:flex;align-items:center;gap:6px;
    background:var(--panel-2);border:1px solid var(--line);border-radius:8px;
    padding:6px 11px;font-size:12.5px;font-family:'JetBrains Mono',monospace;color:var(--text);
  }
  .pill .dot{width:6px;height:6px;border-radius:50%;}

  /* Bottom grid */
  .bottom-grid{
    grid-column:1/-1;
    display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-top:22px;
  }
  .bottom-card{
    background:var(--panel);border:1px solid var(--line);border-radius:14px;padding:18px 18px 16px;
  }
  .bottom-card .icon-row{display:flex;align-items:center;gap:8px;margin-bottom:10px;}
  .bottom-card h4{font-size:13px;margin:0;font-family:'Space Grotesk',sans-serif;}
  .bottom-card p{font-size:12.5px;color:var(--text-dim);line-height:1.6;margin:0;}
  .accent-underline{width:34px;height:2px;background:var(--copper);margin-top:12px;border-radius:2px;}

  /* footer */
  .footer{
    grid-column:1/-1;margin-top:22px;display:flex;align-items:center;gap:16px;
    color:var(--text-dim);font-size:13px;
  }
  .footer .rule{flex:1;height:1px;background:linear-gradient(90deg,transparent, var(--line) 20%, var(--line) 80%, transparent);}
  .footer svg{stroke:var(--copper);}

  @media (max-width:860px){
    .grid{grid-template-columns:1fr;}
    .panels{grid-template-columns:1fr;}
    .bottom-grid{grid-template-columns:1fr 1fr;}
    h1.display{font-size:34px;}
  }
  @media (max-width:520px){
    .bottom-grid{grid-template-columns:1fr;}
  }
</style>
</head>
<body>
<div class="wrap">
  <div class="grid">

    <!-- SIDEBAR -->
    <aside class="card sidebar">
      <div class="avatar">
        <svg class="chip" viewBox="0 0 48 48" fill="none">
          <rect x="12" y="12" width="24" height="24" rx="3" stroke="#4FD6C4" stroke-width="2"/>
          <rect x="18" y="18" width="12" height="12" rx="1.5" fill="#F0A857"/>
          <path d="M18 6v6M24 6v6M30 6v6M18 36v6M24 36v6M30 36v6M6 18h6M6 24h6M6 30h6M36 18h6M36 24h6M36 30h6" stroke="#4FD6C4" stroke-width="2" stroke-linecap="round"/>
        </svg>
      </div>
      <p class="name">Uday Kumar</p>
      <p class="handle">B.Tech ECE · AI &amp; IoT</p>
      <span class="role-tag">Embedded · IoT · Flutter</span>
      <p class="bio">Building embedded systems, IoT devices, and AI-powered apps — with a growing interest in RF and antenna design.</p>

      <ul class="meta">
        <li>
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 21s-7-6.2-7-11a7 7 0 0 1 14 0c0 4.8-7 11-7 11z"/><circle cx="12" cy="10" r="2.5"/></svg>
          Delhi, India
        </li>
        <li>
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg>
          uday20652@gmail.com
        </li>
      </ul>

      <div class="divider"></div>
      <p class="connect-label">Let's Connect</p>
      <div class="socials">
        <a href="https://www.linkedin.com/in/uday-kumar-a4b6a3309" target="_blank" title="LinkedIn">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="9" width="4" height="12"/><circle cx="4" cy="4" r="2"/><path d="M10 9v12M10 13c0-2.2 1.8-4 4-4s4 1.8 4 4v8"/></svg>
        </a>
        <a href="mailto:uday20652@gmail.com" title="Email">
          <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="3" y="5" width="18" height="14" rx="2"/><path d="m3 7 9 6 9-6"/></svg>
        </a>
      </div>
    </aside>

    <!-- MAIN -->
    <main>
      <div class="card hero">
        <div class="hero-top"><span class="led-dot"></span> Status: building</div>
        <h1 class="display">Uday Kumar</h1>
        <div class="subtitle">Embedded Systems<span class="sep">·</span>AI &amp; IoT<span class="sep">·</span>Flutter Developer</div>
        <p class="tagline">"Always curious. Always building. Always learning."</p>

        <div class="tabs">
          <button class="tab-btn active" data-tab="about">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 4-6 8-6s8 2 8 6"/></svg>
            About Me
          </button>
          <button class="tab-btn" data-tab="uptodo">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2 2 7l10 5 10-5-10-5Z"/><path d="m2 17 10 5 10-5M2 12l10 5 10-5"/></svg>
            What I'm Up To
          </button>
          <button class="tab-btn" data-tab="stack">
            <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m8 6-6 6 6 6M16 6l6 6-6 6"/></svg>
            Tech Stack
          </button>
        </div>
      </div>

      <div class="panels">
        <!-- ABOUT -->
        <div class="panel active" data-panel="about">
          <div class="content-card">
            <h3>
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 4-6 8-6s8 2 8 6"/></svg>
              About Me
            </h3>
            <p>I'm an Electronics &amp; Communication Engineering student (AI &amp; IoT) who likes building things that sit at the edge of software and hardware — from a sensor talking to a microcontroller to an app that turns AI output into something people can actually use.</p>
            <p>I enjoy moving between disciplines: writing Flutter apps one day, wiring up an ESP32 the next, and reading about microstrip patch antennas on the side.</p>
            <div class="callout">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M13 2 4 14h6l-1 8 9-12h-6l1-8Z"/></svg>
              Currently shipping PixiePlot — an AI-powered storytelling platform.
            </div>
          </div>
        </div>

        <!-- WHAT I'M UP TO -->
        <div class="panel" data-panel="uptodo">
          <div class="content-card">
            <h3>
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M12 2 2 7l10 5 10-5-10-5Z"/><path d="m2 17 10 5 10-5M2 12l10 5 10-5"/></svg>
              Currently Working On
            </h3>
            <ul>
              <li><b>PixiePlot</b> — an AI-powered storytelling platform</li>
              <li>Embedded systems &amp; IoT projects</li>
              <li>Flutter app development</li>
              <li>RF &amp; microstrip patch antenna design</li>
            </ul>
          </div>
        </div>

        <!-- TECH STACK -->
        <div class="panel" data-panel="stack">
          <div class="content-card">
            <h3>
              <svg width="15" height="15" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m8 6-6 6 6 6M16 6l6 6-6 6"/></svg>
              Tech Stack
            </h3>

            <div class="stack-group">
              <div class="stack-label">Languages</div>
              <div class="pills">
                <span class="pill"><span class="dot" style="background:#4FD6C4"></span>Dart</span>
                <span class="pill"><span class="dot" style="background:#F0A857"></span>Python</span>
                <span class="pill"><span class="dot" style="background:#7DA9FF"></span>C++</span>
                <span class="pill"><span class="dot" style="background:#7DA9FF"></span>C</span>
                <span class="pill"><span class="dot" style="background:#F0DB4F"></span>JavaScript</span>
                <span class="pill"><span class="dot" style="background:#E96443"></span>HTML/CSS</span>
              </div>
            </div>

            <div class="stack-group">
              <div class="stack-label">Frameworks &amp; Platforms</div>
              <div class="pills">
                <span class="pill"><span class="dot" style="background:#4FD6C4"></span>Flutter</span>
                <span class="pill"><span class="dot" style="background:#F0A857"></span>Firebase</span>
              </div>
            </div>

            <div class="stack-group">
              <div class="stack-label">Embedded &amp; Hardware</div>
              <div class="pills">
                <span class="pill"><span class="dot" style="background:#59E37B"></span>Arduino</span>
                <span class="pill"><span class="dot" style="background:#59E37B"></span>ESP32</span>
                <span class="pill"><span class="dot" style="background:#59E37B"></span>STM32</span>
                <span class="pill"><span class="dot" style="background:#59E37B"></span>Embedded Linux</span>
              </div>
            </div>

            <div class="stack-group">
              <div class="stack-label">Tools</div>
              <div class="pills">
                <span class="pill"><span class="dot" style="background:#7DA9FF"></span>Git</span>
                <span class="pill"><span class="dot" style="background:#7DA9FF"></span>GitHub</span>
              </div>
            </div>
          </div>
        </div>

        <!-- BOTTOM ROW: always visible -->
        <div class="bottom-grid">
          <div class="bottom-card">
            <div class="icon-row">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#4FD6C4" stroke-width="2"><path d="M12 2 2 7l10 5 10-5-10-5Z"/><path d="m2 17 10 5 10-5"/></svg>
              <h4>Currently Learning</h4>
            </div>
            <p>Embedded Linux, STM32, ESP32, AI integration, and antenna design.</p>
            <div class="accent-underline"></div>
          </div>
          <div class="bottom-card">
            <div class="icon-row">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#F0A857" stroke-width="2"><path d="M13 2 4 14h6l-1 8 9-12h-6l1-8Z"/></svg>
              <h4>Looking to Collaborate On</h4>
            </div>
            <p>Real-world embedded, IoT, and Flutter projects with an AI component.</p>
            <div class="accent-underline"></div>
          </div>
          <div class="bottom-card">
            <div class="icon-row">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#7DA9FF" stroke-width="2"><circle cx="12" cy="12" r="9"/><path d="M12 8v4l3 2"/></svg>
              <h4>Ask Me About</h4>
            </div>
            <p>Flutter, embedded systems, IoT, Arduino/ESP32/STM32, and RF basics.</p>
            <div class="accent-underline"></div>
          </div>
          <div class="bottom-card">
            <div class="icon-row">
              <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#59E37B" stroke-width="2"><path d="M12 2v4M12 18v4M4.9 4.9l2.8 2.8M16.3 16.3l2.8 2.8M2 12h4M18 12h4M4.9 19.1l2.8-2.8M16.3 7.7l2.8-2.8"/></svg>
              <h4>Fun Fact</h4>
            </div>
            <p>I like debugging a stubborn circuit almost as much as shipping a finished app.</p>
            <div class="accent-underline"></div>
          </div>
        </div>

        <div class="footer">
          <span class="rule"></span>
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="m12 2 2.4 7.4H22l-6.3 4.6 2.4 7.4L12 16.8 5.9 21.4l2.4-7.4L2 9.4h7.6L12 2Z"/></svg>
          Always curious. Always building. Always learning.
          <span class="rule"></span>
        </div>
      </div>
    </main>
  </div>
</div>

<script>
  document.querySelectorAll('.tab-btn').forEach(btn=>{
    btn.addEventListener('click', ()=>{
      document.querySelectorAll('.tab-btn').forEach(b=>b.classList.remove('active'));
      document.querySelectorAll('.panel').forEach(p=>p.classList.remove('active'));
      btn.classList.add('active');
      document.querySelector('.panel[data-panel="'+btn.dataset.tab+'"]').classList.add('active');
    });
  });
</script>
</body>
</html>
