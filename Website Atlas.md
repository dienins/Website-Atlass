<!doctype html>
<html lang="id" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Atlas of Diabetic Retinopathy</title>
  <script src="https://cdn.tailwindcss.com/3.4.17"></script>
  <script src="https://cdn.jsdelivr.net/npm/lucide@0.263.0/dist/umd/lucide.min.js"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700;800&amp;family=DM+Sans:wght@300;400;500;600;700&amp;display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            gold: { 50:'#FFFBEB',100:'#FEF3C7',200:'#FDE68A',300:'#FCD34D',400:'#FBBF24',500:'#F59E0B',600:'#D97706',700:'#B45309' },
            cream: '#FFFDF7',
            dark: '#1a1a1a'
          }
        }
      }
    }
  </script>
  <style>
    html, body { height: 100%; margin: 0; }
    * { box-sizing: border-box; }
    .font-display { font-family: 'Playfair Display', Georgia, serif; }
    .font-body { font-family: 'DM Sans', system-ui, sans-serif; }

    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(40px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    @keyframes slideInLeft {
      from { opacity: 0; transform: translateX(-60px); }
      to { opacity: 1; transform: translateX(0); }
    }
    @keyframes slideInRight {
      from { opacity: 0; transform: translateX(60px); }
      to { opacity: 1; transform: translateX(0); }
    }
    @keyframes pulse-glow {
      0%, 100% { box-shadow: 0 0 20px rgba(251, 191, 36, 0.3); }
      50% { box-shadow: 0 0 40px rgba(251, 191, 36, 0.6); }
    }
    @keyframes float {
      0%, 100% { transform: translateY(0px); }
      50% { transform: translateY(-10px); }
    }
    @keyframes draw {
      to { stroke-dashoffset: 0; }
    }

    .anim-fade-up { animation: fadeInUp 0.8s ease-out forwards; opacity: 0; }
    .anim-fade { animation: fadeIn 1s ease-out forwards; opacity: 0; }
    .anim-slide-left { animation: slideInLeft 0.8s ease-out forwards; opacity: 0; }
    .anim-slide-right { animation: slideInRight 0.8s ease-out forwards; opacity: 0; }
    .anim-float { animation: float 4s ease-in-out infinite; }
    .delay-1 { animation-delay: 0.15s; }
    .delay-2 { animation-delay: 0.3s; }
    .delay-3 { animation-delay: 0.45s; }
    .delay-4 { animation-delay: 0.6s; }
    .delay-5 { animation-delay: 0.75s; }

    .obs-hidden { opacity: 0; transform: translateY(40px); transition: all 0.7s cubic-bezier(0.4,0,0.2,1); }
    .obs-visible { opacity: 1; transform: translateY(0); }

    .stage-card {
      transition: all 0.4s cubic-bezier(0.4,0,0.2,1);
      position: relative;
      overflow: hidden;
    }
    .stage-card::before {
      content: '';
      position: absolute;
      top: 0; left: 0; right: 0;
      height: 4px;
      background: linear-gradient(90deg, #FBBF24, #D97706);
      transform: scaleX(0);
      transform-origin: left;
      transition: transform 0.4s ease;
    }
    .stage-card:hover::before { transform: scaleX(1); }
    .stage-card:hover { transform: translateY(-6px); box-shadow: 0 20px 40px rgba(0,0,0,0.08); }

    .nav-link {
      position: relative;
      transition: color 0.3s;
    }
    .nav-link::after {
      content: '';
      position: absolute;
      bottom: -2px; left: 0;
      width: 0; height: 2px;
      background: #FBBF24;
      transition: width 0.3s;
    }
    .nav-link:hover::after { width: 100%; }

    .quiz-option {
      transition: all 0.3s;
      cursor: pointer;
      border: 2px solid #e5e7eb;
    }
    .quiz-option:hover { border-color: #FBBF24; background: #FFFBEB; }
    .quiz-option.correct { border-color: #22c55e; background: #f0fdf4; }
    .quiz-option.incorrect { border-color: #ef4444; background: #fef2f2; }

    .hero-eye-svg { filter: drop-shadow(0 0 30px rgba(251,191,36,0.3)); }

    .progress-ring { transition: stroke-dashoffset 0.8s ease; }

    .scroll-indicator {
      animation: float 2s ease-in-out infinite;
    }

    ::-webkit-scrollbar { width: 8px; }
    ::-webkit-scrollbar-track { background: #FFFDF7; }
    ::-webkit-scrollbar-thumb { background: #FDE68A; border-radius: 4px; }
    ::-webkit-scrollbar-thumb:hover { background: #FBBF24; }

    .timeline-line {
      background: linear-gradient(to bottom, #FDE68A, #D97706, #FDE68A);
    }

    .retina-layer {
      transition: all 0.5s ease;
    }
    .retina-layer:hover {
      transform: scaleY(1.15);
      filter: brightness(1.1);
    }

    @keyframes scan-line {
      0% { top: 0%; }
      100% { top: 100%; }
    }
    .scan-anim::after {
      content: '';
      position: absolute;
      left: 0; right: 0;
      height: 2px;
      background: linear-gradient(90deg, transparent, #FBBF24, transparent);
      animation: scan-line 3s linear infinite;
    }
  </style>
  <style>body { box-sizing: border-box; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full font-body bg-cream text-dark">
  <div id="app-wrapper" class="w-full h-full overflow-auto"><!-- NAVBAR -->
   <nav id="navbar" class="fixed top-0 left-0 w-full z-50 transition-all duration-500" style="background: rgba(255,253,247,0.85); backdrop-filter: blur(12px);">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
     <div class="flex items-center justify-between h-16 sm:h-20">
      <div class="flex items-center gap-3"><!-- ZEISS Official Logo --> <img src="https://share.google/1BqQ56jqQFALd10dV" alt="ZEISS" class="h-8 sm:h-10 flex-shrink-0 object-contain" loading="lazy" onerror="console.error('Logo failed to load:', this.src); this.style.display='none'; document.querySelector('.zeiss-fallback').style.display='flex';">
       <div class="zeiss-fallback hidden items-center gap-2">
        <svg width="36" height="36" viewbox="0 0 36 36" class="flex-shrink-0"><circle cx="18" cy="18" r="16" fill="none" stroke="#1a1a1a" stroke-width="2" /> <circle cx="18" cy="18" r="8" fill="#FBBF24" /> <circle cx="18" cy="18" r="4" fill="#1a1a1a" />
        </svg>
        <div><span class="font-display font-bold text-sm sm:text-base tracking-widest">ZEISS</span>
        </div>
       </div>
      </div><!-- Desktop nav -->
      <div class="hidden lg:flex items-center gap-6"><a href="#hero" class="nav-link text-sm font-medium text-gray-700 hover:text-gold-600">Home</a> <a href="#pathology" class="nav-link text-sm font-medium text-gray-700 hover:text-gold-600">Pathology</a> <a href="#stages" class="nav-link text-sm font-medium text-gray-700 hover:text-gold-600">Stages</a> <a href="#quiz" class="nav-link text-sm font-medium text-gray-700 hover:text-gold-600">Quiz</a> <a href="#contact" class="nav-link text-sm font-medium text-gray-700 hover:text-gold-600">Contact</a>
      </div><!-- Mobile menu button --> <button id="mobile-menu-btn" class="lg:hidden p-2 rounded-lg hover:bg-gold-50 transition-colors" aria-label="Menu"> <i data-lucide="menu" class="w-6 h-6"></i> </button>
     </div>
    </div><!-- Mobile menu -->
    <div id="mobile-menu" class="hidden lg:hidden bg-white border-t border-gold-100 shadow-lg">
     <div class="px-4 py-3 space-y-2"><a href="#hero" class="block py-2 px-3 rounded-lg text-sm font-medium text-gray-700 hover:bg-gold-50 hover:text-gold-700 transition-colors">Home</a> <a href="#pathology" class="block py-2 px-3 rounded-lg text-sm font-medium text-gray-700 hover:bg-gold-50 hover:text-gold-700 transition-colors">Basic Pathology</a> <a href="#stages" class="block py-2 px-3 rounded-lg text-sm font-medium text-gray-700 hover:bg-gold-50 hover:text-gold-700 transition-colors">Disease Stages</a> <a href="#quiz" class="block py-2 px-3 rounded-lg text-sm font-medium text-gray-700 hover:bg-gold-50 hover:text-gold-700 transition-colors">Self-Test Quiz</a> <a href="#contact" class="block py-2 px-3 rounded-lg text-sm font-medium text-gray-700 hover:bg-gold-50 hover:text-gold-700 transition-colors">Contact Us</a>
     </div>
    </div>
   </nav><!-- HERO SECTION -->
   <section id="hero" class="relative w-full overflow-hidden" style="min-height: 100%; background: linear-gradient(135deg, #1a1a1a 0%, #2d2418 40%, #1a1a1a 100%);"><!-- Decorative grid -->
    <div class="absolute inset-0 opacity-5" style="background-image: radial-gradient(circle at 1px 1px, #FBBF24 1px, transparent 0); background-size: 40px 40px;"></div><!-- Large eye illustration -->
    <div class="absolute right-0 top-1/2 -translate-y-1/2 opacity-20 sm:opacity-30 pointer-events-none">
     <svg class="hero-eye-svg" width="600" height="600" viewbox="0 0 600 600"><!-- Outer eye shape --> <ellipse cx="300" cy="300" rx="260" ry="180" fill="none" stroke="#FBBF24" stroke-width="2" opacity="0.4" /> <ellipse cx="300" cy="300" rx="220" ry="150" fill="none" stroke="#FBBF24" stroke-width="1" opacity="0.3" /> <!-- Iris --> <circle cx="300" cy="300" r="120" fill="none" stroke="#FBBF24" stroke-width="2" opacity="0.5" /> <circle cx="300" cy="300" r="100" fill="none" stroke="#D97706" stroke-width="1.5" opacity="0.4" /> <!-- Iris detail --> <g opacity="0.2">
       <line x1="300" y1="200" x2="300" y2="180" stroke="#FBBF24" stroke-width="1" />
       <line x1="300" y1="400" x2="300" y2="420" stroke="#FBBF24" stroke-width="1" />
       <line x1="200" y1="300" x2="180" y2="300" stroke="#FBBF24" stroke-width="1" />
       <line x1="400" y1="300" x2="420" y2="300" stroke="#FBBF24" stroke-width="1" />
       <line x1="230" y1="230" x2="215" y2="215" stroke="#FBBF24" stroke-width="1" />
       <line x1="370" y1="230" x2="385" y2="215" stroke="#FBBF24" stroke-width="1" />
       <line x1="230" y1="370" x2="215" y2="385" stroke="#FBBF24" stroke-width="1" />
       <line x1="370" y1="370" x2="385" y2="385" stroke="#FBBF24" stroke-width="1" />
      </g> <!-- Pupil --> <circle cx="300" cy="300" r="55" fill="#FBBF24" opacity="0.15" /> <circle cx="300" cy="300" r="35" fill="#FBBF24" opacity="0.1" /> <!-- Retina vessels --> <g opacity="0.25" stroke="#FBBF24" stroke-width="1.5" fill="none">
       <path d="M300 300 Q340 260 380 240" />
       <path d="M300 300 Q340 340 380 360" />
       <path d="M300 300 Q260 260 220 240" />
       <path d="M300 300 Q260 340 220 360" />
       <path d="M300 300 Q320 280 350 250" />
       <path d="M300 300 Q280 320 250 350" />
      </g> <!-- Microaneurysms dots --> <circle cx="360" cy="260" r="4" fill="#FBBF24" opacity="0.4" /> <circle cx="240" cy="340" r="3" fill="#FBBF24" opacity="0.3" /> <circle cx="350" cy="350" r="3.5" fill="#FBBF24" opacity="0.35" /> <circle cx="260" cy="250" r="3" fill="#FBBF24" opacity="0.3" />
     </svg>
    </div>
    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col justify-center" style="min-height: 100%; padding-top: 120px; padding-bottom: 80px;">
     <div class="max-w-3xl"><!-- Badge -->
      <div class="anim-fade-up inline-flex items-center gap-2 px-4 py-1.5 rounded-full border border-gold-400/30 bg-gold-400/10 mb-8"><span class="w-2 h-2 rounded-full bg-gold-400 animate-pulse"></span> <span class="text-gold-300 text-xs sm:text-sm font-medium tracking-wider uppercase">Educational Atlas</span>
      </div>
      <h1 id="hero-title" class="anim-fade-up delay-1 font-display text-4xl sm:text-5xl md:text-6xl lg:text-7xl font-bold text-white leading-tight mb-6">Atlas of <br><span class="text-gold-400">Diabetic Retinopathy</span></h1>
      <p id="hero-subtitle" class="anim-fade-up delay-2 text-base sm:text-lg md:text-xl text-gray-300 leading-relaxed max-w-2xl mb-10 font-light">Visual and pathophysiologic correlation of fundus and macular OCT Findings</p>
      <div class="anim-fade-up delay-3 flex flex-wrap gap-4"><a href="#pathology" class="inline-flex items-center gap-2 px-6 py-3 bg-gold-500 hover:bg-gold-600 text-dark font-semibold rounded-xl transition-all duration-300 shadow-lg hover:shadow-gold-500/30 text-sm sm:text-base"> <i data-lucide="book-open" class="w-5 h-5"></i> Start Learning </a> <a href="#quiz" class="inline-flex items-center gap-2 px-6 py-3 border-2 border-gold-400/40 text-gold-300 hover:bg-gold-400/10 font-semibold rounded-xl transition-all duration-300 text-sm sm:text-base"> <i data-lucide="brain" class="w-5 h-5"></i> Take Quiz </a>
      </div><!-- Stats -->
      <div class="anim-fade-up delay-4 mt-12 flex flex-wrap gap-8">
       <div>
        <div class="text-2xl sm:text-3xl font-display font-bold text-gold-400">
         537M
        </div>
        <div class="text-xs text-gray-400 mt-1">
         Adults with Diabetes
        </div>
       </div>
       <div>
        <div class="text-2xl sm:text-3xl font-display font-bold text-gold-400">
         1 in 3
        </div>
        <div class="text-xs text-gray-400 mt-1">
         Develop Retinopathy
        </div>
       </div>
       <div>
        <div class="text-2xl sm:text-3xl font-display font-bold text-gold-400">
         #1
        </div>
        <div class="text-xs text-gray-400 mt-1">
         Cause of Blindness (Working Age)
        </div>
       </div>
      </div>
     </div><!-- Scroll indicator -->
     <div class="scroll-indicator absolute bottom-8 left-1/2 -translate-x-1/2"><a href="#pathology" class="flex flex-col items-center gap-2 text-gold-300/60 hover:text-gold-300 transition-colors"> <span class="text-[10px] uppercase tracking-widest">Scroll</span> <i data-lucide="chevron-down" class="w-5 h-5"></i> </a>
     </div>
    </div>
   </section><!-- BASIC PATHOLOGY -->
   <section id="pathology" class="w-full py-20 sm:py-28 bg-white">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
     <div class="obs-hidden text-center mb-16"><span class="inline-block px-3 py-1 rounded-full bg-gold-100 text-gold-700 text-xs font-semibold tracking-wider uppercase mb-4">Foundation</span>
      <h2 class="font-display text-3xl sm:text-4xl md:text-5xl font-bold text-dark mb-4">Basic Pathology</h2>
      <div class="w-20 h-1 bg-gold-400 mx-auto rounded-full"></div>
     </div>
     <div class="obs-hidden grid lg:grid-cols-2 gap-12 items-center"><!-- Retina layers illustration -->
      <div class="relative bg-gradient-to-br from-gray-50 to-gold-50/30 rounded-2xl p-8 border border-gold-100">
       <div class="text-center mb-6"><span class="text-xs font-semibold text-gold-700 uppercase tracking-wider">Cross-Section of the Retina</span>
       </div>
       <svg viewbox="0 0 400 300" class="w-full max-w-md mx-auto"><!-- Retina layers --> <rect class="retina-layer" x="40" y="20" width="320" height="30" rx="4" fill="#FEF3C7" stroke="#F59E0B" stroke-width="1" /> <text x="200" y="40" text-anchor="middle" font-size="10" fill="#92400E" font-family="DM Sans">
         ILM / Nerve Fiber Layer
        </text> <rect class="retina-layer" x="40" y="58" width="320" height="30" rx="4" fill="#FDE68A" stroke="#F59E0B" stroke-width="1" /> <text x="200" y="78" text-anchor="middle" font-size="10" fill="#92400E" font-family="DM Sans">
         Ganglion Cell Layer
        </text> <rect class="retina-layer" x="40" y="96" width="320" height="30" rx="4" fill="#FCD34D" stroke="#D97706" stroke-width="1" /> <text x="200" y="116" text-anchor="middle" font-size="10" fill="#78350F" font-family="DM Sans">
         Inner Plexiform Layer
        </text> <rect class="retina-layer" x="40" y="134" width="320" height="30" rx="4" fill="#FBBF24" stroke="#D97706" stroke-width="1" /> <text x="200" y="154" text-anchor="middle" font-size="10" fill="#78350F" font-family="DM Sans">
         Inner Nuclear Layer
        </text> <rect class="retina-layer" x="40" y="172" width="320" height="30" rx="4" fill="#F59E0B" stroke="#B45309" stroke-width="1" /> <text x="200" y="192" text-anchor="middle" font-size="10" fill="#fff" font-family="DM Sans">
         Outer Plexiform Layer
        </text> <rect class="retina-layer" x="40" y="210" width="320" height="30" rx="4" fill="#D97706" stroke="#92400E" stroke-width="1" /> <text x="200" y="230" text-anchor="middle" font-size="10" fill="#fff" font-family="DM Sans">
         Photoreceptor Layer
        </text> <rect class="retina-layer" x="40" y="248" width="320" height="30" rx="4" fill="#92400E" stroke="#78350F" stroke-width="1" /> <text x="200" y="268" text-anchor="middle" font-size="10" fill="#FEF3C7" font-family="DM Sans">
         RPE / Bruch's Membrane
        </text> <!-- Blood vessels --> <g opacity="0.7">
         <line x1="120" y1="55" x2="120" y2="245" stroke="#ef4444" stroke-width="2.5" stroke-dasharray="0" />
         <line x1="280" y1="55" x2="280" y2="245" stroke="#ef4444" stroke-width="2" stroke-dasharray="0" />
         <circle cx="120" cy="150" r="5" fill="#ef4444" opacity="0.6" />
         <circle cx="280" cy="180" r="4" fill="#ef4444" opacity="0.5" />
        </g> <!-- Labels --> <text x="200" y="296" text-anchor="middle" font-size="9" fill="#9CA3AF" font-family="DM Sans">
         ↑ Light enters from top | Blood vessels shown in red ↑
        </text>
       </svg>
      </div><!-- Text content -->
      <div class="space-y-6">
       <div class="flex items-start gap-4">
        <div class="flex-shrink-0 w-10 h-10 rounded-xl bg-gold-100 flex items-center justify-center"><i data-lucide="eye" class="w-5 h-5 text-gold-700"></i>
        </div>
        <div>
         <h3 class="font-display text-xl font-semibold mb-2">Retina: The Light Sensor</h3>
         <p class="text-gray-600 leading-relaxed text-sm sm:text-base">The retina is a thin layer of tissue lining the back of the eye that captures light and converts it into neural signals for the brain. It contains multiple specialized layers working together to enable vision.</p>
        </div>
       </div>
       <div class="flex items-start gap-4">
        <div class="flex-shrink-0 w-10 h-10 rounded-xl bg-red-100 flex items-center justify-center"><i data-lucide="activity" class="w-5 h-5 text-red-600"></i>
        </div>
        <div>
         <h3 class="font-display text-xl font-semibold mb-2">How Diabetes Causes Damage</h3>
         <p class="text-gray-600 leading-relaxed text-sm sm:text-base">Chronic hyperglycemia damages the small blood vessels (microvasculature) of the retina. This leads to weakened vessel walls, leakage, and eventually blockage — setting the stage for diabetic retinopathy.</p>
        </div>
       </div>
       <div class="flex items-start gap-4">
        <div class="flex-shrink-0 w-10 h-10 rounded-xl bg-amber-100 flex items-center justify-center"><i data-lucide="alert-triangle" class="w-5 h-5 text-amber-600"></i>
        </div>
        <div>
         <h3 class="font-display text-xl font-semibold mb-2">The Cascade Begins</h3>
         <p class="text-gray-600 leading-relaxed text-sm sm:text-base">Damage begins silently with pericyte loss and basement membrane thickening. Microaneurysms form as vessel walls weaken. This is the earliest clinical sign, often detectable only through a detailed fundus examination.</p>
        </div>
       </div>
       <div class="mt-6 p-4 rounded-xl bg-gold-50 border border-gold-200">
        <p class="text-sm text-gold-800 flex items-start gap-2"><i data-lucide="info" class="w-4 h-4 flex-shrink-0 mt-0.5"></i> <span><strong>Key Insight:</strong> Diabetic retinopathy can progress without noticeable symptoms. Regular screening is critical for early detection and prevention of vision loss.</span></p>
       </div>
      </div>
     </div>
    </div>
   </section><!-- DISEASE STAGES SECTION -->
   <section id="stages" class="w-full py-20 sm:py-28 bg-cream">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
     <div class="obs-hidden text-center mb-16"><span class="inline-block px-3 py-1 rounded-full bg-gold-100 text-gold-700 text-xs font-semibold tracking-wider uppercase mb-4">Disease Progression</span>
      <h2 class="font-display text-3xl sm:text-4xl md:text-5xl font-bold text-dark mb-4">Stages of Diabetic Retinopathy</h2>
      <p class="text-gray-500 max-w-2xl mx-auto">Understanding the progressive nature of this condition — from early microvascular changes to sight-threatening complications.</p>
      <div class="w-20 h-1 bg-gold-400 mx-auto rounded-full mt-4"></div>
     </div><!-- Stage cards -->
     <div class="space-y-8"><!-- Stage 1: Mild-Moderate NPDR -->
      <div class="obs-hidden stage-card bg-white rounded-2xl p-6 sm:p-8 border border-gray-100 shadow-sm">
       <div class="flex flex-col lg:flex-row gap-6 lg:gap-10 items-start">
        <div class="flex-shrink-0">
         <div class="w-16 h-16 rounded-2xl bg-green-50 flex items-center justify-center border border-green-200"><span class="font-display text-2xl font-bold text-green-600">1</span>
         </div>
         <div class="mt-2 px-2 py-0.5 rounded text-[10px] font-bold text-center bg-green-100 text-green-700 uppercase tracking-wider">
          Mild
         </div>
        </div>
        <div class="flex-1">
         <h3 class="font-display text-xl sm:text-2xl font-bold mb-3">Mild – Moderate NPDR</h3>
         <p class="text-sm text-gray-400 mb-3 font-medium">Non-Proliferative Diabetic Retinopathy</p>
         <p class="text-gray-600 leading-relaxed mb-4">The earliest stage of diabetic retinopathy. While visual symptoms are typically absent, fundus examination reveals the first signs of microvascular damage.</p>
         <div class="grid sm:grid-cols-2 gap-3">
          <div class="flex items-start gap-2 p-3 bg-gray-50 rounded-xl"><span class="w-5 h-5 rounded-full bg-green-100 flex items-center justify-center flex-shrink-0 mt-0.5"><i data-lucide="circle" class="w-3 h-3 text-green-600"></i></span>
           <div><span class="text-sm font-semibold text-dark">Microaneurysms</span>
            <p class="text-xs text-gray-500 mt-0.5">Tiny bulges in weakened vessel walls — the hallmark early sign</p>
           </div>
          </div>
          <div class="flex items-start gap-2 p-3 bg-gray-50 rounded-xl"><span class="w-5 h-5 rounded-full bg-red-100 flex items-center justify-center flex-shrink-0 mt-0.5"><i data-lucide="droplets" class="w-3 h-3 text-red-500"></i></span>
           <div><span class="text-sm font-semibold text-dark">Mild Hemorrhages</span>
            <p class="text-xs text-gray-500 mt-0.5">Small dot-blot hemorrhages in the retina</p>
           </div>
          </div>
         </div>
        </div><!-- Fundus mini illustration -->
        <div class="flex-shrink-0 hidden md:block">
         <svg width="140" height="140" viewbox="0 0 140 140"><circle cx="70" cy="70" r="65" fill="#FEF7ED" stroke="#E5E7EB" stroke-width="1" /> <circle cx="70" cy="70" r="60" fill="#FFF7ED" /> <!-- Optic disc --> <circle cx="50" cy="70" r="12" fill="#FDE68A" stroke="#D97706" stroke-width="1" /> <!-- Vessels --> <path d="M50 70 Q70 50 100 45" stroke="#ef4444" stroke-width="1.5" fill="none" /> <path d="M50 70 Q70 90 100 95" stroke="#ef4444" stroke-width="1.5" fill="none" /> <path d="M50 70 Q65 60 90 55" stroke="#dc2626" stroke-width="1" fill="none" /> <path d="M50 70 Q65 80 90 85" stroke="#dc2626" stroke-width="1" fill="none" /> <!-- Microaneurysms --> <circle cx="85" cy="60" r="2.5" fill="#ef4444" /> <circle cx="95" cy="75" r="2" fill="#ef4444" /> <circle cx="78" cy="85" r="2" fill="#ef4444" />
         </svg>
        </div>
       </div>
      </div><!-- Stage 2: Neuroretinal Injury -->
      <div class="obs-hidden stage-card bg-white rounded-2xl p-6 sm:p-8 border border-gray-100 shadow-sm">
       <div class="flex flex-col lg:flex-row gap-6 lg:gap-10 items-start">
        <div class="flex-shrink-0">
         <div class="w-16 h-16 rounded-2xl bg-yellow-50 flex items-center justify-center border border-yellow-200"><span class="font-display text-2xl font-bold text-yellow-600">2</span>
         </div>
         <div class="mt-2 px-2 py-0.5 rounded text-[10px] font-bold text-center bg-yellow-100 text-yellow-700 uppercase tracking-wider">
          Neural
         </div>
        </div>
        <div class="flex-1">
         <h3 class="font-display text-xl sm:text-2xl font-bold mb-3">Neuroretinal Injury</h3>
         <p class="text-sm text-gray-400 mb-3 font-medium">Damage to Neural Retinal Tissue</p>
         <p class="text-gray-600 leading-relaxed mb-4">Beyond vascular damage, diabetes also impacts the neural components of the retina. Ganglion cells and photoreceptors begin to degenerate, causing subtle functional impairment even before clinical signs are apparent.</p>
         <div class="p-4 bg-yellow-50 rounded-xl border border-yellow-200">
          <p class="text-sm text-yellow-800 flex items-start gap-2"><i data-lucide="zap" class="w-4 h-4 flex-shrink-0 mt-0.5"></i> <span><strong>Important:</strong> Neuroretinal changes can affect visual function (contrast sensitivity, color vision) before visible vascular changes appear on fundoscopy. OCT can detect thinning of the nerve fiber layer in early stages.</span></p>
         </div>
        </div>
        <div class="flex-shrink-0 hidden md:block">
         <svg width="140" height="140" viewbox="0 0 140 140"><circle cx="70" cy="70" r="65" fill="#FFFBEB" stroke="#E5E7EB" stroke-width="1" /> <!-- Neural network --> <g stroke="#D97706" stroke-width="1" opacity="0.5">
           <circle cx="70" cy="40" r="6" fill="#FDE68A" />
           <circle cx="45" cy="65" r="5" fill="#FDE68A" />
           <circle cx="95" cy="65" r="5" fill="#FDE68A" />
           <circle cx="55" cy="95" r="5" fill="#FDE68A" />
           <circle cx="85" cy="95" r="5" fill="#FDE68A" />
           <line x1="70" y1="46" x2="45" y2="60" />
           <line x1="70" y1="46" x2="95" y2="60" />
           <line x1="45" y1="70" x2="55" y2="90" />
           <line x1="95" y1="70" x2="85" y2="90" />
          </g> <!-- Damaged indicators --> <line x1="38" y1="58" x2="52" y2="72" stroke="#ef4444" stroke-width="2" /> <line x1="52" y1="58" x2="38" y2="72" stroke="#ef4444" stroke-width="2" /> <line x1="78" y1="88" x2="92" y2="102" stroke="#ef4444" stroke-width="2" /> <line x1="92" y1="88" x2="78" y2="102" stroke="#ef4444" stroke-width="2" />
         </svg>
        </div>
       </div>
      </div><!-- Stage 3: DME -->
      <div class="obs-hidden stage-card bg-white rounded-2xl p-6 sm:p-8 border border-gray-100 shadow-sm">
       <div class="flex flex-col lg:flex-row gap-6 lg:gap-10 items-start">
        <div class="flex-shrink-0">
         <div class="w-16 h-16 rounded-2xl bg-orange-50 flex items-center justify-center border border-orange-200"><span class="font-display text-2xl font-bold text-orange-600">3</span>
         </div>
         <div class="mt-2 px-2 py-0.5 rounded text-[10px] font-bold text-center bg-orange-100 text-orange-700 uppercase tracking-wider">
          DME
         </div>
        </div>
        <div class="flex-1">
         <h3 class="font-display text-xl sm:text-2xl font-bold mb-3">Diabetic Macular Edema</h3>
         <p class="text-sm text-gray-400 mb-3 font-medium">Swelling of the Central Retina</p>
         <p class="text-gray-600 leading-relaxed mb-4">DME occurs when damaged blood vessels leak fluid into the macula — the area responsible for sharp, central vision. It is the most common cause of vision loss in diabetic patients and can develop at any stage of retinopathy.</p>
         <div class="grid sm:grid-cols-2 gap-3">
          <div class="flex items-start gap-2 p-3 bg-gray-50 rounded-xl"><span class="w-5 h-5 rounded-full bg-blue-100 flex items-center justify-center flex-shrink-0 mt-0.5"><i data-lucide="droplets" class="w-3 h-3 text-blue-500"></i></span>
           <div><span class="text-sm font-semibold text-dark">Fluid Accumulation</span>
            <p class="text-xs text-gray-500 mt-0.5">Intraretinal and subretinal fluid from leaking vessels</p>
           </div>
          </div>
          <div class="flex items-start gap-2 p-3 bg-gray-50 rounded-xl"><span class="w-5 h-5 rounded-full bg-purple-100 flex items-center justify-center flex-shrink-0 mt-0.5"><i data-lucide="eye-off" class="w-3 h-3 text-purple-500"></i></span>
           <div><span class="text-sm font-semibold text-dark">Blurred Vision</span>
            <p class="text-xs text-gray-500 mt-0.5">Progressive central vision loss affecting daily activities</p>
           </div>
          </div>
         </div>
        </div>
        <div class="flex-shrink-0 hidden md:block">
         <svg width="140" height="140" viewbox="0 0 140 140"><circle cx="70" cy="70" r="65" fill="#FFF7ED" stroke="#E5E7EB" stroke-width="1" /> <!-- Macula area with swelling --> <ellipse cx="80" cy="70" rx="30" ry="25" fill="#93C5FD" opacity="0.3" stroke="#3B82F6" stroke-width="1" stroke-dasharray="3,3" /> <ellipse cx="80" cy="70" rx="20" ry="15" fill="#93C5FD" opacity="0.4" /> <!-- Optic disc --> <circle cx="40" cy="70" r="12" fill="#FDE68A" stroke="#D97706" stroke-width="1" /> <!-- Vessels --> <path d="M40 70 Q60 55 100 50" stroke="#ef4444" stroke-width="1.5" fill="none" /> <path d="M40 70 Q60 85 100 90" stroke="#ef4444" stroke-width="1.5" fill="none" /> <!-- Fluid drops --> <circle cx="75" cy="65" r="3" fill="#3B82F6" opacity="0.5" /> <circle cx="85" cy="72" r="2.5" fill="#3B82F6" opacity="0.5" /> <circle cx="78" cy="78" r="2" fill="#3B82F6" opacity="0.4" />
         </svg>
        </div>
       </div>
      </div><!-- Stage 4: Severe NPDR -->
      <div class="obs-hidden stage-card bg-white rounded-2xl p-6 sm:p-8 border border-gray-100 shadow-sm">
       <div class="flex flex-col lg:flex-row gap-6 lg:gap-10 items-start">
        <div class="flex-shrink-0">
         <div class="w-16 h-16 rounded-2xl bg-red-50 flex items-center justify-center border border-red-200"><span class="font-display text-2xl font-bold text-red-600">4</span>
         </div>
         <div class="mt-2 px-2 py-0.5 rounded text-[10px] font-bold text-center bg-red-100 text-red-700 uppercase tracking-wider">
          Severe
         </div>
        </div>
        <div class="flex-1">
         <h3 class="font-display text-xl sm:text-2xl font-bold mb-3">Severe NPDR</h3>
         <p class="text-sm text-gray-400 mb-3 font-medium">Advanced Non-Proliferative Stage</p>
         <p class="text-gray-600 leading-relaxed mb-4">Significant retinal ischemia develops as more vessels become blocked. The retina is starved of oxygen, triggering VEGF release. This stage carries a high risk of progression to proliferative disease.</p>
         <div class="grid sm:grid-cols-3 gap-3">
          <div class="flex items-start gap-2 p-3 bg-gray-50 rounded-xl"><span class="w-5 h-5 rounded-full bg-red-100 flex items-center justify-center flex-shrink-0 mt-0.5"><i data-lucide="droplets" class="w-3 h-3 text-red-600"></i></span>
           <div><span class="text-sm font-semibold text-dark">Extensive Hemorrhages</span>
           </div>
          </div>
          <div class="flex items-start gap-2 p-3 bg-gray-50 rounded-xl"><span class="w-5 h-5 rounded-full bg-orange-100 flex items-center justify-center flex-shrink-0 mt-0.5"><i data-lucide="slash" class="w-3 h-3 text-orange-600"></i></span>
           <div><span class="text-sm font-semibold text-dark">Venous Beading</span>
           </div>
          </div>
          <div class="flex items-start gap-2 p-3 bg-gray-50 rounded-xl"><span class="w-5 h-5 rounded-full bg-purple-100 flex items-center justify-center flex-shrink-0 mt-0.5"><i data-lucide="git-branch" class="w-3 h-3 text-purple-600"></i></span>
           <div><span class="text-sm font-semibold text-dark">IRMA</span>
           </div>
          </div>
         </div>
         <div class="mt-4 p-4 bg-red-50 rounded-xl border border-red-200">
          <p class="text-sm text-red-800 flex items-start gap-2"><i data-lucide="alert-circle" class="w-4 h-4 flex-shrink-0 mt-0.5"></i> <span><strong>4-2-1 Rule:</strong> Severe NPDR is diagnosed when hemorrhages are in all 4 quadrants, OR venous beading in ≥2 quadrants, OR IRMA in ≥1 quadrant.</span></p>
         </div>
        </div>
       </div>
      </div><!-- Stage 5: PDR -->
      <div class="obs-hidden stage-card bg-white rounded-2xl p-6 sm:p-8 border border-gray-100 shadow-sm">
       <div class="flex flex-col lg:flex-row gap-6 lg:gap-10 items-start">
        <div class="flex-shrink-0">
         <div class="w-16 h-16 rounded-2xl bg-red-100 flex items-center justify-center border border-red-300" style="animation: pulse-glow 3s infinite;"><span class="font-display text-2xl font-bold text-red-700">5</span>
         </div>
         <div class="mt-2 px-2 py-0.5 rounded text-[10px] font-bold text-center bg-red-200 text-red-800 uppercase tracking-wider">
          Critical
         </div>
        </div>
        <div class="flex-1">
         <h3 class="font-display text-xl sm:text-2xl font-bold mb-3">Proliferative Diabetic Retinopathy (PDR)</h3>
         <p class="text-sm text-gray-400 mb-3 font-medium">The Most Severe Stage</p>
         <p class="text-gray-600 leading-relaxed mb-4">New, fragile blood vessels grow on the retina surface and into the vitreous (neovascularization). These abnormal vessels are prone to rupture, causing vitreous hemorrhage and potentially tractional retinal detachment.</p>
         <div class="grid sm:grid-cols-2 gap-3">
          <div class="flex items-start gap-2 p-3 bg-red-50 rounded-xl border border-red-100"><span class="w-5 h-5 rounded-full bg-red-200 flex items-center justify-center flex-shrink-0 mt-0.5"><i data-lucide="git-merge" class="w-3 h-3 text-red-700"></i></span>
           <div><span class="text-sm font-semibold text-dark">Neovascularization</span>
            <p class="text-xs text-gray-500 mt-0.5">Abnormal new vessel growth on disc or elsewhere</p>
           </div>
          </div>
          <div class="flex items-start gap-2 p-3 bg-red-50 rounded-xl border border-red-100"><span class="w-5 h-5 rounded-full bg-red-200 flex items-center justify-center flex-shrink-0 mt-0.5"><i data-lucide="alert-octagon" class="w-3 h-3 text-red-700"></i></span>
           <div><span class="text-sm font-semibold text-dark">Vitreous Hemorrhage</span>
            <p class="text-xs text-gray-500 mt-0.5">Bleeding into the vitreous cavity → sudden vision loss</p>
           </div>
          </div>
         </div>
        </div>
        <div class="flex-shrink-0 hidden md:block">
         <svg width="140" height="140" viewbox="0 0 140 140"><circle cx="70" cy="70" r="65" fill="#FEF2F2" stroke="#FCA5A5" stroke-width="1" /> <circle cx="40" cy="70" r="12" fill="#FDE68A" stroke="#D97706" stroke-width="1" /> <!-- Normal vessels --> <path d="M40 70 Q60 55 100 50" stroke="#ef4444" stroke-width="1.5" fill="none" /> <path d="M40 70 Q60 85 100 90" stroke="#ef4444" stroke-width="1.5" fill="none" /> <!-- Neovascularization (tangled new vessels) --> <g stroke="#dc2626" stroke-width="1" fill="none" opacity="0.8">
           <path d="M42 62 Q50 45 60 40 Q55 35 65 30" />
           <path d="M42 62 Q48 48 55 42 Q60 38 58 32" />
           <path d="M42 62 Q52 50 62 44" />
           <path d="M90 55 Q95 40 105 35 Q100 30 108 25" />
           <path d="M90 55 Q98 42 102 38" />
          </g> <!-- Hemorrhage --> <circle cx="75" cy="65" r="8" fill="#dc2626" opacity="0.25" /> <circle cx="95" cy="80" r="6" fill="#dc2626" opacity="0.2" />
         </svg>
        </div>
       </div>
      </div><!-- Stage 6: Chronic & Post-Treatment -->
      <div class="obs-hidden stage-card bg-white rounded-2xl p-6 sm:p-8 border border-gray-100 shadow-sm">
       <div class="flex flex-col lg:flex-row gap-6 lg:gap-10 items-start">
        <div class="flex-shrink-0">
         <div class="w-16 h-16 rounded-2xl bg-gray-100 flex items-center justify-center border border-gray-300"><span class="font-display text-2xl font-bold text-gray-600">6</span>
         </div>
         <div class="mt-2 px-2 py-0.5 rounded text-[10px] font-bold text-center bg-gray-200 text-gray-700 uppercase tracking-wider">
          Chronic
         </div>
        </div>
        <div class="flex-1">
         <h3 class="font-display text-xl sm:text-2xl font-bold mb-3">Chronic &amp; Post-Treatment Changes</h3>
         <p class="text-sm text-gray-400 mb-3 font-medium">Long-Term &amp; Therapeutic Effects</p>
         <p class="text-gray-600 leading-relaxed mb-4">After years of disease or following treatments (laser photocoagulation, anti-VEGF injections, vitrectomy), the retina shows characteristic structural changes that reflect both healing and permanent damage.</p>
         <div class="grid sm:grid-cols-3 gap-3">
          <div class="flex items-start gap-2 p-3 bg-gray-50 rounded-xl"><i data-lucide="layers" class="w-4 h-4 text-gray-500 flex-shrink-0 mt-0.5"></i> <span class="text-sm text-dark">Retinal scarring &amp; fibrosis</span>
          </div>
          <div class="flex items-start gap-2 p-3 bg-gray-50 rounded-xl"><i data-lucide="scan" class="w-4 h-4 text-gray-500 flex-shrink-0 mt-0.5"></i> <span class="text-sm text-dark">Structural remodeling</span>
          </div>
          <div class="flex items-start gap-2 p-3 bg-gray-50 rounded-xl"><i data-lucide="crosshair" class="w-4 h-4 text-gray-500 flex-shrink-0 mt-0.5"></i> <span class="text-sm text-dark">Laser burn scars</span>
          </div>
         </div>
        </div>
       </div>
      </div>
     </div>
    </div>
   </section><!-- INTEGRATED SUMMARY -->
   <section id="summary" class="w-full py-20 sm:py-28 bg-gradient-to-br from-dark via-gray-900 to-dark text-white relative overflow-hidden">
    <div class="absolute inset-0 opacity-10" style="background-image: radial-gradient(circle at 1px 1px, #FBBF24 0.5px, transparent 0); background-size: 30px 30px;"></div>
    <div class="relative z-10 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
     <div class="obs-hidden text-center mb-16"><span class="inline-block px-3 py-1 rounded-full bg-gold-400/20 text-gold-300 text-xs font-semibold tracking-wider uppercase mb-4">Overview</span>
      <h2 class="font-display text-3xl sm:text-4xl md:text-5xl font-bold mb-4">Integrated Summary</h2>
      <p class="text-gray-400 max-w-2xl mx-auto">The complete journey of diabetic retinopathy — from silent onset to sight-threatening disease.</p>
     </div><!-- Timeline -->
     <div class="obs-hidden relative max-w-4xl mx-auto">
      <div class="absolute left-4 sm:left-1/2 sm:-translate-x-px top-0 bottom-0 w-0.5 timeline-line rounded-full"></div>
      <div class="space-y-8"><!-- Timeline items -->
       <div class="relative flex items-start gap-6 sm:gap-0">
        <div class="sm:w-1/2 sm:pr-12 sm:text-right">
         <div class="ml-10 sm:ml-0 p-4 bg-white/5 backdrop-blur-sm rounded-xl border border-white/10"><span class="text-gold-400 font-display font-bold text-sm">Stage 1</span>
          <h4 class="font-semibold mt-1">Microaneurysms Appear</h4>
          <p class="text-gray-400 text-sm mt-1">First detectable sign. Tiny vessel outpouchings form silently.</p>
         </div>
        </div>
        <div class="absolute left-4 sm:left-1/2 sm:-translate-x-1/2 w-3 h-3 rounded-full bg-gold-400 border-2 border-dark mt-6"></div>
        <div class="sm:w-1/2 sm:pl-12 hidden sm:block"></div>
       </div>
       <div class="relative flex items-start gap-6 sm:gap-0">
        <div class="sm:w-1/2 sm:pr-12 hidden sm:block"></div>
        <div class="absolute left-4 sm:left-1/2 sm:-translate-x-1/2 w-3 h-3 rounded-full bg-yellow-400 border-2 border-dark mt-6"></div>
        <div class="sm:w-1/2 sm:pl-12">
         <div class="ml-10 sm:ml-0 p-4 bg-white/5 backdrop-blur-sm rounded-xl border border-white/10"><span class="text-yellow-400 font-display font-bold text-sm">Stage 2-3</span>
          <h4 class="font-semibold mt-1">Hemorrhages &amp; Edema</h4>
          <p class="text-gray-400 text-sm mt-1">Bleeding increases, fluid leaks into the macula causing vision impairment.</p>
         </div>
        </div>
       </div>
       <div class="relative flex items-start gap-6 sm:gap-0">
        <div class="sm:w-1/2 sm:pr-12 sm:text-right">
         <div class="ml-10 sm:ml-0 p-4 bg-white/5 backdrop-blur-sm rounded-xl border border-white/10"><span class="text-orange-400 font-display font-bold text-sm">Stage 4</span>
          <h4 class="font-semibold mt-1">Ischemia &amp; VEGF Release</h4>
          <p class="text-gray-400 text-sm mt-1">Widespread vessel closure starves the retina, triggering growth factor release.</p>
         </div>
        </div>
        <div class="absolute left-4 sm:left-1/2 sm:-translate-x-1/2 w-3 h-3 rounded-full bg-orange-400 border-2 border-dark mt-6"></div>
        <div class="sm:w-1/2 sm:pl-12 hidden sm:block"></div>
       </div>
       <div class="relative flex items-start gap-6 sm:gap-0">
        <div class="sm:w-1/2 sm:pr-12 hidden sm:block"></div>
        <div class="absolute left-4 sm:left-1/2 sm:-translate-x-1/2 w-3 h-3 rounded-full bg-red-500 border-2 border-dark mt-6"></div>
        <div class="sm:w-1/2 sm:pl-12">
         <div class="ml-10 sm:ml-0 p-4 bg-white/5 backdrop-blur-sm rounded-xl border border-white/10"><span class="text-red-400 font-display font-bold text-sm">Stage 5-6</span>
          <h4 class="font-semibold mt-1">Neovascularization &amp; Complications</h4>
          <p class="text-gray-400 text-sm mt-1">Abnormal vessels grow, bleed, and cause permanent structural damage.</p>
         </div>
        </div>
       </div>
      </div>
     </div><!-- Key message -->
     <div class="obs-hidden mt-16 text-center">
      <div class="inline-block p-6 sm:p-8 bg-gold-400/10 border border-gold-400/30 rounded-2xl max-w-2xl"><i data-lucide="shield-check" class="w-10 h-10 text-gold-400 mx-auto mb-4"></i>
       <h3 class="font-display text-xl sm:text-2xl font-bold text-gold-300 mb-3">Early Detection Saves Sight</h3>
       <p class="text-gray-300 text-sm sm:text-base leading-relaxed">Regular eye screening can detect diabetic retinopathy before symptoms appear. Timely treatment with laser therapy or anti-VEGF injections can prevent up to 95% of severe vision loss.</p>
      </div>
     </div>
    </div>
   </section><!-- QUIZ SECTION -->
   <section id="quiz" class="w-full py-20 sm:py-28 bg-white">
    <div class="max-w-3xl mx-auto px-4 sm:px-6 lg:px-8">
     <div class="obs-hidden text-center mb-12"><span class="inline-block px-3 py-1 rounded-full bg-gold-100 text-gold-700 text-xs font-semibold tracking-wider uppercase mb-4">Self Assessment</span>
      <h2 class="font-display text-3xl sm:text-4xl md:text-5xl font-bold text-dark mb-4">Test Your Knowledge</h2>
      <p class="text-gray-500">Challenge yourself with these review questions about diabetic retinopathy.</p>
      <div class="w-20 h-1 bg-gold-400 mx-auto rounded-full mt-4"></div>
     </div>
     <div id="quiz-container" class="obs-hidden"><!-- Quiz progress -->
      <div class="flex items-center justify-between mb-6"><span id="quiz-progress-text" class="text-sm font-medium text-gray-500">Question 1 of 6</span>
       <div class="flex items-center gap-2"><span id="quiz-score-text" class="text-sm font-semibold text-gold-600">Score: 0</span> <span class="text-gray-300">/</span> <span class="text-sm text-gray-400">6</span>
       </div>
      </div>
      <div class="w-full bg-gray-100 rounded-full h-2 mb-8">
       <div id="quiz-progress-bar" class="bg-gold-400 h-2 rounded-full transition-all duration-500" style="width: 16.67%"></div>
      </div><!-- Question card -->
      <div id="quiz-card" class="bg-gradient-to-br from-gray-50 to-gold-50/20 rounded-2xl p-6 sm:p-8 border border-gray-200">
       <div class="flex items-start gap-3 mb-6">
        <div class="flex-shrink-0 w-8 h-8 rounded-lg bg-gold-400 flex items-center justify-center"><span id="quiz-q-num" class="text-sm font-bold text-dark">1</span>
        </div>
        <p id="quiz-question" class="font-display text-lg sm:text-xl font-semibold text-dark leading-snug"></p>
       </div>
       <div id="quiz-options" class="space-y-3 mb-6"></div>
       <div id="quiz-feedback" class="hidden p-4 rounded-xl mb-4">
        <p id="quiz-feedback-text" class="text-sm font-medium"></p>
       </div>
       <div class="flex items-center justify-between"><button id="quiz-next-btn" class="hidden inline-flex items-center gap-2 px-5 py-2.5 bg-gold-500 hover:bg-gold-600 text-dark font-semibold rounded-xl transition-all text-sm"> Next Question <i data-lucide="arrow-right" class="w-4 h-4"></i> </button> <button id="quiz-restart-btn" class="hidden inline-flex items-center gap-2 px-5 py-2.5 bg-dark hover:bg-gray-800 text-white font-semibold rounded-xl transition-all text-sm"> <i data-lucide="rotate-ccw" class="w-4 h-4"></i> Restart Quiz </button>
       </div>
      </div><!-- Final result (hidden) -->
      <div id="quiz-result" class="hidden text-center p-8 bg-gradient-to-br from-gold-50 to-gold-100/50 rounded-2xl border border-gold-200">
       <div class="w-20 h-20 rounded-full bg-gold-400 flex items-center justify-center mx-auto mb-4"><i data-lucide="award" class="w-10 h-10 text-dark"></i>
       </div>
       <h3 class="font-display text-2xl font-bold text-dark mb-2">Quiz Complete!</h3>
       <p id="quiz-result-text" class="text-gray-600 text-lg mb-4"></p>
       <p id="quiz-result-msg" class="text-sm text-gray-500 mb-6"></p><button id="quiz-retry-btn" class="inline-flex items-center gap-2 px-6 py-3 bg-dark hover:bg-gray-800 text-white font-semibold rounded-xl transition-all"> <i data-lucide="rotate-ccw" class="w-4 h-4"></i> Try Again </button>
      </div>
     </div>
    </div>
   </section><!-- CONTACT SECTION -->
   <section id="contact" class="w-full py-20 sm:py-28 bg-cream">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
     <div class="obs-hidden text-center mb-16"><span class="inline-block px-3 py-1 rounded-full bg-gold-100 text-gold-700 text-xs font-semibold tracking-wider uppercase mb-4">Get In Touch</span>
      <h2 class="font-display text-3xl sm:text-4xl md:text-5xl font-bold text-dark mb-4">Hubungi Kami</h2>
      <div class="w-20 h-1 bg-gold-400 mx-auto rounded-full"></div>
     </div>
     <div class="obs-hidden grid lg:grid-cols-2 gap-12 max-w-5xl mx-auto"><!-- Contact info -->
      <div class="space-y-6">
       <h3 class="font-display text-2xl font-bold mb-6">Informasi Kontak</h3>
       <div class="flex items-start gap-4 p-4 bg-white rounded-xl border border-gray-100 shadow-sm">
        <div class="w-12 h-12 rounded-xl bg-gold-100 flex items-center justify-center flex-shrink-0"><i data-lucide="phone" class="w-5 h-5 text-gold-700"></i>
        </div>
        <div><span class="text-sm text-gray-400 font-medium">Telepon</span>
         <p id="contact-phone" class="font-semibold text-dark mt-0.5">+62 21 1234 5678</p>
        </div>
       </div>
       <div class="flex items-start gap-4 p-4 bg-white rounded-xl border border-gray-100 shadow-sm">
        <div class="w-12 h-12 rounded-xl bg-gold-100 flex items-center justify-center flex-shrink-0"><i data-lucide="mail" class="w-5 h-5 text-gold-700"></i>
        </div>
        <div><span class="text-sm text-gray-400 font-medium">Email</span>
         <p id="contact-email" class="font-semibold text-dark mt-0.5">info@diabeticretinopathy.edu</p>
        </div>
       </div>
       <div class="flex items-start gap-4 p-4 bg-white rounded-xl border border-gray-100 shadow-sm">
        <div class="w-12 h-12 rounded-xl bg-gold-100 flex items-center justify-center flex-shrink-0"><i data-lucide="map-pin" class="w-5 h-5 text-gold-700"></i>
        </div>
        <div><span class="text-sm text-gray-400 font-medium">Alamat</span>
         <p class="font-semibold text-dark mt-0.5">Ophthalmology Dept., Medical Faculty</p>
         <p class="text-sm text-gray-500">Jakarta, Indonesia</p>
        </div>
       </div>
       <div class="flex items-start gap-4 p-4 bg-white rounded-xl border border-gray-100 shadow-sm">
        <div class="w-12 h-12 rounded-xl bg-gold-100 flex items-center justify-center flex-shrink-0"><i data-lucide="clock" class="w-5 h-5 text-gold-700"></i>
        </div>
        <div><span class="text-sm text-gray-400 font-medium">Jam Operasional</span>
         <p class="font-semibold text-dark mt-0.5">Senin – Jumat: 08:00 – 16:00</p>
         <p class="text-sm text-gray-500">Sabtu: 08:00 – 12:00</p>
        </div>
       </div>
      </div><!-- Contact form -->
      <div class="bg-white rounded-2xl p-6 sm:p-8 border border-gray-100 shadow-sm">
       <h3 class="font-display text-xl font-bold mb-6">Kirim Pesan</h3>
       <form id="contact-form" class="space-y-4">
        <div><label for="cf-name" class="block text-sm font-medium text-gray-700 mb-1.5">Nama Lengkap</label> <input type="text" id="cf-name" required class="w-full px-4 py-2.5 border border-gray-200 rounded-xl focus:ring-2 focus:ring-gold-400 focus:border-gold-400 outline-none transition-all text-sm" placeholder="Masukkan nama Anda">
        </div>
        <div><label for="cf-email" class="block text-sm font-medium text-gray-700 mb-1.5">Email</label> <input type="email" id="cf-email" required class="w-full px-4 py-2.5 border border-gray-200 rounded-xl focus:ring-2 focus:ring-gold-400 focus:border-gold-400 outline-none transition-all text-sm" placeholder="email@contoh.com">
        </div>
        <div><label for="cf-subject" class="block text-sm font-medium text-gray-700 mb-1.5">Subjek</label> <input type="text" id="cf-subject" required class="w-full px-4 py-2.5 border border-gray-200 rounded-xl focus:ring-2 focus:ring-gold-400 focus:border-gold-400 outline-none transition-all text-sm" placeholder="Topik pesan Anda">
        </div>
        <div><label for="cf-message" class="block text-sm font-medium text-gray-700 mb-1.5">Pesan</label> <textarea id="cf-message" required rows="4" class="w-full px-4 py-2.5 border border-gray-200 rounded-xl focus:ring-2 focus:ring-gold-400 focus:border-gold-400 outline-none transition-all text-sm resize-none" placeholder="Tulis pesan Anda di sini..."></textarea>
        </div><button type="submit" id="cf-submit" class="w-full inline-flex items-center justify-center gap-2 px-6 py-3 bg-gold-500 hover:bg-gold-600 text-dark font-semibold rounded-xl transition-all shadow-lg hover:shadow-gold-500/25 text-sm"> <i data-lucide="send" class="w-4 h-4"></i> Kirim Pesan </button>
        <div id="cf-success" class="hidden p-4 bg-green-50 border border-green-200 rounded-xl text-center">
         <p class="text-sm text-green-700 font-medium flex items-center justify-center gap-2"><i data-lucide="check-circle" class="w-4 h-4"></i> Pesan Anda berhasil terkirim! Kami akan segera menghubungi Anda.</p>
        </div>
       </form>
      </div>
     </div>
    </div>
   </section><!-- FOOTER -->
   <footer class="w-full bg-dark text-white py-12">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
     <div class="flex flex-col md:flex-row items-center justify-between gap-6">
      <div class="flex items-center gap-3">
       <svg width="28" height="28" viewbox="0 0 36 36"><circle cx="18" cy="18" r="16" fill="none" stroke="#FBBF24" stroke-width="2" /> <circle cx="18" cy="18" r="8" fill="#FBBF24" /> <circle cx="18" cy="18" r="4" fill="#1a1a1a" />
       </svg><span class="font-display font-bold tracking-widest text-sm">ZEISS</span> <span class="text-gray-500 text-xs">Atlas Series</span>
      </div>
      <p class="text-gray-400 text-sm text-center">© 2025 Atlas of Diabetic Retinopathy. Educational purposes only.</p>
      <div class="flex items-center gap-4"><a href="#hero" class="text-gray-400 hover:text-gold-400 transition-colors text-sm">Home</a> <a href="#pathology" class="text-gray-400 hover:text-gold-400 transition-colors text-sm">Pathology</a> <a href="#stages" class="text-gray-400 hover:text-gold-400 transition-colors text-sm">Stages</a> <a href="#quiz" class="text-gray-400 hover:text-gold-400 transition-colors text-sm">Quiz</a>
      </div>
     </div>
    </div>
   </footer>
  </div><!-- end app-wrapper -->
  <script>
// ========== QUIZ DATA ==========
const quizData = [
  {
    question: "What is the earliest clinical sign of Non-Proliferative Diabetic Retinopathy (NPDR)?",
    options: ["Neovascularization", "Microaneurysms", "Vitreous hemorrhage", "Cotton wool spots"],
    correct: 1,
    explanation: "Microaneurysms — tiny outpouchings of weakened retinal capillaries — are the hallmark earliest sign of NPDR."
  },
  {
    question: "What does DME stand for?",
    options: ["Diabetic Macular Erosion", "Diabetic Macular Edema", "Degenerative Macular Ectasia", "Diabetic Membrane Effusion"],
    correct: 1,
    explanation: "Diabetic Macular Edema (DME) is swelling in the macula caused by fluid leakage from damaged blood vessels."
  },
  {
    question: "What is the 4-2-1 rule used to diagnose?",
    options: ["Mild NPDR", "Diabetic Macular Edema", "Severe NPDR", "Proliferative DR"],
    correct: 2,
    explanation: "The 4-2-1 rule: hemorrhages in all 4 quadrants, OR venous beading in ≥2 quadrants, OR IRMA in ≥1 quadrant = Severe NPDR."
  },
  {
    question: "What is the key feature of Proliferative Diabetic Retinopathy (PDR)?",
    options: ["Microaneurysms only", "Macular edema", "Neovascularization (abnormal new vessel growth)", "Retinal detachment only"],
    correct: 2,
    explanation: "PDR is characterized by neovascularization — growth of fragile, abnormal blood vessels on the retina surface and vitreous."
  },
  {
    question: "Which part of the retina is responsible for sharp, central vision?",
    options: ["Optic disc", "Peripheral retina", "Macula", "Vitreous body"],
    correct: 2,
    explanation: "The macula is the central area of the retina responsible for detailed, central vision used in reading and recognizing faces."
  },
  {
    question: "What percentage of severe vision loss can be prevented with timely treatment?",
    options: ["50%", "75%", "85%", "Up to 95%"],
    correct: 3,
    explanation: "Studies show that timely intervention with laser therapy or anti-VEGF injections can prevent up to 95% of severe vision loss."
  }
];

let currentQ = 0, score = 0, answered = false;

function renderQuiz() {
  const q = quizData[currentQ];
  document.getElementById('quiz-q-num').textContent = currentQ + 1;
  document.getElementById('quiz-question').textContent = q.question;
  document.getElementById('quiz-progress-text').textContent = `Question ${currentQ + 1} of ${quizData.length}`;
  document.getElementById('quiz-progress-bar').style.width = `${((currentQ + 1) / quizData.length) * 100}%`;
  document.getElementById('quiz-score-text').textContent = `Score: ${score}`;

  const optionsDiv = document.getElementById('quiz-options');
  optionsDiv.innerHTML = '';
  q.options.forEach((opt, i) => {
    const btn = document.createElement('button');
    btn.className = 'quiz-option w-full text-left p-4 rounded-xl flex items-center gap-3 text-sm sm:text-base';
    btn.innerHTML = `<span class="flex-shrink-0 w-8 h-8 rounded-lg bg-gray-100 flex items-center justify-center font-semibold text-sm text-gray-600">${String.fromCharCode(65 + i)}</span><span>${opt}</span>`;
    btn.addEventListener('click', () => selectAnswer(i));
    optionsDiv.appendChild(btn);
  });

  document.getElementById('quiz-feedback').classList.add('hidden');
  document.getElementById('quiz-next-btn').classList.add('hidden');
  document.getElementById('quiz-restart-btn').classList.add('hidden');
  document.getElementById('quiz-card').classList.remove('hidden');
  document.getElementById('quiz-result').classList.add('hidden');
  answered = false;
  lucide.createIcons();
}

function selectAnswer(idx) {
  if (answered) return;
  answered = true;
  const q = quizData[currentQ];
  const options = document.querySelectorAll('.quiz-option');
  options.forEach((opt, i) => {
    if (i === q.correct) opt.classList.add('correct');
    else if (i === idx && idx !== q.correct) opt.classList.add('incorrect');
    opt.style.pointerEvents = 'none';
  });

  if (idx === q.correct) score++;
  document.getElementById('quiz-score-text').textContent = `Score: ${score}`;

  const fb = document.getElementById('quiz-feedback');
  const fbText = document.getElementById('quiz-feedback-text');
  fb.classList.remove('hidden');
  if (idx === q.correct) {
    fb.className = 'p-4 rounded-xl bg-green-50 border border-green-200';
    fbText.innerHTML = `<span class="text-green-700">✓ Correct! ${q.explanation}</span>`;
  } else {
    fb.className = 'p-4 rounded-xl bg-red-50 border border-red-200';
    fbText.innerHTML = `<span class="text-red-700">✗ Incorrect. ${q.explanation}</span>`;
  }

  if (currentQ < quizData.length - 1) {
    document.getElementById('quiz-next-btn').classList.remove('hidden');
  } else {
    setTimeout(showResult, 1200);
  }
}

function showResult() {
  document.getElementById('quiz-card').classList.add('hidden');
  document.getElementById('quiz-result').classList.remove('hidden');
  document.getElementById('quiz-result-text').textContent = `You scored ${score} out of ${quizData.length}`;
  const pct = (score / quizData.length) * 100;
  let msg = '';
  if (pct === 100) msg = '🎉 Perfect! You have an excellent understanding of diabetic retinopathy!';
  else if (pct >= 70) msg = '👏 Great job! You have a solid grasp of the fundamentals.';
  else if (pct >= 50) msg = '📚 Good effort! Review the material above to strengthen your knowledge.';
  else msg = '💡 Keep studying! Revisit the disease stages section for a refresher.';
  document.getElementById('quiz-result-msg').textContent = msg;
  lucide.createIcons();
}

document.getElementById('quiz-next-btn').addEventListener('click', () => { currentQ++; renderQuiz(); });
document.getElementById('quiz-restart-btn').addEventListener('click', () => { currentQ = 0; score = 0; renderQuiz(); });
document.getElementById('quiz-retry-btn').addEventListener('click', () => { currentQ = 0; score = 0; renderQuiz(); });

renderQuiz();

// ========== CONTACT FORM ==========
document.getElementById('contact-form').addEventListener('submit', function(e) {
  e.preventDefault();
  const btn = document.getElementById('cf-submit');
  btn.disabled = true;
  btn.innerHTML = '<span class="animate-pulse">Mengirim...</span>';
  setTimeout(() => {
    document.getElementById('cf-success').classList.remove('hidden');
    btn.innerHTML = '<i data-lucide="check" class="w-4 h-4"></i> Terkirim!';
    btn.classList.remove('bg-gold-500', 'hover:bg-gold-600');
    btn.classList.add('bg-green-500');
    lucide.createIcons();
    this.reset();
    setTimeout(() => {
      document.getElementById('cf-success').classList.add('hidden');
      btn.disabled = false;
      btn.innerHTML = '<i data-lucide="send" class="w-4 h-4"></i> Kirim Pesan';
      btn.classList.remove('bg-green-500');
      btn.classList.add('bg-gold-500', 'hover:bg-gold-600');
      lucide.createIcons();
    }, 4000);
  }, 1500);
});

// ========== MOBILE MENU ==========
document.getElementById('mobile-menu-btn').addEventListener('click', () => {
  const menu = document.getElementById('mobile-menu');
  menu.classList.toggle('hidden');
});
document.querySelectorAll('#mobile-menu a').forEach(a => {
  a.addEventListener('click', () => document.getElementById('mobile-menu').classList.add('hidden'));
});

// ========== INTERSECTION OBSERVER ==========
const obs = new IntersectionObserver((entries) => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      entry.target.classList.add('obs-visible');
    }
  });
}, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });

document.querySelectorAll('.obs-hidden').forEach(el => obs.observe(el));

// ========== NAVBAR SCROLL ==========
let lastScroll = 0;
const navbar = document.getElementById('navbar');
document.getElementById('app-wrapper').addEventListener('scroll', function() {
  const st = this.scrollTop;
  if (st > 100) {
    navbar.style.background = 'rgba(255,253,247,0.95)';
    navbar.style.boxShadow = '0 1px 3px rgba(0,0,0,0.06)';
  } else {
    navbar.style.background = 'rgba(255,253,247,0.85)';
    navbar.style.boxShadow = 'none';
  }
  lastScroll = st;
});

// ========== LUCIDE INIT ==========
lucide.createIcons();

// ========== ELEMENT SDK ==========
const defaultConfig = {
  hero_title: 'Atlas of Diabetic Retinopathy',
  hero_subtitle: 'Visual and pathophysiologic correlation of fundus and macular OCT Findings',
  contact_phone: '+62 21 1234 5678',
  contact_email: 'info@diabeticretinopathy.edu',
  background_color: '#1a1a1a',
  surface_color: '#ffffff',
  text_color: '#1a1a1a',
  accent_color: '#FBBF24',
  secondary_accent: '#D97706',
  font_family: 'Playfair Display',
  font_size: 16
};

async function onConfigChange(config) {
  const c = { ...defaultConfig, ...config };

  // Text updates
  const heroTitle = document.getElementById('hero-title');
  if (heroTitle) heroTitle.innerHTML = `Atlas of <br><span class="text-gold-400">${c.hero_title.replace('Atlas of ', '').replace('Diabetic Retinopathy', 'Diabetic Retinopathy')}</span>`;

  const heroSub = document.getElementById('hero-subtitle');
  if (heroSub) heroSub.textContent = c.hero_subtitle;

  const phone = document.getElementById('contact-phone');
  if (phone) phone.textContent = c.contact_phone;

  const email = document.getElementById('contact-email');
  if (email) email.textContent = c.contact_email;

  // Font
  const customFont = c.font_family || defaultConfig.font_family;
  const baseStack = 'Georgia, serif';
  document.querySelectorAll('.font-display').forEach(el => {
    el.style.fontFamily = `${customFont}, ${baseStack}`;
  });

  // Font size scaling
  const base = c.font_size || defaultConfig.font_size;
  document.querySelectorAll('h1').forEach(el => el.style.fontSize = '');
  document.querySelectorAll('h2').forEach(el => el.style.fontSize = `${base * 2.5}px`);
  document.querySelectorAll('h3').forEach(el => el.style.fontSize = `${base * 1.4}px`);
  document.querySelectorAll('p, span, label, a, button').forEach(el => {
    if (!el.closest('svg')) el.style.fontSize = '';
  });

  // Colors
  document.getElementById('hero').style.background = `linear-gradient(135deg, ${c.background_color} 0%, #2d2418 40%, ${c.background_color} 100%)`;

  document.querySelectorAll('.stage-card, #contact .bg-white').forEach(el => {
    el.style.backgroundColor = c.surface_color;
  });

  document.querySelectorAll('.stage-card h3, #pathology h3, .font-display').forEach(el => {
    if (el.tagName === 'H3' || el.tagName === 'H2') el.style.color = c.text_color;
  });

  // Accent color for key elements
  document.querySelectorAll('.bg-gold-400, .bg-gold-500').forEach(el => {
    if (el.tagName === 'BUTTON' || el.tagName === 'A') el.style.backgroundColor = c.accent_color;
  });
  document.querySelectorAll('.text-gold-400').forEach(el => {
    el.style.color = c.accent_color;
  });
}

window.elementSdk.init({
  defaultConfig,
  onConfigChange,
  mapToCapabilities: (config) => ({
    recolorables: [
      { get: () => config.background_color || defaultConfig.background_color, set: (v) => { config.background_color = v; window.elementSdk.setConfig({ background_color: v }); } },
      { get: () => config.surface_color || defaultConfig.surface_color, set: (v) => { config.surface_color = v; window.elementSdk.setConfig({ surface_color: v }); } },
      { get: () => config.text_color || defaultConfig.text_color, set: (v) => { config.text_color = v; window.elementSdk.setConfig({ text_color: v }); } },
      { get: () => config.accent_color || defaultConfig.accent_color, set: (v) => { config.accent_color = v; window.elementSdk.setConfig({ accent_color: v }); } },
      { get: () => config.secondary_accent || defaultConfig.secondary_accent, set: (v) => { config.secondary_accent = v; window.elementSdk.setConfig({ secondary_accent: v }); } }
    ],
    borderables: [],
    fontEditable: {
      get: () => config.font_family || defaultConfig.font_family,
      set: (v) => { config.font_family = v; window.elementSdk.setConfig({ font_family: v }); }
    },
    fontSizeable: {
      get: () => config.font_size || defaultConfig.font_size,
      set: (v) => { config.font_size = v; window.elementSdk.setConfig({ font_size: v }); }
    }
  }),
  mapToEditPanelValues: (config) => new Map([
    ['hero_title', config.hero_title || defaultConfig.hero_title],
    ['hero_subtitle', config.hero_subtitle || defaultConfig.hero_subtitle],
    ['contact_phone', config.contact_phone || defaultConfig.contact_phone],
    ['contact_email', config.contact_email || defaultConfig.contact_email]
  ])
});
</script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9e4fa16b36a84adc',t:'MTc3NDk2MzAwNy4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>