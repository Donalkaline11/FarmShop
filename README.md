<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FarmShop GH - Buy Real Animals</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#FFF5F5;color:#111;padding-bottom:90px}
a{text-decoration:none;color:inherit}
.top{display:flex;justify-content:space-between;align-items:center;padding:14px 16px;background:white;position:sticky;top:0;z-index:10;box-shadow:0 1px 8px rgba(0,0,0,.06)}
.logo{font-size:22px;font-weight:900}
.logo span{color:#D92D20}
.logo i{font-style:normal;background:#D92D20;color:white;padding:6px 10px;border-radius:10px;margin-right:8px}
.page{padding:16px;display:none}
.page.show{display:block}
.banner{background:#FFE9E7;border:1px solid #FFD0CC;padding:18px;border-radius:16px}
.banner h3{font-size:18px;line-height:1.4}
.banner p{color:#555;font-size:14px;line-height:1.6;margin:10px 0}
.btn{background:#D92D20;color:white;padding:13px 18px;border-radius:12px;font-weight:bold;display:block;text-align:center;border:none;cursor:pointer;width:100%;font-size:15px}
.btn-green{background:#00A651}
.balance{text-align:center;padding:24px 0 10px}
.balance h1{font-size:38px;margin:6px 0}
.balance small{letter-spacing:2px;color:#888;font-size:12px}
.split{display:flex;justify-content:center;gap:40px;padding:10px 0 16px;text-align:center}
.split b{font-size:18px}
.split span{color:#888;font-size:13px}
.row{display:flex;gap:10px;margin:14px 0}
.card{background:white;border-radius:16px;overflow:hidden;box-shadow:0 2px 12px rgba(0,0,0,.06);margin-bottom:16px}
.card img{width:100%;height:200px;object-fit:cover;display:block}
.card-body{padding:16px;position:relative}
.badge{position:absolute;top:12px;right:12px;background:#D92D20;color:white;padding:6px 10px;border-radius:20px;font-size:12px;font-weight:bold}
.card-body h3{font-size:20px}
.card-body .r{display:flex;justify-content:space-between;padding:7px 0;font-size:15px}
.card-body .r span{color:#777}
.card-body .r b{font-size:16px}
.card-body .r b.red{color:#D92D20}
h2{font-size:22px;margin:22px 0 6px}
.sub{color:#666;font-size:14px;line-height:1.5;margin-bottom:14px}
.input{width:100%;padding:14px;border-radius:12px;border:1px solid #DDD;font-size:16px;margin:8px 0;background:white}
.quick{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}
.quick button{padding:10px 16px;border-radius:20px;border:1px solid #DDD;background:white;cursor:pointer;font-weight:bold}
.quick button.active{background:#FFE9E7;border-color:#D92D20;color:#D92D20}
.pay-opt{width:100%;text-align:left;background:#F6F7F9;border:2px solid #EEE;padding:14px;border-radius:12px;margin:8px 0;cursor:pointer}
.pay-opt.active{border-color:#D92D20;background:#FFE9E7}
.pay-details{background:#F6F7F9;padding:14px;border-radius:12px;margin:8px 0;display:none}
.pay-details.show{display:block}
.copy-btn{background:#111;color:white;border:none;padding:8px 14px;border-radius:20px;font-weight:bold;cursor:pointer;margin-top:8px}
.checkout{background:white;padding:20px;border-radius:18px;box-shadow:0 4px 20px rgba(0,0,0,.08);margin:18px 0;display:none}
.order-row{display:flex;justify-content:space-between;gap:15px;padding:10px 0;border-bottom:1px solid #EEE}
.order-row span{color:#888}
.bottom{position:fixed;bottom:0;left:0;right:0;background:white;display:flex;justify-content:space-around;padding:10px 0 16px;border-top:1px solid #EEE;z-index:20}
.bottom div{text-align:center;font-size:12px;color:#888;cursor:pointer}
.bottom div.active{color:#D92D20;font-weight:bold}
.bottom div span{font-size:22px;display:block}
.profile-card{background:white;padding:18px;border-radius:16px;margin:12px 0}
.profile-card p{color:#666;font-size:14px;margin:8px 0}
.profile-card b{color:#111}
</style>
</head>
<body>
<div class="top"><div class="logo"><i>🌱</i>Farm<span>Shop</span></div><div style="font-size:24px">☰</div></div>

<!-- HOME -->
<div class="page show" id="page-home">
<div class="banner"><h3>👋 Welcome to FarmShop GH!</h3><p>Buy <b>real</b> live animals from trusted Ghana farms. We deliver to Kumasi & Accra, or you pick up. No investment, no fake profit - you pay, you get your animal.</p><button class="btn" onclick="go('shop')">🛒 Shop Animals →</button></div>
<div class="balance"><small>TOTAL BALANCE</small><h1>GH₵0.00</h1><div class="split"><div><b>GH₵0.00</b><br><span>Wallet</span></div><div><b>GH₵0.00</b><br><span>Orders</span></div></div></div>
<div class="row"><button class="btn" style="background:#111" onclick="go('deposit')">+ Deposit Funds</button><button class="btn" style="background:white;color:#111;border:1px solid #DDD" onclick="go('withdraw')">↑ Withdraw</button></div>
<h2>🐷 Available Animals</h2><p class="sub">Select an animal to buy. Price na for the animal + delivery arrangement.</p>
<div id="homeList"></div>
</div>

<!-- SHOP -->
<div class="page" id="page-shop"><h2>🛒 Shop Animals</h2><p class="sub">All animals are real, healthy & vaccinated. Chat us before you pay for delivery.</p><div id="shopList"></div></div>

<!-- DEPOSIT -->
<div class="page" id="page-deposit"><p style="letter-spacing:2px;color:#888;font-size:12px">WALLET</p><h2>⬇️ Deposit Funds</h2><p class="sub">Send money via MoMo and upload proof on WhatsApp. Your wallet is credited after verification.</p><h3 style="margin:14px 0">AMOUNT (GH₵)</h3><input class="input" id="depAmt" placeholder="GH₵ 0.00" inputmode="numeric"><div class="quick"><button onclick="setDep(50,this)">GH₵50</button><button onclick="setDep(70,this)">GH₵70</button><button onclick="setDep(100,this)">GH₵100</button><button onclick="setDep(250,this)">GH₵250</button><button onclick="setDep(500,this)">GH₵500</button></div><button class="btn" onclick="depositNow()">💳 Deposit Via MoMo</button><p style="text-align:center;color:#888;font-size:13px;margin-top:10px">You go see MTN / Telecel number to send to.</p></div>

<!-- WITHDRAW -->
<div class="page" id="page-withdraw"><p style="letter-spacing:2px;color:#888;font-size:12px">WALLET</p><h2>⬆️ Withdraw Funds</h2><p class="sub">Send funds to your Ghana mobile money account. Only wallet balance fit withdraw.</p><div style="background:#FFE9E7;padding:18px;border-radius:16px;text-align:center"><small>WALLET BALANCE</small><h1 style="font-size:32px">GH₵0.00</h1></div><h3 style="margin:16px 0 8px">AMOUNT (GH₵)</h3><input class="input" id="withAmt" placeholder="GH₵ 0.00" inputmode="numeric"><h3 style="margin:10px 0 8px">MOBILE MONEY NETWORK</h3><div class="quick"><button onclick="selNet(this)" class="active">MTN MoMo</button><button onclick="selNet(this)">Telecel Cash</button><button onclick="selNet(this)">AirtelTigo</button></div><input class="input" id="withNum" placeholder="MoMo Number e.g. 0551234567"><input class="input" id="withName" placeholder="Name on MoMo account"><button class="btn" onclick="withdrawNow()">Request Withdrawal</button></div>

<!-- PROFILE -->
<div class="page" id="page-profile"><h2>👤 Profile Settings</h2><p class="sub">Manage your account information</p><div class="profile-card"><h3>Account Information</h3><p>📧 Email<br><b>donalkaline75@gmail.com</b></p><p>🆔 User ID<br><b>FS-001</b></p></div><div class="profile-card"><h3>Personal Details <span style="color:#D92D20;float:right;font-size:13px">Edit</span></h3><p>👤 Full Name<br><b>Alkaline</b></p><p>📞 Phone Number<br><b>0204638291</b></p><p>🏦 Bank / MoMo<br><b>Not set</b></p></div><div class="profile-card"><h3>📦 My Orders</h3><p>You have no orders yet.</p><button class="btn" onclick="go('shop')">Shop Now →</button></div><a class="btn" href="https://wa.me/233550450219">💬 Chat Support on WhatsApp</a></div>

<!-- CHECKOUT -->
<div class="checkout" id="checkout"><h2>🧾 Checkout</h2><div class="order-row"><span id="orderName">Piglet</span><b id="orderPrice" style="color:#D92D20">GH₵70</b></div><div class="order-row"><span>Delivery</span><b>Arrange on WhatsApp</b></div><div class="order-row"><span>Total To Pay</span><b id="orderTotal" style="color:#D92D20;font-size:20px">GH₵70</b></div><h3 style="margin-top:16px">1. Choose Payment</h3><button class="pay-opt active" onclick="showPay('momo',this)"><b>🟡 MTN MoMo</b><br><span style="color:#888;font-size:13px">055 038 9201 - Abdulai Bong-ire-naa Musah</span></button><button class="pay-opt" onclick="showPay('telecel',this)"><b>🔴 Telecel Cash</b><br><span style="color:#888;font-size:13px">020 463 8291 - Sylvia Sorkuu</span></button><div id="pay-momo" class="pay-details show"><p>Send <b id="momoAmount">GH₵70</b> to:</p><p style="font-size:20px;font-weight:bold;margin:8px 0">055 038 9201</p><p>Name: Abdulai Bong-ire-naa Musah</p><button class="copy-btn" onclick="copyText('0550389201')">📋 Copy Number</button></div><div id="pay-telecel" class="pay-details"><p>Send <b id="telecelAmount">GH₵70</b> to:</p><p style="font-size:20px;font-weight:bold;margin:8px 0">020 463 8291</p><p>Name: Sylvia Sorkuu</p><button class="copy-btn" onclick="copyText('0204638291')">📋 Copy Number</button></div><h3 style="margin-top:14px">2. Your WhatsApp Number</h3><input class="input" id="buyerPhone" placeholder="Enter your WhatsApp number"><button class="btn" style="margin-top:10px" onclick="confirmPay()">✅ I Have Paid - Send Order</button><p style="text-align:center;margin-top:10px"><a href="#" onclick="document.getElementById('checkout').style.display='none';return false" style="color:#888;font-size:13px">Cancel order</a></p></div>

<div class="bottom">
<div class="active" onclick="go('home',this)"><span>🏠</span>Home</div>
<div onclick="go('shop',this)"><span>📈</span>Shop</div>
<div onclick="go('deposit',this)"><span style="background:#D92D20;color:white;border-radius:50%;width:36px;height:36px;line-height:36px;margin:0 auto">+</span>Deposit</div>
<div onclick="go('withdraw',this)"><span>⬇️</span>Withdraw</div>
<div onclick="go('profile',this)"><span>👤</span>Profile</div>
</div>

<script>
let products=[
{name:'Piglet',price:'GH₵70',priceNum:70,desc:'Healthy piglet, 2-3 months. Vaccinated.',img:'https://images.unsplash.com/photo-1516467508483-a7212febe31a?w=800&q=80',tag:'In Stock'},
{name:'Rabbit',price:'GH₵80',priceNum:80,desc:'Healthy rabbit, good for breeding / meat.',img:'https://images.unsplash.com/photo-1585110396000-c9ffd4e4b308?w=800&q=80',tag:'In Stock'},
{name:'Goat Kid',price:'GH₵100',priceNum:100,desc:'Young goat kid, strong & active.',img:'https://images.unsplash.com/photo-1524024973431-2ad916746881?w=800&q=80',tag:'In Stock'},
{name:'Sheep',price:'GH₵120',priceNum:120,desc:'Healthy sheep, good for farm / Eid.',img:'https://images.unsplash.com/photo-1484557985045-edf25e08da73?w=800&q=80',tag:'In Stock'},
{name:'Local Chicken (Layer)',price:'GH₵60',priceNum:60,desc:'Healthy layer, lays eggs daily.',img:'https://images.unsplash.com/photo-1548550023-2bdb3c5beed7?w=800&q=80',tag:'In Stock'},
{name:'Turkey',price:'GH₵180',priceNum:180,desc:'Big healthy turkey for festive season.',img:'https://images.unsplash.com/photo-1574068468668-a05a11f871da?w=800&q=80',tag:'In Stock'}
];
function render(){
let h='';
products.forEach(p=>{
h+=`<div class="card"><img src="${p.img}"><div class="card-body"><span class="badge">${p.tag}</span><h3>${p.name}</h3><p style="color:#666;font-size:14px;margin:6px 0">${p.desc}</p><div class="r"><span>Price</span><b class="red">${p.price}</b></div><div class="r"><span>Delivery</span><b>Kumasi / Accra</b></div><button class="btn" onclick="buy('${p.name}','${p.price}')">Buy Now →</button></div></div>`
});
document.getElementById('homeList').innerHTML=h;
document.getElementById('shopList').innerHTML=h;
}
render();
function go(page,el){document.querySelectorAll('.page').forEach(d=>d.classList.remove('show'));document.getElementById('page-'+page).classList.add('show');document.getElementById('checkout').style.display='none';if(el){document.querySelectorAll('.bottom div').forEach(d=>d.classList.remove('active'));el.classList.add('active')}window.scrollTo({top:0,behavior:'smooth'})}
let currentProduct='Piglet',currentPrice='GH₵70',currentPay='MTN MoMo';
function buy(name,price){currentProduct=name;currentPrice=price;document.getElementById('orderName').innerText=name;document.getElementById('orderPrice').innerText=price;document.getElementById('orderTotal').innerText=price;document.getElementById('momoAmount').innerText=price;document.getElementById('telecelAmount').innerText=price;let c=document.getElementById('checkout');c.style.display='block';c.scrollIntoView({behavior:'smooth'})}
function showPay(id,btn){currentPay=id=='momo'?'MTN MoMo':'Telecel Cash';document.querySelectorAll('.pay-opt').forEach(b=>b.classList.remove('active'));btn.classList.add('active');document.querySelectorAll('.pay-details').forEach(d=>d.classList.remove('show'));document.getElementById('pay-'+id).classList.add('show')}
function copyText(t){navigator.clipboard.writeText(t);alert('Copied: '+t)}
function confirmPay(){let phone=document.getElementById('buyerPhone').value;if(!phone){alert('Please enter your WhatsApp number first');return}let msg='Hi FarmShop, I HAVE PAID ✅%0A%0AProduct: '+encodeURIComponent(currentProduct)+'%0APrice: '+encodeURIComponent(currentPrice)+'%0APayment: '+encodeURIComponent(currentPay)+'%0AMy WhatsApp: '+encodeURIComponent(phone)+'%0A%0AI go send screenshot now.';window.open('https://wa.me/233550450219?text='+msg,'_blank')}
function setDep(v,btn){document.getElementById('depAmt').value=v;document.querySelectorAll('.quick button').forEach(b=>b.classList.remove('active'));if(btn)btn.classList.add('active')}
function depositNow(){let a=document.getElementById('depAmt').value||'0';let msg='Hi FarmShop, I want to DEPOSIT GH₵'+encodeURIComponent(a)+'%0AMy WhatsApp: ';window.open('https://wa.me/233550450219?text='+msg,'_blank')}
function selNet(btn){document.querySelectorAll('#page-withdraw .quick button').forEach(b=>b.classList.remove('active'));btn.classList.add('active')}
function withdrawNow(){let a=document.getElementById('withAmt').value;let n=document.getElementById('withNum').value;if(!a||!n){alert('Enter amount and MoMo number');return}let msg='Hi FarmShop, I want to WITHDRAW GH₵'+encodeURIComponent(a)+'%0AMoMo: '+encodeURIComponent(n)+'%0AName: '+encodeURIComponent(document.getElementById('withName').value);window.open('https://wa.me/233550450219?text='+msg,'_blank')}
</script>
</body>
</html>
