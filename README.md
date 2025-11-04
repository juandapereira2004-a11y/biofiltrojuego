<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Aventura del Biofiltro</title>
  <style>
    body {
      margin: 0;
      background: #87CEEB;
      display: flex;
      justify-content: center;
      align-items: center;
      height: 100vh;
      font-family: Arial, sans-serif;
      overflow: hidden;
    }
    canvas {
      background: #cce6ff;
      border: 3px solid #333;
      box-shadow: 0 10px 30px rgba(0,0,0,0.3);
      max-width: 100%;
      height: auto;
      touch-action: none;
    }
    #shop, #final {
      display: none;
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      background: white;
      padding: 30px;
      border-radius: 15px;
      box-shadow: 0 10px 40px rgba(0,0,0,0.4);
      max-width: 700px;
      max-height: 85vh;
      overflow-y: auto;
      z-index: 20;
    }
    h1 { color: #2c7a2c; text-align: center; }
    .product {
      background: #f0f8f0;
      padding: 20px;
      border-radius: 10px;
      margin: 15px 0;
      border: 3px solid #2c7a2c;
      cursor: pointer;
    }
    .product:hover { transform: scale(1.02); border-color: #1a4d1a; }
    .product.selected { background: #d4edda; border-color: #00AA00; }
    .btn {
      background: #4CAF50;
      color: white;
      padding: 12px 25px;
      border: none;
      border-radius: 5px;
      cursor: pointer;
      font-size: 18px;
      margin: 20px auto;
      display: block;
      font-weight: bold;
    }
    .btn:disabled { background: #ccc; cursor: not-allowed; }
    .coins {
      text-align: center;
      font-size: 28px;
      font-weight: bold;
      color: #FFD700;
      background: #2c7a2c;
      padding: 15px;
      border-radius: 10px;
      margin: 20px 0;
    }

    /* Controles táctiles (solo visibles en pantallas pequeñas) */
    #controls {
      display: none;
      position: fixed;
      bottom: 14px;
      left: 0;
      right: 0;
      justify-content: space-around;
      align-items: center;
      z-index: 30;
      pointer-events: none;
    }
    .ctrl-wrap {
      pointer-events: auto;
    }
    .ctrl-btn {
      background: rgba(44, 122, 44, 0.88);
      color: white;
      border: none;
      border-radius: 50%;
      width: 68px;
      height: 68px;
      font-size: 28px;
      font-weight: bold;
      box-shadow: 0 5px 10px rgba(0,0,0,0.3);
      touch-action: manipulation;
    }
    @media (max-width: 900px) {
      #controls { display:flex; }
    }
  </style>
</head>
<body>
  <canvas id="c" width="1200" height="600"></canvas>

  <!-- Controles táctiles (solo en pantallas pequeñas) -->
  <div id="controls">
    <div class="ctrl-wrap"><button class="ctrl-btn" id="left">⬅️</button></div>
    <div class="ctrl-wrap"><button class="ctrl-btn" id="jump">⏫</button></div>
    <div class="ctrl-wrap"><button class="ctrl-btn" id="right">➡️</button></div>
  </div>

  <!-- Tienda -->
  <div id="shop">
    <h1>🏪 Tienda de Biofiltros 🐄</h1>
    <div class="coins">💰 Tienes: <span id="sc">0</span> Monedas</div>

    <div class="product" id="p1" onclick="selectProduct(1)">
      <h2>🥉 Biofiltro Básico - 5 Monedas</h2>
      <p><b>Granjas pequeñas (hasta 50 animales)</b></p>
      <ul><li>Reduce olores 70%</li><li>Vida útil: 2-3 años</li></ul>
      <div style="font-size:24px;font-weight:bold;color:#2c7a2c">💰 5 Monedas</div>
    </div>

    <div class="product" id="p2" onclick="selectProduct(2)">
      <h2>🥈 Biofiltro Intermedio - 10 Monedas</h2>
      <p><b>Granjas medianas (50-200 animales)</b></p>
      <ul><li>Reduce olores 85%</li><li>Sistema automático</li><li>Vida útil: 4-5 años</li></ul>
      <div style="font-size:24px;font-weight:bold;color:#2c7a2c">💰 10 Monedas</div>
    </div>

    <div class="product" id="p3" onclick="selectProduct(3)">
      <h2>🥇 Biofiltro Premium - 15 Monedas</h2>
      <p><b>Granjas grandes (200+ animales)</b></p>
      <ul><li>Reduce olores 95%</li><li>Monitoreo en tiempo real</li><li>Vida útil: 6-8 años</li><li>¡Garantía extendida!</li></ul>
      <div style="font-size:24px;font-weight:bold;color:#2c7a2c">💰 15 Monedas</div>
    </div>

    <button class="btn" id="buy" onclick="buy()" disabled>Comprar Biofiltro</button>
  </div>

  <!-- Final -->
  <div id="final">
    <h1>🎉 ¡Felicitaciones por tu compra! 🎉</h1>
    <div id="info"></div>

    <h2>📊 Comparación de Biofiltros</h2>
    <table style="width:100%;border-collapse:collapse;margin:20px 0">
      <tr style="background:#2c7a2c;color:white">
        <th style="padding:10px;border:1px solid #ddd">Característica</th>
        <th style="padding:10px;border:1px solid #ddd">🥉 Básico</th>
        <th style="padding:10px;border:1px solid #ddd">🥈 Intermedio</th>
        <th style="padding:10px;border:1px solid #ddd">🥇 Premium</th>
      </tr>
      <tr>
        <td style="padding:10px;border:1px solid #ddd"><b>Precio</b></td>
        <td style="padding:10px;border:1px solid #ddd;text-align:center">💰 5</td>
        <td style="padding:10px;border:1px solid #ddd;text-align:center">💰 10</td>
        <td style="padding:10px;border:1px solid #ddd;text-align:center">💰 15</td>
      </tr>
      <tr style="background:#f9f9f9">
        <td style="padding:10px;border:1px solid #ddd"><b>Tamaño de granja</b></td>
        <td style="padding:10px;border:1px solid #ddd">Hasta 50 animales</td>
        <td style="padding:10px;border:1px solid #ddd">50-200 animales</td>
        <td style="padding:10px;border:1px solid #ddd">200+ animales</td>
      </tr>
      <tr>
        <td style="padding:10px;border:1px solid #ddd"><b>Capacidad</b></td>
        <td style="padding:10px;border:1px solid #ddd">500 m³/h</td>
        <td style="padding:10px;border:1px solid #ddd">1,500 m³/h</td>
        <td style="padding:10px;border:1px solid #ddd">3,000 m³/h</td>
      </tr>
      <tr style="background:#f9f9f9">
        <td style="padding:10px;border:1px solid #ddd"><b>Reducción de olores</b></td>
        <td style="padding:10px;border:1px solid #ddd">70%</td>
        <td style="padding:10px;border:1px solid #ddd">85%</td>
        <td style="padding:10px;border:1px solid #ddd">95%</td>
      </tr>
      <tr>
        <td style="padding:10px;border:1px solid #ddd"><b>Medio filtrante</b></td>
        <td style="padding:10px;border:1px solid #ddd">Turba básica</td>
        <td style="padding:10px;border:1px solid #ddd">Turba + compost + madera</td>
        <td style="padding:10px;border:1px solid #ddd">Sistema multicapa profesional</td>
      </tr>
      <tr style="background:#f9f9f9">
        <td style="padding:10px;border:1px solid #ddd"><b>Automatización</b></td>
        <td style="padding:10px;border:1px solid #ddd">❌ Manual</td>
        <td style="padding:10px;border:1px solid #ddd">✅ Humidificación automática</td>
        <td style="padding:10px;border:1px solid #ddd">✅✅ Total + sensores</td>
      </tr>
      <tr>
        <td style="padding:10px;border:1px solid #ddd"><b>Mantenimiento</b></td>
        <td style="padding:10px;border:1px solid #ddd">Cada 6 meses</td>
        <td style="padding:10px;border:1px solid #ddd">Cada 8 meses</td>
        <td style="padding:10px;border:1px solid #ddd">Cada 12 meses</td>
      </tr>
      <tr style="background:#f9f9f9">
        <td style="padding:10px;border:1px solid #ddd"><b>Vida útil</b></td>
        <td style="padding:10px;border:1px solid #ddd">2-3 años</td>
        <td style="padding:10px;border:1px solid #ddd">4-5 años</td>
        <td style="padding:10px;border:1px solid #ddd">6-8 años</td>
      </tr>
      <tr>
        <td style="padding:10px;border:1px solid #ddd"><b>Garantía</b></td>
        <td style="padding:10px;border:1px solid #ddd">❌ No</td>
        <td style="padding:10px;border:1px solid #ddd">✅ Básica (1 año)</td>
        <td style="padding:10px;border:1px solid #ddd">✅✅ Extendida (3 años)</td>
      </tr>
    </table>

    <h2>🔬 Cómo funciona tu biofiltro:</h2>
    <p><b>1. Captura:</b> Extrae aire contaminado de establos con ventiladores<br>
    <b>2. Humidificación:</b> Sistema de rociadores mantiene condiciones óptimas<br>
    <b>3. Biofiltración:</b> Microorganismos descomponen NH₃ y H₂S<br>
    <b>4. Salida:</b> Aire limpio sin olores nocivos</p>

    <button class="btn" onclick="location.reload()">🎮 Jugar de nuevo</button>
  </div>

<script>
  const cv = document.getElementById('c');
  const ctx = cv.getContext('2d');

  // Estado del juego (idéntico al original)
  let lvl = 1, tc = 0, sel = 0;
  let p = { x:50, y:500, w:40, h:60, vx:0, vy:0, g:0 };
  let lv = 7, lc = 0, act = 1, inv = 0, it = 0;
  let plat = [], coins = [], enem = [], cloud = [], bull = [], fire = [], flg = {}, k = {};

  // Ajuste responsivo (escala el canvas manteniendo 1200x600 "virtual")
  function resizeCanvas(){
    const scale = Math.min(window.innerWidth / 1200, window.innerHeight / 600);
    cv.style.transform = `scale(${scale})`;
    cv.style.transformOrigin = 'top center';
  }
  window.addEventListener('resize', resizeCanvas);
  resizeCanvas();

  // Teclado
  document.addEventListener('keydown', e => { k[e.code] = 1; if (e.code === "Space") e.preventDefault(); });
  document.addEventListener('keyup', e => { k[e.code] = 0; });

  // Controles táctiles (solo visibles en pantallas pequeñas via CSS)
  function pressKey(code, state){ k[code] = state; }
  const leftBtn = document.getElementById('left');
  const rightBtn = document.getElementById('right');
  const jumpBtn = document.getElementById('jump');

  // touchstart / touchend para mobile
  [leftBtn, rightBtn, jumpBtn].forEach(btn => {
    if(!btn) return;
    btn.addEventListener('touchstart', e => { e.preventDefault(); btn.classList.add('active'); });
    btn.addEventListener('touchend', e => { e.preventDefault(); btn.classList.remove('active'); });
  });

  leftBtn.addEventListener('touchstart', ()=> pressKey('ArrowLeft',1));
  leftBtn.addEventListener('touchend', ()=> pressKey('ArrowLeft',0));
  rightBtn.addEventListener('touchstart', ()=> pressKey('ArrowRight',1));
  rightBtn.addEventListener('touchend', ()=> pressKey('ArrowRight',0));
  jumpBtn.addEventListener('touchstart', ()=> pressKey('Space',1));
  jumpBtn.addEventListener('touchend', ()=> pressKey('Space',0));

  // Inicializar niveles (idéntico)
  function initLvl(n){
    if(n===1){
      plat=[{x:0,y:570,w:1200,h:30},{x:150,y:500,w:120,h:20},{x:320,y:450,w:100,h:20},{x:480,y:400,w:120,h:20},{x:650,y:350,w:100,h:20},{x:800,y:300,w:120,h:20},{x:970,y:250,w:100,h:20}];
      coins=[{x:180,y:460,w:25,h:25,c:0},{x:350,y:410,w:25,h:25,c:0},{x:510,y:360,w:25,h:25,c:0},{x:680,y:310,w:25,h:25,c:0},{x:830,y:260,w:25,h:25,c:0}];
      enem=[{x:400,y:520,w:50,h:50,d:1,s:0,r:[300,500],a:1},{x:700,y:520,w:50,h:50,d:1,s:80,r:[600,850],a:1}];
      cloud=[]; flg={x:1100,y:210,w:50,h:80};
    } else if(n===2){
      plat=[{x:0,y:570,w:1200,h:30},{x:100,y:480,w:100,h:20},{x:250,y:420,w:100,h:20},{x:400,y:360,w:100,h:20},{x:550,y:300,w:100,h:20},{x:700,y:240,w:100,h:20},{x:850,y:180,w:100,h:20},{x:1000,y:120,w:100,h:20}];
      coins=[{x:130,y:440,w:25,h:25,c:0},{x:280,y:380,w:25,h:25,c:0},{x:430,y:320,w:25,h:25,c:0},{x:580,y:260,w:25,h:25,c:0},{x:730,y:200,w:25,h:25,c:0}];
      enem=[]; cloud=[{x:300,y:150,w:80,h:50,s:0},{x:600,y:100,w:80,h:50,s:60},{x:900,y:50,w:80,h:50,s:120}];
      flg={x:1050,y:80,w:50,h:80};
    } else {
      plat=[{x:0,y:570,w:1200,h:30},{x:150,y:500,w:100,h:20},{x:300,y:450,w:100,h:20},{x:450,y:400,w:100,h:20},{x:600,y:350,w:100,h:20},{x:750,y:300,w:100,h:20},{x:400,y:250,w:100,h:20},{x:900,y:200,w:100,h:20}];
      coins=[{x:180,y:460,w:25,h:25,c:0},{x:330,y:410,w:25,h:25,c:0},{x:480,y:360,w:25,h:25,c:0},{x:630,y:310,w:25,h:25,c:0},{x:780,y:260,w:25,h:25,c:0}];
      enem=[{x:500,y:520,w:50,h:50,d:1,s:0,r:[400,700],a:1}];
      cloud=[{x:400,y:120,w:80,h:50,s:0},{x:750,y:80,w:80,h:50,s:80}];
      flg={x:1050,y:160,w:50,h:80};
    }
    bull=[]; fire=[];
  }

  // Dibujados (idénticos)
  function drawP(){
    if(inv && Math.floor(it/10)%2===0) ctx.globalAlpha = 0.5;
    ctx.fillStyle = "#4169E1"; ctx.fillRect(p.x+10, p.y+15, 20, 30);
    ctx.fillStyle = "#FFD700"; ctx.beginPath(); ctx.arc(p.x+20, p.y+10, 10, 0, Math.PI*2); ctx.fill();
    ctx.fillStyle = "#4169E1"; ctx.fillRect(p.x+12, p.y+45, 6, 15); ctx.fillRect(p.x+22, p.y+45, 6, 15);
    ctx.globalAlpha = 1;
  }
  function drawE(e){
    ctx.fillStyle = "#8B0000"; ctx.beginPath(); ctx.arc(e.x+25, e.y+25, 20, 0, Math.PI*2); ctx.fill();
    ctx.strokeStyle = "#8B0000"; ctx.lineWidth = 3;
    for(let i=0;i<4;i++){
      ctx.beginPath(); ctx.moveTo(e.x+10, e.y+15+i*8); ctx.lineTo(e.x, e.y+10+i*10); ctx.stroke();
      ctx.beginPath(); ctx.moveTo(e.x+40, e.y+15+i*8); ctx.lineTo(e.x+50, e.y+10+i*10); ctx.stroke();
    }
    ctx.fillStyle="#FF0000"; ctx.beginPath(); ctx.arc(e.x+20, e.y+20, 3, 0, Math.PI*2); ctx.arc(e.x+30, e.y+20, 3, 0, Math.PI*2); ctx.fill();
  }
  function drawC(c){
    ctx.fillStyle="#555"; ctx.beginPath();
    ctx.arc(c.x+20, c.y+25, 20, 0, Math.PI*2); ctx.arc(c.x+40, c.y+25, 22, 0, Math.PI*2); ctx.arc(c.x+60, c.y+25, 20, 0, Math.PI*2); ctx.fill();
    ctx.fillStyle="#FF0"; ctx.beginPath(); ctx.arc(c.x+30, c.y+20, 2, 0, Math.PI*2); ctx.arc(c.x+50, c.y+20, 2, 0, Math.PI*2); ctx.fill();
  }
  function drawCoin(c){
    ctx.fillStyle="#FFD700"; ctx.beginPath(); ctx.arc(c.x+12, c.y+12, 12, 0, Math.PI*2); ctx.fill();
    ctx.fillStyle="#FFA500"; ctx.beginPath(); ctx.arc(c.x+12, c.y+12, 8, 0, Math.PI*2); ctx.fill();
    ctx.fillStyle="#FFD700"; ctx.font="bold 14px Arial"; ctx.textAlign="center"; ctx.fillText("$", c.x+12, c.y+17);
  }
  function drawF(){
    ctx.fillStyle="#654321"; ctx.fillRect(flg.x+5, flg.y, 5, 80);
    ctx.fillStyle = lc>=5 ? "#0F0" : "#F44";
    ctx.beginPath(); ctx.moveTo(flg.x+10, flg.y); ctx.lineTo(flg.x+45, flg.y+15); ctx.lineTo(flg.x+10, flg.y+30); ctx.closePath(); ctx.fill();
    ctx.fillStyle="#FFD700"; ctx.font="bold 16px Arial"; ctx.textAlign="center"; ctx.fillText("★", flg.x+25, flg.y+20);
  }

  function reset(){ p.x = 50; p.y = 500; p.vx = 0; p.vy = 0; inv = 1; it = 90; }

  // Lógica (con disparos de enemigos, colisiones, fire desde nubes, etc.)
  function upd(){
    if(!act) return;
    if(k.ArrowRight || k.KeyD) p.vx = 6; else if(k.ArrowLeft || k.KeyA) p.vx = -6; else p.vx = 0;
    if((k.Space || k.ArrowUp || k.KeyW) && p.g){ p.vy = -13; p.g = 0; }
    p.vy += 0.6; p.x += p.vx; p.y += p.vy;
    if(p.x < 0) p.x = 0; if(p.x + p.w > 1200) p.x = 1200 - p.w;
    p.g = 0;
    plat.forEach(pl => {
      if(p.x < pl.x + pl.w && p.x + p.w > pl.x && p.y + p.h < pl.y + pl.h && p.y + p.h + p.vy >= pl.y){
        p.y = pl.y - p.h; p.vy = 0; p.g = 1;
      }
    });
    if(inv){ it--; if(it <= 0) inv = 0; }
    if(p.y > 600){ lv--; reset(); }

    // monedas
    coins.forEach(c => {
      if(!c.c && p.x < c.x + c.w && p.x + p.w > c.x && p.y < c.y + c.h && p.y + p.h > c.y){
        c.c = 1; lc++; tc++;
      }
    });

    // enemigos
    enem.forEach(e => {
      if(!e.a) return;
      e.x += e.d * 1.5;
      if(e.x < e.r[0] || e.x > e.r[1]) e.d *= -1;

      // disparo enemigo tipo "bull" (proyectil hacia jugador)
      if(e.s <= 0){
        let dx = p.x - e.x, dy = p.y - e.y;
        let d = Math.sqrt(dx*dx + dy*dy) || 1;
        bull.push({ x: e.x+25, y: e.y+25, vx: (dx/d)*3.5, vy: (dy/d)*3.5, w: 10, h: 10 });
        e.s = 150;
      } else e.s--;

      // colisión enemigo con jugador (pisar para matar)
      if(p.x < e.x + e.w && p.x + p.w > e.x && p.y < e.y + e.h && p.y + p.h > e.y){
        if(p.vy > 0 && p.y + p.h - p.vy < e.y + 20){
          e.a = 0; p.vy = -10;
        } else if(!inv){ lv--; reset(); }
      }
    });

    // nubes generan fuego
    cloud.forEach(c => {
      if(c.s <= 0){ fire.push({ x: c.x+40, y: c.y+50, vy: 4, w: 20, h: 20 }); c.s = 100; } else c.s--;
    });

    // bull (proyectiles) movimiento y colisión
    for(let i=bull.length-1;i>=0;i--){
      let b = bull[i];
      b.x += b.vx; b.y += b.vy;
      if(b.x < 0 || b.x > 1200 || b.y < 0 || b.y > 600){ bull.splice(i,1); continue; }
      if(p.x < b.x + b.w && p.x + p.w > b.x && p.y < b.y + b.h && p.y + p.h > b.y && !inv){
        lv--; bull.splice(i,1); reset();
      }
    }

    // fuego desde nubes
    for(let i=fire.length-1;i>=0;i--){
      let f = fire[i];
      f.y += f.vy;
      if(f.y > 600){ fire.splice(i,1); continue; }
      if(p.x < f.x + f.w && p.x + p.w > f.x && p.y < f.y + f.h && p.y + p.h > f.y && !inv){
        lv--; fire.splice(i,1); reset();
      }
    }

    if(lv <= 0){ act = 0; setTimeout(()=>{ alert('¡Perdiste!'); location.reload(); }, 100); }

    // avanzar nivel al tocar bandera con monedas suficientes
    if(lc >= 5 && p.x + p.w > flg.x && p.x < flg.x + flg.w && p.y + p.h > flg.y) next();
  }

  // Dibujo completo
  function draw(){
    ctx.clearRect(0,0,1200,600);
    ctx.fillStyle="#2c7a2c"; plat.forEach(pl => ctx.fillRect(pl.x, pl.y, pl.w, pl.h));
    drawP();
    coins.forEach(c => { if(!c.c) drawCoin(c); });
    enem.forEach(e => { if(e.a) drawE(e); });
    cloud.forEach(c => drawC(c));
    bull.forEach(b => { ctx.fillStyle="#F00"; ctx.beginPath(); ctx.arc(b.x+5, b.y+5, 5, 0, Math.PI*2); ctx.fill(); });
    fire.forEach(f => { ctx.fillStyle="#FF4500"; ctx.beginPath(); ctx.arc(f.x+10, f.y+10, 10, 0, Math.PI*2); ctx.fill(); });
    drawF();
    ctx.fillStyle="black"; ctx.font="bold 22px Arial"; ctx.fillText(`Nivel ${lvl}/3 | 💰 ${lc}/5 | Total: ${tc} | ❤️ ${lv}`, 20, 35);
    if(lc<5){ ctx.fillStyle="#F00"; ctx.font="bold 18px Arial"; ctx.fillText(`¡Necesitas ${5-lc} monedas más!`,20,65); }
    else{ ctx.fillStyle="#0F0"; ctx.font="bold 18px Arial"; ctx.fillText("¡Puedes avanzar! ✓",20,65); }
    ctx.font="14px Arial"; ctx.fillStyle="#333";
    let ins="← → A D (mover) | Espacio ↑ W (saltar)";
    if(lvl===1) ins += " | Salta sobre arañas";
    else if(lvl===2) ins += " | Evita bolas de fuego";
    ctx.fillText(ins, 20, 90);
  }

  function next(){
    if(lvl === 1){ lvl = 2; lc = 0; p.x = 50; p.y = 500; p.vx = 0; p.vy = 0; initLvl(2); }
    else if(lvl === 2){ lvl = 3; lc = 0; p.x = 50; p.y = 500; p.vx = 0; p.vy = 0; initLvl(3); }
    else { act = 0; document.getElementById('sc').textContent = tc; document.getElementById('shop').style.display = 'block'; }
  }

  function loop(){ upd(); draw(); if(act) requestAnimationFrame(loop); }

  // Tienda / compra
  function selectProduct(n){
    [1,2,3].forEach(i => document.getElementById('p'+i).classList.remove('selected'));
    document.getElementById('p'+n).classList.add('selected');
    sel = n;
    let prices = [5,10,15];
    document.getElementById('buy').disabled = tc < prices[n-1];
  }

  function buy(){
    let names = ["Básico","Intermedio","Premium"];
    document.getElementById('shop').style.display = 'none';
    document.getElementById('info').innerHTML = `<h2>Has comprado: Biofiltro ${names[sel-1]}</h2><p>¡Excelente elección para tu granja!</p>`;
    document.getElementById('final').style.display = 'block';
  }

  // arrancar
  initLvl(1);
  loop();
</script>
</body>
</html>
