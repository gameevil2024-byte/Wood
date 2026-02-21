<!DOCTYPE html>
<html lang="fa">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>WoodArt | فروشگاه محصولات چوبی</title>

<link href="https://fonts.googleapis.com/css2?family=Vazirmatn:wght@300;500;700&display=swap" rel="stylesheet">

<style>

*{
margin:0;
padding:0;
box-sizing:border-box;
font-family:'Vazirmatn', sans-serif;
}

body{
background:#f4f6f8;
}

/* HEADER */

header{
background:linear-gradient(135deg,#5c3d1e,#8b5e34);
color:white;
padding:20px 40px;
display:flex;
justify-content:space-between;
align-items:center;
position:sticky;
top:0;
z-index:1000;
}

.logo{
font-size:24px;
font-weight:bold;
}

.cart-btn{
background:white;
color:#5c3d1e;
border:none;
padding:10px 20px;
border-radius:10px;
cursor:pointer;
font-weight:bold;
}

/* HERO */

.hero{
height:300px;
background:url('https://images.unsplash.com/photo-1582582429416-1c88c7f2f5b5') center/cover;
display:flex;
justify-content:center;
align-items:center;
color:white;
font-size:32px;
font-weight:bold;
}

/* PRODUCTS */

.container{
padding:40px;
}

.products{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(280px,1fr));
gap:25px;
}

.card{
background:white;
border-radius:15px;
overflow:hidden;
box-shadow:0 5px 15px rgba(0,0,0,0.1);
transition:0.3s;
}

.card:hover{
transform:translateY(-10px);
box-shadow:0 15px 30px rgba(0,0,0,0.2);
}

.card img{
width:100%;
height:200px;
object-fit:cover;
}

.card-body{
padding:15px;
}

.card-title{
font-size:18px;
margin-bottom:10px;
}

.price{
color:#27ae60;
font-weight:bold;
margin-bottom:10px;
}

.btn{
width:100%;
padding:10px;
border:none;
background:#5c3d1e;
color:white;
border-radius:8px;
cursor:pointer;
transition:0.3s;
}

.btn:hover{
background:#8b5e34;
}

/* CART PANEL */

.cart{
position:fixed;
right:-400px;
top:0;
width:400px;
height:100%;
background:white;
box-shadow:-5px 0 20px rgba(0,0,0,0.2);
padding:20px;
transition:0.4s;
overflow:auto;
}

.cart.active{
right:0;
}

.cart h2{
margin-bottom:20px;
}

.cart-item{
display:flex;
justify-content:space-between;
margin-bottom:10px;
}

.total{
font-weight:bold;
margin-top:20px;
}

/* FOOTER */

footer{
background:#5c3d1e;
color:white;
text-align:center;
padding:20px;
margin-top:40px;
}

</style>
</head>
<body>

<header>
<div class="logo">WoodArt</div>
<button class="cart-btn" onclick="toggleCart()">سبد خرید 🛒 (<span id="count">0</span>)</button>
</header>

<div class="hero">
فروشگاه تخصصی محصولات چوبی
</div>

<div class="container">
<div class="products" id="products"></div>
</div>

<div class="cart" id="cart">
<h2>سبد خرید</h2>
<div id="cart-items"></div>
<div class="total">جمع: <span id="total">0</span> تومان</div>
</div>

<footer>
© 2026 WoodArt | طراحی حرفه‌ای فروشگاه
</footer>

<script>

const products = [
{
name:"میز چوبی مدرن",
price:2500000,
img:"https://images.unsplash.com/photo-1582582494700-c8c7d7c3b2f4"
},
{
name:"صندلی دست ساز",
price:1200000,
img:"https://images.unsplash.com/photo-1598300053653-8a77fef1d6be"
},
{
name:"کتابخانه لوکس",
price:3800000,
img:"https://images.unsplash.com/photo-1586023492125-27b2c045efd7"
},
{
name:"تخت خواب چوبی",
price:8500000,
img:"https://images.unsplash.com/photo-1505691938895-1758d7feb511"
}
];

let cart = [];

function renderProducts(){

const container = document.getElementById("products");

products.forEach((p,index)=>{

container.innerHTML += `

<div class="card">

<img src="${p.img}">

<div class="card-body">

<div class="card-title">${p.name}</div>

<div class="price">${p.price.toLocaleString()} تومان</div>

<button class="btn" onclick="addToCart(${index})">
افزودن به سبد خرید
</button>

</div>

</div>

`;

});

}

function addToCart(index){

cart.push(products[index]);

updateCart();

}

function updateCart(){

const items = document.getElementById("cart-items");

items.innerHTML = "";

let total = 0;

cart.forEach(item=>{

total += item.price;

items.innerHTML += `
<div class="cart-item">
<span>${item.name}</span>
<span>${item.price.toLocaleString()}</span>
</div>
`;

});

document.getElementById("total").innerText = total.toLocaleString();

document.getElementById("count").innerText = cart.length;

}

function toggleCart(){

document.getElementById("cart").classList.toggle("active");

}

renderProducts();

</script>

</body>
</html>
