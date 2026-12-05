<!DOCTYPE html>
<html lang="ckb" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>یاریی پاتێرنی لۆژیکی</title>
  <style>
    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, sans-serif;
    }
    body {
      margin: 0;
      min-height: 100vh;
      background: #0f172a;
      color: #f8fafc;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 16px;
    }
    .app {
      width: 100%;
      max-width: 440px;
      background: #1e293b;
      border: 1px solid #334155;
      border-radius: 20px;
      padding: 20px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.35);
    }
    .top-bar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 18px;
      font-size: 14px;
      color: #cbd5e1;
    }
    .badge {
      background: #0f172a;
      padding: 6px 12px;
      border-radius: 999px;
      border: 1px solid #334155;
    }
    h1 {
      margin: 0 0 8px;
      font-size: 22px;
      text-align: center;
    }
    .hint {
      text-align: center;
      color: #94a3b8;
      font-size: 14px;
      margin-bottom: 20px;
      min-height: 20px;
    }
    .pattern-box {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 10px;
      flex-wrap: wrap;
      background: #0f172a;
      padding: 18px;
      border-radius: 16px;
      margin-bottom: 22px;
      border: 1px dashed #475569;
    }
    .cell {
      width: 56px;
      height: 56px;
      border-radius: 12px;
      background: #1e293b;
      border: 1px solid #334155;
      display: flex;
      justify-content: center;
      align-items: center;
      font-size: 24px;
      font-weight: bold;
    }
    .cell.mystery {
      background: #2563eb;
      color: #ffffff;
      border-color: #3b82f6;
    }
    .options {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
    }
    button.opt {
      padding: 16px;
      font-size: 22px;
      font-weight: bold;
      border-radius: 14px;
      border: 1px solid #475569;
      background: #0f172a;
      color: #f8fafc;
      cursor: pointer;
      transition: transform 0.12s ease, background 0.15s ease;
    }
    button.opt:active {
      transform: scale(0.96);
    }
    button.opt.correct {
      background: #16a34a;
      border-color: #22c55e;
    }
    button.opt.wrong {
      background: #dc2626;
      border-color: #ef4444;
    }
    .status {
      margin-top: 16px;
      text-align: center;
      min-height: 24px;
      font-size: 15px;
      font-weight: 600;
    }
    .restart-btn {
      width: 100%;
      margin-top: 14px;
      padding: 12px;
      border-radius: 12px;
      border: none;
      background: #38bdf8;
      color: #0f172a;
      font-weight: bold;
      font-size: 15px;
      cursor: pointer;
      display: none;
    }
  </style>
