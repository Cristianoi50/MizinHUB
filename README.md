<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MizinHUB - Blox Fruits</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #6c5ce7;
            --secondary: #a29bfe;
            --danger: #ff7675;
            --success: #00b894;
            --warning: #fdcb6e;
            --dark: #2d3436;
            --darker: #1a1a2e;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, var(--darker) 0%, #16213e 100%);
            color: #fff;
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
            padding: 20px;
            background: rgba(30, 30, 46, 0.7);
            border-radius: 20px;
            border: 1px solid rgba(108, 92, 231, 0.3);
        }

        .logo {
            font-size: 3.5rem;
            font-weight: 800;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 10px;
            text-shadow: 0 0 15px rgba(108, 92, 231, 0.3);
        }

        .subtitle {
            color: var(--secondary);
            font-size: 1.2rem;
            font-weight: 300;
        }

        .version {
            background: var(--primary);
            padding: 5px 15px;
            border-radius: 20px;
            font-size: 0.9rem;
            margin-left: 10px;
        }

        .main-panel {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 25px;
            margin-bottom: 30px;
        }

        .module {
            background: rgba(25, 25, 35, 0.9);
            border-radius: 15px;
            padding: 25px;
            border: 1px solid rgba(108, 92, 231, 0.2);
            transition: all 0.3s;
            position: relative;
            overflow: hidden;
        }

        .module::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            height: 4px;
            background: linear-gradient(to right, var(--primary), var(--secondary));
        }

        .module:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.3);
            border-color: rgba(108, 92, 231, 0.4);
        }

        .module-title {
            font-size: 1.6rem;
            margin-bottom: 20px;
            color: var(--secondary);
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .module-title i {
            color: var(--primary);
        }

        .btn {
            width: 100%;
            padding: 16px;
            border: none;
            border-radius: 10px;
            font-size: 1.1rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 10px;
            margin-bottom: 12px;
            letter-spacing: 0.5px;
        }

        .btn-primary {
            background: linear-gradient(135deg, var(--primary), #8a7cff);
            color: white;
        }

        .btn-primary:hover {
            background: linear-gradient(135deg, #8a7cff, var(--primary));
            box-shadow: 0 0 20px rgba(108, 92, 231, 0.4);
        }

        .btn-success {
            background: linear-gradient(135deg, var(--success), #00d4aa);
            color: white;
        }

        .btn-success:hover {
            background: linear-gradient(135deg, #00d4aa, var(--success));
            box-shadow: 0 0 20px rgba(0, 184, 148, 0.4);
        }

        .btn-danger {
            background: linear-gradient(135deg, var(--danger), #ff9a9e);
            color: white;
        }

        .btn-danger:hover {
            background: linear-gradient(135deg, #ff9a9e, var(--danger));
            box-shadow: 0 0 20px rgba(255, 118, 117, 0.4);
        }

        .btn-warning {
            background: linear-gradient(135deg, var(--warning), #ffeaa7);
            color: var(--dark);
        }

        .btn-warning:hover {
            background: linear-gradient(135deg, #ffeaa7, var(--warning));
            box-shadow: 0 0 20px rgba(253, 203, 110, 0.4);
        }

        .dropdown {
            width: 100%;
            padding: 15px;
            background: rgba(15, 15, 25, 0.8);
            border: 1px solid rgba(108, 92, 231, 0.3);
            border-radius: 10px;
            color: white;
            font-size: 1rem;
            margin-bottom: 15px;
            outline: none;
            cursor: pointer;
        }

        .dropdown:focus {
            border-color: var(--primary);
        }

        .option-group {
            margin: 15px 0;
            padding: 15px;
            background: rgba(15, 15, 25, 0.5);
            border-radius: 10px;
        }

        .option-label {
            display: block;
            margin-bottom: 8px;
            color: var(--secondary);
            font-weight: 500;
        }

        .checkbox {
            display: flex;
            align-items: center;
            gap: 10px;
            margin: 10px 0;
            cursor: pointer;
        }

        .checkbox input {
            width: 18px;
            height: 18px;
            accent-color: var(--primary);
        }

        .slider-container {
            margin: 15px 0;
        }

        .slider-label {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            color: var(--secondary);
        }

        .slider {
            width: 100%;
            height: 8px;
            border-radius: 4px;
            background: rgba(15, 15, 25, 0.8);
            outline: none;
            -webkit-appearance: none;
        }

        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 22px;
            height: 22px;
            border-radius: 50%;
            background: var(--primary);
            cursor: pointer;
            border: 2px solid white;
        }

        .status-panel {
            background: rgba(25, 25, 35, 0.9);
            border-radius: 15px;
            padding: 25px;
            margin-bottom: 30px;
            border: 1px solid rgba(108, 92, 231, 0.2);
        }

        .status-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 20px;
        }

        .status-item {
            padding: 15px;
            background: rgba(15, 15, 25, 0.5);
            border-radius: 10px;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .status-name {
            color: var(--secondary);
        }

        .status-value {
            font-weight: 600;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.9rem;
        }

        .active {
            background: rgba(0, 184, 148, 0.2);
            color: var(--success);
        }

        .inactive {
            background: rgba(255, 118, 117, 0.2);
            color: var(--danger);
        }

        .working {
            background: rgba(253, 203, 110, 0.2);
            color: var(--warning);
        }

        .log-panel {
            background: rgba(25, 25, 35, 0.9);
            border-radius: 15px;
            padding: 25px;
            border: 1px solid rgba(108, 92, 231, 0.2);
            margin-bottom: 30px;
        }

        .log-container {
            height: 200px;
            overflow-y: auto;
            background: rgba(15, 15, 25, 0.5);
            border-radius: 10px;
            padding: 15px;
            margin-top: 15px;
            font-family: 'Courier New', monospace;
            font-size: 0.9rem;
        }

        .log-entry {
            padding: 5px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
            color: #ccc;
        }

        .log-time {
            color: var(--primary);
            margin-right: 10px;
        }

        .log-success {
            color: var(--success);
        }

        .log-warning {
            color: var(--warning);
        }

        .log-error {
            color: var(--danger);
        }

        .footer {
            text-align: center;
            padding: 20px;
            color: #666;
            font-size: 0.9rem;
            border-top: 1px solid rgba(255, 255, 255, 0.05);
        }

        .keybind {
            display: inline-block;
            background: rgba(108, 92, 231, 0.2);
            padding: 3px 8px;
            border-radius: 5px;
            font-family: monospace;
            margin: 0 3px;
            border: 1px solid rgba(108, 92, 231, 0.3);
        }

        .notification {
            position: fixed;
            top: 20px;
            right: 20px;
            background: rgba(25, 25, 35, 0.95);
            padding: 15px 25px;
            border-radius: 10px;
            border-left: 5px solid var(--primary);
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.3);
            display: none;
            z-index: 1000;
            max-width: 400px;
            backdrop-filter: blur(10px);
        }

        .notification.show {
            display: block;
            animation: slideInRight 0.3s ease-out;
        }

        @keyframes slideInRight {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .fruits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
            gap: 10px;
            margin-top: 15px;
        }

        .fruit-item {
            padding: 10px;
            background: rgba(15, 15, 25, 0.5);
            border-radius: 8px;
            text-align: center;
            cursor: pointer;
            transition: all 0.2s;
            border: 2px solid transparent;
        }

        .fruit-item:hover {
            background: rgba(108, 92, 231, 0.1);
            border-color: var(--primary);
        }

        .fruit-item.selected {
            background: rgba(108, 92, 231, 0.2);
            border-color: var(--primary);
        }

        .fruit-icon {
            font-size: 1.5rem;
            margin-bottom: 5px;
            color: var(--warning);
        }

        .progress-bar {
            height: 8px;
            background: rgba(15, 15, 25, 0.8);
            border-radius: 4px;
            overflow: hidden;
            margin: 15px 0;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(to right, var(--primary), var(--secondary));
            border-radius: 4px;
            width: 0%;
            transition: width 0.5s;
        }

        .stats {
            display: flex;
            justify-content: space-between;
            font-size: 0.9rem;
            color: var(--secondary);
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1 class="logo">MizinHUB <span class="version">Blox Fruits v3.0</span></h1>
            <p class="subtitle">Automação completa para Blox Fruits - Use com responsabilidade</p>
        </div>

        <div class="main-panel">
            <!-- Módulo de Farm Automático -->
            <div class="module">
                <h2 class="module-title"><i class="fas fa-robot"></i> Farm Automático</h2>
                
                <select class="dropdown" id="farmType">
                    <option value="npcs">NPCs Normais</option>
                    <option value="bosses">Bosses</option>
                    <option value="sea_beasts">Sea Beasts</option>
                    <option value="raids">Raids</option>
                    <option value="fruits">Busca de Frutas</option>
                </select>
                
                <button id="startFarm" class="btn btn-success">
                    <i class="fas fa-play"></i> INICIAR FARM
                </button>
                
                <button id="stopFarm" class="btn btn-danger" disabled>
                    <i class="fas fa-stop"></i> PARAR FARM
                </button>
                
                <div class="option-group">
                    <div class="checkbox">
                        <input type="checkbox" id="autoSell" checked>
                        <label for="autoSell">Vender automaticamente drops</label>
                    </div>
                    <div class="checkbox">
                        <input type="checkbox" id="autoHaki" checked>
                        <label for="autoHaki">Usar Haki automaticamente</label>
                    </div>
                    <div class="checkbox">
                        <input type="checkbox" id="avoidPlayers">
                        <label for="avoidPlayers">Evitar jogadores</label>
                    </div>
                </div>
                
                <div class="slider-container">
                    <div class="slider-label">
                        <span>Velocidade do Farm</span>
                        <span id="farmSpeedValue">Normal</span>
                    </div>
                    <input type="range" min="1" max="3" value="2" class="slider" id="farmSpeed">
                </div>
            </div>

            <!-- Módulo de Raid -->
            <div class="module">
                <h2 class="module-title"><i class="fas fa-dungeon"></i> Sistema de Raid</h2>
                
                <select class="dropdown" id="raidType">
                    <option value="flame">Flame Raid</option>
                    <option value="ice">Ice Raid</option>
                    <option value="quake">Quake Raid</option>
                    <option value="light">Light Raid</option>
                    <option value="dark">Dark Raid</option>
                    <option value="dough">Dough Raid</option>
                </select>
                
                <button id="startRaid" class="btn btn-warning">
                    <i class="fas fa-fire"></i> INICIAR RAID
                </button>
                
                <button id="stopRaid" class="btn btn-danger" disabled>
                    <i class="fas fa-times-circle"></i> PARAR RAID
                </button>
                
                <div class="option-group">
                    <div class="checkbox">
                        <input type="checkbox" id="autoJoinRaid" checked>
                        <label for="autoJoinRaid">Entrar automaticamente em raids</label>
                    </div>
                    <div class="checkbox">
                        <input type="checkbox" id="autoAwaken" checked>
                        <label for="autoAwaken">Tentar awaken automático</label>
                    </div>
                </div>
                
                <div class="progress-bar">
                    <div class="progress-fill" id="raidProgress"></div>
                </div>
                <div class="stats">
                    <span id="raidTimer">00:00</span>
                    <span id="raidStatus">Pronto</span>
                </div>
            </div>

            <!-- Módulo de ESP e Aimbot -->
            <div class="module">
                <h2 class="module-title"><i class="fas fa-crosshairs"></i> ESP & Aimbot</h2>
                
                <button id="toggleESP" class="btn btn-primary">
                    <i class="fas fa-eye"></i> ATIVAR ESP
                </button>
                
                <button id="toggleAimbot" class="btn btn-primary">
                    <i class="fas fa-bullseye"></i> ATIVAR AIMBOT
                </button>
                
                <div class="option-group">
                    <div class="checkbox">
                        <input type="checkbox" id="espPlayers" checked>
                        <label for="espPlayers">Mostrar jogadores</label>
                    </div>
                    <div class="checkbox">
                        <input type="checkbox" id="espFruits" checked>
                        <label for="espFruits">Mostrar frutas</label>
                    </div>
                    <div class="checkbox">
                        <input type="checkbox" id="espChests">
                        <label for="espChests">Mostrar chests</label>
                    </div>
                    <div class="checkbox">
                        <input type="checkbox" id="espBosses" checked>
                        <label for="espBosses">Mostrar bosses</label>
                    </div>
                </div>
                
                <div class="slider-container">
                    <div class="slider-label">
                        <span>Distância do ESP</span>
                        <span id="espDistanceValue">500m</span>
                    </div>
                    <input type="range" min="100" max="2000" value="500" step="100" class="slider" id="espDistance">
                </div>
            </div>

            <!-- Módulo de Frutas -->
            <div class="module">
                <h2 class="module-title"><i class="fas fa-apple-alt"></i> Gerenciador de Frutas</h2>
                
                <div class="fruits-grid" id="fruitsList">
                    <!-- Frutas serão geradas por JavaScript -->
                </div>
                
                <select class="dropdown" id="fruitAction">
                    <option value="store">Armazenar no inventário</option>
                    <option value="eat">Comer fruta</option>
                    <option value="drop">Dropar fruta</option>
                    <option value="trade">Preparar para trade</option>
                </select>
                
                <button id="autoFindFruit" class="btn btn-success">
                    <i class="fas fa-search"></i> BUSCAR FRUTAS
                </button>
                
                <div class="checkbox" style="margin-top: 15px;">
                    <input type="checkbox" id="notifyLegendary">
                    <label for="notifyLegendary">Notificar frutas lendárias</label>
                </div>
            </div>

            <!-- Módulo de Boss -->
            <div class="module">
                <h2 class="module-title"><i class="fas fa-crown"></i> Farm de Boss</h2>
                
                <select class="dropdown" id="bossSelect">
                    <option value="don_swan">Don Swan</option>
                    <option value="darkbeard">Darkbeard</option>
                    <option value="cake_queen">Cake Queen</option>
                    <option value="dough_king">Dough King</option>
                    <option value="rip_indra">Rip Indra</option>
                    <option value="all_bosses">Todos os Bosses</option>
                </select>
                
                <button id="startBossFarm" class="btn btn-danger">
                    <i class="fas fa-skull-crossbones"></i> FARMAR BOSS
                </button>
                
                <div class="option-group">
                    <div class="checkbox">
                        <input type="checkbox" id="bossHop" checked>
                        <label for="bossHop">Trocar de server se ocupado</label>
                    </div>
                    <div class="checkbox">
                        <input type="checkbox" id="bossAvoid" checked>
                        <label for="bossAvoid">Evitar PvP durante farm</label>
                    </div>
                </div>
                
                <div class="stats" style="margin-top: 15px;">
                    <span>Kills: <span id="bossKills">0</span></span>
                    <span>Drops: <span id="bossDrops">0</span></span>
                </div>
            </div>

            <!-- Módulo de Sea Beast -->
            <div class="module">
                <h2 class="module-title"><i class="fas fa-fish"></i> Sea Beast Automático</h2>
                
                <button id="startSeaBeast" class="btn btn-primary">
                    <i class="fas fa-water"></i> CAÇAR SEA BEAST
                </button>
                
                <button id="stopSeaBeast" class="btn btn-danger" disabled>
                    <i class="fas fa-stop"></i> PARAR CAÇA
                </button>
                
                <div class="option-group">
                    <div class="checkbox">
                        <input type="checkbox" id="autoBoat" checked>
                        <label for="autoBoat">Usar barco automaticamente</label>
                    </div>
                    <div class="checkbox">
                        <input type="checkbox" id="seaBeastESP" checked>
                        <label for="seaBeastESP">ESP para Sea Beasts</label>
                    </div>
                    <div class="checkbox">
                        <input type="checkbox" id="collectDrops" checked>
                        <label for="collectDrops">Coletar drops automaticamente</label>
                    </div>
                </div>
                
                <div class="slider-container">
                    <div class="slider-label">
                        <span>Distância de busca</span>
                        <span id="seaBeastDistanceValue">1000m</span>
                    </div>
                    <input type="range" min="500" max="5000" value="1000" step="100" class="slider" id="seaBeastDistance">
                </div>
            </div>
        </div>

        <!-- Painel de Status -->
        <div class="status-panel">
            <h2 class="module-title"><i class="fas fa-chart-line"></i> Status do Sistema</h2>
            <div class="status-grid">
                <div class="status-item">
                    <span class="status-name">Farm Automático</span>
                    <span class="status-value inactive" id="statusFarm">INATIVO</span>
                </div>
                <div class="status-item">
                    <span class="status-name">Raid em Andamento</span>
                    <span class="status-value inactive" id="statusRaid">INATIVO</span>
                </div>
                <div class="status-item">
                    <span class="status-name">ESP Ativo</span>
                    <span class="status-value inactive" id="statusESP">INATIVO</span>
                </div>
                <div class="status-item">
                    <span class="status-name">Sea Beast</span>
                    <span class="status-value inactive" id="statusSeaBeast">INATIVO</span>
                </div>
                <div class="status-item">
                    <span class="status-name">Boss Farm</span>
                    <span class="status-value inactive" id="statusBoss">INATIVO</span>
                </div>
                <div class="status-item">
                    <span class="status-name">Conexão Roblox</span>
                    <span class="status-value active" id="statusConnection">CONECTADO</span>
                </div>
                <div class="status-item">
                    <span class="status-name">Script Ativo</span>
                    <span class="status-value active" id="statusScript">ATIVO</span>
                </div>
                <div class="status-item">
                    <span class="status-name">Frutas Encontradas</span>
                    <span class="status-value" id="statusFruits">0</span>
                </div>
            </div>
        </div>

        <!-- Painel de Logs -->
        <div class="log-panel">
            <h2 class="module-title"><i class="fas fa-clipboard-list"></i> Logs do Sistema</h2>
            <div class="log-container" id="logContainer">
                <!-- Logs serão adicionados aqui -->
            </div>
            <button id="clearLogs" class="btn" style="margin-top: 15px; background: rgba(255,255,255,0.1);">
                <i class="fas fa-trash"></i> Limpar Logs
            </button>
        </div>

        <div class="footer">
            <p>MizinHUB Blox Fruits v3.0 | Script para fins educacionais | Use apenas em servidores privados</p>
            <p>Atalhos: <span class="keybind">F1</span> Interface | <span class="keybind">F2</span> Farm | <span class="keybind">F3</span> ESP | <span class="keybind">F4</span> Parar tudo</p>
            <p style="margin-top: 10px; color: var(--warning);">⚠️ Não use em servidores públicos para evitar banimento</p>
        </div>
    </div>

    <!-- Notificação -->
    <div class="notification" id="notification">
        <div id="notificationText">MizinHUB inicializado com sucesso!</div>
    </div>

    <script>
        // Dados do sistema
        const bloxFruitsData = {
            fruits: [
                { name: "Bomb", rarity: "Common", icon: "💣" },
                { name: "Spike", rarity: "Common", icon: "🦔" },
                { name: "Chop", rarity: "Common", icon: "✋" },
                { name: "Spring", rarity: "Common", icon: "🦘" },
                { name: "Smoke", rarity: "Uncommon", icon: "💨" },
                { name: "Flame", rarity: "Uncommon", icon: "🔥" },
                { name: "Ice", rarity: "Uncommon", icon: "❄️" },
                { name: "Sand", rarity: "Uncommon", icon: "🏜️" },
                { name: "Dark", rarity: "Rare", icon: "🌑" },
                { name: "Light", rarity: "Rare", icon: "☀️" },
                { name: "Rubber", rarity: "Rare", icon: "🛞" },
                { name: "Quake", rarity: "Legendary", icon: "🌋" },
                { name: "Dragon", rarity: "Legendary", icon: "🐉" },
                { name: "Venom", rarity: "Legendary", icon: "🐍" },
                { name: "Dough", rarity: "Mythical", icon: "🍞" },
                { name: "Leopard", rarity: "Mythical", icon: "🐆" }
            ],
            bosses: [
                "Don Swan", "Darkbeard", "Cake Queen", "Dough King", "Rip Indra"
            ],
            raids: [
                "Flame", "Ice", "Quake", "Light", "Dark", "Dough"
            ]
        };

        // Estado do sistema
        let systemState = {
            farmActive: false,
            raidActive: false,
            espActive: false,
            aimbotActive: false,
            seaBeastActive: false,
            bossFarmActive: false,
            selectedFruit: null,
            bossKills: 0,
            bossDrops: 0,
            fruitsFound: 0,
            raidTimer: null,
            raidStartTime: null,
            logs: []
        };

        // Elementos DOM
        const notification = document.getElementById('notification');
        const notificationText = document.getElementById('notificationText');
        const logContainer = document.getElementById('logContainer');
        const fruitsList = document.getElementById('fruitsList');
        const raidProgress = document.getElementById('raidProgress');
        const raidTimer = document.getElementById('raidTimer');
        const raidStatus = document.getElementById('raidStatus');
        const bossKillsElement = document.getElementById('bossKills');
        const bossDropsElement = document.getElementById('bossDrops');

        // Status elements
        const statusElements = {
            farm: document.getElementById('statusFarm'),
            raid: document.getElementById('statusRaid'),
            esp: document.getElementById('statusESP'),
            seaBeast: document.getElementById('statusSeaBeast'),
            boss: document.getElementById('statusBoss'),
            fruits: document.getElementById('statusFruits')
        };

        // Inicialização
        function init() {
            // Gerar lista de frutas
            generateFruitsList();
            
            // Configurar event listeners
            setupEventListeners();
            
            // Adicionar log inicial
            addLog("Sistema inicializado", "success");
            addLog("Conectado ao Roblox", "success");
            addLog("MizinHUB Blox Fruits carregado", "success");
            
            // Mostrar notificação
            showNotification("MizinHUB Blox Fruits inicializado!");
            
            // Atualizar status
            updateStatus();
            
            // Simular conexão com Roblox
            simulateConnection();
        }

        // Gerar lista de frutas
        function generateFruitsList() {
            fruitsList.innerHTML = '';
            bloxFruitsData.fruits.forEach(fruit => {
                const fruitItem = document.createElement('div');
                fruitItem.className = 'fruit-item';
                fruitItem.innerHTML = `
                    <div class="fruit-icon">${fruit.icon}</div>
                    <div>${fruit.name}</div>
                    <small style="color: ${getRarityColor(fruit.rarity)}">${fruit.rarity}</small>
                `;
                fruitItem.addEventListener('click', () => selectFruit(fruit));
                fruitsList.appendChild(fruitItem);
            });
        }

        // Configurar event listeners
        function setupEventListeners() {
            // Farm Automático
            document.getElementById('startFarm').addEventListener('click', startFarm);
            document.getElementById('stopFarm').addEventListener('click', stopFarm);
            
            // Raid
            document.getElementById('startRaid').addEventListener('click', startRaid);
            document.getElementById('stopRaid').addEventListener('click', stopRaid);
            
            // ESP & Aimbot
            document.getElementById('toggleESP').addEventListener('click', toggleESP);
            document.getElementById('toggleAimbot').addEventListener('click', toggleAimbot);
            
            // Frutas
            document.getElementById('autoFindFruit').addEventListener('click', autoFindFruit);
            
            // Boss
            document.getElementById('startBossFarm').addEventListener('click', startBossFarm);
            
            // Sea Beast
            document.getElementById('startSeaBeast').addEventListener('click', startSeaBeast);
            document.getElementById('stopSeaBeast').addEventListener('click', stopSeaBeast);
            
            // Limpar logs
            document.getElementById('clearLogs').addEventListener('click', clearLogs);
            
            // Sliders
            document.getElementById('farmSpeed').addEventListener('input', updateFarmSpeed);
            document.getElementById('espDistance').addEventListener('input', updateESPDistance);
            document.getElementById('seaBeastDistance').addEventListener('input', updateSeaBeastDistance);
            
            // Atalhos de teclado
            document.addEventListener('keydown', handleKeybind);
        }

        // Funções principais
        function startFarm() {
            const farmType = document.getElementById('farmType').value;
            systemState.farmActive = true;
            
            updateButtonState('startFarm', 'stopFarm', true);
            statusElements.farm.textContent = 'ATIVO';
            statusElements.farm.className = 'status-value active';
            
            addLog(`Farm automático iniciado (${farmType})`, "success");
            showNotification(`Farm de ${farmType} iniciado`);
            
            // Simular farm
            simulateFarm(farmType);
        }

        function stopFarm() {
            systemState.farmActive = false;
            
            updateButtonState('startFarm', 'stopFarm', false);
            statusElements.farm.textContent = 'INATIVO';
            statusElements.farm.className = 'status-value inactive';
            
            addLog("Farm automático parado", "warning");
            showNotification("Farm parado");
        }

        function startRaid() {
            const raidType = document.getElementById('raidType').value;
            systemState.raidActive = true;
            systemState.raidStartTime = new Date();
            
            updateButtonState('startRaid', 'stopRaid', true);
            statusElements.raid.textContent = 'EM ANDAMENTO';
            statusElements.raid.className = 'status-value working';
            
            addLog(`Raid ${raidType} iniciada`, "success");
            showNotification(`Raid ${raidType} iniciada`);
            
            // Iniciar timer da raid
            startRaidTimer();
        }

        function stopRaid() {
            systemState.raidActive = false;
            
            updateButtonState('startRaid', 'stopRaid', false);
            statusElements.raid.textContent = 'INATIVO';
            statusElements.raid.className = 'status-value inactive';
            
            clearInterval(systemState.raidTimer);
            raidProgress.style.width = '0%';
            raidTimer.textContent = '00:00';
            raidStatus.textContent = 'Pronto';
            
            addLog("Raid parada", "warning");
            showNotification("Raid parada");
        }

        function toggleESP() {
            systemState.espActive = !systemState.espActive;
            const button = document.getElementById('toggleESP');
            
            if (systemState.espActive) {
                button.innerHTML = '<i class="fas fa-eye-slash"></i> DESATIVAR ESP';
                button.className = 'btn btn-danger';
                statusElements.esp.textContent = 'ATIVO';
                statusElements.esp.className = 'status-value active';
                addLog("ESP ativado", "success");
                showNotification("ESP ativado");
            } else {
                button.innerHTML = '<i class="fas fa-eye"></i> ATIVAR ESP';
                button.className = 'btn btn-primary';
                statusElements.esp.textContent = 'INATIVO';
                statusElements.esp.className = 'status-value inactive';
                addLog("ESP desativado", "warning");
                showNotification("ESP desativado");
            }
        }

        function toggleAimbot() {
            systemState.aimbotActive = !systemState.aimbotActive;
            const button = document.getElementById('toggleAimbot');
            
            if (systemState.aimbotActive) {
                button.innerHTML = '<i class="fas fa-times-circle"></i
