# snake-game
my game 

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>لعبة الثعبان</title>
  <style>
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, -apple-system, sans-serif;
    }

    body {
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: #0f172a;
      color: #f8fafc;
      padding: 16px;
      gap: 14px;
    }

    .hud {
      width: 400px;
      max-width: 100%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      background: #1e293b;
      padding: 12px 16px;
      border-radius: 12px;
      font-size: 1rem;
      font-weight: 700;
    }

    .score span {
      color: #4ade80;
    }

    .best span {
      color: #facc15;
    }

    .board-wrap {
      position: relative;
      width: 400px;
      max-width: 100%;
      aspect-ratio: 1 / 1;
    }

    canvas {
      width: 100%;
      height: 100%;
      display: block;
      background: #111827;
      border: 2px solid #334155;
      border-radius: 14px;
    }

    .overlay {
      position: absolute;
      inset: 0;
      background: rgba(15, 23, 42, 0.82);
      border-radius: 14px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: 12px;
      text-align: center;
      padding: 20px;
    }

    .overlay.hidden {
      display: none;
    }

    .overlay h1 {
      font-size: 1.6rem;
    }

    .overlay p {
      color: #cbd5e1;
      font-size: 0.95rem;
    }

    button {
      background: #22c55e;
      color: #052e16;
      border: none;
      padding: 10px 22px;
      border-radius: 10px;
      font-size: 1rem;
      font-weight: 700;
      cursor: pointer;
    }

    button:hover {
      background: #4ade80;
    }

    .controls {
      display: grid;
      grid-template-columns: repeat(3, 56px);
      grid-template-rows: repeat(2, 50px);
      gap: 8px;
      margin-top: 4px;
    }

    .ctrl-btn {
      background: #1e293b;
      color: #f8fafc;
      border: 1px solid #334155;
      border-radius: 10px;
      font-size: 1.1rem;
      padding: 0;
    }

    .ctrl-btn:hover {
      background: #334155;
    }

    .up { grid-column: 2; grid-row: 1; }
    .left { grid-column: 1; grid-row: 2; }
    .down { grid-column: 2; grid-row: 2; }
    .right { grid-column: 3; grid-row: 2; }
  </style>
