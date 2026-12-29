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
                </div>            // Hafif geometrik parıltı efektleri
            ctx.save();
            ctx.globalAlpha = 0.08;
            ctx.fillStyle = '#ffffff';
            for (let i = 0; i < 12; i++) {
                const x = (i * 173) % w;
                const y = (i * 257) % h;
                ctx.beginPath();
                ctx.arc(x, y, Math.min(w, h) * 0.025, 0, Math.PI * 2);
                ctx.fill();
            }
            ctx.restore();
        }        // Metni Canvas içine satırlara bölerek yazma (Word Wrap)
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
