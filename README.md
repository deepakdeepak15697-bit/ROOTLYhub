<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=yes">
  <title>ROOTLY HUB – Rural Potential to Global Opportunities</title>
  <meta name="description" content="Demand-driven rural agricultural trade and export-import. Connecting rural farmers with global markets.">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=Playfair+Display:wght@400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/gsap.min.js"></script>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/3.12.5/ScrollTrigger.min.js"></script>
  <style>
    *,*::before,*::after{margin:0;padding:0;box-sizing:border-box}
    :root{
      --forest:#123D2A;--natural:#38764B;--earth:#6B4F3A;--cream:#FDFBF7;
      --gold:#C6A15B;--dark-bg:#0A1A12;--text-light:#F5F2EB;--text-muted:#B8C4B9;
      --font-sans:'Inter',sans-serif;--font-serif:'Playfair Display',serif;
    }
    html{scroll-behavior:smooth;overflow-x:hidden}
    body{font-family:var(--font-sans);background:var(--dark-bg);color:var(--text-light);line-height:1.6;overflow-x:hidden}
    ::-webkit-scrollbar{width:8px}
    ::-webkit-scrollbar-track{background:var(--forest)}
    ::-webkit-scrollbar-thumb{background:var(--gold);border-radius:4px}
    #three-canvas{position:fixed;top:0;left:0;width:100vw;height:100vh;z-index:0;pointer-events:none}
    #main-content{position:relative;z-index:10}
    /* INTRO */
    #intro-overlay{position:fixed;inset:0;z-index:9999;display:flex;flex-direction:column;align-items:center;justify-content:center;background:transparent;pointer-events:none}
    .logo-intro{text-align:center;opacity:0;transform:scale(.9);pointer-events:auto}
    .logo-intro h1{font-family:var(--font-serif);font-size:clamp(2.5rem,8vw,5rem);font-weight:700;letter-spacing:.08em;color:var(--gold);text-shadow:0 0 40px rgba(198,161,91,.4)}
    .logo-intro p{font-size:clamp(.8rem,2vw,1.1rem);letter-spacing:.3em;text-transform:uppercase;color:var(--text-light);margin-top:.5rem;opacity:.8}
    #enter-btn{margin-top:2.5rem;padding:1rem 3rem;background:transparent;border:2px solid var(--gold);color:var(--gold);font-family:var(--font-sans);font-size:1rem;font-weight:600;letter-spacing:.2em;text-transform:uppercase;cursor:pointer;transition:all .4s ease;position:relative;overflow:hidden;pointer-events:auto}
    #enter-btn::before{content:'';position:absolute;inset:0;background:var(--gold);transform:scaleX(0);transform-origin:left;transition:transform .4s ease;z-index:-1}
    #enter-btn:hover::before{transform:scaleX(1)}
    #enter-btn:hover{color:var(--forest)}
    .intro-controls{position:fixed;bottom:2rem;display:flex;gap:1.5rem;z-index:10000;pointer-events:auto;opacity:0;transition:opacity .6s ease}
    .intro-controls button{background:rgba(18,61,42,.7);backdrop-filter:blur(10px);border:1px solid rgba(198,161,91,.3);color:var(--text-light);padding:.7rem 1.5rem;border-radius:40px;font-family:var(--font-sans);font-size:.8rem;letter-spacing:.1em;cursor:pointer;transition:all .3s ease;display:flex;align-items:center;gap:.5rem}
    .intro-controls button:hover{border-color:var(--gold);background:rgba(18,61,42,.9)}
    .intro-controls button svg{width:16px;height:16px;fill:currentColor}
    /* HERO */
    #hero{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;text-align:center;padding:2rem;position:relative}
    .hero-tagline{font-family:var(--font-serif);font-size:clamp(2rem,6vw,4.5rem);font-weight:600;line-height:1.2;max-width:900px;color:var(--text-light);margin-bottom:1.5rem}
    .hero-tagline .highlight{color:var(--gold);display:block}
    .hero-sub{font-size:clamp(.9rem,2vw,1.2rem);color:var(--text-muted);max-width:600px;margin-bottom:2.5rem}
    .hero-cta{display:flex;gap:1rem;flex-wrap:wrap;justify-content:center}
    .btn-primary{display:inline-flex;align-items:center;gap:.5rem;padding:1rem 2.2rem;background:var(--gold);color:var(--forest);font-weight:600;font-size:.9rem;letter-spacing:.1em;text-transform:uppercase;text-decoration:none;border-radius:4px;transition:all .3s ease;border:none;cursor:pointer}
    .btn-primary:hover{background:#d4b06e;transform:translateY(-2px);box-shadow:0 10px 30px rgba(198,161,91,.3)}
    .btn-outline{display:inline-flex;align-items:center;gap:.5rem;padding:1rem 2.2rem;background:transparent;color:var(--text-light);font-weight:600;font-size:.9rem;letter-spacing:.1em;text-transform:uppercase;text-decoration:none;border:1.5px solid rgba(198,161,91,.5);border-radius:4px;transition:all .3s ease;cursor:pointer}
    .btn-outline:hover{border-color:var(--gold);background:rgba(198,161,91,.1)}
    /* SECTIONS */
    .section{padding:6rem 2rem;max-width:1200px;margin:0 auto;position:relative}
    .section-label{font-size:.75rem;letter-spacing:.3em;text-transform:uppercase;color:var(--gold);margin-bottom:1rem;font-weight:600}
    .section-title{font-family:var(--font-serif);font-size:clamp(1.8rem,4vw,3rem);font-weight:600;color:var(--text-light);margin-bottom:1.5rem;line-height:1.2}
    .section-desc{font-size:1.05rem;color:var(--text-muted);max-width:700px;line-height:1.8}
    /* ABOUT */
    .about-grid{display:grid;grid-template-columns:1fr 1fr;gap:4rem;align-items:center}
    .about-card{background:rgba(18,61,42,.4);backdrop-filter:blur(20px);border:1px solid rgba(198,161,91,.2);border-radius:12px;padding:2.5rem}
    .about-card h3{font-family:var(--font-serif);font-size:1.5rem;color:var(--gold);margin-bottom:1rem}
    .about-card p{color:var(--text-muted);margin-bottom:1rem;font-size:.95rem}
    .approach-badge{display:inline-block;background:linear-gradient(135deg,var(--forest),var(--natural));border:1px solid var(--gold);color:var(--gold);padding:.6rem 1.5rem;border-radius:40px;font-weight:700;font-size:.85rem;letter-spacing:.15em;text-transform:uppercase;margin-top:1rem}
    /* PROBLEM */
    .problem-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:1.5rem;margin-top:3rem}
    .problem-item{background:rgba(107,79,58,.15);border:1px solid rgba(198,161,91,.15);border-radius:10px;padding:2rem;transition:all .3s ease}
    .problem-item:hover{border-color:var(--gold);background:rgba(107,79,58,.25);transform:translateY(-4px)}
    .problem-item .icon{font-size:2rem;margin-bottom:1rem}
    .problem-item h4{font-size:1rem;color:var(--text-light);margin-bottom:.5rem;font-weight:600}
    .problem-item p{font-size:.85rem;color:var(--text-muted);line-height:1.6}
    /* SOLUTION */
    .solution-steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:1.5rem;margin-top:3rem}
    .step-card{background:rgba(18,61,42,.3);backdrop-filter:blur(10px);border:1px solid rgba(198,161,91,.15);border-radius:10px;padding:2rem;position:relative;transition:all .3s ease}
    .step-card:hover{border-color:var(--gold);transform:translateY(-4px)}
    .step-number{display:inline-flex;align-items:center;justify-content:center;width:40px;height:40px;border-radius:50%;background:var(--gold);color:var(--forest);font-weight:700;font-size:.9rem;margin-bottom:1rem}
    .step-card h4{font-size:1rem;color:var(--text-light);margin-bottom:.5rem;font-weight:600}
    .step-card p{font-size:.85rem;color:var(--text-muted)}
    /* PRODUCTS */
    .products-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:1.8rem;margin-top:3rem}
    .product-card{background:rgba(18,61,42,.5);backdrop-filter:blur(15px);border:1px solid rgba(198,161,91,.15);border-radius:12px;overflow:hidden;transition:all .4s ease;cursor:pointer;position:relative}
    .product-card:hover{border-color:var(--gold);transform:translateY(-6px);box-shadow:0 20px 50px rgba(0,0,0,.5)}
    .product-img{height:200px;position:relative;overflow:hidden;display:flex;align-items:center;justify-content:center}
    .product-img img{width:100%;height:100%;object-fit:cover;display:block;transition:transform .5s ease}
    .product-card:hover .product-img img{transform:scale(1.08)}
    .product-img::after{content:'';position:absolute;inset:0;background:linear-gradient(to top,rgba(10,26,18,.6),transparent 60%);pointer-events:none}
    .product-info{padding:1.5rem}
    .product-info h3{font-family:var(--font-serif);font-size:1.2rem;color:var(--gold);margin-bottom:.3rem}
    .product-info .origin{font-size:.75rem;color:var(--text-muted);letter-spacing:.1em;text-transform:uppercase;margin-bottom:.8rem}
    .product-info p{font-size:.85rem;color:var(--text-muted);line-height:1.6;margin-bottom:1rem}
    .product-actions{display:flex;justify-content:space-between;align-items:center}
    .product-actions .price{font-size:.8rem;color:var(--gold);font-weight:600}
    .btn-small{padding:.5rem 1rem;background:var(--gold);color:var(--forest);border:none;border-radius:4px;font-size:.7rem;font-weight:700;letter-spacing:.1em;text-transform:uppercase;cursor:pointer;transition:all .3s ease}
    .btn-small:hover{background:#d4b06e}
    /* HOW TO ORDER */
    .order-steps{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:1.5rem;margin-top:3rem}
    .order-step{text-align:center;padding:2rem 1rem;background:rgba(18,61,42,.2);border-radius:10px;border:1px solid rgba(198,161,91,.1)}
    .order-step .num{font-family:var(--font-serif);font-size:2.5rem;color:var(--gold);opacity:.5;line-height:1;margin-bottom:1rem}
    .order-step h4{font-size:.9rem;color:var(--text-light);margin-bottom:.5rem}
    .order-step p{font-size:.8rem;color:var(--text-muted)}
    /* ENQUIRY FORM */
    .enquiry-form{max-width:700px;margin:3rem auto 0;display:grid;grid-template-columns:1fr 1fr;gap:1.2rem}
    .enquiry-form .full-width{grid-column:1/-1}
    .enquiry-form input,.enquiry-form select,.enquiry-form textarea{width:100%;padding:1rem 1.2rem;background:rgba(18,61,42,.5);border:1px solid rgba(198,161,91,.25);border-radius:6px;color:var(--text-light);font-family:var(--font-sans);font-size:.9rem;transition:border-color .3s ease}
    .enquiry-form input:focus,.enquiry-form select:focus,.enquiry-form textarea:focus{outline:none;border-color:var(--gold)}
    .enquiry-form input::placeholder,.enquiry-form textarea::placeholder{color:var(--text-muted);opacity:.6}
    .enquiry-form select option{background:var(--forest);color:var(--text-light)}
    .enquiry-form textarea{resize:vertical;min-height:120px}
    .enquiry-form .submit-btn{grid-column:1/-1;padding:1.1rem;background:var(--gold);color:var(--forest);border:none;border-radius:6px;font-weight:700;font-size:.9rem;letter-spacing:.15em;text-transform:uppercase;cursor:pointer;transition:all .3s ease}
    .enquiry-form .submit-btn:hover{background:#d4b06e;transform:translateY(-2px)}
    /* CONTACT */
    .contact-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(280px,1fr));gap:2rem;margin-top:3rem}
    .contact-card{background:rgba(18,61,42,.4);border:1px solid rgba(198,161,91,.2);border-radius:12px;padding:2.5rem;text-align:center;transition:all .3s ease}
    .contact-card:hover{border-color:var(--gold);transform:translateY(-4px)}
    .contact-card .icon{font-size:2.5rem;margin-bottom:1rem}
    .contact-card h4{font-size:1rem;color:var(--text-light);margin-bottom:.5rem}
    .contact-card p,.contact-card a{font-size:.9rem;color:var(--gold);text-decoration:none}
    .contact-card a:hover{text-decoration:underline}
    /* VISION */
    #vision{text-align:center}
    .vision-globe-container{width:100%;height:400px;margin:3rem 0;position:relative;border-radius:12px;overflow:hidden;background:radial-gradient(ellipse at center,rgba(18,61,42,.3),transparent 70%)}
    #globe-canvas{width:100%;height:100%;display:block}
    .vision-text{max-width:700px;margin:0 auto}
    /* FOOTER */
    footer{padding:3rem 2rem;text-align:center;border-top:1px solid rgba(198,161,91,.15);margin-top:4rem}
    footer .footer-brand{font-family:var(--font-serif);font-size:1.5rem;color:var(--gold);margin-bottom:.5rem}
    footer .footer-tagline{font-size:.8rem;color:var(--text-muted);letter-spacing:.15em;text-transform:uppercase;margin-bottom:1.5rem}
    footer .footer-phone{font-size:1.1rem;color:var(--text-light);font-weight:600;margin-bottom:1rem}
    footer .footer-copy{font-size:.75rem;color:var(--text-muted);opacity:.6;margin-top:1.5rem}
    /* WHATSAPP FLOAT */
    .whatsapp-float{position:fixed;bottom:2rem;right:2rem;z-index:999;width:56px;height:56px;border-radius:50%;background:#25D366;display:flex;align-items:center;justify-content:center;box-shadow:0 4px 20px rgba(37,211,102,.4);transition:all .3s ease;text-decoration:none}
    .whatsapp-float:hover{transform:scale(1.1);box-shadow:0 6px 30px rgba(37,211,102,.6)}
    .whatsapp-float svg{width:28px;height:28px;fill:white}
    /* MODAL */
    .modal-overlay{position:fixed;inset:0;background:rgba(10,26,18,.9);backdrop-filter:blur(10px);z-index:5000;display:none;align-items:center;justify-content:center;padding:2rem;opacity:0;transition:opacity .3s ease}
    .modal-overlay.active{display:flex;opacity:1}
    .modal-content{background:linear-gradient(145deg,rgba(18,61,42,.95),rgba(10,26,18,.98));border:1px solid rgba(198,161,91,.3);border-radius:16px;padding:2.5rem;max-width:550px;width:100%;position:relative;max-height:85vh;overflow-y:auto}
    .modal-close{position:absolute;top:1rem;right:1.5rem;background:none;border:none;color:var(--text-muted);font-size:1.5rem;cursor:pointer;transition:color .3s ease}
    .modal-close:hover{color:var(--gold)}
    .modal-content h3{font-family:var(--font-serif);font-size:1.5rem;color:var(--gold);margin-bottom:.5rem}
    .modal-content .modal-origin{font-size:.8rem;color:var(--text-muted);letter-spacing:.1em;text-transform:uppercase;margin-bottom:1.5rem}
    .modal-content .modal-desc{font-size:.9rem;color:var(--text-muted);line-height:1.7;margin-bottom:1.5rem}
    .modal-content .modal-detail{display:flex;justify-content:space-between;padding:.8rem 0;border-bottom:1px solid rgba(198,161,91,.1);font-size:.85rem}
    .modal-content .modal-detail .label{color:var(--text-muted)}
    .modal-content .modal-detail .value{color:var(--text-light);font-weight:500}
    .modal-content .modal-actions{margin-top:1.5rem}
    /* RESPONSIVE */
    @media(max-width:768px){.about-grid{grid-template-columns:1fr;gap:2rem}.enquiry-form{grid-template-columns:1fr}.section{padding:4rem 1.2rem}.modal-content{padding:1.8rem}.whatsapp-float{bottom:1.2rem;right:1.2rem;width:48px;height:48px}.whatsapp-float svg{width:24px;height:24px}}
    @media(max-width:480px){.hero-cta{flex-direction:column;width:100%}.btn-primary,.btn-outline{width:100%;justify-content:center}.intro-controls{flex-direction:column;align-items:center;gap:.8rem;bottom:1rem}}
    @media(prefers-reduced-motion:reduce){*,*::before,*::after{animation-duration:.01ms!important;animation-iteration-count:1!important;transition-duration:.01ms!important}html{scroll-behavior:auto}}
    .text-center{text-align:center}.mt-2{margin-top:2rem}.gold{color:var(--gold)}.hidden{display:none!important}
    #loading-indicator{position:fixed;inset:0;background:var(--dark-bg);z-index:100000;display:flex;align-items:center;justify-content:center;transition:opacity .8s ease}
    #loading-indicator .spinner{width:40px;height:40px;border:3px solid rgba(198,161,91,.2);border-top-color:var(--gold);border-radius:50%;animation:spin .8s linear infinite}
    @keyframes spin{to{transform:rotate(360deg)}}
  </style>
</head>
<body>

  <div id="loading-indicator"><div class="spinner"></div></div>

  <canvas id="three-canvas"></canvas>

  <div id="intro-overlay">
    <div class="logo-intro">
      <h1>ROOTLY HUB</h1>
      <p>Connecting Rural Potential to Global Opportunities</p>
      <button id="enter-btn">Enter Rootly Hub</button>
    </div>
  </div>

  <div class="intro-controls" id="intro-controls">
    <button id="skip-intro">Skip Intro</button>
    <button id="sound-toggle">
      <svg viewBox="0 0 24 24"><path d="M3 9v6h4l5 5V4L7 9H3zm13.5 3c0-1.77-1.02-3.29-2.5-4.03v8.05c1.48-.73 2.5-2.25 2.5-4.02zM14 3.23v2.06c2.89.86 5 3.54 5 6.71s-2.11 5.85-5 6.71v2.06c4.01-.91 7-4.49 7-8.77s-2.99-7.86-7-8.77z"/></svg>
      <span>Sound On</span>
    </button>
  </div>

  <main id="main-content">
    <!-- HERO -->
    <section id="hero">
      <div class="hero-tagline">
        Connecting Rural Potential
        <span class="highlight">to Global Opportunities</span>
      </div>
      <p class="hero-sub">
        Demand-driven agricultural trade and export-import. We bridge the gap between rural producers and international buyers.
      </p>
      <div class="hero-cta">
        <a href="#products" class="btn-primary">Explore Products</a>
        <a href="https://wa.me/916369411554" class="btn-outline" target="_blank" rel="noopener">Order Now</a>
      </div>
    </section>

    <!-- ABOUT -->
    <section id="about" class="section">
      <div class="about-grid">
        <div>
          <div class="section-label">About Rootly Hub</div>
          <h2 class="section-title">Rooted in Rural, Reaching Global</h2>
          <p class="section-desc">
            ROOTLY HUB aims to connect rural farmers, agricultural producers, and suppliers with buyers across India and international markets.
          </p>
          <div class="approach-badge">Demand First. Trade Next.</div>
        </div>
        <div class="about-card">
          <h3>Our Approach</h3>
          <p>We start by understanding buyer demand. Only then do we source the right products from verified rural suppliers.</p>
          <p>This demand-driven model ensures that every trade is purposeful, transparent, and mutually beneficial.</p>
          <p>By bridging the information gap, we create better market access for rural producers and reliable supply for buyers.</p>
        </div>
      </div>
    </section>

    <!-- PROBLEM -->
    <section id="problem" class="section">
      <div class="section-label">The Challenge</div>
      <h2 class="section-title">Rural Producers Face Real Barriers</h2>
      <p class="section-desc">Despite creating valuable products, rural producers struggle to reach the right buyers.</p>
      <div class="problem-grid">
        <div class="problem-item">
          <div class="icon">🌾</div>
          <h4>Valuable Products</h4>
          <p>Rural producers create high-quality agricultural products with unique regional value.</p>
        </div>
        <div class="problem-item">
          <div class="icon">🔍</div>
          <h4>Finding Buyers</h4>
          <p>Finding reliable buyers who value quality and pay fair prices is difficult.</p>
        </div>
        <div class="problem-item">
          <div class="icon">📊</div>
          <h4>Invisible Demand</h4>
          <p>Market demand is not always visible to rural producers, leading to missed opportunities.</p>
        </div>
        <div class="problem-item">
          <div class="icon">🤝</div>
          <h4>Coordination Gaps</h4>
          <p>Pricing, quality assurance, and logistics require coordination that is often missing.</p>
        </div>
      </div>
    </section>

    <!-- SOLUTION -->
    <section id="solution" class="section">
      <div class="section-label">Our Solution</div>
      <h2 class="section-title">A Demand-Driven Trade Process</h2>
      <p class="section-desc">We connect buyers and suppliers through a structured, transparent process.</p>
      <div class="solution-steps">
        <div class="step-card">
          <div class="step-number">1</div>
          <h4>Buyer Demand Identification</h4>
          <p>We identify what buyers need in terms of product, quality, and quantity.</p>
        </div>
        <div class="step-card">
          <div class="step-number">2</div>
          <h4>Product Requirement Analysis</h4>
          <p>We analyze specifications and create a clear sourcing plan.</p>
        </div>
        <div class="step-card">
          <div class="step-number">3</div>
          <h4>Supplier Discovery</h4>
          <p>We identify rural producers and suppliers who can meet the requirements.</p>
        </div>
        <div class="step-card">
          <div class="step-number">4</div>
          <h4>Quality & Price Verification</h4>
          <p>We verify quality standards and negotiate fair pricing for both parties.</p>
        </div>
        <div class="step-card">
          <div class="step-number">5</div>
          <h4>Logistics Evaluation</h4>
          <p>We evaluate the best logistics route for timely and safe delivery.</p>
        </div>
        <div class="step-card">
          <div class="step-number">6</div>
          <h4>Trade Coordination</h4>
          <p>We coordinate the entire trade process from source to destination.</p>
        </div>
      </div>
    </section>

    <!-- PRODUCTS -->
    <section id="products" class="section">
      <div class="section-label">Our Products</div>
      <h2 class="section-title">Premium Rural Agricultural Products</h2>
      <p class="section-desc">Sourced directly from rural producers. Contact us for availability and pricing.</p>
      <div class="products-grid" id="products-grid"></div>
    </section>

    <!-- HOW TO ORDER -->
    <section id="how-to-order" class="section">
      <div class="section-label">How to Order</div>
      <h2 class="section-title">A Simple, Transparent Process</h2>
      <div class="order-steps">
        <div class="order-step">
          <div class="num">01</div>
          <h4>Explore Products</h4>
          <p>Browse our range of rural agricultural products.</p>
        </div>
        <div class="order-step">
          <div class="num">02</div>
          <h4>Select a Product</h4>
          <p>Choose the product that meets your requirements.</p>
        </div>
        <div class="order-step">
          <div class="num">03</div>
          <h4>Enter Details</h4>
          <p>Provide quantity and destination information.</p>
        </div>
        <div class="order-step">
          <div class="num">04</div>
          <h4>Submit Enquiry</h4>
          <p>Send us your enquiry through the form or WhatsApp.</p>
        </div>
        <div class="order-step">
          <div class="num">05</div>
          <h4>We Contact You</h4>
          <p>Our team discusses availability, pricing, and delivery.</p>
        </div>
      </div>

      <form class="enquiry-form" id="enquiry-form">
        <input type="text" placeholder="Your Name *" required>
        <input type="text" placeholder="Company Name">
        <input type="email" placeholder="Email Address *" required>
        <input type="text" placeholder="Country *" required>
        <select class="full-width" required>
          <option value="">Select Product *</option>
          <option>Vetiver Roots</option>
          <option>Moringa Powder</option>
          <option>Turmeric</option>
          <option>Black Pepper</option>
          <option>Betel Leaves</option>
          <option>Arabica Coffee</option>
          <option>Palm Sugar</option>
          <option>Other Agricultural Products</option>
        </select>
        <input type="text" placeholder="Quantity (e.g., 500 kg)">
        <input type="text" placeholder="Destination Port/City">
        <textarea class="full-width" placeholder="Your Message / Requirements"></textarea>
        <button type="submit" class="submit-btn">Submit Enquiry</button>
      </form>
    </section>

    <!-- CONTACT -->
    <section id="contact" class="section">
      <div class="section-label">Contact Us</div>
      <h2 class="section-title">Get in Touch</h2>
      <p class="section-desc">We're here to answer your questions and discuss your requirements.</p>
      <div class="contact-grid">
        <div class="contact-card">
          <div class="icon">📞</div>
          <h4>Phone / WhatsApp</h4>
          <p><a href="tel:+916369411554">+91 63694 11554</a></p>
        </div>
        <div class="contact-card">
          <div class="icon">💬</div>
          <h4>WhatsApp</h4>
          <p><a href="https://wa.me/916369411554" target="_blank" rel="noopener">Chat with us</a></p>
        </div>
        <div class="contact-card">
          <div class="icon">✉️</div>
          <h4>Email</h4>
          <p><a href="mailto:info@rootlyhub.com">info@rootlyhub.com</a></p>
        </div>
        <div class="contact-card">
          <div class="icon">🌐</div>
          <h4>Social Media</h4>
          <p><a href="#">Instagram</a> · <a href="#">LinkedIn</a></p>
        </div>
      </div>
    </section>

    <!-- VISION -->
    <section id="vision" class="section">
      <div class="section-label">Our Vision</div>
      <h2 class="section-title">Connecting Rural India to the World</h2>
      <div class="vision-globe-container">
        <canvas id="globe-canvas"></canvas>
      </div>
      <div class="vision-text">
        <p class="section-desc">
          We envision a future where rural agricultural products from India reach international markets with ease. Our ambition is to improve rural product visibility and create better domestic and global trade opportunities.
        </p>
      </div>
    </section>
  </main>

  <footer>
    <div class="footer-brand">ROOTLY HUB</div>
    <div class="footer-tagline">Connecting Rural Potential to Global Opportunities</div>
    <div class="footer-phone">+91 63694 11554</div>
    <div class="footer-copy">&copy; 2025 ROOTLY HUB. All rights reserved.</div>
  </footer>

  <a href="https://wa.me/916369411554" class="whatsapp-float" target="_blank" rel="noopener" aria-label="Contact us on WhatsApp">
    <svg viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2
