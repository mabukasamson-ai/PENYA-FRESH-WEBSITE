<!DOCTYPE html>
<html lang="en">
<head><meta name="google-site-verification" content="F74v9YW7hvX-MET6_MU_mJb1PviWj_RwazkLpsaygRE" />
<meta charset="UTF-8">
<meta name="google-site-verification" content="F74v9YW7hvX-MET6_MU_mJb1PviWj_RwazkLpsaygRE" />
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Penya Fresh | Boiled Eggs, Smokies, Juice & Printing in Mikindani, Mombasa</title>
<meta name="description" content="Penya Fresh in Kijiweni, Mikindani, Mombasa. Boiled eggs, smokies, beef sausage, fresh juices, ice pops, photocopying and printing. Order on WhatsApp +254 701 509 254.">
<link rel="canonical" href="https://mabukasamson-ai.github.io/PENYA-FRESH-WEBSITE/">
<script type="application/ld+json">
{
"@context":"https://schema.org",
"@type":"LocalBusiness",
"name":"Penya Fresh",
"description":"Boiled eggs, smokies, beef sausage, juices, ice pops, photocopying and printing services.",
"telephone":"+254701509254",
"url":"https://mabukasamson-ai.github.io/PENYA-FRESH-WEBSITE/",
"address":{
"@type":"PostalAddress",
"streetAddress":"Kijiweni, Mikindani",
"addressLocality":"Mombasa",
"addressCountry":"KE"
}
}
</script>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f4faf4;color:#222}
header{background:#087b36;color:white;text-align:center;padding:30px 15px}
header h1{font-size:36px;margin:0}
nav{background:#064d26;padding:14px;text-align:center}
nav a{color:white;text-decoration:none;margin:10px;font-weight:bold}
section{padding:25px 15px;max-width:1100px;margin:auto}
h2{text-align:center;color:#087b36}
.products{display:grid;grid-template-columns:repeat(auto-fit,minmax(190px,1fr));gap:16px}
.product,.cart{background:white;padding:18px;border-radius:12px;box-shadow:0 2px 8px #ddd}
.product{text-align:center}
.product h3{margin:8px 0}
.price{font-size:20px;color:#087b36;font-weight:bold}
input[type=number]{width:65px;padding:9px;border:1px solid #ccc;border-radius:6px}
button{background:#087b36;color:white;border:0;padding:11px 16px;border-radius:7px;cursor:pointer;font-weight:bold}
button:hover{background:#064d26}
.remove{background:#b42318;padding:7px}
.cart{margin-top:20px}
.cart-row{display:flex;justify-content:space-between;align-items:center;gap:8px;padding:10px 0;border-bottom:1px solid #ddd;flex-wrap:wrap}
.total{font-size:23px;font-weight:bold;color:#087b36}
.checkout{background:#128c45;width:100%;font-size:17px;margin-top:15px}
footer{background:#064d26;color:white;text-align:center;padding:22px;margin-top:30px}
.small{font-size:13px;color:#666}
</style>
</head>
<body>

<header>
<h1>PENYA FRESH</h1>
<p>Fresh Taste, Quality Service!</p>
<h3>Food, Drinks & Printing Services</h3>
</header>

<nav>
<a href="#home">Home</a>
<a href="#products">Products</a>
<a href="#cart">My Basket</a>
<a href="#payment">Payment</a>
<a href="#contact">Contact</a>
</nav>

<section id="home">
<h2>Welcome to Penya Fresh, Mikindani, Mombasa</h2>
<p style="text-align:center">
Enjoy boiled eggs, smokies, beef sausage, refreshing juices, ice pops and affordable
photocopying and printing services in Mikindani, Mombasa.
Order conveniently through WhatsApp!
</p>
</section>

<section id="products">
<h2>Our Products & Services</h2>
<div class="products" id="productList"></div>
</section>

<section id="cart">
<h2>My Shopping Basket</h2>
<div class="cart">
<div id="cartItems">Your basket is empty.</div>
<hr>
<p class="total">Total: KSh <span id="total">0</span></p>
<p class="small">Check your quantities before checkout.</p>
<button class="checkout" onclick="checkout()">
ORDER ON WHATSAPP
</button>
</div>
</section>

<section id="payment">
    <h2>Payment Methods</h2>

    <div class="products">

        <div class="product">
            <h3>NCBA Bank Paybill</h3>
            <p class="price">880100</p>
            <p>Account Number: 799886</p>
        </div>

        <div class="product">
            <h3>M-PESA</h3>
            <p class="price">0701 509 254</p>
            <p>Pay for your order using M-PESA.</p>
        </div>

    </div>

    <p style="text-align:center">
        Please confirm your payment with Penya Fresh
        before collecting your order.
    </p>
</section>

<section id="contact">
<h2>Visit Penya Fresh</h2>
<p style="text-align:center">
Kijiweni, Mikindani, Mombasa, Kenya
</p>
<p style="text-align:center">
WhatsApp: +254 701 509 254
</p>
</section>

<footer>
<p>© 2026 Penya Fresh & Printing Services</p>
<p>Fresh Taste, Quality Service!</p>
</footer>

<script>
const phone = "254701509254";

const products = [
{name:"Boiled Eggs",price:30},
{name:"Smokies",price:30},
{name:"Beef Sausage",price:40},
{name:"Ukwaju Juice",price:20},
{name:"Passion Juice",price:35},
{name:"Ice Pops",price:10},
{name:"Black & White Photocopy",price:5},
{name:"Colour Photocopy",price:10},
{name:"Printing Services",price:10}
];

let basket = [];

function showProducts(){
const list = document.getElementById("productList");

list.innerHTML = products.map((p,i)=>`
<div class="product">
<h3>${p.name}</h3>
<p class="price">KSh ${p.price}${i===8?" onwards":""}</p>
<label>Quantity:</label><br><br>
<input type="number" min="1" value="1" id="qty${i}">
<br><br>
<button onclick="addToCart(${i})">ADD TO BASKET</button>
</div>
`).join("");
}

function addToCart(index){
const quantity = parseInt(document.getElementById("qty"+index).value);

if(!Number.isInteger(quantity)||quantity<1){
alert("Please enter a valid quantity.");
return;
}

const product = products[index];
const existing = basket.find(item=>item.name===product.name);

if(existing){
existing.quantity += quantity;
}else{
basket.push({
name:product.name,
price:product.price,
quantity:quantity
});
}
showCart();
alert(product.name+" added to your basket!");
}

function showCart(){
const area = document.getElementById("cartItems");

if(basket.length===0){
area.innerHTML="Your basket is empty.";
document.getElementById("total").textContent="0";
return;
}

area.innerHTML=basket.map((item,index)=>`
<div class="cart-row">
<div>
<strong>${item.name}</strong><br>
KSh ${item.price} × ${item.quantity}
</div>
<strong>KSh ${item.price*item.quantity}</strong>
<button class="remove" onclick="removeItem(${index})">Remove</button>
</div>
`).join("");

const total=basket.reduce((sum,item)=>
sum+item.price*item.quantity,0);

document.getElementById("total").textContent=total.toLocaleString();
}

function removeItem(index){
basket.splice(index,1);
showCart();
}

function checkout(){
if(basket.length===0){
alert("Please add products to your basket first.");
return;
}

let total=basket.reduce((sum,item)=>
sum+item.price*item.quantity,0);

let message="Hello Penya Fresh! I would like to place an order:\n\n";

basket.forEach(item=>{
message+=item.name+
" - Quantity: "+item.quantity+
" - KSh "+(item.price*item.quantity)+"\n";
});

message+="\nTOTAL: KSh "+total;
message+="\n\nPlease confirm my order. Thank you!";

const url="https://wa.me/"+phone+"?text="+encodeURIComponent(message);

window.open(url,"_blank");
}

showProducts();
showCart();
</script>

</body>
</html>
