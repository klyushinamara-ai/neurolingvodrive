<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>NeuroLab Bot Edition</title>
    <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
    <style>
        :root { --tg-theme-bg-color: #f4f7f9; --tg-theme-button-color: #3498db; --tg-theme-text-color: #333; }
        body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif; background: var(--tg-theme-bg-color); color: var(--tg-theme-text-color); margin: 0; padding: 15px; display: flex; justify-content: center; }
        .container { background: #fff; width: 100%; max-width: 500px; padding: 20px; border-radius: 15px; box-shadow: 0 4px 20px rgba(0,0,0,0.1); text-align: center; }
        
        .progress-bar { width: 100%; height: 4px; background: #eee; border-radius: 2px; margin-bottom: 15px; }
        .progress-fill { height: 100%; background: var(--tg-theme-button-color); width: 0%; transition: 0.3s; }

        .btn { background: var(--tg-theme-button-color); color: white; border: none; padding: 12px 20px; border-radius: 10px; cursor: pointer; font-size: 1rem; width: 100%; margin: 5px 0; }
        
        #stage-area { min-height: 300px; display: flex; flex-direction: column; justify-content: center; align-items: center; }
        
        /* Таблица Шульте адаптивная */
        .grid-5 { display: grid; grid-template-columns: repeat(5, 1fr); gap: 5px; width: 100%; }
        .cell { aspect-ratio: 1; display: flex; align-items: center; justify-content: center; background: #f8f9fa; border: 1px solid #ddd; border-radius: 8px; font-size: 1.2rem; font-weight: bold; }
        
        #canvas-container { border: 2px dashed #ccc; border-radius: 10px; background: #fff; width: 100%; }
        canvas { touch-action: none; width: 100%; height: auto; }
        
        input { padding: 12px; font-size: 1.1rem; border: 1px solid #ddd; border-radius: 8px; width: 90%; margin: 10px 0; }
        .hidden { display: none; }
        .report-card { text-align: left; background: #f9f9f9; padding: 15px; border-radius: 8px; font-size: 0.9rem; margin-top: 15px; }
    </style>
</head>
<body>

<div class="container">
    <div class="progress-bar"><div id="progress" class="progress-fill"></div></div>
    
    <div id="screen-intro">
        <h1>NeuroLab Mobile</h1>
        <p>Комплексный нейро-тест</p>
        <button class="btn" onclick="startTest()">Начать тест</button>
    </div>

    <div id="screen-test" class="hidden">
        <h3 id="st-title"></h3>
        <div id="stage-area"></div>
        <div id="st-controls"></div>
    </div>

    <div id="screen-results" class="hidden">
        <h2>Результаты</h2>
        <canvas id="radarChart"></canvas>
        <div id="report-content" class="report-card"></div>
        <button class="btn" onclick="location.reload()">Пройти еще раз</button>
    </div>
</div>

<script>
let currentStep = 0;
let results = { attention: 0, memory: 0, logic: 0, spatial: 0, verbal: 0, creative: 0 };

const stages = [
    { id: 'schulte', title: 'Внимание', desc: '1-25 по порядку' },
    { id: 'luria', title: 'Память (Слова)', desc: 'Запомните список' },
    { id: 'digits', title: 'Рабочая память', desc: 'Цифры задом наперед' },
    { id: 'anagram', title: 'Логика', desc: 'Сложите слово: Е К О Р Т' },
    { id: 'torrance', title: 'Креативность', desc: 'Дорисуйте линию' }
];

function startTest() {
    document.getElementById('screen-intro').classList.add('hidden');
    document.getElementById('screen-test').classList.remove('hidden');
    renderStage();
}

function renderStage() {
    const stage = stages[currentStep];
    if (!stage) { finishTest(); return; }
    
    document.getElementById('progress').style.width = (currentStep / stages.length * 100) + '%';
    document.getElementById('st-title').innerText = stage.title;
    
    const area = document.getElementById('stage-area');
    const ctrl = document.getElementById('st-controls');
    area.innerHTML = ''; ctrl.innerHTML = '';

    if (stage.id === 'schulte') {
        let n = 1, s = Date.now();
        let nums = Array.from({length:25}, (_,i)=>i+1).sort(()=>Math.random()-0.5);
        area.innerHTML = `<div class="grid-5"></div>`;
        nums.forEach(v => {
            const c = document.createElement('div'); c.className='cell'; c.innerText=v;
            c.onclick = () => { if(v===n){ c.style.background='#d4edda'; n++; if(n>25){ results.attention = Math.max(20, 100-(Date.now()-s)/1000); next(); } } };
            area.firstChild.appendChild(c);
        });
    } else if (stage.id === 'luria') {
        const w = ['ДОМ', 'ЛЕС', 'ОКНО', 'КОТ', 'РЫБА'];
        let idx = 0;
        const t = setInterval(() => {
            area.innerHTML = `<h1>${w[idx]}</h1>`; idx++;
            if(idx > w.length){ clearInterval(t); area.innerHTML=`<input type="text" id="ans" placeholder="Слова через пробел">`; ctrl.innerHTML=`<button class="btn" onclick="checkL()">ОК</button>`; }
        }, 1200);
        window.checkL = () => { let u = document.getElementById('ans').value.toUpperCase(); results.memory += (w.filter(x=>u.includes(x)).length/5)*50; next(); };
    } else if (stage.id === 'digits') {
        let d = [4,8,2,9]; let idx = 0;
        const t = setInterval(() => { area.innerHTML=`<h1>${d[idx]}</h1>`; idx++; if(idx>d.length){ clearInterval(t); area.innerHTML=`<input type="number" id="ans">`; ctrl.innerHTML=`<button class="btn" onclick="checkD()">ОК</button>`; } }, 1000);
        window.checkD = () => { results.memory += (document.getElementById('ans').value == d.reverse().join('')) ? 50 : 0; next(); };
    } else if (stage.id === 'anagram') {
        area.innerHTML = `<h2>Е К О Р Т</h2><input type="text" id="ans">`;
        ctrl.innerHTML = `<button class="btn" onclick="checkA()">Проверить</button>`;
        window.checkA = () => { results.logic = (document.getElementById('ans').value.toUpperCase()==='КОРЕТ'||document.getElementById('ans').value.toUpperCase()==='КРОЕТ')?100:20; next(); };
    } else if (stage.id === 'torrance') {
        area.innerHTML = `<div id="canvas-container"><canvas id="torCanvas" width="300" height="200"></canvas></div>`;
        ctrl.innerHTML = `<button class="btn" onclick="next()">Завершить</button>`;
        initCanvas(); results.creative = 100;
    }
}

function next() { currentStep++; renderStage(); }

function initCanvas() {
    const cvs = document.getElementById('torCanvas'); const ctx = cvs.getContext('2d');
    ctx.lineWidth = 3; ctx.beginPath(); ctx.moveTo(50, 100); ctx.bezierCurveTo(100, 20, 200, 180, 250, 100); ctx.stroke();
    let dr = false;
    const getCoords = (e) => {
        const r = cvs.getBoundingClientRect();
        const clientX = e.touches ? e.touches[0].clientX : e.clientX;
        const clientY = e.touches ? e.touches[0].clientY : e.clientY;
        return [clientX - r.left, clientY - r.top];
    };
    const start = (e) => { dr = true; ctx.beginPath(); const [x,y] = getCoords(e); ctx.moveTo(x,y); };
    const move = (e) => { if(!dr) return; const [x,y] = getCoords(e); ctx.lineTo(x,y); ctx.stroke(); };
    cvs.onmousedown = start; cvs.onmousemove = move; window.onmouseup = () => dr = false;
    cvs.ontouchstart = start; cvs.ontouchmove = move; cvs.ontouchend = () => dr = false;
}

function finishTest() {
    document.getElementById('screen-test').classList.add('hidden');
    document.getElementById('screen-results').classList.remove('hidden');
    
    new Chart(document.getElementById('radarChart'), {
        type: 'radar',
        data: {
            labels: ['Внимание', 'Память', 'Логика', 'Креатив'],
            datasets: [{ data: [results.attention, results.memory, results.logic, results.creative], backgroundColor: 'rgba(52, 152, 219, 0.2)', borderColor: '#3498db' }]
        },
        options: { scales: { r: { min: 0, max: 100 } } }
    });
    
    document.getElementById('report-content').innerHTML = `
        <strong>Внимание:</strong> ${results.attention > 60 ? 'Норма' : 'Требует тренировки'}<br>
        <strong>Память:</strong> ${results.memory > 60 ? 'Отлично' : 'Рекомендуем мнемотехники'}
    `;
}
</script>
</body>
</html>
