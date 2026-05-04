# Pretty-Princess
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Pretty Princess – Kurti Collection</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,600&family=Nunito:wght@300;400;500;600&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }

    :root {
      --rose:     #e8b4b8;
      --rose-deep:#c97c82;
      --blush:    #fdf0f1;
      --cream:    #fef9f5;
      --mauve:    #8b4f55;
      --mauve-dk: #5c2f33;
      --gold:     #d4a853;
      --gold-lt:  #f0d49a;
      --text:     #3b2224;
      --muted:    #9e7a7d;
      --border:   rgba(200,140,145,0.22);
      --white:    #ffffff;
      --ff-head:  'Cormorant Garamond', Georgia, serif;
      --ff-body:  'Nunito', sans-serif;
      --ease:     cubic-bezier(0.22, 1, 0.36, 1);
    }

    html { scroll-behavior: smooth; }
    body {
      background: var(--cream);
      color: var(--text);
      font-family: var(--ff-body);
      font-weight: 400;
      overflow-x: hidden;
    }

    /* ── ANNOUNCEMENT BAR ── */
    .announce {
      background: var(--mauve);
      color: #fff;
      text-align: center;
      padding: 0.55rem 1rem;
      font-size: 0.75rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
    }
    .announce span { color: var(--gold-lt); font-weight: 600; }

    /* ── NAV ── */
    nav {
      position: sticky; top: 0; z-index: 200;
      background: rgba(253,240,241,0.92);
      backdrop-filter: blur(20px);
      border-bottom: 1px solid var(--border);
      padding: 0 4rem;
      display: flex; align-items: center; justify-content: space-between;
      height: 72px;
      animation: slideDown 0.8s var(--ease) both;
    }
    @keyframes slideDown { from{transform:translateY(-100%);opacity:0} to{transform:translateY(0);opacity:1} }

    .nav-logo {
      display: flex; flex-direction: column; line-height: 1;
      text-decoration: none;
    }
    .nav-logo-main {
      font-family: var(--ff-head);
      font-size: 1.7rem;
      font-weight: 700;
      color: var(--mauve-dk);
      letter-spacing: 0.03em;
    }
    .nav-logo-sub {
      font-size: 0.6rem;
      letter-spacing: 0.25em;
      text-transform: uppercase;
      color: var(--rose-deep);
      margin-top: 1px;
    }

    .nav-links { display:flex; gap:2rem; list-style:none; }
    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.78rem;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      font-weight: 600;
      position: relative;
      transition: color 0.2s;
    }
    .nav-links a::after {
      content:''; position:absolute; bottom:-3px; left:0;
      width:0; height:1.5px; background:var(--rose-deep);
      transition: width 0.3s var(--ease);
    }
    .nav-links a:hover { color: var(--mauve-dk); }
    .nav-links a:hover::after { width:100%; }

    .nav-actions { display:flex; align-items:center; gap:1rem; }
    .nav-icon-btn {
      background:none; border:none; cursor:pointer;
      color: var(--mauve); font-size:1.1rem; padding:0.4rem;
      position:relative; transition: color 0.2s;
    }
    .nav-icon-btn:hover { color: var(--mauve-dk); }
    .cart-count {
      position:absolute; top:-2px; right:-3px;
      width:16px; height:16px; background:var(--rose-deep);
      border-radius:50%; color:#fff;
      font-size:0.55rem; font-weight:700;
      display:flex; align-items:center; justify-content:center;
    }

    /* ── HERO ── */
    #home {
      min-height: 92vh;
      display: grid;
      grid-template-columns: 1fr 1fr;
      overflow: hidden;
    }

    .hero-left {
      background: linear-gradient(145deg, #fdf0f1 0%, #fae8ea 100%);
      display: flex; flex-direction: column; justify-content: center;
      padding: 6rem 4rem 6rem 5rem;
      position: relative;
      animation: heroLeft 1s var(--ease) 0.2s both;
    }
    @keyframes heroLeft { from{transform:translateX(-50px);opacity:0} to{transform:translateX(0);opacity:1} }

    .hero-left::before {
      content:'';
      position:absolute; top:0; right:0; bottom:0;
      width:60%;
      background: radial-gradient(ellipse at 80% 50%, rgba(232,180,184,0.35) 0%, transparent 70%);
      pointer-events:none;
    }

    /* Decorative petals */
    .petal {
      position:absolute;
      width:60px; height:60px;
      border-radius:50% 0 50% 0;
      background: rgba(201,124,130,0.1);
      transform: rotate(45deg);
    }
    .petal-1 { top:8%; left:5%; width:80px; height:80px; opacity:0.5; }
    .petal-2 { bottom:15%; right:8%; width:50px; height:50px; opacity:0.3; transform:rotate(-30deg); }
    .petal-3 { top:55%; left:2%; width:35px; height:35px; opacity:0.4; transform:rotate(70deg); }

    .hero-tag {
      display:inline-flex; align-items:center; gap:0.5rem;
      font-size:0.7rem; letter-spacing:0.2em; text-transform:uppercase;
      color: var(--rose-deep); font-weight:600; margin-bottom:1.5rem;
    }
    .hero-tag::before {
      content:'✿'; font-size:0.75rem;
    }

    .hero-left h1 {
      font-family: var(--ff-head);
      font-size: clamp(3rem, 5vw, 5.2rem);
      font-weight: 700;
      line-height: 1.06;
      color: var(--mauve-dk);
      margin-bottom: 1.6rem;
      letter-spacing: -0.01em;
    }
    .hero-left h1 em { font-style:italic; color:var(--rose-deep); }

    .hero-left p {
      color: var(--muted);
      font-size: 1rem;
      line-height: 1.8;
      max-width: 420px;
      margin-bottom: 2.5rem;
    }

    .hero-btns { display:flex; gap:1rem; flex-wrap:wrap; }

    .btn-pink {
      background: var(--mauve);
      color: #fff;
      border: none;
      padding: 0.9rem 2.2rem;
      font-family: var(--ff-body);
      font-size: 0.78rem; letter-spacing:0.12em; text-transform:uppercase; font-weight:600;
      border-radius:100px; cursor:pointer; text-decoration:none;
      transition: background 0.25s, transform 0.2s, box-shadow 0.25s;
      display:inline-block;
      box-shadow: 0 6px 20px rgba(139,79,85,0.3);
    }
    .btn-pink:hover { background:var(--mauve-dk); transform:translateY(-2px); box-shadow:0 10px 28px rgba(139,79,85,0.38); }

    .btn-ghost {
      background: transparent;
      color: var(--mauve);
      border: 1.5px solid var(--rose);
      padding: 0.9rem 2.2rem;
      font-family: var(--ff-body);
      font-size: 0.78rem; letter-spacing:0.12em; text-transform:uppercase; font-weight:600;
      border-radius:100px; cursor:pointer; text-decoration:none;
      transition: border-color 0.25s, color 0.25s, background 0.25s;
      display:inline-block;
    }
    .btn-ghost:hover { border-color:var(--mauve); background:var(--blush); }

    .hero-badges {
      display:flex; gap:2rem; margin-top:2.8rem;
    }
    .hero-badge {
      display:flex; flex-direction:column;
    }
    .hero-badge strong {
      font-family:var(--ff-head); font-size:1.6rem; font-weight:700; color:var(--mauve-dk); line-height:1;
    }
    .hero-badge span { font-size:0.68rem; letter-spacing:0.12em; text-transform:uppercase; color:var(--muted); margin-top:3px; }

    .hero-right {
      position:relative; overflow:hidden;
      animation: heroRight 1s var(--ease) 0.4s both;
    }
    @keyframes heroRight { from{transform:translateX(50px);opacity:0} to{transform:translateX(0);opacity:1} }

    .hero-right-bg {
      position:absolute; inset:0;
      background: linear-gradient(135deg, #f8d7da 0%, #f2c2c8 50%, #eaacb3 100%);
    }

    .hero-pattern {
      position:absolute; inset:0; opacity:0.06;
      background-image: repeating-linear-gradient(45deg, var(--mauve) 0, var(--mauve) 1px, transparent 0, transparent 50%);
      background-size: 20px 20px;
    }

    .hero-product-showcase {
      position:absolute; inset:0;
      display:flex; align-items:center; justify-content:center;
      gap:1.5rem;
    }

    .showcase-card {
      background: rgba(255,255,255,0.55);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255,255,255,0.7);
      border-radius:16px;
      padding: 1.2rem;
      width: 140px;
      text-align:center;
      box-shadow: 0 8px 32px rgba(92,47,51,0.12);
      transition: transform 0.3s var(--ease);
    }
    .showcase-card:hover { transform:translateY(-6px); }
    .showcase-card:nth-child(2) { margin-top:-40px; width:160px; }
    .showcase-card:nth-child(3) { margin-top:20px; }

    .showcase-kurti {
      width:100%; aspect-ratio:3/4;
      border-radius:10px;
      margin-bottom:0.7rem;
      display:flex; align-items:center; justify-content:center;
      font-size:3rem;
      position:relative; overflow:hidden;
    }

    .sc1 { background: linear-gradient(145deg,#fcd4d8,#f5a8ae); }
    .sc2 { background: linear-gradient(145deg,#d4c5f5,#bba3ec); }
    .sc3 { background: linear-gradient(145deg,#c5e8d4,#9dd4b8); }

    .showcase-name { font-size:0.72rem; font-weight:600; color:var(--mauve-dk); }
    .showcase-price { font-size:0.7rem; color:var(--rose-deep); font-weight:700; margin-top:2px; }

    .floating-badge {
      position:absolute; top:2rem; right:2rem;
      background:var(--gold);
      color:var(--mauve-dk);
      width:72px; height:72px; border-radius:50%;
      display:flex; flex-direction:column; align-items:center; justify-content:center;
      font-weight:700; box-shadow: 0 4px 16px rgba(212,168,83,0.4);
      animation: spin-slow 8s linear infinite;
    }
    @keyframes spin-slow { to { transform:rotate(360deg); } }
    .floating-badge span { font-size:0.58rem; letter-spacing:0.1em; text-transform:uppercase; }
    .floating-badge strong { font-size:1rem; line-height:1; }

    /* ── SECTION COMMONS ── */
    .section-head { text-align:center; margin-bottom:3.5rem; }
    .sec-tag {
      display:inline-flex; align-items:center; gap:0.5rem;
      font-size:0.7rem; letter-spacing:0.2em; text-transform:uppercase;
      color:var(--rose-deep); font-weight:600; margin-bottom:0.8rem;
    }
    .sec-tag::before, .sec-tag::after { content:'✦'; font-size:0.6rem; }
    h2.sec-title {
      font-family:var(--ff-head);
      font-size:clamp(2rem,4vw,3rem);
      font-weight:700;
      color:var(--mauve-dk);
      line-height:1.1;
      letter-spacing:-0.01em;
    }
    h2.sec-title em { font-style:italic; color:var(--rose-deep); }
    .sec-sub { color:var(--muted); font-size:0.92rem; max-width:500px; margin:0.8rem auto 0; line-height:1.75; }

    /* ── COLLECTIONS STRIP ── */
    #collections {
      padding: 5rem 4rem;
      background: var(--blush);
      border-top: 1px solid var(--border);
      border-bottom: 1px solid var(--border);
    }

    .collections-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 1.5rem;
      max-width: 1200px;
      margin: 0 auto;
    }

    .collection-tile {
      position: relative;
      border-radius: 16px;
      overflow: hidden;
      cursor: pointer;
      aspect-ratio: 3/4;
      transition: transform 0.35s var(--ease), box-shadow 0.35s;
    }
    .collection-tile:hover { transform: translateY(-6px); box-shadow: 0 20px 50px rgba(92,47,51,0.18); }

    .ct-bg {
      width:100%; height:100%;
      display:flex; align-items:center; justify-content:center;
      font-size:5rem;
      position:relative;
    }
    .ct-bg::after {
      content:''; position:absolute; inset:0;
      background: linear-gradient(to top, rgba(92,47,51,0.65) 0%, transparent 60%);
    }

    .ct1 { background:linear-gradient(145deg,#fadadd,#f5adb3); }
    .ct2 { background:linear-gradient(145deg,#fde8d0,#f9c89a); }
    .ct3 { background:linear-gradient(145deg,#d6e8ff,#a8caff); }
    .ct4 { background:linear-gradient(145deg,#e8d6ff,#c9a8ff); }

    .ct-info {
      position:absolute; bottom:0; left:0; right:0;
      padding:1.5rem 1.2rem;
      z-index:2;
    }
    .ct-info h3 {
      font-family:var(--ff-head);
      font-size:1.3rem; font-weight:700;
      color:#fff; margin-bottom:0.2rem;
    }
    .ct-info span { font-size:0.7rem; letter-spacing:0.12em; text-transform:uppercase; color:rgba(255,255,255,0.75); }

    .ct-tag {
      position:absolute; top:1rem; left:1rem; z-index:3;
      background:var(--gold); color:var(--mauve-dk);
      font-size:0.6rem; letter-spacing:0.12em; text-transform:uppercase; font-weight:700;
      padding:0.3rem 0.7rem; border-radius:100px;
    }

    /* ── PRODUCTS ── */
    #shop {
      padding: 5rem 4rem;
      background: var(--cream);
    }

    .filter-bar {
      display:flex; justify-content:center; gap:0.6rem; flex-wrap:wrap;
      margin-bottom:3rem;
    }
    .filter-btn {
      background:none; border:1.5px solid var(--border); border-radius:100px;
      padding:0.5rem 1.3rem; font-family:var(--ff-body);
      font-size:0.75rem; letter-spacing:0.1em; text-transform:uppercase; font-weight:600;
      color:var(--muted); cursor:pointer; transition:all 0.2s;
    }
    .filter-btn:hover, .filter-btn.active {
      background:var(--mauve); color:#fff; border-color:var(--mauve);
    }

    .products-grid {
      display:grid;
      grid-template-columns: repeat(4, 1fr);
      gap:1.8rem;
      max-width:1200px; margin:0 auto;
    }

    .product-card {
      background:#fff;
      border-radius:14px;
      overflow:hidden;
      border:1px solid var(--border);
      transition: transform 0.3s var(--ease), box-shadow 0.3s;
      position:relative;
    }
    .product-card:hover { transform:translateY(-5px); box-shadow:0 16px 40px rgba(92,47,51,0.12); }

    .product-img {
      aspect-ratio:3/4;
      position:relative; overflow:hidden;
      display:flex; align-items:center; justify-content:center;
      font-size:4rem;
    }
    .p-bg-1  { background:linear-gradient(145deg,#fce4e6,#f8c5c9); }
    .p-bg-2  { background:linear-gradient(145deg,#fde8d8,#f8c9a8); }
    .p-bg-3  { background:linear-gradient(145deg,#e8f4e8,#bde8c8); }
    .p-bg-4  { background:linear-gradient(145deg,#e8e4fd,#c9c2f5); }
    .p-bg-5  { background:linear-gradient(145deg,#fdf4d8,#f5e09a); }
    .p-bg-6  { background:linear-gradient(145deg,#fde4f4,#f0b8df); }
    .p-bg-7  { background:linear-gradient(145deg,#d8f0fd,#a8d8f5); }
    .p-bg-8  { background:linear-gradient(145deg,#fde8e8,#f5b8b8); }

    .product-actions {
      position:absolute; bottom:-50px; left:0; right:0;
      display:flex; gap:0.5rem; padding:0.8rem;
      transition: bottom 0.3s var(--ease);
    }
    .product-card:hover .product-actions { bottom:0; }

    .pa-cart {
      flex:1; background:var(--mauve); color:#fff;
      border:none; border-radius:8px; padding:0.6rem;
      font-family:var(--ff-body); font-size:0.72rem; font-weight:600; letter-spacing:0.08em;
      cursor:pointer; transition:background 0.2s;
    }
    .pa-cart:hover { background:var(--mauve-dk); }
    .pa-wish {
      width:36px; height:36px; background:#fff; border:1.5px solid var(--border);
      border-radius:8px; display:flex; align-items:center; justify-content:center;
      cursor:pointer; font-size:0.9rem; flex-shrink:0; transition:border-color 0.2s;
    }
    .pa-wish:hover { border-color:var(--rose-deep); }

    .product-badge {
      position:absolute; top:0.8rem; left:0.8rem; z-index:2;
      font-size:0.58rem; letter-spacing:0.12em; text-transform:uppercase; font-weight:700;
      padding:0.28rem 0.6rem; border-radius:100px;
    }
    .badge-new { background:#e8f5e9; color:#2e7d32; }
    .badge-sale { background:#fce4ec; color:#c2185b; }
    .badge-hot { background:#fff3e0; color:#e65100; }

    .product-body { padding:1.1rem; }
    .product-name { font-family:var(--ff-head); font-size:1rem; font-weight:600; color:var(--mauve-dk); margin-bottom:0.25rem; }
    .product-type { font-size:0.7rem; letter-spacing:0.1em; text-transform:uppercase; color:var(--muted); margin-bottom:0.6rem; }
    .product-footer { display:flex; align-items:center; justify-content:space-between; }
    .product-price { font-size:1rem; font-weight:700; color:var(--mauve); font-family:var(--ff-head); }
    .product-price-old { font-size:0.78rem; color:var(--muted); text-decoration:line-through; margin-left:0.4rem; }
    .product-stars { color:var(--gold); font-size:0.7rem; letter-spacing:1px; }

    /* ── WHY US ── */
    #features {
      padding:5rem 4rem;
      background: linear-gradient(135deg,#fdf0f1 0%,#fce8ea 100%);
      border-top:1px solid var(--border);
    }

    .features-grid {
      display:grid; grid-template-columns:repeat(4,1fr); gap:1.5rem;
      max-width:1100px; margin:0 auto;
    }

    .feature-card {
      background:#fff; border:1px solid var(--border); border-radius:16px;
      padding:2rem 1.5rem; text-align:center;
      transition: transform 0.3s var(--ease), box-shadow 0.3s;
    }
    .feature-card:hover { transform:translateY(-4px); box-shadow:0 12px 35px rgba(139,79,85,0.1); }

    .feat-icon {
      width:56px; height:56px; background:var(--blush); border-radius:50%;
      display:flex; align-items:center; justify-content:center;
      font-size:1.4rem; margin:0 auto 1.2rem;
    }
    .feature-card h3 { font-family:var(--ff-head); font-size:1.05rem; font-weight:700; color:var(--mauve-dk); margin-bottom:0.5rem; }
    .feature-card p { font-size:0.8rem; color:var(--muted); line-height:1.7; }

    /* ── TESTIMONIALS ── */
    #reviews {
      padding:5rem 4rem;
      background:var(--cream);
    }

    .reviews-grid {
      display:grid; grid-template-columns:repeat(3,1fr); gap:1.5rem;
      max-width:1100px; margin:0 auto;
    }

    .review-card {
      background:#fff; border:1px solid var(--border); border-radius:14px; padding:2rem;
      transition: transform 0.3s var(--ease);
    }
    .review-card:hover { transform:translateY(-3px); }

    .review-stars { color:var(--gold); letter-spacing:2px; font-size:0.85rem; margin-bottom:0.8rem; }
    .review-text { font-size:0.88rem; color:var(--muted); line-height:1.75; margin-bottom:1.2rem; font-style:italic; }
    .review-author { display:flex; align-items:center; gap:0.75rem; }
    .review-avatar {
      width:38px; height:38px; border-radius:50%;
      display:flex; align-items:center; justify-content:center;
      font-size:1rem; font-weight:700; color:#fff;
    }
    .av1 { background:var(--rose-deep); }
    .av2 { background:#9b7dd4; }
    .av3 { background:#5aa86e; }
    .review-author strong { font-size:0.82rem; color:var(--mauve-dk); font-weight:600; display:block; }
    .review-author span { font-size:0.7rem; color:var(--muted); }

    /* ── NEWSLETTER ── */
    #newsletter {
      padding:5rem 4rem;
      background: var(--mauve);
      text-align:center;
      position:relative; overflow:hidden;
    }
    #newsletter::before {
      content:'';
      position:absolute; inset:0;
      background: radial-gradient(ellipse at 30% 50%, rgba(255,255,255,0.06) 0%, transparent 60%),
                  radial-gradient(ellipse at 70% 50%, rgba(255,255,255,0.04) 0%, transparent 60%);
    }
    #newsletter h2 {
      font-family:var(--ff-head); font-size:clamp(1.8rem,3.5vw,2.8rem);
      font-weight:700; color:#fff; margin-bottom:0.8rem; position:relative;
    }
    #newsletter p { color:rgba(255,255,255,0.7); font-size:0.92rem; margin-bottom:2.2rem; position:relative; }

    .newsletter-form {
      display:flex; gap:0; max-width:480px; margin:0 auto; position:relative;
      border-radius:100px; overflow:hidden;
      box-shadow:0 8px 30px rgba(92,47,51,0.3);
    }
    .newsletter-form input {
      flex:1; padding:0.95rem 1.5rem;
      border:none; outline:none;
      font-family:var(--ff-body); font-size:0.88rem;
      background:#fff; color:var(--text);
    }
    .newsletter-form input::placeholder { color:var(--muted); }
    .newsletter-form button {
      background:var(--gold); color:var(--mauve-dk);
      border:none; padding:0.95rem 1.8rem;
      font-family:var(--ff-body); font-size:0.75rem; font-weight:700;
      letter-spacing:0.12em; text-transform:uppercase;
      cursor:pointer; transition:background 0.2s;
      white-space:nowrap;
    }
    .newsletter-form button:hover { background:var(--gold-lt); }

    /* ── FOOTER ── */
    footer {
      background:var(--mauve-dk);
      color:rgba(255,255,255,0.7);
      padding:4rem 4rem 2rem;
    }

    .footer-grid {
      display:grid; grid-template-columns:1.5fr 1fr 1fr 1fr; gap:3rem;
      margin-bottom:3rem;
    }

    .footer-brand .footer-logo-main {
      font-family:var(--ff-head); font-size:1.8rem; font-weight:700;
      color:#fff; letter-spacing:0.03em; display:block; margin-bottom:0.3rem;
    }
    .footer-brand .tagline { font-size:0.7rem; letter-spacing:0.15em; text-transform:uppercase; color:var(--rose); margin-bottom:1rem; display:block; }
    .footer-brand p { font-size:0.82rem; line-height:1.75; max-width:240px; }

    .footer-social { display:flex; gap:0.7rem; margin-top:1.5rem; }
    .social-btn {
      width:36px; height:36px; background:rgba(255,255,255,0.08); border-radius:50%;
      display:flex; align-items:center; justify-content:center; font-size:0.85rem;
      cursor:pointer; transition:background 0.2s; text-decoration:none; color:rgba(255,255,255,0.8);
    }
    .social-btn:hover { background:var(--rose-deep); }

    .footer-col h4 {
      font-family:var(--ff-head); font-size:1rem; font-weight:700;
      color:#fff; margin-bottom:1.2rem; letter-spacing:0.03em;
    }
    .footer-col ul { list-style:none; }
    .footer-col ul li { margin-bottom:0.6rem; }
    .footer-col ul li a {
      font-size:0.82rem; color:rgba(255,255,255,0.6);
      text-decoration:none; transition:color 0.2s;
    }
    .footer-col ul li a:hover { color:var(--rose); }

    .footer-bottom {
      border-top:1px solid rgba(255,255,255,0.1);
      padding-top:1.5rem;
      display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:0.8rem;
    }
    .footer-bottom p { font-size:0.75rem; }
    .footer-bottom .heart { color:var(--rose); }
    .payment-icons { display:flex; gap:0.5rem; }
    .pay-badge {
      background:rgba(255,255,255,0.1); border-radius:4px;
      padding:0.25rem 0.6rem; font-size:0.65rem; font-weight:700; color:rgba(255,255,255,0.7);
      letter-spacing:0.05em;
    }

    /* ── CART DRAWER ── */
    .cart-overlay {
      position:fixed; inset:0; background:rgba(0,0,0,0.4);
      z-index:500; opacity:0; pointer-events:none;
      transition:opacity 0.3s;
    }
    .cart-overlay.open { opacity:1; pointer-events:all; }

    .cart-drawer {
      position:fixed; top:0; right:-420px; bottom:0;
      width:380px; background:#fff;
      z-index:501; padding:2rem;
      transition:right 0.4s var(--ease);
      overflow-y:auto;
      box-shadow:-8px 0 40px rgba(0,0,0,0.12);
    }
    .cart-drawer.open { right:0; }

    .cart-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:1.5rem; }
    .cart-header h3 { font-family:var(--ff-head); font-size:1.4rem; color:var(--mauve-dk); }
    .cart-close { background:none; border:none; font-size:1.3rem; cursor:pointer; color:var(--muted); }
    .cart-empty { text-align:center; padding:3rem 0; color:var(--muted); }
    .cart-empty .ce-icon { font-size:3rem; margin-bottom:1rem; display:block; }
    .cart-empty p { font-size:0.88rem; }

    .cart-item {
      display:flex; gap:1rem; padding:1rem 0; border-bottom:1px solid var(--border);
    }
    .ci-img {
      width:70px; height:90px; border-radius:8px;
      display:flex; align-items:center; justify-content:center; font-size:2rem; flex-shrink:0;
    }
    .ci-info { flex:1; }
    .ci-name { font-size:0.88rem; font-weight:600; color:var(--mauve-dk); margin-bottom:0.3rem; }
    .ci-price { font-size:0.85rem; color:var(--rose-deep); font-weight:700; }
    .ci-remove { background:none; border:none; color:var(--muted); cursor:pointer; font-size:1rem; }

    .cart-total { padding:1.5rem 0; border-top:2px solid var(--border); margin-top:1rem; }
    .cart-total-row { display:flex; justify-content:space-between; margin-bottom:0.5rem; font-size:0.88rem; color:var(--muted); }
    .cart-total-row.grand { font-weight:700; color:var(--mauve-dk); font-size:1rem; }
    .btn-checkout {
      width:100%; background:var(--mauve); color:#fff; border:none;
      padding:1rem; border-radius:100px;
      font-family:var(--ff-body); font-size:0.82rem; font-weight:700; letter-spacing:0.1em; text-transform:uppercase;
      cursor:pointer; margin-top:1rem; transition:background 0.2s;
    }
    .btn-checkout:hover { background:var(--mauve-dk); }

    /* ── SCROLL REVEAL ── */
    .reveal { opacity:0; transform:translateY(28px); transition:opacity 0.75s var(--ease), transform 0.75s var(--ease); }
    .reveal.visible { opacity:1; transform:none; }

    /* ── RESPONSIVE ── */
    @media(max-width:1024px) {
      .products-grid, .collections-grid { grid-template-columns:repeat(2,1fr); }
      .features-grid { grid-template-columns:repeat(2,1fr); }
      .footer-grid { grid-template-columns:1fr 1fr; }
    }
    @media(max-width:768px) {
      nav { padding:0 1.5rem; }
      .nav-links { display:none; }
      #home { grid-template-columns:1fr; min-height:auto; }
      .hero-left { padding:5rem 1.5rem 3rem; }
      .hero-right { height:50vh; }
      section, #shop, #collections, #features, #reviews, #newsletter { padding:4rem 1.5rem; }
      .products-grid { grid-template-columns:repeat(2,1fr); gap:1rem; }
      .reviews-grid { grid-template-columns:1fr; }
      .footer-grid { grid-template-columns:1fr; gap:2rem; }
      footer { padding:3rem 1.5rem 1.5rem; }
      .hero-badges { gap:1.5rem; }
    }
  </style>
</head>
<body>

<!-- ── ANNOUNCEMENT ── -->
<div class="announce">
  🎀 Grand Sale On Now! Up to <span>50% OFF</span> on All Premium Kurtis — Free Shipping Above ₹999
</div>

<!-- ── NAV ── -->
<nav>
  <a href="#home" class="nav-logo">
    <span class="nav-logo-main">Pretty Princess</span>
    <span class="nav-logo-sub">✦ Kurti Collection ✦</span>
  </a>
  <ul class="nav-links">
    <li><a href="#home">Home</a></li>
    <li><a href="#collections">Collections</a></li>
    <li><a href="#shop">Shop</a></li>
    <li><a href="#reviews">Reviews</a></li>
    <li><a href="#newsletter">Contact</a></li>
  </ul>
  <div class="nav-actions">
    <button class="nav-icon-btn" title="Search">🔍</button>
    <button class="nav-icon-btn" title="Wishlist">🤍</button>
    <button class="nav-icon-btn" title="Cart" onclick="toggleCart()">
      🛍️
      <span class="cart-count" id="cartCount">0</span>
    </button>
  </div>
</nav>

<!-- ── HERO ── -->
<section id="home">
  <div class="hero-left">
    <div class="petal petal-1"></div>
    <div class="petal petal-2"></div>
    <div class="petal petal-3"></div>
    <div class="hero-tag">New Arrivals 2025</div>
    <h1>Wear the<br/><em>Grace</em> of a<br/>Princess.</h1>
    <p>Discover handcrafted kurtis that blend traditional elegance with modern flair. Every piece tells a story of artistry and love.</p>
    <div class="hero-btns">
      <a href="#shop" class="btn-pink">Shop Collection</a>
      <a href="#collections" class="btn-ghost">View Lookbook</a>
    </div>
    <div class="hero-badges">
      <div class="hero-badge">
        <strong>500+</strong>
        <span>Designs</span>
      </div>
      <div class="hero-badge">
        <strong>12K+</strong>
        <span>Happy Queens</span>
      </div>
      <div class="hero-badge">
        <strong>4.9★</strong>
        <span>Rating</span>
      </div>
    </div>
  </div>
  <div class="hero-right">
    <div class="hero-right-bg"></div>
    <div class="hero-pattern"></div>
    <div class="floating-badge">
      <strong>NEW</strong>
      <span>Season</span>
    </div>
    <div class="hero-product-showcase">
      <div class="showcase-card">
        <div class="showcase-kurti sc1" ></div>
        <div><img src="https://encrypted-tbn2.gstatic.com/shopping?q=tbn:ANd9GcQ2LiXhAdX_xq_zXeK3ujNqeu2ggeHSIxHGEUo98eTGlEcyjHlhFrLp_SjQBT5mEMpwddqXwc2aG2ZzB5KpSoAxpzehyCtnam1Sue6jwn9qOvI1DYB9j7a4D6zjH2iuqNC0hak2_A&usqp=CAc"></div>
        <div class="showcase-name">Floral Anarkali</div>
        <div class="showcase-price">₹ 1,299</div>
      </div>
      <div class="showcase-card">
        <div class="showcase-kurti sc2"></div>
        <img src="https://encrypted-tbn3.gstatic.com/shopping?q=tbn:ANd9GcT_kH2q_prln0-uc58FE4Q8zozNWV4dtDZ82SmBtnQC66g3DUk5wcsdpzC8iYR2Kcl_JEaZh0RYF63hVlDtcvIKHSs_5Ad9JJwsSCT4DE8R99ExApkKgCGe&usqp=CAc">
        <div class="showcase-name">Silk Straight Cut</div>
        <div class="showcase-price">₹ 1,899</div>
      </div>
      <div class="showcase-card">
        <div class="showcase-kurti sc3"></div>
        <img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS9Hw7nc-V-EgaQcfKEHR9lf_t3xqw6LZDd_Q&s">
        <div class="showcase-name">Cotton A-Line</div>
        <div class="showcase-price">₹ 999</div>
      </div>
    </div>
  </div>
</section>

<!-- ── COLLECTIONS ── -->
<section id="collections">
  <div class="section-head reveal">
    <div class="sec-tag">Shop by Category</div>
    <h2 class="sec-title">Our Signature <em>Collections</em></h2>
    <p class="sec-sub">From festive celebrations to casual days — we have the perfect kurti for every occasion.</p>
  </div>
  <div class="collections-grid">
    <div class="collection-tile reveal">
      <div class="ct-tag">Bestseller</div>
      <div class="ct-bg ct1">🌸</div>
      <div class="ct-info">
        <h3>Anarkali</h3>
        <span>48 styles available</span>
      </div>
    </div>
    <div class="collection-tile reveal" style="transition-delay:.08s">
      <div class="ct-tag">New In</div>
      <div class="ct-bg ct2">✨</div>
      <div class="ct-info">
        <h3>Straight Cut</h3>
        <span>62 styles available</span>
      </div>
    </div>
    <div class="collection-tile reveal" style="transition-delay:.16s">
      <div class="ct-bg ct3">🌀</div>
      <div class="ct-info">
        <h3>A-Line</h3>
        <span>35 styles available</span>
      </div>
    </div>
    <div class="collection-tile reveal" style="transition-delay:.24s">
      <div class="ct-tag">Trending</div>
      <div class="ct-bg ct4">💜</div>
      <div class="ct-info">
        <h3>Festive Special</h3>
        <span>28 styles available</span>
      </div>
    </div>
  </div>
</section>

<!-- ── SHOP ── -->
<section id="shop">
  <div class="section-head reveal">
    <div class="sec-tag">Our Products</div>
    <h2 class="sec-title">Shop <em>Pretty Kurtis</em></h2>
    <p class="sec-sub">Carefully curated designs in the finest fabrics — crafted just for you.</p>
  </div>

  <div class="filter-bar">
    <button class="filter-btn active" onclick="filterProducts(this,'all')">All</button>
    <button class="filter-btn" onclick="filterProducts(this,'cotton')">Cotton</button>
    <button class="filter-btn" onclick="filterProducts(this,'silk')">Silk</button>
    <button class="filter-btn" onclick="filterProducts(this,'georgette')">Georgette</button>
    <button class="filter-btn" onclick="filterProducts(this,'festive')">Festive</button>
  </div>

  <div class="products-grid" id="productsGrid">

    <div class="product-card reveal" data-cat="cotton">
      <div class="product-img p-bg-1">
        <span class="product-badge badge-new">New</span>
        🌸
        <div class="product-actions">
          <button class="pa-cart" onclick="addToCart('Rose Garden Kurti','₹ 1,099','p-bg-1')">Add to Cart</button>
          <div class="pa-wish">🤍</div>
        </div>
      </div>
      <div class="product-body">
        <div class="product-type">Cotton · Straight Cut</div>
        <div class="product-name">Rose Garden Kurti</div>
        <div class="product-footer">
          <div><span class="product-price">₹ 1,099</span><span class="product-price-old">₹ 1,599</span></div>
          <div class="product-stars">★★★★★</div>
        </div>
      </div>
    </div>

    <div class="product-card reveal" data-cat="silk" style="transition-delay:.06s">
      <div class="product-img p-bg-2">
        <span class="product-badge badge-hot">Hot</span>
        🌼
        <div class="product-actions">
          <button class="pa-cart" onclick="addToCart('Golden Sunrise Silk','₹ 1,799','p-bg-2')">Add to Cart</button>
          <div class="pa-wish">🤍</div>
        </div>
      </div>
      <div class="product-body">
        <div class="product-type">Silk · Anarkali</div>
        <div class="product-name">Golden Sunrise Silk</div>
        <div class="product-footer">
          <div><span class="product-price">₹ 1,799</span><span class="product-price-old">₹ 2,499</span></div>
          <div class="product-stars">★★★★★</div>
        </div>
      </div>
    </div>

    <div class="product-card reveal" data-cat="cotton" style="transition-delay:.12s">
      <div class="product-img p-bg-3">
        <span class="product-badge badge-sale">30% Off</span>
        🍃
        <div class="product-actions">
          <button class="pa-cart" onclick="addToCart('Mint Breeze Cotton','₹ 899','p-bg-3')">Add to Cart</button>
          <div class="pa-wish">🤍</div>
        </div>
      </div>
      <div class="product-body">
        <div class="product-type">Cotton · A-Line</div>
        <div class="product-name">Mint Breeze Cotton</div>
        <div class="product-footer">
          <div><span class="product-price">₹ 899</span><span class="product-price-old">₹ 1,299</span></div>
          <div class="product-stars">★★★★☆</div>
        </div>
      </div>
    </div>

    <div class="product-card reveal" data-cat="georgette" style="transition-delay:.18s">
      <div class="product-img p-bg-4">
        <span class="product-badge badge-new">New</span>
        💜
        <div class="product-actions">
          <button class="pa-cart" onclick="addToCart('Lavender Dreams','₹ 1,499','p-bg-4')">Add to Cart</button>
          <div class="pa-wish">🤍</div>
        </div>
      </div>
      <div class="product-body">
        <div class="product-type">Georgette · Straight Cut</div>
        <div class="product-name">Lavender Dreams</div>
        <div class="product-footer">
          <div><span class="product-price">₹ 1,499</span><span class="product-price-old">₹ 1,999</span></div>
          <div class="product-stars">★★★★★</div>
        </div>
      </div>
    </div>

    <div class="product-card reveal" data-cat="festive" style="transition-delay:.06s">
      <div class="product-img p-bg-5">
        <span class="product-badge badge-hot">Festive</span>
        ✨
        <div class="product-actions">
          <button class="pa-cart" onclick="addToCart('Diwali Gold Kurti','₹ 2,199','p-bg-5')">Add to Cart</button>
          <div class="pa-wish">🤍</div>
        </div>
      </div>
      <div class="product-body">
        <div class="product-type">Silk · Festive Anarkali</div>
        <div class="product-name">Diwali Gold Kurti</div>
        <div class="product-footer">
          <div><span class="product-price">₹ 2,199</span><span class="product-price-old">₹ 3,499</span></div>
          <div class="product-stars">★★★★★</div>
        </div>
      </div>
    </div>

    <div class="product-card reveal" data-cat="georgette" style="transition-delay:.12s">
      <div class="product-img p-bg-6">
        <span class="product-badge badge-sale">40% Off</span>
        🌺
        <div class="product-actions">
          <button class="pa-cart" onclick="addToCart('Pink Blossom Georgette','₹ 1,199','p-bg-6')">Add to Cart</button>
          <div class="pa-wish">🤍</div>
        </div>
      </div>
      <div class="product-body">
        <div class="product-type">Georgette · A-Line</div>
        <div class="product-name">Pink Blossom Georgette</div>
        <div class="product-footer">
          <div><span class="product-price">₹ 1,199</span><span class="product-price-old">₹ 1,999</span></div>
          <div class="product-stars">★★★★☆</div>
        </div>
      </div>
    </div>

    <div class="product-card reveal" data-cat="cotton" style="transition-delay:.18s">
      <div class="product-img p-bg-7">
        <span class="product-badge badge-new">New</span>
        💙
        <div class="product-actions">
          <button class="pa-cart" onclick="addToCart('Sky Blue Casual','₹ 799','p-bg-7')">Add to Cart</button>
          <div class="pa-wish">🤍</div>
        </div>
      </div>
      <div class="product-body">
        <div class="product-type">Cotton · Casual</div>
        <div class="product-name">Sky Blue Casual</div>
        <div class="product-footer">
          <div><span class="product-price">₹ 799</span><span class="product-price-old">₹ 1,099</span></div>
          <div class="product-stars">★★★★★</div>
        </div>
      </div>
    </div>

    <div class="product-card reveal" data-cat="festive" style="transition-delay:.24s">
      <div class="product-img p-bg-8">
        <span class="product-badge badge-hot">Trending</span>
        ❤️
        <div class="product-actions">
          <button class="pa-cart" onclick="addToCart('Bridal Red Silk','₹ 2,799','p-bg-8')">Add to Cart</button>
          <div class="pa-wish">🤍</div>
        </div>
      </div>
      <div class="product-body">
        <div class="product-type">Silk · Bridal</div>
        <div class="product-name">Bridal Red Silk</div>
        <div class="product-footer">
          <div><span class="product-price">₹ 2,799</span><span class="product-price-old">₹ 4,499</span></div>
          <div class="product-stars">★★★★★</div>
        </div>
      </div>
    </div>

  </div>
</section>

<!-- ── FEATURES ── -->
<section id="features">
  <div class="section-head reveal">
    <div class="sec-tag">Why Choose Us</div>
    <h2 class="sec-title">The Pretty Princess <em>Promise</em></h2>
  </div>
  <div class="features-grid">
    <div class="feature-card reveal">
      <div class="feat-icon">🚚</div>
      <h3>Free Shipping</h3>
      <p>Free delivery on orders above ₹999. Pan India delivery within 3–5 working days.</p>
    </div>
    <div class="feature-card reveal" style="transition-delay:.08s">
      <div class="feat-icon">♻️</div>
      <h3>Easy Returns</h3>
      <p>Hassle-free 7-day returns & exchanges. Your satisfaction is our priority.</p>
    </div>
    <div class="feature-card reveal" style="transition-delay:.16s">
      <div class="feat-icon">🧵</div>
      <h3>Premium Quality</h3>
      <p>Handpicked fabrics, expert stitching — every kurti passes strict quality checks.</p>
    </div>
    <div class="feature-card reveal" style="transition-delay:.24s">
      <div class="feat-icon">🔒</div>
      <h3>Secure Payments</h3>
      <p>100% secure checkout. UPI, Cards, Net Banking & Cash on Delivery accepted.</p>
    </div>
  </div>
</section>

<!-- ── REVIEWS ── -->
<section id="reviews">
  <div class="section-head reveal">
    <div class="sec-tag">Customer Love</div>
    <h2 class="sec-title">What Our <em>Queens</em> Say</h2>
  </div>
  <div class="reviews-grid">
    <div class="review-card reveal">
      <div class="review-stars">★★★★★</div>
      <p class="review-text">"Absolutely in love with my Rose Garden Kurti! The fabric is so soft and the print is just stunning. Got so many compliments at the family function. Will definitely order more!"</p>
      <div class="review-author">
        <div class="review-avatar av1">P</div>
        <div>
          <strong>Priya Sharma</strong>
          <span>Chennai, Tamil Nadu</span>
        </div>
      </div>
    </div>
    <div class="review-card reveal" style="transition-delay:.08s">
      <div class="review-stars">★★★★★</div>
      <p class="review-text">"The Diwali Gold Kurti was absolutely perfect for the festive season! Quality is top-notch and delivery was super fast. Pretty Princess is now my go-to for all celebrations."</p>
      <div class="review-author">
        <div class="review-avatar av2">A</div>
        <div>
          <strong>Ananya Verma</strong>
          <span>Mumbai, Maharashtra</span>
        </div>
      </div>
    </div>
    <div class="review-card reveal" style="transition-delay:.16s">
      <div class="review-stars">★★★★★</div>
      <p class="review-text">"Ordered three kurtis and each one is better than the last. The packaging is beautiful — feels like a real gift. Customer service was so helpful when I needed to exchange a size!"</p>
      <div class="review-author">
        <div class="review-avatar av3">S</div>
        <div>
          <strong>Sneha Reddy</strong>
          <span>Hyderabad, Telangana</span>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ── NEWSLETTER ── -->
<section id="newsletter">
  <h2>Get 10% Off Your First Order 🎀</h2>
  <p>Subscribe for exclusive deals, new arrivals & styling tips delivered to your inbox.</p>
  <div class="newsletter-form">
    <input type="email" placeholder="Enter your email address…" id="nlEmail"/>
    <button onclick="subscribeNL()">Subscribe</button>
  </div>
</section>

<!-- ── FOOTER ── -->
<footer>
  <div class="footer-grid">
    <div class="footer-brand">
      <span class="footer-logo-main">Pretty Princess</span>
      <span class="tagline">✦ Kurti Collection ✦</span>
      <p>Where every woman finds her regal style. Crafted with love, delivered with care — because you deserve to feel like royalty every day.</p>
      <div class="footer-social">
        <a class="social-btn" href="#" title="Instagram">📷</a>
        <a class="social-btn" href="#" title="Facebook">📘</a>
        <a class="social-btn" href="#" title="WhatsApp">💬</a>
        <a class="social-btn" href="#" title="YouTube">▶️</a>
      </div>
    </div>
    <div class="footer-col">
      <h4>Shop</h4>
      <ul>
        <li><a href="#">New Arrivals</a></li>
        <li><a href="#">Anarkali Kurtis</a></li>
        <li><a href="#">Straight Cut</a></li>
        <li><a href="#">A-Line Kurtis</a></li>
        <li><a href="#">Festive Collection</a></li>
        <li><a href="#">Sale</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Help</h4>
      <ul>
        <li><a href="#">Size Guide</a></li>
        <li><a href="#">Shipping Policy</a></li>
        <li><a href="#">Returns & Exchange</a></li>
        <li><a href="#">Track My Order</a></li>
        <li><a href="#">FAQs</a></li>
        <li><a href="#">Contact Us</a></li>
      </ul>
    </div>
    <div class="footer-col">
      <h4>Contact</h4>
      <ul>
        <li><a href="#">📍 Salem, Tamil Nadu</a></li>
        <li><a href="#">📞 +91 98765 43210</a></li>
        <li><a href="#">✉️ hello@prettyprincess.in</a></li>
        <li><a href="#" style="margin-top:0.5rem;display:block;">⏰ Mon–Sat: 9am – 7pm</a></li>
      </ul>
    </div>
  </div>
  <div class="footer-bottom">
    <p>© 2025 Pretty Princess. Made with <span class="heart">♥</span> for every Queen.</p>
    <div class="payment-icons">
      <span class="pay-badge">UPI</span>
      <span class="pay-badge">VISA</span>
      <span class="pay-badge">MC</span>
      <span class="pay-badge">COD</span>
      <span class="pay-badge">EMI</span>
    </div>
  </div>
</footer>

<!-- ── CART DRAWER ── -->
<div class="cart-overlay" id="cartOverlay" onclick="toggleCart()"></div>
<div class="cart-drawer" id="cartDrawer">
  <div class="cart-header">
    <h3>Your Bag 🛍️</h3>
    <button class="cart-close" onclick="toggleCart()">✕</button>
  </div>
  <div id="cartItems">
    <div class="cart-empty">
      <span class="ce-icon">🛍️</span>
      <p>Your bag is empty.<br/>Add some pretty kurtis!</p>
    </div>
  </div>
  <div class="cart-total" id="cartTotal" style="display:none">
    <div class="cart-total-row"><span>Subtotal</span><span id="subtotal">₹ 0</span></div>
    <div class="cart-total-row"><span>Shipping</span><span>FREE</span></div>
    <div class="cart-total-row grand"><span>Total</span><span id="grandTotal">₹ 0</span></div>
    <button class="btn-checkout">Proceed to Checkout →</button>
  </div>
</div>

<script>
  // Cart
  let cart = [];

  function toggleCart() {
    document.getElementById('cartDrawer').classList.toggle('open');
    document.getElementById('cartOverlay').classList.toggle('open');
  }

  function addToCart(name, price, bg) {
    cart.push({ name, price, bg });
    document.getElementById('cartCount').textContent = cart.length;
    renderCart();
    toggleCart();
  }

  function removeFromCart(i) {
    cart.splice(i, 1);
    document.getElementById('cartCount').textContent = cart.length;
    renderCart();
  }

  function renderCart() {
    const el = document.getElementById('cartItems');
    const tot = document.getElementById('cartTotal');
    if (!cart.length) {
      el.innerHTML = '<div class="cart-empty"><span class="ce-icon">🛍️</span><p>Your bag is empty.<br/>Add some pretty kurtis!</p></div>';
      tot.style.display = 'none';
      return;
    }
    let total = 0;
    el.innerHTML = cart.map((item, i) => {
      const num = parseInt(item.price.replace(/[^0-9]/g,''));
      total += num;
      return `
        <div class="cart-item">
          <div class="ci-img ${item.bg}">👘</div>
          <div class="ci-info">
            <div class="ci-name">${item.name}</div>
            <div class="ci-price">${item.price}</div>
          </div>
          <button class="ci-remove" onclick="removeFromCart(${i})">🗑</button>
        </div>`;
    }).join('');
    document.getElementById('subtotal').textContent = '₹ ' + total.toLocaleString('en-IN');
    document.getElementById('grandTotal').textContent = '₹ ' + total.toLocaleString('en-IN');
    tot.style.display = 'block';
  }

  // Filter
  function filterProducts(btn, cat) {
    document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
    btn.classList.add('active');
    document.querySelectorAll('.product-card').forEach(card => {
      card.style.display = (cat === 'all' || card.dataset.cat === cat) ? '' : 'none';
    });
  }

  // Newsletter
  function subscribeNL() {
    const email = document.getElementById('nlEmail').value.trim();
    if (!email || !email.includes('@')) { alert('Please enter a valid email!'); return; }
    document.querySelector('.newsletter-form').innerHTML = '<div style="color:#fff;font-family:var(--ff-head);font-size:1.2rem;padding:1rem">🎀 You\'re in! Check your inbox for your 10% off code.</div>';
  }

  // Scroll reveal
  const observer = new IntersectionObserver(entries => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); observer.unobserve(e.target); } });
  }, { threshold: 0.1 });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
</script>
</body>
</html>
