<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Copinha de Esportes TDV</title>
    <style>
        :root {
            --bg-color: #0b0f19;
            --card-bg: #151c2c;
            --text-color: #f8fafc;
            --text-secondary: #94a3b8;
            --danger: #ef4444;
            
            /* Cores dos Temas */
            --green-team: #10b981;
            --green-glow: rgba(16, 185, 129, 0.2);
            --orange-team: #f97316;
            --orange-glow: rgba(249, 115, 22, 0.2);
            --red-team: #ef4444;
            --red-glow: rgba(239, 68, 68, 0.2);
            --tech-color: #3b82f6;
            --tech-glow: rgba(59, 130, 246, 0.2);
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: var(--bg-color);
            color: var(--text-color);
            margin: 0;
            padding: 20px;
            display: flex;
            flex-direction: column;
            align-items: center;
            min-height: 100vh;
        }

        header {
            text-align: center;
            margin-bottom: 25px;
        }

        h1 {
            background: linear-gradient(90deg, #10b981, #f97316, #ef4444);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            font-size: 2.5rem;
            margin-bottom: 5px;
            text-transform: uppercase;
            letter-spacing: 2px;
            font-weight: 900;
        }

        p.subtitle {
            color: var(--text-secondary);
            font-size: 1.1rem;
            margin-top: 0;
        }

        /* Menu de Navegação */
        nav {
            display: flex;
            gap: 12px;
            margin-bottom: 35px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .nav-btn {
            background-color: var(--card-bg);
            color: var(--text-color);
            border: 1px solid #1e293b;
            padding: 12px 24px;
            border-radius: 10px;
            cursor: pointer;
            font-weight: bold;
            font-size: 0.95rem;
            transition: all 0.3s ease;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.3);
        }

        .nav-btn:hover {
            transform: translateY(-2px);
            border-color: #334155;
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #10b981, #059669);
            border-color: #10b981;
            color: #fff;
            box-shadow: 0 0 15px rgba(16, 185, 129, 0.4);
        }

        /* Containers de Seção */
        .section {
            display: none;
            width: 100%;
            max-width: 1150px;
        }

        .section.active {
            display: block;
        }

        /* Grid de Cards */
        .cards-container {
            display: flex;
            flex-wrap: wrap;
            gap: 25px;
            justify-content: center;
        }

        .card {
            background-color: var(--card-bg);
            border-radius: 16px;
            padding: 22px;
            width: 320px;
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.4);
            border: 2px solid transparent;
            display: flex;
            flex-direction: column;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        /* Estilos Específicos por Time */
        .card.team-tdv {
            border-color: var(--green-team);
            box-shadow: 0 0 15px var(--green-glow);
        }
        .card.team-tdv h2 { color: var(--green-team); }
        .card.team-tdv .btn-add { background-color: var(--green-team); }
        .card.team-tdv .players-list li { border-left-color: var(--green-team); }

        .card.team-khatom {
            border-color: var(--orange-team);
            box-shadow: 0 0 15px var(--orange-glow);
        }
        .card.team-khatom h2 { color: var(--orange-team); }
        .card.team-khatom .btn-add { background-color: var(--orange-team); }
        .card.team-khatom .players-list li { border-left-color: var(--orange-team); }

        .card.team-brasa {
            border-color: var(--red-team);
            box-shadow: 0 0 15px var(--red-glow);
        }
        .card.team-brasa h2 { color: var(--red-team); }
        .card.team-brasa .btn-add { background-color: var(--red-team); }
        .card.team-brasa .players-list li { border-left-color: var(--red-team); }

        .card.tech-card {
            border-color: var(--tech-color);
            box-shadow: 0 0 15px var(--tech-glow);
        }
        .card.tech-card h2 { color: var(--tech-color); }
        .card.tech-card .btn-add { background-color: var(--tech-color); }
        .card.tech-card .players-list li { border-left-color: var(--tech-color); }

        .card h2 {
            text-align: center;
            margin-top: 0;
            border-bottom: 2px solid #1e293b;
            padding-bottom: 12px;
            font-size: 1.4rem;
            text-transform: uppercase;
        }

        .form-group {
            display: flex;
            flex-direction: column;
            gap: 10px;
            margin-bottom: 20px;
        }

        input[type="text"] {
            padding: 12px;
            border-radius: 8px;
            border: 1px solid #1e293b;
            background-color: #0b0f19;
            color: #fff;
            font-size: 0.95rem;
            outline: none;
            transition: border 0.2s;
        }

        input[type="text"]:focus {
            border-color: #94a3b8;
        }

        .btn-add {
            padding: 12px;
            border-radius: 8px;
            border: none;
            color: #fff;
            font-size: 1rem;
            font-weight: bold;
            cursor: pointer;
            transition: opacity 0.2s;
        }

        .btn-add:hover {
            opacity: 0.9;
        }

        .players-list {
            list-style: none;
            padding: 0;
            margin: 0;
            flex-grow: 1;
        }

        .players-list li {
            background-color: #0b0f19;
            padding: 10px 12px;
            border-radius: 6px;
            margin-bottom: 8px;
            display: flex;
            justify-content: space-between;
            align-items: center;
            border-left: 4px solid #fff;
            word-break: break-all;
        }

        .btn-remove {
            background: none;
            border: none;
            color: var(--danger);
            cursor: pointer;
            font-weight: bold;
            font-size: 1rem;
            padding: 2px 6px;
            border-radius: 4px;
            margin-left: 10px;
            transition: background 0.2s;
        }

        .btn-remove:hover {
            background-color: rgba(239, 68, 68, 0.2);
        }

        .empty-msg {
            color: var(--text-secondary);
            font-style: italic;
            text-align: center;
        }

        /* Estilo das Competições */
        .sports-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }

        .sport-card {
            background-color: var(--card-bg);
            border-radius: 12px;
            padding: 20px;
            border: 1px solid #1e293b;
            text-align: center;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.2);
        }

        .sport-card h3 {
            color: #10b981;
            font-size: 1.3rem;
            margin-top: 0;
        }

        .sport-card p {
            color: var(--text-secondary);
            font-size: 0.95rem;
            line-height: 1.5;
        }

        /* Estilo dos Termos dos Pais */
        .terms-card {
            background-color: var(--card-bg);
            border-radius: 16px;
            padding: 30px;
            border: 1px solid #1e293b;
            line-height: 1.6;
            box-shadow: 0 8px 16px rgba(0, 0, 0, 0.4);
        }

        .terms-card h2 {
            color: #10b981;
            margin-top: 0;
        }

        .terms-card ul {
            padding-left: 20px;
            color: var(--text-secondary);
        }

        .terms-card li {
            margin-bottom: 12px;
        }
    </style>
