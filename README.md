<html lang="id">
<head>
  <meta name="google-site-verification" content="CY-CjpQ5jzoBHyoxXnj5LmCzCt85e-cQbpWqSEM4_S8" />
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PulauDewata - Keajaiban Bali Menanti</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;600;700;900&family=Plus+Jakarta+Sans:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        ocean: { 50: '#E6F3F7', 100: '#B3D9E6', 200: '#80BFDB', 300: '#4DA5CC', 400: '#1A8BA3', 500: '#0D5C75', 600: '#0A4A5F', 700: '#073849', 800: '#042633', 900: '#01141D' },
                        jungle: { 50: '#E8F0E3', 100: '#C5D9B8', 200: '#A2C28D', 300: '#7FAB62', 400: '#5C9437', 500: '#4A7C23', 600: '#3D6A1C', 700: '#2D5016', 800: '#1E360F', 900: '#0F1B08' },
                        earth: { 50: '#F5EDE5', 100: '#E4D2C0', 200: '#D3B79B', 300: '#C29C76', 400: '#B18151', 500: '#A0522D', 600: '#8B4513', 700: '#6E360F', 800: '#51270B', 900: '#341807' },
                        sunset: { 400: '#FF8C5A', 500: '#FF6B35', 600: '#E65A2A' }
                    },
                    fontFamily: {
                        display: ['Playfair Display', 'serif'],
                        body: ['Plus Jakarta Sans', 'sans-serif']
                    }
                }
            }
        }
    </script>
    <style>
        :root {
            --bg: #01141D;
            --fg: #F5EDE5;
            --muted: #80BFDB;
            --accent: #FF6B35;
            --border: rgba(128, 191, 219, 0.2);
        }
        * { scroll-behavior: smooth; }
        body { font-family: 'Plus Jakarta Sans', sans-serif; background: var(--bg); color: var(--fg); }
        .font-display { font-family: 'Playfair Display', serif; }
        .hero-bg {
            background: radial-gradient(ellipse 80% 50% at 20% 40%, rgba(45, 80, 22, 0.4) 0%, transparent 50%),
                radial-gradient(ellipse 60% 40% at 80% 20%, rgba(13, 92, 117, 0.5) 0%, transparent 50%),
                radial-gradient(ellipse 50% 60% at 50% 80%, rgba(139, 69, 19, 0.3) 0%, transparent 50%),
                linear-gradient(180deg, #01141D 0%, #042633 50%, #073849 100%);
        }
        .particle { position: absolute; border-radius: 50%; pointer-events: none; animation: float 15s infinite ease-in-out; }
        @keyframes float { 0%, 100% { transform: translateY(0) rotate(0deg); opacity: 0.3; } 50% { transform: translateY(-100px) rotate(180deg); opacity: 0.8; } }
        .wave-container { position: absolute; bottom: 0; left: 0; width: 100%; overflow: hidden; line-height: 0; }
        .wave { animation: wave 8s ease-in-out infinite; }
        @keyframes wave { 0%, 100% { transform: translateX(0); } 50% { transform: translateX(-25px); } }
        .nav-item { position: relative; transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1); }
        .nav-item::after { content: ''; position: absolute; bottom: -4px; left: 50%; width: 0; height: 2px; background: var(--accent); transition: all 0.3s; transform: translateX(-50%); }
        .nav-item:hover::after { width: 100%; }
        .destination-card { background: linear-gradient(145deg, rgba(13, 92, 117, 0.2) 0%, rgba(45, 80, 22, 0.15) 100%); backdrop-filter: blur(10px); border: 1px solid var(--border); transition: all 0.4s; }
        .destination-card:hover { transform: translateY(-10px) scale(1.02); border-color: var(--accent); box-shadow: 0 25px 50px -12px rgba(255, 107, 53, 0.25); }
        .destination-card img { transition: transform 0.6s; }
        .destination-card:hover img { transform: scale(1.1); }
        .guide-card { background: linear-gradient(135deg, rgba(160, 82, 45, 0.2) 0%, rgba(13, 92, 117, 0.15) 100%); border: 1px solid rgba(160, 82, 45, 0.3); transition: all 0.3s ease; }
        .guide-card:hover { border-color: var(--accent); transform: scale(1.02); }
        .modal-overlay { backdrop-filter: blur(8px); background: rgba(1, 20, 29, 0.85); }
        .modal-content { animation: modalEnter 0.4s cubic-bezier(0.4, 0, 0.2, 1); }
        @keyframes modalEnter { from { opacity: 0; transform: scale(0.9) translateY(20px); } to { opacity: 1; transform: scale(1) translateY(0); } }
        .reveal { opacity: 0; transform: translateY(50px); transition: all 0.8s; }
        .reveal.active { opacity: 1; transform: translateY(0); }
        .editable { border: 1px dashed transparent; padding: 2px 4px; border-radius: 4px; transition: all 0.2s; cursor: text; }
        .editable:hover { border-color: var(--accent); background: rgba(255, 107, 53, 0.1); }
        .editable:focus { outline: none; border-color: var(--accent); background: rgba(255, 107, 53, 0.15); }
        .btn-primary { background: linear-gradient(135deg, #FF6B35 0%, #E65A2A 100%); transition: all 0.3s; position: relative; overflow: hidden; }
        .btn-primary::before { content: ''; position: absolute; top: 0; left: -100%; width: 100%; height: 100%; background: linear-gradient(90deg, transparent, rgba(255,255,255,0.2), transparent); transition: left 0.5s; }
        .btn-primary:hover::before { left: 100%; }
        .btn-primary:hover { transform: translateY(-2px); box-shadow: 0 10px 30px rgba(255, 107, 53, 0.4); }
        .stagger-item { opacity: 0; transform: translateY(30px); }
        .stagger-item.visible { animation: staggerIn 0.6s forwards; }
        @keyframes staggerIn { to { opacity: 1; transform: translateY(0); } }
        ::-webkit-scrollbar { width: 8px; }
        ::-webkit-scrollbar-track { background: var(--bg); }
        ::-webkit-scrollbar-thumb { background: var(--accent); border-radius: 4px; }
        .mobile-nav { transform: translateX(100%); transition: transform 0.3s ease; }
        .mobile-nav.open { transform: translateX(0); }

        /* 3D BALI ANIMATION */
        .bali-scene { perspective: 1500px; perspective-origin: 50% 50%; }
        .bali-world { transform-style: preserve-3d; animation: worldRotate 40s ease-in-out infinite; position: relative; }
        @keyframes worldRotate { 0%, 100% { transform: rotateY(-20deg) rotateX(10deg); } 50% { transform: rotateY(20deg) rotateX(10deg); } }
        .bali-sky { position: absolute; width: 400px; height: 350px; background: linear-gradient(180deg, #1a1a2e 0%, #16213e 20%, #0f3460 40%, #e65a2a 70%, #ff6b35 85%, #ffb347 100%); border-radius: 50%; transform: translateZ(-200px); box-shadow: inset 0 -50px 100px rgba(255, 107, 53, 0.3), 0 0 100px rgba(255, 107, 53, 0.2); }
        .bali-sun { position: absolute; width: 50px; height: 50px; background: radial-gradient(circle, #fff5e6 0%, #ff6b35 50%, #e65a2a 100%); border-radius: 50%; top: 160px; left: 50%; transform: translateX(-50%) translateZ(-150px); box-shadow: 0 0 60px #ff6b35, 0 0 120px rgba(255, 107, 53, 0.5); animation: sunPulse 3s ease-in-out infinite; }
        @keyframes sunPulse { 0%, 100% { box-shadow: 0 0 60px #ff6b35, 0 0 120px rgba(255, 107, 53, 0.5); } 50% { box-shadow: 0 0 80px #ff6b35, 0 0 150px rgba(255, 107, 53, 0.6); } }
        .bali-ocean { position: absolute; width: 380px; height: 130px; background: linear-gradient(180deg, rgba(26, 139, 163, 0.9) 0%, rgba(13, 92, 117, 0.95) 50%, rgba(7, 56, 73, 1) 100%); border-radius: 0 0 50% 50%; bottom: -10px; left: 50%; transform: translateX(-50%) translateZ(-80px); overflow: hidden; }
        .ocean-wave { position: absolute; width: 200%; height: 30px; background: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 1200 120'%3E%3Cpath fill='rgba(128,191,219,0.3)' d='M0,60 C150,90 350,30 500,60 C650,90 850,30 1000,60 C1150,90 1200,60 1200,60 L1200,120 L0,120 Z'/%3E%3C/svg%3E") repeat-x; animation: oceanWave 8s linear infinite; }
        @keyframes oceanWave { 0% { transform: translateX(0); } 100% { transform: translateX(-50%); } }
        .bali-beach { position: absolute; width: 250px; height: 70px; background: linear-gradient(180deg, #D3B79B 0%, #A0522D 100%); border-radius: 50%; bottom: 50px; left: 50%; transform: translateX(-50%) translateZ(-40px); box-shadow: 0 10px 30px rgba(0, 0, 0, 0.3); }
        .bali-mountain { position: absolute; width: 180px; height: 180px; bottom: 80px; left: 50%; transform: translateX(-50%) translateZ(0px); }
        .mountain-base { position: absolute; width: 180px; height: 100px; background: linear-gradient(180deg, #3D6A1C 0%, #2D5016 50%, #1E360F 100%); clip-path: polygon(50% 0%, 100% 100%, 0% 100%); bottom: 0; }
        .mountain-peak { position: absolute; width: 50px; height: 70px; background: linear-gradient(180deg, #6E360F 0%, #51270B 50%, #341807 100%); clip-path: polygon(50% 0%, 100% 100%, 0% 100%); bottom: 80px; left: 50%; transform: translateX(-50%); }
        .volcano-glow { position: absolute; width: 15px; height: 8px; background: radial-gradient(ellipse, #FF6B35 0%, #FF8C5A 50%, transparent 100%); border-radius: 50%; bottom: 135px; left: 50%; transform: translateX(-50%); animation: volcanoGlow 2s ease-in-out infinite; }
        @keyframes volcanoGlow { 0%, 100% { opacity: 0.6; transform: translateX(-50%) scale(1); } 50% { opacity: 1; transform: translateX(-50%) scale(1.3); } }
        .palm-tree { position: absolute; transform-style: preserve-3d; }
        .palm-trunk { width: 6px; height: 50px; background: linear-gradient(90deg, #6E360F 0%, #8B4513 50%, #6E360F 100%); border-radius: 3px; position: absolute; bottom: 0; left: 50%; transform: translateX(-50%); }
        .palm-leaves { position: absolute; bottom: 45px; left: 50%; transform: translateX(-50%); }
        .palm-leaf { position: absolute; width: 35px; height: 6px; background: linear-gradient(90deg, #5C9437 0%, #4A7C23 100%); border-radius: 50%; transform-origin: left center; animation: palmSway 4s ease-in-out infinite; }
        @keyframes palmSway { 0%, 100% { transform: rotate(var(--r, 0deg)); } 50% { transform: rotate(calc(var(--r, 0deg) + 5deg)); } }
        .bali-temple { position: absolute; transform-style: preserve-3d; }
        .temple-base { width: 25px; height: 18px; background: linear-gradient(180deg, #341807 0%, #51270B 100%); position: absolute; bottom: 0; left: 50%; transform: translateX(-50%); }
        .temple-tier { position: absolute; left: 50%; transform: translateX(-50%); }
        .temple-tier-1 { width: 22px; height: 12px; bottom: 18px; background: linear-gradient(180deg, #1E360F 0%, #2D5016 100%); clip-path: polygon(50% 0%, 100% 100%, 0% 100%); }
        .temple-tier-2 { width: 18px; height: 15px; bottom: 30px; background: linear-gradient(180deg, #1E360F 0%, #2D5016 100%); clip-path: polygon(50% 0%, 100% 100%, 0% 100%); }
        .temple-tier-3 { width: 15px; height: 18px; bottom: 45px; background: linear-gradient(180deg, #1E360F 0%, #2D5016 100%); clip-path: polygon(50% 0%, 100% 100%, 0% 100%); }
        .temple-top { width: 6px; height: 12px; bottom: 63px; background: linear-gradient(180deg, #FF6B35 0%, #E65A2A 100%); clip-path: polygon(50% 0%, 100% 100%, 0% 100%); box-shadow: 0 0 8px rgba(255, 107, 53, 0.5); }
        .star { position: absolute; width: 2px; height: 2px; background: white; border-radius: 50%; animation: starTwinkle 2s ease-in-out infinite; }
        @keyframes starTwinkle { 0%, 100% { opacity: 0.3; } 50% { opacity: 1; } }
        
        /* Section Popups */
        .section-popup { position: fixed; z-index: 100; background: linear-gradient(145deg, rgba(13, 92, 117, 0.95) 0%, rgba(45, 80, 22, 0.95) 100%); backdrop-filter: blur(10px); border: 1px solid rgba(255, 107, 53, 0.3); border-radius: 20px; padding: 20px; max-width: 360px; box-shadow: 0 25px 50px rgba(0, 0, 0, 0.5); animation: popupSlide 0.5s; }
        @keyframes popupSlide { from { opacity: 0; transform: translateY(20px); } to { opacity: 1; transform: translateY(0); } }
        .section-popup.popup-bottom-right { bottom: 100px; right: 20px; }
        .section-popup.popup-bottom-left { bottom: 100px; left: 20px; }
        @media (max-width: 640px) { .section-popup { left: 10px; right: 10px; max-width: none; bottom: 80px !important; } }
        .whatsapp-btn { background: linear-gradient(135deg, #25D366 0%, #128C7E 100%); transition: all 0.3s; }
        .whatsapp-btn:hover { transform: translateY(-2px); box-shadow: 0 10px 30px rgba(37, 211, 102, 0.4); }
        
        /* Promo Popup */
        .promo-popup { position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%); z-index: 200; background: linear-gradient(145deg, rgba(1, 20, 29, 0.98) 0%, rgba(4, 38, 51, 0.98) 100%); backdrop-filter: blur(15px); border: 2px solid rgba(255, 107, 53, 0.5); border-radius: 24px; padding: 32px; max-width: 450px; width: 90%; box-shadow: 0 30px 60px rgba(0, 0, 0, 0.6); animation: promoEnter 0.6s; }
        @keyframes promoEnter { from { opacity: 0; transform: translate(-50%, -50%) scale(0.8); } to { opacity: 1; transform: translate(-50%, -50%) scale(1); } }
        
        /* Rating Stars */
        .star-rating { display: flex; flex-direction: row-reverse; justify-content: flex-end; gap: 4px; }
        .star-rating input { display: none; }
        .star-rating label { cursor: pointer; font-size: 2rem; color: #4DA5CC; transition: color 0.2s; }
        .star-rating label:hover, .star-rating label:hover ~ label, .star-rating input:checked ~ label { color: #FF6B35; }
    </style>
</head>
<body class="overflow-x-hidden">
    <div id="particles" class="fixed inset-0 pointer-events-none z-0"></div>

    <!-- Promo Popup -->
    <div id="promoPopup" class="hidden">
        <div class="modal-overlay fixed inset-0 z-[199]" onclick="closePromoPopup()"></div>
        <div class="promo-popup">
            <button onclick="closePromoPopup()" class="absolute top-4 right-4 w-8 h-8 rounded-full bg-sunset-500/20 flex items-center justify-center hover:bg-sunset-500/40 transition-colors" aria-label="Close">
                <svg class="w-4 h-4 text-sunset-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg>
            </button>
            <div class="text-center">
                <div class="w-16 h-16 mx-auto mb-4 rounded-full bg-gradient-to-br from-jungle-400 to-ocean-400 flex items-center justify-center">
                    <svg class="w-8 h-8 text-white" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/></svg>
                </div>
                <h3 class="font-display text-xl md:text-2xl font-bold text-earth-100 mb-2">Selamat Datang!</h3>
                <p class="text-ocean-200 mb-4 text-sm">Dapatkan diskon hingga <span class="text-sunset-400 font-bold">20%</span> untuk pemesanan pertama!</p>
                <div class="flex gap-2 justify-center">
                    <a href="https://wa.me/6285361577991?text=Halo%20PulauDewata!%20Saya%20tertarik%20promo%20diskon%2020%25" target="_blank" class="whatsapp-btn px-4 py-2 rounded-lg font-semibold text-white text-sm flex items-center gap-2">
                        <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
                        Klaim
                    </a>
                    <button onclick="closePromoPopup()" class="px-4 py-2 rounded-lg font-semibold border border-ocean-400/50 text-ocean-200 text-sm hover:bg-ocean-800/50 transition-colors">Tutup</button>
                </div>
            </div>
        </div>
    </div>
    <div id="sectionPopups"></div>

    <!-- Navigation -->
    <nav class="fixed top-0 left-0 right-0 z-50 transition-all duration-300" id="navbar">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16">
                <a href="#home" class="flex items-center gap-2 group">
                    <div class="w-10 h-10 rounded-full bg-gradient-to-br from-jungle-400 to-ocean-400 flex items-center justify-center group-hover:scale-110 transition-transform">
                        <svg class="w-6 h-6 text-white" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5c-1.38 0-2.5-1.12-2.5-2.5s1.12-2.5 2.5-2.5 2.5 1.12 2.5 2.5-1.12 2.5-2.5 2.5z"/></svg>
                    </div>
                    <span class="font-display text-xl font-bold bg-gradient-to-r from-jungle-300 via-ocean-300 to-earth-300 bg-clip-text text-transparent">PulauDewata</span>
                </a>
                <div class="hidden md:flex items-center gap-6">
                    <a href="#home" class="nav-item flex items-center gap-2 text-ocean-100 hover:text-sunset-400 font-medium text-sm"><svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/></svg>Home</a>
                    <a href="#about" class="nav-item flex items-center gap-2 text-ocean-100 hover:text-sunset-400 font-medium text-sm"><svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>About Us</a>
                    <a href="#destinasi" class="nav-item flex items-center gap-2 text-ocean-100 hover:text-sunset-400 font-medium text-sm"><svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>Destinasi</a>
                    <a href="#petualangan" class="nav-item flex items-center gap-2 text-ocean-100 hover:text-sunset-400 font-medium text-sm"><svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>Petualangan</a>
                    <a href="#penutup" class="nav-item flex items-center gap-2 text-ocean-100 hover:text-sunset-400 font-medium text-sm"><svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/></svg>Penutup</a>
                </div>
                <button id="menuBtn" class="md:hidden p-2 rounded-lg hover:bg-ocean-800/50" aria-label="Menu"><svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"/></svg></button>
            </div>
        </div>
    </nav>

    <!-- Mobile Navigation -->
    <div id="mobileNav" class="mobile-nav fixed inset-y-0 right-0 w-64 bg-ocean-900/95 backdrop-blur-lg z-50 md:hidden">
        <div class="p-5">
            <button id="closeNav" class="absolute top-4 right-4 p-2 rounded-lg hover:bg-ocean-800/50" aria-label="Close"><svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg></button>
            <div class="mt-10 flex flex-col gap-3">
                <a href="#home" class="mobile-link flex items-center gap-3 p-3 rounded-lg hover:bg-ocean-800/50 transition-colors text-ocean-100"><svg class="w-5 h-5 text-sunset-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"/></svg>Home</a>
                <a href="#about" class="mobile-link flex items-center gap-3 p-3 rounded-lg hover:bg-ocean-800/50 transition-colors text-ocean-100"><svg class="w-5 h-5 text-sunset-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>About Us</a>
                <a href="#destinasi" class="mobile-link flex items-center gap-3 p-3 rounded-lg hover:bg-ocean-800/50 transition-colors text-ocean-100"><svg class="w-5 h-5 text-sunset-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"/></svg>Destinasi</a>
                <a href="#petualangan" class="mobile-link flex items-center gap-3 p-3 rounded-lg hover:bg-ocean-800/50 transition-colors text-ocean-100"><svg class="w-5 h-5 text-sunset-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M14.828 14.828a4 4 0 01-5.656 0M9 10h.01M15 10h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>Petualangan</a>
                <a href="#penutup" class="mobile-link flex items-center gap-3 p-3 rounded-lg hover:bg-ocean-800/50 transition-colors text-ocean-100"><svg class="w-5 h-5 text-sunset-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4.318 6.318a4.5 4.5 0 000 6.364L12 20.364l7.682-7.682a4.5 4.5 0 00-6.364-6.364L12 7.636l-1.318-1.318a4.5 4.5 0 00-6.364 0z"/></svg>Penutup</a>
            </div>
        </div>
    </div>

    <!-- Hero Section -->
    <section id="home" class="relative min-h-screen flex items-center hero-bg overflow-hidden">
        <div class="wave-container">
            <svg class="wave" viewBox="0 0 1440 120" fill="none"><path fill="rgba(74, 124, 35, 0.2)" d="M0,96L48,88C96,80,192,64,288,69C384,75,480,101,576,104C672,107,768,85,864,80C960,75,1056,85,1152,90C1248,96,1344,96,1392,96L1440,96L1440,120L1392,120C1344,120,1248,120,1152,120C1056,120,960,120,864,120C768,120,672,120,576,120C480,120,384,120,288,120C192,120,96,120,48,120L0,120Z"/><path fill="rgba(13, 92, 117, 0.3)" d="M0,112L48,104C96,96,192,80,288,82C384,85,480,107,576,112C672,117,768,104,864,96C960,88,1056,85,1152,88C1248,91,1344,99,1392,104L1440,107L1440,120L1392,120C1344,120,1248,120,1152,120C1056,120,960,120,864,120C768,120,672,120,576,120C480,120,384,120,288,120C192,120,96,120,48,120L0,120Z"/></svg>
        </div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pt-16 relative z-10">
            <div class="grid lg:grid-cols-2 gap-8 items-center">
                <div class="text-center lg:text-left">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-jungle-500/20 border border-jungle-400/30 mb-4 stagger-item"><span class="w-2 h-2 rounded-full bg-jungle-400 animate-pulse"></span><span class="text-jungle-300 text-xs font-medium">Island of Gods</span></div>
                    <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl font-bold leading-tight mb-4 stagger-item"><span class="text-earth-100">Temukan</span><br><span class="bg-gradient-to-r from-jungle-300 via-ocean-300 to-sunset-400 bg-clip-text text-transparent">Keajaiban Bali</span></h1>
                    <p class="text-base text-ocean-200 mb-6 max-w-md stagger-item">Jelajahi pantai eksotis, sawah terasering, pura bersejarah, dan petualangan tak terlupakan di Pulau Dewata.</p>
                    <div class="flex flex-col sm:flex-row gap-3 justify-center lg:justify-start stagger-item">
                        <a href="#destinasi" class="btn-primary px-6 py-3 rounded-xl font-semibold text-white flex items-center justify-center gap-2 text-sm"><svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/></svg>Mulai Eksplorasi</a>
                        <a href="https://wa.me/6285361577991?text=Halo%20PulauDewata!" target="_blank" class="whatsapp-btn px-6 py-3 rounded-xl font-semibold text-white flex items-center justify-center gap-2 text-sm"><svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>Hubungi Kami</a>
                    </div>
                </div>

                <!-- 3D Bali Animation -->
                <div class="relative stagger-item flex justify-center items-center py-8">
                    <div class="bali-scene relative" style="width: 400px; height: 350px;">
                        <div class="bali-world relative" style="width: 400px; height: 350px;">
                            <!-- Stars -->
                            <div class="star" style="top: 20px; left: 40px;"></div>
                            <div class="star" style="top: 35px; left: 120px; animation-delay: 0.5s;"></div>
                            <div class="star" style="top: 25px; left: 250px; animation-delay: 1s;"></div>
                            <div class="star" style="top: 50px; left: 320px; animation-delay: 1.5s;"></div>
                            <!-- Sky & Sun -->
                            <div class="bali-sky"></div>
                            <div class="bali-sun"></div>
                            <!-- Ocean -->
                            <div class="bali-ocean"><div class="ocean-wave"></div><div class="ocean-wave" style="top: 20px; animation-delay: -2s;"></div><div class="ocean-wave" style="top: 40px; animation-delay: -4s;"></div></div>
                            <!-- Beach -->
                            <div class="bali-beach"></div>
                            <!-- Mountain -->
                            <div class="bali-mountain"><div class="mountain-base"></div><div class="mountain-peak"></div><div class="volcano-glow"></div></div>
                            <!-- Palm Trees -->
                            <div class="palm-tree" style="left: 50px; bottom: 70px; transform: translateZ(20px);"><div class="palm-trunk"></div><div class="palm-leaves"><div class="palm-leaf" style="--r: -60deg;"></div><div class="palm-leaf" style="--r: -30deg;"></div><div class="palm-leaf" style="--r: 0deg;"></div><div class="palm-leaf" style="--r: 30deg;"></div><div class="palm-leaf" style="--r: 60deg;"></div><div class="palm-leaf" style="--r: 90deg;"></div><div class="palm-leaf" style="--r: 120deg;"></div><div class="palm-leaf" style="--r: 150deg;"></div></div></div>
                            <div class="palm-tree" style="right: 40px; bottom: 60px; transform: translateZ(30px) scale(0.8);"><div class="palm-trunk"></div><div class="palm-leaves"><div class="palm-leaf" style="--r: -60deg;"></div><div class="palm-leaf" style="--r: -30deg;"></div><div class="palm-leaf" style="--r: 0deg;"></div><div class="palm-leaf" style="--r: 30deg;"></div><div class="palm-leaf" style="--r: 60deg;"></div><div class="palm-leaf" style="--r: 90deg;"></div><div class="palm-leaf" style="--r: 120deg;"></div><div class="palm-leaf" style="--r: 150deg;"></div></div></div>
                            <!-- Temples -->
                            <div class="bali-temple" style="left: 140px; bottom: 75px; transform: translateZ(50px);"><div class="temple-base"></div><div class="temple-tier temple-tier-1"></div><div class="temple-tier temple-tier-2"></div><div class="temple-tier temple-tier-3"></div><div class="temple-tier temple-top"></div></div>
                            <div class="bali-temple" style="right: 120px; bottom: 65px; transform: translateZ(40px) scale(0.7);"><div class="temple-base"></div><div class="temple-tier temple-tier-1"></div><div class="temple-tier temple-tier-2"></div><div class="temple-tier temple-tier-3"></div><div class="temple-tier temple-top"></div></div>
                        </div>
                        <!-- Labels -->
                        <div class="absolute top-2 left-2 px-2 py-0.5 rounded-full bg-jungle-500/30 border border-jungle-400/50 text-jungle-300 text-xs">Pura</div>
                        <div class="absolute bottom-16 right-2 px-2 py-0.5 rounded-full bg-ocean-500/30 border border-ocean-400/50 text-ocean-300 text-xs">Pantai</div>
                        <div class="absolute top-1/3 right-0 px-2 py-0.5 rounded-full bg-earth-500/30 border border-earth-400/50 text-earth-300 text-xs">Gunung</div>
                    </div>
                </div>
            </div>

            <div class="grid grid-cols-2 md:grid-cols-4 gap-3 mt-12 stagger-item">
                <div class="text-center p-3 rounded-xl bg-ocean-800/30 border border-ocean-400/20"><p class="font-display text-2xl font-bold text-jungle-300">50+</p><p class="text-xs text-ocean-300">Destinasi</p></div>
                <div class="text-center p-3 rounded-xl bg-ocean-800/30 border border-ocean-400/20"><p class="font-display text-2xl font-bold text-sunset-400">100+</p><p class="text-xs text-ocean-300">Pengalaman</p></div>
                <div class="text-center p-3 rounded-xl bg-ocean-800/30 border border-ocean-400/20"><p class="font-display text-2xl font-bold text-earth-300">9</p><p class="text-xs text-ocean-300">Guide Ahli</p></div>
                <div class="text-center p-3 rounded-xl bg-ocean-800/30 border border-ocean-400/20"><p class="font-display text-2xl font-bold text-ocean-300">10K+</p><p class="text-xs text-ocean-300">Review</p></div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-16 relative bg-gradient-to-b from-ocean-900 to-jungle-900/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal">
                <div class="text-center mb-12">
                    <span class="inline-block px-3 py-1 rounded-full bg-sunset-500/20 text-sunset-400 text-xs font-medium mb-3">Tentang Kami</span>
                    <h2 class="font-display text-3xl md:text-4xl font-bold mb-3"><span class="text-earth-100">Mengapa</span> <span class="text-jungle-300">PulauDewata?</span></h2>
                    <p class="text-ocean-200 max-w-xl mx-auto text-sm">Tim lokal berdedikasi menghadirkan pengalaman terbaik untuk menjelajahi keindahan Bali.</p>
                </div>
                <div class="grid md:grid-cols-3 gap-6">
                    <div class="destination-card rounded-xl p-6 text-center group">
                        <div class="w-12 h-12 mx-auto mb-4 rounded-xl bg-gradient-to-br from-jungle-400 to-jungle-600 flex items-center justify-center group-hover:scale-110 transition-transform"><svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg></div>
                        <h3 class="font-display text-lg font-bold text-earth-100 mb-2">Terpercaya</h3>
                        <p class="text-ocean-300 text-sm">Guide berpengalaman dan bersertifikat.</p>
                    </div>
                    <div class="destination-card rounded-xl p-6 text-center group">
                        <div class="w-12 h-12 mx-auto mb-4 rounded-xl bg-gradient-to-br from-ocean-400 to-ocean-600 flex items-center justify-center group-hover:scale-110 transition-transform"><svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3.055 11H5a2 2 0 012 2v1a2 2 0 002 2 2 2 0 012 2v2.945M8 3.935V5.5A2.5 2.5 0 0010.5 8h.5a2 2 0 012 2 2 2 0 104 0 2 2 0 012-2h1.064M15 20.488V18a2 2 0 012-2h3.064M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg></div>
                        <h3 class="font-display text-lg font-bold text-earth-100 mb-2">Lokal Autentik</h3>
                        <p class="text-ocean-300 text-sm">Jelajahi spot tersembunyi Bali.</p>
                    </div>
                    <div class="destination-card rounded-xl p-6 text-center group">
                        <div class="w-12 h-12 mx-auto mb-4 rounded-xl bg-gradient-to-br from-earth-400 to-earth-600 flex items-center justify-center group-hover:scale-110 transition-transform"><svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg></div>
                        <h3 class="font-display text-lg font-bold text-earth-100 mb-2">Harga Transparan</h3>
                        <p class="text-ocean-300 text-sm">Tanpa biaya tersembunyi.</p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Destinasi Section -->
    <section id="destinasi" class="py-16 relative bg-gradient-to-b from-jungle-900/50 to-ocean-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal">
                <div class="text-center mb-12">
                    <span class="inline-block px-3 py-1 rounded-full bg-jungle-500/20 text-jungle-300 text-xs font-medium mb-3">Destinasi Populer</span>
                    <h2 class="font-display text-3xl md:text-4xl font-bold mb-3"><span class="text-ocean-200">Tempat Wisata</span> <span class="text-sunset-400">Terbaik</span></h2>
                </div>
                <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6" id="destinationGrid"></div>
            </div>
        </div>
    </section>

    <!-- Petualangan Unik Section -->
    <section id="petualangan" class="py-16 relative bg-gradient-to-b from-ocean-900 to-earth-900/50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal">
                <div class="text-center mb-12">
                    <span class="inline-block px-3 py-1 rounded-full bg-earth-500/20 text-earth-300 text-xs font-medium mb-3">Pengalaman Unik</span>
                    <h2 class="font-display text-3xl md:text-4xl font-bold mb-3"><span class="text-jungle-300">Petualangan</span> <span class="text-earth-100">Seru</span></h2>
                </div>
                <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-6" id="adventureGrid"></div>
            </div>
        </div>
    </section>

    <!-- Review Section -->
    <section id="review" class="py-16 relative bg-gradient-to-b from-earth-900/50 to-ocean-900">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="reveal">
                <div class="text-center mb-12">
                    <span class="inline-block px-3 py-1 rounded-full bg-sunset-500/20 text-sunset-400 text-xs font-medium mb-3">Ulasan</span>
                    <h2 class="font-display text-3xl md:text-4xl font-bold mb-3"><span class="text-earth-100">Bagikan</span> <span class="text-jungle-300">Pengalamanmu</span></h2>
                </div>
                <div class="max-w-xl mx-auto">
                    <form id="reviewForm" class="destination-card rounded-xl p-6">
                        <div class="mb-4">
                            <label for="reviewerName" class="block text-earth-100 font-medium mb-1 text-sm">Nama Lengkap</label>
                            <input type="text" id="reviewerName" required class="w-full px-3 py-2 rounded-lg bg-ocean-800/50 border border-ocean-400/30 text-earth-100 placeholder-ocean-400 focus:outline-none focus:border-sunset-400 text-sm" placeholder="Nama Anda">
                        </div>
                        <div class="mb-4">
                            <label class="block text-earth-100 font-medium mb-2 text-sm">Rating</label>
                            <div class="star-rating">
                                <input type="radio" id="star5" name="rating" value="5"><label for="star5" title="5">&#9733;</label>
                                <input type="radio" id="star4" name="rating" value="4"><label for="star4" title="4">&#9733;</label>
                                <input type="radio" id="star3" name="rating" value="3"><label for="star3" title="3">&#9733;</label>
                                <input type="radio" id="star2" name="rating" value="2"><label for="star2" title="2">&#9733;</label>
                                <input type="radio" id="star1" name="rating" value="1"><label for="star1" title="1">&#9733;</label>
                            </div>
                        </div>
                        <div class="mb-4">
                            <label for="reviewText" class="block text-earth-100 font-medium mb-1 text-sm">Ulasan Anda</label>
                            <textarea id="reviewText" rows="3" required class="w-full px-3 py-2 rounded-lg bg-ocean-800/50 border border-ocean-400/30 text-earth-100 placeholder-ocean-400 focus:outline-none focus:border-sunset-400 text-sm resize-none" placeholder="Ceritakan pengalaman Anda..."></textarea>
                        </div>
                        <button type="submit" class="w-full btn-primary py-3 rounded-lg font-semibold text-white flex items-center justify-center gap-2 text-sm">
                            <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413z"/></svg>
                            Kirim via WhatsApp
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Penutup Section -->
    <section id="penutup" class="py-16 relative overflow-hidden">
        <div class="absolute inset-0 bg-gradient-to-br from-jungle-900 via-ocean-900 to-earth-900"></div>
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 relative z-10">
            <div class="reveal text-center">
                <h2 class="font-display text-3xl md:text-5xl font-bold mb-4"><span class="text-earth-100">Bersiaplah untuk</span><br><span class="bg-gradient-to-r from-jungle-300 via-ocean-300 to-sunset-400 bg-clip-text text-transparent">Petualangan Impianmu</span></h2>
                <p class="text-ocean-200 mb-8 max-w-lg mx-auto">Bali menanti kedatanganmu. Hubungi kami sekarang!</p>
                <div class="flex flex-col sm:flex-row gap-3 justify-center mb-8">
                    <a href="#destinasi" class="btn-primary px-6 py-3 rounded-xl font-semibold text-white flex items-center justify-center gap-2">Lihat Destinasi</a>
                    <a href="https://wa.me/6285361577991?text=Halo%20PulauDewata!%20Saya%20ingin%20memesan%20paket%20wisata" target="_blank" class="whatsapp-btn px-6 py-3 rounded-xl font-semibold text-white flex items-center justify-center gap-2">Hubungi via WhatsApp</a>
                </div>
                <div class="grid sm:grid-cols-3 gap-4 max-w-lg mx-auto">
                    <div class="p-3 rounded-xl bg-ocean-800/30 border border-ocean-400/20"><p class="text-xs text-ocean-300">Email</p><p class="text-earth-100 font-medium text-sm">info@pulaudewata.id</p></div>
                    <a href="https://wa.me/6285361577991" target="_blank" class="p-3 rounded-xl bg-ocean-800/30 border border-ocean-400/20 hover:border-jungle-400/50 transition-colors block"><p class="text-xs text-ocean-300">WhatsApp</p><p class="text-earth-100 font-medium text-sm">+62 853-6157-7991</p></a>
                    <div class="p-3 rounded-xl bg-ocean-800/30 border border-ocean-400/20"><p class="text-xs text-ocean-300">Lokasi</p><p class="text-earth-100 font-medium text-sm">Ubud, Bali</p></div>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="py-6 bg-ocean-950 border-t border-ocean-400/10">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            <p class="text-ocean-400 text-sm">2024 PulauDewata. Dibuat dengan cinta untuk Bali.</p>
        </div>
    </footer>

    <!-- Modal -->
    <div id="modal" class="fixed inset-0 z-50 hidden">
        <div class="modal-overlay absolute inset-0" id="modalOverlay"></div>
        <div class="relative z-10 flex items-center justify-center min-h-screen p-4">
            <div class="modal-content bg-ocean-900 rounded-2xl max-w-3xl w-full max-h-[90vh] overflow-y-auto border border-ocean-400/30"><div id="modalContent"></div></div>
        </div>
    </div>

    <script>
        // Data
        const guides = [
            { number: "0812-3456-7890", name: "Azka Safira" },
            { number: "0813-4567-8901", name: "Dewi Mutiara Fitri" },
            { number: "0814-5678-9012", name: "Ghaniyah Asy Syafiq" },
            { number: "0815-6789-0123", name: "Humaisyi" },
            { number: "0816-7890-1234", name: "Siti Mahdalena" },
            { number: "0817-8901-2345", name: "Qur'atan Aiyun" },
            { number: "0818-9012-3456", name: "Farhan Illiyin" },
            { number: "0819-0123-4567", name: "Shabrun Jamil" },
            { number: "0820-1234-5678", name: "Muhammad Zidan Al Azam" }
        ];

        const destinations = [
            { id: 1, name: "Pura Tanah Lot", image: "https://images.unsplash.com/photo-1555400038-63f5ba517a47?w=600&h=400&fit=crop", description: "Pura ikonik di atas batu karang dengan pemandangan sunset spektakuler.", location: "Tabanan, Bali", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3945.8615!2d115.0845!3d-8.6211!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd238%3A0x5030bfbca8332f0!2sTanah%20Lot!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "Warung Pantai", specialty: "Seafood & Sunset Dinner", rating: "4.8" }, guide: guides[0] },
            { id: 2, name: "Tegallalang Rice Terrace", image: "https://images.unsplash.com/photo-1537996194471-e657df975ab4?w=600&h=400&fit=crop", description: "Sawah terasering hijau nan asri dengan backdrop bukit yang memukau.", location: "Ubud, Bali", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3945.5!2d115.28!3d-8.4!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd191!2sTegallalang!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "Tis Cafe", specialty: "Organic Balinese Cuisine", rating: "4.7" }, guide: guides[1] },
            { id: 3, name: "Pantai Kelingking", image: "https://images.unsplash.com/photo-1577717903315-1691ae25ab3f?w=600&h=400&fit=crop", description: "Pantai dengan formasi batu mirip dinosaurus dan air laut jernih biru.", location: "Nusa Penida, Bali", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3944.5!2d115.46!3d-8.73!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd2!2sKelingking!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "Kelingking Beach Bar", specialty: "Fresh Coconut & Grill", rating: "4.6" }, guide: guides[2] },
            { id: 4, name: "Pura Uluwatu", image: "https://images.unsplash.com/photo-1518548419970-58e3b4079ab2?w=600&h=400&fit=crop", description: "Pura kuno di tebing tinggi dengan pertunjukan Kecak saat sunset.", location: "Uluwatu, Bali", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3944.8!2d115.09!3d-8.83!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd2!2sUluwatu!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "Single Fin", specialty: "Cliffside Dining", rating: "4.9" }, guide: guides[3] },
            { id: 5, name: "Gitgit Waterfall", image: "https://images.unsplash.com/photo-1432405972618-c60b0225b8f9?w=600&h=400&fit=crop", description: "Air terjun kembar setinggi 35 meter di tengah hutan tropis.", location: "Buleleng, Bali", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3946.2!2d115.02!3d-8.17!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd2!2sGitgit!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "Warung Air Terjun", specialty: "Traditional Balinese", rating: "4.5" }, guide: guides[4] },
            { id: 6, name: "Sacred Monkey Forest", image: "https://images.unsplash.com/photo-1540959733332-eab4deabeeaf?w=600&h=400&fit=crop", description: "Hutan lindung dengan ratusan monyet dan pura kuno.", location: "Ubud, Bali", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3945.4!2d115.26!3d-8.52!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd2!2sMonkey%20Forest!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "Bebek Bengil", specialty: "Crispy Duck", rating: "4.7" }, guide: guides[5] }
        ];

        const adventures = [
            { id: 1, name: "White Water Rafting", image: "https://images.unsplash.com/photo-1476514525535-07fb3b4ae5f1?w=600&h=400&fit=crop", description: "Arungi jeram Sungai Ayung dengan pemandangan tebing dan air terjun.", location: "Ayung River, Ubud", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3945.5!2d115.25!3d-8.45!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd2!2sAyung!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "Rafting Restaurant", specialty: "Riverside BBQ", rating: "4.8" }, guide: guides[6] },
            { id: 2, name: "Sunrise Trekking Mount Batur", image: "https://images.unsplash.com/photo-1464822759023-fed622ff2c3b?w=600&h=400&fit=crop", description: "Pendakian malam ke puncak gunung berapi aktif untuk menyaksikan matahari terbit.", location: "Kintamani, Bali", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3946.5!2d115.38!3d-8.24!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd2!2sBatur!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "Volcano Coffee", specialty: "Mountain Breakfast", rating: "4.9" }, guide: guides[7] },
            { id: 3, name: "Scuba Diving Tulamben", image: "https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=600&h=400&fit=crop", description: "Selam di bangkai kapal USAT Liberty dengan kehidupan laut yang menakjubkan.", location: "Tulamben, Karangasem", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3947.2!2d115.59!3d-8.28!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd2!2sTulamben!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "Liberty Beach Restaurant", specialty: "Seafood Grill", rating: "4.7" }, guide: guides[8] },
            { id: 4, name: "ATV Adventure", image: "https://images.unsplash.com/photo-1558618666-fcd25c85cd64?w=600&h=400&fit=crop", description: "Jelajahi desa, sawah, dan hutan dengan ATV off-road seru.", location: "Singapadu, Gianyar", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3945.8!2d115.31!3d-8.58!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd2!2sSingapadu!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "ATV Cafe", specialty: "Off-road Burgers", rating: "4.6" }, guide: guides[0] },
            { id: 5, name: "Surfing di Canggu", image: "https://images.unsplash.com/photo-1502680390469-be75c86b636f?w=600&h=400&fit=crop", description: "Belajar surfing di pantai terbaik Bali dengan instruktur profesional.", location: "Canggu, Badung", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3944.6!2d115.14!3d-8.65!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd2!2sCanggu!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "The Lawn", specialty: "Beachside Bowls", rating: "4.8" }, guide: guides[1] },
            { id: 6, name: "Campuhan Ridge Walk", image: "https://images.unsplash.com/photo-1501785888041-af3ef285b470?w=600&h=400&fit=crop", description: "Jalan santai di puncak bukit dengan pemandangan lembah hijau.", location: "Ubud, Gianyar", mapEmbed: "https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3945.4!2d115.26!3d-8.51!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x2dd2!2sCampuhan!5e0!3m2!1sen!2sid!4v1699000000000", restaurant: { name: "Karsa Cafe", specialty: "Healthy Bowls", rating: "4.7" }, guide: guides[2] }
        ];

        const sectionPopups = [
            { section: 'about', title: 'Tim Profesional', message: 'Guide bersertifikat & berpengalaman 5+ tahun!', position: 'bottom-right', delay: 3000 },
            { section: 'destinasi', title: 'Promo Spesial!', message: 'Diskon 15% untuk 2+ destinasi!', position: 'bottom-left', delay: 5000 },
            { section: 'petualangan', title: 'Paket Bundel!', message: '3 petualangan hanya Rp 2.5 juta!', position: 'bottom-right', delay: 5000 }
        ];

        let promoShown = false;
        let sectionPopupState = { about: false, destinasi: false, petualangan: false };

        document.addEventListener('DOMContentLoaded', () => {
            initParticles();
            initNavigation();
            initScrollReveal();
            renderCards();
            initStaggerAnimation();
            initPromoPopup();
            initSectionPopups();
            initReviewForm();
        });

        function initParticles() {
            const container = document.getElementById('particles');
            if (!container) return;
            const colors = ['#4A7C23', '#1A8BA3', '#A0522D', '#FF6B35'];
            for (let i = 0; i < 20; i++) {
                const particle = document.createElement('div');
                particle.className = 'particle';
                const size = Math.max(4, Math.random() * 8 + 4);
                particle.style.width = `${size}px`;
                particle.style.height = `${size}px`;
                particle.style.left = `${Math.random() * 100}%`;
                particle.style.top = `${Math.random() * 100}%`;
                particle.style.background = colors[Math.floor(Math.random() * colors.length)];
                particle.style.animationDelay = `${Math.random() * 15}s`;
                container.appendChild(particle);
            }
        }

        function initNavigation() {
            const menuBtn = document.getElementById('menuBtn');
            const closeNav = document.getElementById('closeNav');
            const mobileNav = document.getElementById('mobileNav');
            const mobileLinks = document.querySelectorAll('.mobile-link');
            const navbar = document.getElementById('navbar');

            if (menuBtn && mobileNav) menuBtn.addEventListener('click', () => mobileNav.classList.add('open'));
            if (closeNav && mobileNav) closeNav.addEventListener('click', () => mobileNav.classList.remove('open'));
            mobileLinks.forEach(link => link.addEventListener('click', () => mobileNav.classList.remove('open')));
            window.addEventListener('scroll', () => {
                if (window.scrollY > 100) navbar.classList.add('bg-ocean-900/95', 'backdrop-blur-lg');
                else navbar.classList.remove('bg-ocean-900/95', 'backdrop-blur-lg');
            });
        }

        function initScrollReveal() {
            const reveals = document.querySelectorAll('.reveal');
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => { if (entry.isIntersecting) entry.target.classList.add('active'); });
            }, { threshold: 0.1 });
            reveals.forEach(el => observer.observe(el));
        }

        function initStaggerAnimation() {
            const items = document.querySelectorAll('.stagger-item');
            items.forEach((item, i) => setTimeout(() => item.classList.add('visible'), 100 + (i * 100)));
        }

        function renderCards() {
            const destGrid = document.getElementById('destinationGrid');
            const advGrid = document.getElementById('adventureGrid');
            if (destGrid) destGrid.innerHTML = destinations.map(d => createCard(d, 'destination')).join('');
            if (advGrid) advGrid.innerHTML = adventures.map(a => createCard(a, 'adventure')).join('');
        }

        function createCard(item, type) {
            return `<div class="destination-card rounded-xl overflow-hidden cursor-pointer group" onclick="openModal(${item.id}, '${type}')">
                <div class="relative h-44 overflow-hidden">
                    <img src="${item.image}" alt="${item.name}" class="w-full h-full object-cover">
                    <div class="absolute inset-0 bg-gradient-to-t from-ocean-900 via-ocean-900/20 to-transparent"></div>
                    <div class="absolute bottom-3 left-3 right-3">
                        <div class="flex items-center gap-1 text-jungle-300 text-xs mb-1"><svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/></svg>${item.location}</div>
                        <h3 class="font-display text-lg font-bold text-earth-100">${item.name}</h3>
                    </div>
                </div>
                <div class="p-4">
                    <p class="text-ocean-300 text-xs mb-3 line-clamp-2">${item.description}</p>
                    <div class="flex items-center justify-between">
                        <div class="flex items-center gap-1"><span class="text-sunset-400 font-semibold text-sm">${item.restaurant.rating}</span><svg class="w-3 h-3 text-sunset-400" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2l3.09 6.26L22 9.27l-5 4.87 1.18 6.88L12 17.77l-6.18 3.25L7 14.14 2 9.27l6.91-1.01L12 2z"/></svg></div>
                        <span class="text-jungle-300 text-xs flex items-center gap-1 group-hover:translate-x-1 transition-transform">Detail<svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 5l7 7-7 7"/></svg></span>
                    </div>
                </div>
            </div>`;
        }

        function initPromoPopup() { setTimeout(() => { if (!promoShown) showPromoPopup(); }, 2000); }
        function showPromoPopup() { document.getElementById('promoPopup').classList.remove('hidden'); promoShown = true; }
        function closePromoPopup() { document.getElementById('promoPopup').classList.add('hidden'); }

        function initSectionPopups() {
            ['about', 'destinasi', 'petualangan'].forEach(sectionId => {
                const section = document.getElementById(sectionId);
                if (section) {
                    const observer = new IntersectionObserver((entries) => {
                        entries.forEach(entry => {
                            if (entry.isIntersecting && !sectionPopupState[sectionId]) {
                                const popupData = sectionPopups.find(p => p.section === sectionId);
                                if (popupData) setTimeout(() => { showSectionPopup(popupData); sectionPopupState[sectionId] = true; }, popupData.delay);
                            }
                        });
                    }, { threshold: 0.3 });
                    observer.observe(section);
                }
            });
        }

        function showSectionPopup(data) {
            const container = document.getElementById('sectionPopups');
            if (!container) return;
            const popup = document.createElement('div');
            popup.className = `section-popup popup-${data.position}`;
            popup.innerHTML = `<div class="flex items-start gap-3"><div class="w-8 h-8 rounded-full bg-gradient-to-br from-sunset-400 to-sunset-600 flex items-center justify-center flex-shrink-0"><svg class="w-4 h-4 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M11 5.882V19.24a1.76 1.76 0 01-3.417.592l-2.147-6.15M18 13a3 3 0 100-6M5.436 13.683A4.001 4.001 0 017 6h1.832c4.1 0 7.625-1.234 9.168-3v14c-1.543-1.766-5.067-3-9.168-3H7a3.988 3.988 0 01-1.564-.317z"/></svg></div><div class="flex-1"><h4 class="text-earth-100 font-bold text-sm mb-1">${data.title}</h4><p class="text-ocean-200 text-xs">${data.message}</p><a href="https://wa.me/6285361577991?text=Halo!%20Tertarik%20${encodeURIComponent(data.title)}" target="_blank" class="inline-flex items-center gap-1 mt-2 text-xs text-sunset-400 hover:text-sunset-300 font-medium">Hubungi<svg class="w-3 h-3" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/></svg></a></div><button onclick="this.parentElement.parentElement.remove()" class="text-ocean-400 hover:text-ocean-200"><svg class="w-4 h-4" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg></button></div>`;
            container.appendChild(popup);
            setTimeout(() => popup.remove(), 12000);
        }

        function initReviewForm() {
            document.getElementById('reviewForm').addEventListener('submit', function(e) {
                e.preventDefault();
                const name = document.getElementById('reviewerName').value;
                const rating = document.querySelector('input[name="rating"]:checked');
                const review = document.getElementById('reviewText').value;
                if (!name || !rating || !review) { alert('Mohon lengkapi semua field!'); return; }
                const message = `*ULASAN PULAUDEWATA*%0A%0ANama: ${encodeURIComponent(name)}%0ARating: ${rating.value} Bintang%0A%0AUlasan:%0A${encodeURIComponent(review)}%0A%0A_Dikirim via website_`;
                window.open(`https://wa.me/6285361577991?text=${message}`, '_blank');
                this.reset();
            });
        }

        function openModal(id, type) {
            const data = type === 'destination' ? destinations.find(d => d.id === id) : adventures.find(a => a.id === id);
            if (!data) return;
            document.getElementById('modalContent').innerHTML = `
                <div class="relative">
                    <div class="relative h-48 md:h-56">
                        <img src="${data.image}" alt="${data.name}" class="w-full h-full object-cover">
                        <div class="absolute inset-0 bg-gradient-to-t from-ocean-900 via-ocean-900/40 to-transparent"></div>
                        <button onclick="closeModal()" class="absolute top-3 right-3 w-8 h-8 rounded-full bg-ocean-900/80 flex items-center justify-center hover:bg-ocean-800"><svg class="w-4 h-4 text-earth-100" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"/></svg></button>
                        <div class="absolute bottom-4 left-4 right-4">
                            <div class="flex items-center gap-1 text-jungle-300 text-xs mb-1"><svg class="w-3 h-3" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"/></svg>${data.location}</div>
                            <h2 class="font-display text-xl md:text-2xl font-bold text-earth-100">${data.name}</h2>
                        </div>
                    </div>
                    <div class="p-5">
                        <p class="text-ocean-200 text-sm mb-5">${data.description}</p>
                        <div class="mb-5 p-4 rounded-lg bg-earth-600/20 border border-earth-400/30">
                            <h3 class="font-display text-base font-bold text-earth-100 mb-2 flex items-center gap-2"><svg class="w-4 h-4 text-sunset-400" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253"/></svg>Kuliner Terdekat</h3>
                            <p class="text-earth-100 font-medium text-sm">${data.restaurant.name}</p>
                            <p class="text-earth-300 text-xs">${data.restaurant.specialty}</p>
                        </div>
                        <div class="mb-5">
                            <h3 class="font-display text-base font-bold text-earth-100 mb-2 flex items-center gap-2"><svg class="w-4 h-4 text-jungle-300" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M9 20l-5.447-2.724A1 1 0 013 16.382V5.618a1 1 0 011.447-.894L9 7m0 13l6-3m-6 3V7m6 10l4.553 2.276A1 1 0 0021 18.382V7.618a1 1 0 00-.553-.894L15 4m0 13V4m0 0L9 7"/></svg>Lokasi Maps</h3>
                            <div class="rounded-lg overflow-hidden border border-ocean-400/30 h-40"><iframe src="${data.mapEmbed}" width="100%" height="100%" style="border:0;" allowfullscreen="" loading="lazy"></iframe></div>
                        </div>
                        <div>
                            <h3 class="font-display text-base font-bold text-earth-100 mb-2 flex items-center gap-2"><svg class="w-4 h-4 text-ocean-300" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 20h5v-2a3 3 0 00-5.356-1.857M17 20H7m10 0v-2c0-.656-.126-1.283-.356-1.857M7 20H2v-2a3 3 0 015.356-1.857M7 20v-2c0-.656.126-1.283.356-1.857m0 0a5.002 5.002 0 019.288 0M15 7a3 3 0 11-6 0 3 3 0 016 0zm6 3a2 2 0 11-4 0 2 2 0 014 0zM7 10a2 2 0 11-4 0 2 2 0 014 0z"/></svg>Guide Tersedia</h3>
                            <div class="guide-card rounded-lg p-4 border border-ocean-400/20">
                                <div class="flex items-center gap-3">
                                    <div class="w-12 h-12 rounded-full bg-gradient-to-br from-jungle-500 to-ocean-500 flex items-center justify-center text-earth-100 font-bold">${data.guide.name.charAt(0)}</div>
                                    <div class="flex-1">
                                        <p class="text-xs text-ocean-400 uppercase tracking-wider">Nama Guide</p>
                                        <p class="editable text-earth-100 font-semibold" contenteditable="true">${data.guide.name}</p>
                                        <div class="flex items-center gap-1 mt-1">
                                            <svg class="w-3 h-3 text-jungle-300" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M3 5a2 2 0 012-2h3.28a1 1 0 01.948.684l1.498 4.493a1 1 0 01-.502 1.21l-2.257 1.13a11.042 11.042 0 005.516 5.516l1.13-2.257a1 1 0 011.21-.502l4.493 1.498a1 1 0 01.684.949V19a2 2 0 01-2 2h-1C9.716 21 3 14.284 3 6V5z"/></svg>
                                            <p class="editable text-ocean-200 text-sm" contenteditable="true">${data.guide.number}</p>
                                        </div>
                                    </div>
                                </div>
                            </div>
                        </div>
                    </div>
                </div>`;
            document.getElementById('modal').classList.remove('hidden');
            document.body.style.overflow = 'hidden';
            document.getElementById('modalOverlay').onclick = closeModal;
        }

        function closeModal() {
            document.getElementById('modal').classList.add('hidden');
            document.body.style.overflow = '';
        }

        window.closeModal = closeModal;
        window.openModal = openModal;
        window.closePromoPopup = closePromoPopup;
    </script>
</body>
</html>
