<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Sakshi 💖</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    body {
      margin: 0;
      font-family: 'Poppins', sans-serif;
      background: linear-gradient(135deg, #ff4d6d, #ff758f);
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      color: white;
      overflow: hidden;
    }

    .container {
      text-align: center;
      padding: 20px;
    }

    h1 {
      font-size: 2.8rem;
      margin-bottom: 15px;
    }

    p {
      font-size: 1.2rem;
      margin-bottom: 35px;
    }

    .buttons {
      position: relative;
      height: 200px;
    }

    #yesBtn {
      font-size: 2.4rem;
      padding: 22px 60px;
      border: none;
      border-radius: 18px;
      background: white;
      color: #ff2d55;
      font-weight: bold;
      cursor: pointer;
      box-shadow: 0 18px 40px rgba(0,0,0,0.4);
      transition: transform 0.2s;
      z-index: 2;
    }

    #yesBtn:hover {
      transform: scale(1.15);
    }

    #noBtn {
      position: absolute;
      font-size: 1.2rem;
      padding: 12px 25px;
      border: none;
      border-radius: 12px;
      background: #ffd6e0;
      color: #333;
      cursor: pointer;
    }

    iframe {
      width: 90vw;
      height: 50vw;
      max-width: 900px;
      max-height: 500px;
      border-radius: 20px;
      box-shadow: 0 20px 40px rgba(0,0,0,0.5);
    }

    .heart {
      position: absolute;
      font-size: 22px;
      animation: float 5s linear;
      opacity: 0.8;
    }

    @keyframes float {
      0% { transform: translateY(0); opacity: 1; }
      100% { transform: translateY(-100vh); opacity: 0; }
    }

    .signature {
      margin-top: 25px;
      font-size: 1.1rem;
      opacity: 0.9;
    }
  </style>
</head>
<body>

<!-- Background Music -->
<audio autoplay loop>
  <source src="https://www.soundhelix.com/examples/mp3/SoundHelix-Song-1.mp3" type="audio/mpeg">
</audio>

<!-- PAGE 1 -->
<div class="container" id="page1">
  <h1>Sakshi 💕</h1>
  <p>Will you be my Valentine?</p>

  <div class="buttons">
    <button id="yesBtn">YES ❤️</button>
    <button id="noBtn">NO 😢</button>
  </div>
</div>

<!-- PAGE 2 -->
<div class="container" id="page2" style="display:none;">
  <h1>✨ She said YES ✨</h1>
  <p>“Agar kisi cheez ko dil se chaho…” ❤️</p>

  <iframe
    src="https://www.youtube.com/embed/VIDEO_ID_HERE"
    allowfullscreen>
  </iframe>

  <div class="signature">
    — from your secret admirer 💖
  </div>
</div>

<script>
  const noBtn = document.getElementById("noBtn");
  const yesBtn = document.getElementById("yesBtn");
  const page1 = document.getElementById("page1");
  const page2 = document.getElementById("page2");

  noBtn.addEventListener("mouseover", () => {
    const x = Math.random() * 400 - 200;
    const y = Math.random() * 200 - 100;
    noBtn.style.transform = `translate(${x}px, ${y}px)`;
  });

  yesBtn.addEventListener("click", () => {
    page1.style.display = "none";
    page2.style.display = "block";
    startHearts();
  });

  function startHearts() {
    setInterval(() => {
      const heart = document.createElement("div");
      heart.className = "heart";
      heart.innerHTML = "❤️";
      heart.style.left = Math.random() * 100 + "vw";
      heart.style.bottom = "0px";
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 5000);
    }, 250);
  }
</script>

</body>
</html>
