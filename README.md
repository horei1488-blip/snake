<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>Змейка - Telegram Mini App</title>
    <script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
    <script src="https://telegram.org/js/telegram-web-app.js"></script>
    <style>
        body {
            background-color: var(--tg-theme-bg-color, #0f172a);
            color: var(--tg-theme-text-color, #f8fafc);
            font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
            touch-action: none;
            user-select: none;
        }
        canvas {
            background-color: #1e293b;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.5);
            border-radius: 0.75rem;
        }
    </style>
</head>
<body class="min-h-screen flex flex-col items-center justify-between p-4 max-w-md mx-auto">

    <!-- Шапка приложения -->
    <div class="w-full flex justify-between items-center bg-slate-800/50 backdrop-blur px-4 py-3 rounded-2xl border border-slate-700/50">
        <div class="flex flex-col">
            <span class="text-xs text-slate-400">Счет</span>
            <span id="scoreText" class="text-xl font-black text-emerald-400">0</span>
        </div>
        <div class="flex flex-col items-end">
            <span class="text-xs text-slate-400">Рекорд</span>
            <span id="highScoreText" class="text-xl font-black text-amber-400">0</span>
        </div>
    </div>

    <!-- Игровое поле -->
    <div class="relative my-auto flex flex-col items-center">
        <canvas id="gameCanvas" width="300" height="300"></canvas>
        
        <!-- Оверлей паузы/старта -->
        <div id="startOverlay" class="absolute inset-0 bg-slate-900/80 backdrop-blur-sm rounded-xl flex flex-col items-center justify-center p-4 text-center">
            <h1 class="text-2xl font-bold mb-2 text-emerald-400">🐍 Змейка</h1>
            <p class="text-slate-300 text-xs mb-6">Соберите как можно больше еды и не врезайтесь в стены или собственный хвост!</p>
            <button id="startBtn" class="bg-emerald-500 hover:bg-emerald-600 active:scale-95 transition px-6 py-3 rounded-xl font-bold text-slate-950 shadow-lg shadow-emerald-500/20">Начать игру</button>
        </div>
    </div>

    <!-- Экранное управление для мобильных устройств (Telegram) -->
    <div class="w-full flex flex-col items-center gap-2 mb-2">
        <div class="flex justify-center w-full">
            <button id="btnUp" class="w-20 h-14 bg-slate-800 hover:bg-slate-700 active:bg-emerald-600 rounded-xl font-bold text-xl shadow-md border border-slate-700 flex items-center justify-center transition">⬆️</button>
        </div>
        <div class="flex justify-between w-full max-w-xs px-4">
            <button id="btnLeft" class="w-20 h-14 bg-slate-800 hover:bg-slate-700 active:bg-emerald-600 rounded-xl font-bold text-xl shadow-md border border-slate-700 flex items-center justify-center transition">⬅️</button>
            <button id="btnDown" class="w-20 h-14 bg-slate-800 hover:bg-slate-700 active:bg-emerald-600 rounded-xl font-bold text-xl shadow-md border border-slate-700 flex items-center justify-center transition">⬇️</button>
            <button id="btnRight" class="w-20 h-14 bg-slate-800 hover:bg-slate-700 active:bg-emerald-600 rounded-xl font-bold text-xl shadow-md border border-slate-700 flex items-center justify-center transition">➡️</button>
        </div>
    </div>

    <!-- Модальное окно при проигрыше -->
    <div id="gameOverModal" class="hidden fixed inset-0 bg-black/70 backdrop-blur-sm flex items-center justify-center p-4 z-50">
        <div class="bg-slate-800 border border-slate-700 p-6 rounded-2xl max-w-xs w-full text-center shadow-2xl">
            <h3 class="text-xl font-bold mb-1 text-red-400">Игра окончена!</h3>
            <p id="finalScoreText" class="text-slate-300 text-sm mb-4">Ваш счет: 0</p>
            <button id="restartBtn" class="w-full bg-emerald-500 hover:bg-emerald-600 py-3 rounded-xl font-bold text-slate-950 transition">Играть снова</button>
        </div>
    </div>

    <script>
        // Инициализация Telegram Web App
        let tg = window.Telegram?.WebApp;
        if (tg) {
            tg.expand();
            tg.ready();
        }

        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        
        const scoreText = document.getElementById('scoreText');
        const highScoreText = document.getElementById('highScoreText');
        const startOverlay = document.getElementById('startOverlay');
        const startBtn = document.getElementById('startBtn');
        const gameOverModal = document.getElementById('gameOverModal');
        const finalScoreText = document.getElementById('finalScoreText');
        const restartBtn = document.getElementById('restartBtn');

        const gridSize = 15;
        const tileCount = 20; // 20 * 15 = 300px
        
        let snake = [];
        let food = { x: 0, y: 0 };
        let dx = 1;
        let dy = 0;
        let score = 0;
        let highScore = localStorage.getItem('snake_high_score') || 0;
        let gameInterval = null;
        let isPlaying = false;
        let changingDirection = false;

        highScoreText.innerText = highScore;

        function resetGame() {
            snake = [
                { x: 10, y: 10 },
                { x: 9, y: 10 },
                { x: 8, y: 10 }
            ];
            dx = 1;
            dy = 0;
            score = 0;
            scoreText.innerText = score;
            spawnFood();
        }

        function spawnFood() {
            food.x = Math.floor(Math.random() * tileCount);
            food.y = Math.floor(Math.random() * tileCount);
            snake.forEach(part => {
                if (part.x === food.x && part.y === food.y) {
                    spawnFood();
                }
            });
        }

        function startGame() {
            startOverlay.classList.add('hidden');
            gameOverModal.classList.add('hidden');
            resetGame();
            isPlaying = true;
            if (gameInterval) clearInterval(gameInterval);
            gameInterval = setInterval(gameLoop, 110);
        }

        function gameLoop() {
            changingDirection = false;
            update();
            if (isPlaying) {
                draw();
            }
        }

        function update() {
            const head = { x: snake[0].x + dx, y: snake[0].y + dy };

            if (head.x < 0 || head.x >= tileCount || head.y < 0 || head.y >= tileCount) {
                endGame();
                return;
            }

            for (let i = 0; i < snake.length; i++) {
                if (head.x === snake[i].x && head.y === snake[i].y) {
                    endGame();
                    return;
                }
            }

            snake.unshift(head);

            if (head.x === food.x && head.y === food.y) {
                score += 10;
                scoreText.innerText = score;
                if (score > highScore) {
                    highScore = score;
                    highScoreText.innerText = highScore;
                    localStorage.setItem('snake_high_score', highScore);
                }
                spawnFood();
                if (tg && tg.HapticFeedback) {
                    tg.HapticFeedback.impactOccurred('medium');
                }
            } else {
                snake.pop();
            }
        }

        function draw() {
            ctx.fillStyle = '#1e293b';
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            ctx.fillStyle = '#f43f5e';
            ctx.beginPath();
            ctx.arc(food.x * gridSize + gridSize/2, food.y * gridSize + gridSize/2, gridSize/2 - 2, 0, Math.PI * 2);
            ctx.fill();

            snake.forEach((part, index) => {
                ctx.fillStyle = index === 0 ? '#34d399' : '#10b981';
                ctx.fillRect(part.x * gridSize + 1, part.y * gridSize + 1, gridSize - 2, gridSize - 2);
            });
        }

        function endGame() {
            isPlaying = false;
            clearInterval(gameInterval);
            finalScoreText.innerText = `Ваш счет: ${score}`;
            gameOverModal.classList.remove('hidden');
            if (tg && tg.HapticFeedback) {
                tg.HapticFeedback.notificationOccurred('error');
            }
        }

        window.addEventListener('keydown', e => {
            if (!isPlaying || changingDirection) return;
            if ((e.key === 'ArrowUp' || e.key === 'w') && dy === 0) { dx = 0; dy = -1; changingDirection = true; }
            if ((e.key === 'ArrowDown' || e.key === 's') && dy === 0) { dx = 0; dy = 1; changingDirection = true; }
            if ((e.key === 'ArrowLeft' || e.key === 'a') && dx === 0) { dx = -1; dy = 0; changingDirection = true; }
            if ((e.key === 'ArrowRight' || e.key === 'd') && dx === 0) { dx = 1; dy = 0; changingDirection = true; }
        });

        document.getElementById('btnUp').addEventListener('click', () => { if (isPlaying && !changingDirection && dy === 0) { dx = 0; dy = -1; changingDirection = true; } });
        document.getElementById('btnDown').addEventListener('click', () => { if (isPlaying && !changingDirection && dy === 0) { dx = 0; dy = 1; changingDirection = true; } });
        document.getElementById('btnLeft').addEventListener('click', () => { if (isPlaying && !changingDirection && dx === 0) { dx = -1; dy = 0; changingDirection = true; } });
        document.getElementById('btnRight').addEventListener('click', () => { if (isPlaying && !changingDirection && dx === 0) { dx = 1; dy = 0; changingDirection = true; } });

        startBtn.addEventListener('click', startGame);
        restartBtn.addEventListener('click', startGame);
    </script>
</body>
</html>
