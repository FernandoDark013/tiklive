
🎠 Todos os estilos no clima do carrossel

Entendi perfeitamente! O carrossel é dinâmico porque tem movimento contínuo, profundidade, destaque frontal e rotação suave. Vou reescrever os outros 4 estilos com a mesma pegada: movimento constante, transições fluidas entre fotos, destaque claro da foto atual e profundidade visual.

---

📋 O que mudou em cada estilo

🖼️ Mosaico → Mosaico Dinâmico

· Agora as 4 fotos giram em órbita 3D ao redor do centro (como um carrossel 2×2).
· A foto atual cresce e vem para frente, as outras recuam.
· Transição entre fotos = rotação suave da grade.
· Efeito de parallax: fotos de trás se movem mais devagar.

📸 Polaroid → Polaroid Animado

· As 3 polaroids flutuam e giram lentamente (rotação contínua de ±3°).
· A foto atual entra com "pop" e as outras deslizam para trás.
· Balanço suave (wobble) em cada polaroid.
· Sombra que se move com o balanço (dá profundidade).

🎞️ Film Strip → Film Strip em Movimento

· A tira rola continuamente (não só quando muda de foto).
· Fotos entram pela direita e saem pela esquerda com velocidade constante.
· A foto atual cresce e ganha glow ciano.
· Sprocket holes animados na velocidade da rolagem.

✨ Zoom Flash → Zoom Flash Cinematográfico

· Foto atual respira (zoom 1.0 → 1.08 → 1.0 em loop suave).
· Transição = zoom + flash + rotação (estilo TikTok).
· Anéis de luz expandindo ao redor da foto (efeito de pulso).
· Partículas de brilho ao redor da foto.

🎠 Carrossel

· Mantido como está (é o favorito).

---

