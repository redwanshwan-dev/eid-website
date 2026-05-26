index.html
<!DOCTYPE html>
<html lang="ku" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>جەژنی قوربان پیرۆز</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;700&display=swap" rel="stylesheet">
<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
}
body{
font-family:'Cairo',sans-serif;
height:100vh;
overflow:hidden;
display:flex;
justify-content:center;
align-items:center;
background:#000;
color:white;
}
/* Background */
.background{
position:absolute;
width:100%;
height:100%;
background:
linear-gradient(rgba(0,0,0,0.45),rgba(0,0,0,0.45)),
url('https://images.unsplash.com/photo-1604076913837-52ab5629fba9?q=80&w=1974&auto=format&fit=crop');
background-size:cover;
background-position:center;
animation:zoom 20s infinite alternate;
}
@keyframes zoom{
from{
transform:scale(1);
}
to{
transform:scale(1.1);
}
}
/* Main Card */
.card{
position:relative;
z-index:5;
width:90%;
max-width:750px;
padding:40px;
border-radius:30px;
background:rgba(255,255,255,0.08);
backdrop-filter:blur(12px);
text-align:center;
box-shadow:0 0 40px rgba(0,0,0,0.6);
border:1px solid rgba(255,255,255,0.15);
animation:fade 2s ease;
}
@keyframes fade{
from{
opacity:0;
transform:translateY(30px);
}
to{
opacity:1;
transform:translateY(0);
}
}
/* Title */
h1{
font-size:55px;
margin-bottom:15px;
color:#fff;
text-shadow:0 0 20px gold;
animation:glow 2s infinite alternate;
}
@keyframes glow{
from{
text-shadow:0 0 10px gold;
}
to{
text-shadow:0 0 35px gold;
}
}
/* Sheep */
.sheep{
font-size:90px;
margin-bottom:10px;
animation:float 3s ease-in-out infinite;
}
@keyframes float{
0%{
transform:translateY(0);
}
50%{
transform:translateY(-15px);
}
100%{
transform:translateY(0);
}
}
/* Text */
p{
font-size:24px;
line-height:1.9;
margin-top:10px;
color:#f2f2f2;
}
/* Family Name */
.family{
margin-top:25px;
font-size:28px;
font-weight:bold;
color:#ffd700;
text-shadow:0 0 15px rgba(255,215,0,0.7);
}
/* Moon */
.moon{
position:absolute;
top:40px;
right:60px;
font-size:70px;
animation:spin 12s linear infinite;
}
@keyframes spin{
from{
transform:rotate(0deg);
}
to{
transform:rotate(360deg);
}
}
/* Floating Lights */
.lights{
position:absolute;
top:0;
left:0;
width:100%;
height:100%;
pointer-events:none;
overflow:hidden;
}
.light{
position:absolute;
width:10px;
height:10px;
background:gold;
border-radius:50%;
animation:fall linear infinite;
opacity:0.8;
}
@keyframes fall{
from{
transform:translateY(-100px);
opacity:1;
}
to{
transform:translateY(100vh);
opacity:0;
}
}
</style>
</head>
<body>
<div class="background"></div>
<div class="lights">
<div class="light" style="left:10%; animation-duration:5s;"></div>
<div class="light" style="left:20%; animation-duration:7s;"></div>
<div class="light" style="left:35%; animation-duration:6s;"></div>
<div class="light" style="left:50%; animation-duration:8s;"></div>
<div class="light" style="left:70%; animation-duration:5s;"></div>
<div class="light" style="left:85%; animation-duration:7s;"></div>
</div>
<div class="moon">🌙</div>
<div class="card">
<div class="sheep">🐏</div>
<h1>جەژنی قوربانت پیرۆز بێت</h1>
<p>
هیوادارم ئەم جەژنە پڕ بێت لە خۆشی، ئارامی و سەرکەوتن 🤍✨
</p>
<div class="family">
بنەمالەی کێخوا سابیر زێدبەگی
</div>
</div>
</body>
</html>