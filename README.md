<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Verifyd Labs — We Test Products So You Don't Waste Money</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;500;600;700;800;900&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            navy: '#0A192F',
            'navy-light': '#112240',
            'navy-lighter': '#1D3461',
            accent: '#00D9FF',
            'accent-dark': '#00B8D9',
            'accent-light': '#33E1FF',
            surface: '#F5F5F5',
            'surface-dark': '#E8E8E8',
          },
          fontFamily: {
            heading: ['Montserrat', 'sans-serif'],
            body: ['Inter', 'sans-serif'],
          },
        }
      }
    }
  </script>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Inter', sans-serif; background: #FFFFFF; color: #1a1a1a; overflow-x: hidden; }
    h1, h2, h3, h4, h5, h6 { font-family: 'Montserrat', sans-serif; }
    
    /* Page transitions */
    .page { display: none; opacity: 0; transform: translateY(20px); }
    .page.active { display: block; animation: pageIn 0.5s ease forwards; }
    @keyframes pageIn { to { opacity: 1; transform: translateY(0); } }

    /* Scrollbar */
    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: #F5F5F5; }
    ::-webkit-scrollbar-thumb { background: #0A192F; border-radius: 4px; }
    ::-webkit-scrollbar-thumb:hover { background: #00D9FF; }

    /* Hero gradient */
    .hero-gradient {
      background: linear-gradient(135deg, #0A192F 0%, #112240 40%, #1D3461 100%);
      position: relative;
      overflow: hidden;
    }
    .hero-gradient::before {
      content: '';
      position: absolute;
      top: -50%;
      right: -20%;
      width: 600px;
      height: 600px;
      background: radial-gradient(circle, rgba(0,217,255,0.12) 0%, transparent 70%);
      border-radius: 50%;
    }
    .hero-gradient::after {
      content: '';
      position: absolute;
      bottom: -30%;
      left: -10%;
      width: 400px;
      height: 400px;
      background: radial-gradient(circle, rgba(0,217,255,0.08) 0%, transparent 70%);
      border-radius: 50%;
    }

    /* Verifyd Score badge */
    .verifyd-badge {
      background: linear-gradient(135deg, #0A192F, #1D3461);
      position: relative;
      overflow: hidden;
    }
    .verifyd-badge::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0; bottom: 0;
      background: linear-gradient(135deg, transparent 40%, rgba(0,217,255,0.2) 100%);
    }

    /* Star ratings */
    .star-filled { color: #F59E0B; }
    .star-empty { color: #D1D5DB; }

    /* Card hover */
    .review-card {
      transition: all 0.3s ease;
      border: 1px solid #E5E7EB;
    }
    .review-card:hover {
      transform: translateY(-6px);
      box-shadow: 0 20px 40px rgba(10,25,47,0.12);
      border-color: rgba(0,217,255,0.3);
    }

    /* Category card */
    .category-card {
      transition: all 0.4s ease;
      position: relative;
      overflow: hidden;
    }
    .category-card::after {
      content: '';
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(10,25,47,0.9) 0%, rgba(10,25,47,0.3) 60%, transparent 100%);
      transition: all 0.4s ease;
    }
    .category-card:hover::after {
      background: linear-gradient(to top, rgba(10,25,47,0.95) 0%, rgba(0,217,255,0.2) 60%, transparent 100%);
    }
    .category-card:hover { transform: translateY(-8px); }
    .category-card:hover img { transform: scale(1.1); }
    .category-card img { transition: transform 0.6s ease; }

    /* Step connector */
    .step-connector {
      position: absolute;
      top: 36px;
      left: calc(50% + 40px);
      width: calc(100% - 80px);
      height: 2px;
      background: linear-gradient(to right, #00D9FF, rgba(0,217,255,0.2));
    }

    /* Trust badge pulse */
    .trust-icon {
      animation: trustPulse 3s ease-in-out infinite;
    }
    @keyframes trustPulse {
      0%, 100% { transform: scale(1); }
      50% { transform: scale(1.05); }
    }

    /* Nav scroll */
    .nav-scrolled {
      background: rgba(10,25,47,0.95) !important;
      backdrop-filter: blur(20px);
      box-shadow: 0 4px 30px rgba(0,0,0,0.2);
    }

    /* Disclosure bar */
    .disclosure-bar {
      background: linear-gradient(90deg, #FEF3C7, #FDE68A);
      border-bottom: 1px solid #F59E0B;
    }

    /* Search */
    .search-results {
      position: absolute;
      top: 100%;
      left: 0;
      right: 0;
      background: white;
      border: 1px solid #E5E7EB;
      border-radius: 0.75rem;
      box-shadow: 0 20px 40px rgba(0,0,0,0.15);
      z-index: 100;
      display: none;
      max-height: 300px;
      overflow-y: auto;
    }
    .search-results.active { display: block; }
    .search-result-item:hover { background: #F5F5F5; }

    /* Mobile menu */
    .mobile-menu {
      transform: translateX(100%);
      transition: transform 0.3s ease;
    }
    .mobile-menu.open { transform: translateX(0); }

    /* Testimonial */
    .testimonial-card { transition: all 0.3s ease; }
    .testimonial-card:hover { transform: translateY(-4px); box-shadow: 0 15px 30px rgba(10,25,47,0.1); }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 30px;
      right: 30px;
      padding: 16px 24px;
      border-radius: 12px;
      color: white;
      font-weight: 500;
      z-index: 9999;
      transform: translateY(100px);
      opacity: 0;
      transition: all 0.4s ease;
    }
    .toast.show { transform: translateY(0); opacity: 1; }
    .toast-success { background: #059669; }
    .toast-error { background: #DC2626; }

    /* Floating dots */
    .float-dot {
      position: absolute;
      border-radius: 50%;
      background: rgba(0,217,255,0.15);
      animation: floatDot 6s ease-in-out infinite;
    }
    @keyframes floatDot {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-20px); }
    }

    /* Newsletter glow */
    .newsletter-glow {
      position: relative;
    }
    .newsletter-glow::before {
      content: '';
      position: absolute;
      inset: -2px;
      background: linear-gradient(135deg, #00D9FF, #0A192F, #00D9FF);
      border-radius: 1.25rem;
      z-index: -1;
      opacity: 0;
      transition: opacity 0.4s ease;
    }
    .newsletter-glow:focus-within::before { opacity: 1; }

    /* Affiliate tag */
    .affiliate-tag {
      font-size: 11px;
      letter-spacing: 0.05em;
    }
  </style>
</head>
<body class="font-body">

  <!-- Navigation -->
  <nav id="navbar" class="fixed top-0 left-0 right-0 z-50 transition-all duration-300 bg-navy">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex items-center justify-between h-16 lg:h-20">
        <!-- Logo -->
        <a href="#" onclick="navigateTo('home'); return false;" class="flex items-center gap-2 group">
          <div class="relative">
            <svg width="36" height="36" viewBox="0 0 36 36" fill="none">
              <path d="M4 18L14 8L18 12L8 22L4 18Z" fill="#00D9FF"/>
              <path d="M14 8L18 4L22 8L18 12L14 8Z" fill="#00D9FF" opacity="0.7"/>
              <path d="M18 12L32 12L32 16L18 16L18 12Z" fill="#00D9FF" opacity="0.5"/>
              <rect x="2" y="2" width="32" height="32" rx="8" stroke="#00D9FF" stroke-width="2" fill="none" opacity="0.3"/>
            </svg>
          </div>
          <div>
            <span class="font-heading font-800 text-white text-lg tracking-tight">VERIFYD</span>
            <span class="font-heading font-500 text-accent text-lg tracking-tight ml-1">LABS</span>
          </div>
        </a>

        <!-- Desktop Nav -->
        <div class="hidden lg:flex items-center gap-1">
          <a href="#" onclick="navigateTo('home'); return false;" class="nav-link px-4 py-2 text-sm font-medium text-gray-300 hover:text-accent transition-colors rounded-lg hover:bg-white/5" data-page="home">Home</a>
          <a href="#" onclick="navigateTo('about'); return false;" class="nav-link px-4 py-2 text-sm font-medium text-gray-300 hover:text-accent transition-colors rounded-lg hover:bg-white/5" data-page="about">About Us</a>
          <a href="#" onclick="navigateTo('reviews'); return false;" class="nav-link px-4 py-2 text-sm font-medium text-gray-300 hover:text-accent transition-colors rounded-lg hover:bg-white/5" data-page="reviews">Reviews</a>
          <a href="#" onclick="navigateTo('categories'); return false;" class="nav-link px-4 py-2 text-sm font-medium text-gray-300 hover:text-accent transition-colors rounded-lg hover:bg-white/5" data-page="categories">Categories</a>
          <a href="#" onclick="navigateTo('contact'); return false;" class="nav-link px-4 py-2 text-sm font-medium text-gray-300 hover:text-accent transition-colors rounded-lg hover:bg-white/5" data-page="contact">Contact</a>
          <a href="#" onclick="navigateTo('disclosure'); return false;" class="nav-link px-4 py-2 text-sm font-medium text-gray-300 hover:text-accent transition-colors rounded-lg hover:bg-white/5" data-page="disclosure">Disclosure</a>
        </div>

        <!-- Search + Mobile Toggle -->
        <div class="flex items-center gap-3">
          <div class="relative hidden sm:block">
            <div class="relative">
              <input id="searchInput" type="text" placeholder="Search products..." 
                class="w-48 lg:w-56 bg-white/10 border border-white/10 text-white placeholder-gray-400 text-sm rounded-xl px-4 py-2.5 pl-10 focus:outline-none focus:border-accent/50 focus:bg-white/15 transition-all"
                oninput="handleSearch(this.value)" onfocus="handleSearch(this.value)" onblur="setTimeout(()=>closeSearch(),200)">
              <i data-lucide="search" class="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400"></i>
            </div>
            <div id="searchResults" class="search-results"></div>
          </div>
          <button onclick="toggleMobileMenu()" class="lg:hidden text-white p-2 hover:bg-white/10 rounded-lg transition-colors">
            <i data-lucide="menu" class="w-5 h-5" id="menuIcon"></i>
          </button>
        </div>
      </div>
    </div>
  </nav>

  <!-- Mobile Menu -->
  <div id="mobileMenu" class="mobile-menu fixed inset-y-0 right-0 w-72 bg-navy-light z-[60] shadow-2xl p-6">
    <div class="flex justify-between items-center mb-8">
      <span class="font-heading font-700 text-white">Menu</span>
      <button onclick="toggleMobileMenu()" class="text-white p-2 hover:bg-white/10 rounded-lg transition-colors">
        <i data-lucide="x" class="w-5 h-5"></i>
      </button>
    </div>
    <div class="flex flex-col gap-1">
      <a href="#" onclick="navigateTo('home'); toggleMobileMenu(); return false;" class="px-4 py-3 text-gray-300 hover:text-accent hover:bg-white/5 rounded-lg transition-colors font-medium">Home</a>
      <a href="#" onclick="navigateTo('about'); toggleMobileMenu(); return false;" class="px-4 py-3 text-gray-300 hover:text-accent hover:bg-white/5 rounded-lg transition-colors font-medium">About Us</a>
      <a href="#" onclick="navigateTo('reviews'); toggleMobileMenu(); return false;" class="px-4 py-3 text-gray-300 hover:text-accent hover:bg-white/5 rounded-lg transition-colors font-medium">Reviews</a>
      <a href="#" onclick="navigateTo('categories'); toggleMobileMenu(); return false;" class="px-4 py-3 text-gray-300 hover:text-accent hover:bg-white/5 rounded-lg transition-colors font-medium">Categories</a>
      <a href="#" onclick="navigateTo('contact'); toggleMobileMenu(); return false;" class="px-4 py-3 text-gray-300 hover:text-accent hover:bg-white/5 rounded-lg transition-colors font-medium">Contact</a>
      <a href="#" onclick="navigateTo('disclosure'); toggleMobileMenu(); return false;" class="px-4 py-3 text-gray-300 hover:text-accent hover:bg-white/5 rounded-lg transition-colors font-medium">Affiliate Disclosure</a>
    </div>
    <div class="mt-8 relative">
      <input type="text" placeholder="Search products..." class="w-full bg-white/10 border border-white/10 text-white placeholder-gray-400 text-sm rounded-xl px-4 py-3 pl-10 focus:outline-none focus:border-accent/50 transition-all" oninput="handleSearch(this.value)">
      <i data-lucide="search" class="absolute left-3 top-1/2 -translate-y-1/2 w-4 h-4 text-gray-400"></i>
    </div>
  </div>
  <div id="mobileOverlay" class="fixed inset-0 bg-black/50 z-[55] hidden" onclick="toggleMobileMenu()"></div>

  <!-- ===================== HOME PAGE ===================== -->
  <div id="page-home" class="page active">

    <!-- Hero -->
    <section class="hero-gradient min-h-screen flex items-center pt-20 relative">
      <div class="float-dot w-3 h-3" style="top:20%; left:10%; animation-delay:0s;"></div>
      <div class="float-dot w-2 h-2" style="top:40%; right:15%; animation-delay:2s;"></div>
      <div class="float-dot w-4 h-4" style="bottom:30%; left:20%; animation-delay:4s;"></div>
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-20 lg:py-0 relative z-10">
        <div class="grid lg:grid-cols-2 gap-12 lg:gap-16 items-center">
          <div>
            <div class="inline-flex items-center gap-2 bg-accent/10 border border-accent/20 rounded-full px-4 py-2 mb-6">
              <span class="w-2 h-2 bg-accent rounded-full animate-pulse"></span>
              <span class="text-accent text-xs font-semibold tracking-wider uppercase">Pakistan's #1 Product Testing Lab</span>
            </div>
            <h1 class="font-heading font-800 text-4xl sm:text-5xl lg:text-6xl text-white leading-[1.1] mb-6">
              Stop Wasting Money on <span class="text-accent">Bad Products</span>
            </h1>
            <p class="text-gray-400 text-lg lg:text-xl leading-relaxed mb-8 max-w-xl">
              Our expert team tests 100+ products so you buy the best in 2 minutes. No fake reviews. No sponsored picks. Just honest data.
            </p>
            <div class="flex flex-wrap gap-4">
              <a href="#" onclick="navigateTo('reviews'); return false;" class="inline-flex items-center gap-2 bg-accent hover:bg-accent-dark text-navy font-heading font-700 px-8 py-4 rounded-xl transition-all hover:shadow-lg hover:shadow-accent/25 text-sm tracking-wide">
                See Verified Products
                <i data-lucide="arrow-right" class="w-4 h-4"></i>
              </a>
              <a href="#" onclick="navigateTo('about'); return false;" class="inline-flex items-center gap-2 border border-white/20 hover:border-accent/50 text-white font-heading font-600 px-8 py-4 rounded-xl transition-all hover:bg-white/5 text-sm tracking-wide">
                How We Test
              </a>
            </div>
            <div class="flex items-center gap-6 mt-10">
              <div class="flex -space-x-3">
                <img src="https://picsum.photos/seed/user1/40/40" class="w-10 h-10 rounded-full border-2 border-navy" alt="">
                <img src="https://picsum.photos/seed/user2/40/40" class="w-10 h-10 rounded-full border-2 border-navy" alt="">
                <img src="https://picsum.photos/seed/user3/40/40" class="w-10 h-10 rounded-full border-2 border-navy" alt="">
                <img src="https://picsum.photos/seed/user4/40/40" class="w-10 h-10 rounded-full border-2 border-navy" alt="">
              </div>
              <div>
                <div class="flex items-center gap-1">
                  <i data-lucide="star" class="w-4 h-4 text-yellow-400 fill-yellow-400"></i>
                  <i data-lucide="star" class="w-4 h-4 text-yellow-400 fill-yellow-400"></i>
                  <i data-lucide="star" class="w-4 h-4 text-yellow-400 fill-yellow-400"></i>
                  <i data-lucide="star" class="w-4 h-4 text-yellow-400 fill-yellow-400"></i>
                  <i data-lucide="star" class="w-4 h-4 text-yellow-400 fill-yellow-400"></i>
                </div>
                <p class="text-gray-500 text-xs mt-0.5">Trusted by 50,000+ Pakistani shoppers</p>
              </div>
            </div>
          </div>
          <div class="relative">
            <div class="relative rounded-2xl overflow-hidden shadow-2xl shadow-black/30 border border-white/10">
              <img src="https://picsum.photos/seed/labtesting2024/700/500" alt="Product Testing Lab" class="w-full h-auto object-cover">
              <div class="absolute inset-0 bg-gradient-to-t from-navy/60 via-transparent to-transparent"></div>
            </div>
            <!-- Floating card -->
            <div class="absolute -bottom-6 -left-6 bg-white rounded-xl shadow-xl p-4 flex items-center gap-3 border border-gray-100">
              <div class="w-12 h-12 bg-green-100 rounded-lg flex items-center justify-center">
                <i data-lucide="check-circle-2" class="w-6 h-6 text-green-600"></i>
              </div>
              <div>
                <p class="font-heading font-700 text-navy text-sm">Verifyd Score</p>
                <p class="text-green-600 font-bold text-lg">9.2 / 10</p>
              </div>
            </div>
            <!-- Floating card 2 -->
            <div class="absolute -top-4 -right-4 bg-white rounded-xl shadow-xl p-3 flex items-center gap-2 border border-gray-100">
              <div class="flex">
                <i data-lucide="star" class="w-4 h-4 text-yellow-400 fill-yellow-400"></i>
                <i data-lucide="star" class="w-4 h-4 text-yellow-400 fill-yellow-400"></i>
                <i data-lucide="star" class="w-4 h-4 text-yellow-400 fill-yellow-400"></i>
                <i data-lucide="star" class="w-4 h-4 text-yellow-400 fill-yellow-400"></i>
                <i data-lucide="star" class="w-4 h-4 text-yellow-400 fill-yellow-400"></i>
              </div>
              <span class="font-bold text-navy text-sm">4.9</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- How It Works -->
    <section class="py-24 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <span class="inline-block text-accent font-semibold text-xs tracking-[0.2em] uppercase mb-3">Our Process</span>
          <h2 class="font-heading font-800 text-3xl sm:text-4xl lg:text-5xl text-navy mb-4">How We Test Products</h2>
          <p class="text-gray-500 text-lg max-w-2xl mx-auto">A rigorous 3-step process that ensures every recommendation is backed by real data, not sponsorships.</p>
        </div>
        <div class="grid md:grid-cols-3 gap-8 lg:gap-12 relative">
          <!-- Connector lines (desktop) -->
          <div class="hidden md:block absolute top-[72px] left-[calc(16.67%+40px)] right-[calc(16.67%+40px)] h-[2px]" style="background: linear-gradient(to right, #00D9FF, rgba(0,217,255,0.15), #00D9FF);"></div>
          
          <div class="text-center relative">
            <div class="w-[72px] h-[72px] bg-navy rounded-2xl flex items-center justify-center mx-auto mb-6 relative z-10 shadow-lg shadow-navy/20">
              <i data-lucide="search" class="w-8 h-8 text-accent"></i>
            </div>
            <div class="inline-block bg-accent/10 text-accent text-xs font-bold px-3 py-1 rounded-full mb-4">STEP 01</div>
            <h3 class="font-heading font-700 text-xl text-navy mb-3">We Research</h3>
            <p class="text-gray-500 leading-relaxed">We analyze 50+ products in each category, compare specs, read user complaints, and shortlist the top contenders.</p>
          </div>
          <div class="text-center relative">
            <div class="w-[72px] h-[72px] bg-navy rounded-2xl flex items-center justify-center mx-auto mb-6 relative z-10 shadow-lg shadow-navy/20">
              <i data-lucide="flask-conical" class="w-8 h-8 text-accent"></i>
            </div>
            <div class="inline-block bg-accent/10 text-accent text-xs font-bold px-3 py-1 rounded-full mb-4">STEP 02</div>
            <h3 class="font-heading font-700 text-xl text-navy mb-3">We Test</h3>
            <p class="text-gray-500 leading-relaxed">Our lab team puts each product through 20+ real-world tests. Durability, performance, value — we measure everything.</p>
          </div>
          <div class="text-center relative">
            <div class="w-[72px] h-[72px] bg-navy rounded-2xl flex items-center justify-center mx-auto mb-6 relative z-10 shadow-lg shadow-navy/20">
              <i data-lucide="badge-check" class="w-8 h-8 text-accent"></i>
            </div>
            <div class="inline-block bg-accent/10 text-accent text-xs font-bold px-3 py-1 rounded-full mb-4">STEP 03</div>
            <h3 class="font-heading font-700 text-xl text-navy mb-3">You Save Time & Money</h3>
            <p class="text-gray-500 leading-relaxed">We publish honest reviews with a Verifyd Score. You make a confident purchase in 2 minutes. No regrets.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Featured Reviews -->
    <section class="py-24 bg-surface">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="flex flex-col sm:flex-row sm:items-end sm:justify-between mb-12 gap-4">
          <div>
            <span class="inline-block text-accent font-semibold text-xs tracking-[0.2em] uppercase mb-3">Latest Reviews</span>
            <h2 class="font-heading font-800 text-3xl sm:text-4xl text-navy">Featured Product Reviews</h2>
          </div>
          <a href="#" onclick="navigateTo('reviews'); return false;" class="inline-flex items-center gap-2 text-accent hover:text-accent-dark font-semibold text-sm transition-colors">
            View All Reviews
            <i data-lucide="arrow-right" class="w-4 h-4"></i>
          </a>
        </div>
        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
          <!-- Card 1 -->
          <div class="review-card bg-white rounded-2xl overflow-hidden">
            <div class="relative">
              <img src="https://picsum.photos/seed/earbuds2024/600/360" alt="Wireless Earbuds" class="w-full h-48 object-cover">
              <div class="absolute top-3 left-3 verifyd-badge text-white px-3 py-1.5 rounded-lg flex items-center gap-2">
                <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                <span class="font-bold text-xs relative z-10">Verifyd Score 8.5</span>
              </div>
              <span class="absolute top-3 right-3 bg-white/90 backdrop-blur-sm text-navy text-[10px] font-bold px-2.5 py-1 rounded-full uppercase tracking-wider">Tech</span>
            </div>
            <div class="p-5">
              <div class="flex items-center gap-1 mb-2">
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-empty fill-current"></i>
                <span class="text-gray-400 text-xs ml-1">(4.2/5)</span>
              </div>
              <h3 class="font-heading font-700 text-navy text-lg mb-2 leading-snug">Best Wireless Earbuds Under PKR 5,000 in 2024</h3>
              <p class="text-gray-500 text-sm leading-relaxed mb-4">We tested 15 earbuds over 3 weeks. Here's which ones actually deliver good sound and battery life...</p>
              <div class="flex items-center justify-between">
                <span class="text-gray-400 text-xs">Dec 15, 2024</span>
                <a href="#" onclick="navigateTo('reviews'); return false;" class="inline-flex items-center gap-1 text-accent hover:text-accent-dark font-semibold text-sm transition-colors">
                  Read Review
                  <i data-lucide="chevron-right" class="w-4 h-4"></i>
                </a>
              </div>
              <p class="affiliate-tag text-amber-600 bg-amber-50 px-2 py-1 rounded mt-3 inline-block">Affiliate Link Disclosure</p>
            </div>
          </div>
          <!-- Card 2 -->
          <div class="review-card bg-white rounded-2xl overflow-hidden">
            <div class="relative">
              <img src="https://picsum.photos/seed/skincare serum/600/360" alt="Vitamin C Serum" class="w-full h-48 object-cover">
              <div class="absolute top-3 left-3 verifyd-badge text-white px-3 py-1.5 rounded-lg flex items-center gap-2">
                <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                <span class="font-bold text-xs relative z-10">Verifyd Score 9.1</span>
              </div>
              <span class="absolute top-3 right-3 bg-white/90 backdrop-blur-sm text-navy text-[10px] font-bold px-2.5 py-1 rounded-full uppercase tracking-wider">Skincare</span>
            </div>
            <div class="p-5">
              <div class="flex items-center gap-1 mb-2">
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <span class="text-gray-400 text-xs ml-1">(4.8/5)</span>
              </div>
              <h3 class="font-heading font-700 text-navy text-lg mb-2 leading-snug">Top 5 Vitamin C Serums Available in Pakistan</h3>
              <p class="text-gray-500 text-sm leading-relaxed mb-4">Real results after 30 days of testing. We checked pH levels, absorption rate, and actual vitamin C concentration...</p>
              <div class="flex items-center justify-between">
                <span class="text-gray-400 text-xs">Dec 10, 2024</span>
                <a href="#" onclick="navigateTo('reviews'); return false;" class="inline-flex items-center gap-1 text-accent hover:text-accent-dark font-semibold text-sm transition-colors">
                  Read Review
                  <i data-lucide="chevron-right" class="w-4 h-4"></i>
                </a>
              </div>
              <p class="affiliate-tag text-amber-600 bg-amber-50 px-2 py-1 rounded mt-3 inline-block">Affiliate Link Disclosure</p>
            </div>
          </div>
          <!-- Card 3 -->
          <div class="review-card bg-white rounded-2xl overflow-hidden">
            <div class="relative">
              <img src="https://picsum.photos/seed/airpurifier2024/600/360" alt="Air Purifier" class="w-full h-48 object-cover">
              <div class="absolute top-3 left-3 verifyd-badge text-white px-3 py-1.5 rounded-lg flex items-center gap-2">
                <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                <span class="font-bold text-xs relative z-10">Verifyd Score 7.8</span>
              </div>
              <span class="absolute top-3 right-3 bg-white/90 backdrop-blur-sm text-navy text-[10px] font-bold px-2.5 py-1 rounded-full uppercase tracking-wider">Home</span>
            </div>
            <div class="p-5">
              <div class="flex items-center gap-1 mb-2">
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-empty fill-current"></i>
                <span class="text-gray-400 text-xs ml-1">(3.9/5)</span>
              </div>
              <h3 class="font-heading font-700 text-navy text-lg mb-2 leading-snug">Do Air Purifiers Actually Work in Lahore's Smog?</h3>
              <p class="text-gray-500 text-sm leading-relaxed mb-4">We tested 8 air purifiers during Lahore's worst smog season. Measured AQI before and after. Results were surprising...</p>
              <div class="flex items-center justify-between">
                <span class="text-gray-400 text-xs">Dec 5, 2024</span>
                <a href="#" onclick="navigateTo('reviews'); return false;" class="inline-flex items-center gap-1 text-accent hover:text-accent-dark font-semibold text-sm transition-colors">
                  Read Review
                  <i data-lucide="chevron-right" class="w-4 h-4"></i>
                </a>
              </div>
              <p class="affiliate-tag text-amber-600 bg-amber-50 px-2 py-1 rounded mt-3 inline-block">Affiliate Link Disclosure</p>
            </div>
          </div>
          <!-- Card 4 -->
          <div class="review-card bg-white rounded-2xl overflow-hidden">
            <div class="relative">
              <img src="https://picsum.photos/seed/dumbbells2024/600/360" alt="Dumbbells" class="w-full h-48 object-cover">
              <div class="absolute top-3 left-3 verifyd-badge text-white px-3 py-1.5 rounded-lg flex items-center gap-2">
                <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                <span class="font-bold text-xs relative z-10">Verifyd Score 8.9</span>
              </div>
              <span class="absolute top-3 right-3 bg-white/90 backdrop-blur-sm text-navy text-[10px] font-bold px-2.5 py-1 rounded-full uppercase tracking-wider">Fitness</span>
            </div>
            <div class="p-5">
              <div class="flex items-center gap-1 mb-2">
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <span class="text-gray-400 text-xs ml-1">(4.7/5)</span>
              </div>
              <h3 class="font-heading font-700 text-navy text-lg mb-2 leading-snug">Best Adjustable Dumbbells for Home Gym in Pakistan</h3>
              <p class="text-gray-500 text-sm leading-relaxed mb-4">Tested for 6 weeks — weight accuracy, grip comfort, durability, and noise level during drops...</p>
              <div class="flex items-center justify-between">
                <span class="text-gray-400 text-xs">Nov 28, 2024</span>
                <a href="#" onclick="navigateTo('reviews'); return false;" class="inline-flex items-center gap-1 text-accent hover:text-accent-dark font-semibold text-sm transition-colors">
                  Read Review
                  <i data-lucide="chevron-right" class="w-4 h-4"></i>
                </a>
              </div>
              <p class="affiliate-tag text-amber-600 bg-amber-50 px-2 py-1 rounded mt-3 inline-block">Affiliate Link Disclosure</p>
            </div>
          </div>
          <!-- Card 5 -->
          <div class="review-card bg-white rounded-2xl overflow-hidden">
            <div class="relative">
              <img src="https://picsum.photos/seed/powerbankpk/600/360" alt="Power Bank" class="w-full h-48 object-cover">
              <div class="absolute top-3 left-3 verifyd-badge text-white px-3 py-1.5 rounded-lg flex items-center gap-2">
                <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                <span class="font-bold text-xs relative z-10">Verifyd Score 8.2</span>
              </div>
              <span class="absolute top-3 right-3 bg-white/90 backdrop-blur-sm text-navy text-[10px] font-bold px-2.5 py-1 rounded-full uppercase tracking-wider">Tech</span>
            </div>
            <div class="p-5">
              <div class="flex items-center gap-1 mb-2">
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-empty fill-current"></i>
                <span class="text-gray-400 text-xs ml-1">(4.1/5)</span>
              </div>
              <h3 class="font-heading font-700 text-navy text-lg mb-2 leading-snug">Best 20000mAh Power Banks That Don't Lie About Capacity</h3>
              <p class="text-gray-500 text-sm leading-relaxed mb-4">Most power banks in Pakistan claim 20000mAh but deliver 60% of that. We measured actual output...</p>
              <div class="flex items-center justify-between">
                <span class="text-gray-400 text-xs">Nov 20, 2024</span>
                <a href="#" onclick="navigateTo('reviews'); return false;" class="inline-flex items-center gap-1 text-accent hover:text-accent-dark font-semibold text-sm transition-colors">
                  Read Review
                  <i data-lucide="chevron-right" class="w-4 h-4"></i>
                </a>
              </div>
              <p class="affiliate-tag text-amber-600 bg-amber-50 px-2 py-1 rounded mt-3 inline-block">Affiliate Link Disclosure</p>
            </div>
          </div>
          <!-- Card 6 -->
          <div class="review-card bg-white rounded-2xl overflow-hidden">
            <div class="relative">
              <img src="https://picsum.photos/seed/moisturizerpk/600/360" alt="Moisturizer" class="w-full h-48 object-cover">
              <div class="absolute top-3 left-3 verifyd-badge text-white px-3 py-1.5 rounded-lg flex items-center gap-2">
                <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                <span class="font-bold text-xs relative z-10">Verifyd Score 8.7</span>
              </div>
              <span class="absolute top-3 right-3 bg-white/90 backdrop-blur-sm text-navy text-[10px] font-bold px-2.5 py-1 rounded-full uppercase tracking-wider">Skincare</span>
            </div>
            <div class="p-5">
              <div class="flex items-center gap-1 mb-2">
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
                <span class="text-gray-400 text-xs ml-1">(4.5/5)</span>
              </div>
              <h3 class="font-heading font-700 text-navy text-lg mb-2 leading-snug">Winter Moisturizers That Actually Work in Pakistani Climate</h3>
              <p class="text-gray-500 text-sm leading-relaxed mb-4">Tested in both Karachi's humidity and Islamabad's dry winter. 48-hour hydration tests included...</p>
              <div class="flex items-center justify-between">
                <span class="text-gray-400 text-xs">Nov 15, 2024</span>
                <a href="#" onclick="navigateTo('reviews'); return false;" class="inline-flex items-center gap-1 text-accent hover:text-accent-dark font-semibold text-sm transition-colors">
                  Read Review
                  <i data-lucide="chevron-right" class="w-4 h-4"></i>
                </a>
              </div>
              <p class="affiliate-tag text-amber-600 bg-amber-50 px-2 py-1 rounded mt-3 inline-block">Affiliate Link Disclosure</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Trust Badges -->
    <section class="py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 sm:grid-cols-3 gap-8">
          <div class="trust-icon text-center p-8 rounded-2xl bg-surface border border-gray-100">
            <div class="w-16 h-16 bg-accent/10 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <i data-lucide="flask-conical" class="w-8 h-8 text-accent"></i>
            </div>
            <p class="font-heading font-800 text-3xl text-navy mb-1">100+</p>
            <p class="text-gray-500 font-medium">Products Tested</p>
          </div>
          <div class="trust-icon text-center p-8 rounded-2xl bg-surface border border-gray-100" style="animation-delay:1s;">
            <div class="w-16 h-16 bg-accent/10 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <i data-lucide="users" class="w-8 h-8 text-accent"></i>
            </div>
            <p class="font-heading font-800 text-3xl text-navy mb-1">50,000+</p>
            <p class="text-gray-500 font-medium">Users Trust Us</p>
          </div>
          <div class="trust-icon text-center p-8 rounded-2xl bg-surface border border-gray-100" style="animation-delay:2s;">
            <div class="w-16 h-16 bg-accent/10 rounded-2xl flex items-center justify-center mx-auto mb-4">
              <i data-lucide="shield-check" class="w-8 h-8 text-accent"></i>
            </div>
            <p class="font-heading font-800 text-xl text-navy mb-1">Zero Compromise</p>
            <p class="text-gray-500 font-medium">On Quality & Honesty</p>
          </div>
        </div>
      </div>
    </section>

    <!-- Testimonials -->
    <section class="py-24 bg-surface">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-16">
          <span class="inline-block text-accent font-semibold text-xs tracking-[0.2em] uppercase mb-3">What People Say</span>
          <h2 class="font-heading font-800 text-3xl sm:text-4xl text-navy">Trusted by Real People</h2>
        </div>
        <div class="grid md:grid-cols-3 gap-6">
          <div class="testimonial-card bg-white p-6 rounded-2xl border border-gray-100">
            <div class="flex items-center gap-1 mb-4">
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
            </div>
            <p class="text-gray-600 leading-relaxed mb-6">"I was about to buy a PKR 15,000 air purifier that Verifyd Labs rated 5.2/10. They saved me from a terrible purchase. Their testing is legit — I visited their lab in Lahore myself."</p>
            <div class="flex items-center gap-3">
              <img src="https://picsum.photos/seed/testimonial1/48/48" class="w-12 h-12 rounded-full" alt="">
              <div>
                <p class="font-heading font-700 text-navy text-sm">Ahmed Raza</p>
                <p class="text-gray-400 text-xs">Lahore, Pakistan</p>
              </div>
            </div>
          </div>
          <div class="testimonial-card bg-white p-6 rounded-2xl border border-gray-100">
            <div class="flex items-center gap-1 mb-4">
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
            </div>
            <p class="text-gray-600 leading-relaxed mb-6">"Finally a Pakistani review site that doesn't just copy-paste Amazon reviews. These people actually test products. I bought their recommended sunscreen and it's the best I've used."</p>
            <div class="flex items-center gap-3">
              <img src="https://picsum.photos/seed/testimonial2/48/48" class="w-12 h-12 rounded-full" alt="">
              <div>
                <p class="font-heading font-700 text-navy text-sm">Fatima Khan</p>
                <p class="text-gray-400 text-xs">Karachi, Pakistan</p>
              </div>
            </div>
          </div>
          <div class="testimonial-card bg-white p-6 rounded-2xl border border-gray-100">
            <div class="flex items-center gap-1 mb-4">
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>
              <i data-lucide="star" class="w-4 h-4 star-empty fill-current"></i>
            </div>
            <p class="text-gray-600 leading-relaxed mb-6">"As a gym owner, I needed reliable equipment recommendations. Verifyd Labs tested dumbbells, resistance bands, and mats — their data helped me buy PKR 2 lakhs worth of gear with zero regrets."</p>
            <div class="flex items-center gap-3">
              <img src="https://picsum.photos/seed/testimonial3/48/48" class="w-12 h-12 rounded-full" alt="">
              <div>
                <p class="font-heading font-700 text-navy text-sm">Usman Ali</p>
                <p class="text-gray-400 text-xs">Islamabad, Pakistan</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Newsletter -->
    <section class="py-24 bg-navy relative overflow-hidden">
      <div class="absolute top-0 right-0 w-96 h-96 bg-accent/5 rounded-full blur-3xl"></div>
      <div class="absolute bottom-0 left-0 w-72 h-72 bg-accent/5 rounded-full blur-3xl"></div>
      <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8 text-center relative z-10">
        <div class="inline-flex items-center gap-2 bg-white/5 border border-white/10 rounded-full px-4 py-2 mb-6">
          <i data-lucide="mail" class="w-4 h-4 text-accent"></i>
          <span class="text-gray-400 text-xs font-semibold tracking-wider uppercase">Free Weekly Newsletter</span>
        </div>
        <h2 class="font-heading font-800 text-3xl sm:text-4xl text-white mb-4">Get Weekly Best Products List</h2>
        <p class="text-gray-400 text-lg mb-8">Every Friday, we send our top 5 tested product recommendations. No spam. Unsubscribe anytime.</p>
        <form onsubmit="handleNewsletter(event)" class="flex flex-col sm:flex-row gap-3 max-w-lg mx-auto">
          <div class="newsletter-glow flex-1 relative">
            <input id="newsletterEmail" type="email" required placeholder="Enter your email address" class="w-full bg-white/10 border border-white/15 text-white placeholder-gray-500 rounded-xl px-5 py-4 text-sm focus:outline-none focus:border-accent/50 transition-all">
          </div>
          <button type="submit" class="bg-accent hover:bg-accent-dark text-navy font-heading font-700 px-8 py-4 rounded-xl transition-all hover:shadow-lg hover:shadow-accent/25 text-sm whitespace-nowrap">
            Subscribe Free
          </button>
        </form>
        <p class="text-gray-600 text-xs mt-4">Join 12,000+ subscribers. We respect your privacy.</p>
      </div>
    </section>
  </div>

  <!-- ===================== ABOUT PAGE ===================== -->
  <div id="page-about" class="page">
    <section class="hero-gradient pt-32 pb-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <span class="inline-block text-accent font-semibold text-xs tracking-[0.2em] uppercase mb-3">About Us</span>
        <h1 class="font-heading font-800 text-4xl sm:text-5xl text-white mb-4">The Lab Behind the Reviews</h1>
        <p class="text-gray-400 text-lg max-w-2xl">We're a team of engineers, dermatologists, fitness trainers, and regular consumers who got tired of fake reviews in Pakistan.</p>
      </div>
    </section>
    <section class="py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-2 gap-16 items-center mb-20">
          <div>
            <h2 class="font-heading font-800 text-3xl text-navy mb-6">Why Verifyd Labs Exists</h2>
            <p class="text-gray-600 leading-relaxed mb-4">In Pakistan, 90% of online product reviews are either paid, fake, or copied from international sites. Products available here are often different — different quality, different batch, different experience.</p>
            <p class="text-gray-600 leading-relaxed mb-4">We started Verifyd Labs in 2023 with a simple idea: <strong class="text-navy">test products in Pakistan, for Pakistan.</strong> We buy products from Daraz, Naaptol, local markets, and direct importers — the same way you would.</p>
            <p class="text-gray-600 leading-relaxed">Our lab in Lahore is equipped with testing tools for electronics, skincare pH meters, fitness equipment gauges, and more. Every product goes through at least 20 individual tests before we publish a review.</p>
          </div>
          <div class="relative">
            <img src="https://picsum.photos/seed/aboutlab2024/600/450" alt="Our Lab" class="rounded-2xl shadow-xl w-full object-cover">
            <div class="absolute -bottom-4 -left-4 bg-accent text-navy font-heading font-800 text-lg px-6 py-3 rounded-xl shadow-lg">
              Est. 2023, Lahore
            </div>
          </div>
        </div>
        <div class="mb-20">
          <h2 class="font-heading font-800 text-3xl text-navy mb-10 text-center">Our Testing Standards</h2>
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="bg-surface p-6 rounded-2xl text-center">
              <div class="w-14 h-14 bg-navy rounded-xl flex items-center justify-center mx-auto mb-4">
                <i data-lucide="shopping-bag" class="w-7 h-7 text-accent"></i>
              </div>
              <h3 class="font-heading font-700 text-navy mb-2">Self-Purchased</h3>
              <p class="text-gray-500 text-sm">We buy products ourselves. No free samples from brands.</p>
            </div>
            <div class="bg-surface p-6 rounded-2xl text-center">
              <div class="w-14 h-14 bg-navy rounded-xl flex items-center justify-center mx-auto mb-4">
                <i data-lucide="ruler" class="w-7 h-7 text-accent"></i>
              </div>
              <h3 class="font-heading font-700 text-navy mb-2">20+ Tests Each</h3>
              <p class="text-gray-500 text-sm">Every product goes through minimum 20 standardized tests.</p>
            </div>
            <div class="bg-surface p-6 rounded-2xl text-center">
              <div class="w-14 h-14 bg-navy rounded-xl flex items-center justify-center mx-auto mb-4">
                <i data-lucide="scale-3d" class="w-7 h-7 text-accent"></i>
              </div>
              <h3 class="font-heading font-700 text-navy mb-2">Data-Driven</h3>
              <p class="text-gray-500 text-sm">Scores are calculated from data, not opinions. Same formula every time.</p>
            </div>
            <div class="bg-surface p-6 rounded-2xl text-center">
              <div class="w-14 h-14 bg-navy rounded-xl flex items-center justify-center mx-auto mb-4">
                <i data-lucide="refresh-cw" class="w-7 h-7 text-accent"></i>
              </div>
              <h3 class="font-heading font-700 text-navy mb-2">Updated Quarterly</h3>
              <p class="text-gray-500 text-sm">We re-test top picks every 3 months to ensure accuracy.</p>
            </div>
          </div>
        </div>
        <div>
          <h2 class="font-heading font-800 text-3xl text-navy mb-10 text-center">Meet the Team</h2>
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
            <div class="text-center">
              <img src="https://picsum.photos/seed/team1vl/200/200" class="w-28 h-28 rounded-full mx-auto mb-4 object-cover border-4 border-surface" alt="">
              <h4 class="font-heading font-700 text-navy">Hassan Mahmood</h4>
              <p class="text-accent text-sm font-medium">Founder & Lead Tester</p>
              <p class="text-gray-400 text-xs mt-1">Former Quality Engineer at Siemens</p>
            </div>
            <div class="text-center">
              <img src="https://picsum.photos/seed/team2vl/200/200" class="w-28 h-28 rounded-full mx-auto mb-4 object-cover border-4 border-surface" alt="">
              <h4 class="font-heading font-700 text-navy">Dr. Ayesha Siddiqui</h4>
              <p class="text-accent text-sm font-medium">Skincare Testing Head</p>
              <p class="text-gray-400 text-xs mt-1">Registered Dermatologist</p>
            </div>
            <div class="text-center">
              <img src="https://picsum.photos/seed/team3vl/200/200" class="w-28 h-28 rounded-full mx-auto mb-4 object-cover border-4 border-surface" alt="">
              <h4 class="font-heading font-700 text-navy">Bilal Ahmed</h4>
              <p class="text-accent text-sm font-medium">Tech & Electronics Lead</p>
              <p class="text-gray-400 text-xs mt-1">10+ years in consumer electronics</p>
            </div>
            <div class="text-center">
              <img src="https://picsum.photos/seed/team4vl/200/200" class="w-28 h-28 rounded-full mx-auto mb-4 object-cover border-4 border-surface" alt="">
              <h4 class="font-heading font-700 text-navy">Sana Fatima</h4>
              <p class="text-accent text-sm font-medium">Content & Research</p>
              <p class="text-gray-400 text-xs mt-1">Data journalist, 5 years experience</p>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>

  <!-- ===================== REVIEWS PAGE ===================== -->
  <div id="page-reviews" class="page">
    <section class="hero-gradient pt-32 pb-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <span class="inline-block text-accent font-semibold text-xs tracking-[0.2em] uppercase mb-3">All Reviews</span>
        <h1 class="font-heading font-800 text-4xl sm:text-5xl text-white mb-4">Product Reviews & Tests</h1>
        <p class="text-gray-400 text-lg max-w-2xl">Every product below has been physically tested in our Lahore lab. No opinions — just data.</p>
      </div>
    </section>
    <section class="py-12 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <!-- Filters -->
        <div class="flex flex-wrap gap-3 mb-10">
          <button onclick="filterReviews('all')" class="review-filter active px-5 py-2.5 rounded-xl text-sm font-semibold transition-all bg-navy text-white" data-filter="all">All</button>
          <button onclick="filterReviews('tech')" class="review-filter px-5 py-2.5 rounded-xl text-sm font-semibold transition-all bg-surface text-gray-600 hover:bg-navy hover:text-white" data-filter="tech">Tech</button>
          <button onclick="filterReviews('skincare')" class="review-filter px-5 py-2.5 rounded-xl text-sm font-semibold transition-all bg-surface text-gray-600 hover:bg-navy hover:text-white" data-filter="skincare">Skincare</button>
          <button onclick="filterReviews('home')" class="review-filter px-5 py-2.5 rounded-xl text-sm font-semibold transition-all bg-surface text-gray-600 hover:bg-navy hover:text-white" data-filter="home">Home</button>
          <button onclick="filterReviews('fitness')" class="review-filter px-5 py-2.5 rounded-xl text-sm font-semibold transition-all bg-surface text-gray-600 hover:bg-navy hover:text-white" data-filter="fitness">Fitness</button>
        </div>
        <!-- Review Grid -->
        <div id="reviewGrid" class="grid sm:grid-cols-2 lg:grid-cols-3 gap-6">
        </div>
      </div>
    </section>
  </div>

  <!-- ===================== CATEGORIES PAGE ===================== -->
  <div id="page-categories" class="page">
    <section class="hero-gradient pt-32 pb-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <span class="inline-block text-accent font-semibold text-xs tracking-[0.2em] uppercase mb-3">Browse by Category</span>
        <h1 class="font-heading font-800 text-4xl sm:text-5xl text-white mb-4">Product Categories</h1>
        <p class="text-gray-400 text-lg max-w-2xl">We test products across 4 major categories. Click to explore reviewed products in each.</p>
      </div>
    </section>
    <section class="py-16 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid md:grid-cols-2 gap-8">
          <!-- Tech -->
          <div class="category-card rounded-2xl h-80 cursor-pointer" onclick="navigateTo('reviews')">
            <img src="https://picsum.photos/seed/techcategory2024/800/500" alt="Tech" class="absolute inset-0 w-full h-full object-cover">
            <div class="absolute inset-0 z-10 flex flex-col justify-end p-8">
              <div class="inline-flex items-center gap-2 bg-accent/20 backdrop-blur-sm border border-accent/30 rounded-full px-3 py-1 w-fit mb-3">
                <i data-lucide="cpu" class="w-3.5 h-3.5 text-accent"></i>
                <span class="text-accent text-xs font-bold uppercase tracking-wider">28 Reviews</span>
              </div>
              <h3 class="font-heading font-800 text-3xl text-white mb-2">Tech & Electronics</h3>
              <p class="text-gray-300 text-sm max-w-md">Earbuds, power banks, chargers, phones, laptops, monitors, and more. Tested for real Pakistani conditions.</p>
            </div>
          </div>
          <!-- Skincare -->
          <div class="category-card rounded-2xl h-80 cursor-pointer" onclick="navigateTo('reviews')">
            <img src="https://picsum.photos/seed/skincat2024/800/500" alt="Skincare" class="absolute inset-0 w-full h-full object-cover">
            <div class="absolute inset-0 z-10 flex flex-col justify-end p-8">
              <div class="inline-flex items-center gap-2 bg-accent/20 backdrop-blur-sm border border-accent/30 rounded-full px-3 py-1 w-fit mb-3">
                <i data-lucide="droplets" class="w-3.5 h-3.5 text-accent"></i>
                <span class="text-accent text-xs font-bold uppercase tracking-wider">24 Reviews</span>
              </div>
              <h3 class="font-heading font-800 text-3xl text-white mb-2">Skincare & Beauty</h3>
              <p class="text-gray-300 text-sm max-w-md">Serums, moisturizers, sunscreens, cleansers. pH tested and dermatologist-reviewed.</p>
            </div>
          </div>
          <!-- Home -->
          <div class="category-card rounded-2xl h-80 cursor-pointer" onclick="navigateTo('reviews')">
            <img src="https://picsum.photos/seed/homecat2024/800/500" alt="Home" class="absolute inset-0 w-full h-full object-cover">
            <div class="absolute inset-0 z-10 flex flex-col justify-end p-8">
              <div class="inline-flex items-center gap-2 bg-accent/20 backdrop-blur-sm border border-accent/30 rounded-full px-3 py-1 w-fit mb-3">
                <i data-lucide="home" class="w-3.5 h-3.5 text-accent"></i>
                <span class="text-accent text-xs font-bold uppercase tracking-wider">22 Reviews</span>
              </div>
              <h3 class="font-heading font-800 text-3xl text-white mb-2">Home & Kitchen</h3>
              <p class="text-gray-300 text-sm max-w-md">Air purifiers, blenders, irons, geysers, and everyday home essentials for Pakistani homes.</p>
            </div>
          </div>
          <!-- Fitness -->
          <div class="category-card rounded-2xl h-80 cursor-pointer" onclick="navigateTo('reviews')">
            <img src="https://picsum.photos/seed/fitcat2024/800/500" alt="Fitness" class="absolute inset-0 w-full h-full object-cover">
            <div class="absolute inset-0 z-10 flex flex-col justify-end p-8">
              <div class="inline-flex items-center gap-2 bg-accent/20 backdrop-blur-sm border border-accent/30 rounded-full px-3 py-1 w-fit mb-3">
                <i data-lucide="dumbbell" class="w-3.5 h-3.5 text-accent"></i>
                <span class="text-accent text-xs font-bold uppercase tracking-wider">18 Reviews</span>
              </div>
              <h3 class="font-heading font-800 text-3xl text-white mb-2">Fitness & Sports</h3>
              <p class="text-gray-300 text-sm max-w-md">Dumbbells, resistance bands, yoga mats, supplements. Tested by certified fitness trainers.</p>
            </div>
          </div>
        </div>
        <!-- Category Stats -->
        <div class="mt-16 bg-surface rounded-2xl p-8 lg:p-12">
          <h3 class="font-heading font-700 text-xl text-navy mb-8 text-center">Category Breakdown</h3>
          <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-8">
            <div>
              <div class="flex justify-between text-sm mb-2"><span class="font-medium text-navy">Tech</span><span class="text-gray-400">28 products</span></div>
              <div class="h-3 bg-gray-200 rounded-full overflow-hidden"><div class="h-full bg-navy rounded-full" style="width:32%"></div></div>
            </div>
            <div>
              <div class="flex justify-between text-sm mb-2"><span class="font-medium text-navy">Skincare</span><span class="text-gray-400">24 products</span></div>
              <div class="h-3 bg-gray-200 rounded-full overflow-hidden"><div class="h-full bg-accent rounded-full" style="width:27%"></div></div>
            </div>
            <div>
              <div class="flex justify-between text-sm mb-2"><span class="font-medium text-navy">Home</span><span class="text-gray-400">22 products</span></div>
              <div class="h-3 bg-gray-200 rounded-full overflow-hidden"><div class="h-full bg-navy-lighter rounded-full" style="width:25%"></div></div>
            </div>
            <div>
              <div class="flex justify-between text-sm mb-2"><span class="font-medium text-navy">Fitness</span><span class="text-gray-400">18 products</span></div>
              <div class="h-3 bg-gray-200 rounded-full overflow-hidden"><div class="h-full bg-accent-dark rounded-full" style="width:20%"></div></div>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>

  <!-- ===================== CONTACT PAGE ===================== -->
  <div id="page-contact" class="page">
    <section class="hero-gradient pt-32 pb-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <span class="inline-block text-accent font-semibold text-xs tracking-[0.2em] uppercase mb-3">Get in Touch</span>
        <h1 class="font-heading font-800 text-4xl sm:text-5xl text-white mb-4">Contact Us</h1>
        <p class="text-gray-400 text-lg max-w-2xl">Want us to test a product? Have feedback? Or want to collaborate? We'd love to hear from you.</p>
      </div>
    </section>
    <section class="py-20 bg-white">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid lg:grid-cols-5 gap-12">
          <!-- Contact Info -->
          <div class="lg:col-span-2">
            <div class="space-y-8">
              <div class="flex items-start gap-4">
                <div class="w-12 h-12 bg-accent/10 rounded-xl flex items-center justify-center flex-shrink-0">
                  <i data-lucide="map-pin" class="w-5 h-5 text-accent"></i>
                </div>
                <div>
                  <h4 class="font-heading font-700 text-navy mb-1">Lab Address</h4>
                  <p class="text-gray-500 text-sm">Office #12, 2nd Floor, Gulberg III,<br>Lahore, Punjab 54000, Pakistan</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <div class="w-12 h-12 bg-accent/10 rounded-xl flex items-center justify-center flex-shrink-0">
                  <i data-lucide="mail" class="w-5 h-5 text-accent"></i>
                </div>
                <div>
                  <h4 class="font-heading font-700 text-navy mb-1">Email</h4>
                  <p class="text-gray-500 text-sm">contact@verifydlabs.com</p>
                  <p class="text-gray-500 text-sm">press@verifydlabs.com</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <div class="w-12 h-12 bg-accent/10 rounded-xl flex items-center justify-center flex-shrink-0">
                  <i data-lucide="phone" class="w-5 h-5 text-accent"></i>
                </div>
                <div>
                  <h4 class="font-heading font-700 text-navy mb-1">Phone / WhatsApp</h4>
                  <p class="text-gray-500 text-sm">+92 300 1234567</p>
                  <p class="text-gray-400 text-xs">Mon-Sat, 10am - 6pm PKT</p>
                </div>
              </div>
              <div class="flex items-start gap-4">
                <div class="w-12 h-12 bg-accent/10 rounded-xl flex items-center justify-center flex-shrink-0">
                  <i data-lucide="clock" class="w-5 h-5 text-accent"></i>
                </div>
                <div>
                  <h4 class="font-heading font-700 text-navy mb-1">Response Time</h4>
                  <p class="text-gray-500 text-sm">We reply within 24 hours on business days.</p>
                </div>
              </div>
            </div>
          </div>
          <!-- Contact Form -->
          <div class="lg:col-span-3">
            <form onsubmit="handleContact(event)" class="bg-surface rounded-2xl p-8">
              <div class="grid sm:grid-cols-2 gap-5 mb-5">
                <div>
                  <label class="block text-navy font-semibold text-sm mb-2">Full Name *</label>
                  <input type="text" required placeholder="Your name" class="w-full bg-white border border-gray-200 rounded-xl px-4 py-3.5 text-sm focus:outline-none focus:border-accent/50 focus:ring-2 focus:ring-accent/10 transition-all">
                </div>
                <div>
                  <label class="block text-navy font-semibold text-sm mb-2">Email *</label>
                  <input type="email" required placeholder="your@email.com" class="w-full bg-white border border-gray-200 rounded-xl px-4 py-3.5 text-sm focus:outline-none focus:border-accent/50 focus:ring-2 focus:ring-accent/10 transition-all">
                </div>
              </div>
              <div class="mb-5">
                <label class="block text-navy font-semibold text-sm mb-2">Subject *</label>
                <select required class="w-full bg-white border border-gray-200 rounded-xl px-4 py-3.5 text-sm focus:outline-none focus:border-accent/50 focus:ring-2 focus:ring-accent/10 transition-all text-gray-600">
                  <option value="">Select a subject</option>
                  <option>Request a Product Test</option>
                  <option>Report an Issue with a Review</option>
                  <option>Brand Collaboration</option>
                  <option>Press / Media Inquiry</option>
                  <option>General Feedback</option>
                  <option>Other</option>
                </select>
              </div>
              <div class="mb-6">
                <label class="block text-navy font-semibold text-sm mb-2">Message *</label>
                <textarea required rows="5" placeholder="Tell us what's on your mind..." class="w-full bg-white border border-gray-200 rounded-xl px-4 py-3.5 text-sm focus:outline-none focus:border-accent/50 focus:ring-2 focus:ring-accent/10 transition-all resize-none"></textarea>
              </div>
              <button type="submit" class="w-full sm:w-auto bg-navy hover:bg-navy-light text-white font-heading font-700 px-10 py-4 rounded-xl transition-all hover:shadow-lg text-sm">
                Send Message
              </button>
            </form>
          </div>
        </div>
      </div>
    </section>
  </div>

  <!-- ===================== DISCLOSURE PAGE ===================== -->
  <div id="page-disclosure" class="page">
    <section class="hero-gradient pt-32 pb-20">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <span class="inline-block text-accent font-semibold text-xs tracking-[0.2em] uppercase mb-3">Transparency</span>
        <h1 class="font-heading font-800 text-4xl sm:text-5xl text-white mb-4">Affiliate Disclosure</h1>
        <p class="text-gray-400 text-lg max-w-2xl">Honesty is our core value. Here's exactly how we make money.</p>
      </div>
    </section>
    <section class="py-20 bg-white">
      <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="prose prose-lg max-w-none">
          <div class="bg-amber-50 border border-amber-200 rounded-2xl p-6 mb-10">
            <div class="flex items-start gap-3">
              <i data-lucide="alert-triangle" class="w-5 h-5 text-amber-600 flex-shrink-0 mt-0.5"></i>
              <p class="text-amber-800 text-sm leading-relaxed"><strong>Summary:</strong> Some links on Verifyd Labs are affiliate links. If you buy through them, we earn a small commission at no extra cost to you. This never affects our reviews or scores.</p>
            </div>
          </div>

          <h2 class="font-heading font-800 text-2xl text-navy mb-4">What Are Affiliate Links?</h2>
          <p class="text-gray-600 leading-relaxed mb-8">When we link to a product on Daraz, Amazon, or any other store, some of those links are "affiliate links." This means if you click the link and make a purchase, the store pays us a small percentage of the sale. This is how most review sites — including Wirecutter, CNET, and NDTV Gadgets — operate.</p>

          <h2 class="font-heading font-800 text-2xl text-navy mb-4">Does This Affect Our Reviews?</h2>
          <p class="text-gray-600 leading-relaxed mb-4"><strong class="text-navy">No. Absolutely not.</strong> Here's our guarantee:</p>
          <ul class="space-y-3 mb-8">
            <li class="flex items-start gap-3">
              <i data-lucide="check-circle-2" class="w-5 h-5 text-green-600 flex-shrink-0 mt-0.5"></i>
              <span class="text-gray-600">We decide what to test and what score to give <strong>before</strong> any affiliate relationship exists.</span>
            </li>
            <li class="flex items-start gap-3">
              <i data-lucide="check-circle-2" class="w-5 h-5 text-green-600 flex-shrink-0 mt-0.5"></i>
              <span class="text-gray-600">We have given low scores (below 5/10) to products with affiliate links. We've also given high scores to products with no affiliate program.</span>
            </li>
            <li class="flex items-start gap-3">
              <i data-lucide="check-circle-2" class="w-5 h-5 text-green-600 flex-shrink-0 mt-0.5"></i>
              <span class="text-gray-600">We buy all test products with our own money. No brand sends us free products.</span>
            </li>
            <li class="flex items-start gap-3">
              <i data-lucide="check-circle-2" class="w-5 h-5 text-green-600 flex-shrink-0 mt-0.5"></i>
              <span class="text-gray-600">Our scoring formula is published and the same for every product category.</span>
            </li>
          </ul>

          <h2 class="font-heading font-800 text-2xl text-navy mb-4">How We Label Affiliate Links</h2>
          <p class="text-gray-600 leading-relaxed mb-8">Every product review page on Verifyd Labs contains a clear disclosure notice. You'll see a yellow badge that says <span class="bg-amber-100 text-amber-700 px-2 py-0.5 rounded text-xs font-bold">Affiliate Link Disclosure</span> near buy links. We also include this notice in our weekly newsletter.</p>

          <h2 class="font-heading font-800 text-2xl text-navy mb-4">Who Pays Us?</h2>
          <p class="text-gray-600 leading-relaxed mb-4">Our revenue comes from two sources:</p>
          <ol class="space-y-3 mb-8 list-decimal list-inside">
            <li class="text-gray-600"><strong class="text-navy">Affiliate Commissions:</strong> When you buy through our links (at no extra cost to you).</li>
            <li class="text-gray-600"><strong class="text-navy">Sponsored Content (Clearly Labeled):</strong> Occasionally, a brand may sponsor a category page. This is always clearly marked as "Sponsored" and never affects our editorial reviews.</li>
          </ol>

          <h2 class="font-heading font-800 text-2xl text-navy mb-4">Our Editorial Independence Policy</h2>
          <p class="text-gray-600 leading-relaxed mb-4">Verifyd Labs' editorial team operates independently from the business team. No brand, advertiser, or affiliate partner has any input into:</p>
          <ul class="space-y-2 mb-8">
            <li class="flex items-start gap-2 text-gray-600"><span class="text-accent mt-1">•</span>Which products we test</li>
            <li class="flex items-start gap-2 text-gray-600"><span class="text-accent mt-1">•</span>How we test them</li>
            <li class="flex items-start gap-2 text-gray-600"><span class="text-accent mt-1">•</span>What scores we give</li>
            <li class="flex items-start gap-2 text-gray-600"><span class="text-accent mt-1">•</span>Whether we publish a review at all</li>
          </ul>

          <div class="bg-surface rounded-2xl p-6 mt-10 border border-gray-100">
            <p class="text-gray-500 text-sm leading-relaxed"><strong class="text-navy">Last Updated:</strong> December 15, 2024<br><strong class="text-navy">Questions?</strong> Email us at <a href="mailto:contact@verifydlabs.com" class="text-accent hover:underline">contact@verifydlabs.com</a></p>
          </div>
        </div>
      </div>
    </section>
  </div>

  <!-- ===================== FOOTER ===================== -->
  <footer class="bg-navy pt-16 pb-8">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-10 mb-12">
        <!-- Brand -->
        <div class="sm:col-span-2 lg:col-span-1">
          <a href="#" onclick="navigateTo('home'); return false;" class="flex items-center gap-2 mb-4">
            <svg width="30" height="30" viewBox="0 0 36 36" fill="none">
              <path d="M4 18L14 8L18 12L8 22L4 18Z" fill="#00D9FF"/>
              <path d="M14 8L18 4L22 8L18 12L14 8Z" fill="#00D9FF" opacity="0.7"/>
              <path d="M18 12L32 12L32 16L18 16L18 12Z" fill="#00D9FF" opacity="0.5"/>
              <rect x="2" y="2" width="32" height="32" rx="8" stroke="#00D9FF" stroke-width="2" fill="none" opacity="0.3"/>
            </svg>
            <div>
              <span class="font-heading font-800 text-white text-sm">VERIFYD</span>
              <span class="font-heading font-500 text-accent text-sm ml-1">LABS</span>
            </div>
          </a>
          <p class="text-gray-500 text-sm leading-relaxed mb-6">Pakistan's first independent product testing lab. We test so you don't waste money.</p>
          <div class="flex items-center gap-3">
            <a href="#" class="w-10 h-10 bg-white/5 hover:bg-accent/20 border border-white/10 rounded-lg flex items-center justify-center transition-all group">
              <i data-lucide="instagram" class="w-4 h-4 text-gray-400 group-hover:text-accent transition-colors"></i>
            </a>
            <a href="#" class="w-10 h-10 bg-white/5 hover:bg-accent/20 border border-white/10 rounded-lg flex items-center justify-center transition-all group">
              <i data-lucide="youtube" class="w-4 h-4 text-gray-400 group-hover:text-accent transition-colors"></i>
            </a>
            <a href="#" class="w-10 h-10 bg-white/5 hover:bg-accent/20 border border-white/10 rounded-lg flex items-center justify-center transition-all group">
              <i data-lucide="twitter" class="w-4 h-4 text-gray-400 group-hover:text-accent transition-colors"></i>
            </a>
            <a href="#" class="w-10 h-10 bg-white/5 hover:bg-accent/20 border border-white/10 rounded-lg flex items-center justify-center transition-all group">
              <i data-lucide="facebook" class="w-4 h-4 text-gray-400 group-hover:text-accent transition-colors"></i>
            </a>
          </div>
        </div>
        <!-- Quick Links -->
        <div>
          <h4 class="font-heading font-700 text-white text-sm mb-4">Quick Links</h4>
          <ul class="space-y-3">
            <li><a href="#" onclick="navigateTo('home'); return false;" class="text-gray-500 hover:text-accent text-sm transition-colors">Home</a></li>
            <li><a href="#" onclick="navigateTo('about'); return false;" class="text-gray-500 hover:text-accent text-sm transition-colors">About Us</a></li>
            <li><a href="#" onclick="navigateTo('reviews'); return false;" class="text-gray-500 hover:text-accent text-sm transition-colors">All Reviews</a></li>
            <li><a href="#" onclick="navigateTo('categories'); return false;" class="text-gray-500 hover:text-accent text-sm transition-colors">Categories</a></li>
            <li><a href="#" onclick="navigateTo('contact'); return false;" class="text-gray-500 hover:text-accent text-sm transition-colors">Contact</a></li>
          </ul>
        </div>
        <!-- Categories -->
        <div>
          <h4 class="font-heading font-700 text-white text-sm mb-4">Categories</h4>
          <ul class="space-y-3">
            <li><a href="#" onclick="navigateTo('reviews'); return false;" class="text-gray-500 hover:text-accent text-sm transition-colors">Tech & Electronics</a></li>
            <li><a href="#" onclick="navigateTo('reviews'); return false;" class="text-gray-500 hover:text-accent text-sm transition-colors">Skincare & Beauty</a></li>
            <li><a href="#" onclick="navigateTo('reviews'); return false;" class="text-gray-500 hover:text-accent text-sm transition-colors">Home & Kitchen</a></li>
            <li><a href="#" onclick="navigateTo('reviews'); return false;" class="text-gray-500 hover:text-accent text-sm transition-colors">Fitness & Sports</a></li>
          </ul>
        </div>
        <!-- Legal -->
        <div>
          <h4 class="font-heading font-700 text-white text-sm mb-4">Legal</h4>
          <ul class="space-y-3">
            <li><a href="#" onclick="navigateTo('disclosure'); return false;" class="text-gray-500 hover:text-accent text-sm transition-colors">Affiliate Disclosure</a></li>
            <li><a href="#" class="text-gray-500 hover:text-accent text-sm transition-colors">Privacy Policy</a></li>
            <li><a href="#" class="text-gray-500 hover:text-accent text-sm transition-colors">Terms of Service</a></li>
            <li><a href="#" class="text-gray-500 hover:text-accent text-sm transition-colors">Cookie Policy</a></li>
          </ul>
        </div>
      </div>
      <div class="border-t border-white/10 pt-8 flex flex-col sm:flex-row items-center justify-between gap-4">
        <p class="text-gray-600 text-xs">© 2024 Verifyd Labs. All rights reserved. Made with honesty in Lahore, Pakistan.</p>
        <p class="text-gray-700 text-xs">Some links on this site are affiliate links. <a href="#" onclick="navigateTo('disclosure'); return false;" class="text-accent hover:underline">Learn more</a>.</p>
      </div>
    </div>
  </footer>

  <!-- Toast Notification -->
  <div id="toast" class="toast"></div>

  <script>
    // ==================== DATA ====================
    const allReviews = [
      { id: 1, title: "Best Wireless Earbuds Under PKR 5,000 in 2024", category: "tech", score: 8.5, stars: 4.2, date: "Dec 15, 2024", img: "earbuds2024", excerpt: "We tested 15 earbuds over 3 weeks. Here's which ones actually deliver good sound and battery life..." },
      { id: 2, title: "Top 5 Vitamin C Serums Available in Pakistan", category: "skincare", score: 9.1, stars: 4.8, date: "Dec 10, 2024", img: "skincare serum", excerpt: "Real results after 30 days of testing. We checked pH levels, absorption rate, and actual vitamin C concentration..." },
      { id: 3, title: "Do Air Purifiers Actually Work in Lahore's Smog?", category: "home", score: 7.8, stars: 3.9, date: "Dec 5, 2024", img: "airpurifier2024", excerpt: "We tested 8 air purifiers during Lahore's worst smog season. Measured AQI before and after..." },
      { id: 4, title: "Best Adjustable Dumbbells for Home Gym in Pakistan", category: "fitness", score: 8.9, stars: 4.7, date: "Nov 28, 2024", img: "dumbbells2024", excerpt: "Tested for 6 weeks — weight accuracy, grip comfort, durability, and noise level during drops..." },
      { id: 5, title: "Best 20000mAh Power Banks That Don't Lie About Capacity", category: "tech", score: 8.2, stars: 4.1, date: "Nov 20, 2024", img: "powerbankpk", excerpt: "Most power banks in Pakistan claim 20000mAh but deliver 60% of that. We measured actual output..." },
      { id: 6, title: "Winter Moisturizers That Actually Work in Pakistani Climate", category: "skincare", score: 8.7, stars: 4.5, date: "Nov 15, 2024", img: "moisturizerpk", excerpt: "Tested in both Karachi's humidity and Islamabad's dry winter. 48-hour hydration tests included..." },
      { id: 7, title: "Best Budget Smartphones Under PKR 40,000 (Dec 2024)", category: "tech", score: 8.0, stars: 4.0, date: "Nov 8, 2024", img: "smartphonepk2024", excerpt: "6 phones tested for display quality, battery, camera, and performance over 2 weeks of daily use..." },
      { id: 8, title: "Best Sunscreens for Pakistani Skin — Dermatologist Tested", category: "skincare", score: 9.3, stars: 4.9, date: "Nov 1, 2024", img: "sunscreenpk", excerpt: "Tested SPF accuracy with UV meter, white cast visibility on brown skin, and 8-hour wear tests..." },
      { id: 9, title: "Best Water Dispensers for Pakistani Homes & Offices", category: "home", score: 7.5, stars: 3.8, date: "Oct 25, 2024", img: "waterdispenser", excerpt: "Tested cooling speed, energy consumption, noise level, and build quality over 4 weeks..." },
      { id: 10, title: "Resistance Bands That Don't Snap After 2 Weeks", category: "fitness", score: 8.4, stars: 4.3, date: "Oct 18, 2024", img: "resistancebands", excerpt: "We stretched 10 brands 5000 times each. Measured actual resistance vs claimed resistance..." },
      { id: 11, title: "Best USB-C Hubs & Dongles for Laptop Users in Pakistan", category: "tech", score: 7.9, stars: 3.9, date: "Oct 10, 2024", img: "usbchub2024", excerpt: "Tested data transfer speed, 4K output, charging passthrough, and heat generation under load..." },
      { id: 12, title: "Best Yoga Mats Available on Daraz Pakistan", category: "fitness", score: 8.1, stars: 4.2, date: "Oct 5, 2024", img: "yogamatpk", excerpt: "Tested grip on sweat, thickness accuracy, odor after 1 month, and durability with daily use..." },
    ];

    // ==================== NAVIGATION ====================
    function navigateTo(page) {
      // Hide all pages
      document.querySelectorAll('.page').forEach(p => {
        p.classList.remove('active');
      });
      // Show target page
      const target = document.getElementById('page-' + page);
      if (target) {
        target.classList.add('active');
      }
      // Update nav active state
      document.querySelectorAll('.nav-link').forEach(link => {
        link.classList.remove('text-accent', 'bg-white/5');
        link.classList.add('text-gray-300');
        if (link.dataset.page === page) {
          link.classList.add('text-accent', 'bg-white/5');
          link.classList.remove('text-gray-300');
        }
      });
      // Scroll to top
      window.scrollTo({ top: 0, behavior: 'smooth' });

      // If reviews page, render grid
      if (page === 'reviews') {
        renderReviewGrid('all');
      }
    }

    // ==================== MOBILE MENU ====================
    function toggleMobileMenu() {
      const menu = document.getElementById('mobileMenu');
      const overlay = document.getElementById('mobileOverlay');
      menu.classList.toggle('open');
      overlay.classList.toggle('hidden');
      document.body.style.overflow = menu.classList.contains('open') ? 'hidden' : '';
    }

    // ==================== NAVBAR SCROLL ====================
    window.addEventListener('scroll', () => {
      const nav = document.getElementById('navbar');
      if (window.scrollY > 50) {
        nav.classList.add('nav-scrolled');
      } else {
        nav.classList.remove('nav-scrolled');
      }
    });

    // ==================== SEARCH ====================
    function handleSearch(query) {
      const results = document.getElementById('searchResults');
      if (query.length < 2) {
        results.classList.remove('active');
        return;
      }
      const filtered = allReviews.filter(r => 
        r.title.toLowerCase().includes(query.toLowerCase()) ||
        r.category.toLowerCase().includes(query.toLowerCase())
      ).slice(0, 5);

      if (filtered.length === 0) {
        results.innerHTML = '<div class="p-4 text-gray-400 text-sm text-center">No products found</div>';
      } else {
        results.innerHTML = filtered.map(r => `
          <a href="#" onclick="navigateTo('reviews'); closeSearch(); return false;" class="search-result-item flex items-center gap-3 p-3 transition-colors cursor-pointer">
            <img src="https://picsum.photos/seed/${r.img}/60/60" class="w-12 h-12 rounded-lg object-cover flex-shrink-0" alt="">
            <div class="min-w-0">
              <p class="text-navy font-semibold text-sm truncate">${r.title}</p>
              <div class="flex items-center gap-2 mt-0.5">
                <span class="text-accent text-xs font-bold">Score ${r.score}</span>
                <span class="text-gray-300">•</span>
                <span class="text-gray-400 text-xs capitalize">${r.category}</span>
              </div>
            </div>
          </a>
        `).join('');
      }
      results.classList.add('active');
    }

    function closeSearch() {
      document.getElementById('searchResults').classList.remove('active');
    }

    // ==================== REVIEW GRID ====================
    function renderReviewGrid(filter) {
      const grid = document.getElementById('reviewGrid');
      const filtered = filter === 'all' ? allReviews : allReviews.filter(r => r.category === filter);
      
      grid.innerHTML = filtered.map(r => {
        const fullStars = Math.floor(r.stars);
        const halfStar = r.stars % 1 >= 0.5;
        let starsHtml = '';
        for (let i = 0; i < 5; i++) {
          if (i < fullStars) starsHtml += '<i data-lucide="star" class="w-4 h-4 star-filled fill-current"></i>';
          else if (i === fullStars && halfStar) starsHtml += '<i data-lucide="star-half" class="w-4 h-4 star-filled fill-current"></i>';
          else starsHtml += '<i data-lucide="star" class="w-4 h-4 star-empty fill-current"></i>';
        }
        return `
          <div class="review-card bg-white rounded-2xl overflow-hidden" data-category="${r.category}">
            <div class="relative">
              <img src="https://picsum.photos/seed/${r.img}/600/360" alt="${r.title}" class="w-full h-48 object-cover">
              <div class="absolute top-3 left-3 verifyd-badge text-white px-3 py-1.5 rounded-lg flex items-center gap-2">
                <i data-lucide="shield-check" class="w-3.5 h-3.5"></i>
                <span class="font-bold text-xs relative z-10">Verifyd Score ${r.score}</span>
              </div>
              <span class="absolute top-3 right-3 bg-white/90 backdrop-blur-sm text-navy text-[10px] font-bold px-2.5 py-1 rounded-full uppercase tracking-wider">${r.category}</span>
            </div>
            <div class="p-5">
              <div class="flex items-center gap-1 mb-2">
                ${starsHtml}
                <span class="text-gray-400 text-xs ml-1">(${r.stars}/5)</span>
              </div>
              <h3 class="font-heading font-700 text-navy text-lg mb-2 leading-snug">${r.title}</h3>
              <p class="text-gray-500 text-sm leading-relaxed mb-4">${r.excerpt}</p>
              <div class="flex items-center justify-between">
                <span class="text-gray-400 text-xs">${r.date}</span>
                <a href="#" class="inline-flex items-center gap-1 text-accent hover:text-accent-dark font-semibold text-sm transition-colors">
                  Read Review
                  <i data-lucide="chevron-right" class="w-4 h-4"></i>
                </a>
              </div>
              <p class="affiliate-tag text-amber-600 bg-amber-50 px-2 py-1 rounded mt-3 inline-block">Affiliate Link Disclosure</p>
            </div>
          </div>
        `;
      }).join('');

      lucide.createIcons();
    }

    function filterReviews(filter) {
      // Update active filter button
      document.querySelectorAll('.review-filter').forEach(btn => {
        if (btn.dataset.filter === filter) {
          btn.classList.add('bg-navy', 'text-white');
          btn.classList.remove('bg-surface', 'text-gray-600');
        } else {
          btn.classList.remove('bg-navy', 'text-white');
          btn.classList.add('bg-surface', 'text-gray-600');
        }
      });
      renderReviewGrid(filter);
    }

    // ==================== NEWSLETTER ====================
    function handleNewsletter(e) {
      e.preventDefault();
      const email = document.getElementById('newsletterEmail').value;
      if (email) {
        showToast('Successfully subscribed! Check your inbox for confirmation.', 'success');
        document.getElementById('newsletterEmail').value = '';
      }
    }

    // ==================== CONTACT FORM ====================
    function handleContact(e) {
      e.preventDefault();
      showToast('Message sent! We\'ll get back to you within 24 hours.', 'success');
      e.target.reset();
    }

    // ==================== TOAST ====================
    function showToast(message, type) {
      const toast = document.getElementById('toast');
      toast.textContent = message;
      toast.className = `toast toast-${type} show`;
      setTimeout(() => {
        toast.classList.remove('show');
      }, 4000);
    }

    // ==================== INIT ====================
    document.addEventListener('DOMContentLoaded', () => {
      lucide.createIcons();
      // Set home as active nav
      document.querySelector('.nav-link[data-page="home"]')?.classList.add('text-accent', 'bg-white/5');
      document.querySelector('.nav-link[data-page="home"]')?.classList.remove('text-gray-300');
    });
  </script>
</body>
</html>
