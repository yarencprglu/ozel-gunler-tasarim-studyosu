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
    </style>
</head>
<body class="min-h-screen flex flex-col overflow-x-hidden overflow-y-auto">

    <!-- Üst Menü (Header) -->
    <header class="bg-slate-900 border-b border-slate-800 px-4 py-3 flex items-center justify-between shrink-0 z-20 sticky top-0">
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
        <aside class="w-full lg:w-[400px] xl:w-[430px] bg-slate-900 border-t lg:border-t-0 lg:border-r border-slate-800 flex flex-col shrink-0">
            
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
                id: 'custom',
                name: 'Özel Gün / Kendi Konunuz',
                date: 'ÖZEL GÜN',
                title: 'Anlamlı Bir Gün, Güzel Bir Mesaj',
                subtitle: 'Kendi metninizi ve fotoğrafınızı ekleyerek saniyeler içinde profesyonel tasarım oluşturun.',
                palette: 'goldNavy',
                decor: 'sparkle',
                filters: { brightness: 100, contrast: 100, saturate: 100, grayscale: 0, sepia: 0, blur: 0, overlayOpacity: 0.45, vignette: 30 }
            }
        ];

        // Renk Paletleri
        const PALETTES = {
            redWhite: {
                name: 'Kırmızı / Beyaz',
                bg1: '#450a0a', bg2: '#7f1d1d',
                accent: '#ef4444',
                text: '#ffffff',
                subtext: '#fecaca',
                overlay: 'rgba(69, 10, 10, '
            },
            goldNavy: {
                name: 'Lacivert / Altın',
                bg1: '#0f172a', bg2: '#1e3a8a',
                accent: '#f59e0b',
                text: '#f8fafc',
                subtext: '#cbd5e1',
                overlay: 'rgba(15, 23, 42, '
            },
            monochrome: {
                name: 'Siyah / Beyaz',
                bg1: '#09090b', bg2: '#27272a',
                accent: '#e4e4e7',
                text: '#ffffff',
                subtext: '#a1a1aa',
                overlay: 'rgba(9, 9, 11, '
            },
            emerald: {
                name: 'Zümrüt / Altın',
                bg1: '#022c22', bg2: '#065f46',
                accent: '#10b981',
                text: '#ecfdf5',
                subtext: '#a7f3d0',
                overlay: 'rgba(2, 44, 34, '
            },
            pastel: {
                name: 'Mürdüm / Gül',
                bg1: '#2e1065', bg2: '#701a75',
                accent: '#f472b6',
                text: '#fdf2f8',
                subtext: '#f5d0fe',
                overlay: 'rgba(46, 16, 101, '
            }
        };

        // Format Boyutları
        const FORMATS = {
            square: { width: 1080, height: 1080, label: '1080 × 1080 px (1:1 Instagram Gönderisi)' },
            story: { width: 1080, height: 1920, label: '1080 × 1920 px (9:16 Hikaye / Reels)' },
            banner: { width: 1200, height: 675, label: '1200 × 675 px (16:9 Web / X Banner)' }
        };

        // Uygulama Durumu (State)
        const state = {
            occasionId: '29ekim',
            dateText: '29 EKİM',
            title: 'Cumhuriyet Bayramımız Kutlu Olsun',
            subtitle: 'Cumhuriyetimizin ışığında, birlik ve beraberlik içinde nice aydınlık yarınlara.',
            brandText: '',
            format: 'square',
            layout: 'dark',
            paletteId: 'redWhite',
            accentColor: '#ef4444',
            fontFamily: "'Montserrat', sans-serif",
            textAlign: 'center',
            fontSizeScale: 100,
            showFrame: true,
            showDivider: true,
            showBadge: true,
            decor: 'stars',
            // Fotoğraf ayarları
            image: null,
            photoMode: 'background',
            zoom: 100,
            offsetX: 0,
            offsetY: 0,
            // Efekt ve Filtreler
            overlayOpacity: 0.42,
            vignette: 35,
            brightness: 108,
            contrast: 112,
            saturate: 120,
            grayscale: 0,
            sepia: 0,
            blur: 0
        };

        const canvas = document.getElementById('designCanvas');
        const ctx = canvas.getContext('2d');

        // Bildirim gösterme
        let toastTimer;
        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toastMsg').textContent = msg;
            toast.classList.remove('opacity-0', 'pointer-events-none');
            clearTimeout(toastTimer);
            toastTimer = setTimeout(() => {
                toast.classList.add('opacity-0', 'pointer-events-none');
            }, 2600);
        }

        // Başlangıçta UI'ı doldur
        function initUI() {
            const select = document.getElementById('occasionSelect');
            OCCASIONS.forEach(occ => {
                const opt = document.createElement('option');
                opt.value = occ.id;
                opt.textContent = occ.name;
                select.appendChild(opt);
            });

            const paletteContainer = document.getElementById('paletteContainer');
            Object.entries(PALETTES).forEach(([key, pal]) => {
                const btn = document.createElement('button');
                btn.className = `palette-btn h-10 rounded-xl border-2 transition flex items-center justify-center overflow-hidden ${key === state.paletteId ? 'border-white scale-105' : 'border-transparent opacity-80 hover:opacity-100'}`;
                btn.style.background = `linear-gradient(135deg, ${pal.bg1} 0%, ${pal.bg2} 60%, ${pal.accent} 100%)`;
                btn.title = pal.name;
                btn.dataset.palette = key;
                btn.addEventListener('click', () => {
                    state.paletteId = key;
                    state.accentColor = pal.accent;
                    document.getElementById('accentColorPicker').value = pal.accent;
                    updateActivePaletteUI();
                    render();
                });
                paletteContainer.appendChild(btn);
            });

            syncInputsFromState();
            render();
        }

        function updateActivePaletteUI() {
            document.querySelectorAll('.palette-btn').forEach(btn => {
                if (btn.dataset.palette === state.paletteId) {
                    btn.classList.add('border-white', 'scale-105');
                    btn.classList.remove('border-transparent', 'opacity-80');
                } else {
                    btn.classList.remove('border-white', 'scale-105');
                    btn.classList.add('border-transparent', 'opacity-80');
                }
            });
        }

        function syncInputsFromState() {
            document.getElementById('occasionSelect').value = state.occasionId;
            document.getElementById('dateInput').value = state.dateText;
            document.getElementById('titleInput').value = state.title;
            document.getElementById('subtitleInput').value = state.subtitle;
            document.getElementById('brandInput').value = state.brandText;
            document.getElementById('accentColorPicker').value = state.accentColor;
            document.getElementById('fontSelect').value = state.fontFamily;
            document.getElementById('fontSizeSlider').value = state.fontSizeScale;
            document.getElementById('fontSizeVal').textContent = state.fontSizeScale + '%';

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

            updateActivePaletteUI();
        }

        // Metni satırlara bölme (Word Wrap)
        function wrapText(context, text, maxWidth) {
            const words = (text || '').split(/\s+/);
            const lines = [];
            let currentLine = '';

            for (let i = 0; i < words.length; i++) {
                const testLine = currentLine ? currentLine + ' ' + words[i] : words[i];
                const metrics = context.measureText(testLine);
                if (metrics.width > maxWidth && currentLine) {
                    lines.push(currentLine);
                    currentLine = words[i];
                } else {
                    currentLine = testLine;
                }
            }
            if (currentLine) lines.push(currentLine);
            return lines;
        }

        // Görsel çizim (Cover / Zoom / Offset destekli)
        function drawImageCover(img, x, y, w, h) {
            ctx.save();
            ctx.beginPath();
            ctx.rect(x, y, w, h);
            ctx.clip();

            ctx.filter = `brightness(${state.brightness}%) contrast(${state.contrast}%) saturate(${state.saturate}%) grayscale(${state.grayscale}%) sepia(${state.sepia}%) blur(${state.blur}px)`;

            const imgRatio = img.width / img.height;
            const boxRatio = w / h;
            let drawW, drawH;

            if (imgRatio > boxRatio) {
                drawH = h;
                drawW = h * imgRatio;
            } else {
                drawW = w;
                drawH = w / imgRatio;
            }

            const scale = state.zoom / 100;
            drawW *= scale;
            drawH *= scale;

            const shiftX = (state.offsetX / 100) * (w * 0.5);
            const shiftY = (state.offsetY / 100) * (h * 0.5);

            const drawX = x + (w - drawW) / 2 + shiftX;
            const drawY = y + (h - drawH) / 2 + shiftY;

            ctx.drawImage(img, drawX, drawY, drawW, drawH);
            ctx.restore();
        }

        // Dekoratif Yıldız / Parıltı Çizimi
        function drawDecor(w, h) {
            if (state.decor === 'none') return;
            ctx.save();
            ctx.fillStyle = state.accentColor;
            ctx.globalAlpha = 0.28;
            const positions = [
                [0.12, 0.16, 12], [0.88, 0.18, 10], [0.15, 0.82, 9],
                [0.85, 0.78, 14], [0.22, 0.25, 6], [0.78, 0.28, 7]
            ];
            positions.forEach(([px, py, size]) => {
                ctx.beginPath();
                ctx.arc(w * px, h * py, size, 0, Math.PI * 2);
                ctx.fill();
            });
            ctx.restore();
        }

        // Ana Canvas Render Fonksiyonu
        function render() {
            const fmt = FORMATS[state.format];
            canvas.width = fmt.width;
            canvas.height = fmt.height;
            document.getElementById('canvasMeta').textContent = fmt.label;

            const w = canvas.width;
            const h = canvas.height;
            const pal = PALETTES[state.paletteId];

            // 1. Arka Plan Degrade
            const grad = ctx.createLinearGradient(0, 0, w, h);
            grad.addColorStop(0, pal.bg1);
            grad.addColorStop(1, pal.bg2);
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, w, h);

            // 2. Fotoğraf (Arka Plan Modu)
            if (state.image && state.photoMode === 'background') {
                drawImageCover(state.image, 0, 0, w, h);
                ctx.fillStyle = `${pal.overlay}${state.overlayOpacity})`;
                ctx.fillRect(0, 0, w, h);
            }

            // 3. Dekoratif Öğeler
            drawDecor(w, h);

            // 4. Vinyet Efekti
            if (state.vignette > 0) {
                const rad = ctx.createRadialGradient(w / 2, h / 2, Math.min(w, h) * 0.25, w / 2, h / 2, Math.max(w, h) * 0.72);
                rad.addColorStop(0, 'rgba(0,0,0,0)');
                rad.addColorStop(1, `rgba(0,0,0,${state.vignette / 100})`);
                ctx.fillStyle = rad;
                ctx.fillRect(0, 0, w, h);
            }

            // 5. Fotoğraf (Çerçeveli Odak Modu)
            let framedBottomY = null;
            if (state.image && state.photoMode === 'framed') {
                const fw = w * 0.72;
                const fh = h * (state.format === 'story' ? 0.36 : state.format === 'banner' ? 0.44 : 0.40);
                const fx = (w - fw) / 2;
                const fy = h * 0.10;
                ctx.save();
                ctx.shadowColor = 'rgba(0,0,0,0.45)';
                ctx.shadowBlur = 32;
                ctx.fillStyle = '#0f172a';
                ctx.fillRect(fx - 10, fy - 10, fw + 20, fh + 20);
                ctx.restore();
                drawImageCover(state.image, fx, fy, fw, fh);
                ctx.strokeStyle = state.accentColor;
                ctx.lineWidth = 4;
                ctx.strokeRect(fx - 10, fy - 10, fw + 20, fh + 20);
                framedBottomY = fy + fh + 60;
            }

            // 6. Yerleşim Şablonuna Göre Çerçeve / Bant
            const pad = Math.min(w, h) * 0.065;
            if (state.showFrame) {
                ctx.save();
                ctx.strokeStyle = state.accentColor;
                ctx.lineWidth = state.layout === 'editorial' ? 4 : 2.5;
                ctx.globalAlpha = 0.75;
                if (state.layout === 'editorial') {
                    ctx.strokeRect(pad, pad, w - pad * 2, h - pad * 2);
                } else {
                    const c = 48;
                    // Köşe çizgileri
                    ctx.beginPath();
                    ctx.moveTo(pad, pad + c); ctx.lineTo(pad, pad); ctx.lineTo(pad + c, pad);
                    ctx.moveTo(w - pad - c, pad); ctx.lineTo(w - pad, pad); ctx.lineTo(w - pad, pad + c);
                    ctx.moveTo(pad, h - pad - c); ctx.lineTo(pad, h - pad); ctx.lineTo(pad + c, h - pad);
                    ctx.moveTo(w - pad - c, h - pad); ctx.lineTo(w - pad, h - pad); ctx.lineTo(w - pad, h - pad - c);
                    ctx.stroke();
                }
                ctx.restore();
            }

            if (state.layout === 'bottomBand') {
                ctx.fillStyle = 'rgba(0,0,0,0.55)';
                ctx.fillRect(0, h * 0.62, w, h * 0.38);
                ctx.fillStyle = state.accentColor;
                ctx.fillRect(0, h * 0.62, w, 6);
            }

            // 7. Metin Yerleşimi Hesaplama
            const alignX = state.textAlign === 'left' ? pad * 1.6 : state.textAlign === 'right' ? w - pad * 1.6 : w / 2;
            const maxTextW = w - pad * 3.2;
            ctx.textAlign = state.textAlign;
            ctx.textBaseline = 'middle';

            const baseTitleSize = Math.round((state.format === 'banner' ? 54 : 68) * (state.fontSizeScale / 100));
            const subSize = Math.round(state.format === 'banner' ? 24 : 28);

            ctx.font = `800 ${baseTitleSize}px ${state.fontFamily}`;
            const titleLines = wrapText(ctx, state.title, maxTextW);
            const titleLineH = baseTitleSize * 1.24;

            ctx.font = `400 ${subSize}px 'Inter', sans-serif`;
            const subLines = wrapText(ctx, state.subtitle, maxTextW * 0.9);
            const subLineH = subSize * 1.45;

            let centerY = h * 0.5;
            if (state.layout === 'bottomBand') centerY = h * 0.79;
            if (framedBottomY !== null) centerY = framedBottomY + (h - framedBottomY) * 0.45;

            const totalBlockH = titleLines.length * titleLineH + subLines.length * subLineH + (state.showBadge ? 64 : 0) + (state.showDivider ? 36 : 0);
            let curY = centerY - totalBlockH / 2;

            // Tarih Rozeti
            if (state.showBadge && state.dateText.trim()) {
                ctx.save();
                ctx.font = `700 22px 'Inter', sans-serif`;
                const bw = ctx.measureText(state.dateText.toUpperCase()).width + 44;
                const bh = 44;
                const bx = state.textAlign === 'left' ? alignX : state.textAlign === 'right' ? alignX - bw : alignX - bw / 2;
                ctx.fillStyle = state.accentColor;
                ctx.beginPath();
                ctx.roundRect(bx, curY, bw, bh, 999);
                ctx.fill();
                ctx.fillStyle = '#ffffff';
                ctx.textAlign = 'center';
                ctx.fillText(state.dateText.toUpperCase(), bx + bw / 2, curY + bh / 2 + 1);
                ctx.restore();
                curY += bh + 34;
            }

            // Ana Başlık
            ctx.save();
            ctx.font = `800 ${baseTitleSize}px ${state.fontFamily}`;
            ctx.fillStyle = pal.text;
            ctx.shadowColor = 'rgba(0,0,0,0.5)';
            ctx.shadowBlur = 18;
            ctx.shadowOffsetY = 4;
            titleLines.forEach(line => {
                ctx.fillText(line, alignX, curY + titleLineH / 2);
                curY += titleLineH;
            });
            ctx.restore();

            // Ayraç Çizgisi
            if (state.showDivider) {
                curY += 12;
                ctx.fillStyle = state.accentColor;
                const dw = 90;
                const dx = state.textAlign === 'left' ? alignX : state.textAlign === 'right' ? alignX - dw : alignX - dw / 2;
                ctx.fillRect(dx, curY, dw, 5);
                curY += 28;
            } else {
                curY += 14;
            }

            // Alt Mesaj
            ctx.save();
            ctx.font = `400 ${subSize}px 'Inter', sans-serif`;
            ctx.fillStyle = pal.subtext;
            ctx.shadowColor = 'rgba(0,0,0,0.35)';
            ctx.shadowBlur = 10;
            subLines.forEach(line => {
                ctx.fillText(line, alignX, curY + subLineH / 2);
                curY += subLineH;
            });
            ctx.restore();

            // Kurum / İmza
            if (state.brandText.trim()) {
                ctx.save();
                ctx.font = `600 22px 'Inter', sans-serif`;
                ctx.fillStyle = pal.text;
                ctx.globalAlpha = 0.85;
                ctx.textAlign = 'center';
                ctx.fillText(state.brandText.trim(), w / 2, h - pad * 0.65);
                ctx.restore();
            }
        }

        // Konuya Göre Otomatik Stil Uygula
        function applyOccasionPreset(id) {
            const occ = OCCASIONS.find(o => o.id === id);
            if (!occ) return;
            state.occasionId = occ.id;
            state.dateText = occ.date;
            state.title = occ.title;
            state.subtitle = occ.subtitle;
            state.paletteId = occ.palette;
            state.accentColor = PALETTES[occ.palette].accent;
            state.decor = occ.decor;
            Object.assign(state, occ.filters);
            syncInputsFromState();
            render();
        }

        // Sekme Geçişleri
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

        // İçerik Eventleri
        document.getElementById('occasionSelect').addEventListener('change', (e) => applyOccasionPreset(e.target.value));
        document.getElementById('autoStyleBtn').addEventListener('click', () => {
            applyOccasionPreset(state.occasionId);
            showToast('Konuya uygun stil uygulandı!');
        });
        document.getElementById('dateInput').addEventListener('input', (e) => { state.dateText = e.target.value; render(); });
        document.getElementById('titleInput').addEventListener('input', (e) => { state.title = e.target.value; render(); });
        document.getElementById('subtitleInput').addEventListener('input', (e) => { state.subtitle = e.target.value; render(); });
        document.getElementById('brandInput').addEventListener('input', (e) => { state.brandText = e.target.value; render(); });

        // Fotoğraf Yükleme
        const dropZone = document.getElementById('dropZone');
        const imageUpload = document.getElementById('imageUpload');
        dropZone.addEventListener('click', () => imageUpload.click());
        dropZone.addEventListener('dragover', (e) => { e.preventDefault(); dropZone.classList.add('border-indigo-500'); });
        dropZone.addEventListener('dragleave', () => dropZone.classList.remove('border-indigo-500'));
        dropZone.addEventListener('drop', (e) => {
            e.preventDefault();
            dropZone.classList.remove('border-indigo-500');
            if (e.dataTransfer.files && e.dataTransfer.files[0]) handleImageFile(e.dataTransfer.files[0]);
        });
        imageUpload.addEventListener('change', (e) => {
            if (e.target.files && e.target.files[0]) handleImageFile(e.target.files[0]);
        });

        function handleImageFile(file) {
            const reader = new FileReader();
            reader.onload = (ev) => {
                const img = new Image();
                img.onload = () => {
                    state.image = img;
                    document.getElementById('removePhotoBtn').classList.remove('hidden');
                    render();
                    showToast('Fotoğraf başarıyla yüklendi!');
                };
                img.src = ev.target.result;
            };
            reader.readAsDataURL(file);
        }

        document.getElementById('removePhotoBtn').addEventListener('click', () => {
            state.image = null;
            imageUpload.value = '';
            document.getElementById('removePhotoBtn').classList.add('hidden');
            render();
        });

        // Fotoğraf Mod ve Kaydırma
        document.querySelectorAll('.photo-mode-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.photo-mode-btn').forEach(b => {
                    b.classList.remove('active', 'border-indigo-500', 'bg-indigo-500/20', 'text-indigo-200');
                    b.classList.add('border-slate-700', 'bg-slate-800', 'text-slate-300');
                });
                btn.classList.add('active', 'border-indigo-500', 'bg-indigo-500/20', 'text-indigo-200');
                btn.classList.remove('border-slate-700', 'bg-slate-800', 'text-slate-300');
                state.photoMode = btn.dataset.mode;
                render();
            });
        });

        const bindSlider = (id, valId, key, suffix = '%', transform = (v) => v) => {
            const el = document.getElementById(id);
            el.addEventListener('input', (e) => {
                const raw = parseFloat(e.target.value);
                state[key] = transform(raw);
                document.getElementById(valId).textContent = raw + suffix;
                render();
            });
        };

        bindSlider('zoomSlider', 'zoomVal', 'zoom');
        bindSlider('offsetXSlider', 'offsetXVal', 'offsetX');
        bindSlider('offsetYSlider', 'offsetYVal', 'offsetY');
        bindSlider('fontSizeSlider', 'fontSizeVal', 'fontSizeScale');
        bindSlider('overlaySlider', 'overlayVal', 'overlayOpacity', '%', v => v / 100);
        bindSlider('vignetteSlider', 'vignetteVal', 'vignette');
        bindSlider('brightnessSlider', 'brightnessVal', 'brightness');
        bindSlider('contrastSlider', 'contrastVal', 'contrast');
        bindSlider('saturateSlider', 'saturateVal', 'saturate');
        bindSlider('grayscaleSlider', 'grayscaleVal', 'grayscale');
        bindSlider('sepiaSlider', 'sepiaVal', 'sepia');
        bindSlider('blurSlider', 'blurVal', 'blur', 'px');

        document.getElementById('resetTransformBtn').addEventListener('click', () => {
            state.zoom = 100; state.offsetX = 0; state.offsetY = 0;
            document.getElementById('zoomSlider').value = 100; document.getElementById('zoomVal').textContent = '100%';
            document.getElementById('offsetXSlider').value = 0; document.getElementById('offsetXVal').textContent = '0%';
            document.getElementById('offsetYSlider').value = 0; document.getElementById('offsetYVal').textContent = '0%';
            render();
        });

        document.getElementById('resetFiltersBtn').addEventListener('click', () => {
            state.brightness = 100; state.contrast = 100; state.saturate = 100;
            state.grayscale = 0; state.sepia = 0; state.blur = 0;
            state.overlayOpacity = 0.45; state.vignette = 30;
            syncInputsFromState();
            render();
            showToast('Filtreler sıfırlandı.');
        });

        // Format, Şablon, Renk, Tipografi
        document.querySelectorAll('.format-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.format-btn').forEach(b => {
                    b.classList.remove('active', 'border-indigo-500', 'bg-indigo-500/20', 'text-white');
                    b.classList.add('border-slate-700', 'bg-slate-800', 'text-slate-300');
                });
                btn.classList.add('active', 'border-indigo-500', 'bg-indigo-500/20', 'text-white');
                btn.classList.remove('border-slate-700', 'bg-slate-800', 'text-slate-300');
                state.format = btn.dataset.format;
                render();
            });
        });

        document.querySelectorAll('.layout-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.layout-btn').forEach(b => {
                    b.classList.remove('active', 'border-indigo-500', 'bg-indigo-500/20', 'text-white');
                    b.classList.add('border-slate-700', 'bg-slate-800', 'text-slate-300');
                });
                btn.classList.add('active', 'border-indigo-500', 'bg-indigo-500/20', 'text-white');
                btn.classList.remove('border-slate-700', 'bg-slate-800', 'text-slate-300');
                state.layout = btn.dataset.layout;
                render();
            });
        });

        document.getElementById('accentColorPicker').addEventListener('input', (e) => {
            state.accentColor = e.target.value;
            render();
        });

        document.getElementById('fontSelect').addEventListener('change', (e) => {
            state.fontFamily = e.target.value;
            render();
        });

        document.querySelectorAll('.align-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                document.querySelectorAll('.align-btn').forEach(b => {
                    b.classList.remove('active', 'bg-indigo-600', 'text-white');
                    b.classList.add('text-slate-400');
                });
                btn.classList.add('active', 'bg-indigo-600', 'text-white');
                btn.classList.remove('text-slate-400');
                state.textAlign = btn.dataset.align;
                render();
            });
        });

        document.getElementById('toggleFrame').addEventListener('change', (e) => { state.showFrame = e.target.checked; render(); });
        document.getElementById('toggleDivider').addEventListener('change', (e) => { state.showDivider = e.target.checked; render(); });
        document.getElementById('toggleBadge').addEventListener('change', (e) => { state.showBadge = e.target.checked; render(); });

        // Rastgele Tasarım Öner
        document.getElementById('randomBtn').addEventListener('click', () => {
            const palKeys = Object.keys(PALETTES);
            const layouts = ['dark', 'editorial', 'bottomBand', 'minimal'];
            const fonts = ["'Inter', sans-serif", "'Playfair Display', serif", "'Montserrat', sans-serif", "'Cinzel', serif"];
            state.paletteId = palKeys[Math.floor(Math.random() * palKeys.length)];
            state.accentColor = PALETTES[state.paletteId].accent;
            state.layout = layouts[Math.floor(Math.random() * layouts.length)];
            state.fontFamily = fonts[Math.floor(Math.random() * fonts.length)];
            syncInputsFromState();
            render();
            showToast('Yeni tasarım varyasyonu oluşturuldu!');
        });

        // PNG İndirme
        document.getElementById('downloadBtn').addEventListener('click', () => {
            const link = document.createElement('a');
            link.download = `tasarim-${state.occasionId}-${state.format}.png`;
            link.href = canvas.toDataURL('image/png');
            link.click();
            showToast('PNG görseliniz indirildi!');
        });

        // Fontlar yüklendikten sonra tekrar çiz
        if (document.fonts && document.fonts.ready) {
            document.fonts.ready.then(() => render());
        }

        // Başlat
        initUI();
    </script>
</body>
</html>
