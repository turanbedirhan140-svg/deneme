<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Deneme</title>
  <style>
    body { font-family: Arial, sans-serif; background: #eef4fa; padding: 40px; }
    .kart { width: 260px; background: white; border-radius: 12px; padding: 20px; cursor: pointer; text-align: center; }
    .kart:hover { box-shadow: 0 8px 20px rgba(0,0,0,.15); }
    img { max-width: 100%; }
    dialog { border: none; border-radius: 12px; padding: 30px; max-width: 420px; }
    button { background: #047ac0; color: white; border: none; border-radius: 8px; padding: 10px 18px; cursor: pointer; }
  </style>
</head>
<body>

  <div class="kart" onclick="document.getElementById('detay').showModal()">
    <img src="urun.png" alt="Ricoh Pro C9500">
    <h3>Ricoh Pro C9500</h3>
    <p>Detay için tıklayın</p>
  </div>

  <dialog id="detay">
    <h2>Ricoh Pro C9500</h2>
    <p>Buraya ürün açıklamasını yazın.</p>
    <button onclick="document.getElementById('detay').close()">Kapat</button>
  </dialog>

</body>
</html>
