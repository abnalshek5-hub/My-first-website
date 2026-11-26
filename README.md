<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>نظام الوفاء</title>
<style>
body{font-family:sans-serif;background:#0f172a;color:white;text-align:center;padding:20px}
.card{background:white;color:#111;border-radius:20px;padding:20px;max-width:400px;margin:auto}
button{background:#f59e0b;border:none;padding:12px 20px;border-radius:12px;font-size:18px;font-weight:bold;width:100%;margin-top:10px}
input{width:100%;padding:12px;border-radius:12px;border:1px solid #ddd;margin-top:10px}
</style>
</head>
<body>
<h1>⭐ نظام الوفاء</h1>
<p>اجمع نقاطك واربح جوائز!</p>
<div class="card">
<h2>سجل نقاطك</h2>
<input id="name" placeholder="اسم العميل">
<input id="phone" placeholder="رقم الجوال">
<button onclick="add()">➕ اضافة 10 نقاط</button>
<h3 id="result">نقاطك: 0</h3>
</div>
<script>
let points=0;
function add(){points+=10;document.getElementById('result').innerText='نقاطك: '+points+' 🎉'}
</script>
</body>
</html>
