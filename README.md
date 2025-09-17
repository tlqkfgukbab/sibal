# <!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>국밥 생일축하 🎉</title>
  <style>
    body {
      background: #000;
      color: white;
      font-family: 'Arial', sans-serif;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      overflow: hidden;
    }
    h1 {
      font-size: 2.5em;
      margin-bottom: 20px;
      text-align: center;
    }
    .cake {
      font-size: 5rem;
      animation: bounce 1s infinite alternate;
    }
    @keyframes bounce {
      0% { transform: translateY(0); }
      50% { transform: translateY(-20px); }
      100% { transform: translateY(0); }
    }
    #confetti {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 9999;
    }
  </style>
</head>
<body>
  <h1>국밥아 생일 축하해 :D</h1>
  <div class="cake">🎂</div>
  <h1>국밥아 생일 축하해 :></h1>

  <canvas id="confetti"></canvas>

  <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>
  <script>
    const canvas = document.getElementById('confetti');
    const myConfetti = confetti.create(canvas, { resize: true });

    function launchConfetti() {
      myConfetti({
        particleCount: 150,
        spread: 120,
        origin: { y: 0.6 },
        colors: ['#ff0', '#f0f', '#0ff', '#ff6600', '#66ff66']
      });
      requestAnimationFrame(launchConfetti);
    }

    launchConfetti();
  </script>
</body>
</html>