</head>
<body>
  <div class="hud">
    <div class="score">النقاط: <span id="score">0</span></div>
    <div class="best">الأعلى: <span id="best">0</span></div>
  </div>

  <div class="board-wrap">
    <canvas id="game" width="400" height="400"></canvas>
    <div id="overlay" class="overlay">
      <h1 id="overlayTitle">لعبة الثعبان</h1>
      <p id="overlayText">استخدم الأسهم أو WASD للتحرك وتجنب الاصطدام</p>
      <button id="startBtn" type="button">ابدأ اللعب</button>
    </div>
  </div>

  <div class="controls" aria-label="أزرار التحكم">
    <button class="ctrl-btn up" data-dir="up" type="button">▲</button>
    <button class="ctrl-btn left" data-dir="left" type="button">◄</button>
    <button class="ctrl-btn down" data-dir="down" type="button">▼</button>
    <button class="ctrl-btn right" data-dir="right" type="button">►</button>
  </div>

  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");
    const scoreEl = document.getElementById("score");
    const bestEl = document.getElementById("best");
    const overlay = document.getElementById("overlay");
    const overlayTitle = document.getElementById("overlayTitle");
    const overlayText = document.getElementById("overlayText");
    const startBtn = document.getElementById("startBtn");

    const gridSize = 20;
    const tileCount = canvas.width / gridSize;

    let snake = [];
    let dir = { x: 1, y: 0 };
    let nextDir = { x: 1, y: 0 };
    let food = { x: 10, y: 10 };
    let score = 0;
    let bestScore = Number(localStorage.getItem("snakeBestScore") || 0);
    let gameLoop = null;
    let isRunning = false;

    bestEl.textContent = bestScore;

    function randomFood() {
      let pos;
      do {
        pos = {
          x: Math.floor(Math.random() * tileCount),
          y: Math.floor(Math.random() * tileCount)
        };
      } while (snake.some((part) => part.x === pos.x && part.y === pos.y));
      return pos;
    }

    function resetGame() {
      snake = [
        { x: 6, y: 10 },
        { x: 5, y: 10 },
        { x: 4, y: 10 }
      ];
      dir = { x: 1, y: 0 };
      nextDir = { x: 1, y: 0 };
      score = 0;
      scoreEl.textContent = score;
      food = randomFood();
    }

    function draw() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);

      ctx.strokeStyle = "rgba(148, 163, 184, 0.06)";
      ctx.lineWidth = 1;
      for (let i = 1; i < tileCount; i++) {
        ctx.beginPath();
        ctx.moveTo(i * gridSize, 0);
        ctx.lineTo(i * gridSize, canvas.height);
        ctx.stroke();

        ctx.beginPath();
        ctx.moveTo(0, i * gridSize);
        ctx.lineTo(canvas.width, i * gridSize);
        ctx.stroke();
      }

      ctx.fillStyle = "#ef4444";
      ctx.beginPath();
      ctx.arc(
        food.x * gridSize + gridSize / 2,
        food.y * gridSize + gridSize / 2,
        gridSize * 0.4,
        0,
        Math.PI * 2
      );
      ctx.fill();

      snake.forEach((part, idx) => {
        ctx.fillStyle = idx === 0 ? "#4ade80" : "#22c55e";
        ctx.fillRect(
          part.x * gridSize + 1,
          part.y * gridSize + 1,
          gridSize - 2,
          gridSize - 2
        );
      });
    }

    function gameOver() {
      clearInterval(gameLoop);
      isRunning = false;
      overlayTitle.textContent = "انتهت اللعبة";
      overlayText.textContent = `مجموع نقاطك: ${score}`;
      startBtn.textContent = "العب مرة أخرى";
      overlay.classList.remove("hidden");
    }

    function step() {
      dir = nextDir;
      const head = { x: snake[0].x + dir.x, y: snake[0].y + dir.y };

      if (head.x < 0 || head.x >= tileCount || head.y < 0 || head.y >= tileCount) {
        gameOver();
        return;
      }

      if (snake.some((part) => part.x === head.x && part.y === head.y)) {
        gameOver();
        return;
      }

      snake.unshift(head);

      if (head.x === food.x && head.y === food.y) {
        score += 10;
        scoreEl.textContent = score;
        if (score > bestScore) {
          bestScore = score;
          bestEl.textContent = bestScore;
          localStorage.setItem("snakeBestScore", bestScore);
        }
        food = randomFood();
      } else {
        snake.pop();
      }

      draw();
    }

    function setDirection(newDir) {
      if (!isRunning) return;
      if (newDir.x === -dir.x && newDir.y === -dir.y) return;
      nextDir = newDir;
    }

    function startGame() {
      resetGame();
      draw();
      overlay.classList.add("hidden");
      isRunning = true;
      clearInterval(gameLoop);
      gameLoop = setInterval(step, 120);
    }

    document.addEventListener("keydown", (e) => {
      const key = e.key.toLowerCase();
      if (key === "arrowup" || key === "w") {
        e.preventDefault();
        setDirection({ x: 0, y: -1 });
      } else if (key === "arrowdown" || key === "s") {
        e.preventDefault();
        setDirection({ x: 0, y: 1 });
      } else if (key === "arrowleft" || key === "a") {
        e.preventDefault();
        setDirection({ x: -1, y: 0 });
      } else if (key === "arrowright" || key === "d") {
        e.preventDefault();
        setDirection({ x: 1, y: 0 });
      }
    });

    document.querySelectorAll(".ctrl-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        const map = {
          up: { x: 0, y: -1 },
          down: { x: 0, y: 1 },
          left: { x: -1, y: 0 },
          right: { x: 1, y: 0 }
        };
        setDirection(map[btn.dataset.dir]);
      });
    });

    startBtn.addEventListener("click", startGame);
    resetGame();
    draw();
  </script>
</body>
</html>

```
