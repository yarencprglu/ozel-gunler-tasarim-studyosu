<!DOCTYPE html>
<html lang="tr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Önemli Günler Tasarım Stüdyosu</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter, Playfair Display, Montserrat, Cinzel -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@600;700&family=Inter:wght@400;500;600;700&family=Montserrat:wght@600;700;800&family=Playfair+Display:ital,wght@0,600;0,700;1,600&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <style>
        body {
            font-family: 'Inter', sans-serif;
            background-color: #0f172a;
            color: #f8fafc;
        }
        /* Özel kaydırma çubuğu */
        ::-webkit-scrollbar {
            width: 6px;
            height: 6px;
        }
        ::-webkit-scrollbar-track {
            background: #1e293b;
        }
        ::-webkit-scrollbar-thumb {
            background: #475569;
            border-radius: 9999px;
        }
        ::-webkit-scrollbar-thumb:hover {
            background: #64748b;
        }
        /* Range input özelleştirme */
        input[type="range"] {
            accent-color: #6366f1;
        }
        .canvas-checkerboard {
            background-image: linear-gradient(45deg, #1e293b 25%, transparent 25%),
                              linear-gradient(-45deg, #1e293b 25%, transparent 25%),
                              linear-gradient(45deg, transparent 75%, #1e293b 75%),
                              linear-gradient(-45deg, transparent 75%, #1e293b 75%);
            background-size: 20px 20px;
            background-position: 0 0, 0 10px, 10px -10px, -10px 0px;
        }
        html, body {
            height: auto !important;
            min-height: 100vh !important;
            overflow-y: auto !important;
            overflow-x: hidden !important;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col overflow-x-hidden overflow-y-auto">

    <!-- Üst Menü (Header) -->
    <header class="bg-slate-900 border-b border-slate-800 px-4 py-3 flex items-center justify-between shrink-0 z-20">
        <div class="flex items-center gap-3">
            <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-indigo-500 to-rose-500 flex items-center justify-center shadow-lg">
                <i data-lucide="sparkles" class="w-5 h-5 text-white"></i>
            </div>
            <div>
                <h1 class="text-base sm:text-lg font-bold tracking-tight text-white leading-tight">Tasarım Stüdyosu</h1>
                <p class="text-[11px] text-slate-400 hidden sm:block">Önemli Gün ve Haftalar İçin Dinamik Görsel Oluşturucu</p>
            </div>
        </div>
        <div class="flex items-center gap-2 sm:gap-3">
            <button id="randomBtn" class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-slate-800 hover:bg-slate-700 text-slate-200 text-xs sm:text-sm font-medium border border-slate-700 transition active:scale-95">
                <i data-lucide="shuffle" class="w-4 h-4 text-indigo-400"></i>
                <span class="hidden sm:inline">Rastgele Tasarım Öner</span>
                <span class="sm:hidden">Varyasyon</span>
            </button>
            <button id="downloadBtn" class="flex items-center gap-1.5 px-4 py-2 rounded-xl bg-indigo-600 hover:bg-indigo-500 text-white text-xs sm:text-sm font-semibold shadow-lg shadow-indigo-600/30 transition active:scale-95">
                <i data-lucide="download" class="w-4 h-4"></i>
                <span>PNG İndir</span>
            </button>
        </div>
    </header>

    <!-- Ana Çalışma Alanı -->
    <div class="flex-1 flex flex-col-reverse lg:flex-row">

        <!-- SOL PANEL: Ayarlar ve Kontroller -->
        <aside class="w-full lg:w-[400px] xl:w-[430px] bg-slate-900 border-t lg:border-t-0 lg:border-r border-slate-800 flex flex-col lg:min-h-[calc(100vh-110px)] shrink-0">
            
            <!-- Sekme Başlıkları -->
            <div class="grid grid-cols-4 bg-slate-950/60 border-b border-slate-800 p-1.5 gap-1 shrink-0">
                <button class="tab-btn active flex flex-col items-center gap-1 py-2 rounded-lg text-xs font-medium transition bg-slate-800 text-white" data-tab="content">
                    <i data-lucide="type" class="w-4 h-4"></i>
                    <span>İçerik</span>
                </button>
                <button class="tab-btn flex flex-col items-center gap-1 py-2 rounded-lg text-xs font-medium transition text-slate-400 hover:text-slate-200 hover:bg-slate-800/50" data-tab="photo">
                    <i data-lucide="image" class="w-4 h-4"></i>
                    <span>Fotoğraf</span>
                </button>
                <button class="tab-btn flex flex-col items-center gap-1 py-2 rounded-lg text-xs font-medium transition text-slate-400 hover:text-slate-200 hover:bg-slate-800/50" data-tab="design">
                    <i data-lucide="palette" class="w-4 h-4"></i>
                    <span>Tasarım</span>
                </button>
                <button class="tab-btn flex flex-col items-center gap-1 py-2 rounded-lg text-xs font-medium transition text-slate-400 hover:text-slate-200 hover:bg-slate-800/50" data-tab="effects">
                    <i data-lucide="sliders" class="w-4 h-4"></i>
                    <span>Efekt</span>
                </button>
            </div>

            <!-- Sekme İçerikleri -->
            <div class="flex-1 p-4 space-y-5">

                <!-- 1. SEKME: İÇERİK -->
                <div id="tab-content" class="tab-panel space-y-4">
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1.5">Önemli Gün / Konu Seçin</label>
                        <select id="occasionSelect" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-3 py-2.5 text-sm text-white focus:outline-none focus:ring-2 focus:ring-indigo-500">
                            <!-- JS ile doldurulacak -->
                        </select>
                        <button id="autoStyleBtn" class="mt-2 w-full flex items-center justify-center gap-1.5 py-2 px-3 rounded-xl bg-indigo-600/20 hover:bg-indigo-600/30 text-indigo-300 border border-indigo-500/40 text-xs font-medium transition active:scale-95">
                            <i data-lucide="wand-2" class="w-3.5 h-3.5"></i>
                            <span>Konuya Göre Otomatik Düzenle</span>
                        </button>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1.5">Tarih / Rozet Metni</label>
                        <input type="text" id="dateInput" placeholder="Örn: 29 EKİM 2026" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1.5">Ana Başlık</label>
                        <textarea id="titleInput" rows="2" placeholder="Başlığınızı yazın..." class="w-full bg-slate-800 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:ring-2 focus:ring-indigo-500 resize-none"></textarea>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1.5">Alt Mesaj / Açıklama</label>
                        <textarea id="subtitleInput" rows="3" placeholder="Mesajınızı yazın..." class="w-full bg-slate-800 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:ring-2 focus:ring-indigo-500 resize-none"></textarea>
                    </div>

                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-1.5">Marka / Kurum / İmza (İsteğe Bağlı)</label>
                        <input type="text" id="brandInput" placeholder="Örn: @kurumhesabi veya Kurum Adı" class="w-full bg-slate-800 border border-slate-700 rounded-xl px-3 py-2 text-sm text-white focus:outline-none focus:ring-2 focus:ring-indigo-500">
                    </div>
                </div>

                <!-- 2. SEKME: FOTOĞRAF -->
                <div id="tab-photo" class="tab-panel hidden space-y-4">
                    <!-- Sürükle Bırak Alanı -->
                    <div id="dropZone" class="border-2 border-dashed border-slate-700 hover:border-indigo-500 bg-slate-800/50 rounded-2xl p-5 text-center cursor-pointer transition group">
                        <input type="file" id="imageUpload" accept="image/*" class="hidden">
                        <div class="w-12 h-12 mx-auto rounded-full bg-slate-800 group-hover:bg-indigo-500/20 flex items-center justify-center mb-3 transition">
                            <i data-lucide="upload-cloud" class="w-6 h-6 text-indigo-400"></i>
                        </div>
                        <p class="text-sm font-medium text-slate-200">Fotoğraf yüklemek için tıklayın</p>
                        <p class="text-xs text-slate-400 mt-1">veya görseli buraya sürükleyip bırakın</p>
                    </div>

                    <div id="photoControls" class="space-y-4">
                        <div class="flex items-center justify-between">
                            <span class="text-xs font-semibold text-slate-300">Görsel Kullanım Modu</span>
                            <button id="removePhotoBtn" class="hidden text-xs text-rose-400 hover:text-rose-300 flex items-center gap-1">
                                <i data-lucide="trash-2" class="w-3.5 h-3.5"></i> Fotoğrafı Kaldır
                            </button>
                        </div>
                        <div class="grid grid-cols-2 gap-2">
                            <button class="photo-mode-btn active py-2 px-3 rounded-xl text-xs font-medium border border-indigo-500 bg-indigo-500/20 text-indigo-200 transition" data-mode="background">Arka Plan</button>
                            <button class="photo-mode-btn py-2 px-3 rounded-xl text-xs font-medium border border-slate-700 bg-slate-800 text-slate-300 hover:bg-slate-700 transition" data-mode="framed">Çerçeveli Odak</button>
                        </div>

                        <div class="space-y-3 pt-2 border-t border-slate-800">
                            <div>
                                <div class="flex justify-between text-xs mb-1">
                                    <span class="text-slate-300">Yakınlaştırma (Zoom)</span>
                                    <span id="zoomVal" class="text-indigo-400 font-mono">100%</span>
                                </div>
                                <input type="range" id="zoomSlider" min="50" max="250" value="100" class="w-full">
                            </div>
                            <div>
                                <div class="flex justify-between text-xs mb-1">
                                    <span class="text-slate-300">Yatay Kaydırma (X)</span>
                                    <span id="offsetXVal" class="text-indigo-400 font-mono">0%</span>
                                </div>
                                <input type="range" id="offsetXSlider" min="-100" max="100" value="0" class="w-full">
                            </div>
                            <div>
                                <div class="flex justify-between text-xs mb-1">
                                    <span class="text-slate-300">Dikey Kaydırma (Y)</span>
                                    <span id="offsetYVal" class="text-indigo-400 font-mono">0%</span>
                                </div>
                                <input type="range" id="offsetYSlider" min="-100" max="100" value="0" class="w-full">
                            </div>
                            <button id="resetTransformBtn" class="w-full py-1.5 text-xs text-slate-400 hover:text-white bg-slate-800 hover:bg-slate-700 rounded-lg transition">
                                Konum ve Ölçeği Sıfırla
                            </button>
                        </div>
                    </div>
                </div>

                <!-- 3. SEKME: TASARIM -->
                <div id="tab-design" class="tab-panel hidden space-y-5">
                    <!-- Format / Boyut -->
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-2">Format ve Boyut</label>
                        <div class="grid grid-cols-3 gap-2">
                            <button class="format-btn active flex flex-col items-center p-2.5 rounded-xl border border-indigo-500 bg-indigo-500/20 text-white transition" data-format="square">
                                <div class="w-5 h-5 border-2 border-current rounded-sm mb-1.5"></div>
                                <span class="text-[11px] font-medium">1:1 Gönderi</span>
                                <span class="text-[9px] text-slate-400">1080×1080</span>
                            </button>
                            <button class="format-btn flex flex-col items-center p-2.5 rounded-xl border border-slate-700 bg-slate-800 text-slate-300 hover:bg-slate-700 transition" data-format="story">
                                <div class="w-3.5 h-6 border-2 border-current rounded-sm mb-1"></div>
                                <span class="text-[11px] font-medium">9:16 Hikaye</span>
                                <span class="text-[9px] text-slate-400">1080×1920</span>
                            </button>
                            <button class="format-btn flex flex-col items-center p-2.5 rounded-xl border border-slate-700 bg-slate-800 text-slate-300 hover:bg-slate-700 transition" data-format="banner">
                                <div class="w-7 h-4 border-2 border-current rounded-sm mb-2"></div>
                                <span class="text-[11px] font-medium">16:9 Banner</span>
                                <span class="text-[9px] text-slate-400">1200×675</span>
                            </button>
                        </div>
                    </div>

                    <!-- Tasarım Şablonu -->
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-2">Yerleşim Şablonu</label>
                        <div class="grid grid-cols-2 gap-2">
                            <button class="layout-btn active py-2.5 px-3 rounded-xl text-xs font-medium border border-indigo-500 bg-indigo-500/20 text-white transition" data-layout="dark">Modern Karartmalı</button>
                            <button class="layout-btn py-2.5 px-3 rounded-xl text-xs font-medium border border-slate-700 bg-slate-800 text-slate-300 hover:bg-slate-700 transition" data-layout="editorial">Çerçeveli Editoryal</button>
                            <button class="layout-btn py-2.5 px-3 rounded-xl text-xs font-medium border border-slate-700 bg-slate-800 text-slate-300 hover:bg-slate-700 transition" data-layout="bottomBand">Alt Bantlı Kurumsal</button>
                            <button class="layout-btn py-2.5 px-3 rounded-xl text-xs font-medium border border-slate-700 bg-slate-800 text-slate-300 hover:bg-slate-700 transition" data-layout="minimal">Minimalist Merkezli</button>
                        </div>
                    </div>

                    <!-- Renk Paleti -->
                    <div>
                        <label class="block text-xs font-semibold text-slate-300 mb-2">Renk Paleti</label>
                        <div class="grid grid-cols-5 gap-2" id="paletteContainer">
                            <!-- JS ile doldurulacak -->
                        </div>
                        <div class="flex items-center justify-between mt-3 bg-slate-800/70 px-3 py-2 rounded-xl border border-slate-700/60">
                            <span class="text-xs text-slate-300">Özel Vurgu Rengi</span>
                            <input type="color" id="accentColorPicker" value="#ef4444" class="w-8 h-7 rounded cursor-pointer bg-transparent border-0">
                        </div>
                    </div>

                    <!-- Tipografi -->
                    <div class="space-y-3 pt-2 border-t border-slate-800">
                        <label class="block text-xs font-semibold text-slate-300">Tipografi</label>
                        <div class="grid grid-cols-2 gap-2">
                            <select id="fontSelect" class="bg-slate-800 border border-slate-700 rounded-xl px-2.5 py-2 text-xs text-white focus:outline-none focus:ring-2 focus:ring-indigo-500">
                                <option value="'Inter', sans-serif">Modern Sans (Inter)</option>
                                <option value="'Playfair Display', serif">Klasik Serif (Playfair)</option>
                                <option value="'Montserrat', sans-serif">Kalın Display (Montserrat)</option>
                                <option value="'Cinzel', serif">Resmi & Anıtsal (Cinzel)</option>
                            </select>
                            <div class="flex bg-slate-800 rounded-xl p-1 border border-slate-700">
                                <button class="align-btn flex-1 rounded-lg flex items-center justify-center py-1 text-slate-400 hover:text-white" data-align="left"><i data-lucide="align-left" class="w-4 h-4"></i></button>
                                <button class="align-btn active flex-1 rounded-lg flex items-center justify-center py-1 bg-indigo-600 text-white" data-align="center"><i data-lucide="align-center" class="w-4 h-4"></i></button>
                                <button class="align-btn flex-1 rounded-lg flex items-center justify-center py-1 text-slate-400 hover:text-white" data-align="right"><i data-lucide="align-right" class="w-4 h-4"></i></button>
                            </div>
                        </div>
                        <div>
                            <div class="flex justify-between text-xs mb-1">
                                <span class="text-slate-300">Başlık Boyutu</span>
                                <span id="fontSizeVal" class="text-indigo-400 font-mono">100%</span>
                            </div>
                            <input type="range" id="fontSizeSlider" min="60" max="150" value="100" class="w-full">
                        </div>
                    </div>

                    <!-- Dekoratif Öğeler -->
                    <div class="space-y-2.5 pt-2 border-t border-slate-800">
                        <label class="block text-xs font-semibold text-slate-300">Dekoratif Öğeler</label>
                        <label class="flex items-center justify-between cursor-pointer py-1">
                            <span class="text-xs text-slate-300">Köşe Çerçevesi</span>
                            <input type="checkbox" id="toggleFrame" checked class="w-4 h-4 accent-indigo-500 rounded">
                        </label>
                        <label class="flex items-center justify-between cursor-pointer py-1">
                            <span class="text-xs text-slate-300">İnce Ayraç Çizgisi</span>
                            <input type="checkbox" id="toggleDivider" checked class="w-4 h-4 accent-indigo-500 rounded">
                        </label>
                        <label class="flex items-center justify-between cursor-pointer py-1">
                            <span class="text-xs text-slate-300">Tarih Rozeti</span>
                            <input type="checkbox" id="toggleBadge" checked class="w-4 h-4 accent-indigo-500 rounded">
                        </label>
                    </div>
                </div>

                <!-- 4. SEKME: EFEKTLER -->
                <div id="tab-effects" class="tab-panel hidden space-y-4">
                    <div>
                        <div class="flex justify-between text-xs mb-1">
                            <span class="text-slate-300">Karartma / Overlay Yoğunluğu</span>
                            <span id="overlayVal" class="text-indigo-400 font-mono">50%</span>
                        </div>
                        <input type="range" id="overlaySlider" min="0" max="90" value="50" class="w-full">
                    </div>
                    <div>
                        <div class="flex justify-between text-xs mb-1">
                            <span class="text-slate-300">Vinyet (Kenar Karartma)</span>
                            <span id="vignetteVal" class="text-indigo-400 font-mono">30%</span>
                        </div>
                        <input type="range" id="vignetteSlider" min="0" max="100" value="30" class="w-full">
                    </div>

                    <div class="space-y-3 pt-3 border-t border-slate-800">
                        <p class="text-xs font-semibold text-slate-300">Fotoğraf Filtreleri</p>
                        <div>
                            <div class="flex justify-between text-xs mb-1">
                                <span class="text-slate-300">Parlaklık</span>
                                <span id="brightnessVal" class="text-indigo-400 font-mono">100%</span>
                            </div>
                            <input type="range" id="brightnessSlider" min="50" max="150" value="100" class="w-full">
                        </div>
                        <div>
                            <div class="flex justify-between text-xs mb-1">
                                <span class="text-slate-300">Kontrast</span>
                                <span id="contrastVal" class="text-indigo-400 font-mono">100%</span>
                            </div>
                            <input type="range" id="contrastSlider" min="50" max="150" value="100" class="w-full">
                        </div>
                        <div>
                            <div class="flex justify-between text-xs mb-1">
                                <span class="text-slate-300">Doygunluk</span>
                                <span id="saturateVal" class="text-indigo-400 font-mono">100%</span>
                            </div>
                            <input type="range" id="saturateSlider" min="0" max="200" value="100" class="w-full">
                        </div>
                        <div>
                            <div class="flex justify-between text-xs mb-1">
                                <span class="text-slate-300">Siyah - Beyaz</span>
                                <span id="grayscaleVal" class="text-indigo-400 font-mono">0%</span>
                            </div>
                            <input type="range" id="grayscaleSlider" min="0" max="100" value="0" class="w-full">
                        </div>
                        <div>
                            <div class="flex justify-between text-xs mb-1">
                                <span class="text-slate-300">Sepya</span>
                                <span id="sepiaVal" class="text-indigo-400 font-mono">0%</span>
                            </div>
                            <input type="range" id="sepiaSlider" min="0" max="100" value="0" class="w-full">
                        </div>
                        <div>
                            <div class="flex justify-between text-xs mb-1">
                                <span class="text-slate-300">Bulanıklık</span>
                                <span id="blurVal" class="text-indigo-400 font-mono">0px</span>
                            </div>
                            <input type="range" id="blurSlider" min="0" max="20" value="0" class="w-full">
                        </div>
                        <button id="resetFiltersBtn" class="w-full py-2 text-xs text-slate-300 hover:text-white bg-slate-800 hover:bg-slate-700 rounded-xl transition mt-2">
                            Tüm Filtreleri Sıfırla
                        </button>
                    </div>
                </div>

            </div>
        </aside>

        <!-- SAĞ PANEL: Canlı Önizleme (Canvas) -->
        <main class="flex-1 bg-slate-950 canvas-checkerboard flex flex-col items-center justify-center p-4 sm:p-8 relative min-h-[420px]">
            <div class="w-full h-full flex items-center justify-center relative">
                <canvas id="designCanvas" class="max-w-full max-h-[65vh] lg:max-h-[82vh] w-auto h-auto rounded-xl shadow-2xl shadow-black/70 ring-1 ring-white/10 transition-all duration-200"></canvas>
            </div>
            <div id="canvasMeta" class="mt-3 text-[11px] text-slate-400 bg-slate-900/80 backdrop-blur px-3 py-1 rounded-full border border-slate-800">
                1080 × 1080 px (1:1 Instagram Gönderisi)
            </div>
        </main>
    </div>

    <!-- Alt Bilgi (Footer) -->
    <footer class="bg-slate-900 border-t border-slate-800 py-2.5 px-4 text-center text-xs text-slate-400 shrink-0 z-20">
        Yaren Çaparoğlu tarafından oluşturuldu
    </footer>

    <!-- Bildirim Mesajı (Toast) -->
    <div id="toast" class="fixed bottom-5 right-5 bg-slate-800 border border-slate-700 text-white px-4 py-2.5 rounded-xl shadow-2xl text-sm flex items-center gap-2 opacity-0 pointer-events-none transition-all duration-300 z-50">
        <i data-lucide="check-circle" class="w-4 h-4 text-emerald-400"></i>
        <span id="toastMsg">İşlem başarılı!</span>
    </div>

    <script>
        // İkonları başlat
        lucide.createIcons();

        // Önemli Günler Hazır Veri Seti
        const OCCASIONS = [
            {
                id: '29ekim',
                name: '29 Ekim Cumhuriyet Bayramı',
                date: '29 EKİM',
                title: 'Cumhuriyet Bayramımız Kutlu Olsun',
                subtitle: 'Cumhuriyetimizin ışığında, birlik ve beraberlik içinde nice aydınlık yarınlara.',
                palette: 'redWhite',
                decor: 'stars',
                filters: { brightness: 108, contrast: 112, saturate: 120, grayscale: 0, sepia: 0, blur: 0, overlayOpacity: 0.42, vignette: 35 }
            },
            {
                id: '10kasim',
                name: '10 Kasım Atatürk\'ü Anma Günü',
                date: '10 KASIM',
                title: 'Saygı, Özlem ve Minnetle Anıyoruz',
                subtitle: 'Fikirlerin, ilkelerin ve eserin sonsuza dek yolumuzu aydınlatmaya devam edecek.',
                palette: 'monochrome',
                decor: 'none',
                filters: { brightness: 92, contrast: 128, saturate: 0, grayscale: 100, sepia: 0, blur: 0, overlayOpacity: 0.55, vignette: 75 }
            },
            {
                id: '23nisan',
                name: '23 Nisan Ulusal Egemenlik ve Çocuk Bayramı',
                date: '23 NİSAN',
                title: 'Geleceğimizin Teminatı Çocuklarımızın Bayramı Kutlu Olsun',
                subtitle: 'Ulusal Egemenlik ve Çocuk Bayramı tüm dünya çocuklarına barış ve neşe getirsin.',
                palette: 'redWhite',
                decor: 'stars',
                filters: { brightness: 112, contrast: 108, saturate: 125, grayscale: 0, sepia: 0, blur: 0, overlayOpacity: 0.35, vignette: 20 }
            },
            {
                id: '19mayis',
                name: '19 Mayıs Atatürk\'ü Anma, Gençlik ve Spor Bayramı',
                date: '19 MAYIS',
                title: '19 Mayıs Gençlik ve Spor Bayramımız Kutlu Olsun',
                subtitle: 'Bağımsızlık ateşinin yakıldığı bu anlamlı günde gençliğimizin enerjisiyle geleceğe yürüyoruz.',
                palette: 'redWhite',
                decor: 'stars',
                filters: { brightness: 108, contrast: 115, saturate: 120, grayscale: 0, sepia: 0, blur: 0, overlayOpacity: 0.4, vignette: 30 }
            },
            {
                id: '30agustos',
                name: '30 Ağustos Zafer Bayramı',
                date: '30 AĞUSTOS',
                title: '30 Ağustos Zafer Bayramımız Kutlu Olsun',
                subtitle: 'Büyük Zafer\'in yıl dönümünde tüm kahramanlarımızı rahmet ve minnetle anıyoruz.',
                palette: 'goldNavy',
                decor: 'stars',
                filters: { brightness: 105, contrast: 118, saturate: 110, grayscale: 0, sepia: 10, blur: 0, overlayOpacity: 0.45, vignette: 45 }
            },
            {
                id: '8mart',
                name: '8 Mart Dünya Kadınlar Günü',
                date: '8 MART',
                title: 'Dünya Kadınlar Günü Kutlu Olsun',
                subtitle: 'Emeği, sevgisi ve gücüyle dünyayı güzelleştiren tüm kadınlara teşekkürlerimizle.',
                palette: 'pastel',
                decor: 'sparkle',
                filters: { brightness: 110, contrast: 102, saturate: 115, grayscale: 0, sepia: 8, blur: 0, overlayOpacity: 0.4, vignette: 25 }
            },
            {
                id: 'ogretmenler',
                name: '24 Kasım Öğretmenler Günü',
                date: '24 KASIM',
                title: 'Öğretmenler Gününüz Kutlu Olsun',
                subtitle: 'Geleceğimizi ilmek ilmek işleyen tüm değerli öğretmenlerimize sonsuz şükranlarımızla.',
                palette: 'emerald',
                decor: 'none',
                filters: { brightness: 104, contrast: 110, saturate: 105, grayscale: 0, sepia: 25, blur: 0, overlayOpacity: 0.48, vignette: 35 }
            },
            {
                id: 'yilbasi',
                name: 'Yeni Yıl / Yılbaşı',
                date: 'YENİ YIL',
                title: 'Mutlu, Sağlıklı ve Umut Dolu Bir Yıl Olsun',
                subtitle: 'Yeni yılın sizlere ve sevdiklerinize başarı, huzur ve güzel başlangıçlar getirmesini dileriz.',
                palette: 'goldNavy',
                decor: 'sparkle',
                filters: { brightness: 108, contrast: 115, saturate: 130, grayscale: 0, sepia: 12, blur: 0, overlayOpacity: 0.4, vignette: 45 }
            },
            {
                id: 'bayram',
                name: 'Ramazan / Kurban Bayramı',
                date: 'İYİ BAYRAMLAR',
                title: 'Bayramınız Mübarek Olsun',
                subtitle: 'Sevdiklerinizle birlikte sağlık, huzur ve mutluluk dolu nice güzel bayramlara.',
                palette: 'emerald',
                decor: 'sparkle',
                filters: { brightness: 106, contrast: 108, saturate: 115, grayscale: 0, sepia: 15, blur: 0, overlayOpacity: 0.45, vignette: 30 }
            },
            {
                id: 'cevre',
                name: '5 Haziran Dünya Çevre Günü',
                date: '5 HAZİRAN',
                title: 'Dünya Çevre Günü Kutlu Olsun',
                subtitle: 'Daha yeşil, daha temiz ve yaşanabilir bir dünya için doğamızı koruyalım.',
                palette: 'emerald',
                decor: 'none',
                filters: { brightness: 108, contrast: 112, saturate: 135, grayscale: 0, sepia: 0, blur: 0, overlayOpacity: 0.35, vignette: 20 }
            },
            {
                id: 'anneler',
                name: 'Anneler Günü',
                date: 'ANNELER GÜNÜ',
                title: 'Anneler Gününüz Kutlu Olsun',
                subtitle: 'Koşulsuz sevgisiyle hayatımıza anlam katan tüm annelerimizin günü kutlu olsun.',
                palette: 'pastel',
                decor: 'sparkle',
                filters: { brightness: 112, contrast: 102, saturate: 110, grayscale: 0, sepia: 10, blur: 0, overlayOpacity: 0.38, vignette: 25 }
            },
            {
                id: 'babalar',
                name: 'Babalar Günü',
                date: 'BABALAR GÜNÜ',
                title: 'Babalar Gününüz Kutlu Olsun',
                subtitle: 'Her zaman yanımızda olan, gücü ve sevgisiyle bize rehberlik eden tüm babalarımıza.',
                palette: 'goldNavy',
                decor: 'none',
                filters: { brightness: 100, contrast: 118, saturate: 95, grayscale: 0, sepia: 18, blur: 0, overlayOpacity: 0.45, vignette: 40 }
            },
            {
                id: 'ozel',
                name: 'Özel Duyuru / Tebrik',
                date: 'ÖZEL GÜN',
                title: 'Önemli Duyuru',
                subtitle: 'Kendi mesajınızı buraya yazarak tasarımınızı anında özelleştirebilirsiniz.',
                palette: 'emerald',
                decor: 'none',
                filters: { brightness: 100, contrast: 100, saturate: 100, grayscale: 0, sepia: 0, blur: 0, overlayOpacity: 0.45, vignette: 25 }
            }
        ];

        // Renk Paletleri
        const PALETTES = {
            redWhite: {
                name: 'Kırmızı - Beyaz',
                bg1: '#7f1d1d',
                bg2: '#1f0909',
                accent: '#ef4444',
                text: '#ffffff',
                subtext: '#f1f5f9',
                overlayColor: '15, 5, 5'
            },
            goldNavy: {
                name: 'Altın - Lacivert',
                bg1: '#1e3a8a',
                bg2: '#0b1120',
                accent: '#f59e0b',
                text: '#ffffff',
                subtext: '#e2e8f0',
                overlayColor: '10, 15, 35'
            },
            pastel: {
                name: 'Pastel & Zarif',
                bg1: '#831843',
                bg2: '#1e1b4b',
                accent: '#f472b6',
                text: '#fff1f2',
                subtext: '#fce7f3',
                overlayColor: '30, 15, 35'
            },
            monochrome: {
                name: 'Siyah - Beyaz Anma',
                bg1: '#27272a',
                bg2: '#09090b',
                accent: '#e4e4e7',
                text: '#ffffff',
                subtext: '#d4d4d8',
                overlayColor: '9, 9, 11'
            },
            emerald: {
                name: 'Zümrüt Yeşili',
                bg1: '#065f46',
                bg2: '#022c22',
                accent: '#34d399',
                text: '#ecfdf5',
                subtext: '#d1fae5',
                overlayColor: '2, 24, 18'
            }
        };

        // Format Boyutları
        const FORMATS = {
            square: { width: 1080, height: 1080, label: '1080 × 1080 px (1:1 Instagram Gönderisi)' },
            story:  { width: 1080, height: 1920, label: '1080 × 1920 px (9:16 Hikaye / Reels)' },
            banner: { width: 1200, height: 675,  label: '1200 × 675 px (16:9 Yatay Banner)' }
        };

        // Uygulama Durumu (State)
        const state = {
            occasion: '29ekim',
            date: '29 EKİM',
            title: 'Cumhuriyet Bayramımız Kutlu Olsun',
            subtitle: 'Cumhuriyetimizin ışığında, birlik ve beraberlik içinde nice aydınlık yarınlara.',
            brand: '',
            format: 'square',
            layout: 'dark',
            palette: 'redWhite',
            accentColor: '#ef4444',
            fontFamily: "'Montserrat', sans-serif",
            fontSizeScale: 1,
            textAlign: 'center',
            showFrame: true,
            showDivider: true,
            showBadge: true,
            photo: null,
            photoMode: 'background', // background | framed
            zoom: 1,
            offsetX: 0,
            offsetY: 0,
            overlayOpacity: 0.5,
            vignette: 30,
            decor: 'stars',
            brightness: 100,
            contrast: 100,
            saturate: 100,
            grayscale: 0,
            sepia: 0,
            blur: 0
        };

        const canvas = document.getElementById('designCanvas');
        const ctx = canvas.getContext('2d');

        // Toast Bildirim Fonksiyonu
        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toastMsg').textContent = msg;
            toast.classList.remove('opacity-0', 'pointer-events-none');
            setTimeout(() => {
                toast.classList.add('opacity-0', 'pointer-events-none');
            }, 2500);
        }

        // Metni Canvas içine satırlara bölerek yazma (Word Wrap)
        function wrapText(context, text, maxWidth) {
            const paragraphs = text.split('\n');
            const lines = [];
            paragraphs.forEach(paragraph => {
                const words = paragraph.split(' ');
                let line = '';
                for (let n = 0; n < words.length; n++) {
                    const testLine = line + (line ? ' ' : '') + words[n];
                    const metrics = context.measureText(testLine);
                    if (metrics.width > maxWidth && line !== '') {
                        lines.push(line);
                        line = words[n];
                    } else {
                        line = testLine;
                    }
                }
                if (line) lines.push(line);
            });
            return lines;
        }

        // Görseli kaplayacak şekilde (cover) çizme ve konum/zoom uygulama
        function drawImageWithTransform(img, targetX, targetY, targetW, targetH) {
            ctx.save();
            ctx.beginPath();
            ctx.rect(targetX, targetY, targetW, targetH);
            ctx.clip();

            // Filtreler
            ctx.filter = `brightness(${state.brightness}%) contrast(${state.contrast}%) saturate(${state.saturate}%) grayscale(${state.grayscale}%) sepia(${state.sepia}%) blur(${state.blur}px)`;

            const imgRatio = img.width / img.height;
            const targetRatio = targetW / targetH;
            let drawW, drawH;

            if (imgRatio > targetRatio) {
                drawH = targetH;
                drawW = targetH * imgRatio;
            } else {
                drawW = targetW;
                drawH = targetW / imgRatio;
            }

            drawW *= state.zoom;
            drawH *= state.zoom;

            const shiftX = (state.offsetX / 100) * (targetW * 0.5);
            const shiftY = (state.offsetY / 100) * (targetH * 0.5);

            const drawX = targetX + (targetW - drawW) / 2 + shiftX;
            const drawY = targetY + (targetH - drawH) / 2 + shiftY;

            ctx.drawImage(img, drawX, drawY, drawW, drawH);
            ctx.restore();
        }

        // Dekoratif Arka Plan (Fotoğraf yoksa)
        function drawDefaultBackground(w, h, pal) {
            const grad = ctx.createLinearGradient(0, 0, w, h);
            grad.addColorStop(0, pal.bg1);
            grad.addColorStop(1, pal.bg2);
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, w, h);

            // Hafif geometrik parıltı efektleri
            ctx.save();
            const radGrad = ctx.createRadialGradient(w * 0.85, h * 0.15, 10, w * 0.85, h * 0.15, w * 0.6);
            radGrad.addColorStop(0, state.accentColor + '33');
            radGrad.addColorStop(1, 'transparent');
            ctx.fillStyle = radGrad;
            ctx.fillRect(0, 0, w, h);

            const radGrad2 = ctx.createRadialGradient(w * 0.15, h * 0.85, 10, w * 0.15, h * 0.85, w * 0.5);
            radGrad2.addColorStop(0, 'rgba(255,255,255,0.06)');
            radGrad2.addColorStop(1, 'transparent');
            ctx.fillStyle = radGrad2;
            ctx.fillRect(0, 0, w, h);
            ctx.restore();
        }

        // Köşe Çerçevesi Çizimi
        function drawCornerFrame(w, h, pad, color) {
            const len = Math.min(w, h) * 0.06;
            ctx.save();
            ctx.strokeStyle = color;
            ctx.lineWidth = 4;

            // Sol üst
            ctx.beginPath();
            ctx.moveTo(pad, pad + len);
            ctx.lineTo(pad, pad);
            ctx.lineTo(pad + len, pad);
            ctx.stroke();

            // Sağ üst
            ctx.beginPath();
            ctx.moveTo(w - pad - len, pad);
            ctx.lineTo(w - pad, pad);
            ctx.lineTo(w - pad, pad + len);
            ctx.stroke();

            // Sol alt
            ctx.beginPath();
            ctx.moveTo(pad, h - pad - len);
            ctx.lineTo(pad, h - pad);
            ctx.lineTo(pad + len, h - pad);
            ctx.stroke();

            // Sağ alt
            ctx.beginPath();
            ctx.moveTo(w - pad - len, h - pad);
            ctx.lineTo(w - pad, h - pad);
            ctx.lineTo(w - pad, h - pad - len);
            ctx.stroke();

            ctx.restore();
        }

        // ANA ÇİZİM FONKSİYONU
        function renderCanvas() {
            const fmt = FORMATS[state.format];
            canvas.width = fmt.width;
            canvas.height = fmt.height;
            document.getElementById('canvasMeta').textContent = fmt.label;

            const w = canvas.width;
            const h = canvas.height;
            const pal = PALETTES[state.palette];
            const baseScale = Math.min(w, h) / 1080;

            // 1. Arka Plan / Fotoğraf
            if (state.photo && state.photoMode === 'background') {
                drawImageWithTransform(state.photo, 0, 0, w, h);
            } else {
                drawDefaultBackground(w, h, pal);
            }

            // 2. Karartma (Overlay)
            if (state.layout === 'dark' || state.layout === 'minimal') {
                ctx.fillStyle = `rgba(${pal.overlayColor}, ${state.overlayOpacity})`;
                ctx.fillRect(0, 0, w, h);
            } else if (state.layout === 'editorial') {
                ctx.fillStyle = `rgba(${pal.overlayColor}, ${Math.max(0.25, state.overlayOpacity)})`;
                ctx.fillRect(0, 0, w, h);
                const borderPad = 56 * baseScale;
                ctx.strokeStyle = state.accentColor + '99';
                ctx.lineWidth = 3 * baseScale;
                ctx.strokeRect(borderPad, borderPad, w - borderPad * 2, h - borderPad * 2);
            } else if (state.layout === 'bottomBand') {
                ctx.fillStyle = `rgba(${pal.overlayColor}, ${state.overlayOpacity * 0.45})`;
                ctx.fillRect(0, 0, w, h);
                const bandH = h * (state.format === 'banner' ? 0.48 : 0.36);
                ctx.fillStyle = `rgba(${pal.overlayColor}, 0.92)`;
                ctx.fillRect(0, h - bandH, w, bandH);
                ctx.fillStyle = state.accentColor;
                ctx.fillRect(0, h - bandH, w, 8 * baseScale);
            }

            // 2.5 Vinyet (Kenar Karartma) Efekti
            if (state.vignette > 0) {
                const vGrad = ctx.createRadialGradient(w / 2, h / 2, Math.min(w, h) * 0.25, w / 2, h / 2, Math.max(w, h) * 0.72);
                vGrad.addColorStop(0, 'rgba(0,0,0,0)');
                vGrad.addColorStop(1, `rgba(0,0,0,${(state.vignette / 100) * 0.85})`);
                ctx.fillStyle = vGrad;
                ctx.fillRect(0, 0, w, h);
            }

            // 2.6 Konuya Özel Dekoratif Parıltı / Yıldız Deseni
            if (state.decor === 'stars' || state.decor === 'sparkle') {
                ctx.save();
                ctx.fillStyle = state.decor === 'sparkle' ? 'rgba(255,255,255,0.45)' : (state.accentColor + '66');
                const spots = [[0.1,0.12],[0.9,0.14],[0.15,0.84],[0.88,0.82],[0.08,0.48],[0.92,0.5]];
                spots.forEach(([sx, sy], idx) => {
                    const r = (idx % 2 === 0 ? 10 : 6) * baseScale;
                    ctx.beginPath();
                    ctx.arc(w * sx, h * sy, r, 0, Math.PI * 2);
                    ctx.fill();
                });
                ctx.restore();
            }

            // 3. Çerçeveli Odak Fotoğrafı (photoMode === 'framed')
            let contentTopOffset = 0;
            if (state.photo && state.photoMode === 'framed') {
                const frameW = w * 0.68;
                const frameH = state.format === 'story' ? h * 0.36 : h * 0.44;
                const frameX = (w - frameW) / 2;
                const frameY = state.format === 'banner' ? 50 * baseScale : 90 * baseScale;

                ctx.save();
                ctx.shadowColor = 'rgba(0,0,0,0.45)';
                ctx.shadowBlur = 35;
                ctx.fillStyle = '#0f172a';
                ctx.fillRect(frameX - 10, frameY - 10, frameW + 20, frameH + 20);
                ctx.restore();

                drawImageWithTransform(state.photo, frameX, frameY, frameW, frameH);
                ctx.strokeStyle = state.accentColor;
                ctx.lineWidth = 4 * baseScale;
                ctx.strokeRect(frameX, frameY, frameW, frameH);

                contentTopOffset = frameY + frameH;
            }

            // 4. Köşe Çerçevesi (Dekoratif Toggle)
            if (state.showFrame && state.layout !== 'editorial') {
                drawCornerFrame(w, h, 42 * baseScale, state.accentColor);
            }

            // 5. Metin Konumlandırma
            const padX = (state.layout === 'editorial' ? 110 : 88) * baseScale;
            const maxTextWidth = w - padX * 2;

            let textX = w / 2;
            if (state.textAlign === 'left') textX = padX;
            if (state.textAlign === 'right') textX = w - padX;
            ctx.textAlign = state.textAlign;
            ctx.textBaseline = 'top';

            const titleSize = Math.round(74 * baseScale * state.fontSizeScale);
            const subSize = Math.round(32 * baseScale);
            const badgeSize = Math.round(24 * baseScale);
            const brandSize = Math.round(22 * baseScale);

            // Satırları hesapla
            ctx.font = `700 ${titleSize}px ${state.fontFamily}`;
            const titleLines = wrapText(ctx, state.title, maxTextWidth);

            ctx.font = `400 ${subSize}px 'Inter', sans-serif`;
            const subLines = wrapText(ctx, state.subtitle, maxTextWidth);

            const badgeH = (state.showBadge && state.date.trim() !== '') ? (badgeSize + 24 * baseScale + 28 * baseScale) : 0;
            const titleH = titleLines.length * (titleSize * 1.18);
            const dividerH = state.showDivider ? (42 * baseScale) : (18 * baseScale);
            const subH = subLines.length * (subSize * 1.45);
            const totalTextH = badgeH + titleH + dividerH + subH;

            let curY;
            if (state.photo && state.photoMode === 'framed') {
                const availH = h - contentTopOffset - (90 * baseScale);
                curY = contentTopOffset + Math.max(30 * baseScale, (availH - totalTextH) / 2);
            } else if (state.layout === 'bottomBand') {
                const bandH = h * (state.format === 'banner' ? 0.48 : 0.36);
                curY = (h - bandH) + Math.max(24 * baseScale, (bandH - totalTextH) / 2);
            } else {
                curY = (h - totalTextH) / 2;
            }

            // 6. Tarih Rozeti
            if (state.showBadge && state.date.trim() !== '') {
                ctx.font = `700 ${badgeSize}px 'Inter', sans-serif`;
                const badgeText = state.date.toUpperCase();
                const metrics = ctx.measureText(badgeText);
                const bw = metrics.width + 44 * baseScale;
                const bh = badgeSize + 24 * baseScale;
                let bx = textX - bw / 2;
                if (state.textAlign === 'left') bx = textX;
                if (state.textAlign === 'right') bx = textX - bw;

                ctx.save();
                ctx.fillStyle = state.accentColor;
                ctx.beginPath();
                if (ctx.roundRect) {
                    ctx.roundRect(bx, curY, bw, bh, bh / 2);
                } else {
                    ctx.rect(bx, curY, bw, bh);
                }
                ctx.fill();

                ctx.fillStyle = '#ffffff';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(badgeText, bx + bw / 2, curY + bh / 2 + 1);
                ctx.restore();

                curY += bh + 28 * baseScale;
            }

            // 7. Ana Başlık
            ctx.save();
            ctx.font = `800 ${titleSize}px ${state.fontFamily}`;
            ctx.fillStyle = pal.text;
            ctx.textAlign = state.textAlign;
            ctx.textBaseline = 'top';
            ctx.shadowColor = 'rgba(0,0,0,0.65)';
            ctx.shadowBlur = 24 * baseScale;
            ctx.shadowOffsetY = 6 * baseScale;
            titleLines.forEach(line => {
                ctx.fillText(line, textX, curY);
                curY += titleSize * 1.24;
            });
            ctx.restore();

            // 8. İnce Ayraç Çizgisi
            if (state.showDivider) {
                curY += 14 * baseScale;
                const divW = 120 * baseScale;
                let dX = textX - divW / 2;
                if (state.textAlign === 'left') dX = textX;
                if (state.textAlign === 'right') dX = textX - divW;
                ctx.fillStyle = state.accentColor;
                ctx.fillRect(dX, curY, divW, 5 * baseScale);
                curY += 28 * baseScale;
            } else {
                curY += 18 * baseScale;
            }

            // 9. Alt Mesaj
            ctx.font = `400 ${subSize}px 'Inter', sans-serif`;
            ctx.fillStyle = pal.subtext;
            subLines.forEach(line => {
                ctx.fillText(line, textX, curY);
                curY += subSize * 1.45;
            });

            // 10. Marka / İmza
            if (state.brand.trim() !== '') {
                ctx.font = `600 ${brandSize}px 'Inter', sans-serif`;
                ctx.fillStyle = 'rgba(255,255,255,0.82)';
                ctx.textAlign = 'center';
                ctx.fillText(state.brand, w / 2, h - (state.layout === 'editorial' ? 92 : 68) * baseScale);
            }
        }

        // --- UI Başlatma ve Event Listener'lar ---

        // Önemli günleri select'e doldur
        const occasionSelect = document.getElementById('occasionSelect');
        OCCASIONS.forEach(occ => {
            const opt = document.createElement('option');
            opt.value = occ.id;
            opt.textContent = occ.name;
            occasionSelect.appendChild(opt);
        });

        // Renk paleti butonlarını oluştur
        const paletteContainer = document.getElementById('paletteContainer');
        Object.keys(PALETTES).forEach(key => {
            const p = PALETTES[key];
            const btn = document.createElement('button');
            btn.className = `palette-btn h-10 rounded-xl border-2 transition transform hover:scale-105 ${key === state.palette ? 'border-white ring-2 ring-indigo-500' : 'border-slate-700'}`;
            btn.title = p.name;
            btn.style.background = `linear-gradient(135deg, ${p.bg1}, ${p.accent})`;
            btn.dataset.palette = key;
            btn.addEventListener('click', () => {
                state.palette = key;
                state.accentColor = p.accent;
                document.getElementById('accentColorPicker').value = p.accent;
                document.querySelectorAll('.palette-btn').forEach(b => b.className = 'palette-btn h-10 rounded-xl border-2 border-slate-700 transition transform hover:scale-105');
                btn.className = 'palette-btn h-10 rounded-xl border-2 border-white ring-2 ring-indigo-500 transition transform hover:scale-105';
                renderCanvas();
            });
            paletteContainer.appendChild(btn);
        });

        // Başlangıç input değerleri
        document.getElementById('dateInput').value = state.date;
        document.getElementById('titleInput').value = state.title;
        document.getElementById('subtitleInput').value = state.subtitle;

        // Sekme değiştirme
        document.querySelectorAll('.tab-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.tab-btn').forEach(b => {
                    b.classList.remove('active', 'bg-slate-800', 'text-white');
                    b.classList.add('text-slate-400');
                });
                btn.classList.add('active', 'bg-slate-800', 'text-white');
                btn.classList.remove('text-slate-400');

                document.querySelectorAll('.tab-panel').forEach(p => p.classList.add('hidden'));
                document.getElementById('tab-' + btn.dataset.tab).classList.remove('hidden');
            });
        });

        // Önemli gün değişimi
        occasionSelect.addEventListener('change', (e) => {
            const occ = OCCASIONS.find(o => o.id === e.target.value);
            if (!occ) return;
            state.occasion = occ.id;
            state.date = occ.date;
            state.title = occ.title;
            state.subtitle = occ.subtitle;

            document.getElementById('dateInput').value = state.date;
            document.getElementById('titleInput').value = state.title;
            document.getElementById('subtitleInput').value = state.subtitle;

            applyTopicStyle(occ, state.title + ' ' + state.subtitle);
            renderCanvas();
            showToast(`"${occ.name}" için görsel otomatik düzenlendi.`);
        });

        // Manuel "Konuya Göre Otomatik Düzenle" butonu
        document.getElementById('autoStyleBtn').addEventListener('click', () => {
            const occ = OCCASIONS.find(o => o.id === state.occasion);
            applyTopicStyle(occ, state.title + ' ' + state.subtitle + ' ' + state.date);
            renderCanvas();
            showToast('Fotoğraf ve renkler konuya göre optimize edildi!');
        });

        // UI Filtre Slider'larını State ile Senkronize Et
        function syncFilterUI() {
            document.getElementById('overlaySlider').value = Math.round(state.overlayOpacity * 100);
            document.getElementById('overlayVal').textContent = Math.round(state.overlayOpacity * 100) + '%';
            document.getElementById('vignetteSlider').value = state.vignette;
            document.getElementById('vignetteVal').textContent = state.vignette + '%';
            document.getElementById('brightnessSlider').value = state.brightness;
            document.getElementById('brightnessVal').textContent = state.brightness + '%';
            document.getElementById('contrastSlider').value = state.contrast;
            document.getElementById('contrastVal').textContent = state.contrast + '%';
            document.getElementById('saturateSlider').value = state.saturate;
            document.getElementById('saturateVal').textContent = state.saturate + '%';
            document.getElementById('grayscaleSlider').value = state.grayscale;
            document.getElementById('grayscaleVal').textContent = state.grayscale + '%';
            document.getElementById('sepiaSlider').value = state.sepia;
            document.getElementById('sepiaVal').textContent = state.sepia + '%';
            document.getElementById('blurSlider').value = state.blur;
            document.getElementById('blurVal').textContent = state.blur + 'px';
        }

        // Konuya veya Anahtar Kelimeye Göre Otomatik Stil Uygula
        function applyTopicStyle(occ, customText = '') {
            const text = (customText || '').toLowerCase();
            if (occ && occ.id !== 'ozel' && occ.filters) {
                Object.assign(state, occ.filters);
                state.decor = occ.decor || 'none';
                state.palette = occ.palette;
                state.accentColor = PALETTES[occ.palette].accent;
            } else if (text.includes('anma') || text.includes('vefat') || text.includes('saygı') || text.includes('yas')) {
                Object.assign(state, { brightness: 92, contrast: 125, saturate: 0, grayscale: 100, sepia: 0, overlayOpacity: 0.55, vignette: 70, decor: 'none', palette: 'monochrome', accentColor: PALETTES.monochrome.accent });
            } else if (text.includes('doğa') || text.includes('çevre') || text.includes('yeşil') || text.includes('orman')) {
                Object.assign(state, { brightness: 108, contrast: 112, saturate: 135, grayscale: 0, sepia: 0, overlayOpacity: 0.35, vignette: 20, decor: 'none', palette: 'emerald', accentColor: PALETTES.emerald.accent });
            } else if (text.includes('kutlama') || text.includes('doğum') || text.includes('tebrik') || text.includes('mezuniyet')) {
                Object.assign(state, { brightness: 110, contrast: 112, saturate: 125, grayscale: 0, sepia: 5, overlayOpacity: 0.4, vignette: 30, decor: 'sparkle', palette: 'goldNavy', accentColor: PALETTES.goldNavy.accent });
            } else if (text.includes('aşk') || text.includes('sevgi') || text.includes('kadın') || text.includes('anne')) {
                Object.assign(state, { brightness: 110, contrast: 102, saturate: 115, grayscale: 0, sepia: 8, overlayOpacity: 0.38, vignette: 25, decor: 'sparkle', palette: 'pastel', accentColor: PALETTES.pastel.accent });
            } else if (occ && occ.filters) {
                Object.assign(state, occ.filters);
                state.decor = occ.decor || 'none';
            }
            document.getElementById('accentColorPicker').value = state.accentColor;
            syncFilterUI();
        }

        // Metin inputları
        document.getElementById('dateInput').addEventListener('input', e => { state.date = e.target.value; renderCanvas(); });
        document.getElementById('titleInput').addEventListener('input', e => { state.title = e.target.value; renderCanvas(); });
        document.getElementById('subtitleInput').addEventListener('input', e => { state.subtitle = e.target.value; renderCanvas(); });
        document.getElementById('brandInput').addEventListener('input', e => { state.brand = e.target.value; renderCanvas(); });

        // Fotoğraf Yükleme (Tıkla + Sürükle Bırak)
        const dropZone = document.getElementById('dropZone');
        const imageUpload = document.getElementById('imageUpload');
        const removePhotoBtn = document.getElementById('removePhotoBtn');

        function handleFile(file) {
            if (!file || !file.type.startsWith('image/')) {
                showToast('Lütfen geçerli bir görsel dosyası seçin.');
                return;
            }
            const reader = new FileReader();
            reader.onload = (ev) => {
                const img = new Image();
                img.onload = () => {
                    state.photo = img;
                    removePhotoBtn.classList.remove('hidden');
                    renderCanvas();
                    showToast('Fotoğraf başarıyla yüklendi!');
                };
                img.src = ev.target.result;
            };
            reader.readAsDataURL(file);
        }

        dropZone.addEventListener('click', () => imageUpload.click());
        imageUpload.addEventListener('change', e => handleFile(e.target.files[0]));
        dropZone.addEventListener('dragover', e => { e.preventDefault(); dropZone.classList.add('border-indigo-500', 'bg-indigo-500/10'); });
        dropZone.addEventListener('dragleave', () => { dropZone.classList.remove('border-indigo-500', 'bg-indigo-500/10'); });
        dropZone.addEventListener('drop', e => {
            e.preventDefault();
            dropZone.classList.remove('border-indigo-500', 'bg-indigo-500/10');
            handleFile(e.dataTransfer.files[0]);
        });
        removePhotoBtn.addEventListener('click', () => {
            state.photo = null;
            imageUpload.value = '';
            removePhotoBtn.classList.add('hidden');
            renderCanvas();
            showToast('Fotoğraf kaldırıldı.');
        });

        // Fotoğraf Modu
        document.querySelectorAll('.photo-mode-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.photo-mode-btn').forEach(b => {
                    b.className = 'photo-mode-btn py-2 px-3 rounded-xl text-xs font-medium border border-slate-700 bg-slate-800 text-slate-300 hover:bg-slate-700 transition';
                });
                btn.className = 'photo-mode-btn active py-2 px-3 rounded-xl text-xs font-medium border border-indigo-500 bg-indigo-500/20 text-indigo-200 transition';
                state.photoMode = btn.dataset.mode;
                renderCanvas();
            });
        });

        // Zoom ve Konum Slider'ları
        document.getElementById('zoomSlider').addEventListener('input', e => {
            state.zoom = e.target.value / 100;
            document.getElementById('zoomVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.getElementById('offsetXSlider').addEventListener('input', e => {
            state.offsetX = Number(e.target.value);
            document.getElementById('offsetXVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.getElementById('offsetYSlider').addEventListener('input', e => {
            state.offsetY = Number(e.target.value);
            document.getElementById('offsetYVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.getElementById('resetTransformBtn').addEventListener('click', () => {
            state.zoom = 1; state.offsetX = 0; state.offsetY = 0;
            document.getElementById('zoomSlider').value = 100;
            document.getElementById('offsetXSlider').value = 0;
            document.getElementById('offsetYSlider').value = 0;
            document.getElementById('zoomVal').textContent = '100%';
            document.getElementById('offsetXVal').textContent = '0%';
            document.getElementById('offsetYVal').textContent = '0%';
            renderCanvas();
        });

        // Format Butonları
        document.querySelectorAll('.format-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.format-btn').forEach(b => {
                    b.className = 'format-btn flex flex-col items-center p-2.5 rounded-xl border border-slate-700 bg-slate-800 text-slate-300 hover:bg-slate-700 transition';
                });
                btn.className = 'format-btn active flex flex-col items-center p-2.5 rounded-xl border border-indigo-500 bg-indigo-500/20 text-white transition';
                state.format = btn.dataset.format;
                renderCanvas();
            });
        });

        // Yerleşim Butonları
        document.querySelectorAll('.layout-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.layout-btn').forEach(b => {
                    b.className = 'layout-btn py-2.5 px-3 rounded-xl text-xs font-medium border border-slate-700 bg-slate-800 text-slate-300 hover:bg-slate-700 transition';
                });
                btn.className = 'layout-btn active py-2.5 px-3 rounded-xl text-xs font-medium border border-indigo-500 bg-indigo-500/20 text-white transition';
                state.layout = btn.dataset.layout;
                renderCanvas();
            });
        });

        // Vurgu Rengi
        document.getElementById('accentColorPicker').addEventListener('input', e => {
            state.accentColor = e.target.value;
            renderCanvas();
        });

        // Tipografi
        document.getElementById('fontSelect').addEventListener('change', e => { state.fontFamily = e.target.value; renderCanvas(); });
        document.getElementById('fontSizeSlider').addEventListener('input', e => {
            state.fontSizeScale = e.target.value / 100;
            document.getElementById('fontSizeVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.querySelectorAll('.align-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.align-btn').forEach(b => {
                    b.className = 'align-btn flex-1 rounded-lg flex items-center justify-center py-1 text-slate-400 hover:text-white';
                });
                btn.className = 'align-btn active flex-1 rounded-lg flex items-center justify-center py-1 bg-indigo-600 text-white';
                state.textAlign = btn.dataset.align;
                renderCanvas();
            });
        });

        // Dekoratif Toggle'lar
        document.getElementById('toggleFrame').addEventListener('change', e => { state.showFrame = e.target.checked; renderCanvas(); });
        document.getElementById('toggleDivider').addEventListener('change', e => { state.showDivider = e.target.checked; renderCanvas(); });
        document.getElementById('toggleBadge').addEventListener('change', e => { state.showBadge = e.target.checked; renderCanvas(); });

        // Efekt ve Filtre Slider'ları
        document.getElementById('overlaySlider').addEventListener('input', e => {
            state.overlayOpacity = e.target.value / 100;
            document.getElementById('overlayVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.getElementById('vignetteSlider').addEventListener('input', e => {
            state.vignette = Number(e.target.value);
            document.getElementById('vignetteVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.getElementById('brightnessSlider').addEventListener('input', e => {
            state.brightness = Number(e.target.value);
            document.getElementById('brightnessVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.getElementById('contrastSlider').addEventListener('input', e => {
            state.contrast = Number(e.target.value);
            document.getElementById('contrastVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.getElementById('saturateSlider').addEventListener('input', e => {
            state.saturate = Number(e.target.value);
            document.getElementById('saturateVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.getElementById('grayscaleSlider').addEventListener('input', e => {
            state.grayscale = Number(e.target.value);
            document.getElementById('grayscaleVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.getElementById('sepiaSlider').addEventListener('input', e => {
            state.sepia = Number(e.target.value);
            document.getElementById('sepiaVal').textContent = e.target.value + '%';
            renderCanvas();
        });
        document.getElementById('blurSlider').addEventListener('input', e => {
            state.blur = Number(e.target.value);
            document.getElementById('blurVal').textContent = e.target.value + 'px';
            renderCanvas();
        });
        document.getElementById('resetFiltersBtn').addEventListener('click', () => {
            state.brightness = 100; state.contrast = 100; state.saturate = 100; state.grayscale = 0; state.sepia = 0; state.blur = 0; state.overlayOpacity = 0.5; state.vignette = 0;
            syncFilterUI();
            renderCanvas();
            showToast('Filtreler sıfırlandı.');
        });

        // Rastgele Tasarım Önerisi (Varyasyon)
        document.getElementById('randomBtn').addEventListener('click', () => {
            const layouts = ['dark', 'editorial', 'bottomBand', 'minimal'];
            const palKeys = Object.keys(PALETTES);
            const fonts = ["'Inter', sans-serif", "'Playfair Display', serif", "'Montserrat', sans-serif", "'Cinzel', serif"];
            const aligns = ['left', 'center', 'right'];

            state.layout = layouts[Math.floor(Math.random() * layouts.length)];
            state.palette = palKeys[Math.floor(Math.random() * palKeys.length)];
            state.accentColor = PALETTES[state.palette].accent;
            state.fontFamily = fonts[Math.floor(Math.random() * fonts.length)];
            state.textAlign = aligns[Math.floor(Math.random() * aligns.length)];
            state.showFrame = Math.random() > 0.3;
            state.showDivider = Math.random() > 0.3;

            document.getElementById('accentColorPicker').value = state.accentColor;
            document.getElementById('fontSelect').value = state.fontFamily;
            document.getElementById('toggleFrame').checked = state.showFrame;
            document.getElementById('toggleDivider').checked = state.showDivider;

            renderCanvas();
            showToast('Yeni tasarım varyasyonu uygulandı!');
        });

        // PNG Olarak İndir
        document.getElementById('downloadBtn').addEventListener('click', () => {
            try {
                const link = document.createElement('a');
                link.download = `tasarim-${state.occasion}-${state.format}.png`;
                link.href = canvas.toDataURL('image/png', 1.0);
                link.click();
                showToast('Tasarım yüksek çözünürlükte indiriliyor...');
            } catch (err) {
                showToast('Görsel indirilirken bir hata oluştu.');
            }
        });

        // Fontlar yüklendiğinde ve pencere açıldığında ilk çizim
        window.addEventListener('load', () => {
            renderCanvas();
            if (document.fonts && document.fonts.ready) {
                document.fonts.ready.then(() => renderCanvas());
            }
        });
    </script>
</body>
</html>
