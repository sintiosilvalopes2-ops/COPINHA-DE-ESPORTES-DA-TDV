<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>World Cup Destiny — Você controla o destino</title>
<style>
:root{--green:#087443;--dark:#082b20;--gold:#f5c542;--bg:#f2f5f3;--card:#fff;--muted:#64748b;--line:#dce6df}
*{box-sizing:border-box}body{margin:0;background:var(--bg);font-family:Arial,Helvetica,sans-serif;color:#000}
header{background:linear-gradient(135deg,#082b20,#087443);color:white;padding:35px 16px;text-align:center}
header h1{font-size:clamp(28px,5vw,48px);margin:0}header p{color:#d5eee1;margin:10px 0}
main{max-width:1100px;margin:22px auto;padding:0 14px 40px}.card{background:var(--card);border-radius:16px;padding:20px;margin:16px 0;box-shadow:0 5px 20px #102b1b10}
h2{margin:0 0 14px;color:var(--dark)}h3{margin:8px 0}
label{display:block;font-weight:700;margin:12px 0 6px}input,select,textarea{width:100%;padding:12px;border:1px solid #cbd5d0;border-radius:9px;font:inherit;background:white;color:#000}
textarea{min-height:120px;resize:vertical}button{border:0;border-radius:9px;padding:12px 16px;font-weight:700;font-size:15px;cursor:pointer}
button:disabled{opacity:.5;cursor:not-allowed}.primary{background:var(--green);color:white}.secondary{background:#e7eee9;color:#000}.danger{background:#fee2e2;color:#991b1b}
.play{font-size:21px;padding:17px 28px;background:var(--gold);color:#14251d;min-width:190px}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:10px}.row{display:flex;gap:12px;align-items:center;flex-wrap:wrap}.row>*{flex:1}
.notice{padding:12px;border-radius:9px;background:#edf7f0;color:#000;margin:12px 0}.muted,.small{font-size:13px;color:var(--muted)}
.hidden{display:none!important}.tabs{display:flex;gap:8px;flex-wrap:wrap}.tabs button.active{background:var(--dark);color:white}
.country{display:flex;align-items:center;gap:8px;text-align:left;background:#f6f8f6;border:1px solid var(--line);color:#000}
.country.selected{border:2px solid var(--green);background:#e9f7ef}.flag{font-size:22px}
.player{border:1px solid var(--line);border-radius:11px;padding:12px;background:#fff}.player strong{display:block}.tag{display:inline-block;font-size:11px;border-radius:20px;padding:4px 8px;background:#edf1ee;margin-top:6px}
.common{color:#475569}.rare{color:#1671c5}.epic{color:#8538bd}.legendary{color:#a66b00}
.score{display:grid;grid-template-columns:1fr auto 1fr;gap:12px;align-items:end}.score>span{padding-bottom:12px;font-weight:bold}
.match{border:1px solid var(--line);border-radius:12px;padding:13px;margin:10px 0}.matchtop{display:flex;justify-content:space-between;gap:8px;flex-wrap:wrap;color:var(--muted);font-size:13px}.result{text-align:center;font-size:22px;font-weight:800;margin:12px}.match p{white-space:pre-wrap;line-height:1.5}
table{width:100%;border-collapse:collapse}td,th{text-align:left;padding:9px;border-bottom:1px solid #e5ebe7}th{font-size:12px;color:#000}
footer{text-align:center;color:var(--muted);padding:20px;font-size:13px}
@media(max-width:560px){.card{padding:15px}.score{gap:6px}td,th{font-size:12px;padding:7px 4px}}

/* --- v2 --- */
body.dark{background:#0f1a15;color:#e6f0ea}
body.dark .card{background:#16241d;color:#e6f0ea}
body.dark input,body.dark select,body.dark textarea{background:#0f1a15;color:#e6f0ea;border-color:#2c4638}
body.dark .country,body.dark .player{background:#1c2f26;border-color:#2c4638;color:#e6f0ea}
body.dark .notice{background:#1e3a2c;color:#e6f0ea}
body.dark td,body.dark th{border-color:#2c4638;color:#e6f0ea}
body.dark .secondary{background:#24382d;color:#e6f0ea}
.pill{display:inline-block;padding:5px 10px;border-radius:20px;background:#e9f7ef;font-weight:700;font-size:13px;margin:3px}
body.dark .pill{background:#1e3a2c}
#toast{position:fixed;left:50%;bottom:22px;transform:translateX(-50%);background:#082b20;color:#fff;padding:12px 18px;border-radius:12px;z-index:99;box-shadow:0 8px 30px rgba(0,0,0,.35);display:none;max-width:90vw;text-align:center}
.bar{height:10px;background:#e5ebe7;border-radius:6px;overflow:hidden;margin:4px 0 10px}
.bar>i{display:block;height:100%;background:linear-gradient(90deg,#087443,#f5c542)}
.statgrid{display:grid;grid-template-columns:repeat(auto-fit,minmax(120px,1fr));gap:10px;margin:10px 0}
.stat{background:#f6f8f6;border:1px solid var(--line);border-radius:11px;padding:10px;text-align:center}
body.dark .stat{background:#1c2f26}
.stat b{font-size:22px;display:block}
.pack{font-size:44px;text-align:center}
</style>
</head>
<body>
<header>
 <h1>🏆 WORLD CUP DESTINY</h1>
 <p>VOCÊ CONTROLA O DESTINO • 48 SELEÇÕES DA COPA 2026 • SUA COPA, SUAS REGRAS</p>
 <button class="secondary" id="darkToggle" style="margin-top:10px">🌙 Modo escuro</button>
</header>
<main>
<section id="authScreen" class="card">
 <h2>🌍 Bem-vindo ao jogo</h2>
 <p>Crie uma conta local ou entre para continuar seu progresso neste navegador.</p>
 <div class="row">
  <div><label for="username">Nome de usuário</label><input id="username" maxlength="24" autocomplete="username" placeholder="Seu nome"></div>
  <div><label for="password">Senha</label><input id="password" type="password" autocomplete="current-password" placeholder="Crie uma senha"></div>
 </div>
 <div class="row">
  <div><label for="language">Idioma / Language</label><select id="language"><option value="pt">Português</option><option value="en">English</option><option value="es">Español</option><option value="fr">Français</option><option value="de">Deutsch</option><option value="ja">日本語</option></select></div>
  <div><label for="livingCountry">País onde você vive</label><select id="livingCountry"></select></div>
 </div>
 <div class="row" style="margin-top:14px"><button class="primary" id="createAccount">Criar conta</button><button class="secondary" id="login">Entrar</button></div>
 <div id="authMessage" aria-live="polite"></div>
 <p class="small">Aviso: esta versão salva contas e progresso somente neste navegador. A senha é protegida por hash local, mas isso NÃO substitui autenticação segura em servidor. Não use uma senha importante ou reutilizada.</p>
</section>

<section id="gameScreen" class="hidden">
 <section class="card">
  <div class="row"><div><h2 id="welcome">Olá!</h2><p class="small" id="profileInfo"></p></div><div style="text-align:right"><strong>🪙 <span id="coins">0</span> moedas</strong><br><button class="secondary" id="logout" style="margin-top:8px">Sair da conta</button></div></div>
  <div class="notice" id="countryNotice"></div>
  <div class="notice" id="teamPanel">Você ainda não confirmou uma seleção.</div>
  <div id="squadStats"></div>
  <div style="text-align:center;padding:15px"><button class="play" id="playButton">▶ PLAY</button><p class="small">Comece sua jornada na Copa do Mundo</p></div>
  <div class="row" style="margin-top:6px">
    <button class="secondary" id="dailyBtn">🎁 Recompensa diária +100 🪙</button>
    <button class="secondary" id="packBtn">📦 Pacote de Lenda (200 🪙)</button>
    <button class="secondary" id="exportBtn">💾 Exportar progresso</button>
  </div>
  <div id="packResult" class="pack"></div>
 </section>

 <section id="setup" class="card hidden">
  <h2>1. Escolha sua seleção</h2><p class="small">Se o país onde você vive estiver entre os 48 participantes, ele será selecionado automaticamente. Você pode trocar.</p>
  <div id="countryGrid" class="grid"></div>
  <div class="notice" id="chosenTeam">Selecione uma seleção.</div>
  <button class="primary" id="confirmTeam">Confirmar seleção</button>
 </section>

 <section id="roster" class="card hidden">
  <h2>2. Monte sua seleção</h2>
  <p>Monte seu elenco grátis com os jogadores em atividade — a raridade agora só mostra o nível da carta, não o preço. Só os ídolos aposentados ou falecidos custam moedas (1.000 🪙). Neymar é grátis: ele está em atividade no Santos, só encerrou a carreira na Seleção Brasileira. Os níveis são notas de gameplay.</p>
  <div class="notice"><b>Elenco da Copa: até 26 jogadores.</b> Vender devolve 50% do preço. A força do time é a média dos 11 melhores do elenco (ou 70 se o elenco estiver vazio).</div><div class="notice"><b>Preços (v2.1):</b> todo jogador em atividade é <b>GRÁTIS</b> — 0 🪙, não importa a raridade. Só as lendas são pagas: <b>1.000 🪙</b> cada. São 27 lendas aposentadas ou falecidas (Pelé, Maradona, Cruyff, Beckenbauer, Yashin, Ronaldo, Ronaldinho, Zidane, Maldini, Buffon e outras). Os níveis são notas de gameplay criadas para o jogo, não notas oficiais.</div><div class="row"><div><label for="playerSearch">Buscar jogador</label><input id="playerSearch" placeholder="Nome, posição ou país..."></div><div><label for="rarityFilter">Raridade</label><select id="rarityFilter"><option value="all">Todas</option><option>Comum</option><option>Raro</option><option>Épico</option><option>Lendário</option></select></div><div><label for="posFilter">Posição</label><select id="posFilter"><option value="all">Todas</option><option>Goleiro</option><option>Zagueiro</option><option>Lateral</option><option>Volante</option><option>Meio-campo</option><option>Meia-atacante</option><option>Ponta</option><option>Atacante</option></select></div>
  <div><label for="sortBy">Ordenar por</label><select id="sortBy"><option value="rating">Maior nível</option><option value="priceAsc">Menor preço</option><option value="priceDesc">Maior preço</option><option value="name">Nome A–Z</option></select></div>
  <div><label for="statusFilter">Categoria</label><select id="statusFilter"><option value="all">Todos</option><option value="Atual">Seleções atuais</option><option value="Ídolo">Ídolos</option><option value="Ídolo — fora da Seleção">Ídolos fora da Seleção</option><option value="Fora das 48 seleções">Fora das 48 seleções</option></select></div></div>
  <div id="playerCatalog" class="grid" style="margin-top:12px"></div>
  <h3>⭐ Seu elenco</h3><div id="myRoster" class="grid"></div><h3>🆓 Time de descoberta</h3><p class="small">Jogador : clube onde foi revelado/descoberto. Ex.: <b>Neymar: Santos</b>. São 11 jogadores reais em atividade, todos grátis — toque em "Adicionar grátis" para montar seu time inicial.</p><div id="discoveryTeam" class="grid"></div>
 </section>

 <section id="matchSection" class="card hidden">
  <h2>3. Simulador de partidas</h2>
  <p class="small">Você escreve a história e define o placar. Registre jogos da sua seleção ou de qualquer outra seleção.</p>
  <div class="row"><div><label for="stage">Fase</label><select id="stage"><option>Fase de grupos</option><option>16 avos de final</option><option>Oitavas de final</option><option>Quartas de final</option><option>Semifinal</option><option>Disputa de terceiro lugar</option><option>Grande final</option></select></div><div><label for="round">Grupo / rodada</label><input id="round" placeholder="Ex.: Grupo A — rodada 1"></div></div>
  <div class="score"><div><label for="home">Seleção 1</label><select id="home"></select><label for="homeScore">Gols</label><input id="homeScore" type="number" min="0" max="99" value="2"></div><span>VS</span><div><label for="away">Seleção 2</label><select id="away"></select><label for="awayScore">Gols</label><input id="awayScore" type="number" min="0" max="99" value="1"></div></div>
  <label for="story">O que aconteceu no jogo?</label><textarea id="story" placeholder="Conte os gols, defesas, viradas, expulsões e os melhores momentos..."></textarea>
  <div class="row" style="margin-top:12px">
    <button class="primary" id="saveMatch">⚽ Salvar resultado</button>
    <button class="secondary" id="simBtn">🎲 Simular partida (força do elenco)</button>
  </div>
  <p class="small">Simular usa a força do seu elenco + a força base das seleções e gera placar, artilheiros e uma história automática. Você pode editar a história antes de salvar.</p><div id="matchMessage"></div>
 </section>

 <section class="card">
  <div class="tabs"><button class="secondary active" data-tab="history">📋 Histórico</button><button class="secondary" data-tab="table">📊 Classificação</button><button class="secondary" data-tab="account">👤 Minha conta</button><button class="secondary" data-tab="groups">🏟️ Grupos A–L</button></div>
  <div id="history" class="tabcontent" style="margin-top:16px"><h2>Resultados registrados</h2><div id="matches"></div></div>
  <div id="table" class="tabcontent hidden" style="margin-top:16px"><h2>Classificação geral</h2><div style="overflow:auto"><table><thead><tr><th>#</th><th>Seleção</th><th>J</th><th>V</th><th>E</th><th>D</th><th>SG</th><th>Pts</th></tr></thead><tbody id="standings"></tbody></table></div></div>
  <div id="groups" class="tabcontent hidden" style="margin-top:16px"><h2>Grupos da Copa 2026</h2><p class="small">12 grupos de 4 seleções. A classificação de cada grupo é calculada das partidas que você registrar.</p><div id="groupTables"></div></div>
  <div id="account" class="tabcontent hidden" style="margin-top:16px"><h2>Memória desta conta</h2><p class="small">O progresso é carregado quando você entra com esta conta neste mesmo navegador.</p><div id="accountMemory" class="notice"></div><div class="row" style="margin:10px 0"><button class="secondary" id="importBtn">📥 Importar backup (.json)</button><input type="file" id="importFile" accept=".json" class="hidden"></div>
  <div class="row"><button class="secondary" id="resetProgress">↺ Zerar partidas e elenco (manter conta)</button></div>
  <div style="margin-top:12px"><button class="danger" id="deleteAccount">Apagar esta conta e todo o progresso</button></div></div>
 </section>
</section>

<section class="card" id="rules">
 <h2>📜 Regras do jogo</h2>
 <ol><li>Crie uma conta e escolha o idioma e o país onde vive.</li><li>Se a seleção do país onde você vive participar da Copa, ela começa pré-selecionada.</li><li>Escolha sua seleção e monte o elenco contratando jogadores com moedas.</li><li>Você começa com 150 moedas. Todo jogador em atividade é grátis. Só as lendas aposentadas ou falecidas custam 1.000 moedas cada — as moedas servem para comprar essas lendas, no Pacote de Lenda ou na diária.</li><li>Todo jogador tem nível de gameplay de 1 a 100, incluindo goleiros, zagueiros, laterais, meio-campistas e atacantes.</li><li>Registre as partidas escrevendo os acontecimentos e definindo o placar final.</li><li>Você ganha 1 moeda por decisão considerada boa, registrada pelo botão de recompensa. Não é possível ganhar moedas repetindo a mesma recompensa da partida.</li><li>Vitória vale 3 pontos, empate 1 e derrota 0 na classificação geral.</li><li>Esta versão é local e individual. Para partidas online entre pessoas diferentes, será necessário um servidor.</li></ol>
 <p class="small">Importante: para evitar premiar automaticamente qualquer resultado, a recompensa por decisão boa deve ser concedida conscientemente pelo jogador nesta versão inicial.</p>
</section>
</main>
<div id="toast"></div>
<footer>WORLD CUP DESTINY v2.1 • Todos em atividade grátis • Só lendas pagas • Funciona 100% offline, só neste navegador</footer>
<script>
const countries=[
["🇩🇿","Argélia"],["🇦🇷","Argentina"],["🇦🇺","Austrália"],["🇦🇹","Áustria"],["🇧🇪","Bélgica"],["🇧🇦","Bósnia e Herzegovina"],["🇧🇷","Brasil"],["🇨🇻","Cabo Verde"],["🇨🇦","Canadá"],["🇨🇴","Colômbia"],["🇨🇩","República Democrática do Congo"],["🇨🇮","Costa do Marfim"],["🇭🇷","Croácia"],["🇨🇼","Curaçao"],["🇨🇿","República Tcheca"],["🇪🇨","Equador"],["🇪🇬","Egito"],["🏴󐁧󐁢󐁥󐁮󐁧󐁿","Inglaterra"],["🇫🇷","França"],["🇩🇪","Alemanha"],["🇬🇭","Gana"],["🇭🇹","Haiti"],["🇮🇷","Irã"],["🇮🇶","Iraque"],["🇯🇵","Japão"],["🇯🇴","Jordânia"],["🇰🇷","Coreia do Sul"],["🇲🇽","México"],["🇲🇦","Marrocos"],["🇳🇱","Holanda"],["🇳🇿","Nova Zelândia"],["🇳🇴","Noruega"],["🇵🇦","Panamá"],["🇵🇾","Paraguai"],["🇵🇹","Portugal"],["🇶🇦","Catar"],["🇸🇦","Arábia Saudita"],["🏴󐁧󐁢󐁳󐁣󐁴󐁿","Escócia"],["🇸🇳","Senegal"],["🇿🇦","África do Sul"],["🇪🇸","Espanha"],["🇸🇪","Suécia"],["🇨🇭","Suíça"],["🇹🇳","Tunísia"],["🇹🇷","Turquia"],["🇺🇾","Uruguai"],["🇺🇸","Estados Unidos"],["🇺🇿","Uzbequistão"]
];
const playerData = [["Alisson","Brasil","Goleiro",88,"Épico",650,"Atual"],["Ederson","Brasil","Goleiro",86,"Épico",650,"Atual"],["Marquinhos","Brasil","Zagueiro",87,"Épico",650,"Atual"],["Gabriel Magalhães","Brasil","Zagueiro",86,"Épico",650,"Atual"],["Éder Militão","Brasil","Zagueiro",85,"Épico",650,"Atual"],["Bruno Guimarães","Brasil","Meio-campo",86,"Épico",650,"Atual"],["Casemiro","Brasil","Volante",82,"Raro",380,"Atual"],["Vinícius Júnior","Brasil","Ponta",92,"Lendário",1000,"Atual"],["Raphinha","Brasil","Ponta",88,"Épico",650,"Atual"],["Rodrygo","Brasil","Atacante",87,"Épico",650,"Atual"],["Endrick","Brasil","Atacante",80,"Raro",380,"Atual"],["Lionel Messi","Argentina","Atacante",91,"Lendário",1000,"Atual"],["Emiliano Martínez","Argentina","Goleiro",88,"Épico",650,"Atual"],["Cristian Romero","Argentina","Zagueiro",86,"Épico",650,"Atual"],["Enzo Fernández","Argentina","Meio-campo",87,"Épico",650,"Atual"],["Alexis Mac Allister","Argentina","Meio-campo",87,"Épico",650,"Atual"],["Julián Álvarez","Argentina","Atacante",88,"Épico",650,"Atual"],["Lautaro Martínez","Argentina","Atacante",89,"Épico",650,"Atual"],["Kylian Mbappé","França","Atacante",96,"Lendário",1000,"Atual"],["Ousmane Dembélé","França","Ponta",90,"Lendário",1000,"Atual"],["Michael Olise","França","Ponta",87,"Épico",650,"Atual"],["Aurélien Tchouaméni","França","Volante",87,"Épico",650,"Atual"],["William Saliba","França","Zagueiro",90,"Lendário",1000,"Atual"],["Mike Maignan","França","Goleiro",89,"Épico",650,"Atual"],["Jude Bellingham","Inglaterra","Meio-campo",93,"Lendário",1000,"Atual"],["Harry Kane","Inglaterra","Atacante",91,"Lendário",1000,"Atual"],["Bukayo Saka","Inglaterra","Ponta",89,"Épico",650,"Atual"],["Declan Rice","Inglaterra","Volante",90,"Lendário",1000,"Atual"],["Phil Foden","Inglaterra","Meio-campo",88,"Épico",650,"Atual"],["Jordan Pickford","Inglaterra","Goleiro",85,"Épico",650,"Atual"],["Lamine Yamal","Espanha","Ponta",93,"Lendário",1000,"Atual"],["Pedri","Espanha","Meio-campo",90,"Lendário",1000,"Atual"],["Rodri","Espanha","Volante",92,"Lendário",1000,"Atual"],["Nico Williams","Espanha","Ponta",87,"Épico",650,"Atual"],["Dani Carvajal","Espanha","Lateral",85,"Épico",650,"Atual"],["Unai Simón","Espanha","Goleiro",86,"Épico",650,"Atual"],["Jamal Musiala","Alemanha","Meio-campo",91,"Lendário",1000,"Atual"],["Florian Wirtz","Alemanha","Meio-campo",92,"Lendário",1000,"Atual"],["Joshua Kimmich","Alemanha","Volante",89,"Épico",650,"Atual"],["Antonio Rüdiger","Alemanha","Zagueiro",88,"Épico",650,"Atual"],["Manuel Neuer","Alemanha","Goleiro",87,"Épico",650,"Atual"],["Virgil van Dijk","Holanda","Zagueiro",90,"Lendário",1000,"Atual"],["Frenkie de Jong","Holanda","Meio-campo",88,"Épico",650,"Atual"],["Cody Gakpo","Holanda","Atacante",86,"Épico",650,"Atual"],["Gianluigi Donnarumma","Itália","Goleiro",89,"Épico",650,"Atual"],["Nicolò Barella","Itália","Meio-campo",88,"Épico",650,"Atual"],["Federico Dimarco","Itália","Lateral",86,"Épico",650,"Atual"],["Cristiano Ronaldo","Portugal","Atacante",88,"Épico",650,"Atual"],["Bruno Fernandes","Portugal","Meio-campo",89,"Épico",650,"Atual"],["Bernardo Silva","Portugal","Meio-campo",88,"Épico",650,"Atual"],["Rúben Dias","Portugal","Zagueiro",88,"Épico",650,"Atual"],["Diogo Costa","Portugal","Goleiro",86,"Épico",650,"Atual"],["Achraf Hakimi","Marrocos","Lateral",88,"Épico",650,"Atual"],["Brahim Díaz","Marrocos","Meio-campo",85,"Épico",650,"Atual"],["Mohamed Salah","Egito","Ponta",90,"Lendário",1000,"Atual"],["Son Heung-min","Coreia do Sul","Atacante",87,"Épico",650,"Atual"],["Takefusa Kubo","Japão","Ponta",85,"Épico",650,"Atual"],["Christian Pulisic","Estados Unidos","Ponta",85,"Épico",650,"Atual"],["Alphonso Davies","Canadá","Lateral",86,"Épico",650,"Atual"],["Victor Osimhen","Nigéria","Atacante",88,"Épico",650,"Atual"],["Sadio Mané","Senegal","Ponta",85,"Épico",650,"Atual"],["André Onana","Camarões","Goleiro",82,"Raro",380,"Atual"],["Dominik Szoboszlai","Hungria","Meio-campo",86,"Épico",650,"Atual"],["Erling Haaland","Noruega","Atacante",94,"Lendário",1000,"Atual"],["Martin Ødegaard","Noruega","Meio-campo",89,"Épico",650,"Atual"],["Federico Valverde","Uruguai","Meio-campo",90,"Lendário",1000,"Atual"],["Darwin Núñez","Uruguai","Atacante",84,"Raro",380,"Atual"],["James Rodríguez","Colômbia","Meio-campo",83,"Raro",380,"Atual"],["Luis Díaz","Colômbia","Ponta",88,"Épico",650,"Atual"],["Keylor Navas","Costa Rica","Goleiro",80,"Raro",380,"Atual"],["Enner Valencia","Equador","Atacante",79,"Raro",380,"Atual"],["Mehdi Taremi","Irã","Atacante",82,"Raro",380,"Atual"],["Mathew Ryan","Austrália","Goleiro",78,"Raro",380,"Atual"],["Neymar","Brasil","Meia-atacante",89,"Lendário",1000,"Ídolo — fora da Seleção"],["Pelé","Brasil","Atacante",99,"Lendário",1000,"Ídolo"],["Diego Maradona","Argentina","Meia-atacante",98,"Lendário",1000,"Ídolo"],["Ronaldo Nazário","Brasil","Atacante",97,"Lendário",1000,"Ídolo"],["Ronaldinho Gaúcho","Brasil","Meia-atacante",96,"Lendário",1000,"Ídolo"],["Zinedine Zidane","França","Meio-campo",97,"Lendário",1000,"Ídolo"],["Johan Cruyff","Holanda","Atacante",97,"Lendário",1000,"Ídolo"],["Franz Beckenbauer","Alemanha","Zagueiro",97,"Lendário",1000,"Ídolo"],["Rivaldo","Brasil","Meia-atacante",94,"Lendário",1000,"Ídolo"],["Kaká","Brasil","Meia-atacante",93,"Lendário",1000,"Ídolo"],["Romário","Brasil","Atacante",96,"Lendário",1000,"Ídolo"],["Zico","Brasil","Meia-atacante",96,"Lendário",1000,"Ídolo"],["Cafu","Brasil","Lateral",95,"Lendário",1000,"Ídolo"],["Roberto Carlos","Brasil","Lateral",95,"Lendário",1000,"Ídolo"],["Paolo Maldini","Itália","Zagueiro",97,"Lendário",1000,"Ídolo"],["Gianluigi Buffon","Itália","Goleiro",96,"Lendário",1000,"Ídolo"],["Iker Casillas","Espanha","Goleiro",95,"Lendário",1000,"Ídolo"],["Lev Yashin","União Soviética","Goleiro",98,"Lendário",1000,"Ídolo"],["Manuel Neuer (Lenda)","Alemanha","Goleiro",96,"Lendário",1000,"Ídolo"],["Andrés Iniesta","Espanha","Meio-campo",96,"Lendário",1000,"Ídolo"],["Xavi","Espanha","Meio-campo",96,"Lendário",1000,"Ídolo"],["Thierry Henry","França","Atacante",96,"Lendário",1000,"Ídolo"],["David Beckham","Inglaterra","Meio-campo",93,"Lendário",1000,"Ídolo"],["Wayne Rooney","Inglaterra","Atacante",94,"Lendário",1000,"Ídolo"],["Luis Suárez","Uruguai","Atacante",94,"Lendário",1000,"Ídolo"],["Arjen Robben","Holanda","Ponta",94,"Lendário",1000,"Ídolo"],["Didier Drogba","Costa do Marfim","Atacante",93,"Lendário",1000,"Ídolo"],["Samuel Eto'o","Camarões","Atacante",94,"Lendário",1000,"Ídolo"],["goleiro de descoberta","Brasil","Goleiro",55,"Gratuito",0,"Descoberta"],["Defensor de descoberta","Brasil","Zagueiro",54,"Gratuito",0,"Descoberta"],["Meio-campista de descoberta","Brasil","Meio-campo",56,"Gratuito",0,"Descoberta"],["Atacante de descoberta","Brasil","Atacante",57,"Gratuito",0,"Descoberta"],["Jovem promessa","Portugal","Ponta",58,"Gratuito",0,"Descoberta"],["Jovem goleiro","Argentina","Goleiro",52,"Gratuito",0,"Descoberta"],["Lateral promissor","Japão","Lateral",53,"Gratuito",0,"Descoberta"],["Volante promissor","Marrocos","Volante",55,"Gratuito",0,"Descoberta"],["Reserva da base A","Brasil","Meio-campo",48,"Comum",150,"Atual"],["Reserva da base B","México","Zagueiro",46,"Comum",150,"Atual"],["Jovem reserva C","Canadá","Atacante",43,"Comum",150,"Atual"],["Goleiro reserva D","Catar","Goleiro",49,"Comum",150,"Atual"]];
// Reforços de jogadores das 48 seleções classificadas para a Copa de 2026.
const extraPlayerData=[
  ["Luca Zidane", "Argélia", "Goleiro", 78, "Raro", 380, "Atual"],
  ["Rayan Aït-Nouri", "Argélia", "Lateral", 85, "Épico", 650, "Atual"],
  ["Riyad Mahrez", "Argélia", "Ponta", 86, "Épico", 650, "Atual"],
  ["Mohamed Amoura", "Argélia", "Atacante", 84, "Raro", 380, "Atual"],
  ["Gerónimo Rulli", "Argentina", "Goleiro", 82, "Raro", 380, "Atual"],
  ["Nahuel Molina", "Argentina", "Lateral", 84, "Raro", 380, "Atual"],
  ["Rodrigo De Paul", "Argentina", "Meio-campo", 86, "Épico", 650, "Atual"],
  ["Nicolás Paz", "Argentina", "Meia-atacante", 82, "Raro", 380, "Atual"],
  ["Mathew Ryan", "Austrália", "Goleiro", 78, "Raro", 380, "Atual"],
  ["Harry Souttar", "Austrália", "Zagueiro", 79, "Raro", 380, "Atual"],
  ["Jackson Irvine", "Austrália", "Meio-campo", 79, "Raro", 380, "Atual"],
  ["Nestory Irankunda", "Austrália", "Ponta", 78, "Raro", 380, "Atual"],
  ["Patrick Pentz", "Áustria", "Goleiro", 79, "Raro", 380, "Atual"],
  ["David Alaba", "Áustria", "Zagueiro", 84, "Raro", 380, "Atual"],
  ["Konrad Laimer", "Áustria", "Volante", 85, "Épico", 650, "Atual"],
  ["Christoph Baumgartner", "Áustria", "Meio-campo", 84, "Raro", 380, "Atual"],
  ["Thibaut Courtois", "Bélgica", "Goleiro", 90, "Lendário", 1000, "Atual"],
  ["Kevin De Bruyne", "Bélgica", "Meio-campo", 91, "Lendário", 1000, "Atual"],
  ["Jérémy Doku", "Bélgica", "Ponta", 87, "Épico", 650, "Atual"],
  ["Romelu Lukaku", "Bélgica", "Atacante", 84, "Raro", 380, "Atual"],
  ["Nikola Vasilj", "Bósnia e Herzegovina", "Goleiro", 77, "Comum", 220, "Atual"],
  ["Amar Dedic", "Bósnia e Herzegovina", "Lateral", 80, "Raro", 380, "Atual"],
  ["Amir Hadziahmetovic", "Bósnia e Herzegovina", "Meio-campo", 78, "Raro", 380, "Atual"],
  ["Edin Dzeko", "Bósnia e Herzegovina", "Atacante", 82, "Raro", 380, "Atual"],
  ["Weverton", "Brasil", "Goleiro", 80, "Raro", 380, "Atual"],
  ["Wesley", "Brasil", "Lateral", 82, "Raro", 380, "Atual"],
  ["Lucas Paquetá", "Brasil", "Meio-campo", 85, "Épico", 650, "Atual"],
  ["Matheus Cunha", "Brasil", "Atacante", 86, "Épico", 650, "Atual"],
  ["Vozinha", "Cabo Verde", "Goleiro", 76, "Comum", 220, "Atual"],
  ["Logan Costa", "Cabo Verde", "Zagueiro", 78, "Raro", 380, "Atual"],
  ["Jamiro Monteiro", "Cabo Verde", "Meio-campo", 77, "Comum", 220, "Atual"],
  ["Ryan Mendes", "Cabo Verde", "Ponta", 78, "Raro", 380, "Atual"],
  ["Dayne St. Clair", "Canadá", "Goleiro", 78, "Raro", 380, "Atual"],
  ["Moïse Bombito", "Canadá", "Zagueiro", 79, "Raro", 380, "Atual"],
  ["Stephen Eustáquio", "Canadá", "Meio-campo", 82, "Raro", 380, "Atual"],
  ["Jonathan David", "Canadá", "Atacante", 86, "Épico", 650, "Atual"],
  ["Camilo Vargas", "Colômbia", "Goleiro", 81, "Raro", 380, "Atual"],
  ["Daniel Muñoz", "Colômbia", "Lateral", 83, "Raro", 380, "Atual"],
  ["Richard Ríos", "Colômbia", "Meio-campo", 82, "Raro", 380, "Atual"],
  ["Jhon Córdoba", "Colômbia", "Atacante", 81, "Raro", 380, "Atual"],
  ["Lionel Mpasi", "República Democrática do Congo", "Goleiro", 76, "Comum", 220, "Atual"],
  ["Aaron Wan-Bissaka", "República Democrática do Congo", "Lateral", 82, "Raro", 380, "Atual"],
  ["Noah Sadiki", "República Democrática do Congo", "Meio-campo", 80, "Raro", 380, "Atual"],
  ["Yoane Wissa", "República Democrática do Congo", "Atacante", 84, "Raro", 380, "Atual"],
  ["Yahia Fofana", "Costa do Marfim", "Goleiro", 79, "Raro", 380, "Atual"],
  ["Ousmane Diomande", "Costa do Marfim", "Zagueiro", 84, "Raro", 380, "Atual"],
  ["Franck Kessié", "Costa do Marfim", "Meio-campo", 83, "Raro", 380, "Atual"],
  ["Amad Diallo", "Costa do Marfim", "Ponta", 85, "Épico", 650, "Atual"],
  ["Dominik Livaković", "Croácia", "Goleiro", 83, "Raro", 380, "Atual"],
  ["Joško Gvardiol", "Croácia", "Zagueiro", 89, "Épico", 650, "Atual"],
  ["Luka Modrić", "Croácia", "Meio-campo", 86, "Épico", 650, "Atual"],
  ["Andrej Kramarić", "Croácia", "Atacante", 82, "Raro", 380, "Atual"],
  ["Eloy Room", "Curaçao", "Goleiro", 73, "Comum", 220, "Atual"],
  ["Riechedly Bazoer", "Curaçao", "Zagueiro", 76, "Comum", 220, "Atual"],
  ["Leandro Bacuna", "Curaçao", "Meio-campo", 76, "Comum", 220, "Atual"],
  ["Jürgen Locadia", "Curaçao", "Atacante", 77, "Comum", 220, "Atual"],
  ["Matej Kovář", "República Tcheca", "Goleiro", 79, "Raro", 380, "Atual"],
  ["Vladimír Coufal", "República Tcheca", "Lateral", 80, "Raro", 380, "Atual"],
  ["Tomáš Souček", "República Tcheca", "Volante", 83, "Raro", 380, "Atual"],
  ["Patrik Schick", "República Tcheca", "Atacante", 84, "Raro", 380, "Atual"],
  ["Hernán Galíndez", "Equador", "Goleiro", 78, "Raro", 380, "Atual"],
  ["Piero Hincapié", "Equador", "Zagueiro", 86, "Épico", 650, "Atual"],
  ["Moisés Caicedo", "Equador", "Volante", 88, "Épico", 650, "Atual"],
  ["Gonzalo Plata", "Equador", "Ponta", 82, "Raro", 380, "Atual"],
  ["Mohamed El Shenawy", "Egito", "Goleiro", 79, "Raro", 380, "Atual"],
  ["Mohamed Abdelmonem", "Egito", "Zagueiro", 80, "Raro", 380, "Atual"],
  ["Emam Ashour", "Egito", "Meio-campo", 81, "Raro", 380, "Atual"],
  ["Omar Marmoush", "Egito", "Atacante", 88, "Épico", 650, "Atual"],
  ["Dean Henderson", "Inglaterra", "Goleiro", 83, "Raro", 380, "Atual"],
  ["Reece James", "Inglaterra", "Lateral", 85, "Épico", 650, "Atual"],
  ["Morgan Rogers", "Inglaterra", "Meia-atacante", 86, "Épico", 650, "Atual"],
  ["Ollie Watkins", "Inglaterra", "Atacante", 85, "Épico", 650, "Atual"],
  ["Brice Samba", "França", "Goleiro", 82, "Raro", 380, "Atual"],
  ["Dayot Upamecano", "França", "Zagueiro", 87, "Épico", 650, "Atual"],
  ["Warren Zaïre-Emery", "França", "Meio-campo", 85, "Épico", 650, "Atual"],
  ["Bradley Barcola", "França", "Ponta", 86, "Épico", 650, "Atual"],
  ["Oliver Baumann", "Alemanha", "Goleiro", 83, "Raro", 380, "Atual"],
  ["Nico Schlotterbeck", "Alemanha", "Zagueiro", 86, "Épico", 650, "Atual"],
  ["Florian Wirtz", "Alemanha", "Meia-atacante", 92, "Lendário", 1000, "Atual"],
  ["Kai Havertz", "Alemanha", "Atacante", 87, "Épico", 650, "Atual"],
  ["Lawrence Ati-Zigi", "Gana", "Goleiro", 77, "Comum", 220, "Atual"],
  ["Alidu Seidu", "Gana", "Lateral", 78, "Raro", 380, "Atual"],
  ["Thomas Partey", "Gana", "Volante", 82, "Raro", 380, "Atual"],
  ["Antoine Semenyo", "Gana", "Atacante", 85, "Épico", 650, "Atual"],
  ["Johnny Placide", "Haiti", "Goleiro", 75, "Comum", 220, "Atual"],
  ["Jean-Kevin Duverne", "Haiti", "Zagueiro", 76, "Comum", 220, "Atual"],
  ["Jeanricner Bellegarde", "Haiti", "Meio-campo", 79, "Raro", 380, "Atual"],
  ["Duckens Nazon", "Haiti", "Atacante", 77, "Comum", 220, "Atual"],
  ["Alireza Beiranvand", "Irã", "Goleiro", 80, "Raro", 380, "Atual"],
  ["Milad Mohammadi", "Irã", "Lateral", 78, "Raro", 380, "Atual"],
  ["Saman Ghoddos", "Irã", "Meio-campo", 78, "Raro", 380, "Atual"],
  ["Mehdi Taremi", "Irã", "Atacante", 84, "Raro", 380, "Atual"],
  ["Jalal Hassan", "Iraque", "Goleiro", 76, "Comum", 220, "Atual"],
  ["Merchas Doski", "Iraque", "Lateral", 77, "Comum", 220, "Atual"],
  ["Zidane Iqbal", "Iraque", "Meio-campo", 78, "Raro", 380, "Atual"],
  ["Aymen Hussein", "Iraque", "Atacante", 77, "Comum", 220, "Atual"],
  ["Zion Suzuki", "Japão", "Goleiro", 82, "Raro", 380, "Atual"],
  ["Takehiro Tomiyasu", "Japão", "Zagueiro", 84, "Raro", 380, "Atual"],
  ["Daichi Kamada", "Japão", "Meio-campo", 83, "Raro", 380, "Atual"],
  ["Ayase Ueda", "Japão", "Atacante", 82, "Raro", 380, "Atual"],
  ["Yazid Abulaila", "Jordânia", "Goleiro", 75, "Comum", 220, "Atual"],
  ["Yazan Al Arab", "Jordânia", "Zagueiro", 77, "Comum", 220, "Atual"],
  ["Mousa Al Tamari", "Jordânia", "Ponta", 81, "Raro", 380, "Atual"],
  ["Ali Olwan", "Jordânia", "Atacante", 77, "Comum", 220, "Atual"],
  ["Jo Hyeon-woo", "Coreia do Sul", "Goleiro", 80, "Raro", 380, "Atual"],
  ["Kim Min-jae", "Coreia do Sul", "Zagueiro", 87, "Épico", 650, "Atual"],
  ["Lee Kang-in", "Coreia do Sul", "Meia-atacante", 86, "Épico", 650, "Atual"],
  ["Hwang Hee-chan", "Coreia do Sul", "Atacante", 82, "Raro", 380, "Atual"],
  ["Guillermo Ochoa", "México", "Goleiro", 80, "Raro", 380, "Atual"],
  ["Johan Vásquez", "México", "Zagueiro", 81, "Raro", 380, "Atual"],
  ["Edson Álvarez", "México", "Volante", 83, "Raro", 380, "Atual"],
  ["Santiago Giménez", "México", "Atacante", 84, "Raro", 380, "Atual"],
  ["Yassine Bounou", "Marrocos", "Goleiro", 86, "Épico", 650, "Atual"],
  ["Noussair Mazraoui", "Marrocos", "Lateral", 85, "Épico", 650, "Atual"],
  ["Sofyan Amrabat", "Marrocos", "Volante", 82, "Raro", 380, "Atual"],
  ["Brahim Díaz", "Marrocos", "Meia-atacante", 85, "Épico", 650, "Atual"],
  ["Bart Verbruggen", "Holanda", "Goleiro", 84, "Raro", 380, "Atual"],
  ["Nathan Aké", "Holanda", "Zagueiro", 85, "Épico", 650, "Atual"],
  ["Tijjani Reijnders", "Holanda", "Meio-campo", 87, "Épico", 650, "Atual"],
  ["Memphis Depay", "Holanda", "Atacante", 83, "Raro", 380, "Atual"],
  ["Max Crocombe", "Nova Zelândia", "Goleiro", 74, "Comum", 220, "Atual"],
  ["Chris Wood", "Nova Zelândia", "Atacante", 81, "Raro", 380, "Atual"],
  ["Liberato Cacace", "Nova Zelândia", "Lateral", 77, "Comum", 220, "Atual"],
  ["Sarpreet Singh", "Nova Zelândia", "Meio-campo", 76, "Comum", 220, "Atual"],
  ["Ørjan Nyland", "Noruega", "Goleiro", 78, "Raro", 380, "Atual"],
  ["Kristoffer Ajer", "Noruega", "Zagueiro", 81, "Raro", 380, "Atual"],
  ["Martin Ødegaard", "Noruega", "Meio-campo", 89, "Épico", 650, "Atual"],
  ["Erling Haaland", "Noruega", "Atacante", 94, "Lendário", 1000, "Atual"],
  ["Orlando Mosquera", "Panamá", "Goleiro", 75, "Comum", 220, "Atual"],
  ["Amir Murillo", "Panamá", "Lateral", 79, "Raro", 380, "Atual"],
  ["Adalberto Carrasquilla", "Panamá", "Meio-campo", 81, "Raro", 380, "Atual"],
  ["Ismael Díaz", "Panamá", "Atacante", 78, "Raro", 380, "Atual"],
  ["Gatito Fernández", "Paraguai", "Goleiro", 78, "Raro", 380, "Atual"],
  ["Gustavo Gómez", "Paraguai", "Zagueiro", 84, "Raro", 380, "Atual"],
  ["Miguel Almirón", "Paraguai", "Meio-campo", 82, "Raro", 380, "Atual"],
  ["Julio Enciso", "Paraguai", "Atacante", 83, "Raro", 380, "Atual"],
  ["José Sá", "Portugal", "Goleiro", 82, "Raro", 380, "Atual"],
  ["Nuno Mendes", "Portugal", "Lateral", 88, "Épico", 650, "Atual"],
  ["Vitinha", "Portugal", "Meio-campo", 89, "Épico", 650, "Atual"],
  ["Rafael Leão", "Portugal", "Ponta", 88, "Épico", 650, "Atual"],
  ["Meshaal Barsham", "Catar", "Goleiro", 76, "Comum", 220, "Atual"],
  ["Pedro Miguel", "Catar", "Zagueiro", 75, "Comum", 220, "Atual"],
  ["Akram Afif", "Catar", "Ponta", 82, "Raro", 380, "Atual"],
  ["Almoez Ali", "Catar", "Atacante", 80, "Raro", 380, "Atual"],
  ["Nawaf Al Aqidi", "Arábia Saudita", "Goleiro", 76, "Comum", 220, "Atual"],
  ["Saud Abdulhamid", "Arábia Saudita", "Lateral", 79, "Raro", 380, "Atual"],
  ["Mohamed Kanno", "Arábia Saudita", "Meio-campo", 78, "Raro", 380, "Atual"],
  ["Salem Al Dawsari", "Arábia Saudita", "Ponta", 83, "Raro", 380, "Atual"],
  ["Angus Gunn", "Escócia", "Goleiro", 78, "Raro", 380, "Atual"],
  ["Andy Robertson", "Escócia", "Lateral", 85, "Épico", 650, "Atual"],
  ["John McGinn", "Escócia", "Meio-campo", 84, "Raro", 380, "Atual"],
  ["Scott McTominay", "Escócia", "Atacante", 85, "Épico", 650, "Atual"],
  ["Édouard Mendy", "Senegal", "Goleiro", 83, "Raro", 380, "Atual"],
  ["Kalidou Koulibaly", "Senegal", "Zagueiro", 84, "Raro", 380, "Atual"],
  ["Pape Matar Sarr", "Senegal", "Meio-campo", 83, "Raro", 380, "Atual"],
  ["Nicolas Jackson", "Senegal", "Atacante", 84, "Raro", 380, "Atual"],
  ["Ronwen Williams", "África do Sul", "Goleiro", 81, "Raro", 380, "Atual"],
  ["Khuliso Mudau", "África do Sul", "Lateral", 77, "Comum", 220, "Atual"],
  ["Teboho Mokoena", "África do Sul", "Meio-campo", 80, "Raro", 380, "Atual"],
  ["Lyle Foster", "África do Sul", "Atacante", 79, "Raro", 380, "Atual"],
  ["David Raya", "Espanha", "Goleiro", 88, "Épico", 650, "Atual"],
  ["Pau Cubarsí", "Espanha", "Zagueiro", 86, "Épico", 650, "Atual"],
  ["Mikel Merino", "Espanha", "Meio-campo", 85, "Épico", 650, "Atual"],
  ["Mikel Oyarzabal", "Espanha", "Atacante", 86, "Épico", 650, "Atual"],
  ["Viktor Johansson", "Suécia", "Goleiro", 77, "Comum", 220, "Atual"],
  ["Victor Lindelöf", "Suécia", "Zagueiro", 80, "Raro", 380, "Atual"],
  ["Dejan Kulusevski", "Suécia", "Meia-atacante", 86, "Épico", 650, "Atual"],
  ["Alexander Isak", "Suécia", "Atacante", 88, "Épico", 650, "Atual"],
  ["Gregor Kobel", "Suíça", "Goleiro", 87, "Épico", 650, "Atual"],
  ["Manuel Akanji", "Suíça", "Zagueiro", 85, "Épico", 650, "Atual"],
  ["Granit Xhaka", "Suíça", "Meio-campo", 85, "Épico", 650, "Atual"],
  ["Breel Embolo", "Suíça", "Atacante", 82, "Raro", 380, "Atual"],
  ["Aymen Dahmen", "Tunísia", "Goleiro", 77, "Comum", 220, "Atual"],
  ["Montassar Talbi", "Tunísia", "Zagueiro", 79, "Raro", 380, "Atual"],
  ["Hannibal Mejbri", "Tunísia", "Meio-campo", 80, "Raro", 380, "Atual"],
  ["Elias Saad", "Tunísia", "Ponta", 78, "Raro", 380, "Atual"],
  ["Altay Bayındır", "Turquia", "Goleiro", 78, "Raro", 380, "Atual"],
  ["Merih Demiral", "Turquia", "Zagueiro", 82, "Raro", 380, "Atual"],
  ["Hakan Çalhanoğlu", "Turquia", "Meio-campo", 88, "Épico", 650, "Atual"],
  ["Arda Güler", "Turquia", "Meia-atacante", 87, "Épico", 650, "Atual"],
  ["Sergio Rochet", "Uruguai", "Goleiro", 82, "Raro", 380, "Atual"],
  ["Ronald Araújo", "Uruguai", "Zagueiro", 87, "Épico", 650, "Atual"],
  ["Manuel Ugarte", "Uruguai", "Volante", 84, "Raro", 380, "Atual"],
  ["Giorgian de Arrascaeta", "Uruguai", "Meia-atacante", 86, "Épico", 650, "Atual"],
  ["Matt Turner", "Estados Unidos", "Goleiro", 79, "Raro", 380, "Atual"],
  ["Chris Richards", "Estados Unidos", "Zagueiro", 82, "Raro", 380, "Atual"],
  ["Weston McKennie", "Estados Unidos", "Meio-campo", 83, "Raro", 380, "Atual"],
  ["Folarin Balogun", "Estados Unidos", "Atacante", 82, "Raro", 380, "Atual"],
  ["Utkir Yusupov", "Uzbequistão", "Goleiro", 76, "Comum", 220, "Atual"],
  ["Abdukodir Khusanov", "Uzbequistão", "Zagueiro", 82, "Raro", 380, "Atual"],
  ["Abbosbek Fayzullaev", "Uzbequistão", "Meio-campo", 81, "Raro", 380, "Atual"],
  ["Eldor Shomurodov", "Uzbequistão", "Atacante", 80, "Raro", 380, "Atual"]
];
for(const p of extraPlayerData){if(!playerData.some(existing=>existing[0]===p[0]))playerData.push(p);}
// v2: remove duplicatas por nome (fica a maior nota)
{const seen=new Map();for(const p of playerData){if(!seen.has(p[0])||p[3]>seen.get(p[0])[3])seen.set(p[0],p);}playerData.length=0;playerData.push(...seen.values());}
// v2.1: cartas genéricas Gratuito removidas — Time de Descoberta agora é de jogadores reais
for(let i=playerData.length-1;i>=0;i--) if(playerData[i][4]==="Gratuito") playerData.splice(i,1);
// Jogadores de países que não estão entre os 48 participantes permanecem no catálogo,
// mas ficam identificados separadamente; preços e raridades originais são preservados.
playerData.forEach(p=>{if(p[6]==="Atual"&&!countries.some(c=>c[1]===p[1]))p[6]="Fora das 48 seleções";});

const $=id=>document.getElementById(id);
let current=null, selectedCountry="", confirmed=false;
const rarityClass=r=>({"Gratuito":"common","Comum":"common","Raro":"rare","Épico":"epic","Lendário":"legendary"}[r]||"common");
function storageKey(name){return "wcd_user_"+name.toLowerCase()}
function save(){if(current)localStorage.setItem(storageKey(current.username),JSON.stringify(current))}
function showMessage(id,msg,ok=false){$(id).innerHTML='<div class="'+(ok?'notice':'notice')+'">'+msg+'</div>'}
function safeText(s){return String(s).replace(/[&<>"']/g,c=>({'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c]))}
function renderCountries(){
 $("countryGrid").innerHTML=countries.map(([flag,name])=>`<button class="country ${selectedCountry===name?'selected':''}" data-country="${name}"><span class="flag">${flag}</span>${name}</button>`).join("");
 $("countryGrid").querySelectorAll("button").forEach(b=>b.onclick=()=>{selectedCountry=b.dataset.country;renderCountries();$("chosenTeam").textContent="Seleção escolhida: "+selectedCountry});
}
function renderPlayerOptions(){
 const opts=countries.map(c=>`<option>${c[1]}</option>`).join("");
 $("home").innerHTML=opts;$("away").innerHTML=opts;$("away").value="Alemanha";
}
function render(){
 if(!current)return;
 $("authScreen").classList.add("hidden");$("gameScreen").classList.remove("hidden");
 $("welcome").textContent="Olá, "+current.username+"!";
 $("profileInfo").textContent="Idioma: "+current.language+" • País onde vive: "+current.livingCountry;
 $("coins").textContent=current.coins;
 $("countryNotice").textContent=current.team?"Sua seleção: "+current.team:"Escolha sua seleção para começar.";
 const tp=$("teamPanel"); if(tp) tp.textContent=current.team?`Você controla ${current.team}. Elenco: ${current.roster.length} jogador(es). Partidas registradas: ${current.matches.length}.`:"Você ainda não confirmou uma seleção.";
 const ss=$("squadStats"); if(ss){const s=teamStrength(); ss.innerHTML=`<div class="statgrid"><div class="stat"><b>${s.overall}</b>Força do time</div><div class="stat"><b>${current.roster.length}/26</b>Elenco</div><div class="stat"><b>${current.matches.filter(m=>m.home===current.team||m.away===current.team).length}</b>Jogos da sua seleção</div><div class="stat"><b>${winsOf(current.team)}</b>Vitórias da sua seleção</div></div><div class="small">Força: ${s.overall}/100 • Ataque ${s.atk} • Defesa ${s.def} <span class="pill">Média dos 11 melhores: ${s.avg11}</span></div><div class="bar"><i style="width:${s.overall}%"></i></div>`;}
 renderGroups();
 $("accountMemory").textContent=`Conta: ${current.username} | Seleção: ${current.team||"não escolhida"} | Moedas: ${current.coins} | Jogadores: ${current.roster.length} | Partidas: ${current.matches.length}`;
 $("matches").innerHTML=current.matches.length?current.matches.slice().reverse().map(m=>`<article class="match"><div class="matchtop"><span>${safeText(m.stage)}${m.round?' • '+safeText(m.round):''}</span><span>${safeText(m.date)}</span></div><div class="result">${safeText(m.home)} ${m.a} × ${m.b} ${safeText(m.away)}</div><p>${safeText(m.story)}</p><button class="secondary reward" data-id="${m.id}" ${m.rewarded?'disabled':''}>${m.rewarded?'✓ Recompensa recebida':'🪙 Receber 1 moeda por boa decisão'}</button> <button class="danger delMatch" data-id="${m.id}">🗑️ Apagar</button></article>`).join(""):'<p class="muted">Nenhuma partida registrada ainda.</p>';
 document.querySelectorAll(".reward").forEach(b=>b.onclick=()=>{let m=current.matches.find(x=>x.id===b.dataset.id);if(m&&!m.rewarded){m.rewarded=true;current.coins++;save();render()}});
 document.querySelectorAll(".delMatch").forEach(b=>b.onclick=()=>{if(confirm("Apagar esta partida do histórico?")){current.matches=current.matches.filter(x=>x.id!==b.dataset.id);save();render();}});
 const stats=countries.map(c=>({name:c[1],j:0,v:0,e:0,d:0,gp:0,gc:0,pts:0}));
 current.matches.forEach(m=>{let h=stats.find(s=>s.name===m.home),a=stats.find(s=>s.name===m.away);if(!h||!a)return;h.j++;a.j++;h.gp+=m.a;h.gc+=m.b;a.gp+=m.b;a.gc+=m.a;if(m.a>m.b){h.v++;a.d++;h.pts+=3}else if(m.a<m.b){a.v++;h.d++;a.pts+=3}else{h.e++;a.e++;h.pts++;a.pts++}});
 stats.sort((a,b)=>b.pts-a.pts||(b.gp-b.gc)-(a.gp-a.gc)||b.gp-a.gp);
 $("standings").innerHTML=stats.filter(s=>s.j).map((s,i)=>`<tr><td>${i+1}</td><td>${safeText(s.name)}</td><td>${s.j}</td><td>${s.v}</td><td>${s.e}</td><td>${s.d}</td><td>${s.gp-s.gc}</td><td><b>${s.pts}</b></td></tr>`).join("")||'<tr><td colspan="8">Registre partidas para montar a classificação.</td></tr>';
 $("myRoster").innerHTML=current.roster.length?current.roster.map(n=>{let p=playerData.find(x=>x[0]===n);return `<div class="player"><strong>${safeText(n)}</strong><span class="small">${p?safeText(p[1])+' • '+safeText(p[2]):''}</span><br>${p?`<span class="tag">${p[3]}/100 • ${safeText(p[4])}</span>`:''}<br><button class="secondary sell" data-name="${safeText(n)}" style="margin-top:8px">Vender (+${p?Math.floor(effPrice(p)/2):0} 🪙)</button></div>`}).join(""):'<p class="muted">Você ainda não contratou jogadores.</p>';
 document.querySelectorAll(".sell").forEach(b=>b.onclick=()=>{let p=playerData.find(x=>x[0]===b.dataset.name); if(p){current.coins+=Math.floor(effPrice(p)/2); current.roster=current.roster.filter(n=>n!==p[0]); save(); render(); toast("Vendido: "+p[0]+" por "+Math.floor(effPrice(p)/2)+" moedas.");}});
 renderDiscovery();
 renderCatalog();
}
function renderCatalog(){
 if(!current)return;
 const q=$("playerSearch").value.toLowerCase(),r=$("rarityFilter").value;
 const category=$("statusFilter")?$("statusFilter").value:"all";
 const pos=$("posFilter")?$("posFilter").value:"all";
 const sortBy=$("sortBy")?$("sortBy").value:"rating";
 const owned=current.roster;
 let list=playerData.filter(p=>
   (p[0].toLowerCase().includes(q)||p[1].toLowerCase().includes(q)||p[2].toLowerCase().includes(q)) &&
   (r==="all"||p[4]===r) &&
   (pos==="all"||p[2]===pos) &&
   (category==="all" || (category==="Ídolo" ? p[6]==="Ídolo" : category==="Ídolo — fora da Seleção" ? p[6]==="Ídolo — fora da Seleção" : p[6]===category))
 );
 list=list.slice().sort((a,b)=> sortBy==="name"?a[0].localeCompare(b[0],"pt-BR"): sortBy==="priceAsc"?effPrice(a)-effPrice(b): sortBy==="priceDesc"?effPrice(b)-effPrice(a): b[3]-a[3]);
 $("playerCatalog").innerHTML=list.map(p=>{
   let ownedAlready=owned.includes(p[0]), price=effPrice(p), label=p[6]==="Atual"?"Seleção atual":p[6];
   return `<div class="player"><strong>${safeText(p[0])}</strong><span class="small">${safeText(p[1])} • ${safeText(p[2])}</span><br><span class="tag">${p[3]}/100</span> <span class="tag ${rarityClass(p[4])}">${safeText(p[4])}</span>${DISCOVERY_CLUBS[p[0]]?` <span class="tag">Revelado no ${safeText(DISCOVERY_CLUBS[p[0]])}</span>`:""}${isPaidLegend(p)?` <span class="tag">Lenda — aposentado/falecido</span>`:""}<p class="small">${safeText(label)}</p><p>🪙 ${price===0?"GRÁTIS":price+" moedas"}</p><button class="primary hire" data-name="${safeText(p[0])}" ${ownedAlready||current.coins<price||current.roster.length>=26?'disabled':''}>${ownedAlready?'Já contratado':current.roster.length>=26?'Elenco cheio (26)':current.coins<price?'Moedas insuficientes':price===0?'Adicionar grátis':'Contratar'}</button></div>`;
 }).join("")||'<p>Nenhum jogador encontrado.</p>';
 document.querySelectorAll(".hire").forEach(b=>b.onclick=()=>{
   let p=playerData.find(x=>x[0]===b.dataset.name);
   if(p&&!current.roster.includes(p[0])&&current.coins>=effPrice(p)){
     current.coins-=effPrice(p);current.roster.push(p[0]);save();render();
   }
 });
}
$("livingCountry").innerHTML=countries.map(c=>`<option>${c[1]}</option>`).join("")+'<optgroup label="Outros países (fora da Copa 2026)"><option>Itália</option><option>Nigéria</option><option>Camarões</option><option>Costa Rica</option><option>Hungria</option><option>Chile</option><option>Peru</option><option>China</option><option>Índia</option><option>Rússia</option><option>Ucrânia</option><option>Grécia</option><option>Dinamarca</option><option>Polônia</option><option>Sérvia</option><option>País de Gales</option></optgroup>';
renderPlayerOptions();
async function hashPassword(pass){if(window.crypto&&crypto.subtle){let data=await crypto.subtle.digest("SHA-256",new TextEncoder().encode(pass));return [...new Uint8Array(data)].map(b=>b.toString(16).padStart(2,"0")).join("")}return "local-"+pass}
$("createAccount").onclick=async()=>{
 let username=$("username").value.trim(),pass=$("password").value;
 if(username.length<3||pass.length<6){showMessage("authMessage","Use um nome com pelo menos 3 caracteres e senha com pelo menos 6.");return}
 if(localStorage.getItem(storageKey(username))){showMessage("authMessage","Essa conta já existe neste navegador. Use Entrar.");return}
 current={username,passwordHash:await hashPassword(pass),language:$("language").value,livingCountry:$("livingCountry").value,team:"",coins:150,roster:[],matches:[],lastRewardChoice:""};
 save();enterGame();
};
$("login").onclick=async()=>{
 let username=$("username").value.trim(),pass=$("password").value,raw=localStorage.getItem(storageKey(username));
 if(!raw){showMessage("authMessage","Conta não encontrada neste navegador.");return}
 let data=JSON.parse(raw);if(data.passwordHash!==await hashPassword(pass)){showMessage("authMessage","Senha incorreta.");return}
 if(typeof data.coins!=="number"||isNaN(data.coins)) data.coins=150; if(!Array.isArray(data.roster)) data.roster=[]; if(!Array.isArray(data.matches)) data.matches=[]; current=data;enterGame();
};
function enterGame(){
 selectedCountry=countries.some(c=>c[1]===current.livingCountry)?current.livingCountry:"Brasil";
 if(current.team)selectedCountry=current.team;
 renderCountries();$("chosenTeam").textContent="Seleção escolhida: "+selectedCountry;
 render();$("setup").classList.toggle("hidden",!!current.team);$("roster").classList.toggle("hidden",!current.team);$("matchSection").classList.toggle("hidden",!current.team);
}
$("playButton").onclick=()=>{if(!current.team){$("setup").classList.remove("hidden");$("setup")?.scrollIntoView?.({behavior:"smooth"})}else{$("roster").classList.remove("hidden");$("matchSection").classList.remove("hidden");$("roster")?.scrollIntoView?.({behavior:"smooth"})}};
$("confirmTeam").onclick=()=>{if(!selectedCountry)return;current.team=selectedCountry;save();render();$("setup").classList.add("hidden");$("roster").classList.remove("hidden");$("matchSection").classList.remove("hidden");$("roster")?.scrollIntoView?.({behavior:"smooth"})};
$("playerSearch").oninput=renderCatalog;$("rarityFilter").onchange=renderCatalog;$("statusFilter").onchange=renderCatalog;
if($("posFilter"))$("posFilter").onchange=renderCatalog; if($("sortBy"))$("sortBy").onchange=renderCatalog;
$("saveMatch").onclick=()=>{
 let home=$("home").value,away=$("away").value,a=Number($("homeScore").value),b=Number($("awayScore").value),story=$("story").value.trim();
 if(home===away){showMessage("matchMessage","Escolha duas seleções diferentes.");return}
 if($("homeScore").value===""||$("awayScore").value===""||!Number.isInteger(a)||!Number.isInteger(b)||a<0||b<0||a>99||b>99){showMessage("matchMessage","Informe um placar válido.");return}
 if(!story){showMessage("matchMessage","Descreva o que aconteceu na partida.");return}
 const involved=home===current.team||away===current.team;
 let bonus=0,bonusTxt="";
 if(involved){ if((home===current.team&&a>b)||(away===current.team&&b>a)){bonus=60;bonusTxt=" Vitória da sua seleção: +60 🪙!";} else if(a===b){bonus=25;bonusTxt=" Empate da sua seleção: +25 🪙!";} else {bonus=10;bonusTxt=" Derrota, mas +10 🪙 pela participação.";} current.coins+=bonus; }
 current.matches.push({id:Date.now().toString(),home,away,a,b,story,stage:$("stage").value,round:$("round").value.trim(),date:new Date().toLocaleString(),rewarded:false});
 save();render();showMessage("matchMessage","Resultado salvo no histórico!"+bonusTxt,true);toast("Partida salva!"+bonusTxt);$("story").value="";
};
document.querySelectorAll("[data-tab]").forEach(b=>b.onclick=()=>{document.querySelectorAll("[data-tab]").forEach(x=>x.classList.toggle("active",x===b));document.querySelectorAll(".tabcontent").forEach(x=>x.classList.toggle("hidden",x.id!==b.dataset.tab))});
$("logout").onclick=()=>{save();current=null;$("gameScreen").classList.add("hidden");$("authScreen").classList.remove("hidden");$("password").value=""};
$("deleteAccount").onclick=()=>{if(confirm("Apagar esta conta e todo o progresso salvo neste navegador?")){localStorage.removeItem(storageKey(current.username));current=null;$("gameScreen").classList.add("hidden");$("authScreen").classList.remove("hidden")}};

/* ================= v2: helpers ================= */
function toast(msg){const t=$("toast"); if(!t) return; t.textContent=msg; t.style.display="block"; clearTimeout(t._h); t._h=setTimeout(()=>t.style.display="none",3200);}
const BASE_STRENGTH={"Brasil":88,"Argentina":88,"França":90,"Inglaterra":88,"Espanha":90,"Alemanha":86,"Portugal":86,"Holanda":84,"Bélgica":84,"Itália":82,"Croácia":82,"Marrocos":82,"Uruguai":82,"Colômbia":80,"México":78,"Estados Unidos":78,"Japão":79,"Coreia do Sul":78,"Suíça":80,"Dinamarca":78,"Senegal":79,"Noruega":82,"Turquia":79,"Áustria":77,"Polônia":76,"Equador":77,"Egito":76,"Camarões":75,"Gana":75,"Tunísia":74,"Paraguai":76,"Catar":72,"Arábia Saudita":74,"Canadá":76,"Austrália":75,"Costa do Marfim":78,"Irã":74,"Iraque":70,"Jordânia":70,"Uzbequistão":72,"Panamá":71,"Haiti":68,"Cabo Verde":71,"Curaçao":68,"Nova Zelândia":70,"África do Sul":74,"Suécia":78,"República Tcheca":76,"Escócia":75,"Argélia":76,"Bósnia e Herzegovina":74,"República Democrática do Congo":73};
function baseStrength(name){return BASE_STRENGTH[name]||72;}
function teamStrength(){
  if(!current) return {overall:70,atk:70,def:70,avg11:70};
  const mine=current.roster.map(n=>playerData.find(p=>p[0]===n)).filter(Boolean);
  if(!mine.length){const b=current.team?baseStrength(current.team):70; return {overall:b,atk:b,def:b,avg11:b};}
  const top=mine.slice().sort((a,b)=>b[3]-a[3]).slice(0,11);
  const avg=a=>Math.round(a.reduce((s,p)=>s+p[3],0)/a.length);
  const atkPlayers=mine.filter(p=>/Atacante|Ponta|Meia/.test(p[2])); const defPlayers=mine.filter(p=>/Goleiro|Zagueiro|Lateral|Volante/.test(p[2]));
  return {overall:avg(top),avg11:avg(top),atk:atkPlayers.length?avg(atkPlayers):avg(top),def:defPlayers.length?avg(defPlayers):avg(top)};
}
function winsOf(team){ if(!current||!team) return 0; return current.matches.filter(m=>(m.home===team&&m.a>m.b)||(m.away===team&&m.b>m.a)).length; }
/* v2.1 — preço: grátis para quem está em atividade; pago só para ídolo aposentado/falecido. Neymar é exceção: está em atividade no Santos, então é grátis. */
function isPaidLegend(p){ return !!p && (p[6]==="Ídolo" || p[6]==="Ídolo — fora da Seleção") && p[0]!=="Neymar"; }
function effPrice(p){ return isPaidLegend(p) ? p[5] : 0; }
const DISCOVERY_CLUBS={"Neymar":"Santos","Pelé":"Santos","Lionel Messi":"Newell's Old Boys","Cristiano Ronaldo":"Sporting CP","Kylian Mbappé":"Monaco","Erling Haaland":"Bryne","Jude Bellingham":"Birmingham City","Lamine Yamal":"Barcelona","Vinícius Júnior":"Flamengo","Rodrygo":"Santos","Endrick":"Palmeiras","Pedri":"Las Palmas","Alisson":"Internacional","Mohamed Salah":"Al Mokawloon","Bukayo Saka":"Arsenal","Harry Kane":"Tottenham","Phil Foden":"Manchester City","Jamal Musiala":"Southampton","Florian Wirtz":"Colônia","Raphinha":"Avaí","Casemiro":"São Paulo","Marquinhos":"Corinthians","Gabriel Magalhães":"Avaí","Bruno Guimarães":"Athletico Paranaense","Son Heung-min":"Hamburgo","Achraf Hakimi":"Real Madrid","William Saliba":"Saint-Étienne","Virgil van Dijk":"Groningen","Nuno Mendes":"Sporting CP"};
const DISCOVERY_XI=["Alisson","Achraf Hakimi","William Saliba","Virgil van Dijk","Nuno Mendes","Pedri","Jude Bellingham","Lamine Yamal","Vinícius Júnior","Neymar","Erling Haaland"];
function renderDiscovery(){
  const el=$("discoveryTeam"); if(!el||!current) return;
  el.innerHTML=DISCOVERY_XI.map(name=>{
    const p=playerData.find(x=>x[0]===name); if(!p) return "";
    const owned=current.roster.includes(name), club=DISCOVERY_CLUBS[name]||"";
    return `<div class="player"><strong>${safeText(name)}: ${safeText(club)}</strong><span class="small">${safeText(p[1])} • ${safeText(p[2])} • revelado no ${safeText(club)}</span><br><span class="tag">${p[3]}/100 • ${safeText(p[4])}</span><p>🪙 GRÁTIS</p><button class="primary hireDiscovery" data-name="${safeText(name)}" ${owned||current.roster.length>=26?"disabled":""}>${owned?"Já no elenco":current.roster.length>=26?"Elenco cheio (26)":"Adicionar grátis"}</button></div>`;
  }).join("");
  el.querySelectorAll(".hireDiscovery").forEach(b=>b.onclick=()=>{const n=b.dataset.name; if(!current.roster.includes(n)&&current.roster.length<26){current.roster.push(n); save(); render(); toast(n+" entrou no seu elenco! 🆓");}});
}
const GROUPS=[["México","África do Sul","Coreia do Sul","República Tcheca"],["Canadá","Suíça","Catar","Bósnia e Herzegovina"],["Brasil","Marrocos","Haiti","Escócia"],["Estados Unidos","Paraguai","Austrália","Turquia"],["Alemanha","Curaçao","Costa do Marfim","Equador"],["Holanda","Japão","Tunísia","Suécia"],["Bélgica","Egito","Irã","Nova Zelândia"],["Espanha","Cabo Verde","Arábia Saudita","Uruguai"],["França","Senegal","Noruega","Iraque"],["Argentina","Argélia","Áustria","Jordânia"],["Inglaterra","Croácia","Gana","Panamá"],["Portugal","Colômbia","Uzbequistão","República Democrática do Congo"]];
/* Grupos reais 2026: os nomes acima seguem o sorteio oficial nos grupos A–L; a tabela é calculada só das partidas registradas. */
function renderGroups(){
  const el=$("groupTables"); if(!el||!current) return;
  const letters="ABCDEFGHIJKL";
  el.innerHTML=GROUPS.map((g,gi)=>{
    const st=g.map(name=>({name,j:0,v:0,e:0,d:0,gp:0,gc:0,pts:0}));
    current.matches.forEach(m=>{const h=st.find(s=>s.name===m.home),a=st.find(s=>s.name===m.away); if(!h||!a)return; h.j++;a.j++;h.gp+=m.a;h.gc+=m.b;a.gp+=m.b;a.gc+=m.a; if(m.a>m.b){h.v++;a.d++;h.pts+=3;}else if(m.a<m.b){a.v++;h.d++;a.pts+=3;}else{h.e++;a.e++;h.pts++;a.pts++;}});
    st.sort((a,b)=>b.pts-a.pts||(b.gp-b.gc)-(a.gp-a.gc)||b.gp-a.gp);
    return `<h3>Grupo ${letters[gi]}</h3><table><thead><tr><th>#</th><th>Seleção</th><th>J</th><th>V</th><th>E</th><th>D</th><th>SG</th><th>Pts</th></tr></thead><tbody>${st.map((s,i)=>`<tr><td>${i+1}</td><td>${safeText(s.name)}</td><td>${s.j}</td><td>${s.v}</td><td>${s.e}</td><td>${s.d}</td><td>${s.gp-s.gc}</td><td><b>${s.pts}</b></td></tr>`).join("")}</tbody></table>`;
  }).join("");
}
function pickScorers(team,n){
  if(!current||!n) return [];
  const pool=current.roster.map(x=>playerData.find(p=>p[0]===x)).filter(p=>p&&p[1]===team&&/Atacante|Ponta|Meia|Meio/.test(p[2]));
  const out=[]; for(let i=0;i<n;i++){ out.push(pool.length? pool[Math.floor(Math.random()*pool.length)][0] : "um camisa 9"); }
  return out;
}
function simulateMatch(){
  const home=$("home").value, away=$("away").value;
  if(home===away){showMessage("matchMessage","Escolha duas seleções diferentes.");return;}
  const sHome = home===current.team ? teamStrength().overall : baseStrength(home);
  const sAway = away===current.team ? teamStrength().overall : baseStrength(away);
  const expH=Math.max(0,(sHome-sAway)/14+1.35), expA=Math.max(0,(sAway-sHome)/14+1.25);
  const pois=k=>{let L=Math.exp(-k),p=1,r=0; do{r++;p*=Math.random();}while(p>L); return r-1;};
  const a=pois(expH), b=pois(expA);
  $("homeScore").value=a; $("awayScore").value=b;
  const sh=pickScorers(home,a), sa=pickScorers(away,b);
  const mins=()=>{const m=[];for(let i=0;i<a+b;i++)m.push(3+Math.floor(Math.random()*87));return m.sort((x,y)=>x-y);};
  const all=mins(); let idx=0; const events=[];
  sh.forEach(n=>events.push(`${all[idx++]}' ⚽ Gol de ${n} (${home})`));
  sa.forEach(n=>events.push(`${all[idx++]}' ⚽ Gol de ${n} (${away})`));
  events.sort();
  const winner=a>b?home:b>a?away:null;
  $("story").value=`Jogo simulado pela força dos elencos (${home} ${sHome} x ${sAway} ${away}).\n${events.join("\n")||"Jogo sem gols, defesas brilhando dos dois lados."}\n${winner?`Vitória de ${winner} num jogo ${Math.abs(a-b)>=3?"dominado do início ao fim":"equilibrado, decidido nos detalhes"}.`:"Empate justo: ninguém conseguiu furar a defesa no fim."}\nPlacar final: ${home} ${a} x ${b} ${away}.`;
  showMessage("matchMessage",`Simulação pronta: ${home} ${a} x ${b} ${away}. Revise a história e toque em "Salvar resultado".`,true);
  toast(`Simulado: ${home} ${a} x ${b} ${away}`);
}
function dailyReward(){
  if(!current) return;
  const today=new Date().toDateString();
  if(current.lastDaily===today){toast("Recompensa de hoje já resgatada. Volta amanhã! 🎁");return;}
  current.lastDaily=today; current.coins+=100; save(); render(); toast("🎁 +100 moedas de recompensa diária!");
}
function openPack(){
  if(!current) return;
  if(current.coins<200){toast("Faltam moedas: o pacote custa 200 🪙.");return;}
  const owned=new Set(current.roster);
  const pool=playerData.filter(p=>isPaidLegend(p)&&!owned.has(p[0]));
  if(!pool.length){toast("Você já tem todas as 27 lendas!");return;}
  current.coins-=200;
  const p=pool[Math.floor(Math.random()*pool.length)];
  current.roster.push(p[0]); save(); render();
  const el=$("packResult"); if(el) el.innerHTML=`🎉 <b>${safeText(p[0])}</b><br><span class="small">${safeText(p[1])} • ${safeText(p[2])} • ${p[3]}/100 • ${safeText(p[4])}</span>`;
  toast("Pacote aberto: "+p[0]+"!");
}
function exportProgress(){
  if(!current) return;
  const blob=new Blob([JSON.stringify(current,null,2)],{type:"application/json"});
  const a=document.createElement("a"); a.href=URL.createObjectURL(blob); a.download="world-cup-destiny-"+current.username+".json"; a.click(); setTimeout(()=>URL.revokeObjectURL(a.href),2000);
  toast("Backup exportado! 💾");
}
/* wire v2 buttons (after DOM exists) */
if($("simBtn")) $("simBtn").onclick=simulateMatch;
if($("dailyBtn")) $("dailyBtn").onclick=dailyReward;
if($("packBtn")) $("packBtn").onclick=openPack;
if($("exportBtn")) $("exportBtn").onclick=exportProgress;
if($("darkToggle")) $("darkToggle").onclick=()=>{document.body.classList.toggle("dark"); localStorage.setItem("wcd_dark",document.body.classList.contains("dark")?"1":"0"); $("darkToggle").textContent=document.body.classList.contains("dark")?"☀️ Modo claro":"🌙 Modo escuro";};
if(localStorage.getItem("wcd_dark")==="1"){document.body.classList.add("dark"); const dt=$("darkToggle"); if(dt) dt.textContent="☀️ Modo claro";}
if($("resetProgress")) $("resetProgress").onclick=()=>{if(confirm("Zerar elenco e partidas desta conta? As moedas voltam para 150.")){current.roster=[];current.matches=[];current.coins=150;save();render();toast("Progresso zerado. Recomece sua Copa!");}};
if($("importBtn")) $("importBtn").onclick=()=>$("importFile").click();
if($("importFile")) $("importFile").onchange=e=>{const f=e.target.files[0]; if(!f)return; const r=new FileReader(); r.onload=()=>{try{const d=JSON.parse(r.result); if(!d.username||!Array.isArray(d.roster)||!Array.isArray(d.matches)) throw 0; d.username=current.username; current=d; save(); render(); toast("Backup importado!");}catch(_){toast("Arquivo inválido. Use um backup exportado por este jogo.");}}; r.readAsText(f);};

</script>
</body>
</html>
