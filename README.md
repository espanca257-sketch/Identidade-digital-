#meu-jogo
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8">
  <title>Caça ao Tesouro</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #1e3c72, #2a5298);
      color: white;
      text-align: center;
    }

    h1 {
      margin-top: 20px;
    }

    #game {
      display: grid;
      grid-template-columns: repeat(5, 80px);
      grid-gap: 10px;
      justify-content: center;
      margin-top: 30px;
    }

    .cell {
      width: 80px;
      height: 80px;
      background: #ffffff22;
      border-radius: 12px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      font-size: 24px;
      transition: 0.3s;
    }

    .cell:hover {
      background: #ffffff55;
    }

    .found {
      background: gold !important;
      color: black;
    }

    .bomb {
      background: crimson !important;
    }

    #message {
      margin-top: 20px;
      font-size: 18px;
    }

    button {
      margin-top: 20px;
      padding: 10px 20px;
      border: none;
      border-radius: 10px;
      background: gold;
      font-weight: bold;
      cursor: pointer;
    }

    button:hover {
      background: orange;
    }
  </style>
</head>
<body>

<h1>🏴‍☠️ Caça ao Tesouro</h1>
<p>Encontre o tesouro escondido sem clicar nas bombas!</p>

<div id="game"></div>
<div id="message"></div>
<button onclick="startGame()">Reiniciar</button>

<script>
  const game = document.getElementById("game");
  const message = document.getElementById("message");

  let treasureIndex;
  let bombs = [];

  function startGame() {
    game.innerHTML = "";
    message.textContent = "";

    treasureIndex = Math.floor(Math.random() * 25);
    bombs = [];

    while (bombs.length < 3) {
      let b = Math.floor(Math.random() * 25);
      if (b !== treasureIndex && !bombs.includes(b)) {
        bombs.push(b);
      }
    }

    for (let i = 0; i < 25; i++) {
      const cell = document.createElement("div");
      cell.classList.add("cell");
      cell.dataset.index = i;
      cell.onclick = () => checkCell(cell, i);
      game.appendChild(cell);
    }
  }

  function checkCell(cell, index) {
    if (cell.classList.contains("found") || cell.classList.contains("bomb")) return;

    if (index === treasureIndex) {
      cell.textContent = "💰";
      cell.classList.add("found");
      message.textContent = "🎉 Você encontrou o tesouro!";
      revealAll();
    } else if (bombs.includes(index)) {
      cell.textContent = "💣";
      cell.classList.add("bomb");
      message.textContent = "💥 Você perdeu!";
      revealAll();
    } else {
      cell.textContent = "❌";
    }
  }

  function revealAll() {
    const cells = document.querySelectorAll(".cell");
    cells.forEach((cell, i) => {
      if (i === treasureIndex) {
        cell.textContent = "💰";
        cell.classList.add("found");
      }
      if (bombs.includes(i)) {
        cell.textContent = "💣";
        cell.classList.add("bomb");
      }
      cell.onclick = null;
    });
  }

  startGame();
</script>

</body>
</html>
