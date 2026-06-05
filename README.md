<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Royal Taste Restaurant</title>

<style>
*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:Arial,sans-serif;
}

header{
background:#111;
color:white;
padding:20px;
text-align:center;
}

nav{
background:#c0392b;
padding:15px;
text-align:center;
}

nav a{
color:white;
text-decoration:none;
margin:15px;
font-weight:bold;
}

.hero{
background:#e74c3c;
color:white;
text-align:center;
padding:120px 20px;
}

.hero h1{
font-size:50px;
}

.btn{
background:white;
color:#c0392b;
padding:12px 25px;
text-decoration:none;
border-radius:5px;
font-weight:bold;
}

section{
padding:50px 20px;
}

.menu{
display:flex;
flex-wrap:wrap;
gap:20px;
justify-content:center;
}

.card{
border:1px solid #ddd;
padding:20px;
width:250px;
border-radius:10px;
text-align:center;
box-shadow:0 2px 10px rgba(0,0,0,0.1);
}

.about{
background:#f5f5f5;
}

.contact{
background:#fafafa;
}

footer{
background:#111;
color:white;
text-align:center;
padding:20px;
}
</style>

</head>
<body>

<header>
<h1>Royal Taste Restaurant</h1>
<p>Fresh Food • Great Atmosphere</p>
</header>

<nav>
<a href="#">Home</a>
<a href="#">Menu</a>
<a href="#">About</a>
<a href="#">Contact</a>
</nav>

<div class="hero">
<h1>Delicious Food For Everyone</h1>
<p>Experience unforgettable meals and exceptional service.</p>
<br>
<a href="#" class="btn">Book a Table</a>
</div>

<section>
<h2 style="text-align:center;margin-bottom:30px;">Popular Dishes</h2>

<div class="menu">

<div class="card">
<h3>Grilled Steak</h3>
<p>Served with chips and salad.</p>
<p><strong>R150</strong></p>
</div>

<div class="card">
<h3>Chicken Pasta</h3>
<p>Creamy chicken pasta.</p>
<p><strong>R120</strong></p>
</div>

<div class="card">
<h3>Seafood Platter</h3>
<p>Fresh seafood selection.</p>
<p><strong>R220</strong></p>
</div>

<div class="card">
<h3>Burger Combo</h3>
<p>Beef burger with fries.</p>
<p><strong>R95</strong></p>
</div>

</div>

</section>

<section class="about">

<h2>About Us</h2>

<p>
Royal Taste Restaurant is dedicated to providing high-quality meals,
excellent customer service and a welcoming dining experience for families,
friends and visitors.
</p>

</section>

<section class="contact">

<h2>Contact Us</h2>

<p>📞 </p>
<p>📧 bookings@royaltaste.co.za</p>
<p>📍 Durban, KwaZulu-Natal</p>

</section>

<footer>
<p>© 2026 Royal Taste Restaurant</p>
</footer>

</body>
</html>
