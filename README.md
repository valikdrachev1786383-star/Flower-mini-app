<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#090b14">
  <title>ТЫ прекрасна!</title>

  <script src="https://telegram.org/js/telegram-web-app.js"></script>

  <style>
    * {
      box-sizing: border-box;
    }

    body {
      margin: 0;
      min-height: 100vh;
      color: #f3f3fa;
      background:
        radial-gradient(ellipse at 50% 40%, #17142b 0%, #0b0c16 55%, #07080e 100%);
      font-family: system-ui, sans-serif;
    }

    main {
      width: min(100%, 560px);
      min-height: 100vh;
      margin: 0 auto;
      padding: 20px 16px 24px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    h1 {
      margin: 4px 0 0;
      text-align: center;
      font-size: 24px;
    }

    .subtitle {
      margin: -8px 0 2px;
      color: #a9a8ba;
      text-align: center;
      font-size: 14px;
    }

    .controls {
      display: flex;
      gap: 9px;
      align-items: center;
    }

    input[type="text"] {
      min-width: 0;
      flex: 1;
      padding: 12px 13px;
      border: 1px solid #38354c;
      border-radius: 12px;
      outline: none;
      color: #fff;
      background: #121320;
      font: inherit;
    }

    input[type="text"]:focus {
      border-color: #bd70ff;
    }

    input[type="color"] {
      width: 46px;
      height: 46px;
      padding: 4px;
      border: 1px solid #38354c;
      border-radius: 12px;
      background: #121320;
      cursor: pointer;
    }
}, 2400 + 15000);}, 2400 + 15000);
    }, 500);

    // Лепестки плавно пролетают на фоне
    function createFallingPetal() {
      const petal = document.createElement("div");
      const duration = 7 + Math.random() * 6;

      petal.className = "falling-petal";
      petal.style.left = `${Math.random() * window.innerWidth}px`;
      petal.style.animationDuration = `${duration}s`;
      petal.style.setProperty("--drift", `${(Math.random() - 0.5) * 240}px`);
      petal.style.transform = `scale(${0.6 + Math.random() * 0.8})`;

      document.body.appendChild(petal);
      window.setTimeout(() => petal.remove(), duration * 1000);
    }

    window.setInterval(createFallingPetal, 900);
  </script>
</body>
</html>
    }, 500);

    // Лепестки плавно пролетают на фоне
    function createFallingPetal() {
      const petal = document.createElement("div");
      const duration = 7 + Math.random() * 6;

      petal.className = "falling-petal";
      petal.style.left = `${Math.random() * window.innerWidth}px`;
      petal.style.animationDuration = `${duration}s`;
      petal.style.setProperty("--drift", `${(Math.random() - 0.5) * 240}px`);
      petal.style.transform = `scale(${0.6 + Math.random() * 0.8})`;

      document.body.appendChild(petal);
      window.setTimeout(() => petal.remove(), duration * 1000);
    }

    window.setInterval(createFallingPetal, 900);
  </script>
