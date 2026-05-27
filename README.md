<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FRUZO | Luxury Fruit Experience</title>
<link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700;800&display=swap" rel="stylesheet">
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:'Cairo',sans-serif}
body{background:#0f0f0f;color:#fff;overflow-x:hidden}
body::before{content:'';position:fixed;inset:0;background:radial-gradient(circle at top right,#ff4d6d33,transparent 30%),radial-gradient(circle at bottom left,#00ffbf22,transparent 30%),linear-gradient(135deg,#111,#050505);z-index:-2}
header{padding:35px 6%;display:flex;justify-content:space-between;align-items:center;background:#00000070;backdrop-filter:blur(12px);position:sticky;top:0;z-index:999;border-bottom:1px solid rgba(255,255,255,.08)}
.logo{font-size:34px;font-weight:800;background:linear-gradient(45deg,#ff5f7e,#ffd166,#00f5d4);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
nav a{text-decoration:none;color:#fff;margin:0 12px;transition:.3s}
nav a:hover{color:#ffd166}
.hero{min-height:95vh;display:flex;align-items:center;justify-content:center;text-align:center;padding:70px 6%}
.hero h1{font-size:72px;line-height:1.2;margin-bottom:25px}
.gradient{background:linear-gradient(45deg,#ff5f7e,#ffd166,#00f5d4);-webkit-background-clip:text;-webkit-text-fill-color:transparent}
.hero p{font-size:20px;color:#d6d6d6;line-height:2;margin-bottom:35px}
.hero button{padding:18px 40px;border:none;border-radius:50px;background:linear-gradient(45deg,#ff5f7e,#ff9966);color:#fff;font-size:18px;font-weight:700;cursor:pointer;box-shadow:0 15px 35px rgba(255,95,126,.35);transition:.3s}
.hero button:hover{transform:translateY(-5px)}
.section-title{text-align:center;font-size:42px;margin-bottom:60px;font-weight:800}
.builder,.preview{padding:100px 6%}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:25px}
.card{background:rgba(255,255,255,.05);border:1px solid rgba(255,255,255,.08);border-radius:28px;overflow:hidden;transition:.4s;backdrop-filter:blur(10px)}
.card:hover{transform:translateY(-8px)}
.card img{width:100%;height:220px;object-fit:cover}
.card-content{padding:22px}
.card h3{margin-bottom:12px}
.price{color:#ffd166;font-weight:700;margin-bottom:12px}
.qty-box{display:flex;align-items:center;gap:10px;margin-top:15px}
.qty-box input{width:70px;padding:10px;border:none;border-radius:12px;background:#1d1d1d;color:#fff;text-align:center}
.add-btn{margin-top:18px;width:100%;padding:14px;border:none;border-radius:16px;background:linear-gradient(45deg,#00f5d4,#00bbf9);font-weight:700;color:#111;cursor:pointer;transition:.3s}
.add-btn:hover{transform:scale(1.03)}
.preview-box{display:grid;grid-template-columns:1fr 1fr;gap:40px;background:rgba(255,255,255,.05);padding:40px;border-radius:35px;border:1px solid rgba(255,255,255,.08)}
.preview-box img{width:100%;height:500px;object-fit:cover;border-radius:28px}
.summary h2{font-size:38px;margin-bottom:20px}
.order-items{line-height:2.2;color:#ddd;margin:25px 0}
.total{font-size:34px;font-weight:800;color:#ffd166;margin:30px 0}
.form-group{margin-bottom:18px}
.form-group input,.form-group textarea,.form-group select{width:100%;padding:16px;border:none;border-radius:16px;background:#181818;color:#fff}
.checkout-btn{width:100%;padding:18px;border:none;border-radius:18px;background:linear-gradient(45deg,#ff5f7e,#ff9966);font-size:18px;font-weight:800;color:#fff;cursor:pointer}
footer{text-align:center;padding:40px;color:#999}
@media(max-width:900px){
.hero h1{font-size:42px}
.preview-box{grid-template-columns:1fr}
.preview-box img{height:340px}
}
</style>
</head>
<body>
<header>
<div class="logo">FRUZO</div>
<nav>
<a href="#menu">المنيو</a>
<a href="#preview">الطلب</a>
<a href="#contact">تواصل</a>
</nav>
</header>
<section class="hero">
<div>
<h1>اصنع <span class="gradient">بوكس الفاكهة</span><br>الخيالي الخاص بك ✨</h1>
<p>فاكهة فريش — فواكه مجمدة — كاندي — شوكولاتة — تغليف فاخر — تجربة Premium كاملة</p>
<button onclick="document.getElementById('menu').scrollIntoView({behavior:'smooth'})">ابدأ الطلب الآن</button>
</div>
</section>
<section class="builder" id="menu">
<h2 class="section-title">اختر منتجاتك</h2>
<div class="grid">
<div class="card">
<img src="https://images.unsplash.com/photo-1514996937319-344454492b37?q=80&w=1200&auto=format&fit=crop">
<div class="card-content">
<h3>بوكس فراولة فاخر</h3>
<div class="price">250 جنيه</div>
<p>فراولة + شوكولاتة + فستق</p>
<div class="qty-box"><span>الكمية</span><input type="number" min="1" value="1" id="q1"></div>
<button class="add-btn" onclick="addItem('بوكس فراولة فاخر',250,'https://images.unsplash.com/photo-1514996937319-344454492b37?q=80&w=1200&auto=format&fit=crop',document.getElementById('q1').value)">إضافة</button>
</div>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1490474418585-ba9bad8fd0ea?q=80&w=1200&auto=format&fit=crop">
<div class="card-content">
<h3>ميكس مانجو استوائي</h3>
<div class="price">180 جنيه</div>
<p>مانجو + كيوي + أناناس</p>
<div class="qty-box"><span>الكمية</span><input type="number" min="1" value="1" id="q2"></div>
<button class="add-btn" onclick="addItem('ميكس مانجو استوائي',180,'https://images.unsplash.com/photo-1490474418585-ba9bad8fd0ea?q=80&w=1200&auto=format&fit=crop',document.getElementById('q2').value)">إضافة</button>
</div>
</div>
<div class="card">
<img src="https://images.unsplash.com/photo-1546549032-9571cd6b27df?q=80&w=1200&auto=format&fit=crop">
<div class="card-content">
<h3>فروزن فروت كاندي</h3>
<div class="price">220 جنيه</div>
<p>فواكه مجمدة + كاندي</p>
<div class="qty-box"><span>الكمية</span><input type="number" min="1" value="1" id="q3"></div>
<button class="add-btn" onclick="addItem('فروزن فروت كاندي',220,'https://images.unsplash.com/photo-1546549032-9571cd6b27df?q=80&w=1200&auto=format&fit=crop',document.getElementById('q3').value)">إضافة</button>
</div>
</div>
</div>
</section>
<section class="preview" id="preview">
<h2 class="section-title">معاينة الطلب النهائي</h2>
<div class="preview-box">
<img id="previewImage" src="https://images.unsplash.com/photo-1514996937319-344454492b37?q=80&w=1200&auto=format&fit=crop">
<div class="summary">
<h2>طلبك الحالي ✨</h2>
<div class="order-items" id="orderItems">لم يتم إضافة منتجات بعد.</div>
<div class="form-group">
<select id="packaging" onchange="updatePackaging()">
<option value="0">تغليف عادي — مجاني</option>
<option value="80">تغليف فاخر — 80 جنيه</option>
<option value="150">تغليف رومانسي — 150 جنيه</option>
</select>
</div>
<div class="total" id="totalPrice">الإجمالي: 0 جنيه</div>
<div class="form-group"><input type="text" placeholder="الاسم بالكامل"></div>
<div class="form-group"><input type="tel" placeholder="رقم الهاتف"></div>
<div class="form-group"><input type="text" placeholder="العنوان"></div>
<div class="form-group"><textarea rows="4" placeholder="ملاحظات إضافية"></textarea></div>
<button class="checkout-btn" onclick="sendOrder()">تأكيد الطلب</button>
</div>
</div>
</section>
<footer id="contact">FRUZO © 2026 — Luxury Fruit Experience</footer>
<script>
let total=0;
let orderList=[];
let packagingPrice=0;
function addItem(name,price,image,qty){
qty=parseInt(qty);
let itemTotal=price*qty;
total+=itemTotal;
orderList.push(`${name} × ${qty} = ${itemTotal} جنيه`);
document.getElementById('orderItems').innerHTML=orderList.join('<br>');
document.getElementById('previewImage').src=image;
updateTotal();
}
function updatePackaging(){
packagingPrice=parseInt(document.getElementById('packaging').value);
updateTotal();
}
function updateTotal(){
let finalTotal=total+packagingPrice;
document.getElementById('totalPrice').innerHTML=`الإجمالي: ${finalTotal} جنيه`;
}
function sendOrder(){
alert('تم إرسال الطلب بنجاح ✨ سيتم التواصل معك قريباً');
}
</script>
</body>
</html>
