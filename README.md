# zomato-Clone
This site is for zomato clone app so that the audience can order food through this.

<!DOCTYPE html>
<html>
<head>
<title>Zomato Clone</title>
<style>
body{margin:0;font-family:Arial;background:#f8f8f8}
header{background:#e23744;color:white;padding:20px;text-align:center}
header h1{font-size:35px;margin:5px}
.search{text-align:center;padding:25px}
input{padding:13px;width:65%;border:1px solid #ddd;border-radius:8px}
.container{display:flex;flex-wrap:wrap;justify-content:center;gap:20px}
.card{background:white;width:280px;border-radius:12px;overflow:hidden;box-shadow:0 2px 8px #ccc}
.card img{width:100%;height:180px;object-fit:cover}
.info{padding:15px}
button{background:#e23744;color:white;border:0;padding:10px 18px;border-radius:6px;cursor:pointer}
</style>
</head>
<body>
<header>
<h1>zomato</h1>
<p>Discover the best food near you!</p>
</header>
<div class="search">
<input id="search" placeholder="Search restaurants or food..." oninput="filter()">
</div>
<div class="container" id="restaurants">
<div class="card">
<img src="https://picsum.photos/300/200?1">
<div class="info">
<h3>Pizza Palace</h3>
<p>Pizza • Italian</p>
<p>⭐ 4.5 | ₹300 for two</p>
<button onclick="order('Pizza Palace')">Order Now</button>
</div></div>
<div class="card">
<img src="https://picsum.photos/300/200?2">
<div class="info">
<h3>Burger House</h3>
<p>Burgers • Fast Food</p>
<p>⭐ 4.2 | ₹200 for two</p>
<button onclick="order('Burger House')">Order Now</button>
</div></div>
<div class="card">
<img src="https://picsum.photos/300/200?3">
<div class="info">
<h3>Indian Kitchen</h3>
<p>North Indian • Thali</p>
<p>⭐ 4.7 | ₹250 for two</p>
<button onclick="order('Indian Kitchen')">Order Now</button>
</div></div>
</div>
<script>
function order(name){
alert("You selected "+name+"!");
}
function filter(){
let value=document.getElementById("search").value.toLowerCase();
document.querySelectorAll(".card").forEach(card=>{
card.style.display=card.innerText.toLowerCase().includes(value)?"block":"none";
});
}
</script>
</body>
</html>
