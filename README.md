# Teletrompter
um Teleprompter Web simples. Esta é a melhor opção porque funciona em qualquer computador, tablet ou telemóvel apenas abrindo um ficheiro no navegador, sem precisar de instalar nada.

<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <title>Teleprompter Business - Pro Control</title>
    <style>
        :root { --primary: #3498db; --success: #2ecc71; --danger: #e74c3c; --dark: #2c3e50; --accent: #f39c12; --export: #9b59b6; }
        body { font-family: 'Segoe UI', sans-serif; background: #f0f2f5; margin: 0; display: flex; flex-direction: column; height: 100vh; }
        
        /* Toolbar */
        .toolbar { background: var(--dark); color: white; padding: 10px 20px; display: flex; justify-content: space-between; align-items: center; }
        .toolbar-btns { display: flex; gap: 8px; }
        .toolbar button { background: #455a64; color: white; border: none; padding: 6px 10px; cursor: pointer; border-radius: 4px; }

        /* Setup Layout */
        #setup { display: flex; flex: 1; overflow: hidden; padding: 15px; gap: 15px; }
        .column { display: flex; flex-direction: column; background: white; border-radius: 8px; padding: 15px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
        .editor-side { flex: 2; }
        .laudas-side { flex: 1; overflow-y: auto; background: #fafafa; }

        .time-estimate { background: var(--accent); color: white; padding: 10px; border-radius: 5px; margin-bottom: 10px; text-align: center; font-weight: bold; }
        textarea { width: 100%; flex: 1; border: 1px solid #ddd; padding: 15px; font-size: 18px; resize: none; border-radius: 5px; line-height: 1.5; }
        
        /* Laudas Cards */
        .lauda-card { background: #fff; border: 1px solid #ddd; margin-bottom: 8px; padding: 10px; border-radius: 6px; cursor: pointer; }
        .lauda-card.active { border-left: 5px solid var(--primary); background: #f0f7ff; }

        /* Botões */
        button { cursor: pointer; border: none; border-radius: 4px; padding: 8px 12px; font-weight: bold; }
        .btn-play { background: var(--success); color: white; padding: 15px 30px; font-size: 1.1rem; width: 100%; margin-top: 10px; }

        /* PROMPTER SCREEN */
        #prompter-screen { 
            display: none; position: fixed; top:0; left:0; width: 100%; height: 100%; 
            background: black; color: white; overflow-y: scroll; scrollbar-width: none; z-index: 1000; 
        }
        #text-content { padding: 45vh 15% 50vh 15%; font-size: 60px; text-align: center; line-height: 1.6; white-space: pre-wrap; }

        /* On-Screen Controls (HUD) */
        #hud {
            position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%);
            display: flex; gap: 15px; background: rgba(255,255,255,0.1); padding: 15px;
            border-radius: 50px; backdrop-filter: blur(5px); transition: opacity 0.3s; opacity: 0.3;
        }
        #hud:hover { opacity: 1; }
        .hud-btn { background: white; color: black; width: 50px; height: 50px; border-radius: 50%; display: flex; align-items: center; justify-content: center; font-size: 20px; }
        .speed-badge { color: white; align-self: center; font-family: monospace; }
    </style>
</head>
<body>

<div class="toolbar">
    <div style="font-weight: bold;">🎥 PROMPTER MASTER V4</div>
    <div class="toolbar-btns">
        <button onclick="saveToBrowser()">💾 Guardar</button>
        <button onclick="exportToFile()" style="background:var(--export)">📤 Exportar</button>
        <button onclick="document.getElementById('importInput').click()" style="background:#16a085">📥 Importar</button>
        <input type="file" id="importInput" style="display:none" onchange="importFromFile(event)">
    </div>
</div>

<div id="setup">
    <div class="column editor-side">
        <div class="time-estimate">⏱️ Duração: <span id="totalTime">0:00</span> | <small>Use Setas e Espaço no Prompter</small></div>
        <input type="text" id="laudaTitle" placeholder="Título" style="padding:10px; margin-bottom:10px;">
        <textarea id="laudaText"></textarea>
        <div style="background:#eee; padding:15px; margin-top:10px; border-radius:8px;">
            Velocidade Inicial: <input type="range" id="speed" min="0" max="15" value="5" oninput="calculateTime()">
            Fonte: <input type="number" id="fSize" value="70" style="width:50px">px
            <button class="btn-play" onclick="startPrompter()">INICIAR PROMPTER (ENTER)</button>
        </div>
    </div>
    <div class="column laudas-side" id="laudasList"></div>
</div>

<div id="prompter-screen">
    <div id="text-content"></div>
    
    <div id="hud">
        <div class="hud-btn" onclick="adjustSpeed(-1)">-</div>
        <div class="speed-badge">V: <span id="currentSpeedDisplay">5</span></div>
        <div class="hud-btn" onclick="adjustSpeed(1)">+</div>
        <div class="hud-btn" onclick="togglePause()" id="pauseBtn">⏸</div>
        <div class="hud-btn" onclick="stopPrompter()" style="background:var(--danger); color:white;">✕</div>
    </div>
</div>

<script>
    let laudas = JSON.parse(localStorage.getItem('meuTeleprompterData')) || [{ title: "Introdução", text: "Escreva aqui..." }];
    let currentIndex = 0;
    let scrollInterval;
    let isPaused = false;
    let currentSpeed = 5;

    function renderLaudas() {
        const list = document.getElementById('laudasList');
        list.innerHTML = '<h2>Laudas</h2><button onclick="addNewLauda()" class="btn-add" style="background:var(--primary); color:white; width:100%; padding:10px; margin-bottom:10px;">+ NOVA LAUDA</button>';
        laudas.forEach((l, index) => {
            const card = document.createElement('div');
            card.className = `lauda-card ${index === currentIndex ? 'active' : ''}`;
            card.innerHTML = `<div onclick="selectLauda(${index})"><strong>${index+1}. ${l.title}</strong></div>`;
            list.appendChild(card);
        });
        document.getElementById('laudaTitle').value = laudas[currentIndex].title;
        document.getElementById('laudaText').value = laudas[currentIndex].text;
    }

    // Atalhos de Teclado
    document.addEventListener('keydown', (e) => {
        if (document.getElementById('prompter-screen').style.display === 'block') {
            if (e.code === 'Space') { e.preventDefault(); togglePause(); }
            if (e.key === 'ArrowUp') { e.preventDefault(); adjustSpeed(1); }
            if (e.key === 'ArrowDown') { e.preventDefault(); adjustSpeed(-1); }
            if (e.key === 'ArrowRight') { document.getElementById('prompter-screen').scrollTop += 100; }
            if (e.key === 'ArrowLeft') { document.getElementById('prompter-screen').scrollTop -= 100; }
            if (e.key === 'Escape') stopPrompter();
        } else {
            if (e.key === 'Enter' && e.ctrlKey) startPrompter();
        }
    });

    function adjustSpeed(delta) {
        currentSpeed = Math.max(0, Math.min(20, parseInt(currentSpeed) + delta));
        document.getElementById('currentSpeedDisplay').innerText = currentSpeed;
        document.getElementById('speed').value = currentSpeed; // Sincroniza com o setup
        if (!isPaused) startScrolling();
    }

    function togglePause() {
        isPaused = !isPaused;
        document.getElementById('pauseBtn').innerText = isPaused ? '▶' : '⏸';
        if (isPaused) clearInterval(scrollInterval);
        else startScrolling();
    }

    function startScrolling() {
        clearInterval(scrollInterval);
        if (currentSpeed === 0) return;
        scrollInterval = setInterval(() => {
            document.getElementById('prompter-screen').scrollTop += 1;
        }, 100 / currentSpeed);
    }

    function startPrompter() {
        const screen = document.getElementById('prompter-screen');
        currentSpeed = document.getElementById('speed').value;
        document.getElementById('currentSpeedDisplay').innerText = currentSpeed;
        document.getElementById('text-content').innerText = laudas.map(l => l.text).join("\n\n • • • \n\n");
        document.getElementById('text-content').style.fontSize = document.getElementById('fSize').value + "px";
        
        screen.style.display = 'block';
        isPaused = false;
        startScrolling();
    }

    function stopPrompter() {
        clearInterval(scrollInterval);
        document.getElementById('prompter-screen').style.display = 'none';
    }

    // Funções Base (Reaproveitadas)
    function calculateTime() {
        const words = laudas.map(l => l.text).join(" ").trim().split(/\s+/).length;
        const speed = document.getElementById('speed').value;
        const totalSec = (words / (80 + speed * 12)) * 60;
        document.getElementById('totalTime').innerText = `${Math.floor(totalSec/60)}m ${Math.floor(totalSec%60)}s`;
    }

    document.getElementById('laudaText').addEventListener('input', (e) => { laudas[currentIndex].text = e.target.value; calculateTime(); });
    document.getElementById('laudaTitle').addEventListener('input', (e) => { laudas[currentIndex].title = e.target.value; renderLaudas(); });
    function addNewLauda() { laudas.push({ title: "Nova", text: "" }); currentIndex = laudas.length - 1; renderLaudas(); }
    function selectLauda(i) { currentIndex = i; renderLaudas(); }
    function saveToBrowser() { localStorage.setItem('meuTeleprompterData', JSON.stringify(laudas)); alert("Guardado!"); }
    
    renderLaudas();
    calculateTime();
</script>
</body>
</html>