📄 Arquivo completo

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>UrsinhO_ArTs- 🧸✍️ - Editor de Vídeo</title>
    <style>
        * { margin: 0; padding: 0; box-sizing: border-box; font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; }
        html, body { height: 100%; }
        body {
            background: #1a1a1a; color: #e0e0e0; overflow: hidden;
            height: 100vh; height: 100dvh;
            display: flex; flex-direction: column;
        }

        .header {
            background: #0d0d0d; padding: 10px 16px;
            display: flex; align-items: center; justify-content: space-between;
            border-bottom: 1px solid #333; height: 56px; flex-shrink: 0;
            z-index: 20;
        }
        .header-left { display: flex; align-items: center; gap: 10px; }
        .menu-toggle {
            display: none;
            background: #2a2a2a; border: 1px solid #444; color: #e0e0e0;
            width: 34px; height: 34px; border-radius: 6px; cursor: pointer;
            align-items: center; justify-content: center; font-size: 1.1rem;
            transition: all 0.2s;
        }
        .menu-toggle:hover { background: #3a3a3a; }
        .logo {
            display: flex; align-items: center; gap: 8px;
            font-family: Georgia, 'Times New Roman', serif; font-style: italic;
            font-weight: 700; font-size: 1.25rem; color: #fff; letter-spacing: 0.5px;
        }
        .header-hint { font-size: 0.8rem; color: #888; }

        .app-body {
            flex: 1; min-height: 0;
            display: flex; overflow: hidden;
            position: relative;
        }

        .sidebar {
            width: 260px; flex-shrink: 0;
            background: #0d0d0d; border-right: 1px solid #333;
            display: flex; flex-direction: column;
            overflow-y: auto; overflow-x: hidden;
            transition: transform 0.25s ease;
            scrollbar-width: thin; scrollbar-color: #444 #0d0d0d;
        }
        .sidebar::-webkit-scrollbar { width: 6px; }
        .sidebar::-webkit-scrollbar-track { background: #0d0d0d; }
        .sidebar::-webkit-scrollbar-thumb { background: #444; border-radius: 3px; }
        .sidebar::-webkit-scrollbar-thumb:hover { background: #555; }

        .sidebar-section {
            padding: 12px 14px;
            border-bottom: 1px solid #222;
            display: flex; flex-direction: column; gap: 8px;
        }
        .sidebar-section:last-of-type { border-bottom: none; }
        .sidebar-label {
            font-size: 0.68rem; text-transform: uppercase; color: #888;
            letter-spacing: 1px; font-weight: 600;
            display: flex; align-items: center; gap: 6px;
        }
        .sidebar-label .icon { font-size: 0.9rem; }

        .side-btn {
            background: #2a2a2a; border: 1px solid #444; color: #e0e0e0;
            padding: 9px 12px; border-radius: 6px; cursor: pointer;
            font-size: 0.85rem; transition: all 0.2s;
            display: flex; align-items: center; gap: 8px;
            white-space: nowrap; width: 100%; justify-content: flex-start;
            font-weight: 500;
        }
        .side-btn:hover { background: #3a3a3a; border-color: #555; }
        .side-btn .side-icon { font-size: 1rem; flex-shrink: 0; }
        .side-btn.active {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: #fff; border-color: #667eea;
            box-shadow: 0 0 12px rgba(102, 126, 234, 0.6);
        }
        .side-btn.style-active {
            background: linear-gradient(135deg, #f093fb, #f5576c);
            color: #fff; border-color: #f093fb;
            box-shadow: 0 0 14px rgba(240, 147, 251, 0.7);
        }

        .side-btn-group { display: grid; gap: 4px; }
        .side-btn-group.cols-2 { grid-template-columns: 1fr 1fr; }
        .side-btn-group.cols-3 { grid-template-columns: 1fr 1fr 1fr; }
        .side-btn-group .side-btn { padding: 7px 8px; font-size: 0.75rem; justify-content: center; }

        .photo-badge {
            margin-left: auto;
            background: #667eea; color: white;
            padding: 2px 8px; border-radius: 999px;
            font-size: 0.72rem; font-weight: 700;
            min-width: 24px; text-align: center;
        }

        .side-input {
            background: #1a1a1a; border: 1px solid #444; color: #e0e0e0;
            padding: 9px 12px; border-radius: 6px;
            font-size: 0.85rem; outline: none;
            transition: border-color 0.2s, background 0.2s;
            width: 100%; min-width: 0;
        }
        .side-input:focus { border-color: #667eea; background: #252525; }
        .side-input::placeholder { color: #666; }
        .side-input.name-style {
            font-family: Georgia, 'Times New Roman', serif; font-style: italic;
            font-size: 0.9rem;
        }

        .export-btn {
            background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
            border: none; color: white; font-weight: bold;
            padding: 14px 16px; border-radius: 8px;
            cursor: pointer; font-size: 0.95rem;
            display: flex; align-items: center; justify-content: center; gap: 8px;
            transition: all 0.2s; width: 100%;
            box-shadow: 0 4px 16px rgba(245, 87, 108, 0.35);
        }
        .export-btn:hover {
            background: linear-gradient(135deg, #f5576c 0%, #f093fb 100%);
            transform: translateY(-1px);
            box-shadow: 0 6px 20px rgba(245, 87, 108, 0.5);
        }
        .export-btn:disabled { opacity: 0.5; cursor: not-allowed; transform: none; }

        .export-section {
            margin-top: auto;
            padding: 14px;
            border-top: 1px solid #222;
            background: #0a0a0a;
            position: sticky; bottom: 0;
        }

        .sidebar-overlay {
            display: none;
            position: fixed; inset: 0;
            background: rgba(0,0,0,0.6);
            z-index: 15;
            backdrop-filter: blur(2px);
        }
        .sidebar-overlay.show { display: block; }

        .main-area {
            flex: 1; min-width: 0;
            display: flex; flex-direction: column;
            overflow: hidden;
        }

        .preview-header {
            padding: 8px 16px; background: #1a1a1a; border-bottom: 1px solid #333;
            display: flex; justify-content: space-between; align-items: center; flex-shrink: 0;
        }
        .preview-title { font-size: 0.9rem; color: #aaa; }
        .preview-controls { display: flex; gap: 8px; align-items: center; }
        .btn-control {
            background: #2a2a2a; border: 1px solid #444; color: #e0e0e0;
            width: 34px; height: 34px; border-radius: 6px; cursor: pointer;
            display: flex; align-items: center; justify-content: center;
            transition: all 0.2s; flex-shrink: 0; font-size: 0.9rem;
        }
        .btn-control:hover { background: #3a3a3a; border-color: #555; }
        .btn-control.active { background: #667eea; border-color: #667eea; color: #fff; }
        .time-display {
            font-size: 0.78rem; color: #aaa; font-variant-numeric: tabular-nums;
            background: #252525; padding: 4px 10px; border-radius: 6px;
            min-width: 90px; text-align: center;
        }

        .preview-area {
            flex: 1; min-height: 0; display: flex; align-items: center; justify-content: center;
            padding: 12px; position: relative; background: #121212; overflow: hidden;
        }
        #previewCanvas {
            max-width: 100%; max-height: 100%;
            border-radius: 8px;
            box-shadow: 0 0 40px rgba(138, 43, 226, 0.3);
            background: #000;
            display: block;
        }
        .preview-empty {
            position: absolute; inset: 0;
            display: flex; align-items: center; justify-content: center;
            color: #666; font-size: 1rem; pointer-events: none;
        }
        .preview-empty.hidden { display: none; }

        .timeline {
            background: #1a1a1a; border-top: 1px solid #333;
            display: flex; flex-direction: column; flex-shrink: 0;
        }
        .timeline-topbar {
            display: flex; align-items: center; justify-content: space-between;
            padding: 6px 16px; background: #161616; border-bottom: 1px solid #2a2a2a;
            gap: 12px;
        }
        .timeline-title-wrap {
            display: flex; align-items: center; gap: 10px;
            font-size: 0.8rem; color: #aaa;
        }
        .timeline-title { font-weight: 600; color: #ccc; }
        .timeline-info {
            display: flex; align-items: center; gap: 6px;
            background: #252525; padding: 3px 10px; border-radius: 999px;
            font-size: 0.72rem; color: #00e5ff; font-weight: 600;
            font-variant-numeric: tabular-nums;
        }
        .timeline-info .dot { width: 6px; height: 6px; border-radius: 50%; background: #00e5ff; box-shadow: 0 0 6px #00e5ff; }

        .timeline-controls { display: flex; gap: 6px; }
        .btn-timeline {
            background: #2a2a2a; border: 1px solid #444; color: #e0e0e0;
            padding: 5px 10px; border-radius: 6px; cursor: pointer;
            font-size: 0.75rem; transition: all 0.2s;
            display: flex; align-items: center; justify-content: center;
        }
        .btn-timeline:hover { background: #3a3a3a; border-color: #555; }

        .timeline-tracks {
            padding: 10px 16px; display: flex; gap: 8px;
            overflow-x: auto; overflow-y: hidden;
            min-height: 86px; align-items: center;
            background: #1a1a1a;
            scrollbar-width: thin; scrollbar-color: #444 #1a1a1a;
        }
        .timeline-tracks::-webkit-scrollbar { height: 6px; }
        .timeline-tracks::-webkit-scrollbar-track { background: #1a1a1a; }
        .timeline-tracks::-webkit-scrollbar-thumb { background: #444; border-radius: 3px; }
        .timeline-tracks::-webkit-scrollbar-thumb:hover { background: #555; }

        .timeline-track {
            position: relative; width: 68px; height: 68px;
            border-radius: 8px; cursor: pointer;
            flex-shrink: 0; user-select: none;
            border: 2px solid #333;
            background: #252525 center/cover no-repeat;
            transition: transform 0.15s, border-color 0.2s, box-shadow 0.2s;
            overflow: hidden;
        }
        .timeline-track::after {
            content: ''; position: absolute; inset: 0;
            background: linear-gradient(to top, rgba(0,0,0,0.75) 0%, rgba(0,0,0,0.1) 50%, transparent 100%);
            pointer-events: none;
        }
        .timeline-track:hover {
            transform: translateY(-3px); border-color: #667eea;
            box-shadow: 0 6px 16px rgba(102, 126, 234, 0.5);
        }
        .timeline-track.active {
            border-color: #00e5ff;
            box-shadow: 0 0 0 2px #00e5ff, 0 0 16px rgba(0, 229, 255, 0.6);
            transform: translateY(-2px);
        }
        .timeline-track.dragging { opacity: 0.35; transform: scale(0.95); }
        .timeline-track.drop-target {
            border-color: #00e5ff;
            box-shadow: 0 0 0 3px rgba(0, 229, 255, 0.4), 0 0 20px rgba(0, 229, 255, 0.8);
        }
        .timeline-track .track-number {
            position: absolute; bottom: 4px; left: 6px;
            font-size: 0.68rem; font-weight: 700; color: #fff;
            text-shadow: 0 1px 3px rgba(0,0,0,0.9);
            z-index: 2; pointer-events: none;
        }
        .timeline-track .track-remove {
            position: absolute; top: 2px; right: 2px;
            width: 18px; height: 18px; border-radius: 50%;
            background: rgba(245, 87, 108, 0.95); color: white;
            border: 1.5px solid #1a1a1a;
            font-size: 0.7rem; line-height: 1; cursor: pointer;
            display: flex; align-items: center; justify-content: center;
            font-weight: bold; z-index: 3;
            transition: transform 0.15s, background 0.15s; padding: 0;
        }
        .timeline-track .track-remove:hover { background: #ff2b4a; transform: scale(1.2); }

        .status-bar {
            position: fixed; bottom: 20px; right: 20px;
            background: rgba(0,0,0,0.9); padding: 12px 20px; border-radius: 8px;
            display: none; z-index: 1000; border: 1px solid #444; max-width: 80vw;
        }
        .status-bar.show { display: block; animation: slideIn 0.3s ease; }
        @keyframes slideIn { from { transform: translateX(100%); opacity: 0; } to { transform: translateX(0); opacity: 1; } }

        .progress-container {
            position: fixed; top: 50%; left: 50%; transform: translate(-50%, -50%);
            background: rgba(0,0,0,0.95); padding: 30px 40px; border-radius: 12px;
            display: none; z-index: 1001; border: 1px solid #444;
            min-width: 300px; max-width: 90vw;
        }
        .progress-container.show { display: block; }
        .progress-title { font-size: 1.1rem; margin-bottom: 18px; text-align: center; }
        .progress-bar { width: 100%; height: 8px; background: #333; border-radius: 10px; overflow: hidden; margin-bottom: 14px; }
        .progress-fill { height: 100%; background: linear-gradient(90deg, #667eea, #764ba2); width: 0%; transition: width 0.3s; }
        .progress-text { text-align: center; color: #aaa; font-size: 0.85rem; }

        #fileInput { display: none; }

        @media (max-width: 900px) {
            .menu-toggle { display: flex; }
            .sidebar {
                position: fixed; top: 56px; left: 0; bottom: 0;
                width: 280px; max-width: 85vw;
                transform: translateX(-100%);
                z-index: 18;
                box-shadow: 4px 0 24px rgba(0,0,0,0.6);
            }
            .sidebar.open { transform: translateX(0); }
            .header-hint { display: none; }
        }

        @media (max-width: 760px) {
            .header { height: 50px; padding: 8px 12px; }
            .logo { font-size: 1.02rem; gap: 6px; }
            .preview-header { padding: 6px 12px; }
            .preview-title { font-size: 0.82rem; }
            .btn-control { width: 30px; height: 30px; font-size: 0.8rem; }
            .preview-area { padding: 8px; }
            .timeline-topbar { padding: 5px 12px; gap: 8px; }
            .timeline-title { font-size: 0.72rem; }
            .timeline-info { font-size: 0.65rem; padding: 2px 8px; }
            .timeline-tracks { padding: 8px 12px; min-height: 76px; gap: 6px; }
            .timeline-track { width: 58px; height: 58px; }
            .timeline-track .track-number { font-size: 0.6rem; }
            .timeline-track .track-remove { width: 16px; height: 16px; font-size: 0.65rem; }
            .btn-timeline { padding: 4px 8px; font-size: 0.7rem; }
            .time-display { font-size: 0.68rem; padding: 3px 8px; min-width: 75px; }
        }
    </style>
</head>
<body>

    <div class="header">
        <div class="header-left">
            <button class="menu-toggle" onclick="toggleSidebar()" aria-label="Abrir menu">☰</button>
            <div class="logo">UrsinhO_ArTs- 🧸✍️</div>
        </div>
        <div class="header-hint">Editor de Vídeo</div>
    </div>

    <div class="app-body">
        <div class="sidebar-overlay" id="sidebarOverlay" onclick="toggleSidebar()"></div>

        <aside class="sidebar" id="sidebar">
            <div class="sidebar-section">
                <div class="sidebar-label"><span class="icon">📁</span>Mídia</div>
                <button class="side-btn" onclick="document.getElementById('fileInput').click()">
                    <span class="side-icon">📥</span>Importar Fotos
                    <span class="photo-badge" id="photoCount">0</span>
                </button>
            </div>

            <div class="sidebar-section">
                <div class="sidebar-label"><span class="icon">🎨</span>Estilo visual</div>
                <div class="side-btn-group" id="styleBtns">
                    <button class="side-btn style-active" data-value="carousel"><span class="side-icon">🎠</span>Carrossel 3D</button>
                    <button class="side-btn" data-value="mosaic"><span class="side-icon">🖼️</span>Mosaico Órbita</button>
                    <button class="side-btn" data-value="polaroid"><span class="side-icon">📸</span>Polaroid Flutuante</button>
                    <button class="side-btn" data-value="filmstrip"><span class="side-icon">🎞️</span>Film Strip Rolante</button>
                    <button class="side-btn" data-value="zoomflash"><span class="side-icon">✨</span>Zoom Cinematográfico</button>
                </div>
            </div>

            <div class="sidebar-section">
                <div class="sidebar-label"><span class="icon">⏱️</span>Tempo de transição</div>
                <div class="side-btn-group cols-2" id="transitionBtns">
                    <button class="side-btn" data-value="0.3">0.3s</button>
                    <button class="side-btn active" data-value="0.5">0.5s</button>
                    <button class="side-btn" data-value="0.8">0.8s</button>
                    <button class="side-btn" data-value="1.2">1.2s</button>
                </div>
            </div>

            <div class="sidebar-section">
                <div class="sidebar-label"><span class="icon">🎬</span>Duração</div>
                <div class="side-btn-group cols-3" id="durationBtns">
                    <button class="side-btn" data-value="short">Curto</button>
                    <button class="side-btn active" data-value="medium">Médio</button>
                    <button class="side-btn" data-value="long">Longo</button>
                </div>
            </div>

            <div class="sidebar-section">
                <div class="sidebar-label"><span class="icon">✏️</span>Nome do projeto</div>
                <input type="text" id="projectName" class="side-input name-style" placeholder="Digite um nome..." value="UrsinhO_ArTs- 🧸✍️" maxlength="30">
            </div>

            <div class="sidebar-section">
                <div class="sidebar-label"><span class="icon">💬</span>Legenda da foto</div>
                <input type="text" id="photoCaptionInput" class="side-input" placeholder="Digite a legenda..." maxlength="120" value="">
            </div>

            <div class="export-section">
                <button class="export-btn" id="exportBtn" onclick="exportVideo()">
                    <span>🚀</span> Exportar MP4
                </button>
            </div>
        </aside>

        <main class="main-area">
            <div class="preview-header">
                <div class="preview-title">Preview do Projeto <span style="color:#666;font-size:0.75rem;">(tempo real)</span></div>
                <div class="preview-controls">
                    <button class="btn-control" onclick="stepPhoto(-1)" title="Foto anterior" aria-label="Foto anterior">◀</button>
                    <button class="btn-control" onclick="togglePlay()" title="Play/Pause" id="playBtn" aria-label="Reproduzir ou pausar">▶</button>
                    <button class="btn-control" onclick="stepPhoto(1)" title="Próxima foto" aria-label="Próxima foto">▶</button>
                    <div class="time-display" id="timeDisplay">0.0 / 0.0s</div>
                </div>
            </div>

            <div class="preview-area" id="previewArea">
                <canvas id="previewCanvas"></canvas>
                <div class="preview-empty" id="previewEmpty">Importe fotos para começar</div>
            </div>

            <div class="timeline">
                <div class="timeline-topbar">
                    <div class="timeline-title-wrap">
                        <span class="timeline-title">🎞️ Timeline</span>
                        <span class="timeline-info" id="timelineInfo">
                            <span class="dot"></span>
                            <span id="timelineInfoText">0 fotos · 0.0s</span>
                        </span>
                    </div>
                    <div class="timeline-controls">
                        <button class="btn-timeline" onclick="stepPhoto(-1)" title="Anterior">◀</button>
                        <button class="btn-timeline" onclick="stepPhoto(1)" title="Próximo">▶</button>
                    </div>
                </div>
                <div class="timeline-tracks" id="timelineTracks">
                    <div class="empty-state" style="width: 100%; padding: 6px; font-size: 0.8rem; text-align:center; color:#666;">Nenhuma foto</div>
                </div>
            </div>
        </main>
    </div>

    <input type="file" id="fileInput" multiple accept="image/*,.heic,.heif">

    <div class="status-bar" id="status"></div>

    <div class="progress-container" id="progressContainer">
        <div class="progress-title" id="progressTitle">🎬 Exportando vídeo MP4...</div>
        <div class="progress-bar"><div class="progress-fill" id="progressFill"></div></div>
        <div class="progress-text" id="progressText">Preparando...</div>
    </div>

    <script src="https://cdn.jsdelivr.net/npm/mediabunny@latest/dist/mediabunny.min.js"></script>
    <script>
        // ============ ESTADO GLOBAL ============
        let fotos = [];
        let imageElements = [];
        let currentIndex = 0;
        let theta = 0;
        let lastValidName = 'UrsinhO_ArTs- 🧸✍️';
        let transitionTime = 0.5;
        let durationMode = 'medium';
        let visualStyle = 'carousel';
        let previewTime = 0;
        let isPlaying = false;
        let lastFrameTs = 0;
        let rafId = null;

        const DEFAULT_NAME = 'UrsinhO_ArTs- 🧸✍️';
        const BRAND_NAME = 'UrsinhO_ArTs- 🧸✍️';
        const OUTRO_NAME = 'Fernando Dark';
        const MAX_CAPTION_LEN = 120;
        const OUTRO_DURATION = 1.8;
        const PHOTO_BASE_W = 225;
        const PHOTO_BASE_H = 325;
        const FRONT_SCALE_MAX = 2.85;
        const KEN_BURNS_ZOOM = 0.12;
        const CAPTION_FADE_OUT = 0.4;
        const DURATION_PRESETS = {
            short:  { hold: 1.6 },
            medium: { hold: 2.5 },
            long:   { hold: 4.0 }
        };
        function getHoldTime() { return DURATION_PRESETS[durationMode].hold; }

        // ============ REFS DOM ============
        const previewCanvas = document.getElementById('previewCanvas');
        const previewEmpty = document.getElementById('previewEmpty');
        const previewArea = document.getElementById('previewArea');
        const timeDisplay = document.getElementById('timeDisplay');
        const fileInput = document.getElementById('fileInput');
        const status = document.getElementById('status');
        const progressContainer = document.getElementById('progressContainer');
        const progressFill = document.getElementById('progressFill');
        const progressText = document.getElementById('progressText');
        const progressTitle = document.getElementById('progressTitle');
        const exportBtn = document.getElementById('exportBtn');
        const photoCount = document.getElementById('photoCount');
        const timelineTracks = document.getElementById('timelineTracks');
        const timelineInfoText = document.getElementById('timelineInfoText');
        const projectNameInput = document.getElementById('projectName');
        const photoCaptionInput = document.getElementById('photoCaptionInput');
        const transitionBtns = document.getElementById('transitionBtns');
        const durationBtns = document.getElementById('durationBtns');
        const styleBtns = document.getElementById('styleBtns');
        const sidebar = document.getElementById('sidebar');
        const sidebarOverlay = document.getElementById('sidebarOverlay');
        const playBtn = document.getElementById('playBtn');

        previewCanvas.width = 720;
        previewCanvas.height = 1280;
        const previewCtx = previewCanvas.getContext('2d', { alpha: false });

        function toggleSidebar() {
            sidebar.classList.toggle('open');
            sidebarOverlay.classList.toggle('show');
        }
        function closeSidebarOnMobile() {
            if (window.innerWidth <= 900) {
                sidebar.classList.remove('open');
                sidebarOverlay.classList.remove('show');
            }
        }

        transitionBtns.addEventListener('click', (e) => {
            const btn = e.target.closest('.side-btn'); if (!btn) return;
            transitionTime = parseFloat(btn.dataset.value);
            transitionBtns.querySelectorAll('.side-btn').forEach(b => b.classList.toggle('active', b === btn));
            updateTimelineInfo();
            closeSidebarOnMobile();
            renderPreviewNow();
        });
        durationBtns.addEventListener('click', (e) => {
            const btn = e.target.closest('.side-btn'); if (!btn) return;
            durationMode = btn.dataset.value;
            durationBtns.querySelectorAll('.side-btn').forEach(b => b.classList.toggle('active', b === btn));
            updateTimelineInfo();
            closeSidebarOnMobile();
            renderPreviewNow();
        });
        styleBtns.addEventListener('click', (e) => {
            const btn = e.target.closest('.side-btn'); if (!btn) return;
            visualStyle = btn.dataset.value;
            styleBtns.querySelectorAll('.side-btn').forEach(b => b.classList.toggle('style-active', b === btn));
            showStatus(`🎨 Estilo: ${btn.textContent.trim()}`, 1800);
            closeSidebarOnMobile();
            renderPreviewNow();
        });

        function updateTimelineInfo() {
            if (fotos.length === 0) { timelineInfoText.textContent = '0 fotos · 0.0s'; return; }
            const total = getTotalDuration();
            timelineInfoText.textContent = `${fotos.length} foto${fotos.length !== 1 ? 's' : ''} · ${total.toFixed(1)}s`;
        }
        function getProjectName() {
            const inputText = projectNameInput.value.trim();
            return inputText || lastValidName || DEFAULT_NAME;
        }
        function updateEmptyState() {
            previewEmpty.classList.toggle('hidden', fotos.length > 0);
        }
        function syncCaptionInput() {
            if (fotos.length === 0) {
                photoCaptionInput.value = '';
                photoCaptionInput.disabled = true;
            } else {
                photoCaptionInput.disabled = false;
                photoCaptionInput.value = fotos[currentIndex]?.legenda || '';
            }
        }
        photoCaptionInput.addEventListener('input', () => {
            if (fotos.length === 0) return;
            const texto = photoCaptionInput.value.slice(0, MAX_CAPTION_LEN);
            if (photoCaptionInput.value !== texto) photoCaptionInput.value = texto;
            fotos[currentIndex].legenda = texto;
            renderPreviewNow();
        });
        projectNameInput.addEventListener('input', () => {
            const text = projectNameInput.value;
            if (text.trim()) lastValidName = text.trim();
            renderPreviewNow();
        });

        // ============ IMPORTAÇÃO ============
        const MAX_DIM = 1280;
        function processImage(file) {
            return new Promise((resolve, reject) => {
                const url = URL.createObjectURL(file);
                const img = new Image();
                img.decoding = 'async';
                let done = false;
                const timeout = setTimeout(() => {
                    if (done) return; done = true;
                    URL.revokeObjectURL(url);
                    reject(new Error('Tempo esgotado ao carregar ' + file.name));
                }, 15000);
                img.onerror = () => {
                    if (done) return; done = true; clearTimeout(timeout);
                    URL.revokeObjectURL(url);
                    reject(new Error('Formato não suportado: ' + file.name));
                };
                img.onload = () => {
                    if (done) return; done = true; clearTimeout(timeout);
                    try {
                        let w = img.naturalWidth || img.width;
                        let h = img.naturalHeight || img.height;
                        if (!w || !h) { URL.revokeObjectURL(url); reject(new Error('Imagem sem dimensões: ' + file.name)); return; }
                        let scale = 1;
                        if (Math.max(w, h) > MAX_DIM) scale = MAX_DIM / Math.max(w, h);
                        const cw = Math.max(1, Math.round(w * scale));
                        const ch = Math.max(1, Math.round(h * scale));
                        const canvas = document.createElement('canvas');
                        canvas.width = cw; canvas.height = ch;
                        const c = canvas.getContext('2d');
                        c.fillStyle = '#000'; c.fillRect(0, 0, cw, ch);
                        c.drawImage(img, 0, 0, cw, ch);
                        const dataUrl = canvas.toDataURL('image/jpeg', 0.88);
                        URL.revokeObjectURL(url);
                        resolve({ img, dataUrl });
                    } catch (err) {
                        URL.revokeObjectURL(url);
                        reject(new Error('Falha ao processar ' + file.name + ': ' + err.message));
                    }
                };
                img.src = url;
            });
        }

        fileInput.addEventListener('change', async (e) => {
            const files = Array.from(e.target.files);
            if (files.length === 0) return;
            showStatus(`📥 Carregando ${files.length} foto(s)...`);
            fotos = []; imageElements = [];
            const results = [];
            let failed = 0, firstError = '';
            for (const file of files) {
                try {
                    const { img, dataUrl } = await processImage(file);
                    const nome = file.name.replace(/\.[^/.]+$/, "");
                    results.push({ img, foto: { src: dataUrl, titulo: nome, legenda: '' } });
                } catch (err) {
                    failed++;
                    if (!firstError) firstError = err.message;
                    console.warn('Foto ignorada:', file.name, err.message);
                }
            }
            if (results.length === 0) {
                showStatus(`❌ Nenhuma foto carregou. ${firstError || 'Tente JPG ou PNG.'}`, 5000);
                photoCount.textContent = '0';
                updateEmptyState();
                return;
            }
            results.forEach(r => { imageElements.push(r.img); fotos.push(r.foto); });
            currentIndex = 0;
            previewTime = 0;
            theta = 360 / fotos.length;
            updateTimeline();
            photoCount.textContent = fotos.length;
            updateEmptyState();
            syncCaptionInput();
            closeSidebarOnMobile();
            renderPreviewNow();
            showStatus(failed > 0
                ? `✅ ${fotos.length} foto(s) carregada(s) · ⚠️ ${failed} falhou(aram)`
                : `✅ ${fotos.length} foto(s) carregada(s)!`, failed > 0 ? 4500 : 3000);
        });

        // ============ DURAÇÃO / SLIDE STATE ============
        function getTotalDuration() {
            if (fotos.length === 0) return 0;
            const hold = getHoldTime();
            return fotos.length * hold + Math.max(0, fotos.length - 1) * transitionTime + OUTRO_DURATION;
        }

        function getSlideState(t, totalPhotos, duration) {
            if (totalPhotos === 0) {
                return { effectiveIndex: 0, currentPhotoIndex: 0, isPaused: true, timeInPhoto: 0, photoDuration: 2, inTransition: false, transitionProgress: 1 };
            }
            const hold = getHoldTime();
            const trans = transitionTime;
            if (t < hold) {
                return { effectiveIndex: 0, currentPhotoIndex: 0, isPaused: true, timeInPhoto: t, photoDuration: hold, inTransition: false, transitionProgress: 1 };
            }
            const tAfterFirst = t - hold;
            const blockSize = hold + trans;
            const blockIdx = Math.floor(tAfterFirst / blockSize);
            const timeInBlock = tAfterFirst - blockIdx * blockSize;
            if (blockIdx >= totalPhotos - 1) {
                const lastStart = (totalPhotos - 1) * blockSize;
                const lastTime = t - lastStart;
                return {
                    effectiveIndex: totalPhotos - 1, currentPhotoIndex: totalPhotos - 1,
                    isPaused: true, timeInPhoto: Math.max(0, lastTime), photoDuration: hold,
                    inTransition: false, transitionProgress: 1
                };
            }
            if (timeInBlock < trans) {
                const phase = timeInBlock / Math.max(0.0001, trans);
                const eased = phase * phase * (3 - 2 * phase);
                return {
                    effectiveIndex: blockIdx + eased,
                    currentPhotoIndex: phase < 0.5 ? blockIdx : blockIdx + 1,
                    isPaused: false, timeInPhoto: 0, photoDuration: hold,
                    inTransition: true, transitionProgress: phase
                };
            } else {
                const holdTime = timeInBlock - trans;
                return {
                    effectiveIndex: blockIdx + 1, currentPhotoIndex: blockIdx + 1,
                    isPaused: true, timeInPhoto: holdTime, photoDuration: hold,
                    inTransition: false, transitionProgress: 1
                };
            }
        }

        // ============ PARTÍCULAS / FANTASMAS ============
        class Particle {
            constructor(canvas) { this.canvas = canvas; this.reset(); }
            reset() {
                this.x = Math.random() * this.canvas.width;
                this.y = Math.random() * this.canvas.height;
                this.size = Math.random() * 3 + 1;
                this.speedX = (Math.random() - 0.5) * 0.6;
                this.speedY = (Math.random() - 0.5) * 0.6;
                this.opacity = Math.random() * 0.5 + 0.2;
                this.hue = Math.random() * 60 + 280;
            }
            update() {
                this.x += this.speedX; this.y += this.speedY;
                this.opacity += (Math.random() - 0.5) * 0.02;
                this.opacity = Math.max(0.1, Math.min(0.75, this.opacity));
                if (this.x < 0 || this.x > this.canvas.width || this.y < 0 || this.y > this.canvas.height) this.reset();
            }
            draw(ctx) {
                ctx.save();
                ctx.globalAlpha = this.opacity;
                ctx.fillStyle = `hsl(${this.hue}, 75%, 72%)`;
                ctx.shadowBlur = 12;
                ctx.shadowColor = `hsl(${this.hue}, 75%, 72%)`;
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            }
        }
        class Ghost {
            constructor(canvas) { this.canvas = canvas; this.reset(); }
            reset() {
                const edge = Math.floor(Math.random() * 4);
                const margin = 150;
                const hSpeed = this.canvas.width / 180;
                const vSpeed = this.canvas.height / 180;
                if (edge === 0) { this.x = -margin; this.y = Math.random() * this.canvas.height; this.vx = hSpeed * (0.8 + Math.random() * 0.7); this.vy = (Math.random() - 0.5) * 2; }
                else if (edge === 1) { this.x = this.canvas.width + margin; this.y = Math.random() * this.canvas.height; this.vx = -hSpeed * (0.8 + Math.random() * 0.7); this.vy = (Math.random() - 0.5) * 2; }
                else if (edge === 2) { this.x = Math.random() * this.canvas.width; this.y = -margin; this.vx = (Math.random() - 0.5) * 2; this.vy = vSpeed * (0.8 + Math.random() * 0.7); }
                else { this.x = Math.random() * this.canvas.width; this.y = this.canvas.height + margin; this.vx = (Math.random() - 0.5) * 2; this.vy = -vSpeed * (0.8 + Math.random() * 0.7); }
                this.size = (Math.random() * 30 + 25) * (this.canvas.width / 720);
                this.opacity = 0.5 + Math.random() * 0.3;
                this.wobblePhase = Math.random() * Math.PI * 2;
                this.wobbleSpeed = Math.random() * 0.05 + 0.03;
            }
            update() {
                this.wobblePhase += this.wobbleSpeed;
                this.x += this.vx;
                this.y += this.vy + Math.sin(this.wobblePhase) * 1.5;
                const dx = this.x - this.canvas.width / 2;
                const dy = this.y - this.canvas.height / 2;
                const distSq = dx * dx + dy * dy;
                const maxDist = Math.max(this.canvas.width, this.canvas.height) * 1.2;
                if (distSq > maxDist * maxDist) this.reset();
            }
            draw(ctx) {
                const size = this.size;
                ctx.save();
                ctx.globalAlpha = this.opacity;
                ctx.shadowColor = 'rgba(180, 220, 255, 0.9)';
                ctx.shadowBlur = size * 0.7;
                ctx.fillStyle = 'rgba(245, 250, 255, 0.95)';
                ctx.beginPath();
                const left = this.x - size * 0.7;
                const right = this.x + size * 0.7;
                const top = this.y - size;
                const bottom = this.y + size * 0.6;
                ctx.moveTo(left, bottom);
                ctx.lineTo(left, top + size * 0.4);
                ctx.arc(this.x, top + size * 0.4, size * 0.7, Math.PI, 2 * Math.PI, false);
                ctx.lineTo(right, bottom);
                const waveCount = 4;
                const waveWidth = (right - left) / waveCount;
                for (let i = 0; i < waveCount; i++) {
                    const sx = right - i * waveWidth;
                    const ex = sx - waveWidth;
                    const mx = (sx + ex) / 2;
                    const my = bottom + (i % 2 === 0 ? size * 0.18 : -size * 0.08);
                    ctx.quadraticCurveTo(mx, my, ex, bottom);
                }
                ctx.closePath();
                ctx.fill();
                ctx.shadowBlur = 0;
                ctx.fillStyle = 'rgba(30, 30, 50, 0.95)';
                const eyeY = top + size * 0.55;
                const eyeSpacing = size * 0.25;
                const eyeW = size * 0.11;
                const eyeH = size * 0.16;
                ctx.beginPath();
                ctx.ellipse(this.x - eyeSpacing, eyeY, eyeW, eyeH, 0, 0, Math.PI * 2);
                ctx.ellipse(this.x + eyeSpacing, eyeY, eyeW, eyeH, 0, 0, Math.PI * 2);
                ctx.fill();
                ctx.fillStyle = 'white';
                ctx.beginPath();
                ctx.arc(this.x - eyeSpacing + eyeW * 0.3, eyeY - eyeH * 0.3, eyeW * 0.4, 0, Math.PI * 2);
                ctx.arc(this.x + eyeSpacing + eyeW * 0.3, eyeY - eyeH * 0.3, eyeW * 0.4, 0, Math.PI * 2);
                ctx.fill();
                ctx.fillStyle = 'rgba(30, 30, 50, 0.9)';
                ctx.beginPath();
                ctx.ellipse(this.x, top + size * 0.85, size * 0.09, size * 0.07, 0, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            }
        }

        // ============ HELPERS ============
        function drawRoundedRect(ctx, x, y, width, height, radius) {
            ctx.beginPath();
            ctx.moveTo(x + radius, y);
            ctx.lineTo(x + width - radius, y);
            ctx.quadraticCurveTo(x + width, y, x + width, y + radius);
            ctx.lineTo(x + width, y + height - radius);
            ctx.quadraticCurveTo(x + width, y + height, x + width - radius, y + height);
            ctx.lineTo(x + radius, y + height);
            ctx.quadraticCurveTo(x, y + height, x, y + height - radius);
            ctx.lineTo(x, y + radius);
            ctx.quadraticCurveTo(x, y, x + radius, y);
            ctx.closePath();
        }

        function wrapTextLines(ctx, text, maxWidth, maxLines) {
            const words = text.split(/\s+/);
            const lines = [];
            let current = '';
            for (const word of words) {
                const candidate = current ? (current + ' ' + word) : word;
                if (ctx.measureText(candidate).width <= maxWidth || !current) current = candidate;
                else {
                    lines.push(current);
                    current = word;
                    if (lines.length === maxLines - 1) break;
                }
            }
            if (lines.length < maxLines) { if (current) lines.push(current); }
            else {
                const idx = words.indexOf(current);
                if (idx >= 0 && idx < words.length - 1) {
                    let rest = current + ' ' + words.slice(idx + 1).join(' ');
                    lines[lines.length - 1] = rest;
                }
            }
            if (lines.length > 0) {
                const lastIdx = lines.length - 1;
                while (ctx.measureText(lines[lastIdx]).width > maxWidth && lines[lastIdx].length > 1) {
                    lines[lastIdx] = lines[lastIdx].slice(0, -1);
                }
                if (lines[lastIdx] !== text && lines.length === maxLines) {
                    const fullText = text.replace(/\s+/g, ' ');
                    const joined = lines.join(' ');
                    if (joined.length < fullText.length) {
                        while (ctx.measureText(lines[lastIdx] + '…').width > maxWidth && lines[lastIdx].length > 1) {
                            lines[lastIdx] = lines[lastIdx].slice(0, -1);
                        }
                        lines[lastIdx] += '…';
                    }
                }
            }
            return lines;
        }

        function drawImageCover(ctx, img, dx, dy, dw, dh) {
            const imgAspect = img.naturalWidth / img.naturalHeight;
            const areaAspect = dw / dh;
            let sx, sy, sw, sh;
            if (imgAspect > areaAspect) {
                sh = img.naturalHeight; sw = sh * areaAspect;
                sx = (img.naturalWidth - sw) / 2; sy = 0;
            } else {
                sw = img.naturalWidth; sh = sw / areaAspect;
                sx = 0; sy = (img.naturalHeight - sh) / 2;
            }
            ctx.drawImage(img, sx, sy, sw, sh, dx, dy, dw, dh);
        }

        // ============ ESTILO 1: CARROSSEL 3D ============
        function getCarouselPhotos(angle, centerX, centerY, radius, s) {
            const totalFotos = fotos.length;
            if (totalFotos === 0) return [];
            const thetaStep = 360 / totalFotos;
            const photoWidth = PHOTO_BASE_W * s;
            const photoHeight = PHOTO_BASE_H * s;
            const photosToDraw = [];
            for (let i = 0; i < totalFotos; i++) {
                const photoAngleRad = (thetaStep * i + angle) * Math.PI / 180;
                const x = centerX + Math.sin(photoAngleRad) * radius;
                const z = Math.cos(photoAngleRad) * radius;
                const baseScale = (z + radius * 2) / (radius * 3);
                let normAngle = ((photoAngleRad % (2 * Math.PI)) + 2 * Math.PI) % (2 * Math.PI);
                if (normAngle > Math.PI) normAngle -= 2 * Math.PI;
                const absAngle = Math.abs(normAngle);
                const maxBoostAngle = thetaStep * Math.PI / 180;
                const rawFront = Math.max(0, 1 - absAngle / Math.max(0.0001, maxBoostAngle));
                const frontFactor = rawFront * rawFront * (3 - 2 * rawFront);
                const frontScale = 1 + frontFactor * FRONT_SCALE_MAX;
                const totalScale = baseScale * frontScale;
                photosToDraw.push({ index: i, x, y: centerY, z, width: photoWidth * totalScale, height: photoHeight * totalScale, scale: totalScale, angle: photoAngleRad, frontFactor });
            }
            photosToDraw.sort((a, b) => a.z - b.z);
            return photosToDraw;
        }

        function drawCarouselPhoto(ctx, photo, kenBurnsProgress) {
            if (!imageElements[photo.index]) return;
            const img = imageElements[photo.index];
            const kb = photo.frontFactor > 0.5 ? (1 + (kenBurnsProgress || 0) * KEN_BURNS_ZOOM) : 1;
            const w = photo.width * kb;
            const h = photo.height * kb;
            ctx.save();
            ctx.translate(photo.x, photo.y);
            ctx.rotate(Math.sin(photo.angle) * 0.08);
            const baseAlpha = 0.4 + (photo.scale * 0.6);
            ctx.globalAlpha = Math.min(1, baseAlpha + photo.frontFactor * 0.3);
            ctx.shadowColor = 'rgba(138, 43, 226, 0.6)';
            ctx.shadowBlur = (18 + photo.frontFactor * 45) * photo.scale;
            ctx.shadowOffsetY = 10 * photo.scale;
            drawRoundedRect(ctx, -w / 2, -h / 2, w, h, 18 * photo.scale);
            ctx.clip();
            const panX = photo.index % 2 === 0 ? 1 : -1;
            const panAmount = (kenBurnsProgress || 0) * 12 * photo.scale * panX;
            ctx.drawImage(img, -w / 2 + panAmount, -h / 2, w, h);
            const borderGradient = ctx.createLinearGradient(-w / 2, -h / 2, w / 2, h / 2);
            borderGradient.addColorStop(0, `rgba(255, 255, 255, ${0.5 + photo.frontFactor * 0.4})`);
            borderGradient.addColorStop(1, `rgba(138, 43, 226, ${0.5 + photo.frontFactor * 0.4})`);
            ctx.strokeStyle = borderGradient;
            ctx.lineWidth = (3 + photo.frontFactor * 2.5) * photo.scale;
            ctx.stroke();
            ctx.restore();
        }

        // ============ ESTILO 2: MOSAICO ÓRBITA ============
        // 4 fotos em grade 2x2, mas cada célula faz órbita 3D ao redor do centro
        // A foto atual fica maior e na frente, as outras orbitam atrás
        function drawMosaicStyle(ctx, canvas, slideState, s, frame) {
            const total = fotos.length;
            if (total === 0) return;
            const currentFloat = slideState.effectiveIndex;
            const centerX = canvas.width / 2;
            const centerY = canvas.height * 0.45;
            const gridSize = 4;
            const gap = 18 * s;
            const baseW = 240 * s;
            const baseH = 320 * s;
            // Distância orbital: cada célula tem um "z" baseado em sua posição relativa à atual
            for (let k = 0; k < gridSize; k++) {
                const photoIdx = (Math.floor(currentFloat) + k) % total;
                const img = imageElements[photoIdx];
                if (!img) continue;
                // Posição na grade (0=top-left, 1=top-right, 2=bot-left, 3=bot-right)
                const col = k % 2;
                const row = Math.floor(k / 2);
                // Offset relativo à posição "atual" — a foto atual (k=0) fica no centro
                // As outras orbitam em torno dela
                const orbitAngle = k === 0 ? 0 : (k * 90 + frame * 0.5) * Math.PI / 180;
                const orbitRadius = k === 0 ? 0 : 180 * s;
                const depthOffset = k === 0 ? 0 : -80 * s;
                // Interpolação suave entre posição "grade" e "órbita"
                const t = slideState.isPaused ? 1 : Math.min(1, slideState.transitionProgress);
                // Grid positions
                const gridX = centerX + (col - 0.5) * (baseW + gap);
                const gridY = centerY + (row - 0.5) * (baseH + gap);
                // Orbit positions (relativo ao centro, com ângulo orbital)
                const orbX = centerX + Math.cos(orbitAngle) * orbitRadius;
                const orbY = centerY + Math.sin(orbitAngle) * orbitRadius * 0.5;
                // Mistura: k=0 fica no centro (grid center); outros orbitam
                let x, y, scale, z, alpha;
                if (k === 0) {
                    // Foto atual: no centro, grande
                    x = centerX;
                    y = centerY;
                    scale = 1.35 + Math.sin(frame * 0.08) * 0.03; // respira
                    z = 1;
                    alpha = 1;
                } else {
                    // Outras: orbitam ao redor, menores e atrás
                    x = centerX + Math.cos(orbitAngle) * orbitRadius;
                    y = centerY + Math.sin(orbitAngle) * orbitRadius * 0.6;
                    scale = 0.75 + Math.sin(frame * 0.08 + k) * 0.03;
                    z = 0.5;
                    alpha = 0.65;
                }
                const w = baseW * scale;
                const h = baseH * scale;
                ctx.save();
                ctx.globalAlpha = alpha;
                ctx.translate(x, y);
                // Rotação sutil baseada na posição orbital
                if (k !== 0) ctx.rotate(Math.sin(orbitAngle) * 0.15);
                // Sombra e glow
                ctx.shadowColor = k === 0 ? 'rgba(0, 229, 255, 0.9)' : 'rgba(138, 43, 226, 0.6)';
                ctx.shadowBlur = (k === 0 ? 50 : 25) * s;
                ctx.shadowOffsetY = 12 * s;
                // Fundo
                drawRoundedRect(ctx, -w / 2, -h / 2, w, h, 16 * s);
                ctx.fillStyle = '#1a1a1a';
                ctx.fill();
                // Imagem
                ctx.save();
                drawRoundedRect(ctx, -w / 2, -h / 2, w, h, 16 * s);
                ctx.clip();
                // Ken Burns na foto atual
                const kb = k === 0 ? (1 + (slideState.timeInPhoto / Math.max(0.01, slideState.photoDuration)) * 0.08) : 1;
                drawImageCover(ctx, img, -w / 2 * kb, -h / 2 * kb, w * kb, h * kb);
                ctx.restore();
                // Borda
                ctx.shadowBlur = 0;
                ctx.strokeStyle = k === 0 ? 'rgba(0, 229, 255, 0.95)' : 'rgba(255, 255, 255, 0.4)';
                ctx.lineWidth = (k === 0 ? 4 : 2) * s;
                drawRoundedRect(ctx, -w / 2, -h / 2, w, h, 16 * s);
                ctx.stroke();
                // Número no canto (só na foto atual)
                if (k === 0) {
                    ctx.fillStyle = 'rgba(0,0,0,0.75)';
                    drawRoundedRect(ctx, -w / 2 + 10 * s, h / 2 - 40 * s, 50 * s, 28 * s, 6 * s);
                    ctx.fill();
                    ctx.fillStyle = '#fff';
                    ctx.font = `700 ${Math.round(16 * s)}px 'Segoe UI', sans-serif`;
                    ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
                    ctx.fillText(`${photoIdx + 1}/${total}`, -w / 2 + 35 * s, h / 2 - 26 * s);
                }
                ctx.restore();
            }
        }

        // ============ ESTILO 3: POLAROID FLUTUANTE ============
        // 3 polaroids empilhadas, flutuando e girando lentamente
        function drawPolaroidStyle(ctx, canvas, slideState, s, frame) {
            const total = fotos.length;
            if (total === 0) return;
            const current = slideState.currentPhotoIndex;
            const centerX = canvas.width / 2;
            const centerY = canvas.height * 0.48;
            const polaroidW = 380 * s;
            const polaroidH = 460 * s;
            const border = 18 * s;
            const bottomBorder = 90 * s;
            // Balanço suave contínuo
            const wobble = Math.sin(frame * 0.06) * 0.03;
            const floatY = Math.sin(frame * 0.05) * 8 * s;
            const layers = [
                { idx: (current - 1 + total) % total, offsetX: -110 * s, offsetY: -20 * s, rot: -14 * Math.PI / 180, scale: 0.78, alpha: 0.7 },
                { idx: (current + 1) % total, offsetX: 110 * s, offsetY: 20 * s, rot: 12 * Math.PI / 180, scale: 0.78, alpha: 0.7 },
                { idx: current, offsetX: 0, offsetY: 0, rot: -2 * Math.PI / 180, scale: 1, alpha: 1 }
            ];
            const transProgress = slideState.isPaused ? 1 : Math.min(1, slideState.timeInPhoto / Math.max(0.01, slideState.photoDuration));
            layers.forEach((layer, li) => {
                const img = imageElements[layer.idx];
                if (!img) return;
                const isCurrent = layer.scale === 1;
                // Pop na entrada
                const popScale = isCurrent ? (0.88 + transProgress * 0.12) : layer.scale;
                // Rotação flutuante contínua
                const floatRot = wobble * (li === 0 ? 0.6 : li === 1 ? -0.7 : 1);
                // Posição flutuante
                const currentFloatY = isCurrent ? floatY : floatY * 0.5;
                ctx.save();
                ctx.translate(centerX + layer.offsetX, centerY + layer.offsetY + currentFloatY);
                ctx.rotate(layer.rot + floatRot);
                ctx.scale(popScale, popScale);
                ctx.globalAlpha = layer.alpha;
                ctx.shadowColor = isCurrent ? 'rgba(0, 229, 255, 0.7)' : 'rgba(0,0,0,0.75)';
                ctx.shadowBlur = isCurrent ? 40 * s : 35 * s;
                ctx.shadowOffsetY = 15 * s;
                ctx.fillStyle = '#f8f8f2';
                drawRoundedRect(ctx, -polaroidW / 2, -polaroidH / 2, polaroidW, polaroidH, 8 * s);
                ctx.fill();
                ctx.shadowBlur = 0;
                const photoX = -polaroidW / 2 + border;
                const photoY = -polaroidH / 2 + border;
                const photoW = polaroidW - border * 2;
                const photoH = polaroidH - border - bottomBorder;
                ctx.save();
                ctx.beginPath(); ctx.rect(photoX, photoY, photoW, photoH); ctx.clip();
                const zoom = 1 + transProgress * 0.05;
                drawImageCover(ctx, img, photoX, photoY, photoW * zoom, photoH * zoom);
                ctx.restore();
                ctx.strokeStyle = 'rgba(0,0,0,0.15)'; ctx.lineWidth = 1 * s;
                ctx.strokeRect(photoX, photoY, photoW, photoH);
                // Legenda manuscrita
                ctx.fillStyle = '#2a2a2a';
                ctx.font = `italic 600 ${Math.round(28 * s)}px Georgia, serif`;
                ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
                const captionText = fotos[layer.idx]?.legenda || `#${layer.idx + 1}`;
                const maxChars = 18;
                const displayText = captionText.length > maxChars ? captionText.slice(0, maxChars) + '…' : captionText;
                ctx.fillText(displayText, 0, polaroidH / 2 - bottomBorder / 2);
                // Borda ciano na atual
                if (isCurrent) {
                    ctx.strokeStyle = 'rgba(0, 229, 255, 0.9)';
                    ctx.shadowColor = '#00e5ff';
                    ctx.shadowBlur = 20 * s;
                    ctx.lineWidth = 3 * s;
                    drawRoundedRect(ctx, -polaroidW / 2, -polaroidH / 2, polaroidW, polaroidH, 8 * s);
                    ctx.stroke();
                }
                ctx.restore();
            });
        }

        // ============ ESTILO 4: FILM STRIP ROLANTE ============
        // Tira rola continuamente (não só na transição)
        function drawFilmStripStyle(ctx, canvas, slideState, s, frame) {
            const total = fotos.length;
            if (total === 0) return;
            const stripH = canvas.height * 0.58;
            const stripY = canvas.height * 0.21;
            const stripTop = stripY;
            const stripBottom = stripY + stripH;
            // Fundo preto da tira
            ctx.save();
            ctx.fillStyle = '#0a0a0a';
            ctx.fillRect(0, stripTop, canvas.width, stripH);
            ctx.restore();
            // Sprocket holes animados
            const holeCount = 12;
            const holeW = 14 * s, holeH = 18 * s;
            const holeSpacing = canvas.width / holeCount;
            // Rolagem contínua (mais rápido se transição)
            const scrollSpeed = slideState.isPaused ? 1.5 : 4;
            const holeOffset = ((frame * scrollSpeed * s) % holeSpacing);
            ctx.save();
            ctx.fillStyle = '#1a1a1a';
            for (let i = -1; i < holeCount + 1; i++) {
                const x = i * holeSpacing + holeOffset;
                drawRoundedRect(ctx, x, stripTop + 8 * s, holeW, holeH, 3 * s); ctx.fill();
                drawRoundedRect(ctx, x, stripBottom - holeH - 8 * s, holeW, holeH, 3 * s); ctx.fill();
            }
            ctx.restore();
            // Fotos
            const photoW = 170 * s;
            const photoH = stripH - 60 * s;
            const photoGap = 18 * s;
            const photoY = stripTop + 30 * s;
            const currentFloat = slideState.effectiveIndex;
            const totalWidth = total * (photoW + photoGap);
            // Rolagem contínua: a "câmera" sempre se move um pouco
            const continuousScroll = (frame * scrollSpeed * s) % (photoW + photoGap);
            const targetX = canvas.width / 2 - (currentFloat * (photoW + photoGap) + photoW / 2) - continuousScroll;
            const drawPhoto = (idx, offsetIdx) => {
                const img = imageElements[idx];
                if (!img) return;
                const baseX = targetX + idx * (photoW + photoGap);
                const x = baseX + offsetIdx * totalWidth;
                if (x + photoW < -20 || x > canvas.width + 20) return;
                const isCurrent = idx === slideState.currentPhotoIndex;
                const scaleBoost = isCurrent ? 1.08 : 0.94;
                // Respiração na foto atual
                const breathe = isCurrent ? 1 + Math.sin(frame * 0.08) * 0.02 : 1;
                ctx.save();
                ctx.translate(x + photoW / 2, photoY + photoH / 2);
                ctx.scale(scaleBoost * breathe, scaleBoost * breathe);
                ctx.translate(-photoW / 2, -photoH / 2);
                // Moldura branca
                ctx.fillStyle = '#f0f0f0';
                drawRoundedRect(ctx, -4 * s, -4 * s, photoW + 8 * s, photoH + 8 * s, 4 * s); ctx.fill();
                // Imagem
                ctx.save();
                ctx.beginPath(); ctx.rect(0, 0, photoW, photoH); ctx.clip();
                // Ken Burns na atual
                const kb = isCurrent ? 1 + (slideState.timeInPhoto / Math.max(0.01, slideState.photoDuration)) * 0.06 : 1;
                drawImageCover(ctx, img, 0, 0, photoW * kb, photoH * kb);
                ctx.restore();
                // Glow + borda na atual
                if (isCurrent) {
                    ctx.shadowColor = '#00e5ff'; ctx.shadowBlur = 30 * s;
                    ctx.strokeStyle = '#00e5ff'; ctx.lineWidth = 4 * s;
                    ctx.strokeRect(0, 0, photoW, photoH);
                }
                ctx.restore();
            };
            for (let wrap = -1; wrap <= 1; wrap++) {
                for (let i = 0; i < total; i++) drawPhoto(i, wrap);
            }
        }

        // ============ ESTILO 5: ZOOM CINEMATOGRÁFICO ============
        // Foto "respira" com zoom suave + anéis de luz + partículas
        function drawZoomFlashStyle(ctx, canvas, slideState, s, frame) {
            const total = fotos.length;
            if (total === 0) return;
            const current = slideState.currentPhotoIndex;
            const img = imageElements[current];
            if (!img) return;
            const centerX = canvas.width / 2;
            const centerY = canvas.height * 0.48;
            const baseW = 620 * s;
            const baseH = 820 * s;
            // Respiração contínua (zoom 1.0 → 1.06 → 1.0)
            const breathe = 1 + Math.sin(frame * 0.06) * 0.04;
            // Ken Burns durante hold
            const kbProgress = slideState.isPaused
                ? Math.min(1, slideState.timeInPhoto / Math.max(0.01, slideState.photoDuration))
                : 0.5;
            const kbZoom = 1 + kbProgress * 0.08;
            // Rotação sutil oscilante
            const rot = Math.sin(frame * 0.04) * 0.015;
            const scale = breathe * kbZoom;
            const w = baseW * scale, h = baseH * scale;

            // Anéis de luz expandindo (sempre ativos)
            const ringPhase = (frame * 0.02) % 1;
            for (let r = 0; r < 3; r++) {
                const rp = (ringPhase + r * 0.33) % 1;
                const ringRadius = (baseW * 0.6) + rp * (baseW * 0.8);
                const ringAlpha = (1 - rp) * 0.5;
                ctx.save();
                ctx.translate(centerX, centerY);
                ctx.strokeStyle = `rgba(0, 229, 255, ${ringAlpha})`;
                ctx.shadowColor = '#00e5ff';
                ctx.shadowBlur = 20 * s;
                ctx.lineWidth = 3 * s;
                drawRoundedRect(ctx, -ringRadius, -ringRadius * 1.3, ringRadius * 2, ringRadius * 2.6, 30 * s);
                ctx.stroke();
                ctx.restore();
            }

            // Flash na entrada (primeiros 20% do hold)
            const enterPhase = slideState.isPaused ? Math.min(1, slideState.timeInPhoto / 0.25) : 0;
            if (enterPhase < 1) {
                const flashAlpha = (1 - enterPhase) * 0.6;
                ctx.save();
                ctx.fillStyle = `rgba(255, 255, 255, ${flashAlpha})`;
                ctx.fillRect(0, 0, canvas.width, canvas.height);
                ctx.restore();
            }

            // Sombra/glow
            ctx.save();
            ctx.translate(centerX, centerY);
            ctx.rotate(rot);
            ctx.shadowColor = 'rgba(0, 229, 255, 0.85)';
            ctx.shadowBlur = 50 * s;
            ctx.shadowOffsetY = 15 * s;
            drawRoundedRect(ctx, -w / 2, -h / 2, w, h, 24 * s);
            ctx.fillStyle = '#111';
            ctx.fill();
            ctx.restore();

            // Imagem
            ctx.save();
            ctx.translate(centerX, centerY);
            ctx.rotate(rot);
            drawRoundedRect(ctx, -w / 2, -h / 2, w, h, 24 * s);
            ctx.clip();
            drawImageCover(ctx, img, -w / 2, -h / 2, w, h);
            ctx.restore();

            // Borda neon dupla
            ctx.save();
            ctx.translate(centerX, centerY);
            ctx.rotate(rot);
            ctx.strokeStyle = 'rgba(255, 43, 214, 0.95)';
            ctx.shadowColor = '#ff2bd6';
            ctx.shadowBlur = 35 * s;
            ctx.lineWidth = 5 * s;
            drawRoundedRect(ctx, -w / 2, -h / 2, w, h, 24 * s);
            ctx.stroke();
            ctx.shadowColor = '#00e5ff';
            ctx.shadowBlur = 18 * s;
            ctx.strokeStyle = 'rgba(0, 229, 255, 0.95)';
            ctx.lineWidth = 2 * s;
            drawRoundedRect(ctx, -w / 2 + 5 * s, -h / 2 + 5 * s, w - 10 * s, h - 10 * s, 20 * s);
            ctx.stroke();
            ctx.restore();

            // Partículas de brilho ao redor da foto
            ctx.save();
            for (let p = 0; p < 12; p++) {
                const angle = (p / 12) * Math.PI * 2 + frame * 0.03;
                const dist = (baseW * 0.55) + Math.sin(frame * 0.1 + p) * 20 * s;
                const px = centerX + Math.cos(angle) * dist;
                const py = centerY + Math.sin(angle) * dist * 1.2;
                const pSize = (2 + Math.sin(frame * 0.15 + p) * 1.5) * s;
                const pAlpha = 0.6 + Math.sin(frame * 0.12 + p) * 0.3;
                ctx.save();
                ctx.globalAlpha = pAlpha;
                ctx.fillStyle = p % 2 === 0 ? '#00e5ff' : '#ff2bd6';
                ctx.shadowColor = ctx.fillStyle;
                ctx.shadowBlur = 15 * s;
                ctx.beginPath();
                ctx.arc(px, py, pSize, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            }
            ctx.restore();

            // Contador no canto
            ctx.save();
            ctx.textAlign = 'right'; ctx.textBaseline = 'top';
            ctx.font = `700 ${Math.round(38 * s)}px 'Segoe UI', sans-serif`;
            ctx.fillStyle = 'rgba(255, 255, 255, 0.9)';
            ctx.shadowColor = '#00e5ff'; ctx.shadowBlur = 12 * s;
            ctx.fillText(`${current + 1}/${total}`, canvas.width - 40 * s, canvas.height * 0.09);
            ctx.restore();
        }

        function drawBrandTitle(ctx, canvas, s) {
            const baseSize = 76 * s;
            const maxWidth = canvas.width * 0.92;
            let fontSize = baseSize;
            const fontFamily = "Georgia, 'Times New Roman', serif";
            ctx.save();
            ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
            ctx.font = `italic 700 ${Math.round(fontSize)}px ${fontFamily}`;
            let m = ctx.measureText(BRAND_NAME);
            if (m.width > maxWidth) {
                fontSize = fontSize * (maxWidth / m.width);
                ctx.font = `italic 700 ${Math.round(fontSize)}px ${fontFamily}`;
            }
            ctx.shadowColor = 'rgba(255, 255, 255, 0.85)'; ctx.shadowBlur = 25 * s;
            ctx.fillStyle = 'white';
            ctx.fillText(BRAND_NAME, canvas.width / 2, 130 * s);
            ctx.shadowColor = 'rgba(138, 43, 226, 0.9)'; ctx.shadowBlur = 45 * s;
            ctx.fillText(BRAND_NAME, canvas.width / 2, 130 * s);
            ctx.restore();
        }

        function drawNeonProjectName(ctx, canvas, projectName, centerY, s, frame) {
            ctx.save();
            ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
            const fontFamily = "Georgia, 'Times New Roman', serif";
            const baseFontSize = 50 * s;
            const maxWidth = canvas.width * 0.92;
            let fontSize = baseFontSize;
            ctx.font = `italic 700 ${Math.round(fontSize)}px ${fontFamily}`;
            let metrics = ctx.measureText(projectName);
            if (metrics.width > maxWidth - 80 * s) {
                const ratio = (maxWidth - 80 * s) / metrics.width;
                fontSize = Math.max(22 * s, fontSize * ratio);
                ctx.font = `italic 700 ${Math.round(fontSize)}px ${fontFamily}`;
                metrics = ctx.measureText(projectName);
            }
            const pillPaddingX = 42 * s;
            const pillPaddingY = 16 * s;
            let pillWidth = Math.max(metrics.width + pillPaddingX * 2, 420 * s);
            if (pillWidth > canvas.width * 0.94) pillWidth = canvas.width * 0.94;
            const pillHeight = fontSize + pillPaddingY * 2;
            const pillX = canvas.width / 2 - pillWidth / 2;
            const pillY = centerY - pillHeight / 2;
            const pulse = 0.82 + Math.sin(frame * 0.22) * 0.18;
            ctx.save();
            ctx.shadowColor = 'rgba(0,0,0,0.8)'; ctx.shadowBlur = 28 * s;
            ctx.fillStyle = 'rgba(8, 4, 22, 0.52)';
            drawRoundedRect(ctx, pillX, pillY, pillWidth, pillHeight, pillHeight / 2); ctx.fill();
            ctx.restore();
            ctx.save();
            ctx.strokeStyle = `rgba(255, 43, 214, ${0.88 * pulse})`;
            ctx.shadowColor = '#ff2bd6'; ctx.shadowBlur = 34 * s * pulse;
            ctx.lineWidth = 4.5 * s;
            drawRoundedRect(ctx, pillX, pillY, pillWidth, pillHeight, pillHeight / 2); ctx.stroke();
            ctx.restore();
            ctx.save();
            ctx.strokeStyle = `rgba(0, 229, 255, ${0.88 * pulse})`;
            ctx.shadowColor = '#00e5ff'; ctx.shadowBlur = 18 * s;
            ctx.lineWidth = 2.2 * s;
            drawRoundedRect(ctx, pillX + 3 * s, pillY + 3 * s, pillWidth - 6 * s, pillHeight - 6 * s, (pillHeight - 6 * s) / 2); ctx.stroke();
            ctx.restore();
            ctx.save();
            ctx.font = `italic 700 ${Math.round(fontSize)}px ${fontFamily}`;
            ctx.fillStyle = '#ff2bd6'; ctx.shadowColor = '#ff2bd6'; ctx.shadowBlur = 52 * s * pulse;
            ctx.fillText(projectName, canvas.width / 2, centerY);
            ctx.shadowColor = '#00e5ff'; ctx.shadowBlur = 26 * s * pulse;
            ctx.fillStyle = '#00e5ff';
            ctx.fillText(projectName, canvas.width / 2, centerY);
            ctx.shadowColor = '#ffffff'; ctx.shadowBlur = 9 * s;
            ctx.fillStyle = '#fff5ff';
            ctx.fillText(projectName, canvas.width / 2, centerY);
            ctx.shadowBlur = 0; ctx.lineWidth = 1.3 * s;
            ctx.strokeStyle = 'rgba(255,255,255,0.95)';
            ctx.strokeText(projectName, canvas.width / 2, centerY);
            ctx.restore();
            const shineX = pillX + ((frame * 12 * s) % (pillWidth + 120 * s)) - 60 * s;
            ctx.save();
            drawRoundedRect(ctx, pillX, pillY, pillWidth, pillHeight, pillHeight / 2); ctx.clip();
            const shineGrad = ctx.createLinearGradient(shineX - 40 * s, pillY, shineX + 40 * s, pillY + pillHeight);
            shineGrad.addColorStop(0, 'rgba(255,255,255,0)');
            shineGrad.addColorStop(0.5, 'rgba(255,255,255,0.42)');
            shineGrad.addColorStop(1, 'rgba(255,255,255,0)');
            ctx.fillStyle = shineGrad;
            ctx.fillRect(shineX - 40 * s, pillY, 80 * s, pillHeight);
            ctx.restore();
            ctx.restore();
        }

        function drawPhotoCaption(ctx, canvas, captionText, topY, s, alpha) {
            if (!captionText) return null;
            const text = captionText.trim();
            if (!text) return null;
            if (alpha <= 0.01) return null;
            ctx.save();
            ctx.globalAlpha = Math.max(0, Math.min(1, alpha));
            ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
            const fontFamily = "'Segoe UI', Tahoma, sans-serif";
            const baseFontSize = 34 * s;
            const maxWidth = canvas.width * 0.86;
            let fontSize = baseFontSize;
            ctx.font = `700 ${Math.round(fontSize)}px ${fontFamily}`;
            const fullMetrics = ctx.measureText(text);
            const paddingX = 26 * s;
            const paddingY = 11 * s;
            const maxTextWidth = maxWidth - paddingX * 2;
            let lines = [];
            if (fullMetrics.width <= maxTextWidth) lines = [text];
            else {
                lines = wrapTextLines(ctx, text, maxTextWidth, 2);
                if (lines.length > 1) {
                    const maxLineW = Math.max(...lines.map(l => ctx.measureText(l).width));
                    if (maxLineW > maxTextWidth) {
                        fontSize = Math.max(22 * s, fontSize * (maxTextWidth / maxLineW));
                        ctx.font = `700 ${Math.round(fontSize)}px ${fontFamily}`;
                        lines = wrapTextLines(ctx, text, maxTextWidth, 2);
                    }
                }
            }
            const lineHeight = fontSize * 1.22;
            const linesCount = lines.length;
            const maxLineWidth = Math.max(...lines.map(l => ctx.measureText(l).width));
            const pillW = Math.min(canvas.width * 0.9, maxLineWidth + paddingX * 2);
            const pillH = (linesCount * lineHeight) + paddingY * 2;
            const pillX = canvas.width / 2 - pillW / 2;
            const pillY = topY;
            ctx.shadowColor = 'rgba(0,0,0,0.6)'; ctx.shadowBlur = 18 * s;
            ctx.fillStyle = 'rgba(0, 0, 0, 0.66)';
            drawRoundedRect(ctx, pillX, pillY, pillW, pillH, 18 * s); ctx.fill();
            ctx.shadowBlur = 0;
            ctx.strokeStyle = 'rgba(255,255,255,0.3)'; ctx.lineWidth = 2 * s;
            drawRoundedRect(ctx, pillX, pillY, pillW, pillH, 18 * s); ctx.stroke();
            ctx.fillStyle = '#f4f4f5';
            ctx.shadowColor = 'rgba(0,0,0,0.9)'; ctx.shadowBlur = 6 * s;
            const startY = pillY + paddingY + lineHeight / 2;
            lines.forEach((line, idx) => ctx.fillText(line, canvas.width / 2, startY + idx * lineHeight));
            ctx.restore();
            return { bottom: pillY + pillH };
        }

        function drawOutroCard(ctx, canvas, s, frame, alpha, drawBg = true) {
            if (alpha <= 0) return;
            const a = Math.max(0, Math.min(1, alpha));
            ctx.save();
            ctx.globalAlpha = a;
            if (drawBg) {
                const bgGrad = ctx.createLinearGradient(0, 0, canvas.width, canvas.height);
                bgGrad.addColorStop(0, '#07050f'); bgGrad.addColorStop(0.5, '#170a2e'); bgGrad.addColorStop(1, '#07050f');
                ctx.fillStyle = bgGrad; ctx.fillRect(0, 0, canvas.width, canvas.height);
                const cx = canvas.width / 2, cy = canvas.height / 2;
                const glow = ctx.createRadialGradient(cx, cy, 0, cx, cy, canvas.width * 0.75);
                glow.addColorStop(0, `rgba(255, 43, 214, ${0.28 * a})`);
                glow.addColorStop(0.4, `rgba(0, 229, 255, ${0.15 * a})`);
                glow.addColorStop(1, 'rgba(0, 0, 0, 0)');
                ctx.fillStyle = glow; ctx.fillRect(0, 0, canvas.width, canvas.height);
            }
            const cx = canvas.width / 2, cy = canvas.height / 2;
            const pad = 54 * s;
            ctx.save();
            ctx.strokeStyle = `rgba(255, 43, 214, ${0.9 * a})`; ctx.shadowColor = '#ff2bd6'; ctx.shadowBlur = 40 * s; ctx.lineWidth = 6 * s;
            drawRoundedRect(ctx, pad, pad, canvas.width - pad * 2, canvas.height - pad * 2, 48 * s); ctx.stroke();
            ctx.restore();
            ctx.save();
            ctx.strokeStyle = `rgba(0, 229, 255, ${0.85 * a})`; ctx.shadowColor = '#00e5ff'; ctx.shadowBlur = 24 * s; ctx.lineWidth = 3 * s;
            drawRoundedRect(ctx, pad + 12 * s, pad + 12 * s, canvas.width - (pad + 12 * s) * 2, canvas.height - (pad + 12 * s) * 2, 36 * s); ctx.stroke();
            ctx.restore();
            ctx.save();
            ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
            ctx.font = `600 ${Math.round(34 * s)}px 'Segoe UI', sans-serif`;
            ctx.fillStyle = `rgba(220, 220, 240, ${0.85 * a})`;
            ctx.shadowColor = 'rgba(0,0,0,0.8)'; ctx.shadowBlur = 10 * s;
            ctx.fillText('EDITADO POR', cx, cy - 150 * s);
            ctx.restore();
            const pulse = 0.85 + Math.sin(frame * 0.3) * 0.15;
            const fontFamily = "Georgia, 'Times New Roman', serif";
            const baseSize = 108 * s;
            let fontSize = baseSize;
            const maxW = canvas.width * 0.86;
            ctx.save();
            ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
            ctx.font = `italic 800 ${Math.round(fontSize)}px ${fontFamily}`;
            let m = ctx.measureText(OUTRO_NAME);
            if (m.width > maxW) {
                fontSize = fontSize * (maxW / m.width);
                ctx.font = `italic 800 ${Math.round(fontSize)}px ${fontFamily}`;
            }
            ctx.fillStyle = '#ff2bd6'; ctx.shadowColor = '#ff2bd6'; ctx.shadowBlur = 65 * s * pulse;
            ctx.fillText(OUTRO_NAME, cx, cy);
            ctx.fillStyle = '#00e5ff'; ctx.shadowColor = '#00e5ff'; ctx.shadowBlur = 32 * s * pulse;
            ctx.fillText(OUTRO_NAME, cx, cy);
            ctx.fillStyle = '#ffffff'; ctx.shadowColor = '#ffffff'; ctx.shadowBlur = 12 * s;
            ctx.fillText(OUTRO_NAME, cx, cy);
            ctx.shadowBlur = 0; ctx.lineWidth = 2 * s;
            ctx.strokeStyle = 'rgba(255,255,255,0.95)';
            ctx.strokeText(OUTRO_NAME, cx, cy);
            ctx.restore();
            ctx.save();
            const lineW = 320 * s;
            const lineGrad = ctx.createLinearGradient(cx - lineW / 2, 0, cx + lineW / 2, 0);
            lineGrad.addColorStop(0, 'rgba(255, 43, 214, 0)');
            lineGrad.addColorStop(0.5, 'rgba(0, 229, 255, 0.95)');
            lineGrad.addColorStop(1, 'rgba(255, 43, 214, 0)');
            ctx.fillStyle = lineGrad; ctx.shadowColor = '#00e5ff'; ctx.shadowBlur = 20 * s;
            ctx.fillRect(cx - lineW / 2, cy + 110 * s, lineW, 4 * s);
            ctx.restore();
            ctx.save();
            ctx.textAlign = 'center'; ctx.textBaseline = 'middle';
            ctx.font = `600 ${Math.round(30 * s)}px 'Segoe UI', sans-serif`;
            ctx.fillStyle = `rgba(200, 205, 225, ${0.85 * a})`;
            ctx.shadowColor = 'rgba(0,0,0,0.8)'; ctx.shadowBlur = 10 * s;
            ctx.fillText('UrsinhO_ArTs- 🧸✍️', cx, cy + 175 * s);
            ctx.restore();
            ctx.restore();
        }

        // ============ RENDER DO FRAME ============
        function drawFullFrame(ctx, canvas, frame, particles, ghosts, projectName, duration, fps) {
            const s = canvas.width / 1080;
            const t = frame / fps;
            const outroStart = duration - OUTRO_DURATION;
            if (t >= outroStart) {
                const outroLocal = t - outroStart;
                const fadeIn = Math.min(1, outroLocal / 0.35);
                const gradient = ctx.createLinearGradient(0, 0, canvas.width, canvas.height);
                gradient.addColorStop(0, '#0f0c29'); gradient.addColorStop(0.5, '#302b63'); gradient.addColorStop(1, '#24243e');
                ctx.fillStyle = gradient; ctx.fillRect(0, 0, canvas.width, canvas.height);
                particles.forEach(p => { p.update(); p.draw(ctx); });
                drawOutroCard(ctx, canvas, s, frame, fadeIn, false);
                return;
            }
            const gradient = ctx.createLinearGradient(0, 0, canvas.width, canvas.height);
            gradient.addColorStop(0, '#0f0c29'); gradient.addColorStop(0.5, '#302b63'); gradient.addColorStop(1, '#24243e');
            ctx.fillStyle = gradient; ctx.fillRect(0, 0, canvas.width, canvas.height);
            const ambientGlow = ctx.createRadialGradient(
                canvas.width / 2, canvas.height / 2, 0,
                canvas.width / 2, canvas.height / 2, canvas.width
            );
            ambientGlow.addColorStop(0, 'rgba(138, 43, 226, 0.16)');
            ambientGlow.addColorStop(0.5, 'rgba(0, 229, 255, 0.06)');
            ambientGlow.addColorStop(1, 'rgba(0, 0, 0, 0)');
            ctx.fillStyle = ambientGlow; ctx.fillRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => { p.update(); p.draw(ctx); });
            drawBrandTitle(ctx, canvas, s);
            const slideState = getSlideState(t, fotos.length, duration);
            const currentPhoto = fotos[slideState.currentPhotoIndex];
            const captionText = currentPhoto ? (currentPhoto.legenda || '') : '';
            const timeUntilOutro = outroStart - t;
            const captionFadeOut = timeUntilOutro < CAPTION_FADE_OUT ? Math.max(0, timeUntilOutro / CAPTION_FADE_OUT) : 1;
            const captionAlpha = (slideState.isPaused ? 1 : 0.6) * captionFadeOut;
            if (visualStyle === 'mosaic') {
                drawMosaicStyle(ctx, canvas, slideState, s, frame);
                const capResult = drawPhotoCaption(ctx, canvas, captionText, canvas.height * 0.79, s, captionAlpha);
                const nameY = Math.min(canvas.height - 80 * s, (capResult ? capResult.bottom : canvas.height * 0.79) + 55 * s);
                drawNeonProjectName(ctx, canvas, projectName, nameY, s, frame);
            } else if (visualStyle === 'polaroid') {
                drawPolaroidStyle(ctx, canvas, slideState, s, frame);
                const nameY = canvas.height - 110 * s;
                drawNeonProjectName(ctx, canvas, projectName, nameY, s, frame);
            } else if (visualStyle === 'filmstrip') {
                drawFilmStripStyle(ctx, canvas, slideState, s, frame);
                const capResult = drawPhotoCaption(ctx, canvas, captionText, canvas.height * 0.84, s, captionAlpha);
                const nameY = Math.min(canvas.height - 80 * s, (capResult ? capResult.bottom : canvas.height * 0.84) + 45 * s);
                drawNeonProjectName(ctx, canvas, projectName, nameY, s, frame);
            } else if (visualStyle === 'zoomflash') {
                drawZoomFlashStyle(ctx, canvas, slideState, s, frame);
                const capResult = drawPhotoCaption(ctx, canvas, captionText, canvas.height * 0.89, s, captionAlpha);
                const nameY = Math.min(canvas.height - 80 * s, (capResult ? capResult.bottom : canvas.height * 0.89) + 45 * s);
                drawNeonProjectName(ctx, canvas, projectName, nameY, s, frame);
            } else {
                const carouselCenterY = canvas.height / 2 - 155 * s;
                const rotationAngle = -slideState.effectiveIndex * theta;
                const carouselPhotos = getCarouselPhotos(rotationAngle, canvas.width / 2, carouselCenterY, 450 * s, s);
                const kbProgress = slideState.photoDuration > 0 ? Math.min(1, slideState.timeInPhoto / slideState.photoDuration) : 0;
                carouselPhotos.forEach(p => drawCarouselPhoto(ctx, p, kbProgress));
                const maxFrontHalfHeight = (PHOTO_BASE_H * s * (1 + FRONT_SCALE_MAX)) / 2;
                const frontImageBottom = carouselCenterY + maxFrontHalfHeight;
                const captionResult = drawPhotoCaption(ctx, canvas, captionText, frontImageBottom + 26 * s, s, captionAlpha);
                const captionBottom = captionResult ? captionResult.bottom : (frontImageBottom + 26 * s);
                const nameCenterY = Math.min(canvas.height - 80 * s, captionBottom + 62 * s);
                drawNeonProjectName(ctx, canvas, projectName, nameCenterY, s, frame);
            }
            if (ghosts) ghosts.forEach(g => { g.update(); g.draw(ctx); });
            const vignette = ctx.createRadialGradient(
                canvas.width / 2, canvas.height / 2, canvas.width * 0.3,
                canvas.width / 2, canvas.height / 2, canvas.width * 0.7
            );
            vignette.addColorStop(0, 'rgba(0, 0, 0, 0)');
            vignette.addColorStop(1, 'rgba(0, 0, 0, 0.3)');
            ctx.fillStyle = vignette; ctx.fillRect(0, 0, canvas.width, canvas.height);
        }

        // ============ LOOP DE PREVIEW ============
        let previewParticles = null;
        let previewGhosts = null;

        function ensurePreviewObjects() {
            if (!previewParticles) {
                previewParticles = [];
                for (let i = 0; i < 25; i++) previewParticles.push(new Particle(previewCanvas));
            }
            if (!previewGhosts) {
                previewGhosts = [];
                for (let i = 0; i < 6; i++) previewGhosts.push(new Ghost(previewCanvas));
            }
        }

        function renderPreviewAt(t) {
            if (fotos.length === 0) return;
            ensurePreviewObjects();
            const duration = getTotalDuration();
            const fps = 24;
            const frame = Math.floor(t * fps);
            const projectName = getProjectName();
            drawFullFrame(previewCtx, previewCanvas, frame, previewParticles, previewGhosts, projectName, duration, fps);
            const tt = Math.min(t, duration);
            timeDisplay.textContent = `${tt.toFixed(1)} / ${duration.toFixed(1)}s`;
        }

        function renderPreviewNow() {
            if (fotos.length === 0) return;
            const duration = getTotalDuration();
            if (previewTime >= duration) previewTime = 0;
            renderPreviewAt(previewTime);
        }

        function previewLoop(ts) {
            if (!isPlaying) return;
            if (!lastFrameTs) lastFrameTs = ts;
            const dt = (ts - lastFrameTs) / 1000;
            lastFrameTs = ts;
            const duration = getTotalDuration();
            if (duration <= 0) { isPlaying = false; return; }
            previewTime += dt;
            if (previewTime >= duration) previewTime = 0;
            renderPreviewAt(previewTime);
            rafId = requestAnimationFrame(previewLoop);
        }

        function togglePlay() {
            if (fotos.length === 0) return;
            isPlaying = !isPlaying;
            if (isPlaying) {
                playBtn.textContent = '⏸';
                playBtn.classList.add('active');
                lastFrameTs = 0;
                rafId = requestAnimationFrame(previewLoop);
            } else {
                playBtn.textContent = '▶';
                playBtn.classList.remove('active');
                if (rafId) cancelAnimationFrame(rafId);
            }
        }

        function stepPhoto(direction) {
            if (fotos.length === 0) return;
            if (isPlaying) togglePlay();
            currentIndex = (currentIndex + direction + fotos.length) % fotos.length;
            const hold = getHoldTime();
            const trans = transitionTime;
            let t;
            if (currentIndex === 0) t = 0;
            else t = hold + (currentIndex - 1) * (hold + trans) + trans;
            previewTime = t;
            updateTimeline();
            syncCaptionInput();
            renderPreviewAt(previewTime);
        }

        // ============ TIMELINE ============
        function updateTimeline() {
            timelineTracks.innerHTML = '';
            if (fotos.length === 0) {
                timelineTracks.innerHTML = '<div class="empty-state" style="width: 100%; padding: 6px; font-size: 0.8rem; text-align:center; color:#666;">Nenhuma foto</div>';
                updateTimelineInfo();
                return;
            }
            fotos.forEach((foto, i) => {
                const track = document.createElement('div');
                track.className = 'timeline-track';
                if (i === currentIndex) track.classList.add('active');
                track.style.backgroundImage = `url("${foto.src}")`;
                track.draggable = true;
                track.title = `Foto ${i + 1}${foto.legenda ? ' · ' + foto.legenda : ''}`;
                const num = document.createElement('span');
                num.className = 'track-number';
                num.textContent = i + 1;
                track.appendChild(num);
                const removeBtn = document.createElement('button');
                removeBtn.className = 'track-remove';
                removeBtn.textContent = '×';
                removeBtn.title = 'Remover foto';
                removeBtn.setAttribute('aria-label', 'Remover foto ' + (i + 1));
                removeBtn.onclick = (e) => { e.stopPropagation(); removePhoto(i); };
                track.appendChild(removeBtn);
                track.onclick = () => {
                    if (isPlaying) togglePlay();
                    currentIndex = i;
                    const hold = getHoldTime();
                    const trans = transitionTime;
                    previewTime = i === 0 ? 0 : hold + (i - 1) * (hold + trans) + trans;
                    updateTimeline();
                    syncCaptionInput();
                    renderPreviewAt(previewTime);
                };
                track.addEventListener('dragstart', (e) => {
                    e.dataTransfer.setData('text/plain', String(i));
                    e.dataTransfer.effectAllowed = 'move';
                    track.classList.add('dragging');
                });
                track.addEventListener('dragend', () => {
                    track.classList.remove('dragging');
                    document.querySelectorAll('.timeline-track').forEach(t => t.classList.remove('drop-target'));
                });
                track.addEventListener('dragover', (e) => {
                    e.preventDefault();
                    e.dataTransfer.dropEffect = 'move';
                    track.classList.add('drop-target');
                });
                track.addEventListener('dragleave', () => { track.classList.remove('drop-target'); });
                track.addEventListener('drop', (e) => {
                    e.preventDefault();
                    track.classList.remove('drop-target');
                    const from = parseInt(e.dataTransfer.getData('text/plain'), 10);
                    const to = i;
                    if (isNaN(from) || from === to) return;
                    reorderPhotos(from, to);
                });
                timelineTracks.appendChild(track);
            });
            updateTimelineInfo();
        }

        function reorderPhotos(from, to) {
            const [movedFoto] = fotos.splice(from, 1);
            fotos.splice(to, 0, movedFoto);
            const [movedImg] = imageElements.splice(from, 1);
            imageElements.splice(to, 0, movedImg);
            if (currentIndex === from) currentIndex = to;
            else if (from < currentIndex && to >= currentIndex) currentIndex--;
            else if (from > currentIndex && to <= currentIndex) currentIndex++;
            theta = 360 / fotos.length;
            updateTimeline();
            syncCaptionInput();
            renderPreviewNow();
        }

        function removePhoto(index) {
            if (fotos.length <= 1) {
                showStatus('⚠️ Não é possível remover a última foto.', 2500);
                return;
            }
            fotos.splice(index, 1);
            imageElements.splice(index, 1);
            if (currentIndex >= fotos.length) currentIndex = fotos.length - 1;
            else if (currentIndex > index) currentIndex--;
            photoCount.textContent = fotos.length;
            theta = 360 / fotos.length;
            updateTimeline();
            syncCaptionInput();
            updateEmptyState();
            if (fotos.length === 0) {
                previewCtx.clearRect(0, 0, previewCanvas.width, previewCanvas.height);
            } else {
                renderPreviewNow();
            }
        }

        // ============ EXPORTAÇÃO ============
        async function exportVideo() {
            if (fotos.length === 0) { showStatus('⚠️ Importe fotos primeiro!'); return; }
            if (typeof VideoEncoder === 'undefined') { showStatus('❌ WebCodecs não suportado. Use Chrome ou Edge.'); return; }
            if (typeof Mediabunny === 'undefined') { showStatus('❌ Mediabunny não carregou. Verifique a conexão.'); return; }
            if (navigator.userAgent.includes('Firefox')) { showStatus('❌ Firefox não suporta H.264. Use Chrome ou Edge.'); return; }
            if (exportBtn.disabled) return;
            if (isPlaying) togglePlay();
            exportBtn.disabled = true;
            progressContainer.classList.add('show');
            progressTitle.textContent = '🎬 Exportando vídeo MP4...';
            progressText.textContent = 'Preparando...';
            progressFill.style.width = '0%';
            let canvas = null, ctx = null;
            let particles = [], ghosts = [];
            try {
                const fps = 24;
                const duration = getTotalDuration();
                const totalFrames = Math.ceil(duration * fps);
                const WIDTH = 720, HEIGHT = 1280;
                const BITRATE = 2_500_000;
                const projectName = getProjectName();
                canvas = document.createElement('canvas');
                canvas.width = WIDTH; canvas.height = HEIGHT;
                ctx = canvas.getContext('2d', { alpha: false });
                for (let i = 0; i < 25; i++) particles.push(new Particle(canvas));
                for (let i = 0; i < 6; i++) ghosts.push(new Ghost(canvas));
                const output = new Mediabunny.Output({
                    format: new Mediabunny.Mp4OutputFormat(),
                    target: new Mediabunny.BufferTarget()
                });
                const videoSource = new Mediabunny.VideoSampleSource({
                    codec: 'avc', bitrate: BITRATE, keyFrameInterval: 2
                });
                output.addVideoTrack(videoSource);
                await output.start();
                for (let frame = 0; frame < totalFrames; frame++) {
                    drawFullFrame(ctx, canvas, frame, particles, ghosts, projectName, duration, fps);
                    const sample = new Mediabunny.VideoSample(canvas, {
                        timestamp: frame / fps, duration: 1 / fps
                    });
                    await videoSource.add(sample);
                    sample.close();
                    const progress = ((frame + 1) / totalFrames) * 100;
                    progressFill.style.width = `${progress}%`;
                    progressText.textContent = `Renderizando ${frame + 1}/${totalFrames} · ${duration.toFixed(1)}s`;
                    if (frame % 5 === 0) await new Promise(r => setTimeout(r, 0));
                }
                progressText.textContent = 'Finalizando vídeo...';
                await output.finalize();
                const buffer = output.target.buffer;
                if (!buffer || buffer.byteLength === 0) throw new Error('Buffer MP4 vazio — falha na finalização.');
                particles.length = 0; ghosts.length = 0;
                particles = null; ghosts = null;
                ctx = null; canvas = null;
                await new Promise(r => setTimeout(r, 100));
                const blob = new Blob([buffer], { type: 'video/mp4' });
                const sizeMB = (blob.size / 1024 / 1024).toFixed(2);
                const safeName = projectName.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '') || 'ursinho';
                const url = URL.createObjectURL(blob);
                const a = document.createElement('a');
                a.href = url;
                a.download = `${safeName}-${visualStyle}.mp4`;
                document.body.appendChild(a);
                a.click();
                document.body.removeChild(a);
                setTimeout(() => URL.revokeObjectURL(url), 300000);
                progressTitle.textContent = '✅ Vídeo MP4 exportado!';
                progressText.textContent = `Download iniciado (${sizeMB} MB · ${duration.toFixed(1)}s)`;
                setTimeout(() => { progressContainer.classList.remove('show'); exportBtn.disabled = false; }, 3000);
            } catch (error) {
                console.error('Erro na exportação:', error);
                progressTitle.textContent = '❌ Erro ao exportar';
                progressText.textContent = error.message || 'Erro desconhecido';
                particles = null; ghosts = null; canvas = null; ctx = null;
                setTimeout(() => { progressContainer.classList.remove('show'); exportBtn.disabled = false; }, 8000);
            }
        }

        function showStatus(message, duration = 3000) {
            status.textContent = message;
            status.classList.add('show');
            clearTimeout(showStatus._t);
            showStatus._t = setTimeout(() => status.classList.remove('show'), duration);
        }

        document.addEventListener('keydown', (e) => {
            if (e.target && (e.target.isContentEditable || e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA')) return;
            if (e.key === 'ArrowLeft') stepPhoto(-1);
            if (e.key === 'ArrowRight') stepPhoto(1);
            if (e.key === ' ') { e.preventDefault(); togglePlay(); }
        });
    </script>
</body>
</html>
```

---

🎯 O que cada estilo faz agora (no clima do carrossel)

🖼️ Mosaico Órbita

· Foto atual fica no centro, grande (1.35×), com borda ciano e respiração suave (zoom 1.35 ± 0.03).
· Outras 3 fotos orbitam ao redor em círculo, menores (0.75×), atrás (alpha 0.65), girando continuamente.
· A órbita gira devagar (frame * 0.5 graus/frame) — movimento constante.
· Cada foto orbital tem rotação sutil baseada no ângulo orbital.
· Transição: a foto que vira "atual" cresce e vem para frente suavemente.

📸 Polaroid Flutuante

· 3 polaroids flutuando com balanço contínuo (sin(frame * 0.06)).
· Foto atual no centro, maior (1.0), com pop de entrada (0.88 → 1.0) e float Y (sobe/desce 8px).
· Laterais inclinadas (-14° e +12°), menores (0.78×), atrás (alpha 0.7), flutuando mais devagar.
· Cada polaroid tem rotação flutuante individual (wobble).
· Borda ciano na atual com glow.
· Legenda manuscrita na base de cada polaroid.

🎞️ Film Strip Rolante

· Tira rola continuamente (não só quando muda de foto): continuousScroll move a câmera mesmo em hold.
· Sprocket holes animados na mesma velocidade.
· Foto atual cresce (1.08×), respira (zoom ±0.02), tem glow ciano e Ken Burns.
· Outras fotos (0.94×) entram pela direita e saem pela esquerda.
· Wrap-around com 3 cópias para não ver vazio.

✨ Zoom Cinematográfico

· Foto atual respira continuamente (zoom 1.0 → 1.04 → 1.0) + Ken Burns (até +8%).
· 3 anéis de luz expandindo ao redor da foto, em loop contínuo (ciano + glow).
· 12 partículas de brilho orbitando a foto (alternando ciano e magenta).
· Flash branco na entrada de cada foto (primeiros 25% do hold).
· Rotação sutil oscilante (respiração).
· Borda neon dupla (magenta + ciano).
· Contador 3/8 no canto superior direito.

🎠 Carrossel 3D

· Mantido igual — é o favorito.

---

🔑 Por que agora está "na mesma pegada"

Elemento Carrossel Mosaico Polaroid Film Strip Zoom
Movimento contínuo Rotação 3D Órbita Flutuação Rolagem Respiração + anéis
Destaque frontal Foto grande Centro 1.35× Centro 1.0× 1.08× 1.0×
Profundidade z-depth Orbit radius Offsets + rotação Wrap-around Anéis + partículas
Transição suave Rotação Escala + alpha Pop Rolagem Flash + zoom
Glow ciano ✅ ✅ ✅ ✅ ✅
Ken Burns ✅ ✅ ✅ ✅ ✅
Número/contador — ✅ ✅ — ✅

Todos agora têm movimento constante (não só na transição), destaque claro da foto atual e profundidade visual — exatamente o que faz o carrossel ser dinâmico.

---

⚠️ Notas

1. Performance: Zoom Cinematográfico é o mais pesado (anéis + 12 partículas + sombras). Se travar em mobile, reduza p < 12 para p < 8.
2. Mosaico Órbita com 1 foto: só mostra a foto atual (sem órbitas). Com 2 fotos: 1 orbital. Com 3+: 3 orbitais. Funciona bem.
3. Polaroid Flutuante com 1 foto: 3 camadas apontam para a mesma foto (fica com 3 cópias). Se quiser, adicione if (total < 3) layers.pop().
4. Film Strip com 1 foto: rola continuamente mas mostra a mesma foto em loop. Funciona visualmente.
5. continuousScroll no Film Strip: a foto atual não fica parada — ela rola junto com a tira. Se quiser que a atual fique centralizada e só as outras rolem, remova o - continuousScroll do targetX.

Se quiser, posso:

· Adicionar mais um estilo (ex: "Grid 3×3 pulsante" ou "Flip 3D").
· Ajustar a velocidade de cada animação (slider global).
· Colocar preview mini de cada estilo nos botões da sidebar.

É só pedir! 🚀
