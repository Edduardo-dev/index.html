# Teletrompter
um Teleprompter Web simples. Esta é a melhor opção porque funciona em qualquer computador, tablet ou telemóvel apenas abrindo um ficheiro no navegador, sem precisar de instalar nada.

<!DOCTYPE html>
<html lang="pt">
<head>
    <meta charset="UTF-8">
    <title>Teleprompter Business Pro - Edição Master</title>
    <style>
        :root { --primary: #3498db; --success: #2ecc71; --danger: #e74c3c; --dark: #2c3e50; --accent: #f39c12; --export: #9b59b6; }
        body { font-family: 'Segoe UI', sans-serif; background: #f0f2f5; margin: 0; display: flex; flex-direction: column; height: 100vh; }
        
        .toolbar { background: var(--dark); color: white; padding: 10px 20px; display: flex; justify-content: space-between; align-items: center; }
        .toolbar-btns { display: flex; gap: 10px; }
        .toolbar button { background: #455a64; color: white; border: 1px solid #546e7a; padding: 6px 12px; cursor: pointer; border-radius: 4px; }
        .btn-export { background: var(--export) !important; border-color: #8e44ad !important; }

        #setup { display: flex; flex: 1; overflow: hidden; padding: 15px; gap: 15px; }
        .column { display: flex; flex-direction: column; background: white; border-radius: 8px; padding: 15px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
        .editor-side { flex: 2; }
        .laudas-side { flex: 1; overflow-y: auto; background: #fafafa; }

        .time-estimate { background: var(--accent); color: white; padding: 10px; border-radius: 5px; margin-bottom: 10px; text-align: center; font-weight: bold; font-size: 1.1rem; }

        h2 { margin-top: 0; font-size: 1.2rem; color: var(--dark); border-bottom: 2px solid #eee; padding-bottom: 8px; }
        textarea { width: 100%; flex: 1; border: 1px solid #ddd; padding: 15px; font-size: 18px; resize: none; border-radius: 5px; line-height: 1.5; outline-color: var(--primary); }
        
        .lauda-card { background: #fff; border: 1px solid #ddd; margin-bottom: 8px; padding: 10px; border-radius: 6px; cursor: pointer; transition: background 0.2s; }
        .lauda-card:hover { background: #f9f9f9; }
        .lauda-card.active { border-left: 5px solid var(--primary); background: #f0f7ff; }
        .lauda-controls { display: flex; gap: 5px; margin-top: 8px; }

        button { cursor: pointer; border: none; border-radius: 4px; padding: 6px 12px; font-weight: 500; transition: 0.2s; }
        .btn-add { background: var(--primary); color: white; width: 100%; margin-bottom: 15px; padding: 10px; }
        .btn-play { background: var(--success); color: white; padding: 15px 30px; font-size: 1.1rem; }
        .btn-danger { background: var(--danger); color: white; }
        button:hover { opacity: 0.9; }

        #prompter-screen { display: none; position: fixed; top:0; left:0; width: 100%; height: 100%; background: black; color: white; overflow-y: scroll; scrollbar-width: none; z-index: 1000; }
        #text-content { padding: 45vh 15% 50vh 15%; font-size: 60px; text-align: center; line-height: 1.6; }
    </style>
</head>
<body>

<div class="toolbar">
    <div style="font-weight: bold;">🚀 TELEPROMPTER BUSINESS MASTER</div>
    <div class="toolbar-btns">
        <button onclick="saveToBrowser()">💾 Guardar</button>
        <button onclick="exportToFile()" class="btn-export">📥 Exportar .txt</button>
        <button onclick="clearStorage()" class="btn-danger">🗑️ Limpar</button>
    </div>
</div>

<div id="setup">
    <div class="column editor-side">
        <div class="time-estimate">
            ⏱️ Duração Prevista: <span id="totalTime">0:00</span>
        </div>
        <input type="text" id="laudaTitle" placeholder="Nome da Lauda (ex: Intro)" style="margin-bottom:10px; padding: 12px; font-size: 1.1rem; border: 1px solid #ddd; border-radius: 5px;">
        <textarea id="laudaText" placeholder="O seu roteiro profissional começa aqui..."></textarea>
        
        <div style="margin-top: 15px; display: flex; justify-content: space-between; align-items: center; background: #f8f9fa; padding: 15px; border-radius: 8px; border: 1px solid #eee;">
            <div>
                Velocidade: <input type="range" id="speed" min="1" max="15" value="5" oninput="calculateTime()">
                Tamanho: <input type="number" id="fSize" value="70" style="width:55px; padding: 5px;" oninput="calculateTime()"> px
            </div>
            <button class="btn-play" onclick="startPrompter()">INICIAR PROMPTER ▶</button>
        </div>
    </div>

    <div class="column laudas-side">
        <h2>Roteiro / Laudas</h2>
        <button class="btn-add" onclick="addNewLauda()">+ ADICIONAR NOVA ETAPA</button>
        <div id="laudasList"></div>
    </div>
</div>

<div id="prompter-screen" onclick="stopPrompter()">
    <div id="text-content"></div>
</div>

<script>
    let laudas = JSON.parse(localStorage.getItem('meuTeleprompterData')) || [
        { title: "Introdução", text: "Escreva aqui o seu texto inicial..." }
    ];
    let currentIndex = 0;
    let scrollInterval;

    renderLaudas();
    calculateTime();

    function renderLaudas() {
        const list = document.getElementById('laudasList');
        list.innerHTML = '';
        laudas.forEach((l, index) => {
            const card = document.createElement('div');
            card.className = `lauda-card ${index === currentIndex ? 'active' : ''}`;
            card.innerHTML = `
                <div onclick="selectLauda(${index})"><strong>${index + 1}. ${l.title}</strong></div>
                <div class="lauda-controls">
                    <button onclick="move(${index}, -1)">↑</button>
                    <button onclick="move(${index}, 1)">↓</button>
                    <button class="btn-danger" onclick="removeLauda(${index})">Eliminar</button>
                </div>
            `;
            list.appendChild(card);
        });
        document.getElementById('laudaTitle').value = laudas[currentIndex].title;
        document.getElementById('laudaText').value = laudas[currentIndex].text;
    }

    function calculateTime() {
        const allText = laudas.map(l => l.text).join(" ");
        const wordCount = allText.trim().split(/\s+/).filter(w => w.length > 0).length;
        const speedFactor = document.getElementById('speed').value;
        const wordsPerMinute = 80 + (speedFactor * 12); 
        
        const totalMinutes = wordCount / wordsPerMinute;
        const minutes = Math.floor(totalMinutes);
        const seconds = Math.floor((totalMinutes - minutes) * 60);
        
        document.getElementById('totalTime').innerText = `${minutes}m ${seconds.toString().padStart(2, '0')}s`;
    }

    document.getElementById('laudaText').addEventListener('input', (e) => {
        laudas[currentIndex].text = e.target.value;
        calculateTime();
    });

    document.getElementById('laudaTitle').addEventListener('input', (e) => {
        laudas[currentIndex].title = e.target.value;
        renderLaudas();
    });

    function addNewLauda() {
        laudas.push({ title: "Nova Etapa", text: "" });
        currentIndex = laudas.length - 1;
        renderLaudas();
        calculateTime();
    }

    function selectLauda(index) {
        currentIndex = index;
        renderLaudas();
    }

    function removeLauda(index) {
        if(laudas.length > 1 && confirm("Eliminar esta etapa do roteiro?")) {
            laudas.splice(index, 1);
            currentIndex = 0;
            renderLaudas();
            calculateTime();
        }
    }

    function move(index, direction) {
        const newPos = index + direction;
        if(newPos >= 0 && newPos < laudas.length) {
            [laudas[index], laudas[newPos]] = [laudas[newPos], laudas[index]];
            currentIndex = newPos;
            renderLaudas();
        }
    }

    // --- FUNCIONALIDADES DE FICHEIRO ---

    function saveToBrowser() {
        localStorage.setItem('meuTeleprompterData', JSON.stringify(laudas));
        alert("Roteiro guardado no navegador!");
    }

    function exportToFile() {
        let content = "ROTEIRO COMPLETO\n";
        content += "=================\n\n";
        
        laudas.forEach((l, i) => {
            content += `LAUDA ${i+1}: ${l.title.toUpperCase()}\n`;
            content += `${l.text}\n`;
            content += `-----------------\n\n`;
        });

        const blob = new Blob([content], { type: "text/plain" });
        const url = URL.createObjectURL(blob);
        const link = document.createElement("a");
        link.href = url;
        link.download = "meu_roteiro_teleprompter.txt";
        link.click();
        URL.revokeObjectURL(url);
    }

    function clearStorage() {
        if(confirm("ATENÇÃO: Isto apagará todo o roteiro. Deseja continuar?")) {
            localStorage.removeItem('meuTeleprompterData');
            location.reload();
        }
    }

    function startPrompter() {
        const fullText = laudas.map(l => l.text).join("\n\n • • • \n\n");
        const screen = document.getElementById('prompter-screen');
        const content = document.getElementById('text-content');
        
        content.innerText = fullText;
        content.style.fontSize = document.getElementById('fSize').value + "px";
        screen.style.display = 'block';

        const speedValue = document.getElementById('speed').value;
        scrollInterval = setInterval(() => {
            screen.scrollTop += 1;
        }, 100 / speedValue);
    }

    function stopPrompter() {
        clearInterval(scrollInterval);
        document.getElementById('prompter-screen').style.display = 'none';
    }

    document.addEventListener('keydown', (e) => {
        if (e.key === "Escape") stopPrompter();
    });
</script>

</body>
</html>
