# Cristiano-ronaldo
Ronaldo 
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Mundo dos Blocos</title>
<style>
  * { box-sizing: border-box; }
  body {
    margin: 0; background: #101426; color: #fff;
    font-family: Arial, sans-serif;
  }
  main { max-width: 940px; margin: auto; padding: 16px; }
  header, .linha {
    display: flex; align-items: center; justify-content: space-between;
    gap: 12px; flex-wrap: wrap;
  }
  h1 { font-size: 25px; margin: 8px 0; }
  .painel {
    background: #1c2440; padding: 14px; border-radius: 14px;
    margin: 12px 0;
  }
  button, input {
    padding: 11px 14px; border: 0; border-radius: 10px;
    font: inherit;
  }
  button {
    background: #536dfe; color: white; cursor: pointer;
    font-weight: bold;
  }
  button:hover { filter: brightness(1.15); }
  button:active { transform: scale(.97); }
  button:focus-visible { outline: 3px solid #ffdf63; }
  input { background: #101426; color: white; max-width: 180px; }
  .jogos { display: flex; gap: 8px; flex-wrap: wrap; }
  .jogos button { flex: 1; min-width: 140px; }
  canvas {
    display: block; width: 100%; background: #202e48;
    border-radius: 14px; border: 2px solid #384668;
  }
  #aviso { color: #ffe28a; line-height: 1.5; min-height: 24px; }
  #status { color: #b8d8ff; }
  .cores { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }
  .cor { width: 34px; height: 34px; padding: 0; border: 2px solid white; }
  .controles {
    display: grid; grid-template-columns: repeat(3, 58px);
    gap: 6px; justify-content: center; margin: 15px auto;
  }
  .controles button {
    height: 48px; touch-action: none; user-select: none;
    -webkit-user-select: none;
  }
  small { color: #b7c0dc; line-height: 1.6; }
</style>
</head>
<body>
<main>
  <header>
    <h1>🧱 Mundo dos Blocos</h1>
    <strong id="saldo">🪙 0 moedas</strong>
  </header>

  <section class="painel linha">
    <label>
      Seu nome:
      <input id="nome" maxlength="16" placeholder="Jogador">
    </label>
    <div class="cores">
      Camiseta:
      <button class="cor" style="background:#58a6ff"
        data-cor="#58a6ff" aria-label="Azul"></button>
      <button class="cor" style="background:#ff6989"
        data-cor="#ff6989" aria-label="Rosa"></button>
      <button class="cor" style="background:#53dca0"
        data-cor="#53dca0" aria-label="Verde"></button>
      <button class="cor" style="background:#b899ff"
        data-cor="#b899ff" aria-label="Roxo"></button>
    </div>
  </section>

  <section class="painel jogos">
    <button data-jogo="lobby">🏠 Lobby</button>
    <button data-jogo="moedas">🪙 Caça às moedas</button>
    <button data-jogo="desvio">☄️ Desvie dos blocos</button>
    <button data-jogo="corrida">🏁 Corrida labirinto</button>
  </section>

  <p id="status"></p>
  <canvas id="tela" width="900" height="500"
    aria-label="Área do jogo. Use as setas ou WASD para mover seu personagem.">
  </canvas>

  <div class="controles" aria-label="Controles de movimento">
    <span></span><button data-dir="up" aria-label="Cima">▲</button><span></span>
    <button data-dir="left" aria-label="Esquerda">◀</button>
    <button data-dir="down" aria-label="Baixo">▼</button>
    <button data-dir="right" aria-label="Direita">▶</button>
  </div>

  <div id="aviso" role="status" aria-live="polite">
    Bem-vindo! Entre em um portal ou escolha um jogo acima.
  </div>

  <section class="painel linha">
    <div>
      <strong>🛍️ Lojinha</strong><br>
      <small>Ganhe moedas nos jogos para comprar uma coroa.</small>
    </div>
    <button id="comprar">👑 Comprar coroa — 15 moedas</button>
  </section>

  <small>
    Computador: WASD ou setas. Celular: botões de direção.<br>
    Seu nome, visual e moedas são salvos neste navegador quando
    o armazenamento local está disponível.
  </small>
</main>

<script>
const $ = id => document.getElementById(id);
const canvas = $("tela");
const ctx = canvas.getContext("2d");
const W = canvas.width, H = canvas.height;
const chave = "mundo-dos-blocos-v1";

let dados = {
  nome: "Jogador",
  cor: "#58a6ff",
  moedas: 0,
  coroa: false,
  usarCoroa: false
};

try {
  const salvo = JSON.parse(localStorage.getItem(chave));
  if (salvo && typeof salvo === "object") {
    dados.nome = String(salvo.nome || "Jogador").slice(0, 16);
    if (/^#[0-9a-f]{6}$/i.test(salvo.cor)) dados.cor = salvo.cor;
    if (Number.isFinite(salvo.moedas)) {
      dados.moedas = Math.max(0, Math.floor(salvo.moedas));
    }
    dados.coroa = salvo.coroa === true;
    dados.usarCoroa = dados.coroa && salvo.usarCoroa === true;
  }
} catch {}

function salvar() {
  try { localStorage.setItem(chave, JSON.stringify(dados)); } catch {}
}

function atualizarLoja() {
  $("saldo").textContent = `🪙 ${dados.moedas} moedas`;
  $("comprar").textContent = dados.coroa
    ? (dados.usarCoroa ? "👑 Tirar coroa" : "👑 Usar coroa")
    : "👑 Comprar coroa — 15 moedas";
}

function ganhar(valor) {
  dados.moedas += valor;
  salvar();
  atualizarLoja();
}

$("nome").value = dados.nome;
$("nome").addEventListener("input", e => {
  dados.nome = e.target.value.trim() || "Jogador";
  salvar();
});

document.querySelectorAll("[data-cor]").forEach(botao => {
  botao.onclick = () => {
    dados.cor = botao.dataset.cor;
    salvar();
  };
});

$("comprar").onclick = () => {
  if (dados.coroa) {
    dados.usarCoroa = !dados.usarCoroa;
  } else if (dados.moedas >= 15) {
    dados.moedas -= 15;
    dados.coroa = true;
    dados.usarCoroa = true;
    $("aviso").textContent = "Coroa comprada! Seu personagem ficou estiloso.";
  } else {
    $("aviso").textContent = "Faltam moedas! Jogue para juntar pelo menos 15.";
  }
  salvar();
  atualizarLoja();
};

const teclas = new Set();
const toques = new Map();
const mapa = {
  w: "up", ArrowUp: "up",
  s: "down", ArrowDown: "down",
  a: "left", ArrowLeft: "left",
  d: "right", ArrowRight: "right"
};

function direcaoDaTecla(e) {
  return mapa[e.key] || mapa[e.key.toLowerCase()];
}

window.addEventListener("keydown", e => {
  if (e.target instanceof HTMLInputElement) return;
  const dir = direcaoDaTecla(e);
  if (dir) {
    e.preventDefault();
    teclas.add(dir);
  }
});

window.addEventListener("keyup", e => {
  const dir = direcaoDaTecla(e);
  if (dir) teclas.delete(dir);
});

function limparControles() {
  teclas.clear();
  toques.clear();
}
window.addEventListener("blur", limparControles);
document.addEventListener("visibilitychange", limparControles);

document.querySelectorAll("[data-dir]").forEach(botao => {
  botao.addEventListener("pointerdown", e => {
    e.preventDefault();
    botao.setPointerCapture(e.pointerId);
    toques.set(e.pointerId, botao.dataset.dir);
  });
  for (const evento of ["pointerup", "pointercancel", "lostpointercapture"]) {
    botao.addEventListener(evento, e => toques.delete(e.pointerId));
  }
});

function pressionado(dir) {
  return teclas.has(dir) || [...toques.values()].includes(dir);
}

let modo = "lobby";
let tempo = 0;
let coletadas = 0;
let objetos = [];
let paredes = [];
let proximoBloco = 0;
let protecaoPortal = 0;

const jogador = { x: 450, y: 400, w: 28, h: 36 };
const portais = [
  { x: 75, y: 110, w: 190, h: 145, cor: "#b48925",
    titulo: "CAÇA ÀS MOEDAS", jogo: "moedas" },
  { x: 355, y: 110, w: 190, h: 145, cor: "#a44367",
    titulo: "DESVIE DOS BLOCOS", jogo: "desvio" },
  { x: 635, y: 110, w: 190, h: 145, cor: "#377b66",
    titulo: "CORRIDA LABIRINTO", jogo: "corrida" }
];

const aleatorio = (min, max) => min + Math.random() * (max - min);
const limitar = (v, min, max) => Math.max(min, Math.min(max, v));

function colide(a, b) {
  return a.x < b.x + b.w && a.x + a.w > b.x &&
         a.y < b.y + b.h && a.y + a.h > b.y;
}

function novaMoeda() {
  return {
    x: aleatorio(30, W - 50),
    y: aleatorio(70, H - 50),
    w: 20, h: 20
  };
}

function iniciar(jogo) {
  modo = jogo;
  objetos = [];
  paredes = [];
  coletadas = 0;
  proximoBloco = 0;
  jogador.x = 436;
  jogador.y = 400;
  protecaoPortal = .8;

  if (jogo === "lobby") {
    tempo = 0;
    $("aviso").textContent = "Entre em um portal para começar!";
  }

  if (jogo === "moedas") {
    tempo = 30;
    objetos = Array.from({ length: 8 }, novaMoeda);
    $("aviso").textContent =
      "Pegue 15 moedas em 30 segundos! Cada coleta vale 1 moeda; vencer dá mais 5.";
  }

  if (jogo === "desvio") {
    tempo = 25;
    $("aviso").textContent =
      "Não encoste nos blocos vermelhos! Sobreviva 25 segundos para ganhar 10 moedas.";
  }

  if (jogo === "corrida") {
    tempo = 35;
    jogador.x = 35;
    jogador.y = 420;
    paredes = [
      { x: 170, y: 150, w: 35, h: 350 },
      { x: 350, y: 0, w: 35, h: 340 },
      { x: 530, y: 150, w: 35, h: 350 },
      { x: 710, y: 0, w: 35, h: 340 }
    ];
    $("aviso").textContent =
      "Contorne as paredes e alcance a área verde à direita. Prêmio: 12 moedas!";
  }
}

function encerrar(mensagem, premio = 0) {
  if (premio) ganhar(premio);
  iniciar("lobby");
  limparControles();
  $("aviso").textContent = mensagem;
}

document.querySelectorAll("[data-jogo]").forEach(botao => {
  botao.onclick = () => iniciar(botao.dataset.jogo);
});

function mover(dx, dy) {
  const antigoX = jogador.x;
  jogador.x = limitar(jogador.x + dx, 0, W - jogador.w);
  if (paredes.some(p => colide(jogador, p))) jogador.x = antigoX;

  const antigoY = jogador.y;
  jogador.y = limitar(jogador.y + dy, 0, H - jogador.h);
  if (paredes.some(p => colide(jogador, p))) jogador.y = antigoY;
}

function atualizar(dt) {
  let dx = Number(pressionado("right")) - Number(pressionado("left"));
  let dy = Number(pressionado("down")) - Number(pressionado("up"));
  const tamanho = Math.hypot(dx, dy) || 1;
  mover(dx / tamanho * 260 * dt, dy / tamanho * 260 * dt);

  if (modo === "lobby") {
    protecaoPortal -= dt;
    if (protecaoPortal <= 0) {
      const portal = portais.find(p => colide(jogador, p));
      if (portal) iniciar(portal.jogo);
    }
    return;
  }

  tempo -= dt;

  if (modo === "moedas") {
    for (let i = objetos.length - 1; i >= 0; i--) {
      if (colide(jogador, objetos[i])) {
        coletadas++;
        ganhar(1);
        objetos[i] = novaMoeda();
        if (coletadas >= 15) {
          encerrar("🏆 Você coletou 15 moedas e ganhou mais 5 de bônus!", 5);
          return;
        }
      }
    }
  }

  if (modo === "desvio") {
    proximoBloco -= dt;
    if (proximoBloco <= 0) {
      const tamanho = aleatorio(25, 52);
      objetos.push({
        x: aleatorio(0, W - tamanho), y: -60,
        w: tamanho, h: tamanho,
        velocidade: aleatorio(150, 270) + (25 - tempo) * 4
      });
      proximoBloco = .20;
    }

    for (const bloco of objetos) {
      bloco.y += bloco.velocidade * dt;
      if (colide(jogador, bloco)) {
        encerrar("💥 Um bloco pegou você! Tente novamente.");
        return;
      }
    }
    objetos = objetos.filter(b => b.y < H + 60);
  }

  if (modo === "corrida" &&
      colide(jogador, { x: 810, y: 50, w: 75, h: 100 })) {
    encerrar("🏁 Você venceu a corrida! +12 moedas.", 12);
    return;
  }

  if (tempo <= 0) {
    if (modo === "desvio") {
      encerrar("🏆 Você sobreviveu! +10 moedas.", 10);
    } else if (modo === "moedas") {
      encerrar(`⏰ Acabou o tempo! Você guardou ${coletadas} moedas.`);
    } else {
      encerrar("⏰ O tempo acabou! Tente o labirinto de novo.");
    }
  }
}

function texto(valor, x, y, tamanho = 18, cor = "#fff") {
  ctx.fillStyle = cor;
  ctx.font = `bold ${tamanho}px Arial`;
  ctx.textAlign = "center";
  ctx.fillText(valor, x, y);
}

function desenharPersonagem() {
  const { x, y, w, h } = jogador;
  ctx.fillStyle = "#0005";
  ctx.beginPath();
  ctx.ellipse(x + w / 2, y + h + 3, 22, 7, 0, 0, Math.PI * 2);
  ctx.fill();

  // Pernas.
  ctx.fillStyle = "#17243d";
  ctx.fillRect(x + 2, y + 25, 10, 11);
  ctx.fillRect(x + 16, y + 25, 10, 11);

  // Camiseta e braços.
  ctx.fillStyle = dados.cor;
  ctx.fillRect(x, y + 12, w, 16);
  ctx.fillRect(x - 6, y + 13, 6, 14);
  ctx.fillRect(x + w, y + 13, 6, 14);

  // Cabeça e rosto.
  ctx.fillStyle = "#ffd093";
  ctx.fillRect(x + 4, y - 5, 20, 19);
  ctx.fillStyle = "#252a3d";
  ctx.fillRect(x + 8, y + 1, 3, 3);
  ctx.fillRect(x + 17, y + 1, 3, 3);
  ctx.fillRect(x + 10, y + 8, 8, 2);

  if (dados.usarCoroa) {
    ctx.fillStyle = "#ffda54";
    ctx.beginPath();
    ctx.moveTo(x + 2, y - 6);
    ctx.lineTo(x, y - 19);
    ctx.lineTo(x + 9, y - 13);
    ctx.lineTo(x + 14, y - 23);
    ctx.lineTo(x + 20, y - 13);
    ctx.lineTo(x + 28, y - 19);
    ctx.lineTo(x + 26, y - 6);
    ctx.closePath();
    ctx.fill();
  }

  texto(dados.nome, x + w / 2, y - 30, 14);
}

function desenhar() {
  ctx.clearRect(0, 0, W, H);
  ctx.fillStyle = "#22334e";
  ctx.fillRect(0, 0, W, H);

  ctx.strokeStyle = "#ffffff09";
  ctx.lineWidth = 1;
  for (let x = 0; x <= W; x += 50) {
    ctx.beginPath(); ctx.moveTo(x, 0); ctx.lineTo(x, H); ctx.stroke();
  }
  for (let y = 0; y <= H; y += 50) {
    ctx.beginPath(); ctx.moveTo(0, y); ctx.lineTo(W, y); ctx.stroke();
  }

  if (modo === "lobby") {
    texto("ESCOLHA SUA AVENTURA", W / 2, 50, 26);
    for (const portal of portais) {
      ctx.fillStyle = portal.cor;
      ctx.fillRect(portal.x, portal.y, portal.w, portal.h);
      ctx.strokeStyle = "#ffffff88";
      ctx.lineWidth = 3;
      ctx.strokeRect(portal.x, portal.y, portal.w, portal.h);
      texto(portal.titulo, portal.x + portal.w / 2, portal.y + 66, 15);
      texto("ENTRAR", portal.x + portal.w / 2, portal.y + 103, 18);
    }
    texto("Caminhe até um portal", W / 2, 320, 18, "#b9d2ff");
  }

  if (modo === "moedas") {
    for (const moeda of objetos) {
      ctx.fillStyle = "#ffd54a";
      ctx.beginPath();
      ctx.arc(moeda.x + 10, moeda.y + 10, 10, 0, Math.PI * 2);
      ctx.fill();
      texto("$", moeda.x + 10, moeda.y + 15, 14, "#97631b");
    }
  }

  if (modo === "desvio") {
    for (const bloco of objetos) {
      ctx.fillStyle = "#ff566f";
      ctx.fillRect(bloco.x, bloco.y, bloco.w, bloco.h);
      ctx.fillStyle = "#ffffff33";
      ctx.fillRect(bloco.x + 4, bloco.y + 4, bloco.w - 8, 6);
    }
  }

  if (modo === "corrida") {
    ctx.fillStyle = "#43ce91";
    ctx.fillRect(810, 50, 75, 100);
    texto("META", 847, 107, 19, "#102b26");
    for (const parede of paredes) {
      ctx.fillStyle = "#7891c4";
      ctx.fillRect(parede.x, parede.y, parede.w, parede.h);
      ctx.fillStyle = "#a9bce6";
      ctx.fillRect(parede.x, parede.y, 6, parede.h);
    }
  }

  desenharPersonagem();

  const nomes = {
    lobby: "🏠 Lobby",
    moedas: "🪙 Caça às moedas",
    desvio: "☄️ Desvie dos blocos",
    corrida: "🏁 Corrida labirinto"
  };
  $("status").textContent = nomes[modo] +
    (modo !== "lobby" ? ` • Tempo: ${Math.max(0, Math.ceil(tempo))}s` : "") +
    (modo === "moedas" ? ` • Coletadas: ${coletadas}/15` : "");
}

let anterior = null;
function loop(agora) {
  const dt = anterior === null ? 0 : Math.min((agora - anterior) / 1000, .05);
  anterior = agora;
  if (!document.hidden) atualizar(dt);
  desenhar();
  requestAnimationFrame(loop);
}

atualizarLoja();
iniciar("lobby");
requestAnimationFrame(loop);
</script>
</body>
</html>
