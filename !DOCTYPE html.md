<!DOCTYPE html>  
<html lang="id">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>The Wedding of Herlina & Jainal</title>  
  
<link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display:wght@400;600&display=swap" rel="stylesheet">  
  
<style>  
body{  
margin:0;  
font-family:'Playfair Display',serif;  
background:linear-gradient(135deg,#1e1e1e,#3a2e2e);  
color:#fff;  
text-align:center;  
overflow-x:hidden;  
}  
  
h1{  
font-family:'Great Vibes',cursive;  
font-size:55px;  
color:gold;  
margin-top:80px;  
text-shadow:0 0 20px rgba(255,215,0,0.6);  
}  
  
.section{  
padding:80px 20px;  
}  
  
.card{  
background:rgba(255,255,255,0.08);  
backdrop-filter:blur(10px);  
border-radius:20px;  
padding:30px;  
margin:20px auto;  
max-width:600px;  
box-shadow:0 0 40px rgba(255,215,0,0.2);  
}  
  
button{  
padding:12px 25px;  
border:none;  
border-radius:30px;  
background:gold;  
color:#000;  
font-weight:bold;  
cursor:pointer;  
box-shadow:0 0 20px rgba(255,215,0,0.7);  
}  
  
.countdown{  
font-size:22px;  
margin-top:20px;  
color:#ffd700;  
}  
</style>  
</head>  
  
<body>  
  
<h1>The Wedding of<br>Herlina & Jainal</h1>  
<p>04 - 05 April 2026</p>  
  
<div class="countdown" id="countdown"></div>  
  
<div class="section">  
<div class="card">  
<h2>Mempelai</h2>  
<p><b>Herlina Tambunan, S.Keb</b><br>  
Putri dari Bapak H. Tiur Ridwan Tambunan & Ibu Hj. Norma Siagan</p>  
  
<p>dengan</p>  
  
<p><b>Jainal Hamonangan Siregar</b><br>  
Putra dari Bapak Parlindungan Siregar & Ibu Ratna Dewi Harahap</p>  
</div>  
</div>  
  
<div class="section">  
<div class="card">  
<h2>Akad Nikah</h2>  
<p>Sabtu, 04 April 2026<br>  
09.00 WIB s/d selesai<br>  
Jl. Besar Simpang Jengkol, Negeri Lama</p>  
  
<h2>Resepsi</h2>  
<p>Minggu, 05 April 2026<br>  
10.00 WIB s/d selesai<br>  
Jl. Besar Simpang Jengkol, Negeri Lama</p>  
</div>  
</div>  
  
<div class="section">  
<div class="card">  
<h2>Wedding Gift</h2>  
<p>Bank Mandiri</p>  
<p>1830004909817</p>  
<p>a.n HERLINA TAMBUNAN</p>  
</div>  
</div>  
  
<script>  
var countDownDate = new Date("Apr 4, 2026 09:00:00").getTime();  
var x = setInterval(function() {  
var now = new Date().getTime();  
var distance = countDownDate - now;  
  
var days = Math.floor(distance / (1000 * 60 * 60 * 24));  
var hours = Math.floor((distance % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));  
var minutes = Math.floor((distance % (1000 * 60 * 60)) / (1000 * 60));  
var seconds = Math.floor((distance % (1000 * 60)) / 1000);  
  
document.getElementById("countdown").innerHTML =  
days + " Hari " + hours + " Jam " + minutes + " Menit " + seconds + " Detik ";  
  
if (distance < 0) {  
clearInterval(x);  
document.getElementById("countdown").innerHTML = "Acara Telah Dimulai";  
}  
}, 1000);  
</script>  
  
</body>  
</html>  
