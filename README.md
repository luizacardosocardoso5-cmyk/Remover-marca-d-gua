<!DOCTYPE html><html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Remove Watermark - TikTok & Kwai</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #0f0f1a, #1a1a2e);
      color: #fff;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
    }
    .container {
      background: rgba(255, 255, 255, 0.08);
      padding: 30px;
      border-radius: 16px;
      width: 100%;
      max-width: 420px;
      text-align: center;
      box-shadow: 0 20px 40px rgba(0,0,0,0.4);
    }
    h1 {
      font-size: 22px;
      margin-bottom: 10px;
    }
    p {
      font-size: 14px;
      opacity: 0.85;
      margin-bottom: 20px;
    }
    input {
      width: 100%;
      padding: 12px;
      border-radius: 10px;
      border: none;
      outline: none;
      margin-bottom: 15px;
      font-size: 14px;
    }
    button {
      width: 100%;
      padding: 12px;
      border-radius: 10px;
      border: none;
      background: #6c63ff;
      color: #fff;
      font-size: 15px;
      cursor: pointer;
      transition: 0.3s;
    }
    button:hover {
      background: #574bff;
    }
    .result {
      margin-top: 20px;
      font-size: 14px;
      min-height: 40px;
    }
    footer {
      margin-top: 20px;
      font-size: 11px;
      opacity: 0.6;
    }
  </style>
</head>
<body>
  <div class="container">
    <h1>Remover Marca d’Água</h1>
    <p>Cole o link do vídeo do TikTok ou Kwai abaixo</p><input type="text" id="videoUrl" placeholder="https://www.tiktok.com/..." />
<button onclick="processarVideo()">Remover Marca d’Água</button>

<div class="result" id="result"></div>

<footer>
  Este site não é afiliado ao TikTok ou Kwai.
</footer>

  </div>  <script>
    function processarVideo() {
      const url = document.getElementById('videoUrl').value.trim();
      const result = document.getElementById('result');

      if (!url) {
        result.innerHTML = '⚠️ Cole um link válido.';
        return;
      }

      // Simulação (backend real é necessário)
      result.innerHTML = '⏳ Processando vídeo...';

      setTimeout(() => {
        result.innerHTML = '✅ Vídeo processado!<br><br><a href="#" style="color:#9aa4ff">Baixar vídeo sem marca d’água</a>';
      }, 2000);
    }
  </script></body>
</html>