</head>
<body>
  <div class="app">
    <div class="top-bar">
      <div class="badge" id="levelText">ئاست: 1 / 5</div>
      <div class="badge" id="scoreText">خاڵ: 0</div>
      <div class="badge" id="livesText">هەوڵ: ❤️❤️❤️</div>
    </div>

    <h1>پاتێرنی لۆژیکی</h1>
    <div class="hint" id="hintText">یاسای پاتێرنەکە بدۆزەرەوە</div>

    <div class="pattern-box" id="patternBox"></div>
    <div class="options" id="optionsBox"></div>
    <div class="status" id="statusText"></div>
    <button class="restart-btn" id="restartBtn" onclick="restartGame()">دووبارە دەست پێ بکەرەوە</button>
  </div>

  <script>
    const levels = [
      {
        hint: "هێماکان بە ڕیزبەندی دووبارە دەبنەوە",
        items: ["🔺", "🔵", "🔺", "🔵", "🔺"],
        answer: "🔵",
        options: ["🔺", "🔵", "🟨", "🟩"]
      },
      {
        hint: "ژمارەکان هەر جارێک +2 زیاد دەکەن",
        items: ["2", "4", "6", "8"],
        answer: "10",
        options: ["9", "10", "12", "14"]
      },
      {
        hint: "ژمارەکان هەر جارێک لە 2 دەدرێن (×2)",
        items: ["1", "2", "4", "8"],
        answer: "16",
        options: ["12", "14", "16", "20"]
      },
      {
        hint: "پاتێرنی دوو بە دوو: دوو سێگۆشە و دوو بازنە",
        items: ["🔺", "🔺", "🔵", "🔵", "🔺"],
        answer: "🔺",
        options: ["🔺", "🔵", "⭐", "⬛"]
      },
      {
        hint: "یاسای لۆژیکی: ژمارەی سەرەتا + نیشانەی دواتر",
        items: ["3", "+", "6", "+", "9"],
        answer: "+",
        options: ["3", "+", "12", "="]
      }
    ];

    let currentLevel = 0;
    let score = 0;
    let lives = 3;
    let locked = false;

    const levelText = document.getElementById("levelText");
    const scoreText = document.getElementById("scoreText");
    const livesText = document.getElementById("livesText");
    const hintText = document.getElementById("hintText");
    const patternBox = document.getElementById("patternBox");
    const optionsBox = document.getElementById("optionsBox");
    const statusText = document.getElementById("statusText");
    const restartBtn = document.getElementById("restartBtn");

    function renderLives() {
      livesText.textContent = "هەوڵ: " + ("❤️".repeat(lives) || "0");
    }

    function loadLevel() {
      locked = false;
      statusText.textContent = "";
      const lvl = levels[currentLevel];

      levelText.textContent = `ئاست: ${currentLevel + 1} / ${levels.length}`;
      scoreText.textContent = `خاڵ: ${score}`;
      hintText.textContent = lvl.hint;
      renderLives();

      patternBox.innerHTML = "";
      lvl.items.forEach(item => {
        const div = document.createElement("div");
        div.className = "cell";
        div.textContent = item;
        patternBox.appendChild(div);
      });

      const mystery = document.createElement("div");
      mystery.className = "cell mystery";
      mystery.textContent = "؟";
      patternBox.appendChild(mystery);

      optionsBox.innerHTML = "";
      lvl.options.forEach(opt => {
        const btn = document.createElement("button");
        btn.className = "opt";
        btn.textContent = opt;
        btn.onclick = () => checkAnswer(opt, btn);
        optionsBox.appendChild(btn);
      });
    }

    function checkAnswer(selected, btn) {
      if (locked) return;
      locked = true;

      const lvl = levels[currentLevel];
      if (selected === lvl.answer) {
        btn.classList.add("correct");
        score += 20;
        scoreText.textContent = `خاڵ: ${score}`;
        statusText.style.color = "#4ade80";
        statusText.textContent = "ئافەرین! وەڵامەکەت دروست بوو.";

        setTimeout(() => {
          currentLevel++;
          if (currentLevel < levels.length) {
            loadLevel();
          } else {
            finishGame(true);
          }
        }, 900);
      } else {
        btn.classList.add("wrong");
        lives--;
        renderLives();
        statusText.style.color = "#f87171";
        statusText.textContent = "هەڵە بوو! دووبارە لۆجیکەکە تاقی بکەرەوە.";

        if (lives <= 0) {
          setTimeout(() => finishGame(false), 900);
        } else {
          setTimeout(() => {
            btn.classList.remove("wrong");
            locked = false;
          }, 700);
        }
      }
    }

    function finishGame(won) {
      optionsBox.innerHTML = "";
      patternBox.innerHTML = "";
      hintText.textContent = "";
      statusText.style.color = won ? "#4ade80" : "#f87171";
      statusText.textContent = won
        ? `پیرۆزە! هەموو ئاستەکانت تەواو کرد — کۆی خاڵ: ${score}`
        : `هەوڵەکانت تەواو بوون — کۆی خاڵ: ${score}`;
      restartBtn.style.display = "block";
    }

    function restartGame() {
      currentLevel = 0;
      score = 0;
      lives = 3;
      restartBtn.style.display = "none";
      loadLevel();
    }

    loadLevel();
  </script>
</body>
</html>
