<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MizinHUB</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background: linear-gradient(135deg, #0c0c0c 0%, #1a1a2e 100%);
            color: #fff;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
        }

        .container {
            width: 100%;
            max-width: 900px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            margin-bottom: 30px;
        }

        .logo {
            font-size: 3.5rem;
            font-weight: 800;
            background: linear-gradient(to right, #00dbde, #fc00ff);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
            margin-bottom: 10px;
            letter-spacing: 2px;
            text-shadow: 0 0 10px rgba(0, 219, 222, 0.3);
        }

        .subtitle {
            color: #aaa;
            font-size: 1.1rem;
            letter-spacing: 1px;
        }

        .ui-container {
            background-color: rgba(15, 15, 25, 0.9);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 15px 35px rgba(0, 0, 0, 0.5);
            border: 1px solid rgba(100, 100, 255, 0.1);
            backdrop-filter: blur(10px);
        }

        .panel {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
            margin-bottom: 30px;
        }

        .module {
            flex: 1;
            min-width: 300px;
            background: rgba(30, 30, 46, 0.7);
            border-radius: 15px;
            padding: 25px;
            border: 1px solid rgba(100, 100, 255, 0.15);
            transition: transform 0.3s, box-shadow 0.3s;
        }

        .module:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.3);
        }

        .module-title {
            font-size: 1.8rem;
            margin-bottom: 20px;
            color: #6c8cff;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .module-title i {
            font-size: 1.5rem;
        }

        .btn {
            width: 100%;
            padding: 18px;
            border: none;
            border-radius: 10px;
            font-size: 1.2rem;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            justify-content: center;
            align-items: center;
            gap: 12px;
            margin-bottom: 15px;
            letter-spacing: 1px;
        }

        .btn-primary {
            background: linear-gradient(to right, #00dbde, #6c8cff);
            color: white;
        }

        .btn-primary:hover {
            background: linear-gradient(to right, #6c8cff, #00dbde);
            box-shadow: 0 0 15px rgba(108, 140, 255, 0.5);
        }

        .btn-danger {
            background: linear-gradient(to right, #ff416c, #ff4b2b);
            color: white;
        }

        .btn-danger:hover {
            background: linear-gradient(to right, #ff4b2b, #ff416c);
            box-shadow: 0 0 15px rgba(255, 65, 108, 0.5);
        }

        .btn-success {
            background: linear-gradient(to right, #00b09b, #96c93d);
            color: white;
        }

        .btn-success:hover {
            background: linear-gradient(to right, #96c93d, #00b09b);
            box-shadow: 0 0 15px rgba(150, 201, 61, 0.5);
        }

        .textbox-container {
            margin-top: 20px;
        }

        .textbox-label {
            display: block;
            margin-bottom: 10px;
            color: #aaa;
            font-size: 1rem;
        }

        .textbox {
            width: 100%;
            padding: 15px;
            background-color: rgba(10, 10, 20, 0.8);
            border: 1px solid rgba(100, 100, 255, 0.2);
            border-radius: 10px;
            color: white;
            font-size: 1.1rem;
            outline: none;
            transition: border 0.3s;
        }

        .textbox:focus {
            border: 1px solid #6c8cff;
        }

        .status-container {
            margin-top: 25px;
            padding: 20px;
            background-color: rgba(10, 10, 20, 0.6);
            border-radius: 10px;
            border-left: 4px solid #6c8cff;
        }

        .status-title {
            font-size: 1.3rem;
            margin-bottom: 15px;
            color: #6c8cff;
        }

        .status-item {
            display: flex;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }

        .status-value {
            font-weight: 600;
        }

        .active {
            color: #00ff88;
        }

        .inactive {
            color: #ff5555;
        }

        .aimbot-circle {
            position: fixed;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 120px;
            height: 120px;
            border-radius: 50%;
            border: 3px solid rgba(255, 50, 50, 0.8);
            box-shadow: 0 0 20px rgba(255, 50, 50, 0.5);
            pointer-events: none;
            z-index: 1000;
            display: none;
        }

        .circle-center {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 10px;
            height: 10px;
            background-color: rgba(255, 50, 50, 0.9);
            border-radius: 50%;
        }

        .footer {
            text-align: center;
            margin-top: 30px;
            color: #666;
            font-size: 0.9rem;
        }

        .notification {
            position: fixed;
            bottom: 20px;
            right: 20px;
            padding: 15px 25px;
            background-color: rgba(30, 30, 46, 0.95);
            border-radius: 10px;
            border-left: 5px solid #6c8cff;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
            display: none;
            z-index: 2000;
            max-width: 350px;
        }

        .notification.show {
            display: block;
            animation: slideIn 0.5s ease-out;
        }

        @keyframes slideIn {
            from { transform: translateX(100%); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .slider-container {
            margin-top: 20px;
        }

        .slider-label {
            display: flex;
            justify-content: space-between;
            margin-bottom: 10px;
            color: #aaa;
        }

        .slider {
            width: 100%;
            height: 10px;
            border-radius: 5px;
            background: rgba(10, 10, 20, 0.8);
            outline: none;
            -webkit-appearance: none;
        }

        .slider::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 25px;
            height: 25px;
            border-radius: 50%;
            background: #6c8cff;
            cursor: pointer;
        }

        .keybind {
            display: inline-block;
            background-color: rgba(30, 30, 46, 0.9);
            padding: 5px 10px;
            border-radius: 5px;
            border: 1px solid rgba(100, 100, 255, 0.3);
            font-family: monospace;
            margin: 0 5px;
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <h1 class="logo">MizinHUB</h1>
            <p class="subtitle">Controle avançado para jogos - Use com responsabilidade</p>
        </div>

        <div class="ui-container">
            <div class="panel">
                <div class="module">
                    <h2 class="module-title"><i class="fas fa-crosshairs"></i> Controle de Aimbot</h2>
                    
                    <button id="aimbotBtn" class="btn btn-primary">
                        <i class="fas fa-bullseye"></i> ATIVAR AIMBOT
                    </button>
                    
                    <button id="deactivateAimbotBtn" class="btn btn-danger">
                        <i class="fas fa-times-circle"></i> DESATIVAR AIMBOT
                    </button>
                    
                    <div class="slider-container">
                        <div class="slider-label">
                            <span>Sensibilidade do Aimbot</span>
                            <span id="sensitivityValue">50%</span>
                        </div>
                        <input type="range" min="1" max="100" value="50" class="slider" id="sensitivitySlider">
                    </div>
                    
                    <div class="textbox-container">
                        <label class="textbox-label">Tecla de ativação do Aimbot</label>
                        <input type="text" class="textbox" id="aimbotKey" value="ALT" readonly>
                    </div>
                </div>

                <div class="module">
                    <h2 class="module-title"><i class="fas fa-feather-alt"></i> Controle de Fly</h2>
                    
                    <button id="flyBtn" class="btn btn-success">
                        <i class="fas fa-rocket"></i> ATIVAR FLY
                    </button>
                    
                    <button id="deactivateFlyBtn" class="btn btn-danger">
                        <i class="fas fa-times-circle"></i> DESATIVAR FLY
                    </button>
                    
                    <div class="textbox-container">
                        <label class="textbox-label">Velocidade do Fly</label>
                        <input type="text" class="textbox" id="flySpeed" value="10">
                    </div>
                    
                    <div class="textbox-container">
                        <label class="textbox-label">Tecla para subir (Fly)</label>
                        <input type="text" class="textbox" id="flyUpKey" value="SPACE" readonly>
                    </div>
                    
                    <div class="textbox-container">
                        <label class="textbox-label">Tecla para descer (Fly)</label>
                        <input type="text" class="textbox" id="flyDownKey" value="SHIFT" readonly>
                    </div>
                </div>
            </div>

            <div class="status-container">
                <h3 class="status-title">Status do Sistema</h3>
                <div class="status-item">
                    <span>Aimbot:</span>
                    <span id="aimbotStatus" class="inactive">INATIVO</span>
                </div>
                <div class="status-item">
                    <span>Fly:</span>
                    <span id="flyStatus" class="inactive">INATIVO</span>
                </div>
                <div class="status-item">
                    <span>Conexão com o jogo:</span>
                    <span id="gameStatus" class="active">CONECTADO</span>
                </div>
                <div class="status-item">
                    <span>Detecção de jogadores:</span>
                    <span id="playerDetectionStatus" class="active">ATIVA</span>
                </div>
            </div>
        </div>

        <div class="footer">
            <p>MizinHUB v2.1 | Este software é para fins educacionais. Use apenas em ambientes onde você tenha permissão.</p>
            <p>Pressione <span class="keybind">F1</span> para mostrar/ocultar esta interface</p>
        </div>
    </div>

    <div id="aimbotCircle" class="aimbot-circle">
        <div class="circle-center"></div>
    </div>

    <div id="notification" class="notification">
        <div id="notificationText">Sistema inicializado com sucesso!</div>
    </div>

    <script>
        // Elementos da interface
        const aimbotBtn = document.getElementById('aimbotBtn');
        const deactivateAimbotBtn = document.getElementById('deactivateAimbotBtn');
        const flyBtn = document.getElementById('flyBtn');
        const deactivateFlyBtn = document.getElementById('deactivateFlyBtn');
        const aimbotCircle = document.getElementById('aimbotCircle');
        const sensitivitySlider = document.getElementById('sensitivitySlider');
        const sensitivityValue = document.getElementById('sensitivityValue');
        const aimbotStatus = document.getElementById('aimbotStatus');
        const flyStatus = document.getElementById('flyStatus');
        const gameStatus = document.getElementById('gameStatus');
        const playerDetectionStatus = document.getElementById('playerDetectionStatus');
        const notification = document.getElementById('notification');
        const notificationText = document.getElementById('notificationText');
        const flySpeedInput = document.getElementById('flySpeed');

        // Estado do sistema
        let aimbotActive = false;
        let flyActive = false;
        let sensitivity = 50;

        // Atualizar valor do slider de sensibilidade
        sensitivitySlider.addEventListener('input', function() {
            sensitivity = this.value;
            sensitivityValue.textContent = sensitivity + '%';
            
            if (aimbotActive) {
                showNotification(`Sensibilidade do aimbot ajustada para ${sensitivity}%`);
            }
        });

        // Controle do Aimbot
        aimbotBtn.addEventListener('click', function() {
            aimbotActive = true;
            aimbotCircle.style.display = 'block';
            aimbotStatus.textContent = 'ATIVO';
            aimbotStatus.className = 'status-value active';
            aimbotBtn.disabled = true;
            deactivateAimbotBtn.disabled = false;
            
            showNotification('Aimbot ativado. O círculo vermelho aparecerá no centro da tela.');
            
            // Simular detecção de jogador dentro do círculo
            simulatePlayerDetection();
        });

        deactivateAimbotBtn.addEventListener('click', function() {
            aimbotActive = false;
            aimbotCircle.style.display = 'none';
            aimbotStatus.textContent = 'INATIVO';
            aimbotStatus.className = 'status-value inactive';
            aimbotBtn.disabled = false;
            deactivateAimbotBtn.disabled = true;
            
            showNotification('Aimbot desativado.');
            
            // Parar a simulação de detecção
            clearTimeout(playerDetectionTimeout);
        });

        // Controle do Fly
        flyBtn.addEventListener('click', function() {
            const speed = flySpeedInput.value;
            
            if (!speed || isNaN(speed) || speed <= 0) {
                showNotification('Por favor, insira uma velocidade válida para o Fly.', true);
                return;
            }
            
            flyActive = true;
            flyStatus.textContent = 'ATIVO';
            flyStatus.className = 'status-value active';
            flyBtn.disabled = true;
            deactivateFlyBtn.disabled = false;
            
            showNotification(`Fly ativado com velocidade ${speed}. Use SPACE para subir e SHIFT para descer.`);
        });

        deactivateFlyBtn.addEventListener('click', function() {
            flyActive = false;
            flyStatus.textContent = 'INATIVO';
            flyStatus.className = 'status-value inactive';
            flyBtn.disabled = false;
            deactivateFlyBtn.disabled = true;
            
            showNotification('Fly desativado.');
        });

        // Validação da velocidade do fly
        flySpeedInput.addEventListener('input', function() {
            const value = this.value;
            if (value && !isNaN(value) && value > 0) {
                this.style.borderColor = '#6c8cff';
            } else {
                this.style.borderColor = '#ff5555';
            }
        });

        // Simulação de detecção de jogador para o aimbot
        let playerDetectionTimeout;
        function simulatePlayerDetection() {
            if (!aimbotActive) return;
            
            // Simular aleatoriamente a detecção de um jogador
            const detectPlayer = Math.random() > 0.7;
            
            if (detectPlayer) {
                // Alterar a cor do círculo para indicar detecção
                aimbotCircle.style.borderColor = 'rgba(50, 255, 50, 0.9)';
                aimbotCircle.style.boxShadow = '0 0 30px rgba(50, 255, 50, 0.7)';
                
                // Simular trava na cabeça do jogador
                setTimeout(() => {
                    if (aimbotActive) {
                        aimbotCircle.style.borderColor = 'rgba(255, 50, 50, 0.8)';
                        aimbotCircle.style.boxShadow = '0 0 20px rgba(255, 50, 50, 0.5)';
                    }
                }, 500);
            }
            
            // Continuar a simulação
            playerDetectionTimeout = setTimeout(simulatePlayerDetection, 1000);
        }

        // Função para mostrar notificações
        function showNotification(message, isError = false) {
            notificationText.textContent = message;
            
            if (isError) {
                notification.style.borderLeftColor = '#ff5555';
            } else {
                notification.style.borderLeftColor = '#6c8cff';
            }
            
            notification.classList.add('show');
            
            setTimeout(() => {
                notification.classList.remove('show');
            }, 4000);
        }

        // Simulação de teclas de atalho
        document.addEventListener('keydown', function(event) {
            // F1 para mostrar/ocultar interface (simulação)
            if (event.key === 'F1') {
                event.preventDefault();
                const uiContainer = document.querySelector('.ui-container');
                const footer = document.querySelector('.footer');
                
                if (uiContainer.style.display !== 'none') {
                    uiContainer.style.display = 'none';
                    footer.style.display = 'none';
                    showNotification('Interface ocultada. Pressione F1 novamente para mostrar.');
                } else {
                    uiContainer.style.display = 'block';
                    footer.style.display = 'block';
                    showNotification('Interface mostrada.');
                }
            }
            
            // Tecla ALT para ativar/desativar aimbot rapidamente
            if (event.key === 'Alt' && !event.repeat) {
                if (aimbotActive) {
                    deactivateAimbotBtn.click();
                } else {
                    aimbotBtn.click();
                }
                event.preventDefault();
            }
        });

        // Inicialização
        window.addEventListener('load', function() {
            showNotification('MizinHUB inicializado. Conectado ao jogo.');
            
            // Verificar periodicamente a conexão com o jogo (simulação)
            setInterval(() => {
                // Simular desconexão aleatória (10% de chance)
                if (Math.random() > 0.9) {
                    gameStatus.textContent = 'DESCONECTADO';
                    gameStatus.className = 'status-value inactive';
                    playerDetectionStatus.textContent = 'INATIVA';
                    playerDetectionStatus.className = 'status-value inactive';
                    
                    // Desativar funcionalidades se desconectado
                    if (aimbotActive) deactivateAimbotBtn.click();
                    if (flyActive) deactivateFlyBtn.click();
                    
                    showNotification('Conexão com o jogo perdida. Reconectando...', true);
                    
                    // Simular reconexão após 3 segundos
                    setTimeout(() => {
                        gameStatus.textContent = 'CONECTADO';
                        gameStatus.className = 'status-value active';
                        playerDetectionStatus.textContent = 'ATIVA';
                        playerDetectionStatus.className = 'status-value active';
                        showNotification('Conexão com o jogo restabelecida.');
                    }, 3000);
                }
            }, 10000);
        });
    </script>
</body>
</html>
