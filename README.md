<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="theme-color" content="#080b12">
  <meta name="description" content="OG.OP — Think abt future. Exploring AI, robotics, technology and ideas that shape tomorrow.">
  <title>OG.OP — Think abt future</title>
  <style>
    :root {
      --bg: #080b12;
      --panel: #101622;
      --panel-2: #0d131e;
      --text: #f4f7fb;
      --muted: #9aa7b8;
      --blue: #5b9cff;
      --cyan: #69e0ef;
      --line: rgba(159, 183, 215, .14);
      --max: 1120px;
      --radius: 22px;
    }
    * { box-sizing: border-box; }
    html { scroll-behavior: smooth; }
    body {
      margin: 0;
      color: var(--text);
      background:
        radial-gradient(ellipse at 80% 0%, rgba(42, 99, 190, .18), transparent 36rem),
        radial-gradient(ellipse at 0% 45%, rgba(22, 90, 120, .10), transparent 32rem),
        var(--bg);
      font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
      line-height: 1.65;
    }
    a { color: inherit; text-decoration: none; }
    button { font: inherit; }
    .container { width: min(var(--max), calc(100% - 44px)); margin: auto; }
    .nav-wrap {
      position: sticky; top: 0; z-index: 10;
      backdrop-filter: blur(18px);
      background: rgba(8, 11, 18, .78);
      border-bottom: 1px solid var(--line);
    }
    nav { min-height: 74px; display: flex; align-items: center; justify-content: space-between; gap: 24px; }
    .logo { font-size: 1.25rem; font-weight: 850; letter-spacing: -.06em; }
    .logo span { color: var(--blue); }
    .nav-links { display: flex; gap: 27px; align-items: center; color: var(--muted); font-size: .9rem; }
    .nav-links a:hover, .nav-links a:focus-visible { color: var(--text); }
    .menu-btn { display: none; color: var(--text); background: transparent; border: 1px solid var(--line); border-radius: 10px; padding: 8px 11px; }
    .hero { min-height: 690px; display: grid; align-items: center; padding: 90px 0 105px; }
    .hero-grid { display: grid; grid-template-columns: 1.25fr .75fr; align-items: center; gap: 55px; }
    .eyebrow { display: inline-flex; align-items: center; gap: 10px; color: var(--cyan); font-size: .78rem; font-weight: 750; letter-spacing: .16em; text-transform: uppercase; }
    .eyebrow::before { content: ""; width: 27px; height: 1px; background: var(--cyan); }
    h1 { font-size: clamp(3.7rem, 9vw, 7.2rem); line-height: .94; letter-spacing: -.085em; margin: 22px 0; }
    h1 .accent { color: var(--blue); }
    .tagline { color: #c5d0df; font-size: clamp(1.15rem, 2vw, 1.55rem); font-weight: 550; letter-spacing: -.025em; margin: 0 0 14px; }
    .intro { max-width: 590px; color: var(--muted); font-size: 1.02rem; }
    .actions { display: flex; flex-wrap: wrap; gap: 13px; margin-top: 30px; }
    .btn { display: inline-flex; justify-content: center; align-items: center; gap: 9px; border-radius: 999px; padding: 12px 20px; font-size: .92rem; font-weight: 700; border: 1px solid var(--line); transition: transform .2s, border-color .2s, background .2s; }
    .btn:hover { transform: translateY(-2px); border-color: rgba(91,156,255,.65); }
    .btn-primary { color: #07101e; background: linear-gradient(120deg, #78b2ff, #69e0ef); border: 0; }
    .btn-ghost { background: rgba(255,255,255,.025); }
    .visual {
      min-height: 370px; position: relative; display: grid; place-items: center;
      border: 1px solid var(--line); border-radius: 32px; overflow: hidden;
      background: linear-gradient(145deg, rgba(24,39,62,.85), rgba(10,16,26,.7));
      box-shadow: 0 30px 100px rgba(0,0,0,.28);
    }
    .visual::before, .visual::after { content: ""; position: absolute; border: 1px solid rgba(105,224,239,.2); border-radius: 50%; width: 270px; height: 270px; }
    .visual::after { width: 350px; height: 350px; border-color: rgba(91,156,255,.14); }
    .orb { width: 170px; height: 170px; border-radius: 50%; z-index: 1; background: radial-gradient(circle at 32% 25%, #c1e8ff, #5b9cff 32%, #1a3c70 68%, #0b1728); box-shadow: 0 0 75px rgba(91,156,255,.42), inset -15px -20px 35px rgba(0,0,0,.45); }
    .visual-label { position: absolute; z-index: 2; bottom: 24px; left: 25px; color: #b9c8dc; font-size: .78rem; letter-spacing: .14em; text-transform: uppercase; }
    section { padding: 88px 0; }
    .section-head { margin-bottom: 34px; }
    .kicker { color: var(--cyan); font-size: .75rem; font-weight: 800; letter-spacing: .16em; text-transform: uppercase; }
    h2 { font-size: clamp(2rem, 4vw, 3.2rem); letter-spacing: -.06em; line-height: 1.08; margin: 9px 0 12px; }
    .section-sub { color: var(--muted); max-width: 650px; margin: 0; }
    .about-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 22px; }
    .card { background: linear-gradient(145deg, rgba(18,27,41,.92), rgba(12,18,28,.92)); border: 1px solid var(--line); border-radius: var(--radius); padding: 27px; }
    .card p { color: var(--muted); margin-bottom: 0; }
    .mini-title { font-weight: 750; font-size: 1.05rem; }
    .skill-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 14px; }
    .skill { padding: 20px; min-height: 125px; }
    .skill .symbol { color: var(--cyan); font-size: 1.35rem; margin-bottom: 14px; }
    .skill strong { display: block; }
    .skill span { color: var(--muted); font-size: .85rem; }
    .project-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 17px; }
    .project { min-height: 230px; display: flex; flex-direction: column; }
    .project .number { color: var(--blue); font-size: .78rem; font-weight: 800; letter-spacing: .13em; }
    .project h3 { margin: 17px 0 7px; font-size: 1.2rem; }
    .project p { color: var(--muted); font-size: .92rem; margin: 0 0 20px; }
    .project .tag { margin-top: auto; color: var(--cyan); font-size: .76rem; font-weight: 700; }
    .journey { display: grid; grid-template-columns: .8fr 1.2fr; gap: 35px; align-items: start; }
    .journey-list { display: grid; gap: 12px; }
    .journey-item { display: flex; gap: 15px; padding: 17px; border: 1px solid var(--line); border-radius: 16px; background: rgba(16,22,34,.65); }
    .dot { width: 9px; height: 9px; margin-top: 9px; flex: 0 0 auto; border-radius: 50%; background: var(--cyan); box-shadow: 0 0 15px rgba(105,224,239,.5); }
    .journey-item strong { display: block; }
    .journey-item span { color: var(--muted); font-size: .88rem; }
    .contact-box { display: flex; align-items: center; justify-content: space-between; gap: 25px; padding: 38px; border-radius: 28px; border: 1px solid rgba(91,156,255,.25); background: linear-gradient(120deg, rgba(26,53,91,.55), rgba(13,23,38,.8)); }
    .contact-box p { color: #b5c3d5; max-width: 570px; margin-bottom: 0; }
    footer { padding: 28px 0 40px; border-top: 1px solid var(--line); color: var(--muted); font-size: .85rem; }
    .footer-inner { display: flex; justify-content: space-between; gap: 15px; flex-wrap: wrap; }
    .reveal { opacity: 0; transform: translateY(18px); transition: opacity .65s ease, transform .65s ease; }
    .reveal.visible { opacity: 1; transform: translateY(0); }
    :focus-visible { outline: 2px solid var(--cyan); outline-offset: 4px; }
    @media (max-width: 820px) {
      .hero-grid, .journey { grid-template-columns: 1fr; }
      .visual { min-height: 300px; max-width: 520px; width: 100%; }
      .hero { min-height: auto; padding: 75px 0; }
      .skill-grid { grid-template-columns: repeat(2, 1fr); }
      .project-grid { grid-template-columns: 1fr 1fr; }
    }
    @media (max-width: 560px) {
      .container { width: min(100% - 32px, var(--max)); }
      nav { min-height: 66px; }
      .menu-btn { display: inline-flex; }
      .nav-links { display: none; position: absolute; top: 65px; left: 0; right: 0; padding: 18px 22px 22px; background: #0b111c; border-bottom: 1px solid var(--line); flex-direction: column; align-items: flex-start; gap: 16px; }
      .nav-links.open { display: flex; }
      h1 { font-size: clamp(3.5rem, 18vw, 5.4rem); }
      section { padding: 65px 0; }
      .about-grid, .project-grid { grid-template-columns: 1fr; }
      .skill-grid { gap: 10px; }
      .skill { padding: 16px; min-height: 115px; }
      .contact-box { padding: 26px; align-items: flex-start; flex-direction: column; }
    }
    @media (prefers-reduced-motion: reduce) {
      html { scroll-behavior: auto; }
      *, *::before, *::after { animation-duration: .01ms !important; transition-duration: .01ms !important; }
      .reveal { opacity: 1; transform: none; }
    }
  </style>
</head>
<body>
  <header class="nav-wrap">
    <nav class="container" aria-label="Main navigation">
      <a class="logo" href="#home" aria-label="OG.OP home">OG<span>.</span>OP</a>
      <button class="menu-btn" id="menuBtn" aria-expanded="false" aria-controls="navLinks">Menu</button>
      <div class="nav-links" id="navLinks">
        <a href="#about">About</a>
        <a href="#skills">Focus</a>
        <a href="#projects">Projects</a>
        <a href="#journey">Journey</a>
        <a href="#contact">Contact</a>
      </div>
    </nav>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div class="reveal">
          <div class="eyebrow">Curious mind · Future focused</div>
          <h1>OG<span class="accent">.</span>OP</h1>
          <p class="tagline">Think abt future.</p>
          <p class="intro">Exploring ideas, learning technology, and building toward what comes next. Interested in the possibilities of artificial intelligence, robotics, and the digital world.</p>
          <div class="actions">
            <a class="btn btn-primary" href="#projects">Explore my work <span aria-hidden="true">↗</span></a>
            <a class="btn btn-ghost" href="#contact">Connect with me</a>
          </div>
        </div>
        <div class="visual reveal" aria-label="Abstract blue glowing sphere representing future technology">
          <div class="orb"></div>
          <div class="visual-label">Ideas → Experiments → Future</div>
        </div>
      </div>
    </section>

    <section id="about">
      <div class="container">
        <div class="section-head reveal">
          <div class="kicker">01 / About</div>
          <h2>Learning today.<br>Building tomorrow.</h2>
          <p class="section-sub">A little about the person behind OG.OP.</p>
        </div>
        <div class="about-grid">
          <article class="card reveal">
            <div class="mini-title">Who I am</div>
            <p>I'm an IT student with a strong curiosity about how technology works and how it can solve real problems. I'm using this space to document what I learn, share projects, and connect with people who enjoy creating.</p>
          </article>
          <article class="card reveal">
            <div class="mini-title">What drives me</div>
            <p>Big ideas begin with small experiments. I believe in staying curious, learning by doing, and turning concepts into useful things—one project and one improvement at a time.</p>
          </article>
        </div>
      </div>
    </section>

    <section id="skills">
      <div class="container">
        <div class="section-head reveal">
          <div class="kicker">02 / Areas of interest</div>
          <h2>What I'm exploring</h2>
          <p class="section-sub">These are learning interests, not claims of expertise. The list can grow as new skills develop.</p>
        </div>
        <div class="skill-grid">
          <div class="card skill reveal"><div class="symbol">✳</div><strong>Artificial Intelligence</strong><span>AI concepts and tools</span></div>
          <div class="card skill reveal"><div class="symbol">⌘</div><strong>Robotics</strong><span>Automation and systems</span></div>
          <div class="card skill reveal"><div class="symbol">&lt;/&gt;</div><strong>Web Development</strong><span>Building for the web</span></div>
          <div class="card skill reveal"><div class="symbol">◈</div><strong>Problem Solving</strong><span>Ideas into solutions</span></div>
        </div>
      </div>
    </section>

    <section id="projects">
      <div class="container">
        <div class="section-head reveal">
          <div class="kicker">03 / Selected work</div>
          <h2>Projects & experiments</h2>
          <p class="section-sub">A place to share things I've built, explored, or am currently learning.</p>
        </div>
        <div class="project-grid">
          <article class="card project reveal">
            <div class="number">PROJECT 01</div>
            <h3>Personal Brand Website</h3>
            <p>A responsive home on the web to introduce my interests, learning journey, and work.</p>
            <div class="tag">HTML · CSS · JavaScript</div>
          </article>
          <article class="card project reveal">
            <div class="number">PROJECT 02</div>
            <h3>AI Learning Lab</h3>
            <p>Notes and small experiments exploring how AI tools can support creativity and productivity.</p>
            <div class="tag">AI · Experimentation</div>
          </article>
          <article class="card project reveal">
            <div class="number">PROJECT 03</div>
            <h3>Coming Next</h3>
            <p>More ideas are in progress. This card can become a real project showcase as I build.</p>
            <div class="tag">In progress</div>
          </article>
        </div>
      </div>
    </section>

    <section id="journey">
      <div class="container journey">
        <div class="section-head reveal">
          <div class="kicker">04 / My journey</div>
          <h2>Progress over perfection.</h2>
          <p class="section-sub">A living record of learning, creating, and improving.</p>
        </div>
        <div class="journey-list">
          <div class="journey-item reveal"><span class="dot"></span><div><strong>Learn the fundamentals</strong><span>Strengthen programming and IT foundations.</span></div></div>
          <div class="journey-item reveal"><span class="dot"></span><div><strong>Build small projects</strong><span>Practice by making useful, working things.</span></div></div>
          <div class="journey-item reveal"><span class="dot"></span><div><strong>Explore the future</strong><span>Keep learning about AI, robotics, and emerging technology.</span></div></div>
        </div>
      </div>
    </section>

    <section id="contact">
      <div class="container">
        <div class="contact-box reveal">
          <div>
            <div class="kicker">05 / Contact</div>
            <h2>Let's connect.</h2>
            <p>Have an idea, a project, or an opportunity to learn together? Find me through the links below.</p>
          </div>
          <div class="actions">
            <!-- Replace the placeholder links below with your real profile URLs. -->
            <a class="btn btn-primary" href="https://www.linkedin.com/" target="_blank" rel="noopener noreferrer">LinkedIn ↗</a>
            <a class="btn btn-ghost" href="https://github.com/" target="_blank" rel="noopener noreferrer">GitHub ↗</a>
          </div>
        </div>
      </div>
    </section>
  </main>

  <footer>
    <div class="container footer-inner">
      <span>© <span id="year"></span> OG.OP. Built with curiosity.</span>
      <span>Think abt future.</span>
    </div>
  </footer>

  <script>
    // Mobile navigation
    const menuBtn = document.getElementById("menuBtn");
    const navLinks = document.getElementById("navLinks");
    menuBtn.addEventListener("click", () => {
      const isOpen = navLinks.classList.toggle("open");
      menuBtn.setAttribute("aria-expanded", String(isOpen));
    });
    navLinks.querySelectorAll("a").forEach(link => {
      link.addEventListener("click", () => {
        navLinks.classList.remove("open");
        menuBtn.setAttribute("aria-expanded", "false");
      });
    });

    // Reveal sections as they enter the viewport
    const revealItems = document.querySelectorAll(".reveal");
    if ("IntersectionObserver" in window) {
      const observer = new IntersectionObserver(entries => {
        entries.forEach(entry => {
          if (entry.isIntersecting) {
            entry.target.classList.add("visible");
            observer.unobserve(entry.target);
          }
        });
      }, { threshold: 0.12 });
      revealItems.forEach(item => observer.observe(item));
    } else {
      revealItems.forEach(item => item.classList.add("visible"));
    }

    // Automatically update the footer year
    document.getElementById("year").textContent = new Date().getFullYear();
  </script>
</body>
</html>

create table public.projects (
  id bigint generated by default as identity primary key,
  title text not null,
  description text,
  html_code text not null,
  created_at timestamptz default now()
);

alter table public.projects enable row level security;

create policy "Anyone can view projects"
on public.projects
for select
to anon
using (true);

create policy "Anyone can upload projects"
on public.projects
for insert
to anon
with check (
  char_length(title) between 1 and 100
  and char_length(html_code) <= 500000
);
