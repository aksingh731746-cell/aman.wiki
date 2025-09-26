<!doctype html>
<html lang="hi">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Aman Kumar — Personal Website</title>
  <meta name="description" content="Aman Kumar ka personal website — portfolio, contact aur latest videos."/>
  <style>
    /* Simple responsive styling */
    :root{--accent:#0b84ff;--bg:#0f1724;--card:#ffffff;}
    *{box-sizing:border-box}
    body{margin:0;font-family:Inter,ui-sans-serif,system-ui,Arial;background:linear-gradient(180deg,#0b1220 0%, #071323 100%);color:#e6eef8;line-height:1.5}
    .wrap{max-width:980px;margin:40px auto;padding:24px}
    header{display:flex;align-items:center;gap:16px}
    .avatar{width:96px;height:96px;border-radius:12px;background:#fff;background-image:linear-gradient(135deg,#fff6,#fff0);flex:0 0 96px}
    h1{margin:0;font-size:1.6rem}
    p.lead{opacity:.85}
    .grid{display:grid;grid-template-columns:1fr 320px;gap:20px;margin-top:20px}
    .card{background:rgba(255,255,255,0.03);padding:18px;border-radius:12px;box-shadow:0 6px 18px rgba(2,6,23,0.6)}
    .btn{display:inline-block;padding:10px 14px;border-radius:10px;background:var(--accent);color:white;text-decoration:none}
    footer{margin-top:28px;text-align:center;opacity:.7;font-size:.9rem}
    @media(max-width:880px){.grid{grid-template-columns:1fr} .avatar{width:80px;height:80px}}
    ul.links{padding:0;margin:8px 0 0;list-style:none;display:flex;gap:8px;flex-wrap:wrap}
    a.social{color:var(--accent);text-decoration:none;font-weight:600}
  </style>
</head>
<body>
  <div class="wrap">
    <header>
      <div class="avatar" aria-hidden="true"></div>
      <div>
        <h1>Aman Kumar</h1>
        <p class="lead">SSC aspirant • History creator • YouTuber — Mission SSC 2028</p>
        <div><a class="btn" href="#contact">Contact karo</a></div>
      </div>
    </header>

    <div class="grid">
      <main class="card">
        <h2>About</h2>
        <p>Yah ek simple one-page website ka demo hai. Yahan tum apni biography, services, ya latest videos dikha sakte ho.</p>

        <h3>Latest Video</h3>
        <div>
          <!-- Embed a YouTube video by replacing the src -->
          <iframe width="100%" height="315" src="https://www.youtube.com/embed/VIDEO_ID" title="YouTube video"
           frameborder="0" allowfullscreen></iframe>
        </div>

        <h3 style="margin-top:18px">Skills / Services</h3>
        <ul>
          <li>History summaries & notes</li>
          <li>SSC exam strategy videos</li>
          <li>One-on-one coaching (online)</li>
        </ul>
      </main>

      <aside class="card">
        <h3>Contact</h3>
        <p id="contact">Email: <strong>your.email@example.com</strong></p>
        <p>Social:</p>
        <ul class="links">
          <li><a class="social" href="#">YouTube</a></li>
          <li><a class="social" href="#">Instagram</a></li>
          <li><a class="social" href="#">Telegram</a></li>
        </ul>
        <hr style="margin:14px 0;border:none;border-top:1px solid rgba(255,255,255,0.04)">
        <small>Quick links</small>
        <ul style="margin:8px 0;padding-left:18px">
          <li><a style="color:inherit" href="#">Portfolio</a></li>
          <li><a style="color:inherit" href="#">Resume</a></li>
        </ul>
      </aside>
    </div>

    <footer class="card" style="margin-top:20px">
      © <span id="year"></span> Aman Kumar — Built with ❤️
    </footer>
  </div>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
  </script>
</body>
</html>

****