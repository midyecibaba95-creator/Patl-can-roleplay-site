<!DOCTYPE html>
<html lang="tr" class="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PATLICAN ROLEPLAY — MTA: San Andreas</title>
    
    <!-- Google Fonts: Anton (Display), Plus Jakarta Sans (UI), JetBrains Mono (Code/IP) -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Anton&family=JetBrains+Mono:wght@400;600;700&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>

    <script>
        tailwind.config = {
            darkMode: 'class',
            theme: {
                extend: {
                    fontFamily: {
                        display: ['Anton', 'sans-serif'],
                        sans: ['Plus Jakarta Sans', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        obsidian: '#09090d',
                        surface: '#111118',
                        surfaceLight: '#181822',
                        brandCrimson: '#e11d48',
                        brandViolet: '#7c3aed',
                        brandAmber: '#f59e0b',
                    }
                }
            }
        }
    </script>

    <style>
        body {
            background-color: #09090d;
            color: #f4f4f6;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
        }

        /* Custom Scrollbar */
        ::-webkit-scrollbar {
            width: 8px;
        }
        ::-webkit-scrollbar-track {
            background: #09090d;
        }
        ::-webkit-scrollbar-thumb {
            background: #272736;
            border-radius: 4px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #e11d48;
        }

        /* Retro Sunset & Los Santos Backdrop */
        .hero-backdrop {
            background: 
                radial-gradient(circle at 50% 42%, rgba(245, 158, 11, 0.22) 0%, rgba(225, 29, 72, 0.25) 28%, rgba(124, 58, 237, 0.18) 52%, rgba(9, 9, 13, 0.98) 78%),
                linear-gradient(180deg, #12091c 0%, #09090d 100%);
        }

        .sunset-disc {
            background: linear-gradient(180deg, #fbbf24 0%, #f97316 38%, #e11d48 75%, #7c3aed 100%);
            box-shadow: 0 0 110px rgba(225, 29, 72, 0.45);
        }

        .hero-title-gradient {
            background: linear-gradient(180deg, #ffffff 35%, #fbcfe8 75%, #f43f5e 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 12px 32px rgba(0, 0, 0, 0.85));
        }

        /* Glassmorphism */
        .glass-panel {
            background: rgba(17, 17, 24, 0.82);
            backdrop-filter: blur(16px);
            -webkit-backdrop-filter: blur(16px);
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        .glass-card {
            background: linear-gradient(145deg, rgba(24, 24, 34, 0.7) 0%, rgba(15, 15, 22, 0.9) 100%);
            border: 1px solid rgba(255, 255, 255, 0.07);
            transition: all 0.22s ease;
        }

        .glass-card:hover {
            border-color: rgba(225, 29, 72, 0.35);
            transform: translateY(-2px);
        }

        .nav-skew {
            transform: skewX(-12deg);
        }
        .nav-skew-inner {
            transform: skewX(12deg);
        }

        /* Subtle Scanline Overlay */
        .scanlines {
            background: repeating-linear-gradient(
                to bottom,
                transparent 0px,
                transparent 3px,
                rgba(0, 0, 0, 0.16) 4px
            );
        }
    </style>
</head>
<body class="min-h-screen flex flex-col selection:bg-rose-600 selection:text-white">

    <!-- Toast Notification Container -->
    <div id="toast-container" class="fixed bottom-6 right-6 z-50 flex flex-col gap-3 pointer-events-none"></div>

    <!-- TOP NAVIGATION BAR -->
    <header class="sticky top-0 z-40 glass-panel border-b border-white/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-18 py-3 flex items-center justify-between gap-4">
            
            <!-- Brand Logo -->
            <button onclick="switchTab('home')" class="flex items-center gap-3 text-left group focus:outline-none">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-rose-600 via-purple-700 to-amber-500 p-[1px] shadow-lg shadow-rose-600/20">
                    <div class="w-full h-full bg-obsidian rounded-[11px] flex items-center justify-center">
                        <i data-lucide="sparkles" class="w-5 h-5 text-rose-500 group-hover:rotate-12 transition-transform"></i>
                    </div>
                </div>
                <div>
                    <div class="font-display text-2xl tracking-wider leading-none text-white">PATLICAN</div>
                    <div class="text-[10px] font-bold tracking-[0.28em] text-rose-400 uppercase mt-0.5">ROLEPLAY</div>
                </div>
            </button>

            <!-- Primary Nav Links (Desktop) -->
            <nav class="hidden lg:flex items-center gap-1.5">
                <button data-nav="home" onclick="switchTab('home')" class="nav-btn px-4 py-2 rounded-lg text-xs font-extrabold tracking-wider uppercase transition-all bg-rose-600 text-white shadow-lg shadow-rose-600/25">
                    OYUNA BAŞLA
                </button>
                <button data-nav="forum" onclick="switchTab('forum')" class="nav-btn px-3.5 py-2 rounded-lg text-xs font-bold tracking-wider uppercase text-zinc-400 hover:text-white hover:bg-white/5 transition-all flex items-center gap-1">
                    FORUM <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 opacity-60"></i>
                </button>
                <button data-nav="ucp" onclick="switchTab('ucp')" class="nav-btn px-3.5 py-2 rounded-lg text-xs font-bold tracking-wider uppercase text-zinc-400 hover:text-white hover:bg-white/5 transition-all flex items-center gap-1">
                    UCP <i data-lucide="arrow-up-right" class="w-3.5 h-3.5 opacity-60"></i>
                </button>
                <button data-nav="news" onclick="switchTab('news')" class="nav-btn px-3.5 py-2 rounded-lg text-xs font-bold tracking-wider uppercase text-zinc-400 hover:text-white hover:bg-white/5 transition-all">
                    ŞEHİR HABERLERİ
                </button>
                <button data-nav="support" onclick="switchTab('support')" class="nav-btn px-3.5 py-2 rounded-lg text-xs font-bold tracking-wider uppercase text-zinc-400 hover:text-white hover:bg-white/5 transition-all">
                    DESTEK
                </button>
                <button data-nav="leaderboard" onclick="switchTab('leaderboard')" class="nav-btn px-3.5 py-2 rounded-lg text-xs font-bold tracking-wider uppercase text-zinc-400 hover:text-white hover:bg-white/5 transition-all">
                    SIRALAMA
                </button>
            </nav>

            <!-- Right Status & Account Controls -->
            <div class="flex items-center gap-3">
                <!-- Online Counter Pill (Strict 0 initial state, no fake bots) -->
                <div onclick="switchTab('leaderboard')" class="cursor-pointer hidden sm:flex items-center gap-2.5 px-3.5 py-2 rounded-xl bg-white/[0.04] border border-white/10 hover:border-white/20 transition">
                    <span class="relative flex h-2.5 w-2.5">
                        <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-amber-400 opacity-75"></span>
                        <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-amber-500"></span>
                    </span>
                    <span class="font-mono text-xs font-bold text-white" id="header-online-count">0</span>
                    <span class="text-[11px] font-bold tracking-wider text-zinc-400 uppercase">ÇEVRİMİÇİ</span>
                </div>

                <!-- Auth / User Action Button -->
                <div id="header-auth-area">
                    <button onclick="openAuthModal()" class="flex items-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-xs tracking-wider uppercase shadow-lg shadow-emerald-600/20 transition">
                        <i data-lucide="user-check" class="w-4 h-4"></i>
                        <span>GİRİŞ / KAYIT</span>
                    </button>
                </div>

                <!-- Mobile Menu Toggle -->
                <button onclick="toggleMobileMenu()" class="lg:hidden p-2.5 rounded-xl bg-white/5 text-zinc-300 hover:text-white">
                    <i data-lucide="menu" class="w-5 h-5"></i>
                </button>
            </div>
        </div>

        <!-- Mobile Dropdown Navigation -->
        <div id="mobile-menu" class="hidden lg:hidden border-t border-white/10 bg-surface px-4 py-3 space-y-1.5">
            <button onclick="switchTab('home'); toggleMobileMenu()" class="w-full text-left px-3 py-2.5 rounded-lg text-xs font-bold uppercase text-white bg-white/5">Oyuna Başla</button>
            <button onclick="switchTab('forum'); toggleMobileMenu()" class="w-full text-left px-3 py-2.5 rounded-lg text-xs font-bold uppercase text-zinc-300 hover:bg-white/5">Forum (IC / OOC)</button>
            <button onclick="switchTab('ucp'); toggleMobileMenu()" class="w-full text-left px-3 py-2.5 rounded-lg text-xs font-bold uppercase text-zinc-300 hover:bg-white/5">UCP & Mal Varlığı</button>
            <button onclick="switchTab('news'); toggleMobileMenu()" class="w-full text-left px-3 py-2.5 rounded-lg text-xs font-bold uppercase text-zinc-300 hover:bg-white/5">Şehir Haberleri</button>
            <button onclick="switchTab('support'); toggleMobileMenu()" class="w-full text-left px-3 py-2.5 rounded-lg text-xs font-bold uppercase text-zinc-300 hover:bg-white/5">Canlı Destek Hattı</button>
            <button onclick="switchTab('leaderboard'); toggleMobileMenu()" class="w-full text-left px-3 py-2.5 rounded-lg text-xs font-bold uppercase text-zinc-300 hover:bg-white/5">Vatandaş Sıralaması</button>
        </div>
    </header>

    <!-- MAIN CONTENT ROUTER -->
    <main class="flex-1">

        <!-- ==================== 1. HOME / HERO VIEW ==================== -->
        <section id="view-home" class="view-section">
            <!-- Hero Banner Inspired by Reference Screenshot -->
            <div class="relative min-h-[640px] lg:min-h-[710px] hero-backdrop flex flex-col justify-between overflow-hidden border-b border-white/10">
                
                <!-- Retro Synthwave Sun & Palm Silhouette SVG Art -->
                <div class="absolute inset-0 pointer-events-none flex items-center justify-center overflow-hidden">
                    <!-- Glowing Sunset Circle -->
                    <div class="w-[340px] h-[340px] sm:w-[460px] sm:h-[460px] rounded-full sunset-disc opacity-90 -translate-y-12 relative overflow-hidden">
                        <!-- Retro Horizontal Stripes at Bottom of Sun -->
                        <div class="absolute bottom-0 inset-x-0 h-2/5 flex flex-col justify-end gap-2.5 pb-4">
                            <div class="h-1.5 bg-obsidian/70 w-full"></div>
                            <div class="h-2 bg-obsidian/75 w-full"></div>
                            <div class="h-2.5 bg-obsidian/80 w-full"></div>
                            <div class="h-3.5 bg-obsidian/90 w-full"></div>
                            <div class="h-5 bg-obsidian w-full"></div>
                        </div>
                    </div>

                    <!-- Palm Trees & Los Santos Skyline Silhouette SVG -->
                    <svg class="absolute bottom-0 w-full max-w-7xl h-80 text-obsidian opacity-95" viewBox="0 0 1440 320" fill="currentColor" preserveAspectRatio="none">
                        <!-- Downtown LS Skyline Silhouettes -->
                        <rect x="180" y="150" width="45" height="170" />
                        <rect x="235" y="110" width="55" height="210" />
                        <rect x="300" y="175" width="40" height="145" />
                        <rect x="520" y="135" width="48" height="185" />
                        <rect x="575" y="95" width="62" height="225" rx="4" />
                        <rect x="645" y="145" width="42" height="175" />
                        <rect x="880" y="160" width="50" height="160" />
                        <rect x="940" y="120" width="58" height="200" />
                        <rect x="1120" y="155" width="46" height="165" />
                        <!-- Ground Horizon -->
                        <path d="M0,240 Q360,220 720,235 T1440,230 L1440,320 L0,320 Z" />
                    </svg>

                    <!-- Left & Right Palm Silhouettes -->
                    <svg class="hidden md:block absolute left-0 bottom-0 h-[460px] w-72 text-[#07070b]" viewBox="0 0 200 400" fill="currentColor">
                        <path d="M25,400 Q45,240 70,120 L82,122 Q58,245 42,400 Z" />
                        <path d="M75,122 Q20,95 0,130 Q35,115 72,128 Z" />
                        <path d="M75,122 Q15,135 5,175 Q38,145 74,130 Z" />
                        <path d="M76,120 Q55,60 15,75 Q50,82 74,122 Z" />
                        <path d="M78,120 Q115,65 155,88 Q115,92 80,123 Z" />
                        <path d="M79,123 Q135,110 165,148 Q125,128 79,128 Z" />
                    </svg>
                    <svg class="hidden md:block absolute right-0 bottom-0 h-[460px] w-72 text-[#07070b] scale-x-[-1]" viewBox="0 0 200 400" fill="currentColor">
                        <path d="M25,400 Q45,240 70,120 L82,122 Q58,245 42,400 Z" />
                        <path d="M75,122 Q20,95 0,130 Q35,115 72,128 Z" />
                        <path d="M75,122 Q15,135 5,175 Q38,145 74,130 Z" />
                        <path d="M76,120 Q55,60 15,75 Q50,82 74,122 Z" />
                        <path d="M78,120 Q115,65 155,88 Q115,92 80,123 Z" />
                        <path d="M79,123 Q135,110 165,148 Q125,128 79,128 Z" />
                    </svg>

                    <div class="absolute inset-0 scanlines opacity-40"></div>
                </div>

                <!-- Center Giant Typography -->
                <div class="relative z-10 max-w-7xl mx-auto px-4 pt-16 sm:pt-24 text-center flex flex-col items-center">
                    <div class="inline-flex items-center gap-2.5 px-4 py-1.5 rounded-full bg-black/50 border border-white/15 backdrop-blur-md mb-4">
                        <span class="w-1.5 h-1.5 rounded-full bg-rose-500"></span>
                        <span class="text-[11px] sm:text-xs font-extrabold tracking-[0.35em] text-zinc-200 uppercase">MTA: SAN ANDREAS • ROLEPLAY</span>
                        <span class="w-1.5 h-1.5 rounded-full bg-amber-400"></span>
                    </div>

                    <h1 class="font-display text-[5.2rem] sm:text-[8.5rem] lg:text-[11.5rem] leading-[0.88] tracking-tight uppercase hero-title-gradient select-none">
                        PATLICAN
                    </h1>
                </div>

                <!-- Bottom Action Card (Matching Screenshot Layout) -->
                <div class="relative z-20 max-w-5xl w-full mx-auto px-4 pb-10 mt-10">
                    <div class="glass-panel rounded-2xl p-6 sm:p-8 shadow-2xl shadow-black/80 border border-white/10">
                        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6 pb-6 border-b border-white/10">
                            <div>
                                <h2 class="font-display text-2xl sm:text-4xl tracking-wide uppercase text-white">
                                    LOS SANTOS'TA <span class="text-amber-400">KENDİ HİKAYENİ YAZ.</span>
                                </h2>
                                <p class="text-xs sm:text-sm text-zinc-400 mt-1">
                                    Gerçekçi ekonomi, Amerikan roleplay kültürü ve oyun içi sistemlerle tam senkronize web portalı.
                                </p>
                            </div>
                            <div class="flex flex-wrap items-center gap-3">
                                <button onclick="connectMtaServer()" class="px-6 py-3.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-xs tracking-wider uppercase flex items-center gap-2 shadow-lg shadow-rose-600/30 transition">
                                    <i data-lucide="play" class="w-4 h-4 fill-current"></i>
                                    ŞİMDİ OYNA
                                </button>
                                <button onclick="switchTab('forum')" class="px-5 py-3.5 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 text-zinc-200 font-bold text-xs tracking-wider uppercase flex items-center gap-2 transition">
                                    <i data-lucide="briefcase" class="w-4 h-4 text-amber-400"></i>
                                    BİRLİK & MESLEKLER
                                </button>
                            </div>
                        </div>

                        <!-- Bottom Telemetry Bar -->
                        <div class="pt-5 flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                            <!-- Live Player Count (0 until connected) -->
                            <div class="flex items-center gap-3.5">
                                <span class="relative flex h-3 w-3">
                                    <span class="relative inline-flex rounded-full h-3 w-3 bg-amber-500"></span>
                                </span>
                                <span class="font-display text-3xl text-white leading-none" id="hero-online-count">0</span>
                                <div class="text-[11px] font-extrabold tracking-wider uppercase leading-tight text-zinc-400">
                                    OYUNCU<br><span class="text-zinc-500">ŞU AN ŞEHİRDE</span>
                                </div>
                            </div>

                            <!-- Copyable Server IP Box & Direct Launch -->
                            <div class="flex flex-wrap items-center gap-3">
                                <div class="flex items-center justify-between gap-4 px-4 py-2.5 rounded-xl bg-black/60 border border-white/10">
                                    <div>
                                        <div class="text-[10px] font-bold tracking-widest text-zinc-500 uppercase">SUNUCU IP ADRESİ</div>
                                        <div id="server-ip-text" class="font-mono text-xs sm:text-sm font-bold text-zinc-200">mtasa://185.00.00.00:22003</div>
                                    </div>
                                    <button onclick="copyServerIp()" title="IP Kopyala" class="p-2 rounded-lg bg-white/5 hover:bg-white/10 text-zinc-300 hover:text-white transition">
                                        <i data-lucide="copy" class="w-4 h-4"></i>
                                    </button>
                                </div>

                                <button onclick="connectMtaServer()" class="px-5 py-3.5 rounded-xl bg-gradient-to-r from-rose-600 to-purple-700 hover:from-rose-500 hover:to-purple-600 text-white font-extrabold text-xs tracking-wider uppercase flex items-center gap-2 shadow-lg shadow-purple-900/30 transition">
                                    <i data-lucide="radio" class="w-4 h-4"></i>
                                    SUNUCUYA BAĞLAN
                                </button>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Feature Overview Cards + Firebase Beta Status Banner -->
            <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-14 space-y-10">
                <!-- Beta Infrastructure Info Strip -->
                <div class="rounded-2xl bg-gradient-to-r from-purple-950/50 via-surface to-rose-950/40 border border-purple-500/20 p-5 flex flex-col md:flex-row items-start md:items-center justify-between gap-4">
                    <div class="flex items-start sm:items-center gap-4">
                        <div class="p-3 rounded-xl bg-purple-500/10 border border-purple-500/30 text-purple-400 shrink-0">
                            <i data-lucide="database" class="w-6 h-6"></i>
                        </div>
                        <div>
                            <div class="flex items-center gap-2">
                                <span class="text-xs font-extrabold uppercase tracking-wider text-purple-300">BETA SÜRÜMÜ • YEREL MOD AKTİF</span>
                                <span class="px-2 py-0.5 rounded text-[10px] font-mono bg-amber-500/20 text-amber-300 border border-amber-500/30">v0.9-beta</span>
                            </div>
                            <p class="text-xs sm:text-sm text-zinc-400 mt-1">
                                Site şu an GitHub önizleme modundadır ve sahte bot verisi içermez. Kendi Amerikan RP karakterinle giriş yaparak forum, haberler ve destek sistemini canlı test edebilirsin.
                            </p>
                        </div>
                    </div>
                    <button onclick="openFirebaseGuideModal()" class="shrink-0 px-4 py-2.5 rounded-xl bg-white/5 hover:bg-white/10 border border-white/10 text-xs font-bold text-white flex items-center gap-2 transition">
                        <i data-lucide="code-2" class="w-4 h-4 text-amber-400"></i>
                        Firebase & MTA API Şeması
                    </button>
                </div>

                <!-- 4 Core Portal Modules Grid -->
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-5">
                    <div onclick="switchTab('forum')" class="glass-card rounded-2xl p-6 cursor-pointer group">
                        <div class="w-12 h-12 rounded-xl bg-rose-500/10 border border-rose-500/20 flex items-center justify-center text-rose-500 mb-4 group-hover:scale-110 transition-transform">
                            <i data-lucide="messages-square" class="w-6 h-6"></i>
                        </div>
                        <h3 class="font-bold text-lg text-white">IC & OOC Forum</h3>
                        <p class="text-xs text-zinc-400 mt-2 leading-relaxed">
                            Birlik başvuruları, rol içi karakter hikayeleri ve sunucu duyuruları için entegre tartışma alanı.
                        </p>
                        <div class="mt-4 text-xs font-bold text-rose-400 flex items-center gap-1">
                            Foruma Git <i data-lucide="chevron-right" class="w-4 h-4"></i>
                        </div>
                    </div>

                    <div onclick="switchTab('ucp')" class="glass-card rounded-2xl p-6 cursor-pointer group">
                        <div class="w-12 h-12 rounded-xl bg-purple-500/10 border border-purple-500/20 flex items-center justify-center text-purple-400 mb-4 group-hover:scale-110 transition-transform">
                            <i data-lucide="shield-user" class="w-6 h-6"></i>
                        </div>
                        <h3 class="font-bold text-lg text-white">UCP & Mal Varlığı</h3>
                        <p class="text-xs text-zinc-400 mt-2 leading-relaxed">
                            Karakterinin banka bakiyesi, üzerindeki nakit, sahip olduğu evler (interiors) ve araç plakaları.
                        </p>
                        <div class="mt-4 text-xs font-bold text-purple-400 flex items-center gap-1">
                            Paneli Aç <i data-lucide="chevron-right" class="w-4 h-4"></i>
                        </div>
                    </div>

                    <div onclick="switchTab('news')" class="glass-card rounded-2xl p-6 cursor-pointer group">
                        <div class="w-12 h-12 rounded-xl bg-amber-500/10 border border-amber-500/20 flex items-center justify-center text-amber-400 mb-4 group-hover:scale-110 transition-transform">
                            <i data-lucide="newspaper" class="w-6 h-6"></i>
                        </div>
                        <h3 class="font-bold text-lg text-white">Weazel News</h3>
                        <p class="text-xs text-zinc-400 mt-2 leading-relaxed">
                            Los Santos belediye kararları, LSPD bültenleri ve şehirde yaşanan sıcak gelişmeler.
                        </p>
                        <div class="mt-4 text-xs font-bold text-amber-400 flex items-center gap-1">
                            Haberleri Oku <i data-lucide="chevron-right" class="w-4 h-4"></i>
                        </div>
                    </div>

                    <div onclick="switchTab('support')" class="glass-card rounded-2xl p-6 cursor-pointer group">
                        <div class="w-12 h-12 rounded-xl bg-emerald-500/10 border border-emerald-500/20 flex items-center justify-center text-emerald-400 mb-4 group-hover:scale-110 transition-transform">
                            <i data-lucide="life-buoy" class="w-6 h-6"></i>
                        </div>
                        <h3 class="font-bold text-lg text-white">Canlı Destek Hattı</h3>
                        <p class="text-xs text-zinc-400 mt-2 leading-relaxed">
                            Kural ihlali bildirimleri, teknik sorunlar ve varlık talepleri için kanıtlı ticket sistemi.
                        </p>
                        <div class="mt-4 text-xs font-bold text-emerald-400 flex items-center gap-1">
                            Talep Oluştur <i data-lucide="chevron-right" class="w-4 h-4"></i>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 2. FORUM VIEW ==================== -->
        <section id="view-forum" class="view-section hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
                <div>
                    <span class="text-xs font-bold tracking-widest text-rose-500 uppercase">TOPLULUK & ROL ALANI</span>
                    <h2 class="font-display text-4xl text-white tracking-wide uppercase mt-1">PATLICAN ROLEPLAY FORUM</h2>
                </div>
                <button onclick="openNewThreadModal()" class="px-5 py-3 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-xs tracking-wider uppercase flex items-center gap-2 shadow-lg shadow-rose-600/25 transition self-start">
                    <i data-lucide="plus" class="w-4 h-4"></i>
                    YENİ KONU AÇ
                </button>
            </div>

            <!-- Category Tabs -->
            <div class="flex flex-wrap items-center gap-2 mb-6">
                <button onclick="filterForum('ALL')" class="forum-cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-rose-600 text-white" data-cat="ALL">Tümü</button>
                <button onclick="filterForum('Duyurular')" class="forum-cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-surfaceLight text-zinc-400 hover:text-white" data-cat="Duyurular">Duyurular</button>
                <button onclick="filterForum('IC - Rol İçi')" class="forum-cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-surfaceLight text-zinc-400 hover:text-white" data-cat="IC - Rol İçi">IC - Rol İçi</button>
                <button onclick="filterForum('OOC - Genel')" class="forum-cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-surfaceLight text-zinc-400 hover:text-white" data-cat="OOC - Genel">OOC - Genel</button>
                <button onclick="filterForum('Birlikler')" class="forum-cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-surfaceLight text-zinc-400 hover:text-white" data-cat="Birlikler">Birlikler (LSPD / LSMD / Çeteler)</button>
            </div>

            <!-- Forum Thread List or Empty State -->
            <div id="forum-list-container" class="space-y-3"></div>

            <!-- Single Thread Detail Drawer/View -->
            <div id="forum-detail-container" class="hidden glass-panel rounded-2xl p-6 sm:p-8 mt-4"></div>
        </section>

        <!-- ==================== 3. UCP & ASSET SHOWCASE VIEW ==================== -->
        <section id="view-ucp" class="view-section hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
                <div>
                    <span class="text-xs font-bold tracking-widest text-purple-400 uppercase">USER CONTROL PANEL</span>
                    <h2 class="font-display text-4xl text-white tracking-wide uppercase mt-1">KARAKTER & MAL VARLIĞI VİTRİNİ</h2>
                </div>
                <div class="flex items-center gap-2 px-4 py-2 rounded-xl bg-surfaceLight border border-white/10 text-xs font-mono text-zinc-400">
                    <span class="w-2 h-2 rounded-full bg-amber-500"></span>
                    <span>MTA MySQL / Firebase Senkronizasyonu Bekleniyor</span>
                </div>
            </div>

            <div id="ucp-content-area"></div>
        </section>

        <!-- ==================== 4. CITY NEWS (WEAZEL NEWS) VIEW ==================== -->
        <section id="view-news" class="view-section hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
                <div>
                    <span class="text-xs font-bold tracking-widest text-amber-400 uppercase">LOS SANTOS BASIN YAYIN</span>
                    <h2 class="font-display text-4xl text-white tracking-wide uppercase mt-1">WEAZEL NEWS • ŞEHİR HABERLERİ</h2>
                </div>
                <button onclick="openNewNewsModal()" class="px-5 py-3 rounded-xl bg-amber-500 hover:bg-amber-400 text-black font-extrabold text-xs tracking-wider uppercase flex items-center gap-2 shadow-lg shadow-amber-500/20 transition self-start">
                    <i data-lucide="pen-square" class="w-4 h-4"></i>
                    HABER YAYINLA
                </button>
            </div>

            <div id="news-grid-container" class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-6"></div>
        </section>

        <!-- ==================== 5. SUPPORT TICKETS VIEW ==================== -->
        <section id="view-support" class="view-section hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
                <div>
                    <span class="text-xs font-bold tracking-widest text-emerald-400 uppercase">7/24 YETKİLİ İLETİŞİM</span>
                    <h2 class="font-display text-4xl text-white tracking-wide uppercase mt-1">CANLI DESTEK HATTI (TICKET)</h2>
                </div>
                <button onclick="openNewTicketModal()" class="px-5 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-xs tracking-wider uppercase flex items-center gap-2 shadow-lg shadow-emerald-600/20 transition self-start">
                    <i data-lucide="ticket" class="w-4 h-4"></i>
                    DESTEK TALEBİ OLUŞTUR
                </button>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
                <!-- Ticket List -->
                <div class="lg:col-span-1 space-y-3" id="ticket-list-container"></div>
                
                <!-- Active Ticket Conversation -->
                <div class="lg:col-span-2 glass-panel rounded-2xl p-6 min-h-[380px] flex flex-col justify-between" id="ticket-chat-container">
                    <div class="h-full flex flex-col items-center justify-center text-center py-12">
                        <div class="w-14 h-14 rounded-2xl bg-white/5 flex items-center justify-center text-zinc-500 mb-3">
                            <i data-lucide="inbox" class="w-7 h-7"></i>
                        </div>
                        <p class="text-sm font-bold text-zinc-300">Görüntülenecek Destek Talebi Seçilmedi</p>
                        <p class="text-xs text-zinc-500 mt-1 max-w-sm">Sol menüden mevcut bir talebi seçebilir veya yeni bir destek bileti oluşturabilirsin.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ==================== 6. LEADERBOARD & ONLINE PLAYERS VIEW ==================== -->
        <section id="view-leaderboard" class="view-section hidden max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-10">
            <div class="flex flex-col md:flex-row md:items-center justify-between gap-4 mb-8">
                <div>
                    <span class="text-xs font-bold tracking-widest text-rose-400 uppercase">CANLI TELEMETRİ & EKONOMİ</span>
                    <h2 class="font-display text-4xl text-white tracking-wide uppercase mt-1">ŞEHİR DURUMU & EN ZENGİNLER</h2>
                </div>
                <button onclick="openFirebaseGuideModal()" class="px-4 py-2.5 rounded-xl bg-surfaceLight hover:bg-white/10 border border-white/10 text-xs font-bold text-zinc-200 flex items-center gap-2 self-start">
                    <i data-lucide="terminal" class="w-4 h-4 text-rose-400"></i>
                    MTA fetchRemote Bağlantı Kodu
                </button>
            </div>

            <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                <!-- Online Players Table (Empty State - No Bots) -->
                <div class="glass-panel rounded-2xl overflow-hidden">
                    <div class="p-5 border-b border-white/10 flex items-center justify-between">
                        <div class="flex items-center gap-2.5">
                            <span class="w-2.5 h-2.5 rounded-full bg-amber-500"></span>
                            <h3 class="font-bold text-base text-white">Şu An Şehirde Olan Vatandaşlar</h3>
                        </div>
                        <span class="font-mono text-xs px-2.5 py-1 rounded-lg bg-white/5 text-zinc-400">0 / 200</span>
                    </div>
                    <div class="p-10 text-center">
                        <div class="w-12 h-12 rounded-2xl bg-white/[0.03] border border-white/10 flex items-center justify-center text-zinc-500 mx-auto mb-3">
                            <i data-lucide="users" class="w-6 h-6"></i>
                        </div>
                        <p class="text-sm font-bold text-zinc-300">Şu an sunucuda aktif oyuncu görünmüyor</p>
                        <p class="text-xs text-zinc-500 mt-1 max-w-md mx-auto">
                            MTA sunucusu Firebase API ucuna veri gönderdiğinde online karakter adları, ping ve oynama süreleri burada otomatik listelenir.
                        </p>
                    </div>
                </div>

                <!-- Richest Citizens Table (Empty State - No Bots) -->
                <div class="glass-panel rounded-2xl overflow-hidden">
                    <div class="p-5 border-b border-white/10 flex items-center justify-between">
                        <div class="flex items-center gap-2.5">
                            <i data-lucide="landmark" class="w-5 h-5 text-amber-400"></i>
                            <h3 class="font-bold text-base text-white">En Zengin Vatandaşlar (Nakit + Banka)</h3>
                        </div>
                        <span class="text-[11px] font-bold uppercase tracking-wider text-zinc-500">Top 10</span>
                    </div>
                    <div class="p-10 text-center">
                        <div class="w-12 h-12 rounded-2xl bg-white/[0.03] border border-white/10 flex items-center justify-center text-zinc-500 mx-auto mb-3">
                            <i data-lucide="badge-dollar-sign" class="w-6 h-6"></i>
                        </div>
                        <p class="text-sm font-bold text-zinc-300">Ekonomi verisi henüz senkronize edilmedi</p>
                        <p class="text-xs text-zinc-500 mt-1 max-w-md mx-auto">
                            Sahte sıralama verisi eklenmemiştir. Gerçek oyuncu bakiyeleri veritabanı bağlandığında anlık güncellenecektir.
                        </p>
                    </div>
                </div>
            </div>
        </section>

    </main>

    <!-- FOOTER -->
    <footer class="border-t border-white/10 bg-surface/60 mt-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-8 flex flex-col sm:flex-row items-center justify-between gap-4">
            <div class="flex items-center gap-3">
                <span class="font-display text-xl tracking-wider text-white">PATLICAN ROLEPLAY</span>
                <span class="text-xs text-zinc-500">© 2026 • MTA: San Andreas Roleplay Portalı</span>
            </div>
            <div class="flex items-center gap-5 text-xs font-semibold text-zinc-400">
                <button onclick="switchTab('forum')" class="hover:text-white transition">Kurallar</button>
                <button onclick="switchTab('support')" class="hover:text-white transition">Destek</button>
                <button onclick="openFirebaseGuideModal()" class="hover:text-amber-400 transition">Geliştirici API</button>
            </div>
        </div>
    </footer>

    <!-- ==================== MODALS ==================== -->

    <!-- 1. AUTH / CHARACTER LOGIN MODAL -->
    <div id="modal-auth" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="glass-panel rounded-2xl max-w-md w-full p-6 sm:p-7 border border-white/15 relative">
            <button onclick="closeModal('modal-auth')" class="absolute top-5 right-5 text-zinc-400 hover:text-white">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            
            <div class="flex items-center gap-3 mb-5">
                <div class="w-10 h-10 rounded-xl bg-rose-600/20 border border-rose-500/30 flex items-center justify-center text-rose-500">
                    <i data-lucide="id-card" class="w-5 h-5"></i>
                </div>
                <div>
                    <h3 class="font-bold text-lg text-white">Karakter Oturumu Aç</h3>
                    <p class="text-xs text-zinc-400">Amerikan RP formatında karakter adını gir (İsim_Soyisim)</p>
                </div>
            </div>

            <form onsubmit="handleBetaLogin(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Karakter Adı (Firstname_Lastname)</label>
                    <input type="text" id="auth-char-name" required placeholder="Örn: Marcus_Vance" class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white font-mono focus:outline-none focus:border-rose-500">
                    <p class="text-[11px] text-zinc-500 mt-1">Kurallar gereği alt tire (_) ile ayrılmış Amerikan isim formatı kullanılmalıdır.</p>
                </div>

                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Beta Rolü / Birlik Yetkisi</label>
                    <select id="auth-role" class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-rose-500">
                        <option value="Civilian">Sivil Vatandaş (Civilian)</option>
                        <option value="LSPD">Los Santos Police Department (LSPD)</option>
                        <option value="Weazel News">Weazel News (Haber Yayın Yetkisi)</option>
                        <option value="Admin">Sunucu Yönetimi (Admin - Tam Yetki)</option>
                    </select>
                </div>

                <button type="submit" class="w-full py-3.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-xs tracking-wider uppercase shadow-lg shadow-rose-600/25 transition">
                    OTURUMU BAŞLAT
                </button>
            </form>
        </div>
    </div>

    <!-- 2. NEW FORUM THREAD MODAL -->
    <div id="modal-new-thread" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="glass-panel rounded-2xl max-w-lg w-full p-6 sm:p-7 border border-white/15 relative">
            <button onclick="closeModal('modal-new-thread')" class="absolute top-5 right-5 text-zinc-400 hover:text-white">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <h3 class="font-bold text-lg text-white mb-4">Yeni Forum Konusu Oluştur</h3>
            <form onsubmit="handleCreateThread(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Kategori</label>
                    <select id="thread-category" class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-rose-500">
                        <option value="IC - Rol İçi">IC - Rol İçi</option>
                        <option value="OOC - Genel">OOC - Genel</option>
                        <option value="Birlikler">Birlikler</option>
                        <option value="Duyurular">Duyurular</option>
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Konu Başlığı</label>
                    <input type="text" id="thread-title" required placeholder="Örn: Los Santos Police Department Akademi Alımları" class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-rose-500">
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">İçerik</label>
                    <textarea id="thread-body" rows="5" required placeholder="Konu detaylarını buraya yaz..." class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-rose-500"></textarea>
                </div>
                <button type="submit" class="w-full py-3.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-xs tracking-wider uppercase transition">
                    KONUYU YAYINLA
                </button>
            </form>
        </div>
    </div>

    <!-- 3. NEW CITY NEWS MODAL -->
    <div id="modal-new-news" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="glass-panel rounded-2xl max-w-lg w-full p-6 sm:p-7 border border-white/15 relative">
            <button onclick="closeModal('modal-new-news')" class="absolute top-5 right-5 text-zinc-400 hover:text-white">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <h3 class="font-bold text-lg text-white mb-1">Weazel News • Şehir Haberi Yayınla</h3>
            <p class="text-xs text-zinc-400 mb-4">Şehir gazetesinde yayınlanacak bülteni oluştur.</p>
            <form onsubmit="handleCreateNews(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Haber Kategorisi</label>
                    <select id="news-tag" class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-amber-500">
                        <option value="LSPD BÜLTENİ">LSPD BÜLTENİ</option>
                        <option value="BELEDİYE DUYURUSU">BELEDİYE DUYURUSU</option>
                        <option value="SON DAKİKA">SON DAKİKA</option>
                        <option value="EKONOMİ & İŞ DÜNYASI">EKONOMİ & İŞ DÜNYASI</option>
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Manşet</label>
                    <input type="text" id="news-headline" required placeholder="Örn: Vinewood Bulvarı'nda Yeni Trafik Düzenlemesi" class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-amber-500">
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Haber Metni</label>
                    <textarea id="news-content" rows="5" required placeholder="Haber detaylarını girin..." class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-amber-500"></textarea>
                </div>
                <button type="submit" class="w-full py-3.5 rounded-xl bg-amber-500 hover:bg-amber-400 text-black font-extrabold text-xs tracking-wider uppercase transition">
                    MANŞETİ YAYINLA
                </button>
            </form>
        </div>
    </div>

    <!-- 4. NEW SUPPORT TICKET MODAL -->
    <div id="modal-new-ticket" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="glass-panel rounded-2xl max-w-lg w-full p-6 sm:p-7 border border-white/15 relative">
            <button onclick="closeModal('modal-new-ticket')" class="absolute top-5 right-5 text-zinc-400 hover:text-white">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <h3 class="font-bold text-lg text-white mb-4">Yeni Destek Talebi (Ticket)</h3>
            <form onsubmit="handleCreateTicket(event)" class="space-y-4">
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Talep Konusu</label>
                    <select id="ticket-type" class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-emerald-500">
                        <option value="Kural İhlali Bildirimi">Kural İhlali Bildirimi</option>
                        <option value="Bug / Teknik Hata">Bug / Teknik Hata</option>
                        <option value="Hesap & Mal Varlığı Desteği">Hesap & Mal Varlığı Desteği</option>
                        <option value="Birlik & Yönetim İletişim">Birlik & Yönetim İletişim</option>
                    </select>
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Başlık</label>
                    <input type="text" id="ticket-subject" required placeholder="Kısa bir özet yazın..." class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-emerald-500">
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Kanıt Linki (Opsiyonel - Streamable / Imgur)</label>
                    <input type="url" id="ticket-evidence" placeholder="https://..." class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white font-mono focus:outline-none focus:border-emerald-500">
                </div>
                <div>
                    <label class="block text-xs font-bold uppercase tracking-wider text-zinc-400 mb-1.5">Açıklama</label>
                    <textarea id="ticket-message" rows="4" required placeholder="Yaşadığınız durumu detaylıca anlatın..." class="w-full px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-emerald-500"></textarea>
                </div>
                <button type="submit" class="w-full py-3.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-xs tracking-wider uppercase transition">
                    TALEBİ GÖNDER
                </button>
            </form>
        </div>
    </div>

    <!-- 5. FIREBASE & MTA LUA BRIDGE SCHEMA MODAL -->
    <div id="modal-firebase-guide" class="fixed inset-0 z-50 hidden bg-black/80 backdrop-blur-sm flex items-center justify-center p-4">
        <div class="glass-panel rounded-2xl max-w-2xl w-full p-6 sm:p-7 border border-white/15 relative max-h-[90vh] overflow-y-auto">
            <button onclick="closeModal('modal-firebase-guide')" class="absolute top-5 right-5 text-zinc-400 hover:text-white">
                <i data-lucide="x" class="w-5 h-5"></i>
            </button>
            <div class="flex items-center gap-2.5 text-amber-400 text-xs font-bold uppercase tracking-wider mb-1">
                <i data-lucide="cpu" class="w-4 h-4"></i> ENTEGRASYON HAZIRLIĞI
            </div>
            <h3 class="font-bold text-xl text-white mb-3">Firebase & MTA:SA fetchRemote Veri Yapısı</h3>
            <p class="text-xs text-zinc-400 leading-relaxed mb-4">
                GitHub deponu Firebase Hosting'e bağladığında, MTA sunucundaki Lua scripti aşağıdaki JSON yapısını HTTP POST ile Firestore/Cloud Function ucuna göndererek UCP ve Sıralama tablolarını canlı doldurur:
            </p>
            <pre class="p-4 rounded-xl bg-black/80 border border-white/10 font-mono text-xs text-emerald-400 overflow-x-auto leading-relaxed">
-- MTA:SA Server-Side Lua (sync_web.lua)
function syncServerTelemetry()
    local payload = toJSON({
        apiKey = "PATLICAN_SECRET_KEY",
        onlineCount = #getElementsByType("player"),
        players = {}, -- { name = "John_Doe", cash = 4500, bank = 82000, hours = 14 }
        properties = {}, -- { owner = "John_Doe", address = "402 Vinewood Blvd", type = "House" }
        vehicles = {} -- { owner = "John_Doe", model = "Sultan", plate = "LS-402" }
    })
    fetchRemote("https://YOUR-PROJECT.web.app/api/sync", { method = "POST", postData = payload }, function() end)
end
setTimer(syncServerTelemetry, 60000, 0)</pre>
        </div>
    </div>

    <!-- APPLICATION LOGIC -->
    <script>
        // Initialize Lucide Icons
        lucide.createIcons();

        // LocalStorage State Keys (Clean beta persistence without fake data)
        const STORAGE_KEYS = {
            USER: 'patlican_rp_user',
            THREADS: 'patlican_rp_threads',
            NEWS: 'patlican_rp_news',
            TICKETS: 'patlican_rp_tickets'
        };

        // App State
        let currentUser = JSON.parse(localStorage.getItem(STORAGE_KEYS.USER)) || null;
        let threads = JSON.parse(localStorage.getItem(STORAGE_KEYS.THREADS)) || [];
        let newsList = JSON.parse(localStorage.getItem(STORAGE_KEYS.NEWS)) || [];
        let tickets = JSON.parse(localStorage.getItem(STORAGE_KEYS.TICKETS)) || [];
        let currentForumCategory = 'ALL';
        let activeTicketId = null;

        // Toast Notification Helper
        function showToast(message, type = 'info') {
            const container = document.getElementById('toast-container');
            const toast = document.createElement('div');
            const borderColors = {
                success: 'border-emerald-500/50 text-emerald-300',
                error: 'border-rose-500/50 text-rose-300',
                info: 'border-purple-500/50 text-purple-200'
            };
            toast.className = `pointer-events-auto glass-panel px-4 py-3 rounded-xl border ${borderColors[type] || borderColors.info} shadow-2xl text-xs font-bold flex items-center gap-2.5 transition-all duration-300 translate-y-2 opacity-0`;
            toast.innerHTML = `<i data-lucide="bell" class="w-4 h-4 shrink-0"></i><span>${message}</span>`;
            container.appendChild(toast);
            lucide.createIcons();

            requestAnimationFrame(() => {
                toast.classList.remove('translate-y-2', 'opacity-0');
            });

            setTimeout(() => {
                toast.classList.add('opacity-0', 'translate-y-2');
                setTimeout(() => toast.remove(), 300);
            }, 3400);
        }

        // Navigation Router
        function switchTab(tabName) {
            document.querySelectorAll('.view-section').forEach(el => el.classList.add('hidden'));
            const target = document.getElementById(`view-${tabName}`);
            if (target) target.classList.remove('hidden');

            // Update active nav button styling
            document.querySelectorAll('.nav-btn').forEach(btn => {
                if (btn.dataset.nav === tabName) {
                    btn.className = 'nav-btn px-4 py-2 rounded-lg text-xs font-extrabold tracking-wider uppercase transition-all bg-rose-600 text-white shadow-lg shadow-rose-600/25';
                } else {
                    btn.className = 'nav-btn px-3.5 py-2 rounded-lg text-xs font-bold tracking-wider uppercase text-zinc-400 hover:text-white hover:bg-white/5 transition-all flex items-center gap-1';
                }
            });

            if (tabName === 'forum') renderForum();
            if (tabName === 'ucp') renderUCP();
            if (tabName === 'news') renderNews();
            if (tabName === 'support') renderTickets();

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function toggleMobileMenu() {
            document.getElementById('mobile-menu').classList.toggle('hidden');
        }

        // Modals
        function openModal(id) {
            document.getElementById(id).classList.remove('hidden');
        }
        function closeModal(id) {
            document.getElementById(id).classList.add('hidden');
        }
        function openAuthModal() { openModal('modal-auth'); }
        function openFirebaseGuideModal() { openModal('modal-firebase-guide'); }

        function openNewThreadModal() {
            if (!currentUser) {
                showToast('Konu açmak için önce karakter oturumu açmalısın.', 'error');
                openAuthModal();
                return;
            }
            openModal('modal-new-thread');
        }

        function openNewNewsModal() {
            if (!currentUser) {
                showToast('Haber yayınlamak için önce giriş yapmalısın.', 'error');
                openAuthModal();
                return;
            }
            if (currentUser.role !== 'Admin' && currentUser.role !== 'Weazel News') {
                showToast('Sadece Weazel News veya Admin yetkisine sahip karakterler haber yayınlayabilir.', 'error');
                return;
            }
            openModal('modal-new-news');
        }

        function openNewTicketModal() {
            if (!currentUser) {
                showToast('Destek talebi oluşturmak için önce karakter oturumu açmalısın.', 'error');
                openAuthModal();
                return;
            }
            openModal('modal-new-ticket');
        }

        // Copy Server IP & Connect
        function copyServerIp() {
            const ip = document.getElementById('server-ip-text').innerText;
            const tempInput = document.createElement('input');
            tempInput.value = ip;
            document.body.appendChild(tempInput);
            tempInput.select();
            document.execCommand('copy');
            document.body.removeChild(tempInput);
            showToast('Sunucu IP adresi panoya kopyalandı: ' + ip, 'success');
        }

        function connectMtaServer() {
            copyServerIp();
            window.location.href = 'mtasa://185.00.00.00:22003';
        }

        // ==================== AUTHENTICATION (AMERICAN RP VALIDATION) ====================
        function handleBetaLogin(e) {
            e.preventDefault();
            const rawName = document.getElementById('auth-char-name').value.trim();
            const role = document.getElementById('auth-role').value;

            // Validate American RP Firstname_Lastname format (ASCII letters + underscore)
            const rpRegex = /^[A-Z][a-z]+_[A-Z][a-z]+$/;
            if (!rpRegex.test(rawName)) {
                showToast('Geçersiz format! Amerikan RP formatı kullan: Örn. Marcus_Vance', 'error');
                return;
            }

            currentUser = {
                name: rawName,
                role: role,
                cash: 0,
                bank: 0,
                hours: 0,
                joinedAt: new Date().toLocaleDateString('tr-TR')
            };

            localStorage.setItem(STORAGE_KEYS.USER, JSON.stringify(currentUser));
            updateHeaderAuthUI();
            closeModal('modal-auth');
            showToast(`Hoş geldin, ${currentUser.name} (${currentUser.role})`, 'success');
            renderUCP();
        }

        function handleLogout() {
            currentUser = null;
            localStorage.removeItem(STORAGE_KEYS.USER);
            updateHeaderAuthUI();
            showToast('Karakter oturumu kapatıldı.', 'info');
            switchTab('home');
        }

        function updateHeaderAuthUI() {
            const area = document.getElementById('header-auth-area');
            if (!currentUser) {
                area.innerHTML = `
                    <button onclick="openAuthModal()" class="flex items-center gap-2 px-4 py-2.5 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-xs tracking-wider uppercase shadow-lg shadow-emerald-600/20 transition">
                        <i data-lucide="user-check" class="w-4 h-4"></i>
                        <span>GİRİŞ / KAYIT</span>
                    </button>
                `;
            } else {
                area.innerHTML = `
                    <div class="flex items-center gap-2">
                        <button onclick="switchTab('ucp')" class="flex items-center gap-2.5 px-3.5 py-2 rounded-xl bg-purple-600/20 hover:bg-purple-600/30 border border-purple-500/30 text-white transition">
                            <span class="w-2 h-2 rounded-full bg-emerald-400"></span>
                            <span class="font-mono text-xs font-bold">${currentUser.name}</span>
                        </button>
                        <button onclick="handleLogout()" title="Çıkış Yap" class="p-2.5 rounded-xl bg-white/5 hover:bg-rose-600/20 text-zinc-400 hover:text-rose-400 transition">
                            <i data-lucide="log-out" class="w-4 h-4"></i>
                        </button>
                    </div>
                `;
            }
            lucide.createIcons();
        }

        // ==================== FORUM MODULE ====================
        function filterForum(category) {
            currentForumCategory = category;
            document.getElementById('forum-detail-container').classList.add('hidden');
            document.getElementById('forum-list-container').classList.remove('hidden');

            document.querySelectorAll('.forum-cat-btn').forEach(btn => {
                if (btn.dataset.cat === category) {
                    btn.className = 'forum-cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-rose-600 text-white';
                } else {
                    btn.className = 'forum-cat-btn px-4 py-2 rounded-xl text-xs font-bold bg-surfaceLight text-zinc-400 hover:text-white';
                }
            });
            renderForum();
        }

        function handleCreateThread(e) {
            e.preventDefault();
            const category = document.getElementById('thread-category').value;
            const title = document.getElementById('thread-title').value.trim();
            const body = document.getElementById('thread-body').value.trim();

            const newThread = {
                id: Date.now().toString(),
                category,
                title,
                body,
                author: currentUser.name,
                authorRole: currentUser.role,
                createdAt: new Date().toLocaleString('tr-TR', { hour: '2-digit', minute: '2-digit', day: '2-digit', month: 'short' }),
                replies: []
            };

            threads.unshift(newThread);
            localStorage.setItem(STORAGE_KEYS.THREADS, JSON.stringify(threads));
            e.target.reset();
            closeModal('modal-new-thread');
            showToast('Konu foruma eklendi!', 'success');
            renderForum();
        }

        function renderForum() {
            const container = document.getElementById('forum-list-container');
            const filtered = currentForumCategory === 'ALL'
                ? threads
                : threads.filter(t => t.category === currentForumCategory);

            if (filtered.length === 0) {
                container.innerHTML = `
                    <div class="glass-panel rounded-2xl p-12 text-center">
                        <div class="w-14 h-14 rounded-2xl bg-white/[0.03] border border-white/10 flex items-center justify-center text-zinc-500 mx-auto mb-4">
                            <i data-lucide="message-square-dashed" class="w-7 h-7"></i>
                        </div>
                        <h3 class="text-base font-bold text-white">Henüz forumda konu açılmamış</h3>
                        <p class="text-xs text-zinc-400 mt-1.5 max-w-md mx-auto">
                            Bu kategoride hiçbir gönderi bulunmuyor. Sağ üstteki "Yeni Konu Aç" butonunu kullanarak ilk tartışmayı sen başlatabilirsin.
                        </p>
                    </div>
                `;
                lucide.createIcons();
                return;
            }

            container.innerHTML = filtered.map(t => `
                <div onclick="openThreadDetail('${t.id}')" class="glass-card rounded-2xl p-5 cursor-pointer flex flex-col sm:flex-row sm:items-center justify-between gap-4">
                    <div class="space-y-1.5">
                        <div class="flex items-center gap-2">
                            <span class="px-2.5 py-0.5 rounded-md text-[10px] font-extrabold uppercase tracking-wider bg-rose-500/15 text-rose-400 border border-rose-500/20">
                                ${t.category}
                            </span>
                            <span class="text-xs font-mono text-zinc-400">${t.author}</span>
                            <span class="text-[10px] px-2 py-0.5 rounded bg-white/5 text-zinc-400">${t.authorRole}</span>
                        </div>
                        <h4 class="text-base font-bold text-white">${escapeHtml(t.title)}</h4>
                    </div>
                    <div class="flex items-center gap-4 text-xs text-zinc-400 shrink-0">
                        <div class="flex items-center gap-1.5">
                            <i data-lucide="message-circle" class="w-4 h-4 text-zinc-500"></i>
                            <span>${t.replies.length} Yanıt</span>
                        </div>
                        <span class="font-mono text-[11px] text-zinc-500">${t.createdAt}</span>
                    </div>
                </div>
            `).join('');
            lucide.createIcons();
        }

        function openThreadDetail(threadId) {
            const thread = threads.find(t => t.id === threadId);
            if (!thread) return;

            document.getElementById('forum-list-container').classList.add('hidden');
            const detail = document.getElementById('forum-detail-container');
            detail.classList.remove('hidden');

            detail.innerHTML = `
                <button onclick="filterForum('${currentForumCategory}')" class="text-xs font-bold text-zinc-400 hover:text-white flex items-center gap-1.5 mb-5">
                    <i data-lucide="arrow-left" class="w-4 h-4"></i> Konu Listesine Dön
                </button>

                <div class="border-b border-white/10 pb-6">
                    <div class="flex items-center gap-2.5 mb-2">
                        <span class="px-2.5 py-1 rounded-md text-[10px] font-extrabold uppercase bg-rose-600/20 text-rose-400">${thread.category}</span>
                        <span class="font-mono text-xs font-bold text-white">${thread.author}</span>
                        <span class="text-[11px] text-zinc-500">• ${thread.authorRole} • ${thread.createdAt}</span>
                    </div>
                    <h3 class="text-2xl font-bold text-white">${escapeHtml(thread.title)}</h3>
                    <p class="text-sm text-zinc-300 mt-4 whitespace-pre-line leading-relaxed">${escapeHtml(thread.body)}</p>
                </div>

                <div class="mt-6 space-y-4">
                    <h4 class="text-xs font-extrabold uppercase tracking-wider text-zinc-400">Yanıtlar (${thread.replies.length})</h4>
                    ${thread.replies.length === 0
                        ? `<p class="text-xs text-zinc-500 italic">Henüz yanıt yazılmamış.</p>`
                        : thread.replies.map(r => `
                            <div class="p-4 rounded-xl bg-black/40 border border-white/5">
                                <div class="flex items-center justify-between mb-1.5">
                                    <span class="font-mono text-xs font-bold text-rose-400">${r.author} <span class="text-zinc-500 font-sans font-normal">(${r.role})</span></span>
                                    <span class="text-[11px] text-zinc-500">${r.createdAt}</span>
                                </div>
                                <p class="text-xs sm:text-sm text-zinc-300">${escapeHtml(r.text)}</p>
                            </div>
                        `).join('')
                    }

                    <form onsubmit="handleReplyThread(event, '${thread.id}')" class="pt-4 flex flex-col sm:flex-row gap-3">
                        <input type="text" id="reply-input-${thread.id}" required placeholder="Karakterinle bir yanıt yaz..." class="flex-1 px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-rose-500">
                        <button type="submit" class="px-6 py-3 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-xs uppercase tracking-wider transition">
                            YANITLA
                        </button>
                    </form>
                </div>
            `;
            lucide.createIcons();
        }

        function handleReplyThread(e, threadId) {
            e.preventDefault();
            if (!currentUser) {
                showToast('Yanıt yazmak için giriş yapmalısın.', 'error');
                openAuthModal();
                return;
            }
            const input = document.getElementById(`reply-input-${threadId}`);
            const text = input.value.trim();
            if (!text) return;

            const thread = threads.find(t => t.id === threadId);
            thread.replies.push({
                author: currentUser.name,
                role: currentUser.role,
                text,
                createdAt: new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' })
            });

            localStorage.setItem(STORAGE_KEYS.THREADS, JSON.stringify(threads));
            openThreadDetail(threadId);
            showToast('Yanıtın gönderildi.', 'success');
        }

        // ==================== UCP & ASSET SHOWCASE MODULE ====================
        function renderUCP() {
            const container = document.getElementById('ucp-content-area');
            if (!currentUser) {
                container.innerHTML = `
                    <div class="glass-panel rounded-2xl p-12 text-center max-w-xl mx-auto">
                        <div class="w-16 h-16 rounded-2xl bg-purple-500/10 border border-purple-500/20 flex items-center justify-center text-purple-400 mx-auto mb-4">
                            <i data-lucide="lock" class="w-8 h-8"></i>
                        </div>
                        <h3 class="text-xl font-bold text-white">Karakter Paneli Kilitli</h3>
                        <p class="text-xs sm:text-sm text-zinc-400 mt-2">
                            Karakter bilgilerini, banka bakiyeni, evlerini ve araçlarını görüntülemek için Amerikan RP karakterinle oturum açmalısın.
                        </p>
                        <button onclick="openAuthModal()" class="mt-6 px-6 py-3.5 rounded-xl bg-rose-600 hover:bg-rose-500 text-white font-extrabold text-xs tracking-wider uppercase transition">
                            KARAKTER GİRİŞİ YAP
                        </button>
                    </div>
                `;
                lucide.createIcons();
                return;
            }

            container.innerHTML = `
                <!-- Character Overview Card -->
                <div class="grid grid-cols-1 lg:grid-cols-4 gap-5 mb-8">
                    <div class="lg:col-span-2 glass-panel rounded-2xl p-6 flex items-center gap-5">
                        <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-rose-600 to-purple-700 flex items-center justify-center font-display text-3xl text-white shrink-0">
                            ${currentUser.name.charAt(0)}
                        </div>
                        <div>
                            <div class="flex items-center gap-2">
                                <h3 class="font-mono text-xl font-bold text-white">${currentUser.name}</h3>
                                <span class="px-2.5 py-0.5 rounded-md text-[10px] font-bold uppercase bg-purple-500/20 text-purple-300 border border-purple-500/30">${currentUser.role}</span>
                            </div>
                            <p class="text-xs text-zinc-400 mt-1">Vatandaşlık Kaydı: ${currentUser.joinedAt} • Los Santos, SA</p>
                            <div class="mt-2.5 inline-flex items-center gap-2 text-[11px] font-mono text-amber-400">
                                <i data-lucide="clock" class="w-3.5 h-3.5"></i> Oyun Süresi: ${currentUser.hours} Saat (MTA Senkronizasyonu Bekleniyor)
                            </div>
                        </div>
                    </div>

                    <div class="glass-panel rounded-2xl p-6 flex flex-col justify-center">
                        <span class="text-[11px] font-bold uppercase tracking-wider text-zinc-400">Üzerindeki Nakit</span>
                        <div class="font-mono text-2xl font-bold text-emerald-400 mt-1">$${currentUser.cash.toLocaleString()}</div>
                        <span class="text-[11px] text-zinc-500 mt-1">Oyun içi cüzdan bakiyesi</span>
                    </div>

                    <div class="glass-panel rounded-2xl p-6 flex flex-col justify-center">
                        <span class="text-[11px] font-bold uppercase tracking-wider text-zinc-400">Banka Hesabı</span>
                        <div class="font-mono text-2xl font-bold text-amber-400 mt-1">$${currentUser.bank.toLocaleString()}</div>
                        <span class="text-[11px] text-zinc-500 mt-1">Fleeca / Maze Bank</span>
                    </div>
                </div>

                <!-- Assets Grid: Properties (Interiors) & Vehicles -->
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                    <!-- Houses & Businesses -->
                    <div class="glass-panel rounded-2xl p-6">
                        <div class="flex items-center justify-between border-b border-white/10 pb-4 mb-5">
                            <div class="flex items-center gap-2.5">
                                <i data-lucide="home" class="w-5 h-5 text-rose-400"></i>
                                <h4 class="font-bold text-base text-white">Mülkler & İş Yerleri (Interiors)</h4>
                            </div>
                            <span class="font-mono text-xs text-zinc-500">0 Kayıt</span>
                        </div>
                        <div class="py-10 text-center">
                            <p class="text-sm font-bold text-zinc-300">Kayıtlı mülk veya iş yeri bulunamadı</p>
                            <p class="text-xs text-zinc-500 mt-1 max-w-sm mx-auto">
                                Oyun içinde satın aldığın evler ve dükkanlar (örn. Vinewood Blvd) MTA veritabanı bağlandığında burada listelenecek.
                            </p>
                        </div>
                    </div>

                    <!-- Vehicles -->
                    <div class="glass-panel rounded-2xl p-6">
                        <div class="flex items-center justify-between border-b border-white/10 pb-4 mb-5">
                            <div class="flex items-center gap-2.5">
                                <i data-lucide="car-front" class="w-5 h-5 text-purple-400"></i>
                                <h4 class="font-bold text-base text-white">Garaj & Araçlar</h4>
                            </div>
                            <span class="font-mono text-xs text-zinc-500">0 Araç</span>
                        </div>
                        <div class="py-10 text-center">
                            <p class="text-sm font-bold text-zinc-300">Karaktere ait araç kaydı yok</p>
                            <p class="text-xs text-zinc-500 mt-1 max-w-sm mx-auto">
                                Araç modelleri, plaka kodları (örn. LS-402) ve vergi durumları MTA sunucu bağlantısı sonrası aktif olur.
                            </p>
                        </div>
                    </div>
                </div>
            `;
            lucide.createIcons();
        }

        // ==================== CITY NEWS (WEAZEL NEWS) MODULE ====================
        function handleCreateNews(e) {
            e.preventDefault();
            const tag = document.getElementById('news-tag').value;
            const headline = document.getElementById('news-headline').value.trim();
            const content = document.getElementById('news-content').value.trim();

            newsList.unshift({
                id: Date.now().toString(),
                tag,
                headline,
                content,
                reporter: currentUser.name,
                date: new Date().toLocaleDateString('tr-TR', { day: '2-digit', month: 'long', year: 'numeric' })
            });

            localStorage.setItem(STORAGE_KEYS.NEWS, JSON.stringify(newsList));
            e.target.reset();
            closeModal('modal-new-news');
            showToast('Haber şehir gazetesinde yayınlandı!', 'success');
            renderNews();
        }

        function renderNews() {
            const container = document.getElementById('news-grid-container');
            if (newsList.length === 0) {
                container.innerHTML = `
                    <div class="col-span-full glass-panel rounded-2xl p-12 text-center">
                        <div class="w-14 h-14 rounded-2xl bg-amber-500/10 border border-amber-500/20 flex items-center justify-center text-amber-400 mx-auto mb-4">
                            <i data-lucide="newspaper" class="w-7 h-7"></i>
                        </div>
                        <h3 class="text-base font-bold text-white">Henüz yayınlanmış bir şehir haberi bulunmuyor</h3>
                        <p class="text-xs text-zinc-400 mt-1.5 max-w-md mx-auto">
                            Weazel News muhabirleri veya Admin yetkisine sahip kullanıcılar "Haber Yayınla" butonuyla şehir bülteni ekleyebilir.
                        </p>
                    </div>
                `;
                lucide.createIcons();
                return;
            }

            container.innerHTML = newsList.map(n => `
                <article class="glass-card rounded-2xl p-6 flex flex-col justify-between">
                    <div>
                        <div class="flex items-center justify-between gap-2 mb-3">
                            <span class="px-2.5 py-1 rounded-md text-[10px] font-extrabold uppercase tracking-wider bg-amber-500/15 text-amber-400 border border-amber-500/25">
                                ${n.tag}
                            </span>
                            <span class="text-[11px] text-zinc-500">${n.date}</span>
                        </div>
                        <h3 class="text-lg font-bold text-white leading-snug">${escapeHtml(n.headline)}</h3>
                        <p class="text-xs sm:text-sm text-zinc-400 mt-3 leading-relaxed whitespace-pre-line">${escapeHtml(n.content)}</p>
                    </div>
                    <div class="mt-5 pt-4 border-t border-white/10 flex items-center justify-between text-xs">
                        <span class="text-zinc-500">Muhabir:</span>
                        <span class="font-mono font-bold text-zinc-200">${n.reporter}</span>
                    </div>
                </article>
            `).join('');
            lucide.createIcons();
        }

        // ==================== SUPPORT TICKETS MODULE ====================
        function handleCreateTicket(e) {
            e.preventDefault();
            const type = document.getElementById('ticket-type').value;
            const subject = document.getElementById('ticket-subject').value.trim();
            const evidence = document.getElementById('ticket-evidence').value.trim();
            const message = document.getElementById('ticket-message').value.trim();

            const newTicket = {
                id: 'TCK-' + Math.floor(1000 + Math.random() * 9000),
                type,
                subject,
                evidence,
                owner: currentUser.name,
                status: 'Açık',
                messages: [
                    { sender: currentUser.name, role: currentUser.role, text: message, time: new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' }) }
                ]
            };

            tickets.unshift(newTicket);
            localStorage.setItem(STORAGE_KEYS.TICKETS, JSON.stringify(tickets));
            activeTicketId = newTicket.id;
            e.target.reset();
            closeModal('modal-new-ticket');
            showToast(`Destek talebi oluşturuldu (${newTicket.id})`, 'success');
            renderTickets();
        }

        function renderTickets() {
            const listEl = document.getElementById('ticket-list-container');
            const visibleTickets = !currentUser
                ? []
                : (currentUser.role === 'Admin' ? tickets : tickets.filter(t => t.owner === currentUser.name));

            if (visibleTickets.length === 0) {
                listEl.innerHTML = `
                    <div class="glass-panel rounded-2xl p-6 text-center">
                        <p class="text-xs font-bold text-zinc-300">Aktif destek talebi yok</p>
                        <p class="text-[11px] text-zinc-500 mt-1">Yeni bir talep oluşturduğunda burada listelenir.</p>
                    </div>
                `;
                return;
            }

            listEl.innerHTML = visibleTickets.map(t => {
                const statusColors = {
                    'Açık': 'bg-emerald-500/15 text-emerald-400',
                    'İnceleniyor': 'bg-amber-500/15 text-amber-400',
                    'Çözüldü': 'bg-zinc-500/20 text-zinc-400'
                };
                return `
                    <div onclick="selectTicket('${t.id}')" class="glass-card rounded-xl p-4 cursor-pointer ${activeTicketId === t.id ? 'border-emerald-500/50 bg-white/[0.04]' : ''}">
                        <div class="flex items-center justify-between mb-1.5">
                            <span class="font-mono text-[11px] text-zinc-400">${t.id}</span>
                            <span class="px-2 py-0.5 rounded text-[10px] font-bold ${statusColors[t.status]}">${t.status}</span>
                        </div>
                        <h4 class="text-sm font-bold text-white truncate">${escapeHtml(t.subject)}</h4>
                        <p class="text-[11px] text-zinc-500 mt-1">${t.type} • ${t.owner}</p>
                    </div>
                `;
            }).join('');

            if (activeTicketId) selectTicket(activeTicketId);
        }

        function selectTicket(ticketId) {
            activeTicketId = ticketId;
            const ticket = tickets.find(t => t.id === ticketId);
            if (!ticket) return;

            const chatEl = document.getElementById('ticket-chat-container');
            chatEl.innerHTML = `
                <div>
                    <div class="flex flex-wrap items-center justify-between gap-3 pb-4 border-b border-white/10">
                        <div>
                            <div class="flex items-center gap-2">
                                <span class="font-mono text-xs text-emerald-400 font-bold">${ticket.id}</span>
                                <span class="text-xs text-zinc-400">• ${ticket.type}</span>
                            </div>
                            <h3 class="text-lg font-bold text-white mt-0.5">${escapeHtml(ticket.subject)}</h3>
                            ${ticket.evidence ? `<a href="${escapeHtml(ticket.evidence)}" target="_blank" class="text-xs text-rose-400 hover:underline font-mono mt-1 inline-block">Kanıt Linkini Görüntüle ↗</a>` : ''}
                        </div>
                        ${currentUser && currentUser.role === 'Admin' ? `
                            <select onchange="updateTicketStatus('${ticket.id}', this.value)" class="px-3 py-1.5 rounded-lg bg-black/60 border border-white/10 text-xs font-bold text-white">
                                <option value="Açık" ${ticket.status === 'Açık' ? 'selected' : ''}>Durum: Açık</option>
                                <option value="İnceleniyor" ${ticket.status === 'İnceleniyor' ? 'selected' : ''}>Durum: İnceleniyor</option>
                                <option value="Çözüldü" ${ticket.status === 'Çözüldü' ? 'selected' : ''}>Durum: Çözüldü</option>
                            </select>
                        ` : `<span class="px-3 py-1 rounded-lg bg-white/5 text-xs font-bold text-zinc-300">${ticket.status}</span>`}
                    </div>

                    <div class="py-4 space-y-3 max-h-72 overflow-y-auto">
                        ${ticket.messages.map(m => `
                            <div class="p-3.5 rounded-xl bg-black/40 border border-white/5">
                                <div class="flex items-center justify-between text-xs mb-1">
                                    <span class="font-mono font-bold ${m.role === 'Admin' ? 'text-rose-400' : 'text-emerald-400'}">${m.sender} (${m.role})</span>
                                    <span class="text-[11px] text-zinc-500">${m.time}</span>
                                </div>
                                <p class="text-xs sm:text-sm text-zinc-200">${escapeHtml(m.text)}</p>
                            </div>
                        `).join('')}
                    </div>
                </div>

                <form onsubmit="handleReplyTicket(event, '${ticket.id}')" class="pt-4 border-t border-white/10 flex gap-3">
                    <input type="text" id="ticket-reply-input" required placeholder="Mesajınızı yazın..." class="flex-1 px-4 py-3 rounded-xl bg-black/60 border border-white/10 text-sm text-white focus:outline-none focus:border-emerald-500">
                    <button type="submit" class="px-5 py-3 rounded-xl bg-emerald-600 hover:bg-emerald-500 text-white font-extrabold text-xs uppercase tracking-wider transition">
                        GÖNDER
                    </button>
                </form>
            `;
        }

        function handleReplyTicket(e, ticketId) {
            e.preventDefault();
            if (!currentUser) return;
            const input = document.getElementById('ticket-reply-input');
            const text = input.value.trim();
            if (!text) return;

            const ticket = tickets.find(t => t.id === ticketId);
            ticket.messages.push({
                sender: currentUser.name,
                role: currentUser.role,
                text,
                time: new Date().toLocaleTimeString('tr-TR', { hour: '2-digit', minute: '2-digit' })
            });

            localStorage.setItem(STORAGE_KEYS.TICKETS, JSON.stringify(tickets));
            selectTicket(ticketId);
        }

        function updateTicketStatus(ticketId, newStatus) {
            const ticket = tickets.find(t => t.id === ticketId);
            if (ticket) {
                ticket.status = newStatus;
                localStorage.setItem(STORAGE_KEYS.TICKETS, JSON.stringify(tickets));
                renderTickets();
                showToast(`Talep durumu güncellendi: ${newStatus}`, 'info');
            }
        }

        // Security XSS Helper
        function escapeHtml(str) {
            return str.replace(/[&<>"']/g, m => ({
                '&': '&amp;', '<': '&lt;', '>': '&gt;', '"': '&quot;', "'": '&#39;'
            }[m]));
        }

        // Initialize UI on Load
        window.onload = function () {
            updateHeaderAuthUI();
            renderForum();
            renderNews();
            renderTickets();
        };
    </script>
</body>
</html>
