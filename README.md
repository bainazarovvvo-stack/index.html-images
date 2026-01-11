<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Достор Хаус — Меню</title>

<style>
body{margin:0;font-family:Arial;background:#111;color:#fff}
header{background:#ff0000;padding:22px;text-align:center;font-size:2em}
nav{display:flex;flex-wrap:wrap;justify-content:center;background:#222}
nav a{color:#fff;text-decoration:none;padding:14px 18px}
nav a.active,nav a:hover{background:#ff0000}
section{display:none;padding:20px}
section.active{display:block}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));gap:15px}
.item{background:#222;border-radius:15px;padding:12px;text-align:center}
.item img{width:100%;height:150px;object-fit:cover;border-radius:12px}
.item h3{font-size:1em;margin:8px 0}
.item p{color:#ff0000;font-weight:bold;white-space:pre-line}
</style>
</head>

<body>

<header>🍔 Достор Хаус Меню 🌯</header>

<nav>
<a href="#" data="1" class="active">Башкы бет</a>
<a href="#" data="2">Сеттер</a>
<a href="#" data="3">Гарнир</a>
<a href="#" data="5">Шаурма</a>
<a href="#" data="6">Хот-дог</a>
<a href="#" data="8">Чоң сет</a>
</nav>

<section id="p1" class="active">
<p style="text-align:center">
Биз үч дос атайын соустар менен өзгөчө даам сунуштайбыз 🌯  
Эл үчүн, даам үчүн ачылган кафе 🤍
</p>
</section>

<section id="p2">
<div class="grid">
<div class="item"><img src="images/image12.jpg"><h3>СЕТ Кырылышки</h3><p>10 — 349 сом
15 — 599 сом</p></div>
<div class="item"><img src="images/image2.jpg"><h3>Темпура микс</h3><p>899 сом</p></div>
<div class="item"><img src="images/image5.jpg"><h3>Хот-дог сет</h3><p>459 сом</p></div>
</div>
</section>

<section id="p3">
<div class="grid">
<div class="item"><img src="images/image11.jpg"><h3>Наггетс</h3><p>119 сом</p></div>
<div class="item"><img src="images/image7.jpg"><h3>Фри</h3><p>119 сом</p></div>
<div class="item"><img src="images/image9.jpg"><h3>Деревенский</h3><p>139 сом</p></div>
</div>
</section>

<section id="p5">
<div class="grid">
<div class="item"><img src="images/image16.jpg"><h3>Шаурма Запеченная</h3><p>199 / 229 сом</p></div>
<div class="item"><img src="images/image18.jpg"><h3>Шаурма Сырная</h3><p>219 / 239 сом</p></div>
<div class="item"><img src="images/image15.jpg"><h3>Классическая</h3><p>199 сом</p></div>
</div>
</section>

<section id="p6">
<div class="grid">
<div class="item"><img src="images/image22.jpg"><h3>Хот-дог</h3><p>99 сом</p></div>
<div class="item"><img src="images/image21.jpg"><h3>Двойной</h3><p>199 сом</p></div>
</div>
</section>

<section id="p8">
<div class="grid">
<div class="item"><img src="images/image14.jpg"><h3>Шаурма Гарик</h3><p>299 сом</p></div>
<div class="item"><img src="images/image10.jpg"><h3>Достор Бургер</h3><p>849 сом</p></div>
</div>
</section>

<script>
const links=document.querySelectorAll("nav a");
const sections=document.querySelectorAll("section");
links.forEach(l=>{
l.onclick=e=>{
e.preventDefault();
links.forEach(x=>x.classList.remove("active"));
l.classList.add("active");
sections.forEach(s=>s.classList.remove("active"));
document.getElementById("p"+l.dataset).classList.add("active");
}
});
</script>

</body>
</html>
# index.html-images
