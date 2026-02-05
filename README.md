<!DOCTYPE html>
<html>
<head>
  <meta charset="UTF-8">
  <title>My Valentine 💖</title>

  <style>
    body {
      margin: 0;
      height: 100vh;
      background: linear-gradient(to bottom, pink, hotpink);
      display: flex;
      justify-content: center;
      align-items: center;
      font-family: Arial, sans-serif;
      overflow: hidden;
    }

    .box {
      background: white;
      padding: 30px;
      border-radius: 20px;
      text-align: center;
      box-shadow: 0 0 20px rgba(0,0,0,0.2);
    }

    h1 {
      color: red;
      font-size: 40px;
    }

    p {
      font-size: 20px;
    }

    button {
      font-size: 20px;
      padding: 10px 20px;
      margin: 10px;
      border: none;
      border-radius: 10px;
      cursor: pointer;
    }

    #yes {
      background: red;
      color: white;
    }

    #no {
      background: gray;
      color: white;
      position: absolute;
    }

    .heart {
      position: absolute;
      color: red;
      font-size: 20px;
      animation: fall 4s linear infinite;
    }

    @keyframes fall {
      0% { transform: translateY(-100px); opacity: 1; }
      100% { transform: translateY(100vh); opacity: 0; }
    }
  </style>
</head>

<body>

  <div class="box">
    <h1>Will you be my Valentine? 💘</h1>
    <p>Чи миний хамгийн гоё Valentine 💖</p>

    <button id="yes" onclick="yesClick()">YES 💕</button>
    <button id="no" onmouseover="moveNo()">NO 😢</button>
  </div>

  <script>
    function yesClick() {
      document.body.innerHTML = `
        <div style="text-align:center; font-family:Arial;">
          <h1 style="color:red;">YAY!!! 💖💖💖</h1>
          <p>Би чамд маш их хайртай 💕</p>
        </div>
      `;
    }

    function moveNo() {
      let x = Math.random() * (window.innerWidth - 100);
      let y = Math.random() * (window.innerHeight - 50);
      document.getElementById("no").style.left = x + "px";
      document.getElementById("no").style.top = y + "px";
    }

    setInterval(() => {
      let heart = document.createElement("div");
      heart.className = "heart";
      heart.innerHTML = "❤️";
      heart.style.left = Math.random() * window.innerWidth + "px";
      document.body.appendChild(heart);

      setTimeout(() => heart.remove(), 4000);
    }, 300);
  </script>

</body>
</html>    
