# -lk-Sitem-
İlk sitem
<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Benim Sitem</title>

  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background: linear-gradient(135deg, #1e3c72, #2a5298);
      color: white;
      text-align: center;
    }

    header {
      padding: 40px 20px;
      font-size: 28px;
      font-weight: bold;
    }

    .box {
      background: white;
      color: black;
      margin: 20px;
      padding: 20px;
      border-radius: 15px;
    }

    button {
      padding: 12px 25px;
      border: none;
      border-radius: 25px;
      background: #1e90ff;
      color: white;
      font-size: 16px;
      cursor: pointer;
    }

    button:hover {
      background: #0b5ed7;
    }

    footer {
      margin-top: 40px;
      padding: 10px;
      font-size: 14px;
      opacity: 0.8;
    }
  </style>
</head>

<body>

  <header>
    🌐 Benim İlk Web Sitem
  </header>

  <div class="box">
    <h2>Hoş Geldin 👋</h2>
    <p>Bu siteyi ben yaptım!</p>
    <button onclick="mesaj()">Tıkla</button>
  </div>

  <footer>
    © 2026 | Kendi Sitem
  </footer>

  <script>
    function mesaj() {
      alert("Helal! Buton çalışıyor 😎");
    }
  </script>

</body>
</html>