</body>
</html>
    button {
      padding: 12px 15px;
      border: 0;
      border-radius: 12px;
      color: white;
      background: linear-gradient(135deg, #a343dc, #6549e9);
      font: inherit;
      font-weight: 650;
      cursor: pointer;
    }

    button:active {
      transform: scale(0.98);
    }

    .canvas-wrap {
      position: relative;
      flex: 1;
      min-height: 390px;
      overflow: hidden;
      border: 1px solid #26243a;
      border-radius: 18px;
      background:
        radial-gradient(ellipse at 50% 42%, #171326 0%, #0b0c15 70%);
    }

    canvas {
      display: block;
      width: 100%;
      height: 100%;
      min-height: 390px;
    }

    .hint {
      margin: 0;
      color: #9291a4;
      text-align: center;
      font-size: 12px;
    }
  </style>
</head>

<body>
  <main>
    <h1>Люблю тебя!</h1>
   
    <p class="subtitle">Ты самая красивенькая!</p>

    <div class="controls">
      <input
        id="message"
        type="text"
        maxlength="40"
        value="ТЫ ПРЕКРАСНА"
        aria-label="Текст для цветка"
      >

      <input
        id="color"
        type="color"
        value="#ff65c8"
        aria-label="Цвет цветка"
      >

      <button id="refresh" type="button">Обновить</button>
    </div>

    <div class="canvas-wrap">
      <canvas id="scene"></canvas>
    </div>

    <p class="hint">Введи свой текст и выбери цвет цветка</p>
  </main>

  <script>
    const canvas = document.getElementById("scene");
    const ctx = canvas.getContext("2d");
    const messageInput = document.getElementById("message");
    const colorInput = document.getElementById("color");
    const refreshButton = document.getElementById("refresh");

    // Эти вызовы сработают, когда страница открыта внутри Telegram.
    // В обычном браузере приложение тоже будет работать.
    const telegram = window.Telegram?.WebApp;
    if (telegram) {
      telegram.ready();
      telegram.expand();
    }

    let width = 0;
    let height = 0;
    let particles = [];
    let startTime = performance.now();
    let refreshOffset = 0;

    function resizeCanvas() {
      const rect = canvas.getBoundingClientRect();
      const dpr = Math.min(window.devicePixelRatio || 1, 2);

      width = rect.width;
      height = rect.height;

      canvas.width = Math.round(width * dpr);
      canvas.height = Math.round(height * dpr);

      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

      particles = Array.from({ length: 55 }, () => ({
        x: Math.random() * width,
         y: Math.random() * height,
        radius: 0.7 + Math.random() * 1.6,
        phase: Math.random() * Math.PI * 2,
        speed: 0.5 + Math.random() * 1.3
      }));
    }

    function getCharacters() {
      const text = messageInput.value.trim() || "ЦВЕТОК";
      return Array.from(text.toUpperCase());
    }

    function drawCharacter(x, y, chars, index, color, alpha, glow) {
      const character = chars[index % chars.length];

      ctx.globalAlpha = alpha;
      ctx.fillStyle = color;
      ctx.shadowColor = color;
      ctx.shadowBlur = glow;
      ctx.fillText(character, x, y);
      ctx.shadowBlur = 0;
      ctx.globalAlpha = 1;
    }

    function drawLeaf(cx, cy, rx, ry, chars, phase, color) {
      ctx.font = "12px monospace";

      let index = Math.floor(phase * 2);

      for (let y = cy - ry; y <= cy + ry; y += 13) {
        for (let x = cx - rx; x <= cx + rx; x += 10) {
          const nx = (x - cx) / rx;
          const ny = (y - cy) / ry;

          if (nx * nx + ny * ny <= 1) {
            drawCharacter(x, y, chars, index++, color, 0.72, 7);
          }
        }
      }
    }

    function animate(time) {
      const chars = getCharacters();
      const flowerColor = colorInput.value;
      const green = "#70f3a0";
      const cx = width / 2;
      const flowerY = height * 0.37;
      const radius = Math.min(width * 0.36, height * 0.29);
      const seconds = (time - startTime) / 1000;

      ctx.clearRect(0, 0, width, height);

      // Свечение за цветком
      const glow = ctx.createRadialGradient(
        cx, flowerY, 2,
        cx, flowerY, radius * 1.65
      );
      glow.addColorStop(0, flowerColor + "35");
      glow.addColorStop(1, "#090b1400");
      ctx.fillStyle = glow;
      ctx.fillRect(0, 0, width, height);

      // Мерцающие точки на фоне
      for (const particle of particles) {
        const alpha =
          0.2 +
          0.55 * (
            0.5 +
            0.5 * Math.sin(seconds * particle.speed + particle.phase)
          );

        ctx.globalAlpha = alpha;
        ctx.fillStyle = "#e9caff";
        ctx.beginPath();
        ctx.arc(
          particle.x,
          particle.y,
          particle.radius,
          0,
          Math.PI * 2
        );
        ctx.fill();
      }
      ctx.globalAlpha = 1;

      // Стебель
      ctx.font = "13px monospace";

      const stemTop = flowerY + radius * 0.68;
      const stemBottom = height * 0.91;
      let stemIndex = Math.floor(seconds * 5);

      for (let y = stemTop; y < stemBottom; y += 13) {
        const progress = (y - stemTop) / Math.max(1, stemBottom - stemTop);
        const x = cx + Math.sin(progress * 3 + seconds * 0.5) * 5;

        drawCharacter(x, y, chars, stemIndex++, green, 0.82, 8);
      }

      // Листья
      drawLeaf(
        cx - radius * 0.29,
        flowerY + radius * 0.92,
        radius * 0.29,
        radius * 0.12,
        chars,
        seconds,
        green
      );

      drawLeaf(
        cx + radius * 0.29,
        flowerY + radius * 1.18,
        radius * 0.29,
        radius * 0.12,
        chars,
        seconds + 8,
        green
      );

      // Лепестки, нарисованные символами
      ctx.font = "12px monospace";

      let charIndex = Math.floor(seconds * 8 + refreshOffset);

      for (
        let y = flowerY - radius * 0.86;
        y <= flowerY + radius * 0.86;
        y += 14
      ) {
        for (let x = cx - radius; x <= cx + radius; x += 10) {
          const nx = (x - cx) / radius;
          const ny = (y - flowerY) / (radius * 0.86);
          const distance = Math.sqrt(nx * nx + ny * ny);
          const angle = Math.atan2(ny, nx);
          const edge = 0.63 + 0.37 * Math.cos(5 * angle);

          if (distance <= edge) {
            const wave =
              0.5 +
              0.5 * Math.sin(seconds * 2.2 + x * 0.035 + y * 0.04);

            const alpha = 0.56 + wave * 0.44;

            drawCharacter(
              x,
              y,
              chars,
              charIndex++,
              flowerColor,
              alpha,
                 5 + wave * 9
            );
          }
        }
      }

      ctx.globalAlpha = 1;
      requestAnimationFrame(animate);
    }

    refreshButton.addEventListener("click", () => {
      refreshOffset += 17;
      startTime = performance.now();
    });

    window.addEventListener("resize", resizeCanvas);

    resizeCanvas();
    requestAnimationFrame(animate);
  </script>
</body>
</html>
