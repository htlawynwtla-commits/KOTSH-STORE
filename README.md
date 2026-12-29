# KOTSH-STORE
جميع انواع الأحذيه بأفضل خامه وأقل الأسعار 

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KOTSH STORE</title>
<style>
*{box-sizing:border-box}
body{margin:0;font-family:Arial,sans-serif;background:#f8f7f4;color:#202020}
header{background:#151515;color:white;padding:20px 16px}
.top{display:flex;justify-content:space-between;align-items:center}
.logo{font-size:25px;font-weight:900;letter-spacing:2px}
.tag{font-size:11px;color:#c9a76a;margin-top:5px}
nav{display:flex;gap:18px;margin-top:20px;overflow:auto}
nav a{color:white;text-decoration:none;font-size:13px;white-space:nowrap}
.hero{background:linear-gradient(120deg,#242424,#555044);color:white;padding:40px 22px}
.hero small{color:#d9bd8b}
.hero h1{font-size:34px;line-height:1.4;margin:12px 0}
.hero p{color:#ddd;line-height:1.8;font-size:14px}
.btn{display:inline-block;background:#c6a46c;color:#171717;padding:13px 20px;border:0;border-radius:5px;font-weight:bold;text-decoration:none;margin-top:12px}
section{padding:25px 16px}
.heading{display:flex;justify-content:space-between;align-items:center;margin-bottom:17px}
.heading h2{font-size:21px;margin:0}
.heading span{font-size:12px;color:#9b7945}
.categories{display:flex;gap:10px;overflow:auto}
.cat{background:white;border:1px solid #ddd;border-radius:7px;padding:13px 20px;white-space:nowrap;cursor:pointer}
.cat.active{background:#202020;color:white}
.products{display:grid;grid-template-columns:repeat(2,minmax(0,1fr));gap:12px}
.product{background:white;border-radius:9px;overflow:hidden;border:1px solid #eee}
.product img{width:100%;height:145px;object-fit:cover;background:#eee}
.info{padding:12px}
.info h3{font-size:14px;margin:0 0 8px}
.price{font-weight:bold;color:#a47e43}
.buy{width:100%;padding:11px;background:#202020;color:white;border:0;border-radius:5px;margin-top:12px}
.about{background:#eae5dc;text-align:center;line-height:1.9}
footer{background:#151515;color:white;text-align:center;padding:25px;font-size:13px}
#search{width:100%;padding:13px;border:1px solid #ddd;border-radius:7px;margin-top:15px}
</style>
</head>
<body>
<header>
 <div class="top">
  <div>
   <div class="logo">KOTSH STORE</div>
   <div class="tag">YOUR STYLE. YOUR CHOICE.</div>
  </div>
  <div>🛍️</div>
 </div>
 <nav>
  <a href="#home">الرئيسية</a>
  <a href="#categories">الأقسام</a>
  <a href="#products">المنتجات</a>
  <a href="#about">عن المتجر</a>
 </nav>
</header>

<div class="hero" id="home">
 <small>NEW COLLECTION</small>
 <h1>خطوتك تبدأ<br>من اختيارك.</h1>
 <p>اكتشف أحدث موديلات الأحذية<br>واختار الستايل اللي يشبهك.</p>
 <a href="#products" class="btn">اكتشف المنتجات ←</a>
</div>

<section id="categories">
 <div class="heading">
  <h2>تسوق حسب القسم</h2>
  <span>OUR COLLECTION</span>
 </div>
 <div class="categories">
  <button class="cat active" onclick="filter('all',this)">الكل</button>
  <button class="cat" onclick="filter('men',this)">رجالي</button>
  <button class="cat" onclick="filter('women',this)">حريمي</button>
  <button class="cat" onclick="filter('kids',this)">أطفال</button>
 </div>
</section>

<section id="products">
 <div class="heading">
  <h2>منتجات مختارة</h2>
  <span>BEST PICKS</span>
 </div>
 <input id="search" placeholder="ابحث عن منتج..." oninput="searchProducts()">
 <div class="products" id="list">
  <div class="product" data-cat="men">
   <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500" alt="حذاء رياضي">
   <div class="info">
    <h3>حذاء رياضي رجالي</h3>
    <div class="price">السعر: يضاف لاحقاً</div>
    <button class="buy" onclick="order('حذاء رياضي رجالي')">اطلب الآن</button>
   </div>
  </div>
  <div class="product" data-cat="women">
   <img src="https://images.unsplash.com/photo-1543163521-1bf539c55dd2?w=500" alt="حذاء حريمي">
   <div class="info">
    <h3>حذاء حريمي</h3>
    <div class="price">السعر: يضاف لاحقاً</div>
    <button class="buy" onclick="order('حذاء حريمي')">اطلب الآن</button>
   </div>
  </div>
  <div class="product" data-cat="kids">
   <img src="https://images.unsplash.com/photo-1514989940723-e8e51635b782?w=500" alt="حذاء أطفال">
   <div class="info">
    <h3>حذاء أطفال</h3>
    <div class="price">السعر: يضاف لاحقاً</div>
    <button class="buy" onclick="order('حذاء أطفال')">اطلب الآن</button>
   </div>
  </div>
  <div class="product" data-cat="men">
   <img src="https://images.unsplash.com/photo-1549298916-b41d501d3772?w=500" alt="حذاء كلاسيك">
   <div class="info">
    <h3>حذاء كلاسيك</h3>
    <div class="price">السعر: يضاف لاحقاً</div>
    <button class="buy" onclick="order('حذاء كلاسيك')">اطلب الآن</button>
   </div>
  </div>
 </div>
</section>

<section class="about" id="about">
 <h2>عن KOTSH STORE</h2>
 <p>اختيارات متنوعة تناسب كل الأذواق.<br>جودتك وراحتك هما أولويتنا.</p>
</section>

<footer>
 KOTSH STORE<br>
 جميع الحقوق محفوظة © 2026
</footer>

<script>
function filter(cat,button){
 document.querySelectorAll('.cat').forEach(b=>b.classList.remove('active'));
 button.classList.add('active');
 document.querySelectorAll('.product').forEach(p=>{
  p.style.display=(cat==='all'||p.dataset.cat===cat)?'block':'none';
 });
}
function searchProducts(){
 let q=document.getElementById('search').value.toLowerCase();
 document.querySelectorAll('.product').forEach(p=>{
  p.style.display=p.innerText.toLowerCase().includes(q)?'block':'none';
 });
}
function order(name){
 alert('طلبك: '+name+'\nسنضيف رقم واتساب المتجر بعد تحديده.');
}
</script>
</body>
</html>