</head>
<body>

    <header>
        <h1>🏆 Copinha de Esportes TDV 🏆</h1>
        <p class="subtitle">Tropa dos Verdes • Grande Torneio</p>
    </header>

    <!-- Menu de Navegação -->
    <nav>
        <button class="nav-btn active" onclick="mudarAba('inscricoes', this)">👕 Inscrições dos Times</button>
        <button class="nav-btn" onclick="mudarAba('equipe-tecnica', this)">⚖️ Equipe Técnica</button>
        <button class="nav-btn" onclick="mudarAba('competicoes', this)">⚽ Competições</button>
        <button class="nav-btn" onclick="mudarAba('termos', this)">📜 Termos para os Pais</button>
    </nav>

    <!-- SEÇÃO 1: INSCRIÇÕES DOS TIMES -->
    <div id="inscricoes" class="section active">
        <div class="cards-container">
            <!-- Time TDV -->
            <div class="card team-tdv">
                <h2>🟢 Time TDV 💚</h2>
                <div class="form-group">
                    <input type="text" id="input-tdv" placeholder="Digite seu nome...">
                    <button class="btn-add" onclick="adicionarPessoa('tdv')">Inscrever-se</button>
                </div>
                <h3>Inscritos:</h3>
                <ul id="lista-tdv" class="players-list"></ul>
            </div>

            <!-- Time KHATOM -->
            <div class="card team-khatom">
                <h2>🐅 Time KHATOM 🟧</h2>
                <div class="form-group">
                    <input type="text" id="input-khatom" placeholder="Digite seu nome...">
                    <button class="btn-add" onclick="adicionarPessoa('khatom')">Inscrever-se</button>
                </div>
                <h3>Inscritos:</h3>
                <ul id="lista-khatom" class="players-list"></ul>
            </div>

            <!-- Time BRASA DO VERMELHO -->
            <div class="card team-brasa">
                <h2>🔥 Brasa do Vermelho ❤️</h2>
                <div class="form-group">
                    <input type="text" id="input-brasa" placeholder="Digite seu nome...">
                    <button class="btn-add" onclick="adicionarPessoa('brasa')">Inscrever-se</button>
                </div>
                <h3>Inscritos:</h3>
                <ul id="lista-brasa" class="players-list"></ul>
            </div>
        </div>
    </div>

    <!-- SEÇÃO 2: EQUIPE TÉCNICA -->
    <div id="equipe-tecnica" class="section">
        <div class="cards-container">
            <!-- Juízes -->
            <div class="card tech-card">
                <h2>👨‍⚖️ Juízes</h2>
                <div class="form-group">
                    <input type="text" id="input-juizes" placeholder="Nome do Juiz...">
                    <button class="btn-add" onclick="adicionarPessoa('juizes')">Candidatar-se</button>
                </div>
                <h3>Inscritos:</h3>
                <ul id="lista-juizes" class="players-list"></ul>
            </div>

            <!-- Árbitros -->
            <div class="card tech-card">
                <h2>🚩 Árbitros</h2>
                <div class="form-group">
                    <input type="text" id="input-arbitros" placeholder="Nome do Árbitro...">
                    <button class="btn-add" onclick="adicionarPessoa('arbitros')">Candidatar-se</button>
                </div>
                <h3>Inscritos:</h3>
                <ul id="lista-arbitros" class="players-list"></ul>
            </div>

            <!-- Administração -->
            <div class="card tech-card">
                <h2>⚙️ Administração</h2>
                <div class="form-group">
                    <input type="text" id="input-admin" placeholder="Nome do Administrador...">
                    <button class="btn-add" onclick="adicionarPessoa('admin')">Candidatar-se</button>
                </div>
                <h3>Inscritos:</h3>
                <ul id="lista-admin" class="players-list"></ul>
            </div>
        </div>
    </div>

    <!-- SEÇÃO 3: COMPETIÇÕES -->
    <div id="competicoes" class="section">
        <div class="sports-grid">
            <div class="sport-card">
                <h3>🔥 Queimada</h3>
                <p>Jogo de agilidade, desvio e mira! Elimine os adversários do outro time queimando-os com a bola até não sobrar ninguém.</p>
            </div>
            <div class="sport-card">
                <h3>⚽ Futebol</h3>
                <p>O clássico esporte de equipe. Muita raça, passes de bola, dribles e o objetivo principal: balançar a rede do adversário!</p>
            </div>
            <div class="sport-card">
                <h3>🏐 3 Toques</h3>
                <p>Modalidade adaptada focada no trabalho em equipe, onde o time deve trocar até 3 toques antes de passar a bola para a quadra adversária.</p>
            </div>
            <div class="sport-card">
                <h3>🏃 Enduro</h3>
                <p>Prova de resistência, foco e estratégia! Uma corrida/circuito com obstáculos onde ganha o time mais rápido e bem preparado.</p>
            </div>
        </div>
    </div>

    <!-- SEÇÃO 4: TERMOS PARA OS PAIS -->
    <div id="termos" class="section">
        <div class="terms-card">
            <h2>📜 Termo de Convivência e Responsabilidade (Para Pais e Responsáveis)</h2>
            <p>Prezados pais e responsáveis, a <strong>Copinha de Esportes TDV</strong> é um evento criado para promover a integração, a prática de atividades físicas, a amizade e o trabalho em equipe entre crianças e adolescentes.</p>
            
            <h3>Diretrizes e Regras do Torneio:</h3>
            <ul>
                <li><strong>Segurança e Saúde:</strong> Garantimos que os jogos serão supervisionados. Pedimos que os inscritos estejam com roupas confortáveis e calçados adequados para atividades físicas (tênis).</li>
                <li><strong>Fair Play (Jogo Limpo):</strong> Respeito acima de tudo! Brigas, palavras de baixo calão ou atitudes antidesportivas não serão toleradas, podendo gerar a desclassificação do participante.</li>
                <li><strong>Equipe Técnica:</strong> Contaremos com Juízes, Árbitros e Administradores para manter os jogos organizados e imparciais.</li>
                <li><strong>Hidratação e Bem-Estar:</strong> Recomendamos que cada participante leve sua própria garrafinha de água para os dias de torneio.</li>
            </ul>
        </div>
    </div>

    <script>
        const TODAS_AS_CHAVES = ['tdv', 'khatom', 'brasa', 'juizes', 'arbitros', 'admin'];

        // Alternar entre as abas do menu
        function mudarAba(idAba, elementoBotao) {
            document.querySelectorAll('.section').forEach(sec => sec.classList.remove('active'));
            document.querySelectorAll('.nav-btn').forEach(btn => btn.classList.remove('active'));
            
            document.getElementById(idAba).classList.add('active');
            elementoBotao.classList.add('active');
        }

        // Carregar inscritos de todas as categorias ao abrir
        document.addEventListener("DOMContentLoaded", () => {
            TODAS_AS_CHAVES.forEach(chave => carregarPessoas(chave));
        });

        // Adicionar Pessoa (Times ou Equipe Técnica)
        function adicionarPessoa(chave) {
            const input = document.getElementById(`input-${chave}`);
            const nome = input.value.trim();

            if (nome === "") {
                alert("Por favor, digite o nome antes de cadastrar!");
                return;
            }

            let lista = JSON.parse(localStorage.getItem(`copinha_${chave}`)) || [];
            lista.push(nome);
            localStorage.setItem(`copinha_${chave}`, JSON.stringify(lista));

            input.value = "";
            carregarPessoas(chave);
        }

        // Remover Pessoa
        function removerPessoa(chave, index) {
            let lista = JSON.parse(localStorage.getItem(`copinha_${chave}`)) || [];
            
            if (confirm(`Deseja remover "${lista[index]}" da lista?`)) {
                lista.splice(index, 1);
                localStorage.setItem(`copinha_${chave}`, JSON.stringify(lista));
                carregarPessoas(chave);
            }
        }

        // Renderizar Lista
        function carregarPessoas(chave) {
            const listaElement = document.getElementById(`lista-${chave}`);
            if (!listaElement) return;

            const lista = JSON.parse(localStorage.getItem(`copinha_${chave}`)) || [];
            listaElement.innerHTML = "";

            if (lista.length === 0) {
                listaElement.innerHTML = '<li class="empty-msg">Nenhum inscrito ainda</li>';
                return;
            }

            lista.forEach((nome, index) => {
                const li = document.createElement("li");
                li.innerHTML = `
                    <span>${index + 1}. ${nome}</span>
                    <button class="btn-remove" onclick="removerPessoa('${chave}', ${index})" title="Remover nome">❌</button>
                `;
                listaElement.appendChild(li);
            });
        }
    </script>
</body>
</html>
