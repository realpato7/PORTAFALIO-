<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sahal | AI Engineer & Creative Director</title>
  
  <!-- FontAwesome for Real Icons -->
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

  <style>
    :root {
      --bg-color: #060b13;
      --text-color: #ffffff;
      --text-muted: #8b9bb4;
      --card-bg: rgba(10, 18, 30, 0.7);
      --nav-bg: rgba(6, 11, 19, 0.85);
      --border-color: rgba(0, 255, 204, 0.15);
      --input-bg: rgba(10, 18, 30, 0.8);
      --glow-opacity: 0.15;
      --skill-bar-bg: rgba(255, 255, 255, 0.05);
      --primary: #00ffcc;
      --secondary: #0088ff;
    }

    body.light-mode {
      --bg-color: #f2f7f9;
      --text-color: #0a192f;
      --text-muted: #556b82;
      --card-bg: rgba(255, 255, 255, 0.9);
      --nav-bg: rgba(255, 255, 255, 0.95);
      --border-color: rgba(0, 136, 255, 0.2);
      --input-bg: #ffffff;
      --glow-opacity: 0.05;
      --skill-bar-bg: rgba(0, 0, 0, 0.08);
      --primary: #0077b6;
      --secondary: #00b4d8;
    }

    * {
      margin: 0; padding: 0; box-sizing: border-box;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      scroll-behavior: smooth;
      transition: background-color 0.3s ease, color 0.3s ease, border-color 0.3s ease;
    }

    body {
      background: var(--bg-color);
      color: var(--text-color);
      overflow-x: hidden;
      display: flex;
      flex-direction: column;
      min-height: 100vh;
    }

    .glow-bg {
      position: fixed; width: 800px; height: 800px;
      background: radial-gradient(circle, rgba(0, 255, 204, var(--glow-opacity)) 0%, transparent 60%);
      top: -20%; left: -20%; z-index: -1; pointer-events: none;
    }
    .glow-bg-2 {
      top: 50%; left: 60%;
      background: radial-gradient(circle, rgba(0, 136, 255, var(--glow-opacity)) 0%, transparent 60%);
    }

    nav {
      position: fixed; top: 0; left: 0; right: 0; height: 70px;
      background: var(--nav-bg); backdrop-filter: blur(15px);
      display: flex; justify-content: space-between; align-items: center;
      padding: 0 40px; border-bottom: 1px solid var(--border-color); z-index: 1000;
    }
    .logo {
      font-size: 1.6rem; font-weight: 800;
      background: linear-gradient(90deg, var(--primary), var(--secondary));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      letter-spacing: 1px;
    }
    .nav-links { display: flex; gap: 10px; align-items: center; }
    .nav-links a {
      color: var(--text-muted); text-decoration: none; font-weight: 600;
      font-size: 0.95rem; transition: 0.3s; padding: 8px 16px; border-radius: 20px;
    }
    .nav-links a.active {
      color: var(--text-color); background: rgba(0, 255, 204, 0.15);
      border: 1px solid var(--primary); box-shadow: 0 0 15px rgba(0, 255, 204, 0.3);
    }
    .nav-links a:hover { color: var(--primary); }

    .theme-btn {
      background: var(--card-bg); border: 1px solid var(--border-color);
      color: var(--text-color); padding: 8px 12px; border-radius: 20px;
      cursor: pointer; font-size: 1rem; font-weight: bold;
      display: flex; align-items: center; gap: 5px; transition: 0.3s;
    }
    .theme-btn:hover { border-color: var(--primary); }

    .ticker-wrap {
      position: relative; width: 100%;
      background: rgba(0, 136, 255, 0.15); 
      border-top: 1px solid var(--border-color);
      border-bottom: 1px solid var(--border-color);
      overflow: hidden; height: 40px; 
      display: flex; align-items: center;
      margin-top: 50px;
    }
    .ticker-title {
      background: var(--primary); color: #000; font-weight: 900;
      padding: 0 15px; height: 100%; display: flex; align-items: center;
      font-size: 0.85rem; letter-spacing: 1px; z-index: 2;
      box-shadow: 5px 0 15px rgba(0,0,0,0.5);
    }
    .ticker {
      display: flex; white-space: nowrap;
      animation: tickerMove 20s linear infinite;
    }
    .ticker span {
      color: var(--primary); font-weight: 700; font-size: 0.95rem;
      padding-left: 20px; display: flex; align-items: center; gap: 10px;
    }
    .ticker span i { color: var(--secondary); }

    @keyframes tickerMove {
      0% { transform: translateX(100%); }
      100% { transform: translateX(-100%); }
    }

    .live-clock {
      position: fixed; bottom: 20px; right: 20px;
      background: var(--card-bg); backdrop-filter: blur(10px);
      border: 1px solid var(--border-color); color: var(--primary);
      padding: 10px 20px; border-radius: 30px; font-weight: 800;
      font-size: 1.1rem; z-index: 1000;
      box-shadow: 0 5px 15px rgba(0,0,0,0.3), 0 0 15px rgba(0, 255, 204, 0.2);
      display: flex; align-items: center; gap: 10px; letter-spacing: 1px;
    }
    .live-clock i { color: var(--secondary); font-size: 1.2rem; animation: pulseBadge 2s infinite; }

    section {
      min-height: 100vh; padding: 140px 20px 60px;
      display: flex; flex-direction: column; justify-content: center; align-items: center;
      max-width: 1200px; margin: 0 auto;
      flex: 1;
      width: 100%;
    }

    .section-title {
      font-size: 2.8rem; margin-bottom: 20px; text-align: center;
      background: linear-gradient(90deg, var(--text-color), var(--text-muted));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent; position: relative;
    }
    
    .gallery-underline {
      width: 120px; height: 4px;
      background: linear-gradient(90deg, #00ffcc, #0088ff, #ff2f92, #00ffcc);
      background-size: 300% 100%;
      animation: moveUnderline 3s linear infinite;
      border-radius: 2px;
      margin: 0 auto 50px auto;
      box-shadow: 0 0 10px rgba(0, 255, 204, 0.5);
    }
    
    @keyframes moveUnderline {
      0% { background-position: 0% 50%; }
      100% { background-position: 100% 50%; }
    }

    .section-title::after {
      content: ''; position: absolute; bottom: -10px; left: 50%;
      transform: translateX(-50%); width: 80px; height: 4px;
      background: linear-gradient(90deg, var(--primary), var(--secondary)); border-radius: 2px;
    }

    .section-subtitle {
      font-size: 1.1rem; color: var(--primary); margin-bottom: 50px;
      text-align: center; letter-spacing: 2px; text-transform: uppercase;
    }

    .home-content {
      display: flex; align-items: center; justify-content: space-between;
      width: 100%; gap: 60px; flex-wrap: wrap;
    }
    .home-text { flex: 1.2; min-width: 300px; }
    .home-text h1 { font-size: 4rem; line-height: 1.2; margin-bottom: 15px; min-height: 80px; }
    
    #typewriter {
      background: linear-gradient(90deg, var(--primary), var(--secondary));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      border-right: 4px solid var(--primary); padding-right: 5px;
      animation: blinkCursor 0.8s step-end infinite;
    }

    .role-stack { display: flex; flex-direction: column; gap: 10px; margin-bottom: 25px; }
    .role-tag {
      display: inline-block; font-size: 1.1rem; font-weight: bold;
      padding: 8px 16px; border-radius: 8px; width: fit-content; transition: all 0.4s ease;
    }
    
    .role-ai { background: rgba(0, 255, 204, 0.05); border: 1px solid rgba(0, 255, 204, 0.2); color: rgba(0, 255, 204, 0.5); }
    .role-creative { background: rgba(0, 136, 255, 0.05); border: 1px solid rgba(0, 136, 255, 0.2); color: rgba(0, 136, 255, 0.5); }
    .role-dev { background: rgba(255, 47, 146, 0.05); border: 1px solid rgba(255, 47, 146, 0.2); color: rgba(255, 47, 146, 0.5); }

    .role-tag.active-role { transform: scale(1.05) translateX(10px); }
    .role-ai.active-role { background: rgba(0, 255, 204, 0.15); border: 1px solid var(--primary); color: var(--primary); box-shadow: 0 0 20px rgba(0, 255, 204, 0.4); }
    .role-creative.active-role { background: rgba(0, 136, 255, 0.15); border: 1px solid var(--secondary); color: var(--secondary); box-shadow: 0 0 20px rgba(0, 136, 255, 0.4); }
    .role-dev.active-role { background: rgba(255, 47, 146, 0.15); border: 1px solid #ff2f92; color: #ff2f92; box-shadow: 0 0 20px rgba(255, 47, 146, 0.4); }

    .home-text p {
      font-size: 1.1rem; color: var(--text-muted); line-height: 1.8;
      margin-bottom: 30px; border-left: 3px solid var(--primary); padding-left: 15px;
    }
    .home-text p strong { color: var(--text-color); }

    .btn {
      display: inline-block; padding: 15px 35px;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: #000; text-decoration: none; border-radius: 50px;
      font-weight: 900; font-size: 1rem; transition: 0.4s;
      box-shadow: 0 10px 25px rgba(0, 255, 204, 0.3); border: none; cursor: pointer;
    }
    .btn:hover { transform: translateY(-4px) scale(1.05); box-shadow: 0 15px 35px rgba(0, 136, 255, 0.5); }

    /* ================= ID CARD ================= */
    .home-image { flex: 1; min-width: 300px; display: flex; justify-content: center; position: relative; }
    
    .id-card {
      width: 320px; height: 440px;
      background: rgba(10, 18, 30, 0.6); backdrop-filter: blur(20px);
      border: 2px solid rgba(0, 255, 204, 0.4); border-radius: 24px;
      position: relative; box-shadow: 0 20px 50px rgba(0, 0, 0, 0.5), 0 0 30px rgba(0, 255, 204, 0.15);
      display: flex; flex-direction: column; overflow: hidden;
    }

    .id-card::before {
      content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 6px;
      background: linear-gradient(90deg, var(--primary), var(--secondary));
    }

    .id-card-profile {
      flex: 1; display: flex; flex-direction: column; align-items: center;
      justify-content: center; padding: 30px 20px; position: relative;
    }

    .hexagon-wrapper {
      width: 160px; height: 180px; position: relative; display: flex; align-items: center; justify-content: center;
      margin-bottom: 20px;
    }

    .hexagon-shape {
      width: 100%; height: 100%; background: linear-gradient(135deg, var(--primary), var(--secondary));
      clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
      position: absolute; animation: pulseBadge 3s infinite;
    }

    .hexagon-inner {
      width: 90%; height: 90%; background: #060b13;
      clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
      position: absolute; z-index: 2; display: flex; align-items: center; justify-content: center;
    }

    .hexagon-inner img {
      width: 100%; height: 100%; object-fit: cover;
      clip-path: polygon(50% 0%, 100% 25%, 100% 75%, 50% 100%, 0% 75%, 0% 25%);
    }

    .id-name {
      font-size: 2rem; font-weight: 900;
      background: linear-gradient(90deg, var(--primary), var(--secondary));
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      margin-bottom: 5px; letter-spacing: 1px;
    }
    .id-role {
      font-size: 0.9rem; color: var(--text-muted); text-transform: uppercase;
      letter-spacing: 2px; font-weight: 700;
    }

    .id-card-footer {
      background: rgba(0, 0, 0, 0.5); padding: 15px 20px;
      display: flex; align-items: center; justify-content: center;
      border-top: 1px solid rgba(255, 255, 255, 0.1); font-size: 0.85rem; color: #fff;
    }
    .id-location { display: flex; align-items: center; gap: 8px; font-weight: bold; }
    .id-location img { width: 20px; border-radius: 2px; }

    .float-tag {
      position: absolute; padding: 8px 16px;
      background: rgba(10, 18, 30, 0.9); backdrop-filter: blur(5px);
      border: 1px solid rgba(0, 255, 204, 0.3); border-radius: 20px;
      font-weight: bold; font-size: 0.8rem; color: var(--primary);
      box-shadow: 0 5px 15px rgba(0,0,0,0.3); z-index: 10;
      animation: float 4s ease-in-out infinite;
    }
    .tag-1 { top: 10%; left: -20px; animation-delay: 0s; }
    .tag-2 { top: 50%; right: -30px; animation-delay: 1s; color: var(--secondary); border-color: rgba(0, 136, 255, 0.3); }
    .tag-3 { bottom: 15%; left: -10px; animation-delay: 2s; color: #ff2f92; border-color: rgba(255, 47, 146, 0.3); }

    /* ================= GALLERY ================= */
    .gallery-wrapper {
      width: 100%; display: flex; flex-direction: column; gap: 20px;
      overflow: hidden; position: relative; padding: 20px 0;
      -webkit-mask-image: linear-gradient(to right, transparent, black 10%, black 90%, transparent); 
      mask-image: linear-gradient(to right, transparent, black 10%, black 90%, transparent); 
    }

    .gallery-row { display: flex; gap: 20px; width: max-content; }
    .gallery-row.row-top { animation: scrollLeft 30s linear infinite; }
    .gallery-row.row-bottom { animation: scrollRight 30s linear infinite; }

    .gallery-item {
      width: 280px; height: 200px;
      border-radius: 16px; border: 2px solid var(--border-color);
      background: rgba(0, 255, 204, 0.05);
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      gap: 10px; transition: 0.3s; position: relative; overflow: hidden;
    }

    .gallery-item:hover {
      border-color: var(--primary); background: rgba(0, 255, 204, 0.1);
      box-shadow: 0 10px 20px rgba(0, 255, 204, 0.15);
      transform: scale(1.05); z-index: 10;
    }

    .gallery-item img { width: 100%; height: 100%; object-fit: cover; border-radius: 14px; }
    .gallery-item p { width: 100%; height: 100%; margin: 0; }

    @keyframes scrollLeft { 0% { transform: translateX(0); } 100% { transform: translateX(calc(-50% - 10px)); } }
    @keyframes scrollRight { 0% { transform: translateX(calc(-50% - 10px)); } 100% { transform: translateX(0); } }

    /* ================= SKILLS ================= */
    .skills-bento { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 25px; width: 100%; margin-bottom: 40px; position: relative; }
    .skill-bento-card { background: var(--card-bg); border: 1px solid var(--border-color); border-radius: 20px; padding: 35px 25px; backdrop-filter: blur(15px); position: relative; overflow: hidden; transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275); display: flex; flex-direction: column; align-items: flex-start; gap: 15px; z-index: 1; }
    .skill-bento-card:hover { transform: translateY(-10px) scale(1.02); border-color: var(--primary); box-shadow: 0 20px 40px rgba(0, 255, 204, 0.15); background: rgba(10, 18, 30, 0.9); }
    body.light-mode .skill-bento-card:hover { background: #ffffff; }
    .skill-feature { grid-column: span 2; background: linear-gradient(120deg, rgba(0, 255, 204, 0.1), rgba(0, 136, 255, 0.1)); border: 1px solid rgba(0, 255, 204, 0.3); }
    .skill-feature::before { content: ''; position: absolute; top: -50%; left: -50%; width: 200%; height: 200%; background: conic-gradient(from 0deg, transparent, var(--primary), var(--secondary), transparent); animation: rotateGlow 6s linear infinite; z-index: -1; opacity: 0.15; }
    body.light-mode .skill-feature::before { opacity: 0.05; }
    .skill-bento-card .icon-circle { width: 60px; height: 60px; border-radius: 50%; background: #fff; display: flex; align-items: center; justify-content: center; box-shadow: 0 8px 20px rgba(0,0,0,0.3); transition: 0.4s; }
    .skill-bento-card:hover .icon-circle { transform: rotate(15deg) scale(1.1); box-shadow: 0 0 25px rgba(0, 255, 204, 0.5); }
    .skill-bento-card .icon-circle img { width: 35px; height: 35px; }
    .skill-bento-card h3 { font-size: 1.3rem; color: var(--text-color); margin-top: 10px; font-weight: 800; letter-spacing: 0.5px; }
    .skill-bento-card p { color: var(--text-muted); font-size: 0.95rem; line-height: 1.6; }

    .skill-bento-card:nth-child(2) { animation: floatBox 5s ease-in-out infinite 0.5s; }
    .skill-bento-card:nth-child(3) { animation: floatBox 5s ease-in-out infinite 1s; }
    .skill-bento-card:nth-child(4) { animation: floatBox 5s ease-in-out infinite 1.5s; }
    .skill-bento-card:nth-child(5) { animation: floatBox 5s ease-in-out infinite 2s; }
    .skill-bento-card:nth-child(6) { animation: floatBox 5s ease-in-out infinite 2.5s; }

    .small-skills-wrapper {
      width: 100%; display: flex; flex-wrap: wrap; gap: 12px;
      justify-content: center; margin-bottom: 40px;
    }
    .small-skill-pill {
      background: var(--card-bg); border: 1px solid var(--border-color);
      padding: 10px 20px; border-radius: 30px; font-size: 0.9rem;
      font-weight: 700; color: var(--text-color); display: flex;
      align-items: center; gap: 8px; transition: 0.3s;
    }
    .small-skill-pill i { color: var(--primary); }
    .small-skill-pill:hover {
      border-color: var(--primary); transform: translateY(-4px);
      box-shadow: 0 8px 20px rgba(0, 255, 204, 0.2);
    }

    .tech-stack-wrapper { width: 100%; background: var(--card-bg); border: 1px solid var(--border-color); border-radius: 20px; padding: 40px; display: grid; grid-template-columns: 1fr 1fr; gap: 40px; margin-bottom: 40px; backdrop-filter: blur(10px); }
    body.light-mode .tech-stack-wrapper { background: #ffffff; }
    .tech-item { margin-bottom: 25px; }
    .tech-header { display: flex; justify-content: space-between; font-weight: 700; font-size: 1rem; margin-bottom: 10px; color: var(--text-color); }
    .tech-bar { width: 100%; height: 10px; background: var(--skill-bar-bg); border-radius: 10px; overflow: hidden; position: relative; }
    .tech-fill { height: 100%; background: linear-gradient(90deg, var(--primary), var(--secondary)); border-radius: 10px; width: 0; transition: width 1.5s cubic-bezier(0.2, 0.8, 0.2, 1); }
    .tech-fill::after { content: ''; position: absolute; right: 0; top: 0; bottom: 0; width: 15px; background: #fff; filter: blur(5px); opacity: 0.8; }

    .lang-container { display: flex; gap: 20px; width: 100%; flex-wrap: wrap; }
    .lang-box { flex: 1; min-width: 200px; background: var(--card-bg); border: 1px solid var(--border-color); padding: 25px; border-radius: 20px; text-align: center; transition: 0.3s; }
    .lang-box:hover { border-color: var(--secondary); transform: translateY(-5px); }
    .lang-box h4 { font-size: 1.4rem; margin-bottom: 5px; color: var(--primary); }
    .lang-box p { color: var(--text-muted); font-weight: bold; letter-spacing: 1px; }

    /* --- CERTIFICATES --- */
    .carousel-container { 
      width: 100%; overflow: hidden; position: relative; padding: 20px 0; 
      -webkit-mask-image: linear-gradient(to right, transparent, black 10%, black 90%, transparent); 
      mask-image: linear-gradient(to right, transparent, black 10%, black 90%, transparent); 
      cursor: pointer;
    }
    .carousel-track { display: flex; gap: 30px; width: max-content; animation: scrollLeft 25s linear infinite; }
    .carousel-track.paused { animation-play-state: paused; }
    .cert-card { background: var(--card-bg); border: 1px solid var(--border-color); border-radius: 20px; overflow: hidden; transition: all 0.4s ease; display: flex; flex-direction: column; width: 340px; box-shadow: 0 5px 15px rgba(0,0,0,0.3); }
    .cert-card:hover { border-color: var(--primary); box-shadow: 0 10px 30px rgba(0, 255, 204, 0.2); transform: translateY(-5px) scale(1.02); }
    
    .cert-image-box { 
      width: 100%; height: 180px; background: #ffffff; border-bottom: 1px solid var(--border-color); 
      display: flex; flex-direction: column; align-items: center; justify-content: center;
      gap: 10px; position: relative; overflow: hidden;
    }
    .cert-image-box i { font-size: 3.5rem; }
    .cert-image-box span { font-size: 0.9rem; font-weight: 700; color: #333; }
    .hp-logo i { color: #0096D6; }
    .cisco-logo i { color: #1BA0D7; }

    .cert-content { padding: 25px; display: flex; flex-direction: column; flex-grow: 1; }
    .cert-content h3 { font-size: 1.3rem; margin-bottom: 10px; color: var(--text-color); }
    .cert-content p { color: var(--text-muted); font-size: 0.95rem; line-height: 1.6; margin-bottom: 20px; flex-grow: 1; }
    .cert-bottom { display: flex; justify-content: space-between; align-items: center; margin-top: auto; border-top: 1px solid rgba(150, 150, 150, 0.2); padding-top: 15px; }
    .cert-bottom .badge { padding: 6px 16px; background: rgba(0, 255, 204, 0.1); color: var(--primary); border-radius: 20px; font-size: 0.85rem; font-weight: bold; }
    .cert-link { color: var(--text-color); text-decoration: none; font-size: 0.9rem; font-weight: bold; transition: 0.3s; }
    .cert-link:hover { color: var(--primary); transform: translateX(5px); }
    .coming-soon-img { display: flex; align-items: center; justify-content: center; background: linear-gradient(135deg, rgba(0,255,204,0.1), rgba(0,136,255,0.1)); color: var(--primary); font-size: 3rem; height: 180px; }

    /* --- PROJECTS --- */
    .grid-container { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 30px; width: 100%; }
    
    .card { 
      background: var(--card-bg); border: 1px solid var(--border-color); 
      padding: 0; border-radius: 20px; transition: 0.4s; 
      backdrop-filter: blur(10px); display: flex; flex-direction: column; overflow: hidden;
    }
    .card:hover { transform: translateY(-10px); border-color: var(--primary); box-shadow: 0 15px 30px rgba(0, 255, 204, 0.15); }
    
    .project-img-box {
      width: 100%; height: 190px;
      background: linear-gradient(135deg, rgba(0,255,204,0.1), rgba(0,136,255,0.1));
      border-bottom: 1px solid var(--border-color);
      display: flex; align-items: center; justify-content: center;
      color: var(--primary); font-size: 2rem;
      position: relative; overflow: hidden;
    }
    .project-img-box img { width: 100%; height: 100%; object-fit: cover; }
    .project-img-box span { display: flex; align-items: center; gap: 10px; font-weight: bold; font-size: 1rem; }
    
    .project-body { padding: 25px; display: flex; flex-direction: column; flex-grow: 1; }
    .project-body h3 { font-size: 1.35rem; margin-bottom: 10px; color: var(--text-color); }
    .project-body p { color: var(--text-muted); line-height: 1.6; margin-bottom: 20px; flex-grow: 1; font-size: 0.95rem; }
    
    .card-bottom { display: flex; justify-content: space-between; align-items: center; margin-top: auto; flex-wrap: wrap; gap: 10px; }
    .card .badge { padding: 6px 16px; background: rgba(0, 255, 204, 0.1); color: var(--primary); border-radius: 20px; font-size: 0.85rem; font-weight: bold; }

    /* ================= EXPERIENCE ================= */
    .timeline { width: 100%; max-width: 900px; position: relative; }
    .timeline::before { 
      content: ''; position: absolute; left: 50%; top: 0; bottom: 0; width: 4px; 
      background: linear-gradient(180deg, var(--primary), var(--secondary)); 
      transform: translateX(-50%); box-shadow: 0 0 20px var(--primary); border-radius: 2px;
    }
    
    .timeline-item { 
      display: flex; justify-content: space-between; align-items: center; 
      margin-bottom: 60px; width: 100%; 
      opacity: 0; transform: translateY(50px); 
      transition: all 0.8s cubic-bezier(0.2, 0.8, 0.2, 1); 
    }
    .timeline-item.show { opacity: 1; transform: translateY(0); }
    .timeline-item:nth-child(even) { flex-direction: row-reverse; }
    
    .timeline-content { 
      width: 45%; background: rgba(10, 18, 30, 0.8); backdrop-filter: blur(15px);
      padding: 35px; border-radius: 20px; border: 1px solid rgba(0, 255, 204, 0.3); 
      transition: 0.4s; box-shadow: 0 10px 30px rgba(0,0,0,0.3);
      position: relative; overflow: hidden;
    }
    body.light-mode .timeline-content { background: #ffffff; }

    .timeline-content::before {
      content: ''; position: absolute; top: 0; left: 0; width: 100%; height: 100%;
      background: linear-gradient(135deg, rgba(0, 255, 204, 0.1), transparent);
      opacity: 0; transition: 0.4s;
    }
    
    .timeline-content:hover { 
      border-color: var(--primary); transform: scale(1.03) translateY(-5px); 
      box-shadow: 0 20px 40px rgba(0, 255, 204, 0.2); 
    }
    .timeline-content:hover::before { opacity: 1; }

    .timeline-item:nth-child(odd) .timeline-content { text-align: right; }
    .timeline-item:nth-child(even) .timeline-content { text-align: left; }
    
    .timeline-dot { 
      width: 24px; height: 24px; background: var(--bg-color); border-radius: 50%; 
      position: absolute; left: 50%; transform: translateX(-50%); 
      box-shadow: 0 0 20px var(--primary); border: 4px solid var(--primary);
      z-index: 2;
    }
    .timeline-dot::after {
      content: ''; position: absolute; inset: 4px; background: var(--primary); border-radius: 50%;
      animation: pulseBadge 2s infinite;
    }

    .timeline-content h3 { color: var(--primary); margin-bottom: 5px; font-size: 1.5rem; font-weight: 800; }
    .timeline-content .date { 
      font-size: 0.9rem; color: var(--secondary); font-weight: 700; 
      margin-bottom: 15px; display: inline-block; 
      background: rgba(0, 136, 255, 0.1); padding: 4px 12px; border-radius: 20px;
    }
    .timeline-content p { color: var(--text-muted); line-height: 1.7; font-size: 1rem; }

    /* ================= CONTACT ================= */
    .contact-content { 
      display: flex; gap: 60px; width: 100%; flex-wrap: wrap; justify-content: center; 
      background: var(--card-bg); padding: 50px; border-radius: 30px; 
      border: 1px solid var(--border-color); backdrop-filter: blur(15px);
    }
    body.light-mode .contact-content { background: #ffffff; box-shadow: 0 10px 30px rgba(0,0,0,0.05); }
    
    .contact-info { flex: 1; min-width: 300px; display: flex; flex-direction: column; justify-content: center; }
    .contact-info h3 { font-size: 2.5rem; margin-bottom: 15px; color: var(--text-color); font-weight: 900; }
    .contact-info h3 span { color: var(--primary); }
    .contact-info p { color: var(--text-muted); line-height: 1.8; margin-bottom: 40px; font-size: 1.1rem; }
    
    .social-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 20px; width: 100%; }
    
    .social-box { 
      display: flex; flex-direction: column; align-items: center; justify-content: center; gap: 10px;
      padding: 25px 15px; background: rgba(0, 0, 0, 0.3); 
      border: 1px solid var(--border-color); border-radius: 16px; 
      transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275); 
      text-decoration: none; color: var(--text-color); font-weight: bold; font-size: 1.05rem;
    }
    body.light-mode .social-box { background: rgba(0,0,0,0.02); }

    .social-box i { font-size: 2.5rem; transition: 0.4s; }
    .social-box:hover { transform: translateY(-10px) scale(1.05); }
    
    .social-box.whatsapp:hover { background: rgba(37, 211, 102, 0.15); border-color: #25D366; color: #25D366; box-shadow: 0 10px 20px rgba(37, 211, 102, 0.3); }
    .social-box.instagram:hover { background: rgba(225, 48, 108, 0.15); border-color: #E1306C; color: #E1306C; box-shadow: 0 10px 20px rgba(225, 48, 108, 0.3); }
    .social-box.email:hover { background: rgba(234, 67, 53, 0.15); border-color: #EA4335; color: #EA4335; box-shadow: 0 10px 20px rgba(234, 67, 53, 0.3); }
    .social-box.linkedin:hover { background: rgba(0, 119, 181, 0.15); border-color: #0077B5; color: #0077B5; box-shadow: 0 10px 20px rgba(0, 119, 181, 0.3); }
    .social-box.github:hover { background: rgba(255, 255, 255, 0.15); border-color: #ffffff; color: #ffffff; box-shadow: 0 10px 20px rgba(255, 255, 255, 0.3); }
    body.light-mode .social-box.github:hover { background: rgba(0, 0, 0, 0.1); border-color: #111111; color: #111111; }

    .contact-form { flex: 1; min-width: 300px; background: rgba(0, 0, 0, 0.2); padding: 40px; border-radius: 20px; border: 1px solid var(--border-color); }
    body.light-mode .contact-form { background: rgba(255, 255, 255, 0.5); }

    .contact-form input, .contact-form textarea { 
      width: 100%; padding: 18px; margin-bottom: 20px; 
      background: var(--input-bg); border: 1px solid var(--border-color); 
      border-radius: 12px; color: var(--text-color); font-family: inherit; 
      outline: none; transition: 0.3s; font-size: 1rem;
    }
    .contact-form input:focus, .contact-form textarea:focus { 
      border-color: var(--primary); box-shadow: 0 0 15px rgba(0, 255, 204, 0.2); 
    }
    .contact-form .btn { width: 100%; font-size: 1.1rem; padding: 18px; }

    /* Success Message Box */
    .success-message {
      display: none;
      background: rgba(0, 255, 204, 0.1);
      border: 2px solid var(--primary);
      border-radius: 16px;
      padding: 30px 25px;
      text-align: center;
      animation: fadeIn 0.5s ease;
    }
    .success-message.show { display: block; }
    .success-message h3 { color: var(--primary); font-size: 1.8rem; margin-bottom: 10px; }
    .success-message p { color: var(--text-color); font-weight: bold; margin-bottom: 8px; font-size: 1.1rem; }
    .success-message .brand-line { color: var(--secondary); font-size: 1.15rem; font-weight: 900; letter-spacing: 1px; }

    @keyframes fadeIn { from { opacity: 0; transform: translateY(10px); } to { opacity: 1; transform: translateY(0); } }

    footer { text-align: center; padding: 40px 20px; background: var(--nav-bg); border-top: 1px solid var(--border-color); }
    footer h2 { font-size: 2rem; color: var(--text-color); margin-bottom: 10px; }
    footer p { color: var(--primary); font-weight: bold; letter-spacing: 1px; font-size: 1.1rem; }

    @keyframes blinkCursor { 0%, 100% { border-color: transparent; } 50% { border-color: var(--primary); } }
    @keyframes float { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-15px); } }
    @keyframes floatBox { 0%, 100% { transform: translateY(0); } 50% { transform: translateY(-8px); } }
    @keyframes pulseBadge { 0% { box-shadow: 0 0 0 0 rgba(0, 255, 204, 0.7); } 70% { box-shadow: 0 0 0 10px rgba(0, 255, 204, 0); } 100% { box-shadow: 0 0 0 0 rgba(0, 255, 204, 0); } }
    @keyframes rotateGlow { 100% { transform: rotate(360deg); } }
    @keyframes gradientShift { 0% { background-position: 0% 50%; } 50% { background-position: 100% 50%; } 100% { background-position: 0% 50%; } }

    body.light-mode .id-card {
      background: rgba(255, 255, 255, 0.9);
      border-color: rgba(0, 119, 182, 0.35);
      box-shadow: 0 20px 50px rgba(0, 60, 120, 0.12);
    }
    body.light-mode .id-card-footer {
      background: rgba(0, 119, 182, 0.08);
      border-top-color: rgba(0, 119, 182, 0.15);
      color: var(--text-color);
    }
    body.light-mode .float-tag {
      background: rgba(255, 255, 255, 0.95);
      box-shadow: 0 8px 20px rgba(0, 60, 120, 0.12);
    }
    body.light-mode .gallery-item {
      background: rgba(0, 119, 182, 0.05);
    }

    /* Accessible focus outlines */
    a:focus-visible, button:focus-visible, input:focus-visible, textarea:focus-visible {
      outline: 2px solid var(--primary);
      outline-offset: 2px;
    }

    /* ================= SCROLL PROGRESS BAR ================= */
    .scroll-progress {
      position: fixed;
      top: 70px;
      left: 0;
      height: 3px;
      width: 0%;
      background: linear-gradient(90deg, var(--primary), var(--secondary), #ff2f92);
      z-index: 1001;
      box-shadow: 0 0 10px rgba(0, 255, 204, 0.6);
      transition: width 0.1s linear;
    }

    /* Navbar actions */
    .nav-actions { display: flex; align-items: center; gap: 8px; flex-shrink: 0; }
    .cmd-btn {
      background: var(--card-bg); border: 1px solid var(--border-color);
      color: var(--text-muted); padding: 7px 12px; border-radius: 20px;
      cursor: pointer; font-size: 0.85rem; font-weight: 600;
      display: flex; align-items: center; gap: 6px; transition: 0.3s;
    }
    .cmd-btn:hover { border-color: var(--primary); color: var(--primary); }
    .cmd-btn kbd {
      background: rgba(255,255,255,0.08); border: 1px solid var(--border-color);
      padding: 1px 6px; border-radius: 6px; font-size: 0.72rem; font-family: inherit;
    }
    body.light-mode .cmd-btn kbd { background: rgba(0,0,0,0.06); }

    #gallery .section-title::after { display: none; }
    #home { padding-top: 100px; padding-bottom: 95px; }
    #home .home-text h1 { margin-bottom: 12px; min-height: 76px; }
    #home .role-stack { margin-bottom: 18px; }
    #home .home-text p { margin-bottom: 22px; }
    #home .hero-cta-group { margin-bottom: 22px; }

    /* ================= HERO EXTRAS ================= */
    .availability-pill {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 6px 14px; border-radius: 999px;
      background: rgba(0, 255, 204, 0.08);
      border: 1px solid rgba(0, 255, 204, 0.35);
      color: var(--primary); font-size: 0.82rem; font-weight: 700;
      margin-bottom: 18px; letter-spacing: 0.4px;
    }
    .status-dot {
      width: 9px; height: 9px; border-radius: 50%;
      background: #00ff99; box-shadow: 0 0 10px #00ff99;
      animation: pulseBadge 2s infinite;
    }
    .hero-cta-group { display: flex; flex-wrap: wrap; gap: 14px; align-items: center; margin-bottom: 30px; }
    .btn-outline {
      display: inline-flex; align-items: center; gap: 8px;
      padding: 14px 26px; border-radius: 50px;
      background: transparent; color: var(--text-color);
      border: 1px solid var(--border-color); text-decoration: none;
      font-weight: 700; font-size: 0.98rem; cursor: pointer; transition: 0.3s;
    }
    .btn-outline:hover {
      border-color: var(--primary); color: var(--primary);
      background: rgba(0, 255, 204, 0.08); transform: translateY(-3px);
    }
    .hero-stats {
      display: grid; grid-template-columns: repeat(4, minmax(85px, 1fr));
      gap: 12px; width: 100%; max-width: 520px;
    }
    .stat-box {
      background: var(--card-bg); border: 1px solid var(--border-color);
      border-radius: 14px; padding: 12px 10px; text-align: center;
      backdrop-filter: blur(10px); transition: 0.3s;
    }
    .stat-box:hover { border-color: var(--primary); transform: translateY(-3px); }
    .stat-num {
      font-size: 1.4rem; font-weight: 900; color: var(--primary);
      display: block; line-height: 1.2;
    }
    .stat-label { font-size: 0.72rem; color: var(--text-muted); font-weight: 600; text-transform: uppercase; letter-spacing: 0.5px; }

    /* Media Controls (Gallery / Certificates) */
    .media-controls {
      display: flex; align-items: center; justify-content: center;
      gap: 12px; margin-bottom: 20px; flex-wrap: wrap;
    }
    .pill-btn {
      background: var(--card-bg); border: 1px solid var(--border-color);
      color: var(--text-color); padding: 8px 18px; border-radius: 999px;
      font-size: 0.88rem; font-weight: 700; cursor: pointer;
      display: inline-flex; align-items: center; gap: 8px; transition: 0.3s;
    }
    .pill-btn:hover, .pill-btn.active {
      border-color: var(--primary); color: #000;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      box-shadow: 0 5px 18px rgba(0, 255, 204, 0.25);
    }
    .gallery-wrapper:hover .gallery-row,
    .gallery-wrapper:focus-within .gallery-row,
    .gallery-wrapper.paused .gallery-row { animation-play-state: paused; }
    .gallery-item { cursor: zoom-in; }
    .gallery-item img, .gallery-overlay { pointer-events: none; }
    .gallery-overlay {
      position: absolute; inset: 0;
      background: linear-gradient(to top, rgba(6, 11, 19, 0.82), transparent 55%);
      display: flex; align-items: flex-end; justify-content: space-between;
      padding: 12px 14px; opacity: 0; transition: 0.3s;
      color: #fff; font-size: 0.85rem; font-weight: 700;
    }
    .gallery-item:hover .gallery-overlay { opacity: 1; }
    .gallery-overlay i { color: var(--primary); font-size: 1rem; }

    /* ================= PROJECT FILTERS ================= */
    .filter-bar {
      display: flex; gap: 10px; flex-wrap: wrap; justify-content: center;
      margin-bottom: 18px;
    }
    .project-count {
      color: var(--text-muted); font-size: 0.88rem; margin-bottom: 28px;
      font-weight: 600; text-align: center;
    }
    .card.hidden-card { display: none; }
    .card-link-btn {
      background: none; border: none; color: var(--text-color);
      font-size: 0.9rem; font-weight: 700; cursor: pointer;
      display: inline-flex; align-items: center; gap: 5px; transition: 0.3s; padding: 0;
    }
    .card-link-btn:hover { color: var(--primary); transform: translateX(4px); }
    .project-tags { display: flex; flex-wrap: wrap; gap: 6px; margin-bottom: 16px; }
    .project-tag {
      font-size: 0.72rem; font-weight: 700; padding: 3px 10px;
      border-radius: 999px; background: rgba(0, 136, 255, 0.12);
      border: 1px solid rgba(0, 136, 255, 0.25); color: var(--secondary);
    }

    /* ================= CERTIFICATE ACTIONS ================= */
    .cert-actions { display: flex; align-items: center; gap: 12px; }
    .cert-preview-btn {
      background: rgba(0, 136, 255, 0.12); border: 1px solid rgba(0, 136, 255, 0.35);
      color: var(--secondary); padding: 5px 12px; border-radius: 20px;
      font-size: 0.82rem; font-weight: 700; cursor: pointer; transition: 0.3s;
    }
    .cert-preview-btn:hover { background: var(--secondary); color: #fff; }

    /* ================= CONTACT ENHANCEMENTS ================= */
    .copy-email-bar {
      display: flex; align-items: center; justify-content: space-between;
      gap: 12px; margin-top: 20px; padding: 12px 16px;
      background: rgba(0, 255, 204, 0.06); border: 1px dashed var(--primary);
      border-radius: 14px; flex-wrap: wrap;
    }
    .copy-email-bar span {
      font-size: 0.92rem; font-weight: 700; color: var(--text-color);
      display: flex; align-items: center; gap: 8px; word-break: break-all;
    }
    .copy-email-bar i { color: var(--primary); }
    .copy-email-bar .copy-btn i { color: #000; }
    .copy-btn {
      background: var(--primary); color: #000; border: none;
      padding: 7px 14px; border-radius: 999px; font-weight: 800;
      font-size: 0.8rem; cursor: pointer; transition: 0.25s;
      display: inline-flex; align-items: center; gap: 6px;
    }
    .copy-btn:hover { transform: scale(1.05); }
    .success-message .btn-outline { margin-top: 18px; }

    /* ================= MODALS (LIGHTBOX / PROJECT / CERT / CMD) ================= */
    .modal-backdrop {
      position: fixed; inset: 0; background: rgba(4, 8, 16, 0.84);
      backdrop-filter: blur(10px); z-index: 2000;
      display: none; align-items: center; justify-content: center;
      padding: 20px; animation: fadeIn 0.2s ease;
    }
    .modal-backdrop.open { display: flex; }
    .modal-dialog {
      background: var(--bg-color); border: 1px solid var(--border-color);
      border-radius: 24px; max-width: 680px; width: 100%;
      max-height: 90vh; overflow-y: auto; position: relative;
      box-shadow: 0 30px 80px rgba(0,0,0,0.6), 0 0 35px rgba(0, 255, 204, 0.15);
      padding: 32px; color: var(--text-color);
    }
    .modal-dialog.wide { max-width: 900px; padding: 24px; }
    .modal-close {
      position: absolute; top: 16px; right: 16px;
      width: 38px; height: 38px; border-radius: 50%;
      background: var(--card-bg); border: 1px solid var(--border-color);
      color: var(--text-color); font-size: 1.1rem; cursor: pointer;
      display: flex; align-items: center; justify-content: center; transition: 0.25s;
    }
    .modal-close:hover { border-color: var(--primary); color: var(--primary); transform: rotate(90deg); }
    .modal-badge {
      display: inline-block; padding: 5px 14px; border-radius: 999px;
      background: rgba(0, 255, 204, 0.12); color: var(--primary);
      font-size: 0.8rem; font-weight: 800; margin-bottom: 14px;
    }
    .modal-title { font-size: 1.75rem; margin-bottom: 12px; color: var(--text-color); padding-right: 36px; }
    .modal-desc { color: var(--text-muted); line-height: 1.7; margin-bottom: 20px; font-size: 1rem; }
    .modal-list { list-style: none; display: grid; gap: 10px; margin-bottom: 22px; }
    .modal-list li { display: flex; align-items: flex-start; gap: 10px; color: var(--text-color); font-size: 0.95rem; }
    .modal-list li i { color: var(--primary); margin-top: 3px; }
    .modal-actions { display: flex; gap: 12px; flex-wrap: wrap; margin-top: 10px; }

    /* Lightbox */
    .lightbox-box {
      position: relative; max-width: 92vw; max-height: 86vh;
      display: flex; flex-direction: column; align-items: center; gap: 14px;
    }
    .lightbox-box img {
      max-width: 100%; max-height: 72vh; border-radius: 16px;
      border: 2px solid var(--border-color);
      box-shadow: 0 20px 60px rgba(0,0,0,0.7);
      object-fit: contain; background: #060b13;
    }
    .lightbox-caption {
      color: #fff; font-weight: 700; font-size: 1rem;
      display: flex; align-items: center; gap: 12px;
    }
    .lightbox-nav {
      position: fixed; top: 50%; transform: translateY(-50%);
      width: 48px; height: 48px; border-radius: 50%;
      background: rgba(10, 18, 30, 0.85); border: 1px solid var(--border-color);
      color: #fff; font-size: 1.2rem; cursor: pointer;
      display: flex; align-items: center; justify-content: center; transition: 0.25s;
    }
    .lightbox-nav:hover { border-color: var(--primary); color: var(--primary); }
    .lightbox-prev { left: 20px; }
    .lightbox-next { right: 20px; }

    /* PDF Viewer */
    .pdf-frame {
      width: 100%; height: 65vh; border: 1px solid var(--border-color);
      border-radius: 14px; background: #fff; margin: 14px 0;
    }

    /* Command Palette */
    .cmd-dialog { max-width: 560px; padding: 0; overflow: hidden; align-self: flex-start; margin-top: 10vh; }
    .cmd-input-wrap {
      display: flex; align-items: center; gap: 12px;
      padding: 16px 20px; border-bottom: 1px solid var(--border-color);
    }
    .cmd-input-wrap i { color: var(--primary); font-size: 1.1rem; }
    .cmd-input-wrap input {
      flex: 1; background: transparent; border: none; color: var(--text-color);
      font-size: 1.05rem; outline: none;
    }
    .cmd-list { max-height: 360px; overflow-y: auto; padding: 10px; }
    .cmd-item {
      width: 100%; display: flex; align-items: center; justify-content: space-between;
      padding: 12px 14px; border-radius: 12px; border: none;
      background: transparent; color: var(--text-color); font-size: 0.95rem;
      font-weight: 600; cursor: pointer; text-align: left; transition: 0.15s;
    }
    .cmd-item:hover, .cmd-item.selected {
      background: rgba(0, 255, 204, 0.12); color: var(--primary);
    }
    .cmd-item span { display: flex; align-items: center; gap: 12px; }
    .cmd-item small { color: var(--text-muted); font-size: 0.78rem; }
    .cmd-empty { padding: 24px; text-align: center; color: var(--text-muted); }

    /* ================= AI ASSISTANT WIDGET ================= */
    .ai-fab {
      position: fixed; bottom: 20px; left: 20px; z-index: 1100;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: #000; border: none; border-radius: 999px;
      padding: 12px 20px; font-weight: 900; font-size: 0.95rem;
      cursor: pointer; display: flex; align-items: center; gap: 8px;
      box-shadow: 0 10px 30px rgba(0, 255, 204, 0.35); transition: 0.3s;
    }
    .ai-fab:hover { transform: translateY(-3px) scale(1.04); }
    .ai-panel {
      position: fixed; bottom: 80px; left: 20px; z-index: 1150;
      width: 350px; max-width: calc(100vw - 32px); height: 470px;
      max-height: calc(100vh - 120px);
      background: var(--bg-color); border: 1px solid var(--primary);
      border-radius: 22px; display: none; flex-direction: column; overflow: hidden;
      box-shadow: 0 25px 60px rgba(0,0,0,0.6), 0 0 25px rgba(0, 255, 204, 0.2);
      animation: fadeIn 0.25s ease;
    }
    .ai-panel.open { display: flex; }
    .ai-header {
      padding: 14px 16px; background: var(--card-bg);
      border-bottom: 1px solid var(--border-color);
      display: flex; align-items: center; justify-content: space-between;
    }
    .ai-header-info { display: flex; align-items: center; gap: 10px; }
    .ai-avatar {
      width: 34px; height: 34px; border-radius: 50%;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: #000; display: flex; align-items: center; justify-content: center;
      font-weight: 900;
    }
    .ai-header h4 { font-size: 0.95rem; color: var(--text-color); line-height: 1.2; }
    .ai-header small { font-size: 0.72rem; color: var(--primary); }
    .ai-close {
      background: none; border: none; color: var(--text-muted);
      font-size: 1.1rem; cursor: pointer; padding: 4px 6px;
    }
    .ai-close:hover { color: var(--primary); }
    .ai-messages {
      flex: 1; padding: 14px; overflow-y: auto;
      display: flex; flex-direction: column; gap: 10px;
    }
    .ai-msg {
      max-width: 86%; padding: 10px 14px; border-radius: 16px;
      font-size: 0.88rem; line-height: 1.5; word-wrap: break-word;
    }
    .ai-msg.bot {
      align-self: flex-start; background: var(--card-bg);
      border: 1px solid var(--border-color); color: var(--text-color);
      border-bottom-left-radius: 4px;
    }
    .ai-msg.user {
      align-self: flex-end;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      color: #000; font-weight: 600; border-bottom-right-radius: 4px;
    }
    .ai-msg a { color: var(--primary); font-weight: 700; text-decoration: underline; }
    .ai-quick-prompts {
      display: flex; gap: 6px; flex-wrap: nowrap; overflow-x: auto;
      padding: 8px 12px; border-top: 1px solid var(--border-color);
      scrollbar-width: none;
    }
    .ai-quick-prompts::-webkit-scrollbar { display: none; }
    .ai-chip {
      white-space: nowrap; font-size: 0.74rem; font-weight: 700;
      padding: 5px 10px; border-radius: 999px; cursor: pointer;
      background: rgba(0, 255, 204, 0.08); border: 1px solid var(--border-color);
      color: var(--primary); transition: 0.2s;
    }
    .ai-chip:hover { background: var(--primary); color: #000; }
    .ai-form {
      display: flex; gap: 8px; padding: 10px 12px;
      border-top: 1px solid var(--border-color); background: var(--card-bg);
    }
    .ai-form input {
      flex: 1; padding: 10px 12px; border-radius: 999px;
      border: 1px solid var(--border-color); background: var(--input-bg);
      color: var(--text-color); font-size: 0.88rem; outline: none;
    }
    .ai-form input:focus { border-color: var(--primary); }
    .ai-form button {
      width: 38px; height: 38px; border-radius: 50%; border: none;
      background: var(--primary); color: #000; cursor: pointer;
      display: flex; align-items: center; justify-content: center; flex-shrink: 0;
    }

    /* ================= BACK TO TOP ================= */
    .back-to-top {
      position: fixed; bottom: 78px; right: 20px; z-index: 1000;
      width: 44px; height: 44px; border-radius: 50%;
      background: var(--card-bg); border: 1px solid var(--border-color);
      color: var(--primary); font-size: 1rem; cursor: pointer;
      display: flex; align-items: center; justify-content: center;
      opacity: 0; pointer-events: none; transform: translateY(10px);
      transition: 0.3s; backdrop-filter: blur(10px);
      box-shadow: 0 6px 20px rgba(0,0,0,0.3);
    }
    .back-to-top.show { opacity: 1; pointer-events: auto; transform: translateY(0); }
    .back-to-top:hover { border-color: var(--primary); background: var(--primary); color: #000; }

    /* ================= TOAST ================= */
    .toast {
      position: fixed; top: 88px; right: 20px; z-index: 3000;
      background: var(--card-bg); border: 1px solid var(--primary);
      color: var(--text-color); padding: 12px 20px; border-radius: 14px;
      font-weight: 700; font-size: 0.9rem; display: flex; align-items: center; gap: 10px;
      box-shadow: 0 10px 30px rgba(0,0,0,0.45), 0 0 20px rgba(0, 255, 204, 0.25);
      backdrop-filter: blur(12px);
      opacity: 0; transform: translateX(40px); pointer-events: none; transition: 0.3s;
    }
    .toast.show { opacity: 1; transform: translateX(0); }
    .toast i { color: var(--primary); }

    @media (max-width: 1024px) {
      nav { padding: 0 20px; }
      .nav-links { gap: 5px; }
      .nav-links a { font-size: 0.85rem; padding: 6px 10px; }
      .home-text h1 { font-size: 3.2rem; }
    }

    @media (max-width: 768px) {
      nav { padding: 0 15px; height: 60px; }
      .logo { font-size: 1.3rem; }
      .nav-links { overflow-x: auto; white-space: nowrap; scrollbar-width: none; -ms-overflow-style: none; padding: 5px 0; gap: 4px; }
      .nav-links::-webkit-scrollbar { display: none; }
      .nav-links a { font-size: 0.8rem; padding: 6px 10px; }
      .theme-btn { padding: 6px 10px; font-size: 0.8rem; }

      section { padding: 100px 15px 40px; min-height: auto; }
      .section-title { font-size: 2.2rem; margin-bottom: 15px; }
      .section-subtitle { font-size: 0.95rem; margin-bottom: 35px; }

      .home-content { gap: 40px; text-align: center; }
      .home-text { min-width: 100%; }
      .home-text h1 { font-size: 2.5rem; height: auto; min-height: 60px; }
      .role-stack { align-items: center; }
      .role-tag { font-size: 0.95rem; margin: 0 auto; }
      .home-text p { border-left: none; border-top: 3px solid var(--primary); padding-left: 0; padding-top: 15px; font-size: 1rem; }
      .home-image { min-width: 100%; margin-top: 20px; }
      .float-tag { display: none; }
      .id-card { width: 280px; height: 400px; }
      .hexagon-wrapper { width: 130px; height: 150px; }

      .gallery-item { width: 220px; height: 150px; }

      .skills-bento { gap: 18px; }
      .skill-bento-card { padding: 25px 20px; }
      .skill-feature { grid-column: span 1; }
      .skill-bento-card h3 { font-size: 1.15rem; }
      .skill-bento-card p { font-size: 0.88rem; }
      .small-skill-pill { padding: 8px 14px; font-size: 0.8rem; }
      
      .tech-stack-wrapper { padding: 25px 20px; grid-template-columns: 1fr; gap: 10px; }
      .tech-header { font-size: 0.9rem; }
      .lang-container { flex-direction: column; }
      .lang-box { padding: 18px; }

      .cert-card { width: 280px; }
      .cert-image-box { height: 150px; }
      .cert-content { padding: 20px; }
      .cert-content h3 { font-size: 1.1rem; }

      .grid-container { gap: 20px; }
      .project-img-box { height: 160px; }

      .timeline::before { left: 20px; }
      .timeline-item, .timeline-item:nth-child(even) { flex-direction: column; align-items: flex-start; }
      .timeline-content { width: 100%; text-align: left !important; margin-left: 35px; padding: 25px 20px; }
      .timeline-dot { left: 20px; }
      .timeline-content h3 { font-size: 1.25rem; }
      .timeline-content p { font-size: 0.92rem; }

      .contact-content { padding: 20px; gap: 25px; flex-direction: column; }
      .contact-info { min-width: 100%; }
      .contact-info h3 { font-size: 1.6rem; text-align: center; }
      .contact-info p { font-size: 0.95rem; text-align: center; margin-bottom: 25px; }
      .social-grid { grid-template-columns: repeat(2, 1fr); gap: 12px; }
      .social-box { padding: 15px 10px; font-size: 0.85rem; }
      .social-box i { font-size: 1.6rem; }
      
      .contact-form { padding: 20px 15px; width: 100%; min-width: 100%; border-radius: 16px; }
      .contact-form input, .contact-form textarea { padding: 14px; font-size: 0.95rem; margin-bottom: 15px; }
      .contact-form .btn { padding: 14px; font-size: 1rem; }

      .ticker-title { font-size: 0.7rem; padding: 0 10px; }
      .ticker span { font-size: 0.8rem; }
      .live-clock { bottom: 10px; right: 10px; padding: 6px 12px; font-size: 0.8rem; }
      .scroll-progress { top: 60px; }
      .cmd-btn kbd, .cmd-btn .cmd-label { display: none; }
      .cmd-btn { padding: 7px 10px; }
      .hero-cta-group { justify-content: center; }
      .hero-stats { grid-template-columns: repeat(2, 1fr); margin: 0 auto; }
      .ai-fab { bottom: 10px; left: 10px; padding: 9px 14px; font-size: 0.82rem; }
      .ai-panel { bottom: 58px; left: 10px; height: 420px; }
      .back-to-top { bottom: 56px; right: 10px; width: 38px; height: 38px; }
      .modal-dialog { padding: 22px 18px; }
      .lightbox-nav { width: 38px; height: 38px; font-size: 1rem; }
      .lightbox-prev { left: 8px; }
      .lightbox-next { right: 8px; }
      footer h2 { font-size: 1.6rem; }
      footer p { font-size: 0.95rem; }
    }

    @media (max-width: 480px) {
      .home-text h1 { font-size: 2rem; }
      .id-card { width: 250px; height: 370px; }
      .hexagon-wrapper { width: 115px; height: 135px; }
      .id-name { font-size: 1.6rem; }
      .id-role { font-size: 0.8rem; }
      .gallery-item { width: 180px; height: 130px; }
      .cert-card { width: 250px; }
      .social-grid { grid-template-columns: repeat(2, 1fr); }
      .social-box { padding: 12px 8px; font-size: 0.8rem; }
      .social-box i { font-size: 1.5rem; }
      .contact-form { padding: 18px 12px; }
    }
  </style>
</head>
<body>

  <div class="glow-bg"></div>
  <div class="glow-bg glow-bg-2"></div>

  <div class="live-clock" id="clock">
    <i class="fa-regular fa-clock"></i> <span id="time">00:00:00</span>
  </div>

  <button class="back-to-top" id="backToTop" onclick="scrollToTop()" aria-label="Back to top" title="Back to top">
    <i class="fa-solid fa-arrow-up"></i>
  </button>

  <button class="ai-fab" id="aiFab" onclick="toggleAiPanel()" aria-label="Ask Sahal AI Assistant">
    <i class="fa-solid fa-robot"></i> <span>Ask AI</span>
  </button>

  <div class="ai-panel" id="aiPanel" role="dialog" aria-label="Sahal AI Portfolio Assistant">
    <div class="ai-header">
      <div class="ai-header-info">
        <div class="ai-avatar"><i class="fa-solid fa-sparkles"></i></div>
        <div>
          <h4>Sahal AI Assistant</h4>
          <small><i class="fa-solid fa-circle" style="font-size:0.45rem;"></i> Online • Instant Portfolio Guide</small>
        </div>
      </div>
      <button class="ai-close" onclick="toggleAiPanel()" aria-label="Close AI Assistant"><i class="fa-solid fa-xmark"></i></button>
    </div>
    <div class="ai-messages" id="aiMessages">
      <div class="ai-msg bot">
        Hey! I'm Sahal's portfolio assistant. Ask me about his <strong>skills</strong>, <strong>projects</strong>, <strong>certificates</strong>, <strong>experience</strong>, or how to <strong>contact</strong> him.
      </div>
    </div>
    <div class="ai-quick-prompts">
      <button type="button" class="ai-chip" onclick="sendQuickPrompt('What are your skills?')">Skills</button>
      <button type="button" class="ai-chip" onclick="sendQuickPrompt('Show me your projects')">Projects</button>
      <button type="button" class="ai-chip" onclick="sendQuickPrompt('What certificates do you have?')">Certificates</button>
      <button type="button" class="ai-chip" onclick="sendQuickPrompt('How can I hire or contact Sahal?')">Contact</button>
      <button type="button" class="ai-chip" onclick="sendQuickPrompt('Where are you based & what languages do you speak?')">Info</button>
    </div>
    <form class="ai-form" id="aiForm">
      <input type="text" id="aiInput" placeholder="Ask about Sahal..." autocomplete="off" required>
      <button type="submit" aria-label="Send message"><i class="fa-solid fa-paper-plane"></i></button>
    </form>
  </div>

  <div class="scroll-progress" id="scrollProgress"></div>

  <div class="toast" id="toast" role="status" aria-live="polite">
    <i class="fa-solid fa-circle-check"></i> <span id="toastText">Copied!</span>
  </div>

  <nav>
    <div class="logo">SAHAL</div>
    <div class="nav-links">
      <a href="#home" class="active" id="nav-home">Home</a>
      <a href="#gallery" id="nav-gallery">Gallery</a>
      <a href="#skills" id="nav-skills">Skills</a>
      <a href="#certificates" id="nav-certificates">Certificates</a>
      <a href="#projects" id="nav-projects">Projects</a>
      <a href="#experience" id="nav-experience">Experience</a>
      <a href="#contact" id="nav-contact">Contact</a>
    </div>
    <div class="nav-actions">
      <button class="cmd-btn" onclick="openCmdPalette()" aria-label="Quick search and commands">
        <i class="fa-solid fa-magnifying-glass"></i>
        <span class="cmd-label">Search</span>
        <kbd>Ctrl K</kbd>
      </button>
      <button class="theme-btn" onclick="toggleTheme()" id="themeBtn" aria-label="Toggle dark and light theme">🌙 Dark</button>
    </div>
  </nav>

  <!-- 1. HOME -->
  <section id="home">
    <div class="home-content">
      <div class="home-text">
        <div class="availability-pill">
          <span class="status-dot"></span> Available for Freelance & Remote Roles
        </div>
        <h1><span id="typewriter"></span></h1>
        
        <div class="role-stack">
          <div class="role-tag role-ai" id="role-1">AI Engineer & Automation Specialist</div>
          <div class="role-tag role-creative" id="role-2">Video Editor & Graphic Designer</div>
          <div class="role-tag role-dev" id="role-3">Full-Stack Developer</div>
        </div>

        <p>
          I am a highly experienced <strong>creative technologist</strong>. I build intelligent AI systems, design breathtaking graphics, edit cinematic videos, and develop robust full-stack applications. I don't just write code—I craft complete, automated digital experiences that solve real-world problems and elevate brands.
        </p>
        <div class="hero-cta-group">
          <a href="#projects" class="btn">Explore My Work 🚀</a>
          <a href="#contact" class="btn-outline"><i class="fa-solid fa-paper-plane"></i> Let's Talk</a>
          <button type="button" class="btn-outline" onclick="openCmdPalette()"><i class="fa-solid fa-terminal"></i> Quick Jump</button>
        </div>
        <div class="hero-stats">
          <div class="stat-box"><span class="stat-num" data-target="6">0</span><span class="stat-label">Core Skills</span></div>
          <div class="stat-box"><span class="stat-num" data-target="6">0</span><span class="stat-label">Projects</span></div>
          <div class="stat-box"><span class="stat-num" data-target="2">0</span><span class="stat-label">AI Certs</span></div>
          <div class="stat-box"><span class="stat-num" data-target="2">0</span><span class="stat-label">Languages</span></div>
        </div>
      </div>

      <div class="home-image">
        <div class="float-tag tag-1">React</div>
        <div class="float-tag tag-2">AI</div>
        <div class="float-tag tag-3">Node.js</div>

        <div class="id-card">
          <div class="id-card-profile">
            <div class="hexagon-wrapper">
              <div class="hexagon-shape"></div>
              <div class="hexagon-inner">
                <img src="YOUR PHOTO.png" alt="Sahal">
              </div>
            </div>
            <h2 class="id-name">Sahal Abshir</h2>
            <p class="id-role">AI Engineer</p>
          </div>
          <div class="id-card-footer">
            <div class="id-location">
              <img src="https://upload.wikimedia.org/wikipedia/commons/a/a0/Flag_of_Somalia.svg" alt="Somalia Flag">
              Mogadishu, Somalia
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 2. GALLERY -->
  <section id="gallery">
    <h2 class="section-title">My Gallery</h2>
    <div class="gallery-underline"></div>
    <p class="section-subtitle">A collection of my visual work</p>
    <div class="media-controls">
      <button type="button" class="pill-btn" id="galleryToggleBtn" onclick="toggleGallery()">
        <i class="fa-solid fa-pause"></i> Pause Scroll
      </button>
      <span style="color: var(--text-muted); font-size: 0.88rem;"><i class="fa-solid fa-expand"></i> Click any photo to zoom</span>
    </div>

    <div class="gallery-wrapper" id="galleryWrapper">
      <div class="gallery-row row-top">
        <div class="gallery-item" data-index="0"><p><img src="photo.1.jpeg" alt="Portfolio visual showcase 1"></p><div class="gallery-overlay"><span>Showcase 01</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="1"><p><img src="photo.2.jpeg" alt="Portfolio visual showcase 2"></p><div class="gallery-overlay"><span>Showcase 02</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="2"><p><img src="photo.3.jpeg" alt="Portfolio visual showcase 3"></p><div class="gallery-overlay"><span>Showcase 03</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="3"><p><img src="photo.4.jpeg" alt="Portfolio visual showcase 4"></p><div class="gallery-overlay"><span>Showcase 04</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="4"><p><img src="photo.5.jpeg" alt="Portfolio visual showcase 5"></p><div class="gallery-overlay"><span>Showcase 05</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="5"><p><img src="photo.7.jpeg" alt="Portfolio visual showcase 6"></p><div class="gallery-overlay"><span>Showcase 06</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="6"><p><img src="photo.6.jpeg" alt="Portfolio visual showcase 7"></p><div class="gallery-overlay"><span>Showcase 07</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="1"><p><img src="photo.2.jpeg" alt="Portfolio visual showcase 2"></p><div class="gallery-overlay"><span>Showcase 02</span><i class="fa-solid fa-expand"></i></div></div>
      </div>
      <div class="gallery-row row-bottom">
        <div class="gallery-item" data-index="2"><p><img src="photo.3.jpeg" alt="Portfolio visual showcase 3"></p><div class="gallery-overlay"><span>Showcase 03</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="4"><p><img src="photo.5.jpeg" alt="Portfolio visual showcase 5"></p><div class="gallery-overlay"><span>Showcase 05</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="3"><p><img src="photo.4.jpeg" alt="Portfolio visual showcase 4"></p><div class="gallery-overlay"><span>Showcase 04</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="1"><p><img src="photo.2.jpeg" alt="Portfolio visual showcase 2"></p><div class="gallery-overlay"><span>Showcase 02</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="5"><p><img src="photo.7.jpeg" alt="Portfolio visual showcase 6"></p><div class="gallery-overlay"><span>Showcase 06</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="4"><p><img src="photo.5.jpeg" alt="Portfolio visual showcase 5"></p><div class="gallery-overlay"><span>Showcase 05</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="2"><p><img src="photo.3.jpeg" alt="Portfolio visual showcase 3"></p><div class="gallery-overlay"><span>Showcase 03</span><i class="fa-solid fa-expand"></i></div></div>
        <div class="gallery-item" data-index="0"><p><img src="photo.1.jpeg" alt="Portfolio visual showcase 1"></p><div class="gallery-overlay"><span>Showcase 01</span><i class="fa-solid fa-expand"></i></div></div>
      </div>
    </div>
  </section>

  <!-- 3. SKILLS -->
  <section id="skills">
    <h2 class="section-title">My Expertise</h2>
    <p class="section-subtitle">Technologies & Professional Skills</p>
    
    <div class="skills-bento">
      <div class="skill-bento-card skill-feature">
        <div class="icon-circle"><img src="https://cdn-icons-png.flaticon.com/512/8637/8637099.png" alt="AI Agent"></div>
        <h3>AI Agent Development</h3>
        <p>Building autonomous agents that think, reason, and execute complex tasks automatically for next-generation businesses.</p>
      </div>
      <div class="skill-bento-card">
        <div class="icon-circle"><img src="https://cdn-icons-png.flaticon.com/512/2586/2586641.png" alt="AI Automation"></div>
        <h3>AI Automation</h3>
        <p>Connecting tools and creating seamless automated workflows to save hundreds of hours.</p>
      </div>
      <div class="skill-bento-card">
        <div class="icon-circle"><img src="https://cdn-icons-png.flaticon.com/512/2103/2103633.png" alt="AI Engineer"></div>
        <h3>AI Engineering</h3>
        <p>Integrating LLMs, APIs, and building robust backends for smart applications.</p>
      </div>
      <div class="skill-bento-card">
        <div class="icon-circle"><img src="https://cdn-icons-png.flaticon.com/512/1005/1005141.png" alt="FullStack"></div>
        <h3>Full-Stack Development</h3>
        <p>Building complete web applications from front-end design to back-end databases.</p>
      </div>
      <div class="skill-bento-card">
        <div class="icon-circle"><img src="https://cdn-icons-png.flaticon.com/512/2830/2830284.png" alt="Dispatcher"></div>
        <h3>Dispatcher & Logistics</h3>
        <p>Managing route planning, fleet tracking, and operational supply chain workflows.</p>
      </div>
      <div class="skill-bento-card">
        <div class="icon-circle"><img src="https://cdn-icons-png.flaticon.com/512/2933/2933245.png" alt="Video Editor"></div>
        <h3>Video Editing & Design</h3>
        <p>Creating cinematic videos, motion graphics, and stunning visual brand identities.</p>
      </div>
    </div>

    <div class="small-skills-wrapper">
      <div class="small-skill-pill"><i class="fa-solid fa-headset"></i> Chat Support</div>
      <div class="small-skill-pill"><i class="fa-solid fa-share-nodes"></i> Social Media Assistant</div>
      <div class="small-skill-pill"><i class="fa-solid fa-envelope-open-text"></i> Email Support</div>
      <div class="small-skill-pill"><i class="fa-solid fa-user-tie"></i> Customer Support</div>
      <div class="small-skill-pill"><i class="fa-solid fa-life-ring"></i> Technical Support</div>
      <div class="small-skill-pill"><i class="fa-solid fa-comments"></i> Virtual Assistant</div>
    </div>

    <div class="tech-stack-wrapper" id="techBars">
      <div class="tech-col">
        <div class="tech-item">
          <div class="tech-header"><span>HTML, CSS & JavaScript</span><span>95%</span></div>
          <div class="tech-bar"><div class="tech-fill" data-width="95%"></div></div>
        </div>
        <div class="tech-item">
          <div class="tech-header"><span>React & Node.js</span><span>90%</span></div>
          <div class="tech-bar"><div class="tech-fill" data-width="90%"></div></div>
        </div>
        <div class="tech-item">
          <div class="tech-header"><span>Python for AI</span><span>85%</span></div>
          <div class="tech-bar"><div class="tech-fill" data-width="85%"></div></div>
        </div>
      </div>
      <div class="tech-col">
        <div class="tech-item">
          <div class="tech-header"><span>Premiere Pro & After Effects</span><span>98%</span></div>
          <div class="tech-bar"><div class="tech-fill" data-width="98%"></div></div>
        </div>
        <div class="tech-item">
          <div class="tech-header"><span>Photoshop & Illustrator</span><span>92%</span></div>
          <div class="tech-bar"><div class="tech-fill" data-width="92%"></div></div>
        </div>
        <div class="tech-item">
          <div class="tech-header"><span>Customer Service & Virtual Assist</span><span>100%</span></div>
          <div class="tech-bar"><div class="tech-fill" data-width="100%"></div></div>
        </div>
      </div>
    </div>

    <div class="lang-container">
      <div class="lang-box">
        <h4>🇸🇴 Somali</h4>
        <p>Native / Fluent</p>
      </div>
      <div class="lang-box">
        <h4>🇬🇧 English</h4>
        <p>Professional / Intermediate</p>
      </div>
    </div>
  </section>

  <!-- 4. CERTIFICATES -->
  <section id="certificates">
    <h2 class="section-title">Certificates</h2>
    <p class="section-subtitle">AI & Modern Technology Certifications</p>
    <div class="media-controls">
      <button type="button" class="pill-btn" id="certToggleBtn" onclick="toggleCarousel()">
        <i class="fa-solid fa-pause"></i> Pause Carousel
      </button>
      <span style="color: var(--text-muted); font-size: 0.88rem;"><i class="fa-solid fa-computer-mouse"></i> Or double-click the list</span>
    </div>
    
    <div class="carousel-container" id="certCarousel" ondblclick="toggleCarousel()">
      <div class="carousel-track" id="certTrack">
        
        <div class="cert-card">
          <div class="cert-image-box hp-logo">
            <i class="fa-solid fa-award"></i>
            <span>HP Foundation Certificate</span>
          </div>
          <div class="cert-content">
            <h3>Strategic Planning in the AI Age</h3>
            <p>Successfully completed HP LIFE online course on strategic planning and AI tools for business decisions.</p>
            <div class="cert-bottom">
              <span class="badge">HP Foundation</span>
              <div class="cert-actions">
                <button type="button" class="cert-preview-btn" onclick="openCertModal('Strategic Planning in the AI Age', 'HP Foundation Certificate', 'hp-certificate.pdf')">Preview</button>
                <a href="hp-certificate.pdf" class="cert-link" target="_blank">PDF →</a>
              </div>
            </div>
          </div>
        </div>

        <div class="cert-card">
          <div class="cert-image-box cisco-logo">
            <i class="fa-solid fa-network-wired"></i>
            <span>Cisco Academy Certificate</span>
          </div>
          <div class="cert-content">
            <h3>Introduction to Modern AI</h3>
            <p>Completed Cisco Networking Academy course on modern AI concepts and applications.</p>
            <div class="cert-bottom">
              <span class="badge">Cisco Academy</span>
              <div class="cert-actions">
                <button type="button" class="cert-preview-btn" onclick="openCertModal('Introduction to Modern AI', 'Cisco Networking Academy Certificate', 'cisco-ai-certificate.pdf.pdf')">Preview</button>
                <a href="cisco-ai-certificate.pdf.pdf" class="cert-link" target="_blank">PDF →</a>
              </div>
            </div>
          </div>
        </div>

        <div class="cert-card" style="opacity: 0.8;">
          <div class="cert-image-box coming-soon-img"><i class="fa-solid fa-hourglass-half"></i></div>
          <div class="cert-content">
            <h3>More AI Certificates</h3>
            <p>I am currently taking more AI and technology courses. New certificates will be added here soon.</p>
            <div class="cert-bottom"><span class="badge">Coming Soon</span></div>
          </div>
        </div>

        <div class="cert-card">
          <div class="cert-image-box hp-logo">
            <i class="fa-solid fa-award"></i>
            <span>HP Foundation Certificate</span>
          </div>
          <div class="cert-content">
            <h3>Strategic Planning in the AI Age</h3>
            <p>Successfully completed HP LIFE online course on strategic planning and AI tools for business decisions.</p>
            <div class="cert-bottom">
              <span class="badge">HP Foundation</span>
              <div class="cert-actions">
                <button type="button" class="cert-preview-btn" onclick="openCertModal('Strategic Planning in the AI Age', 'HP Foundation Certificate', 'hp-certificate.pdf')">Preview</button>
                <a href="hp-certificate.pdf" class="cert-link" target="_blank">PDF →</a>
              </div>
            </div>
          </div>
        </div>
        
        <div class="cert-card">
          <div class="cert-image-box cisco-logo">
            <i class="fa-solid fa-network-wired"></i>
            <span>Cisco Academy Certificate</span>
          </div>
          <div class="cert-content">
            <h3>Introduction to Modern AI</h3>
            <p>Completed Cisco Networking Academy course on modern AI concepts and applications.</p>
            <div class="cert-bottom">
              <span class="badge">Cisco Academy</span>
              <div class="cert-actions">
                <button type="button" class="cert-preview-btn" onclick="openCertModal('Introduction to Modern AI', 'Cisco Networking Academy Certificate', 'cisco-ai-certificate.pdf.pdf')">Preview</button>
                <a href="cisco-ai-certificate.pdf.pdf" class="cert-link" target="_blank">PDF →</a>
              </div>
            </div>
          </div>
        </div>
        
        <div class="cert-card" style="opacity: 0.8;">
          <div class="cert-image-box coming-soon-img"><i class="fa-solid fa-hourglass-half"></i></div>
          <div class="cert-content">
            <h3>More AI Certificates</h3>
            <p>I am currently taking more AI and technology courses. New certificates will be added here soon.</p>
            <div class="cert-bottom"><span class="badge">Coming Soon</span></div>
          </div>
        </div>
        
      </div>
    </div>
  </section>

  <!-- 5. PROJECTS -->
  <section id="projects">
    <h2 class="section-title">Projects</h2>
    <p class="section-subtitle">AI, Automation, Web & Support Solutions</p>

    <div class="filter-bar" role="group" aria-label="Filter projects by category">
      <button type="button" class="pill-btn active" data-filter="all" onclick="filterProjects('all', this)">All Projects</button>
      <button type="button" class="pill-btn" data-filter="ai" onclick="filterProjects('ai', this)"><i class="fa-solid fa-robot"></i> AI & Automation</button>
      <button type="button" class="pill-btn" data-filter="support" onclick="filterProjects('support', this)"><i class="fa-solid fa-headset"></i> Support & VA</button>
      <button type="button" class="pill-btn" data-filter="web" onclick="filterProjects('web', this)"><i class="fa-solid fa-code"></i> Web & Creative</button>
    </div>
    <p class="project-count" id="projectCount">Showing 6 of 6 projects</p>

    <div class="grid-container" id="projectsGrid">
      <div class="card" data-category="ai support">
        <div class="project-img-box">
          <span><i class="fa-solid fa-headset"></i> AI Customer Agent</span>
        </div>
        <div class="project-body">
          <h3>Project Support: AI Customer Agent</h3>
          <p>Built an autonomous AI support agent that handles customer chat and email queries 24/7, improving response speed and reducing workload.</p>
          <div class="project-tags">
            <span class="project-tag">LLMs</span>
            <span class="project-tag">Automation</span>
            <span class="project-tag">Node.js</span>
          </div>
          <div class="card-bottom">
            <span class="badge">Chat & Email Support</span>
            <button type="button" class="card-link-btn" onclick="openProjectModal('ai-agent')">View Details →</button>
          </div>
        </div>
      </div>

      <div class="card" data-category="ai support">
        <div class="project-img-box">
          <span><i class="fa-solid fa-share-nodes"></i> Social Media Assistant</span>
        </div>
        <div class="project-body">
          <h3>Project Support: Social Media Assistant</h3>
          <p>Automated social media scheduling, message replies, and content management to keep brands active and engaged across platforms.</p>
          <div class="project-tags">
            <span class="project-tag">Workflows</span>
            <span class="project-tag">APIs</span>
            <span class="project-tag">Branding</span>
          </div>
          <div class="card-bottom">
            <span class="badge">Social Media</span>
            <button type="button" class="card-link-btn" onclick="openProjectModal('social-assistant')">View Details →</button>
          </div>
        </div>
      </div>

      <div class="card" data-category="support">
        <div class="project-img-box">
          <span><i class="fa-solid fa-life-ring"></i> Tech & Virtual Assist</span>
        </div>
        <div class="project-body">
          <h3>Project Support: Technical & Virtual Assistant</h3>
          <p>Provided full technical support, ticket handling, troubleshooting, and remote virtual assistance for daily business operations.</p>
          <div class="project-tags">
            <span class="project-tag">Ticketing</span>
            <span class="project-tag">Troubleshooting</span>
            <span class="project-tag">Ops</span>
          </div>
          <div class="card-bottom">
            <span class="badge">Technical Support</span>
            <button type="button" class="card-link-btn" onclick="openProjectModal('tech-va')">View Details →</button>
          </div>
        </div>
      </div>

      <div class="card" data-category="ai">
        <div class="project-img-box">
          <span><i class="fa-solid fa-diagram-project"></i> Automation Pipeline</span>
        </div>
        <div class="project-body">
          <h3>AI Workflow & Logistics Dispatcher</h3>
          <p>Streamlined route coordination, status updates, and automated notifications connecting dispatch teams and operational tools.</p>
          <div class="project-tags">
            <span class="project-tag">Python</span>
            <span class="project-tag">Logistics</span>
            <span class="project-tag">AI Agents</span>
          </div>
          <div class="card-bottom">
            <span class="badge">AI Automation</span>
            <button type="button" class="card-link-btn" onclick="openProjectModal('logistics-ai')">View Details →</button>
          </div>
        </div>
      </div>

      <div class="card" data-category="web">
        <div class="project-img-box">
          <span><i class="fa-solid fa-laptop-code"></i> Full-Stack Web App</span>
        </div>
        <div class="project-body">
          <h3>Interactive Portfolio & Client Hub</h3>
          <p>Responsive dark/light single-page experience with an interactive command palette, AI guide, filterable showcase, and Gmail integration.</p>
          <div class="project-tags">
            <span class="project-tag">HTML/CSS</span>
            <span class="project-tag">JavaScript</span>
            <span class="project-tag">UI/UX</span>
          </div>
          <div class="card-bottom">
            <span class="badge">Full-Stack Web</span>
            <button type="button" class="card-link-btn" onclick="openProjectModal('portfolio-hub')">View Details →</button>
          </div>
        </div>
      </div>

      <div class="card" data-category="web">
        <div class="project-img-box">
          <span><i class="fa-solid fa-film"></i> Video & Brand Kit</span>
        </div>
        <div class="project-body">
          <h3>Cinematic Video & Brand Identity Suite</h3>
          <p>End-to-end visual production combining motion graphics, color-graded video edits, and cohesive social assets for digital brands.</p>
          <div class="project-tags">
            <span class="project-tag">Premiere Pro</span>
            <span class="project-tag">After Effects</span>
            <span class="project-tag">Photoshop</span>
          </div>
          <div class="card-bottom">
            <span class="badge">Creative Design</span>
            <button type="button" class="card-link-btn" onclick="openProjectModal('creative-suite')">View Details →</button>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 6. EXPERIENCE -->
  <section id="experience">
    <h2 class="section-title">Experience</h2>
    <p class="section-subtitle">My Professional Journey</p>
    <div class="timeline">
      <div class="timeline-item">
        <div class="timeline-content">
          <h3>AI Automation Engineer</h3>
          <span class="date">2024 - Present</span>
          <p>Building custom AI agents and integrating them into business workflows to automate repetitive tasks, saving companies thousands of hours.</p>
        </div>
        <div class="timeline-dot"></div><div style="width: 45%;"></div>
      </div>
      <div class="timeline-item">
        <div class="timeline-content">
          <h3>Creative Director & Editor</h3>
          <span class="date">2022 - 2024</span>
          <p>Led video production and graphic design projects, delivering high-engagement cinematic content for top brands and tech startups.</p>
        </div>
        <div class="timeline-dot"></div><div style="width: 45%;"></div>
      </div>
      <div class="timeline-item">
        <div class="timeline-content">
          <h3>Full-Stack Developer</h3>
          <span class="date">2020 - 2022</span>
          <p>Developed and maintained high-performance web applications using modern JavaScript frameworks and robust back-end architecture.</p>
        </div>
        <div class="timeline-dot"></div><div style="width: 45%;"></div>
      </div>
    </div>
  </section>

  <!-- 7. CONTACT (ALL LINKS FIXED + GMAIL COMPOSE) -->
  <section id="contact">
    <h2 class="section-title">Get In Touch</h2>
    <p class="section-subtitle">Let's Connect</p>
    
    <div class="contact-content">
      
      <div class="contact-info">
        <h3>Let's build something <span>amazing</span>.</h3>
        <p>Whether you need a custom AI agent, a cinematic video, stunning graphics, or a full-stack website, my inbox is always open! Click any link below to connect with me instantly.</p>
        
        <div class="social-grid">
          <!-- FIXED WHATSAPP LINK -->
          <a href="https://wa.me/252610404329" class="social-box whatsapp" target="_blank">
            <i class="fa-brands fa-whatsapp"></i> WhatsApp
          </a>
          <!-- FIXED INSTAGRAM LINK -->
          <a href="https://www.instagram.com/l.zaheil_11" class="social-box instagram" target="_blank">
            <i class="fa-brands fa-instagram"></i> Instagram
          </a>
          <!-- FIXED EMAIL LINK -->
          <a href="mailto:sahalabshir25@gmail.com" class="social-box email" target="_blank">
            <i class="fa-solid fa-envelope"></i> Email
          </a>
          <!-- FIXED LINKEDIN LINK -->
          <a href="https://www.linkedin.com/in/sahal-abshir-a65b453b5" class="social-box linkedin" target="_blank">
            <i class="fa-brands fa-linkedin"></i> LinkedIn
          </a>
          <!-- FIXED GITHUB LINK -->
          <a href="https://github.com/realpato7" class="social-box github" target="_blank">
            <i class="fa-brands fa-github"></i> GitHub
          </a>
        </div>

        <div class="copy-email-bar">
          <span><i class="fa-solid fa-at"></i> sahalabshir25@gmail.com</span>
          <button type="button" class="copy-btn" onclick="copyEmail()">
            <i class="fa-regular fa-copy"></i> Copy Email
          </button>
        </div>
      </div>

      <!-- FORM GOES TO GMAIL COMPOSE -->
      <div style="flex: 1; min-width: 300px;">
        <form class="contact-form" id="gmailForm">
          <input type="text" id="senderName" placeholder="Your Name" required>
          <input type="email" id="senderEmail" placeholder="Your Email (Optional)">
          <textarea id="senderMessage" rows="4" placeholder="Your Message..." required></textarea>
          <button type="submit" class="btn">Submit</button>
        </form>

        <!-- SUCCESS MESSAGE -->
        <div class="success-message" id="successMsg">
          <h3>Done ✅</h3>
          <p>Thanks for connecting! 🎉</p>
          <p class="brand-line">ENG SAHAL ABSHIR SAHAL BULAALE HIGH TECH</p>
          <button type="button" class="btn-outline" onclick="resetContactForm()">
            <i class="fa-solid fa-rotate-left"></i> Send Another Message
          </button>
        </div>
      </div>
      
    </div>
  </section>

  <!-- MOVED BREAKING NEWS TICKER -->
  <div class="ticker-wrap">
    <div class="ticker-title">LIVE NEWS</div>
    <div class="ticker">
      <span><i class="fa-solid fa-bolt"></i> Breaking: Sahal is an Expert AI Engineer & Full-Stack Developer.</span>
      <span><i class="fa-solid fa-microchip"></i> Building next-generation AI Agents & Automations.</span>
      <span><i class="fa-solid fa-code"></i> Available for freelance projects worldwide.</span>
      <span><i class="fa-solid fa-bolt"></i> Breaking: Sahal is an Expert AI Engineer & Full-Stack Developer.</span>
      <span><i class="fa-solid fa-microchip"></i> Building next-generation AI Agents & Automations.</span>
      <span><i class="fa-solid fa-code"></i> Available for freelance projects worldwide.</span>
    </div>
  </div>

  <footer>
    <h2>Sahal</h2>
    <p>AI Engineer & Full-Stack Developer</p>
  </footer>

  <!-- PROJECT DETAILS MODAL -->
  <div class="modal-backdrop" id="projectModal" role="dialog" aria-modal="true" aria-labelledby="projModalTitle">
    <div class="modal-dialog">
      <button type="button" class="modal-close" onclick="closeModal('projectModal')" aria-label="Close modal"><i class="fa-solid fa-xmark"></i></button>
      <span class="modal-badge" id="projModalBadge">Category</span>
      <h3 class="modal-title" id="projModalTitle">Project Title</h3>
      <p class="modal-desc" id="projModalDesc"></p>
      <div class="project-tags" id="projModalTags"></div>
      <ul class="modal-list" id="projModalHighlights"></ul>
      <div class="modal-actions">
        <a href="#contact" class="btn" onclick="closeModal('projectModal')"><i class="fa-solid fa-envelope"></i> Ask About This Project</a>
        <a href="https://github.com/realpato7" class="btn-outline" target="_blank" rel="noopener"><i class="fa-brands fa-github"></i> Visit GitHub</a>
      </div>
    </div>
  </div>

  <!-- GALLERY LIGHTBOX MODAL -->
  <div class="modal-backdrop" id="lightboxModal" role="dialog" aria-modal="true" aria-label="Image preview">
    <button type="button" class="modal-close" style="position:fixed; top:20px; right:20px;" onclick="closeModal('lightboxModal')" aria-label="Close lightbox"><i class="fa-solid fa-xmark"></i></button>
    <button type="button" class="lightbox-nav lightbox-prev" onclick="shiftLightbox(-1)" aria-label="Previous image"><i class="fa-solid fa-chevron-left"></i></button>
    <div class="lightbox-box">
      <img id="lightboxImg" alt="">
      <div class="lightbox-caption">
        <span id="lightboxTitle">Showcase</span>
        <span id="lightboxCounter" style="color: var(--primary);">1 / 7</span>
      </div>
    </div>
    <button type="button" class="lightbox-nav lightbox-next" onclick="shiftLightbox(1)" aria-label="Next image"><i class="fa-solid fa-chevron-right"></i></button>
  </div>

  <!-- CERTIFICATE PREVIEW MODAL -->
  <div class="modal-backdrop" id="certModal" role="dialog" aria-modal="true" aria-labelledby="certModalTitle">
    <div class="modal-dialog wide">
      <button type="button" class="modal-close" onclick="closeModal('certModal')" aria-label="Close certificate preview"><i class="fa-solid fa-xmark"></i></button>
      <span class="modal-badge" id="certModalIssuer">Certificate</span>
      <h3 class="modal-title" id="certModalTitle">Certificate Title</h3>
      <iframe class="pdf-frame" id="certModalFrame" title="Certificate PDF preview"></iframe>
      <div class="modal-actions">
        <a href="#" id="certModalLink" class="btn" target="_blank" rel="noopener"><i class="fa-solid fa-arrow-up-right-from-square"></i> Open Full PDF</a>
        <a href="#" id="certModalDownload" class="btn-outline" download><i class="fa-solid fa-download"></i> Download PDF</a>
      </div>
    </div>
  </div>

  <!-- COMMAND PALETTE MODAL -->
  <div class="modal-backdrop" id="cmdModal" role="dialog" aria-modal="true" aria-label="Quick command palette">
    <div class="modal-dialog cmd-dialog">
      <div class="cmd-input-wrap">
        <i class="fa-solid fa-magnifying-glass"></i>
        <input type="text" id="cmdInput" placeholder="Jump to section, toggle theme, copy email..." autocomplete="off">
        <button type="button" class="ai-close" onclick="closeModal('cmdModal')" aria-label="Close command palette"><i class="fa-solid fa-xmark"></i></button>
      </div>
      <div class="cmd-list" id="cmdList"></div>
    </div>
  </div>

  <script>
    // 1. LIGHT / DARK MODE TOGGLE (with localStorage persistence)
    function applyTheme(mode) {
      const btn = document.getElementById("themeBtn");
      if (mode === "light") {
        document.body.classList.add("light-mode");
        btn.innerHTML = "☀️ Light";
      } else {
        document.body.classList.remove("light-mode");
        btn.innerHTML = "🌙 Dark";
      }
    }
    function toggleTheme() {
      const isLight = document.body.classList.contains("light-mode");
      const next = isLight ? "dark" : "light";
      applyTheme(next);
      try { localStorage.setItem("sahal-theme", next); } catch (_) {}
      showToast(`Switched to ${next === "light" ? "Light" : "Dark"} Mode`);
    }
    try {
      const savedTheme = localStorage.getItem("sahal-theme");
      if (savedTheme) applyTheme(savedTheme);
    } catch (_) {}

    // Toast notification helper
    let toastTimer;
    function showToast(message) {
      const toast = document.getElementById("toast");
      const text = document.getElementById("toastText");
      text.textContent = message;
      toast.classList.add("show");
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => toast.classList.remove("show"), 2600);
    }

    // 2. LIVE CLOCK
    function updateClock() {
      const now = new Date();
      document.getElementById("time").innerText = now.toLocaleTimeString("en-US", { hour12: false });
    }
    setInterval(updateClock, 1000);
    updateClock();

    // 3. SCROLL PROGRESS, BACK-TO-TOP & NAVIGATION HIGHLIGHT
    const sections = document.querySelectorAll("section");
    const navLinks = document.querySelectorAll(".nav-links a");
    const scrollProgress = document.getElementById("scrollProgress");
    const backToTopBtn = document.getElementById("backToTop");

    function handleScroll() {
      const scrollTop = window.scrollY;
      const docHeight = document.documentElement.scrollHeight - window.innerHeight;
      const pct = docHeight > 0 ? (scrollTop / docHeight) * 100 : 0;
      scrollProgress.style.width = `${Math.min(100, Math.max(0, pct))}%`;
      backToTopBtn.classList.toggle("show", scrollTop > 350);

      let current = "home";
      sections.forEach((section) => {
        if (scrollTop >= section.offsetTop - 160) {
          current = section.getAttribute("id");
        }
      });
      navLinks.forEach((link) => {
        link.classList.toggle("active", link.getAttribute("href") === `#${current}`);
      });
    }
    window.addEventListener("scroll", handleScroll, { passive: true });
    handleScroll();

    function scrollToTop() {
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    // 4. TYPEWRITER + ROLES HIGHLIGHT + HERO STATS COUNTER
    const typewriterText = "Hi, I am Sahal";
    const typewriterElement = document.getElementById("typewriter");
    const roles = [document.getElementById("role-1"), document.getElementById("role-2"), document.getElementById("role-3")];
    let charIdx = 0;
    let isDeleting = false;
    let rolesHighlighted = false;

    function runAnimation() {
      if (!isDeleting && charIdx < typewriterText.length) {
        typewriterElement.textContent += typewriterText.charAt(charIdx);
        charIdx++;
        setTimeout(runAnimation, 100);
      } else if (!isDeleting && charIdx === typewriterText.length) {
        if (!rolesHighlighted) {
          rolesHighlighted = true;
          let roleIndex = 0;
          function highlightRoles() {
            if (roleIndex < roles.length) {
              roles[roleIndex].classList.add("active-role");
              roleIndex++;
              setTimeout(highlightRoles, 500);
            }
          }
          highlightRoles();
        }
        isDeleting = true;
        setTimeout(runAnimation, 2200);
      } else if (isDeleting && charIdx > 0) {
        typewriterElement.textContent = typewriterElement.textContent.slice(0, -1);
        charIdx--;
        setTimeout(runAnimation, 50);
      } else if (isDeleting && charIdx === 0) {
        isDeleting = false;
        setTimeout(runAnimation, 700);
      }
    }

    function animateCounters() {
      document.querySelectorAll(".stat-num").forEach((el) => {
        const target = parseInt(el.getAttribute("data-target"), 10) || 0;
        let current = 0;
        const stepMs = Math.max(40, Math.floor(600 / Math.max(target, 1)));
        const timer = setInterval(() => {
          current++;
          el.textContent = current;
          if (current >= target) clearInterval(timer);
        }, stepMs);
      });
    }

    window.addEventListener("load", () => {
      setTimeout(runAnimation, 400);
      animateCounters();
    });

    // 5. EXPERIENCE SCROLL REVEAL (reliable observer + scroll fallback)
    const timelineItems = document.querySelectorAll(".timeline-item");
    function revealVisibleTimeline() {
      const triggerY = window.innerHeight * 0.92;
      timelineItems.forEach((item) => {
        if (item.getBoundingClientRect().top <= triggerY) {
          item.classList.add("show");
        }
      });
    }
    const observer = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) entry.target.classList.add("show");
      });
    }, { threshold: 0.05 });
    timelineItems.forEach((item) => observer.observe(item));
    window.addEventListener("scroll", revealVisibleTimeline, { passive: true });
    window.addEventListener("load", revealVisibleTimeline);
    revealVisibleTimeline();

    // 6. ANIMATED SKILL BARS ON SCROLL
    const skillObserver = new IntersectionObserver((entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          const bar = entry.target;
          bar.style.width = bar.getAttribute("data-width");
          skillObserver.unobserve(bar);
        }
      });
    }, { threshold: 0.5 });
    document.querySelectorAll(".tech-fill").forEach((bar) => skillObserver.observe(bar));

    // 7. GALLERY CONTROLS & LIGHTBOX
    const galleryImages = [
      { src: "photo.1.jpeg", title: "Showcase 01" },
      { src: "photo.2.jpeg", title: "Showcase 02" },
      { src: "photo.3.jpeg", title: "Showcase 03" },
      { src: "photo.4.jpeg", title: "Showcase 04" },
      { src: "photo.5.jpeg", title: "Showcase 05" },
      { src: "photo.7.jpeg", title: "Showcase 06" },
      { src: "photo.6.jpeg", title: "Showcase 07" }
    ];
    let currentLightboxIdx = 0;

    function toggleGallery() {
      const wrapper = document.getElementById("galleryWrapper");
      const btn = document.getElementById("galleryToggleBtn");
      const paused = wrapper.classList.toggle("paused");
      btn.innerHTML = paused
        ? '<i class="fa-solid fa-play"></i> Resume Scroll'
        : '<i class="fa-solid fa-pause"></i> Pause Scroll';
    }

    function openLightbox(idx) {
      currentLightboxIdx = (idx + galleryImages.length) % galleryImages.length;
      const item = galleryImages[currentLightboxIdx];
      const img = document.getElementById("lightboxImg");
      img.src = item.src;
      img.alt = item.title;
      document.getElementById("lightboxTitle").textContent = item.title;
      document.getElementById("lightboxCounter").textContent = `${currentLightboxIdx + 1} / ${galleryImages.length}`;
      openModal("lightboxModal");
    }

    function shiftLightbox(delta) {
      openLightbox(currentLightboxIdx + delta);
    }

    document.querySelectorAll(".gallery-item").forEach((item) => {
      item.setAttribute("tabindex", "0");
      item.setAttribute("role", "button");
      item.setAttribute("aria-label", "Open gallery photo");
      const idx = parseInt(item.getAttribute("data-index"), 10) || 0;
      item.addEventListener("click", () => openLightbox(idx));
      item.addEventListener("keydown", (e) => {
        if (e.key === "Enter" || e.key === " ") {
          e.preventDefault();
          openLightbox(idx);
        }
      });
    });

    // 8. CERTIFICATE CAROUSEL TOGGLE & PDF PREVIEW
    function toggleCarousel() {
      const track = document.getElementById("certTrack");
      const btn = document.getElementById("certToggleBtn");
      const paused = track.classList.toggle("paused");
      btn.innerHTML = paused
        ? '<i class="fa-solid fa-play"></i> Resume Carousel'
        : '<i class="fa-solid fa-pause"></i> Pause Carousel';
    }

    function openCertModal(title, issuer, pdfUrl) {
      document.getElementById("certModalTitle").textContent = title;
      document.getElementById("certModalIssuer").textContent = issuer;
      document.getElementById("certModalFrame").src = pdfUrl;
      document.getElementById("certModalLink").href = pdfUrl;
      document.getElementById("certModalDownload").href = pdfUrl;
      openModal("certModal");
    }

    // 9. PROJECT FILTERS & DETAILS MODAL
    const projectsData = {
      "ai-agent": {
        badge: "Chat & Email Support",
        title: "Project Support: AI Customer Agent",
        desc: "An autonomous AI support agent designed to handle customer chat and email inquiries around the clock, reducing response times and freeing human teams for complex cases.",
        tags: ["LLMs", "AI Automation", "Chat & Email", "Node.js"],
        highlights: [
          "Instant 24/7 replies across chat and email channels.",
          "Automated ticket triage and smart handoff to human agents.",
          "Consistent brand tone with knowledge-grounded responses."
        ]
      },
      "social-assistant": {
        badge: "Social Media",
        title: "Project Support: Social Media Assistant",
        desc: "Automated social media workflows covering content scheduling, direct-message replies, and ongoing platform engagement for active digital brands.",
        tags: ["Workflows", "APIs", "Content Ops", "Branding"],
        highlights: [
          "Scheduled multi-platform publishing with consistent cadence.",
          "Faster replies to comments and customer DMs.",
          "Organized content pipelines aligned with brand identity."
        ]
      },
      "tech-va": {
        badge: "Technical Support",
        title: "Project Support: Technical & Virtual Assistant",
        desc: "Comprehensive technical support, ticket handling, troubleshooting, and dependable remote virtual assistance for day-to-day business operations.",
        tags: ["Ticketing", "Troubleshooting", "Virtual Assist", "Customer Care"],
        highlights: [
          "Structured troubleshooting and issue resolution workflows.",
          "Clear client communication in both Somali and English.",
          "Reliable remote operational support across daily tasks."
        ]
      },
      "logistics-ai": {
        badge: "AI Automation",
        title: "AI Workflow & Logistics Dispatcher",
        desc: "Operational workflow coordination combining route planning, fleet tracking visibility, and automated notifications to keep dispatch teams synchronized.",
        tags: ["Python", "Logistics", "Dispatch", "AI Agents"],
        highlights: [
          "Streamlined route planning and shipment status tracking.",
          "Automated alerts to reduce manual follow-up work.",
          "Connects everyday business tools into one reliable flow."
        ]
      },
      "portfolio-hub": {
        badge: "Full-Stack Web",
        title: "Interactive Portfolio & Client Hub",
        desc: "A responsive dark/light showcase built with clean modern HTML, CSS, and JavaScript—featuring a command palette, AI assistant, lightbox gallery, and Gmail compose integration.",
        tags: ["HTML/CSS", "JavaScript", "Responsive UI", "Accessibility"],
        highlights: [
          "Persistent dark/light theme with smooth visual transitions.",
          "Keyboard-accessible Command Palette (Ctrl+K) and modals.",
          "Built-in interactive assistant and filterable project grid."
        ]
      },
      "creative-suite": {
        badge: "Creative Design",
        title: "Cinematic Video & Brand Identity Suite",
        desc: "End-to-end visual storytelling combining cinematic video editing, motion graphics, and cohesive brand identity designs for digital campaigns and startups.",
        tags: ["Premiere Pro", "After Effects", "Photoshop", "Illustrator"],
        highlights: [
          "High-engagement video edits with motion graphics.",
          "Cohesive visual assets tailored for web and social media.",
          "Consistent color grading and crisp typography."
        ]
      }
    };

    function filterProjects(category, btnEl) {
      document.querySelectorAll(".filter-bar .pill-btn").forEach((b) => b.classList.remove("active"));
      if (btnEl) btnEl.classList.add("active");
      const cards = document.querySelectorAll("#projectsGrid .card");
      let shown = 0;
      cards.forEach((card) => {
        const cats = (card.getAttribute("data-category") || "").split(" ");
        const match = category === "all" || cats.includes(category);
        card.classList.toggle("hidden-card", !match);
        if (match) shown++;
      });
      document.getElementById("projectCount").textContent = `Showing ${shown} of ${cards.length} projects`;
    }

    function openProjectModal(id) {
      const data = projectsData[id];
      if (!data) return;
      document.getElementById("projModalBadge").textContent = data.badge;
      document.getElementById("projModalTitle").textContent = data.title;
      document.getElementById("projModalDesc").textContent = data.desc;
      document.getElementById("projModalTags").innerHTML = data.tags
        .map((t) => `<span class="project-tag">${t}</span>`)
        .join("");
      document.getElementById("projModalHighlights").innerHTML = data.highlights
        .map((h) => `<li><i class="fa-solid fa-circle-check"></i><span>${h}</span></li>`)
        .join("");
      openModal("projectModal");
    }

    // 10. MODAL HELPERS & KEYBOARD SHORTCUTS
    function openModal(id) {
      const el = document.getElementById(id);
      if (el) el.classList.add("open");
    }
    function closeModal(id) {
      const el = document.getElementById(id);
      if (!el) return;
      el.classList.remove("open");
      if (id === "certModal") {
        document.getElementById("certModalFrame").src = "about:blank";
      }
    }
    document.querySelectorAll(".modal-backdrop").forEach((backdrop) => {
      backdrop.addEventListener("click", (e) => {
        if (e.target === backdrop) closeModal(backdrop.id);
      });
    });

    // 11. COMMAND PALETTE (Ctrl+K / Cmd+K)
    const commands = [
      { label: "Go to Home", icon: "fa-house", hint: "Section", action: () => location.hash = "#home" },
      { label: "Go to Gallery", icon: "fa-images", hint: "Section", action: () => location.hash = "#gallery" },
      { label: "Go to Skills", icon: "fa-microchip", hint: "Section", action: () => location.hash = "#skills" },
      { label: "Go to Certificates", icon: "fa-certificate", hint: "Section", action: () => location.hash = "#certificates" },
      { label: "Go to Projects", icon: "fa-diagram-project", hint: "Section", action: () => location.hash = "#projects" },
      { label: "Go to Experience", icon: "fa-briefcase", hint: "Section", action: () => location.hash = "#experience" },
      { label: "Go to Contact", icon: "fa-envelope", hint: "Section", action: () => location.hash = "#contact" },
      { label: "Toggle Dark / Light Theme", icon: "fa-circle-half-stroke", hint: "Theme", action: toggleTheme },
      { label: "Ask Sahal AI Assistant", icon: "fa-robot", hint: "Chat", action: () => toggleAiPanel(true) },
      { label: "Copy Email Address", icon: "fa-copy", hint: "sahalabshir25@gmail.com", action: copyEmail },
      { label: "Preview HP Certificate", icon: "fa-award", hint: "PDF", action: () => openCertModal("Strategic Planning in the AI Age", "HP Foundation Certificate", "hp-certificate.pdf") },
      { label: "Preview Cisco AI Certificate", icon: "fa-network-wired", hint: "PDF", action: () => openCertModal("Introduction to Modern AI", "Cisco Networking Academy Certificate", "cisco-ai-certificate.pdf.pdf") },
      { label: "Open WhatsApp", icon: "fa-brands fa-whatsapp", hint: "External", action: () => window.open("https://wa.me/252610404329", "_blank", "noopener") },
      { label: "Open GitHub", icon: "fa-brands fa-github", hint: "External", action: () => window.open("https://github.com/realpato7", "_blank", "noopener") }
    ];
    let cmdFiltered = [...commands];
    let cmdSelectedIdx = 0;

    function openCmdPalette() {
      const input = document.getElementById("cmdInput");
      input.value = "";
      cmdFiltered = [...commands];
      cmdSelectedIdx = 0;
      renderCmdList();
      openModal("cmdModal");
      setTimeout(() => input.focus(), 50);
    }

    function renderCmdList() {
      const list = document.getElementById("cmdList");
      if (!cmdFiltered.length) {
        list.innerHTML = '<div class="cmd-empty">No matching commands found.</div>';
        return;
      }
      list.innerHTML = cmdFiltered.map((cmd, idx) => {
        const iconClass = cmd.icon.includes(" ") ? cmd.icon : `fa-solid ${cmd.icon}`;
        return `<button type="button" class="cmd-item ${idx === cmdSelectedIdx ? "selected" : ""}" data-idx="${idx}">
          <span><i class="${iconClass}"></i> ${cmd.label}</span>
          <small>${cmd.hint}</small>
        </button>`;
      }).join("");
      list.querySelectorAll(".cmd-item").forEach((btn) => {
        btn.addEventListener("click", () => runCmd(parseInt(btn.getAttribute("data-idx"), 10)));
      });
    }

    function runCmd(idx) {
      const cmd = cmdFiltered[idx];
      if (!cmd) return;
      closeModal("cmdModal");
      cmd.action();
    }

    document.getElementById("cmdInput").addEventListener("input", (e) => {
      const q = e.target.value.trim().toLowerCase();
      cmdFiltered = commands.filter((c) => c.label.toLowerCase().includes(q) || c.hint.toLowerCase().includes(q));
      cmdSelectedIdx = 0;
      renderCmdList();
    });

    document.addEventListener("keydown", (e) => {
      if ((e.ctrlKey || e.metaKey) && e.key.toLowerCase() === "k") {
        e.preventDefault();
        openCmdPalette();
        return;
      }
      if (e.key === "Escape") {
        ["projectModal", "lightboxModal", "certModal", "cmdModal"].forEach(closeModal);
        document.getElementById("aiPanel").classList.remove("open");
        return;
      }
      if (document.getElementById("lightboxModal").classList.contains("open")) {
        if (e.key === "ArrowRight") shiftLightbox(1);
        if (e.key === "ArrowLeft") shiftLightbox(-1);
        return;
      }
      if (document.getElementById("cmdModal").classList.contains("open")) {
        if (e.key === "ArrowDown") {
          e.preventDefault();
          cmdSelectedIdx = (cmdSelectedIdx + 1) % Math.max(1, cmdFiltered.length);
          renderCmdList();
        } else if (e.key === "ArrowUp") {
          e.preventDefault();
          cmdSelectedIdx = (cmdSelectedIdx - 1 + Math.max(1, cmdFiltered.length)) % Math.max(1, cmdFiltered.length);
          renderCmdList();
        } else if (e.key === "Enter") {
          e.preventDefault();
          runCmd(cmdSelectedIdx);
        }
      }
    });

    // 12. AI PORTFOLIO ASSISTANT
    function toggleAiPanel(forceOpen) {
      const panel = document.getElementById("aiPanel");
      if (forceOpen === true) panel.classList.add("open");
      else panel.classList.toggle("open");
      if (panel.classList.contains("open")) {
        setTimeout(() => document.getElementById("aiInput").focus(), 100);
      }
    }

    function appendAiMsg(text, sender) {
      const box = document.getElementById("aiMessages");
      const msg = document.createElement("div");
      msg.className = `ai-msg ${sender}`;
      msg.innerHTML = text;
      box.appendChild(msg);
      box.scrollTop = box.scrollHeight;
    }

    function getAiReply(raw) {
      const q = raw.toLowerCase();
      if (q.includes("skill") || q.includes("stack") || q.includes("tech") || q.includes("python") || q.includes("react")) {
        return 'Sahal specializes in <strong>AI Agent Development</strong>, <strong>AI Automation</strong>, <strong>Full-Stack Development</strong> (HTML/CSS/JS, React, Node.js, Python), <strong>Logistics Dispatch</strong>, and <strong>Video Editing & Graphic Design</strong> (Premiere Pro, After Effects, Photoshop, Illustrator). <a href="#skills">View Skills →</a>';
      }
      if (q.includes("project") || q.includes("work") || q.includes("portfolio")) {
        return 'He has 6 featured solutions across AI Customer Agents, Social Media Automation, Technical & Virtual Assistance, Logistics Dispatch, Full-Stack Web Apps, and Video/Brand Design. <a href="#projects">Browse Projects →</a>';
      }
      if (q.includes("cert") || q.includes("hp") || q.includes("cisco") || q.includes("course")) {
        return 'Sahal holds two AI certificates: <strong>Strategic Planning in the AI Age</strong> (HP Foundation) and <strong>Introduction to Modern AI</strong> (Cisco Networking Academy). <a href="#certificates">View Certificates →</a>';
      }
      if (q.includes("contact") || q.includes("hire") || q.includes("email") || q.includes("whatsapp") || q.includes("reach")) {
        return 'You can reach Sahal via <a href="https://wa.me/252610404329" target="_blank" rel="noopener">WhatsApp</a>, <a href="mailto:sahalabshir25@gmail.com">sahalabshir25@gmail.com</a>, <a href="https://www.linkedin.com/in/sahal-abshir-a65b453b5" target="_blank" rel="noopener">LinkedIn</a>, or the form below. <a href="#contact">Go to Contact →</a>';
      }
      if (q.includes("where") || q.includes("location") || q.includes("somalia") || q.includes("language") || q.includes("speak") || q.includes("info")) {
        return 'Sahal Abshir is based in <strong>Mogadishu, Somalia</strong>, available for remote & freelance projects worldwide. He speaks <strong>Somali</strong> (Native/Fluent) and <strong>English</strong> (Professional/Intermediate).';
      }
      if (q.includes("experience") || q.includes("job") || q.includes("career") || q.includes("timeline")) {
        return 'Timeline: <strong>AI Automation Engineer</strong> (2024–Present), <strong>Creative Director & Editor</strong> (2022–2024), and <strong>Full-Stack Developer</strong> (2020–2022). <a href="#experience">See Timeline →</a>';
      }
      if (q.includes("hello") || q.includes("hi") || q.includes("hey") || q.includes("salam")) {
        return 'Hello! 👋 Ask me about Sahal\'s skills, projects, certificates, experience, languages, or contact details.';
      }
      return 'I can help you explore Sahal\'s portfolio! Try asking about <strong>skills</strong>, <strong>projects</strong>, <strong>certificates</strong>, <strong>experience</strong>, or how to <strong>contact</strong> him.';
    }

    function sendQuickPrompt(text) {
      appendAiMsg(text, "user");
      setTimeout(() => appendAiMsg(getAiReply(text), "bot"), 250);
    }

    document.getElementById("aiForm").addEventListener("submit", (e) => {
      e.preventDefault();
      const input = document.getElementById("aiInput");
      const val = input.value.trim();
      if (!val) return;
      appendAiMsg(val.replace(/</g, "&lt;").replace(/>/g, "&gt;"), "user");
      input.value = "";
      setTimeout(() => appendAiMsg(getAiReply(val), "bot"), 250);
    });

    // 13. COPY EMAIL + GMAIL COMPOSE + RESET
    function copyEmail() {
      const email = "sahalabshir25@gmail.com";
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(email).then(() => showToast("Email copied to clipboard!")).catch(() => fallbackCopy(email));
      } else {
        fallbackCopy(email);
      }
    }
    function fallbackCopy(text) {
      const ta = document.createElement("textarea");
      ta.value = text;
      document.body.appendChild(ta);
      ta.select();
      try {
        document.execCommand("copy");
        showToast("Email copied to clipboard!");
      } catch (_) {
        showToast("Email: " + text);
      }
      document.body.removeChild(ta);
    }

    const gmailForm = document.getElementById("gmailForm");
    const successMsg = document.getElementById("successMsg");

    gmailForm.addEventListener("submit", function (e) {
      e.preventDefault();
      const name = document.getElementById("senderName").value.trim();
      const email = document.getElementById("senderEmail").value.trim();
      const message = document.getElementById("senderMessage").value.trim();

      const subject = encodeURIComponent(`Portfolio Message from ${name}`);
      const body = encodeURIComponent(
        `Hi Sahal,\n\nMy name is ${name}.\n` +
        (email ? `My email is: ${email}\n\n` : `\n`) +
        `Message:\n${message}\n\nThank you!`
      );

      const gmailURL = `https://mail.google.com/mail/?view=cm&fs=1&to=sahalabshir25@gmail.com&su=${subject}&body=${body}`;
      window.open(gmailURL, "_blank", "noopener");

      gmailForm.style.display = "none";
      successMsg.classList.add("show");
      showToast("Opening Gmail compose window...");
    });

    function resetContactForm() {
      gmailForm.reset();
      successMsg.classList.remove("show");
      gmailForm.style.display = "block";
    }
  </script>
</body>
</html>
