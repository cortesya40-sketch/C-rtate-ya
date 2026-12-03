<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>CORTE YA — Turnos y Fidelidad</title>
<style>
  :root {
    --bg: #0b0c10;
    --card: #151821;
    --soft: #1e222d;
    --border: #2a2f3d;
    --text: #f4f4f6;
    --muted: #9ca3af;
    --accent: #ff2e4c;
    --accent-soft: rgba(255, 46, 76, 0.16);
    --grad: linear-gradient(135deg, #1b1e28 0%, #3b121c 50%, #ff2e4c 100%);
  }
  body.mujer {
    --bg: #fdf2f8;
    --card: #ffffff;
    --soft: #fce7f3;
    --border: #fbcfe8;
    --text: #1e1b24;
    --muted: #6b7280;
    --accent: #ec4899;
    --accent-soft: rgba(236, 72, 153, 0.14);
    --grad: linear-gradient(135deg, #ec4899 0%, #f43f5e 60%, #db2777 100%);
  }
  * { box-sizing: border-box; font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif; -webkit-tap-highlight-color: transparent; }
  body { margin: 0; background: #000; display: flex; justify-content: center; }
  #app { width: 100%; max-width: 440px; min-height: 100vh; background: var(--bg); color: var(--text); position: relative; padding-bottom: 76px; transition: background 0.25s, color 0.25s; }
  .pad { padding: 16px; }
  .row { display: flex; align-items: center; justify-content: space-between; gap: 8px; }
  .grid2 { display: grid; grid-template-columns: 1fr 1fr; gap: 10px; }
  .grid3 { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; }
  .card { background: var(--card); border: 1px solid var(--border); border-radius: 18px; padding: 14px; margin-bottom: 12px; }
  .soft { background: var(--soft); border: 1px solid var(--border); border-radius: 12px; padding: 10px; }
  .btn { background: var(--accent); color: #fff; border: none; border-radius: 12px; padding: 12px 14px; font-weight: 800; font-size: 13px; cursor: pointer; width: 100%; }
  .btn-sm { padding: 8px 12px; font-size: 12px; width: auto; border-radius: 10px; }
  .btn-out { background: var(--soft); color: var(--text); border: 1px solid var(--border); border-radius: 12px; padding: 10px 12px; font-weight: 700; font-size: 12px; cursor: pointer; }
  input, select { width: 100%; padding: 11px 12px; border-radius: 12px; border: 1px solid var(--border); background: var(--soft); color: var(--text); font-size: 13px; outline: none; margin-top: 4px; }
  .logo { display: inline-flex; align-items: center; gap: 8px; font-weight: 900; font-size: 20px; letter-spacing: -0.5px; }
  .logo-box { width: 34px; height: 34px; border-radius: 10px; background: var(--accent); color: #fff; display: flex; align-items: center; justify-content: center; font-size: 18px; }
  .logo span { color: var(--accent); }
  .badge { display: inline-block; padding: 4px 9px; border-radius: 99px; font-size: 11px; font-weight: 800; }
  .b-free { background: rgba(16, 185, 129, 0.18); color: #10b981; }
  .b-busy { background: rgba(245, 158, 11, 0.18); color: #f59e0b; }
  .b-acc { background: var(--accent-soft); color: var(--accent); }
  .hero { background: var(--grad); color: #fff; border-radius: 20px; padding: 16px; margin-bottom: 14px; }
  .stamps { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin-top: 12px; }
  .stamp { height: 68px; border-radius: 14px; border: 2px dashed rgba(255,255,255,0.4); display: flex; flex-direction: column; align-items: center; justify-content: center; font-size: 11px; font-weight: 800; background: rgba(0,0,0,0.2); }
  .stamp.done { background: #fff; color: #111; border-style: solid; border-color: #fff; }
  .stamp.gold { background: #fbbf24; color: #111; border-style: solid; border-color: #fde68a; }
  .nav { position: fixed; bottom: 0; width: 100%; max-width: 440px; background: var(--card); border-top: 1px solid var(--border); display: flex; justify-content: space-around; padding: 10px 0; z-index: 20; }
  .nav button { background: none; border: none; color: var(--muted); font-size: 11px; font-weight: 800; display: flex; flex-direction: column; align-items: center; gap: 3px; cursor: pointer; }
  .nav button.active { color: var(--accent); }
  .modal { position: fixed; inset: 0; background: rgba(0,0,0,0.75); display: flex; align-items: flex-end; justify-content: center; z-index: 50; padding: 12px; }
  .modal-box { width: 100%; max-width: 420px; background: var(--card); border: 1px solid var(--border); border-radius: 22px; padding: 18px; }
  .chip { padding: 8px 10px; border-radius: 10px; border: 1px solid var(--border); background: var(--soft); color: var(--text); font-size: 12px; font-weight: 700; cursor: pointer; text-align: center; }
  .chip.sel { background: var(--accent); color: #fff; border-color: var(--accent); }
  .toast { position: fixed; top: 16px; left: 50%; transform: translateX(-50%); background: #111827; color: #fff; padding: 10px 16px; border-radius: 99px; font-size: 12px; font-weight: 800; z-index: 99; border: 1px solid rgba(255,255,255,0.2); white-space: nowrap; }
  .muted { color: var(--muted); font-size: 12px; }
  h1, h2, h3, h4, p { margin: 0; }
</style>
</head>
<body>
<div id="app"></div>

<script>
const DB = {
  screen: 'login', // login | home | shop | pro
  tab: 'explore', // explore | turns | card
  proTab: 'agenda', // agenda | pin | photos | sub
  gender: 'hombre',
  city: 'Venado Tuerto, Santa Fe',
  onlyFree: false,
  user: { name: '', phone: '', stampsH: 3, stampsM: 2 },
  shopId: 'cachivache',
  proDate: 'Hoy (03 Dic)',
  modal: null,
  toast: '',
  turns: [
    { id: 1, shop: 'Cachivache Barber', srv: 'Corte Fade + Barba', date: 'Hoy (03 Dic)', time: '18:00', price: 11000, status: 'Confirmado' }
  ],
  shops: [
    {
      id: 'cachivache', gender: 'hombre', city: 'Venado Tuerto, Santa Fe',
      name: 'Cachivache Barber', addr: 'Cabral 1405, Venado Tuerto', rating: '4.9',
      free: true, pin: '1234', sub: true,
      services: [
        { id: 's1', name: 'Corte Clásico / Fade', min: '30 min', price: 8500 },
        { id: 's2', name: 'Corte Fade + Barba', min: '45 min', price: 11000 },
        { id: 's3', name: 'Barba + Toalla Caliente', min: '25 min', price: 5500 }
      ],
      gallery: [
        { title: 'Mid Fade Texturizado', price: '$8.500' },
        { title: 'Mullet + Diseño', price: '$9.500' },
        { title: 'Barba Esculpida', price: '$5.500' }
      ],
      agenda: [
        { id: 11, client: 'Lucas Fernández', srv: 'Fade + Barba', date: 'Hoy (03 Dic)', time: '17:00', status: 'En sillón' },
        { id: 12, client: 'Santiago Ruiz', srv: 'Corte Fade', date: 'Hoy (03 Dic)', time: '18:00', status: 'Confirmado' },
        { id: 13, client: 'Nicolás Pereyra', srv: 'Corte + Color', date: 'Vie (04 Dic)', time: '10:30', status: 'Confirmado' }
      ]
    },
    {
      id: 'urbano', gender: 'hombre', city: 'Venado Tuerto, Santa Fe',
      name: 'Distrito Urbano Barbería', addr: 'Belgrano 640, Venado Tuerto', rating: '4.8',
      free: false, pin: '4580', sub: true,
      services: [
        { id: 's4', name: 'Low Fade / Taper', min: '35 min', price: 8000 },
        { id: 's5', name: 'Corte + Cejas', min: '40 min', price: 9000 }
      ],
      gallery: [{ title: 'Taper Fade Limpio', price: '$8.000' }],
      agenda: []
    },
    {
      id: 'aura', gender: 'mujer', city: 'Venado Tuerto, Santa Fe',
      name: 'Aura Beauty & Hair Studio', addr: 'San Martín 820, Venado Tuerto', rating: '4.9',
      free: true, pin: '7721', sub: true,
      services: [
        { id: 'm1', name: 'Corte + Brushing + Nutrición', min: '60 min', price: 14000 },
        { id: 'm2', name: 'Esmaltado Semipermanente', min: '45 min', price: 9500 },
        { id: 'm3', name: 'Lifting de Pestañas', min: '50 min', price: 12000 }
      ],
      gallery: [
        { title: 'Balayage Miel', price: '$38.000' },
        { title: 'Nails Rosa Gold', price: '$9.500' }
      ],
      agenda: [
        { id: 21, client: 'Camila Sosa', srv: 'Corte + Brushing', date: 'Hoy (03 Dic)', time: '17:30', status: 'En sillón' }
      ]
    },
    {
      id: 'palermo', gender: 'hombre', city: 'CABA, Buenos Aires',
      name: 'Palermo Club Barber', addr: 'Gorriti 4820, Palermo', rating: '4.9',
      free: true, pin: '9090', sub: true,
      services: [{ id: 'c1', name: 'Corte & Estilo Urbano', min: '35 min', price: 12000 }],
      gallery: [{ title: 'Burst Fade', price: '$12.000' }],
      agenda: []
    }
  ]
};

const DAYS = ['Hoy (03 Dic)', 'Vie (04 Dic)', 'Sáb (05 Dic)', 'Lun (07 Dic)'];
const HOURS = ['10:00', '11:30', '16:30', '17:30', '18:30', '19:30'];

function msg(t) {
  DB.toast = t; render();
  setTimeout(() => { DB.toast = ''; render(); }, 2800);
}
function money(n) { return '$' + n.toLocaleString('es-AR'); }
function stamps() { return DB.gender === 'mujer' ? DB.user.stampsM : DB.user.stampsH; }
function myShop() { return DB.shops.find(s => s.gender === DB.gender) || DB.shops[0]; }

function setGender(g) {
  DB.gender = g;
  document.body.className = g === 'mujer' ? 'mujer' : '';
  render();
}

function login(e) {
  e.preventDefault();
  const n = document.getElementById('uname').value.trim();
  const p = document.getElementById('uphone').value.trim();
  if (!n || !p) return msg('Completá nombre y teléfono');
  DB.user.name = n; DB.user.phone = p;
  DB.screen = 'home'; render();
}

function demo(toPro) {
  DB.user.name = DB.gender === 'mujer' ? 'Camila' : 'Luigi';
  DB.user.phone = '3462 554433';
  DB.screen = toPro ? 'pro' : 'home';
  render();
}

function toggleFree(id) {
  const s = DB.shops.find(x => x.id === id);
  s.free = !s.free;
  msg(s.free ? '🟢 Local marcado como LIBRE' : '🔴 Local marcado como OCUPADO');
}

function confirmBook() {
  const s = DB.shops.find(x => x.id === DB.shopId);
  const srv = DB.modal.srv;
  const off = stamps() >= 5;
  const price = off ? Math.round(srv.price * 0.5) : srv.price;

  DB.turns.unshift({
    id: Date.now(), shop: s.name, srv: srv.name,
    date: DB.modal.date, time: DB.modal.time, price, status: 'Confirmado'
  });
  s.agenda.unshift({
    id: Date.now() + 1, client: DB.user.name || 'Cliente App',
    srv: srv.name + (off ? ' (50% OFF)' : ''), date: DB.modal.date, time: DB.modal.time, status: 'Confirmado'
  });
  if (off) {
    if (DB.gender === 'mujer') DB.user.stampsM = 0; else DB.user.stampsH = 0;
  }
  DB.modal = null; DB.screen = 'home'; DB.tab = 'turns';
  msg(off ? '👑 ¡Turno confirmado con 50% OFF!' : '✓ Turno guardado en tu agenda');
}

function cancelTurn(id) {
  const t = DB.turns.find(x => x.id === id);
  if (t) { t.status = 'Cancelado'; msg('Turno cancelado'); }
}

function addStamp() {
  const val = document.getElementById('pinInp').value.trim();
  if (val.length < 4) return msg('Ingresá el PIN de 4 dígitos');
  if (stamps() >= 5) return msg('¡Ya tenés el 50% OFF desbloqueado!');
  if (DB.gender === 'mujer') DB.user.stampsM++; else DB.user.stampsH++;
  msg(stamps() >= 5 ? '🎉 ¡5 sellos! Ganaste 50% OFF' : `✓ Sello #${stamps()} agregado`);
}

function addManualTurn(e) {
  e.preventDefault();
  const c = document.getElementById('mClient').value.trim();
  const sv = document.getElementById('mSrv').value.trim();
  const hr = document.getElementById('mHour').value;
  if (!c || !sv) return msg('Completá cliente y servicio');
  myShop().agenda.unshift({ id: Date.now(), client: c, srv: sv, date: DB.proDate, time: hr, status: 'Confirmado' });
  msg('✓ Turno agregado al calendario');
}

function addPhoto(e) {
  e.preventDefault();
  const t = document.getElementById('pTitle').value.trim();
  const pr = document.getElementById('pPrice').value.trim();
  if (!t || !pr) return msg('Completá título y precio');
  myShop().gallery.unshift({ title: t, price: pr.startsWith('$') ? pr : '$' + pr });
  msg('📸 Foto publicada en tu perfil');
}

function render() {
  const app = document.getElementById('app');
  let html = '';

  if (DB.screen === 'login') {
    html = `
      <div class="pad" style="padding-top:24px;">
        <div class="row" style="margin-bottom:24px;">
          <div class="logo"><div class="logo-box">✂</div>CORTE <span>Y</span>A</div>
          <span class="badge b-acc">ARGENTINA</span>
        </div>
        <h1 style="font-size:28px;font-weight:900;line-height:1.15;margin-bottom:8px;">
          Tu turno sin esperas, <span style="color:var(--accent)">en segundos.</span>
        </h1>
        <p class="muted" style="margin-bottom:18px;">Elegí tu rubro, reservá adentro de la app y juntá 5 cortes para ganar <strong>50% OFF</strong>.</p>

        <div class="grid2" style="margin-bottom:14px;">
          <button type="button" onclick="setGender('hombre')" class="card" style="text-align:left;cursor:pointer;border-width:2px;border-color:${DB.gender==='hombre'?'#ff2e4c':'var(--border)'}">
            <div style="font-size:22px;">💈</div>
            <div style="font-weight:800;font-size:14px;margin-top:4px;">Soy Hombre</div>
            <div class="muted">Barberías & Cortes</div>
          </button>
          <button type="button" onclick="setGender('mujer')" class="card" style="text-align:left;cursor:pointer;border-width:2px;border-color:${DB.gender==='mujer'?'#ec4899':'var(--border)'}">
            <div style="font-size:22px;">💅</div>
            <div style="font-weight:800;font-size:14px;margin-top:4px;">Soy Mujer</div>
            <div class="muted">Peluquería & Estética</div>
          </button>
        </div>

        <form onsubmit="login(event)" class="card">
          <div class="row" style="margin-bottom:10px;">
            <span style="font-size:11px;font-weight:800;color:var(--accent);">INGRESO RÁPIDO SIN CLAVE</span>
            <span class="muted">10 seg</span>
          </div>
          <div style="margin-bottom:10px;">
            <label class="muted">Tu Nombre</label>
            <input id="uname" placeholder="Ej: Lucas">
          </div>
          <div style="margin-bottom:14px;">
            <label class="muted">Teléfono (tu ID para sellos)</label>
            <input id="uphone" type="tel" placeholder="Ej: 3462 554433">
          </div>
          <button class="btn" type="submit">Entrar a CORTE YA →</button>
        </form>

        <div class="row" style="margin-top:14px;">
          <button class="btn-out" onclick="demo(false)">Entrar como Cliente Demo</button>
          <button class="btn-out" onclick="demo(true)" style="border-color:var(--accent);color:var(--accent);">🏪 Soy Barbero / Local</button>
        </div>
      </div>
    `;
  } else if (DB.screen === 'pro') {
    const s = myShop();
    const list = s.agenda.filter(a => a.date === DB.proDate);
    html = `
      <div class="pad">
        <div class="row" style="margin-bottom:14px;">
          <div>
            <div style="font-size:10px;font-weight:800;color:var(--accent);">CORTE YA PARTNERS</div>
            <h2 style="font-size:18px;font-weight:900;">${s.name}</h2>
          </div>
          <button class="btn-out" onclick="DB.screen='home';render();">← Modo Cliente</button>
        </div>

        <div class="card row">
          <div>
            <div class="muted">Estado en tiempo real</div>
            <div style="font-weight:800;font-size:14px;color:${s.free?'#10b981':'#f59e0b'}">
              ${s.free ? '🟢 LIBRE AHORA' : '🔴 OCUPADO'}
            </div>
          </div>
          <button class="btn btn-sm" onclick="toggleFree('${s.id}')">Cambiar Estado</button>
        </div>

        <div class="grid2" style="margin-bottom:12px;">
          <div class="card" style="margin:0;"><div class="muted">Clientes mes</div><div style="font-size:22px;font-weight:900;color:var(--accent);">47</div></div>
          <div class="card" style="margin:0;"><div class="muted">Juntando sellos</div><div style="font-size:22px;font-weight:900;">32</div></div>
        </div>

        <div style="display:grid;grid-template-columns:repeat(4,1fr);gap:6px;margin-bottom:12px;">
          ${[['agenda','📅 Agenda'],['pin','🔑 PIN'],['photos','📸 Fotos'],['sub','💳 Abono']].map(([k,lbl]) => `
            <button onclick="DB.proTab='${k}';render();" class="chip ${DB.proTab===k?'sel':''}">${lbl}</button>
          `).join('')}
        </div>

        ${DB.proTab === 'agenda' ? `
          <div style="display:flex;gap:6px;overflow-x:auto;margin-bottom:12px;">
            ${DAYS.map(d => `<button onclick="DB.proDate='${d}';render();" class="chip ${DB.proDate===d?'sel':''}" style="white-space:nowrap;">${d}</button>`).join('')}
          </div>
          <form onsubmit="addManualTurn(event)" class="card">
            <div style="font-size:11px;font-weight:800;color:var(--accent);margin-bottom:8px;">+ AGENDAR TURNO MANUAL</div>
            <div class="grid2" style="margin-bottom:8px;">
              <input id="mClient" placeholder="Nombre cliente">
              <select id="mHour">${HOURS.map(h => `<option>${h}</option>`).join('')}</select>
            </div>
            <div class="row">
              <input id="mSrv" placeholder="Servicio (ej: Fade + Barba)" style="margin:0;">
              <button class="btn btn-sm" type="submit">Agregar</button>
            </div>
          </form>
          <h4 class="muted" style="margin-bottom:8px;">TURNOS DEL DÍA (${list.length})</h4>
          ${list.length === 0 ? `<div class="card muted" style="text-align:center;">Sin turnos en esta fecha</div>` : list.map(a => `
            <div class="card">
              <div class="row" style="margin-bottom:8px;">
                <div><span class="badge b-acc">${a.time} hs</span> <strong>${a.client}</strong><div class="muted">${a.srv}</div></div>
                <span class="badge b-free">${a.status}</span>
              </div>
              <div class="grid2">
                <button class="btn-out" onclick="a.status='En sillón';msg('En sillón');render();">💈 En sillón</button>
                <button class="btn-out" onclick="a.status='Finalizado';msg('Finalizado');render();">✓ Finalizado</button>
              </div>
            </div>
          `).join('')}
        ` : ''}

        ${DB.proTab === 'pin' ? `
          <div class="card" style="text-align:center;">
            <div class="muted">Dictale este PIN al cliente para validar su sello:</div>
            <div style="font-size:32px;font-weight:900;letter-spacing:6px;margin:14px 0;">${s.pin}</div>
            <div class="muted">Al juntar 5 sellos obtiene 50% OFF en el 6to corte.</div>
          </div>
        ` : ''}

        ${DB.proTab === 'photos' ? `
          <form onsubmit="addPhoto(event)" class="card">
            <div style="font-size:11px;font-weight:800;color:var(--accent);margin-bottom:8px;">SUBIR TRABAJO AL CATÁLOGO</div>
            <input id="pTitle" placeholder="Nombre del corte o trabajo" style="margin-bottom:8px;">
            <input id="pPrice" placeholder="Precio (ej: 9000)" style="margin-bottom:10px;">
            <button class="btn" type="submit">Publicar Foto</button>
          </form>
          <div class="grid2">
            ${s.gallery.map(g => `<div class="card" style="margin:0;"><div style="font-weight:800;font-size:13px;">${g.title}</div><div style="color:var(--accent);font-weight:800;margin-top:4px;">${g.price}</div></div>`).join('')}
          </div>
        ` : ''}

        ${DB.proTab === 'sub' ? `
          <div class="card">
            <div class="row" style="margin-bottom:8px;">
              <strong>Suscripción Mensual</strong>
              <span class="badge b-free">${s.sub ? 'ACTIVA (Mes 1 Gratis)' : 'PAUSADA'}</span>
            </div>
            <p class="muted" style="margin-bottom:10px;">Sin comisiones por corte. Alias: <strong>corteya.argentina</strong> (Mercado Pago / Transferencia).</p>
            <button class="btn-out" style="width:100%;" onclick="s.sub=!s.sub;render();">Simular Activa / Pausada</button>
          </div>
        ` : ''}
      </div>
    `;
  } else if (DB.screen === 'shop') {
    const s = DB.shops.find(x => x.id === DB.shopId) || DB.shops[0];
    const off = stamps() >= 5;
    html = `
      <div class="pad">
        <div class="row" style="margin-bottom:14px;">
          <button class="btn-out" onclick="DB.screen='home';render();">← Volver</button>
          <button class="badge ${s.free?'b-free':'b-busy'}" style="border:none;cursor:pointer;" onclick="toggleFree('${s.id}')">
            ${s.free ? '🟢 LIBRE AHORA' : '🔴 OCUPADO'}
          </button>
        </div>
        <div class="hero">
          <h2 style="font-size:22px;font-weight:900;">${s.name}</h2>
          <p style="font-size:12px;opacity:0.9;margin-top:4px;">📍 ${s.addr} • ★ ${s.rating}</p>
        </div>

        ${off ? `<div class="card" style="border-color:#fbbf24;">👑 <strong>¡50% OFF ACTIVO!</strong> Se descuenta automáticamente abajo.</div>` : ''}

        <h4 class="muted" style="margin-bottom:8px;">TRABAJOS DEL LOCAL</h4>
        <div class="grid3" style="margin-bottom:14px;">
          ${s.gallery.map(g => `<div class="soft"><div style="font-weight:800;font-size:11px;">${g.title}</div><div style="color:var(--accent);font-weight:800;font-size:12px;margin-top:4px;">${g.price}</div></div>`).join('')}
        </div>

        <h4 class="muted" style="margin-bottom:8px;">SERVICIOS (RESERVÁ ACÁ MISMO)</h4>
        ${s.services.map(srv => {
          const p = off ? Math.round(srv.price * 0.5) : srv.price;
          return `
            <div class="card row">
              <div>
                <div style="font-weight:800;font-size:14px;">${srv.name}</div>
                <div class="muted">⏱ ${srv.min} • <strong style="color:var(--accent);">${money(p)}</strong></div>
              </div>
              <button class="btn btn-sm" onclick="DB.modal={srv:${JSON.stringify(srv).replace(/"/g,'&quot;')},date:DAYS[0],time:HOURS[3]};render();">Reservar</button>
            </div>
          `;
        }).join('')}
      </div>
    `;
  } else {
    const ms = myShop();
    const list = DB.shops.filter(s => s.gender === DB.gender && s.city === DB.city && (!DB.onlyFree || s.free));
    html = `
      <div class="pad">
        <div class="row" style="margin-bottom:12px;">
          <div class="logo"><div class="logo-box">✂</div>CORTE <span>Y</span>A</div>
          <div style="display:flex;gap:6px;">
            <button onclick="setGender('hombre')" class="chip ${DB.gender==='hombre'?'sel':''}">Hombre</button>
            <button onclick="setGender('mujer')" class="chip ${DB.gender==='mujer'?'sel':''}">Mujer</button>
            <button onclick="DB.screen='pro';render();" class="chip">🏪</button>
          </div>
        </div>

        <select onchange="DB.city=this.value;render();" style="margin-bottom:14px;">
          <option ${DB.city==='Venado Tuerto, Santa Fe'?'selected':''}>Venado Tuerto, Santa Fe</option>
          <option ${DB.city==='CABA, Buenos Aires'?'selected':''}>CABA, Buenos Aires</option>
        </select>

        ${DB.tab === 'explore' ? `
          <div class="hero row">
            <div>
              <div style="font-size:12px;opacity:0.9;">Hola, ${DB.user.name || 'Cliente'} 👋</div>
              <div style="font-size:16px;font-weight:900;margin-top:2px;">
                ${stamps() >= 5 ? '¡Tenés 50% OFF listo!' : `Llevás ${stamps()}/5 sellos`}
              </div>
            </div>
            <button onclick="DB.tab='card';render();" class="btn-out" style="background:rgba(255,255,255,0.2);color:#fff;border:none;">Mi Tarjeta</button>
          </div>

          <div class="card row">
            <div>
              <div style="font-weight:800;font-size:13px;">${ms.name}</div>
              <div class="muted">${ms.free ? '🟢 Libre ahora' : '🔴 Ocupado'}</div>
            </div>
            <button class="btn-out" onclick="toggleFree('${ms.id}')">Cambiar Libre/Ocupado</button>
          </div>

          <div class="row" style="margin-bottom:10px;">
            <span class="muted">LOCALES (${list.length})</span>
            <button onclick="DB.onlyFree=!DB.onlyFree;render();" class="chip ${DB.onlyFree?'sel':''}">🟢 Solo libres ahora</button>
          </div>

          ${list.map(s => `
            <div class="card" onclick="DB.shopId='${s.id}';DB.screen='shop';render();" style="cursor:pointer;">
              <div class="row" style="margin-bottom:6px;">
                <span class="badge ${s.free?'b-free':'b-busy'}">${s.free ? '🟢 LIBRE AHORA' : '🔴 OCUPADO'}</span>
                <span style="font-weight:800;font-size:12px;">★ ${s.rating}</span>
              </div>
              <h3 style="font-size:17px;font-weight:900;">${s.name}</h3>
              <p class="muted" style="margin:4px 0 10px;">📍 ${s.addr}</p>
              <div class="row">
                <span style="font-weight:800;font-size:13px;color:var(--accent);">Desde ${money(s.services[0].price)}</span>
                <span class="btn btn-sm">Ver y Reservar</span>
              </div>
            </div>
          `).join('')}
        ` : ''}

        ${DB.tab === 'turns' ? `
          <h2 style="font-size:20px;font-weight:900;margin-bottom:12px;">Mis Turnos</h2>
          ${DB.turns.map(t => `
            <div class="card">
              <div class="row" style="margin-bottom:6px;">
                <span class="badge ${t.status==='Confirmado'?'b-free':'b-busy'}">${t.status}</span>
                <strong style="color:var(--accent);">${money(t.price)}</strong>
              </div>
              <h4 style="font-size:16px;font-weight:900;">${t.shop}</h4>
              <p class="muted" style="margin:4px 0 10px;">${t.srv} • ${t.date} a las ${t.time} hs</p>
              ${t.status === 'Confirmado' ? `<button class="btn-out" style="width:100%;color:#ef4444;" onclick="cancelTurn(${t.id})">Cancelar Turno</button>` : ''}
            </div>
          `).join('')}
        ` : ''}

        ${DB.tab === 'card' ? `
          <h2 style="font-size:20px;font-weight:900;margin-bottom:12px;">Tarjeta de Fidelidad</h2>
          <div class="hero">
            <div class="row">
              <div><strong>CORTE YA CLUB</strong><div style="font-size:12px;opacity:0.85;">ID: ${DB.user.phone || '3462 554433'}</div></div>
              <span class="badge" style="background:rgba(255,255,255,0.2);">${stamps()}/5 Sellos</span>
            </div>
            <div class="stamps">
              ${[1,2,3,4,5].map(n => `<div class="stamp ${stamps()>=n?'done':''}">${stamps()>=n?'✂️<br>SELLADO':`Corte ${n}`}</div>`).join('')}
              <div class="stamp ${stamps()>=5?'gold':''}">👑<br>50% OFF</div>
            </div>
          </div>
          <div class="card">
            <div class="row" style="margin-bottom:8px;">
              <strong style="font-size:13px;">Validar corte con PIN</strong>
              <button class="btn-out" onclick="document.getElementById('pinInp').value='${ms.pin}'">Poner PIN demo</button>
            </div>
            <div class="row">
              <input id="pinInp" maxlength="4" placeholder="PIN (ej: 1234)" style="margin:0;">
              <button class="btn btn-sm" onclick="addStamp()">Sellar</button>
            </div>
          </div>
        ` : ''}
      </div>
    `;
  }

  if (DB.screen !== 'login' && DB.screen !== 'pro') {
    html += `
      <nav class="nav">
        <button class="${DB.screen==='home'&&DB.tab==='explore'?'active':''}" onclick="DB.screen='home';DB.tab='explore';render();">🔍<span>Explorar</span></button>
        <button class="${DB.screen==='home'&&DB.tab==='turns'?'active':''}" onclick="DB.screen='home';DB.tab='turns';render();">📅<span>Mis Turnos</span></button>
        <button class="${DB.screen==='home'&&DB.tab==='card'?'active':''}" onclick="DB.screen='home';DB.tab='card';render();">🎟️<span>Mi Tarjeta</span></button>
      </nav>
    `;
  }

  if (DB.modal) {
    const off = stamps() >= 5;
    const finalP = off ? Math.round(DB.modal.srv.price * 0.5) : DB.modal.srv.price;
    html += `
      <div class="modal">
        <div class="modal-box">
          <div class="row" style="margin-bottom:12px;">
            <h3>${DB.modal.srv.name}</h3>
            <button class="btn-out" onclick="DB.modal=null;render();">✕</button>
          </div>
          <div class="muted" style="margin-bottom:6px;">1. Elegí el día</div>
          <div class="grid2" style="margin-bottom:12px;">
            ${DAYS.map(d => `<div onclick="DB.modal.date='${d}';render();" class="chip ${DB.modal.date===d?'sel':''}">${d}</div>`).join('')}
          </div>
          <div class="muted" style="margin-bottom:6px;">2. Elegí el horario</div>
          <div class="grid3" style="margin-bottom:14px;">
            ${HOURS.map(h => `<div onclick="DB.modal.time='${h}';render();" class="chip ${DB.modal.time===h?'sel':''}">${h} hs</div>`).join('')}
          </div>
          <button class="btn" onclick="confirmBook()">Confirmar Turno (${money(finalP)}) ✓</button>
        </div>
      </div>
    `;
  }

  if (DB.toast) html += `<div class="toast">${DB.toast}</div>`;
  app.innerHTML = html;
}
render();
</script>
</body>
</html>
