
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>DECOR GO - ديكور غو</title>

<style>
:root{
  --gold:#d4a017;
  --black:#111;
  --green:#168b45;
  --gray:#f5f5f5;
}
*{box-sizing:border-box}
body{margin:0;font-family:Tahoma,Arial,sans-serif;background:var(--gray);color:#222}
button,input,select,textarea{font-family:inherit}
button{cursor:pointer}

header{
  background:#111;color:white;text-align:center;
  padding:22px 10px 17px;border-bottom:4px solid var(--gold)
}
.logo{font-size:34px;font-weight:bold;color:var(--gold)}
.logo span{color:white}
.subtitle{font-size:14px;color:#ddd;margin-top:8px}
.slogan{font-size:14px;color:var(--gold);margin-top:10px}

nav{
  position:sticky;top:0;z-index:20;
  display:flex;justify-content:center;flex-wrap:wrap;
  gap:8px;padding:11px 7px;background:#202020;
  box-shadow:0 3px 10px #0002
}
nav button{
  background:transparent;color:white;border:1px solid var(--gold);
  border-radius:9px;padding:12px 15px;font-size:14px;font-weight:bold
}
nav button.active,nav button:hover{background:var(--gold);color:#111}
nav button.membership-tab{background:var(--gold);color:#111;border:2px solid #f5d477}
nav button.special-tab{background:#292929;border:2px solid var(--gold);color:var(--gold)}
nav button.special-tab.active{background:var(--gold);color:#111}

main{max-width:1150px;margin:auto;padding:18px 12px 45px}
.page{display:none;animation:show .2s ease}
.page.active{display:block}
@keyframes show{from{opacity:.5;transform:translateY(4px)}to{opacity:1;transform:translateY(0)}}

.section-title{text-align:center;font-size:24px;margin:28px 0 20px}
.section-title:after{
  content:"";display:block;width:65px;height:3px;
  background:var(--gold);margin:10px auto
}
.page-intro{text-align:center;color:#555;line-height:2;margin:-8px 0 22px}
.gold-btn{
  background:var(--gold);color:#111;border:0;
  padding:13px 20px;border-radius:9px;font-weight:bold;font-size:15px
}
.gold-btn:hover{filter:brightness(1.08)}
.whatsapp-btn{
  background:var(--green);color:white;border:0;
  padding:13px 18px;border-radius:9px;font-size:15px;font-weight:bold
}
.whatsapp-btn:hover{background:#10733a}

/* الرئيسية */
.home-membership{
  background:linear-gradient(135deg,#111,#292929);
  border:2px solid var(--gold);border-radius:18px;
  padding:28px 18px;text-align:center;color:white;
  box-shadow:0 5px 16px #0002;margin-bottom:22px
}
.home-membership .membership-icon{color:var(--gold);font-size:38px}
.home-membership h2{color:var(--gold);font-size:24px;margin:8px 0 12px}
.home-membership h3{
  background:#fff1bd;color:#765600;padding:13px;
  border-radius:9px;font-size:18px;margin:12px auto;max-width:550px
}
.home-membership p{
  color:#eee;line-height:2;font-size:14px;
  max-width:680px;margin:14px auto 20px
}
.hero{
  background:linear-gradient(135deg,#111,#292929);color:white;
  border-radius:18px;padding:38px 18px;text-align:center;
  border:1px solid #444;margin-bottom:25px
}
.hero h1{color:var(--gold);font-size:29px;margin:0 0 14px}
.hero p{line-height:2;font-size:15px}
.home-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:14px}
.info-card{
  background:white;padding:22px 15px;text-align:center;
  border-radius:13px;border:1px solid #e6e6e6;
  box-shadow:0 3px 12px #00008
}
.info-card h3{color:#a87900;margin-top:0}
.info-card p{line-height:1.9;color:#555;font-size:14px;min-height:75px}
.info-card button{margin-top:5px}

/* المتجر */
.category-bar{display:flex;gap:8px;overflow-x:auto;padding:5px 2px 14px;scrollbar-width:thin}
.category-bar button{
  flex:0 0 auto;background:#222;color:white;
  border:1px solid var(--gold);border-radius:8px;padding:10px 15px;font-weight:bold
}
.category-bar button.active{background:var(--gold);color:#111}
.products{display:grid;grid-template-columns:repeat(auto-fill,minmax(155px,1fr));gap:13px}
.product{
  background:white;border:1px solid #e5e5e5;border-radius:12px;
  overflow:hidden;box-shadow:0 3px 10px #0000000c;
  display:flex;flex-direction:column
}
.product img{width:100%;height:145px;object-fit:cover;background:#eee}
.product-info{padding:11px;display:flex;flex-direction:column;flex:1}
.product h3{font-size:14px;line-height:1.7;margin:0 0 8px}
.price{font-weight:bold;color:#9b7100;font-size:15px;margin-bottom:8px}
.unit{font-size:12px;color:#777;margin-bottom:10px}
.product button{margin-top:auto;width:100%;padding:10px 5px}
.cart{margin-top:25px;background:white;border:2px solid var(--gold);border-radius:14px;padding:16px}
.cart h2{text-align:center;margin-top:0}
.cart-row{
  display:flex;justify-content:space-between;align-items:center;
  gap:8px;border-bottom:1px solid #eee;padding:12px 0;font-size:13px
}
.quantity-controls{display:flex;align-items:center;gap:7px}
.quantity-controls button{border:0;background:#222;color:white;width:28px;height:28px;border-radius:6px}
.quantity-controls .remove{background:#a22}
.total{text-align:center;font-size:20px;font-weight:bold;color:#9b7100;padding:15px 0}
.customer-fields{display:grid;gap:10px;margin-top:15px}
.customer-fields input{width:100%;padding:12px;border:1px solid #ccc;border-radius:8px;font-size:14px}

/* النماذج */
.form-card{
  max-width:650px;margin:auto;background:white;border-radius:15px;
  padding:22px;box-shadow:0 3px 15px #00000010
}
.form-card label{display:block;font-weight:bold;margin:13px 0 7px}
.form-card input,.form-card select,.form-card textarea{
  width:100%;padding:12px;border:1px solid #ccc;
  border-radius:8px;font-size:15px;background:white
}
.form-card textarea{min-height:90px;resize:vertical}
.form-card button{width:100%;margin-top:18px}

/* العضوية */
.membership-hero{
  background:linear-gradient(135deg,#111,#292929);
  border:2px solid var(--gold);border-radius:17px;
  padding:30px 18px;text-align:center;color:white;margin-bottom:20px
}
.membership-hero h2{color:var(--gold);font-size:27px;margin:0 0 14px}
.membership-hero p{line-height:2;color:#eee;font-size:15px}
.membership-welcome{
  background:linear-gradient(90deg,#fff1bd,#fff9e9);
  border:2px solid var(--gold);border-radius:12px;
  padding:19px 12px;text-align:center;color:#765600;
  font-size:21px;font-weight:bold;margin:18px 0
}
.membership-welcome small{display:block;font-size:13px;font-weight:normal;margin-top:8px}
.membership-types{display:grid;grid-template-columns:repeat(3,minmax(0,1fr));gap:10px;margin:18px 0 25px}
.membership-type{
  background:#222;color:white;border:1px solid var(--gold);
  border-radius:10px;padding:15px 7px;text-align:center;font-size:14px;font-weight:bold
}
.membership-type span{display:block;font-size:23px;color:var(--gold);margin-bottom:8px}
.membership-form{border:1px solid #e4d3a2;border-radius:12px;overflow:hidden;background:white}
.membership-form-title{
  background:#222;color:white;padding:16px;text-align:center;
  border-bottom:3px solid var(--gold);font-size:19px;font-weight:bold
}
.membership-note{text-align:center;color:#765600;background:#fff7df;border-radius:9px;padding:13px;line-height:1.9;margin-top:17px;font-size:13px}

/* المعرض */
.gallery-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:14px}
.gallery-item{background:white;border-radius:12px;overflow:hidden;border:1px solid #ddd;text-align:center}
.gallery-item img{width:100%;height:180px;object-fit:cover}
.gallery-item p{padding:10px;margin:0;font-weight:bold}

/* التواصل */
.contact-card{text-align:center;background:white;padding:25px;border-radius:14px;margin:12px auto;max-width:600px;line-height:2}
.small-note{font-size:12px;color:#777;text-align:center;margin-top:12px}
.calc-result{background:#fff8df;border:1px solid var(--gold);border-radius:10px;padding:15px;margin-top:15px;line-height:2;display:none}
footer{background:#111;color:#ddd;text-align:center;padding:25px 10px;border-top:3px solid var(--gold);line-height:2}
footer strong{color:var(--gold)}

/* =====================================
   قسم السحب - ديكور غو
===================================== */
.lottery-card{
  max-width:700px;margin:15px auto;background:#111;color:white;
  border:1px solid #333;border-radius:18px;padding:18px;
  box-shadow:0 0 20px rgba(212,160,23,.15)
}
.lottery-monthly{
  background:#181818;border:1px solid var(--gold);
  border-radius:15px;padding:18px;text-align:center;margin-bottom:20px
}
.lottery-monthly-title{color:var(--gold);font-size:22px;font-weight:bold;margin-bottom:12px}
.lottery-monthly-text{line-height:2;font-size:15px}
.lottery-gift{text-align:center;font-size:65px;margin:10px 0}
.lottery-title{text-align:center;color:var(--gold);font-size:30px;font-weight:bold;margin-bottom:15px}
.lottery-description{text-align:center;line-height:2;color:#ddd;margin-bottom:20px}
.lottery-enter,.lottery-submit,.lottery-copy,.lottery-file-label{
  width:100%;border:none;border-radius:12px;padding:14px;
  font-size:17px;font-weight:bold;cursor:pointer
}
.lottery-enter,.lottery-copy{background:var(--gold);color:#000}
.lottery-box{display:none}
.lottery-tabs{display:flex;flex-wrap:wrap;gap:7px;margin-bottom:20px}
.lottery-tab-button{
  flex:1 1 45%;background:#222;color:white;border:1px solid #444;
  border-radius:10px;padding:12px 8px;cursor:pointer;font-size:14px;font-weight:bold
}
.lottery-tab-button.active{background:var(--gold);color:#000;border-color:var(--gold)}
.lottery-tab-content{display:none}
.lottery-tab-content.active{display:block}
.lottery-section-title{color:var(--gold);font-size:20px;font-weight:bold;margin-bottom:12px}
.lottery-post-box,.lottery-instructions,.lottery-shot,.lottery-data{
  background:#181818;border:1px solid #333;border-radius:15px;padding:16px
}
.lottery-post-title{color:var(--gold);font-size:18px;font-weight:bold;margin-bottom:10px}
.lottery-post-description,.lottery-shot-description{color:#ccc;line-height:1.8;margin-bottom:12px}
.lottery-share-text{
  width:100%;min-height:420px;resize:vertical;background:#080808;color:white;
  border:1px solid #444;border-radius:10px;padding:12px;
  font-family:Tahoma,Arial,sans-serif;line-height:1.8;direction:rtl
}
.lottery-copy{margin-top:12px}
.lottery-copy-status{text-align:center;margin-top:10px;color:#28a745;line-height:1.7}
.lottery-instructions{line-height:2}
.lottery-social{display:flex;gap:8px;flex-wrap:wrap;margin:15px 0}
.lottery-social-item{flex:1 1 30%;background:#222;border-radius:10px;padding:10px;text-align:center}
.lottery-rules{color:#ddd}
.lottery-shot{margin-bottom:15px}
.lottery-shot-title{color:var(--gold);font-size:18px;font-weight:bold;margin-bottom:8px}
.lottery-file-input{display:none}
.lottery-file-label{display:block;background:#333;color:white;text-align:center}
.lottery-preview{margin-top:12px;text-align:center}
.lottery-preview img{max-width:100%;max-height:350px;border-radius:10px;border:1px solid #555}
.lottery-photo-status{margin-top:8px;color:#aaa;text-align:center}
.lottery-data-title{color:var(--gold);font-size:20px;font-weight:bold;margin-bottom:15px}
.lottery-data input{
  width:100%;padding:14px;margin-bottom:12px;border-radius:10px;
  border:1px solid #444;background:#080808;color:white;font-size:16px
}
.lottery-submit{background:#25D366;color:#000;margin-top:5px}
.lottery-submit:disabled{background:#444;color:#888;cursor:not-allowed}
.lottery-note{color:#aaa;text-align:center;line-height:1.8;margin-top:15px;font-size:13px}

/* =====================================
   قسم دعوات الأصدقاء
===================================== */
.friend-invite-container{
  max-width:650px;margin:20px auto;padding:20px;
  background:#111;color:white;border:1px solid #333;
  border-radius:18px;box-shadow:0 0 20px #0002
}
.friend-invite-header{text-align:center;margin-bottom:25px}
.friend-invite-icon{font-size:48px;margin-bottom:10px}
.friend-invite-header h2{color:var(--gold);margin:0 0 14px;font-size:26px}
.friend-invite-welcome{
  margin:0 auto;max-width:470px;padding:14px 18px;
  background:#fff8e6;border-right:4px solid var(--gold);
  border-radius:12px;color:#5f4a16;font-size:15px;
  font-weight:600;line-height:1.9;text-align:center
}
.friend-invite-welcome strong{color:#b8860b}
.invite-question-box,.invite-section{
  background:#1b1b1b;border:1px solid #444;border-radius:15px;
  padding:20px;margin-bottom:18px
}
.invite-question-box h3,.invite-section h3{color:var(--gold);margin-top:0}
.invite-choice{display:flex;flex-direction:column;gap:12px}
.invite-choice label{
  display:flex;align-items:center;gap:10px;padding:14px;
  border:1px solid #555;border-radius:12px;cursor:pointer;background:#222;line-height:1.5
}
.invite-choice input{width:18px;height:18px;accent-color:var(--gold)}
.invite-section{text-align:center;margin-top:18px}
.invite-section p{line-height:1.8;margin-bottom:18px;color:#ddd}
.invite-section input{
  width:100%;box-sizing:border-box;padding:14px;margin-bottom:10px;
  border:1px solid #555;border-radius:11px;font-size:15px;
  direction:rtl;background:#080808;color:white
}
.friend-action-btn{
  width:100%;padding:14px;border:0;border-radius:12px;
  background:#25D366;color:white;font-size:16px;font-weight:bold;margin-top:8px
}
.friend-copy-btn{background:#d4a017;color:#111}
.share-hint{margin-top:14px;font-size:13px;color:#bbb;line-height:1.7}
.friend-section-icon{font-size:38px;margin-bottom:8px}

@media(max-width:600px){
  .logo{font-size:27px}
  nav{gap:6px;padding:9px 5px}
  nav button{padding:10px 11px;font-size:12px}
  main{padding:13px 9px 35px}
  .hero{padding:30px 14px}
  .hero h1{font-size:24px}
  .products{grid-template-columns:repeat(2,minmax(0,1fr));gap:9px}
  .product img{height:125px}
  .product-info{padding:9px}
  .product h3{font-size:12px}
  .price{font-size:13px}
  .home-membership{padding:23px 13px}
  .home-membership h2{font-size:22px}
  .home-membership h3{font-size:16px}
  .membership-hero{padding:25px 13px}
  .membership-hero h2{font-size:23px}
  .membership-welcome{font-size:18px}
  .membership-types{grid-template-columns:repeat(2,minmax(0,1fr));gap:8px}
  .membership-type{font-size:12px;padding:13px 5px}
  .cart-row{flex-wrap:wrap}
  .lottery-card{padding:12px}
  .lottery-title{font-size:26px}
  .lottery-monthly-title{font-size:19px}
  .lottery-tab-button{flex:1 1 100%}
  .lottery-social-item{flex:1 1 100%}
  .friend-invite-container{padding:12px}
}
</style>
</head>

<body>

<header>
  <div class="logo">DECOR <span>GO</span></div>
  <div class="subtitle">منصة خدمات الإكساء والديكور</div>
  <div class="slogan">خطط، صمّم، نفّذ، عاين.</div>
</header>

<nav id="mainNav">
  <button class="active" data-page="home">الرئيسية</button>
  <button data-page="store">المتجر</button>
  <button data-page="calculator">حاسبة الكميات</button>
  <button data-page="gallery">معرض الأعمال</button>
  <button data-page="inspection">معاينة مجانية</button>
  <button class="membership-tab" data-page="membership">العضوية المهنية</button>
  <button class="special-tab" data-page="lottery">🎁 ادخل السحب</button>
  <button class="special-tab" data-page="friends">👥 ادعُ أصدقاءك</button>
  <button data-page="contact">تواصل معنا</button>
</nav>

<main>

<!-- الرئيسية -->
<section class="page active" id="home">

  <div class="home-membership">
    <div class="membership-icon">✦</div>
    <h2>العضوية المهنية</h2>
    <h3>أهلاً بك عضواً في فريق ديكور غو</h3>
    <p>
      هل أنت مهندس أو مقاول أو فني أو حرفي أو مصمم ديكور
      أو تاجر ومورد مواد؟
      <br>
      انضم إلى شبكتنا المهنية وكن جزءاً من فريق يجمع
      أصحاب الخبرة والاختصاص في عالم الإكساء والديكور.
    </p>
    <button class="gold-btn" onclick="showPage('membership')">انضم إلى فريق ديكور غو</button>
  </div>

  <div class="hero">
    <h1>كل احتياجات مشروعك بمكان واحد</h1>
    <p>
      ديكور غو منصة متخصصة بخدمات الإكساء والديكور،
      تجمع العميل والفني والمهندس والمقاول في مكان واحد.
      <br>
      خطط، صمّم، نفّذ، عاين.
    </p>
    <button class="gold-btn" onclick="showPage('store')">اكتشف منصة ديكور غو</button>
  </div>

  <h2 class="section-title">ماذا تقدم ديكور غو؟</h2>

  <div class="home-grid">
    <div class="info-card">
      <h3>متجر المواد</h3>
      <p>تصفح مواد الديكور والإكساء، تعرف على الأسعار واجمع احتياجاتك في فاتورة واحدة.</p>
      <button class="gold-btn" onclick="showPage('store')">دخول المتجر</button>
    </div>

    <div class="info-card">
      <h3>حاسبة الكميات</h3>
      <p>احسب الكميات التقديرية للمواد قبل البدء بمشروعك.</p>
      <button class="gold-btn" onclick="showPage('calculator')">افتح الحاسبة</button>
    </div>

    <div class="info-card">
      <h3>معاينة مجانية</h3>
      <p>اطلب معاينة لمشروعك في دمشق وريف دمشق دون التزام بالتنفيذ.</p>
      <button class="gold-btn" onclick="showPage('inspection')">اطلب معاينة</button>
    </div>

    <div class="info-card">
      <h3>معرض الأعمال</h3>
      <p>اكتشف أفكاراً ونماذج من مواد وحلول الديكور والإكساء.</p>
      <button class="gold-btn" onclick="showPage('gallery')">تصفح المعرض</button>
    </div>

    <div class="info-card">
      <h3>ادخل السحب</h3>
      <p>شارك في المسابقة الشهرية، فقد تكون أحد الرابحين الثلاثة بالجوائز النقدية أو جوائز الديكور.</p>
      <button class="gold-btn" onclick="showPage('lottery')">شارك في السحب</button>
    </div>

    <div class="info-card">
      <h3>دعوات الأصدقاء</h3>
      <p>ادعُ أصدقاءك إلى تطبيق ديكور غو، وسجّل إذا كنت قد وصلت إلينا عن طريق صديق.</p>
      <button class="gold-btn" onclick="showPage('friends')">ادعُ أصدقاءك</button>
    </div>

    <div class="info-card">
      <h3>تواصل معنا</h3>
      <p>نحن جاهزون للإجابة عن استفساراتك ومساعدتك في مشروعك.</p>
      <button class="gold-btn" onclick="showPage('contact')">تواصل معنا</button>
    </div>
  </div>
</section>

<!-- المتجر -->
<section class="page" id="store">
  <h2 class="section-title">متجر ديكور غو</h2>
  <p class="page-intro">اختر المواد التي تحتاجها وأضفها إلى فاتورتك.</p>
  <div class="category-bar" id="categories"></div>
  <div class="products" id="products"></div>
  <div id="cartArea"></div>
</section>

<!-- الحاسبة -->
<section class="page" id="calculator">
  <h2 class="section-title">حاسبة كميات المواد</h2>
  <p class="page-intro">أدخل أبعاد الجدار للحصول على حساب تقديري.</p>
  <div class="form-card">
    <label>نوع المادة</label>
    <select id="calcMaterial">
      <option value="16">بديل خشب 16 سم</option>
      <option value="20">بديل خشب 20 سم</option>
      <option value="30">بديل خشب 30 سم</option>
      <option value="60">بديل خشب 60 سم</option>
      <option value="120">بديل رخام 120 سم</option>
    </select>
    <label>طول الجدار بالمتر</label>
    <input type="number" id="wallLength" min="0" step="0.01" placeholder="مثال: 4">
    <label>ارتفاع الجدار بالمتر</label>
    <input type="number" id="wallHeight" min="0" step="0.01" placeholder="مثال: 2.8">
    <button class="gold-btn" onclick="calculateMaterials()">احسب الكميات</button>
    <div class="calc-result" id="calcResult"></div>
    <p class="small-note">الحساب تقديري ويحتاج إلى مراجعة حسب تفاصيل الجدار وطريقة التركيب.</p>
  </div>
</section>

<!-- معرض الأعمال -->
<section class="page" id="gallery">
  <h2 class="section-title">معرض الأعمال</h2>
  <p class="page-intro">نماذج وأفكار من عالم الإكساء والديكور.</p>
  <div class="gallery-grid">
    <div class="gallery-item">
      <img src="https://meccafoam.com/wp-content/uploads/2022/02/888-8.jpeg" alt="بديل الرخام" loading="lazy">
      <p>بديل الرخام</p>
    </div>
    <div class="gallery-item">
      <img src="https://d3usa7hclic8la.cloudfront.net/Y60DC4O91/conversions/VC1001-L32-size_500_500.webp" alt="بديل الخشب" loading="lazy">
      <p>بديل الخشب</p>
    </div>
    <div class="gallery-item">
      <img src="https://media.adeo.com/mkp/81b25aaad6954addb48fc7b75fa90e38/media.jpg?width=640" alt="ديكورات الأسقف" loading="lazy">
      <p>ديكورات الأسقف</p>
    </div>
    <div class="gallery-item">
      <img src="https://www.insulationuk.co.uk/cdn/shop/files/insulation-uk-standard-plasterboard-wallboard-square-edge-2-4m-x-1-2m-x-12-5mm-bm011141-drywall-1172606480.webp?crop=center&height=1200&v=1749563175&width=1200" alt="جبس بورد" loading="lazy">
      <p>الجبس بورد</p>
    </div>
  </div>
</section>

<!-- المعاينة المجانية -->
<section class="page" id="inspection">
  <h2 class="section-title">طلب معاينة مجانية</h2>
  <p class="page-intro">أرسل بياناتك وسيتواصل معك فريق ديكور غو.</p>
  <div class="form-card">
    <form onsubmit="sendInspection(event)">
      <label>الاسم أو اللقب</label>
      <input id="inspectionName" required placeholder="اكتب اسمك أو لقبك">
      <label>المحافظة</label>
      <select id="inspectionCity" required onchange="updateAreas('inspectionCity','inspectionArea')">
        <option value="">اختر المحافظة</option>
        <option value="دمشق">دمشق</option>
        <option value="ريف دمشق">ريف دمشق</option>
      </select>
      <label>المنطقة</label>
      <select id="inspectionArea" required>
        <option value="">اختر المنطقة</option>
      </select>
      <label>ملاحظات إضافية</label>
      <textarea id="inspectionNotes" placeholder="اكتب تفاصيل طلبك إن وجدت"></textarea>
      <button class="whatsapp-btn" type="submit">إرسال طلب المعاينة عبر واتساب</button>
    </form>
  </div>
</section>

<!-- العضوية المهنية -->
<section class="page" id="membership">
  <div class="membership-hero">
    <div class="membership-icon">✦</div>
    <h2>انضم إلى فريق ديكور غو</h2>
    <p>
      منصة تجمع أصحاب الخبرة والاختصاص في عالم الإكساء والديكور.
      <br>
      نرحب بالمهندسين والمقاولين والفنيين والحرفيين
      ومصممي الديكور وتجار وموردي المواد.
      <br>
      معاً نبني شبكة مهنية متخصصة لخدمة مشاريعنا وعملائنا
      في دمشق وريف دمشق.
    </p>
  </div>

  <div class="membership-welcome">
    أهلاً بك عضواً في فريق ديكور غو
    <small>يسعدنا أن تكون جزءاً من مجتمعنا المهني.</small>
  </div>

  <h3 class="section-title">من نرحب بانضمامه؟</h3>
  <div class="membership-types">
    <div class="membership-type"><span>⌂</span>مهندسون</div>
    <div class="membership-type"><span>▣</span>مقاولون ومتعهدون</div>
    <div class="membership-type"><span>⚒</span>فنيون وحرفيون</div>
    <div class="membership-type"><span>✎</span>مصممو ديكور</div>
    <div class="membership-type"><span>▤</span>تجار وموردو مواد</div>
    <div class="membership-type"><span>✧</span>عمال ومساعدو فنيين</div>
  </div>

  <div class="membership-form">
    <div class="membership-form-title">استمارة طلب العضوية المهنية</div>
    <div class="form-card">
      <form onsubmit="sendMembership(event)">
        <label>الاسم الكامل</label>
        <input id="memberName" required placeholder="اكتب اسمك الكامل">
        <label>رقم الهاتف</label>
        <input id="memberPhone" type="tel" required placeholder="رقم الهاتف">
        <label>اختر صفتك المهنية</label>
        <select id="memberJob" required>
          <option value="">حدد اختصاصك المهني</option>
          <option>مهندس</option>
          <option>مقاول / متعهد</option>
          <option>فني / حرفي</option>
          <option>مصمم ديكور</option>
          <option>تاجر / مورد مواد</option>
          <option>عامل / مساعد فني</option>
        </select>
        <label>المنطقة</label>
        <input id="memberArea" required placeholder="المحافظة والمنطقة">
        <label>ملاحظات إضافية</label>
        <textarea id="memberNotes" placeholder="أخبرنا عن خبرتك أو اختصاصك أو أي معلومات إضافية"></textarea>
        <button class="whatsapp-btn membership-submit" type="submit">إرسال طلب الانضمام إلى فريق ديكور غو</button>
      </form>
    </div>
  </div>
  <div class="membership-note">بعد إرسال الطلب، سيتواصل معك فريق ديكور غو لمتابعة تفاصيل العضوية.</div>
</section>

<!-- =====================================
     السحب الشهري
===================================== -->
<section class="page" id="lottery">

  <div class="lottery-card">

    <div class="lottery-monthly">
      <div class="lottery-monthly-title">🏆 مسابقة شهرية 🏆</div>
      <div class="lottery-monthly-text">
        كل شهر لدينا 3 رابحين 🎉
        <br>
        وقد تكون الجائزة:
        <br>
        💰 مبلغاً مادياً
        <br>
        أو
        <br>
        📺 ديكور شاشة
        <br>
        أو
        <br>
        🎁 جائزة أخرى مميزة
      </div>
    </div>

    <div class="lottery-gift">🎁</div>
    <div class="lottery-title">ادخل السحب</div>

    <div class="lottery-description">
      لديك فرصة للفوز بإحدى جوائزنا الشهرية.
      <br>
      أكمل الخطوات وأرسل اشتراكك.
      <br>
      <strong>حظاً موفقاً للجميع ❤️</strong>
    </div>

    <button class="lottery-enter" id="lotteryEnterButton" onclick="openLotteryForm()">
      ادخل الآن 🚀
    </button>

    <div class="lottery-box" id="lotteryBox">

      <div class="lottery-tabs">
        <button class="lottery-tab-button active" onclick="openLotteryTab(event,'lotteryShareTab')">📋 نص المشاركة</button>
        <button class="lottery-tab-button" onclick="openLotteryTab(event,'lotteryInstructionsTab')">🎯 طريقة المشاركة</button>
        <button class="lottery-tab-button" onclick="openLotteryTab(event,'lotteryPhotosTab')">📸 لقطات الشاشة</button>
        <button class="lottery-tab-button" onclick="openLotteryTab(event,'lotteryDataTab')">👤 بيانات المشترك</button>
      </div>

      <div id="lotteryShareTab" class="lottery-tab-content active">
        <div class="lottery-post-box">
          <div class="lottery-post-title">📋 نص المشاركة في السحب</div>
          <div class="lottery-post-description">انسخ النص التالي كما هو، ثم شاركه في 3 مشاركات مختلفة.</div>
          <textarea id="lotteryShareText" class="lottery-share-text" readonly>🏠 ليش تجيب فني وتخجل منه بمعاينته وتبلش تنفيذ معه، وإنت فقط كنت بدك تعرف شو التكلفة أو شو بيتك بده مواد؟

مع ديكور غو نحنا منجي لعندك ونعمل المعاينة مجاناً، وما في أي التزام عليك بالتنفيذ معنا.

أنت تعرف احتياجات بيتك وتأخذ قرارك براحتك.

🔹 عاين… احسب… وبعدها قرر.

ديكور غو مو تطبيق بيربط الفني بالعميل.
نحنا مسؤولين عن العمل من بدايته حتى آخر مرحلة من التشطيب.

وكمان السوق كله صار بين إيديك 📱
تصفح المواد، احسب تكلفتها واعمل فاتورتك بنفسك.

📲 حمل تطبيق ديكور غو مباشرة من الرابط.
🌐 جرب منصتنا.
📱 وتابع قناتنا على تيليجرام.

ديكور غو — قبل ما تدفع احسبها صح.

🔗 التحميل المباشر:
https://apk.e-droid.net/apk/app4030820-alhd2n.apk?v=4

🌐 منصة ديكور غو:
https://yyalmaz-prog.github.io/Decor-Go/index.html

📲 قناة تيليجرام:
https://t.me/DecorGoagha</textarea>
          <button class="lottery-copy" onclick="copyLotteryText()">📋 نسخ النص كاملًا</button>
          <div class="lottery-copy-status" id="lotteryCopyStatus"></div>
        </div>
      </div>

      <div id="lotteryInstructionsTab" class="lottery-tab-content">
        <div class="lottery-instructions">
          <div class="lottery-section-title">🎯 طريقة المشاركة في السحب</div>
          شارك نص المسابقة في:
          <strong>3 مشاركات مختلفة</strong>
          على مواقع التواصل الاجتماعي.

          <div class="lottery-social">
            <div class="lottery-social-item">🔵 Facebook</div>
            <div class="lottery-social-item">📸 Instagram</div>
            <div class="lottery-social-item">🟢 WhatsApp</div>
          </div>

          <div class="lottery-rules">
            ✅ يمكنك الجمع بين المنصات كما تريد.
            <br>
            مثال: مشاركة على Facebook + مشاركة على Instagram + مشاركة على WhatsApp.
            <br><br>
            ✅ ويمكنك أيضًا المشاركة أكثر من مرة على نفس المنصة، بشرط أن تكون المشاركات في أماكن مختلفة.
            <br><br>
            📸 بعد إتمام 3 مشاركات، التقط لقطة شاشة لكل مشاركة وارفع اللقطات الثلاث في تبويب لقطات الشاشة.
          </div>
        </div>
      </div>

      <div id="lotteryPhotosTab" class="lottery-tab-content">

        <div class="lottery-shot">
          <div class="lottery-shot-title">📸 المشاركة الأولى</div>
          <div class="lottery-shot-description">ضع هنا لقطة الشاشة الخاصة بالمشاركة الأولى.</div>
          <label class="lottery-file-label" for="lotteryScreenshot1">📷 اختيار لقطة الشاشة الأولى</label>
          <input class="lottery-file-input" type="file" id="lotteryScreenshot1" accept="image/*" onchange="previewLotteryImage(this,1)">
          <div class="lottery-preview" id="lotteryPreview1"></div>
          <div class="lottery-photo-status" id="lotteryStatus1">لم يتم اختيار صورة</div>
        </div>

        <div class="lottery-shot">
          <div class="lottery-shot-title">📸 المشاركة الثانية</div>
          <div class="lottery-shot-description">ضع هنا لقطة الشاشة الخاصة بالمشاركة الثانية.</div>
          <label class="lottery-file-label" for="lotteryScreenshot2">📷 اختيار لقطة الشاشة الثانية</label>
          <input class="lottery-file-input" type="file" id="lotteryScreenshot2" accept="image/*" onchange="previewLotteryImage(this,2)">
          <div class="lottery-preview" id="lotteryPreview2"></div>
          <div class="lottery-photo-status" id="lotteryStatus2">لم يتم اختيار صورة</div>
        </div>

        <div class="lottery-shot">
          <div class="lottery-shot-title">📸 المشاركة الثالثة</div>
          <div class="lottery-shot-description">ضع هنا لقطة الشاشة الخاصة بالمشاركة الثالثة.</div>
          <label class="lottery-file-label" for="lotteryScreenshot3">📷 اختيار لقطة الشاشة الثالثة</label>
          <input class="lottery-file-input" type="file" id="lotteryScreenshot3" accept="image/*" onchange="previewLotteryImage(this,3)">
          <div class="lottery-preview" id="lotteryPreview3"></div>
          <div class="lottery-photo-status" id="lotteryStatus3">لم يتم اختيار صورة</div>
        </div>
      </div>

      <div id="lotteryDataTab" class="lottery-tab-content">
        <div class="lottery-data">
          <div class="lottery-data-title">👤 بيانات المشترك</div>
          <input type="text" id="lotteryName" placeholder="الاسم الكامل">
          <input type="tel" id="lotteryPhone" placeholder="رقم الهاتف">
          <button class="lottery-submit" id="lotterySubmitButton" onclick="sendLotteryWhatsApp()" disabled>
            🟢 إرسال الاشتراك عبر واتساب
          </button>
          <div class="lottery-note">
            يجب اختيار لقطات الشاشة الثلاث وإدخال الاسم ورقم الهاتف.
            <br>
            بعد الضغط على زر الإرسال، سيفتح واتساب برسالة الاشتراك.
            <br>
            <strong>لن يتم إرسال الصور إلى واتساب. سيتم إرسال المعلومات فقط.</strong>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- =====================================
     دعوات الأصدقاء
===================================== -->
<section class="page" id="friends">

  <div class="friend-invite-container">

    <div class="friend-invite-header">
      <div class="friend-invite-icon">👥</div>
      <h2>دعوات الأصدقاء</h2>
      <p class="friend-invite-welcome">
        شارك <strong>ديكور غو</strong> مع أصدقائك، وأخبرنا إذا وصلت إلينا
        عن طريق أحد أصدقائك، لتدخل السحب وتزيد فرصك في الربح 🎁
      </p>
    </div>

    <div class="invite-question-box">
      <h3>شو بدك تعمل؟</h3>
      <div class="invite-choice">
        <label>
          <input type="radio" name="inviteStatus" value="no" onchange="showInviteForm('no')">
          <span>📲 أريد دعوة صديق</span>
        </label>
        <label>
          <input type="radio" name="inviteStatus" value="yes" onchange="showInviteForm('yes')">
          <span>👤 نعم، تمت دعوتي عن طريق صديق</span>
        </label>
      </div>
    </div>

    <div id="invited-by-friend" class="invite-section" style="display:none">
      <div class="friend-section-icon">👤</div>
      <h3>تمت دعوتك عن طريق صديق</h3>
      <p>اكتب اسم ورقم هاتف الشخص الذي دعاك، حتى نتمكن من تسجيل الدعوة وتنظيمها.</p>
      <input type="text" id="inviterName" placeholder="اسم الشخص الذي دعاك">
      <input type="tel" id="inviterPhone" placeholder="رقم هاتف الشخص الذي دعاك">
      <button class="friend-action-btn" onclick="sendInvitedByFriend()">📲 إرسال المعلومات عبر واتساب</button>
    </div>

    <div id="invite-friend" class="invite-section" style="display:none">
      <div class="friend-section-icon">📲</div>
      <h3>ادعُ صديقًا إلى ديكور غو</h3>
      <p>شارك ديكور غو مع أصدقائك وساعدهم على الاستفادة من خدماتنا.</p>
      <button class="friend-action-btn" onclick="shareFriendInvitation()">📲 إرسال الدعوة عبر واتساب</button>
      <button class="friend-action-btn friend-copy-btn" onclick="copyFriendInvitation()">📋 نسخ الدعوة</button>
      <div class="share-hint">
        يمكنك إرسالها مباشرة عبر واتساب، أو نسخها وإرسالها عبر Messenger أو Telegram أو أي تطبيق تواصل آخر.
      </div>
    </div>

  </div>
</section>

<!-- التواصل -->
<section class="page" id="contact">
  <h2 class="section-title">تواصل معنا</h2>
  <div class="contact-card">
    <h3>ديكور غو DECOR GO</h3>
    <p>منصة خدمات الإكساء والديكور</p>
    <p>دمشق وريف دمشق</p>
    <p><strong>واتساب:</strong> 0998574957</p>
    <a href="https://wa.me/963998574957" target="_blank" rel="noopener">
      <button class="whatsapp-btn">تواصل معنا عبر واتساب</button>
    </a>
    <p><strong>البريد الإلكتروني:</strong> yyalmaz@gmail.com</p>
    <p><strong>قناتنا على تيليغرام:</strong> ديكور غو Decor Go</p>
    <a href="https://t.me/DecorGoagha" target="_blank" rel="noopener">
      <button class="gold-btn">قناة ديكور غو على تيليغرام</button>
    </a>
  </div>
</section>

</main>

<footer>
  <strong>DECOR GO - ديكور غو</strong>
  <br>
  كل احتياجات مشروعك بمكان واحد
  <br>
  © 2026 جميع الحقوق محفوظة
</footer>

<script>
const exchangeRate = 150;
const whatsappNumber = "963998574957";

const photos = {
  wood:"https://d3usa7hclic8la.cloudfront.net/Y60DC4O91/conversions/VC1001-L32-size_500_500.webp",
  marble:"https://meccafoam.com/wp-content/uploads/2022/02/888-8.jpeg",
  roll:"https://image.made-in-china.com/229f0j00RtWUGdlEmiqQ/pvcwallpanel2-mp4.webp",
  adhesive:"https://webshopdhz.kerkstoel-bouwmaterialen.be/domain/Bevestigung3.jpg",
  accessories:"https://www.stavago.cz/user/categories/orig/a34.png",
  ceiling:"https://media.adeo.com/mkp/81b25aaad6954addb48fc7b75fa90e38/media.jpg?width=640",
  gypsum:"https://www.insulationuk.co.uk/cdn/shop/files/insulation-uk-standard-plasterboard-wallboard-square-edge-2-4m-x-1-2m-x-12-5mm-bm011141-drywall-1172606480.webp?crop=center&height=1200&v=1749563175&width=1200"
};

const materials = [
  {name:"بديل الخشب 16سم مضلع",price:5,unit:"قطعة",category:"wood"},
  {name:"بديل الخشب 16سم مضلع نوعية جيدة",price:5.5,unit:"قطعة",category:"wood"},
  {name:"بديل الخشب 16سم الصم",price:4.5,unit:"قطعة",category:"wood"},
  {name:"بديل الخشب 30سم",price:6.25,unit:"قطعة",category:"wood"},
  {name:"بديل الخشب 20سم السعودي",price:7,unit:"قطعة",category:"wood"},
  {name:"زوايا بديل الخشب نفس اللون",price:3,unit:"قطعة",category:"accessories"},
  {name:"بديل الرخام نقشة عادية",price:16,unit:"قطعة",category:"marble"},
  {name:"بديل الرخام المذهب",price:19,unit:"قطعة",category:"marble"},
  {name:"بديل الرخام نقشة عادية بسماكة",price:19,unit:"قطعة",category:"marble"},
  {name:"بديل الرخام المذهب بسماكة",price:22,unit:"قطعة",category:"marble"},
  {name:"رول بديل الرخام",price:10,unit:"قطعة",category:"roll"},
  {name:"لاصق سندويش",price:4.5,unit:"قطعة",category:"adhesive"},
  {name:"لاصق ذهبي دبل فيس عرض 2سم",price:3.5,unit:"قطعة",category:"adhesive"},
  {name:"اكسسوارات يو + ال + اتش",price:3,unit:"قطعة",category:"accessories"},
  {name:"بديل الشيبورد",price:23,unit:"قطعة",category:"wood"},
  {name:"فلين بحرات 70 سم",price:4,unit:"قطعة",category:"ceiling"},
  {name:"فلين بحرات 50 سم",price:3,unit:"قطعة",category:"ceiling"},
  {name:"كورنيش",price:3,unit:"قطعة",category:"ceiling"},
  {name:"فلين اسقف",price:3,unit:"م²",category:"ceiling"},
  {name:"شرائح سقف 6م",price:5.5,unit:"م²",category:"ceiling"},
  {name:"بلاط سقف بلاستيك 60×60",price:4,unit:"م²",category:"ceiling"},
  {name:"لوح جبس بورد",price:4.5,unit:"لوح",category:"gypsum"},
  {name:"زاوية حديد",price:0.60,unit:"قطعة",category:"gypsum"},
  {name:"شنل",price:0.9,unit:"قطعة",category:"gypsum"},
  {name:"اوميغا",price:1.2,unit:"قطعة",category:"gypsum"},
  {name:"براغي اسود",price:3.5,unit:"علبة",category:"gypsum"},
  {name:"براغي باطون",price:4,unit:"علبة",category:"gypsum"},
  {name:"براغي ريشة طبة",price:3.75,unit:"علبة",category:"gypsum"}
];

const categoryList = [
  {id:"all",name:"كل المواد"},
  {id:"wood",name:"بديل الخشب"},
  {id:"marble",name:"بديل الرخام"},
  {id:"roll",name:"الرولات"},
  {id:"adhesive",name:"اللواصق"},
  {id:"accessories",name:"الإكسسوارات"},
  {id:"ceiling",name:"الأسقف"},
  {id:"gypsum",name:"الجبس بورد"}
];

let selectedCategory = "all";
let cart = [];

function showPage(pageId){
  document.querySelectorAll(".page").forEach(page=>page.classList.remove("active"));
  const target=document.getElementById(pageId);
  if(target) target.classList.add("active");

  document.querySelectorAll("#mainNav button").forEach(button=>{
    button.classList.toggle("active",button.dataset.page===pageId);
  });
  window.scrollTo({top:0,behavior:"smooth"});
}

document.querySelectorAll("#mainNav button").forEach(button=>{
  button.addEventListener("click",()=>showPage(button.dataset.page));
});

function formatMoney(value){
  const converted=value*exchangeRate;
  return converted.toLocaleString("en-US",{maximumFractionDigits:0})+" ل.س";
}

function getPhoto(category){return photos[category]||photos.wood}

function renderCategories(){
  const container=document.getElementById("categories");
  container.innerHTML="";
  categoryList.forEach(category=>{
    const button=document.createElement("button");
    button.textContent=category.name;
    button.className=selectedCategory===category.id?"active":"";
    button.onclick=()=>{
      selectedCategory=category.id;
      renderCategories();
      renderProducts();
    };
    container.appendChild(button);
  });
}

function renderProducts(){
  const container=document.getElementById("products");
  container.innerHTML="";
  const filtered=materials.map((item,index)=>({...item,index}))
    .filter(item=>selectedCategory==="all"||item.category===selectedCategory);

  filtered.forEach(item=>{
    const card=document.createElement("article");
    card.className="product";
    const image=document.createElement("img");
    image.src=getPhoto(item.category);
    image.alt=item.name;
    image.loading="lazy";

    const info=document.createElement("div");
    info.className="product-info";
    const title=document.createElement("h3");
    title.textContent=item.name;
    const price=document.createElement("div");
    price.className="price";
    price.textContent=formatMoney(item.price);
    const unit=document.createElement("div");
    unit.className="unit";
    unit.textContent="الوحدة: "+item.unit;
    const addButton=document.createElement("button");
    addButton.className="gold-btn";
    addButton.textContent="أضف إلى الفاتورة";
    addButton.onclick=()=>addToCart(item.index);

    info.append(title,price,unit,addButton);
    card.append(image,info);
    container.appendChild(card);
  });
}

function addToCart(index){
  const found=cart.find(item=>item.index===index);
  if(found) found.quantity++;
  else cart.push({index,quantity:1});
  renderCart();
}

function changeQuantity(index,amount){
  const item=cart.find(row=>row.index===index);
  if(!item)return;
  item.quantity+=amount;
  if(item.quantity<=0)cart=cart.filter(row=>row.index!==index);
  renderCart();
}

function removeFromCart(index){
  cart=cart.filter(item=>item.index!==index);
  renderCart();
}

function renderCart(){
  const area=document.getElementById("cartArea");
  if(cart.length===0){area.innerHTML="";return}
  let total=0;

  const rows=cart.map(item=>{
    const material=materials[item.index];
    const subtotal=material.price*item.quantity*exchangeRate;
    total+=subtotal;
    return `
      <div class="cart-row">
        <div>
          <strong>${material.name}</strong><br>
          <span>${formatMoney(material.price)} × ${item.quantity}</span>
        </div>
        <div class="quantity-controls">
          <button onclick="changeQuantity(${item.index},1)">+</button>
          <strong>${item.quantity}</strong>
          <button onclick="changeQuantity(${item.index},-1)">−</button>
          <button class="remove" onclick="removeFromCart(${item.index})">×</button>
        </div>
        <strong>${subtotal.toLocaleString("en-US")} ل.س</strong>
      </div>`;
  }).join("");

  area.innerHTML=`
    <div class="cart">
      <h2>فاتورة مشتريات ديكور غو</h2>
      ${rows}
      <div class="total">الإجمالي: ${total.toLocaleString("en-US")} ل.س</div>
      <div class="customer-fields">
        <input id="customerName" placeholder="اسم العميل" required>
        <input id="customerPhone" type="tel" placeholder="رقم هاتف العميل" required>
      </div>
      <button class="whatsapp-btn" style="width:100%;margin-top:15px" onclick="sendInvoice()">إرسال الفاتورة عبر واتساب</button>
    </div>`;
}

function sendInvoice(){
  if(cart.length===0){alert("الفاتورة فارغة.");return}
  const name=document.getElementById("customerName").value.trim();
  const phone=document.getElementById("customerPhone").value.trim();
  if(!name||!phone){alert("يرجى إدخال اسم العميل ورقم الهاتف.");return}

  let total=0;
  let message="*فاتورة مشتريات - ديكور غو*\n------------------------\n";
  message+="اسم العميل: "+name+"\nرقم الهاتف: "+phone+"\n------------------------\n";

  cart.forEach(item=>{
    const material=materials[item.index];
    const subtotal=material.price*item.quantity*exchangeRate;
    total+=subtotal;
    message+=material.name+" × "+item.quantity+" = "+subtotal.toLocaleString("en-US")+" ل.س\n";
  });

  message+="------------------------\nالإجمالي: "+total.toLocaleString("en-US")+" ل.س";
  window.open("https://wa.me/"+whatsappNumber+"?text="+encodeURIComponent(message),"_blank");
}

function sendInspection(event){
  event.preventDefault();
  const name=document.getElementById("inspectionName").value.trim();
  const city=document.getElementById("inspectionCity").value;
  const area=document.getElementById("inspectionArea").value;
  const notes=document.getElementById("inspectionNotes").value.trim();
  if(!name||!city||!area){alert("يرجى تعبئة الحقول المطلوبة.");return}

  const message=`*طلب معاينة مجانية - ديكور غو*
الاسم أو اللقب: ${name}
المحافظة: ${city}
المنطقة: ${area}
الملاحظات: ${notes||"لا يوجد"}`;
  window.open("https://wa.me/"+whatsappNumber+"?text="+encodeURIComponent(message),"_blank");
}

function sendMembership(event){
  event.preventDefault();
  const name=document.getElementById("memberName").value.trim();
  const phone=document.getElementById("memberPhone").value.trim();
  const job=document.getElementById("memberJob").value;
  const area=document.getElementById("memberArea").value.trim();
  const notes=document.getElementById("memberNotes").value.trim();
  if(!name||!phone||!job||!area){alert("يرجى تعبئة جميع الحقول المطلوبة.");return}

  const message=`*طلب انضمام إلى فريق ديكور غو*
الاسم الكامل: ${name}
رقم الهاتف: ${phone}
الصفة المهنية: ${job}
المنطقة: ${area}
ملاحظات إضافية: ${notes||"لا يوجد"}`;
  window.open("https://wa.me/"+whatsappNumber+"?text="+encodeURIComponent(message),"_blank");
}

const areas={
  "دمشق":["المزة","ركن الدين","أبو رمانة","المالكي","الميدان","القصاع","باب توما","القصور","البرامكة","كفرسوسة","المهاجرين","مشروع دمر","العدوي","القنوات","الشعلان","الحميدية","الزاهرة","التضامن","جوبر","القابون"],
  "ريف دمشق":["جرمانا","صحنايا","أشرفية صحنايا","داريا","معضمية الشام","قدسيا","ضاحية قدسيا","الهامة","قدسيا البلد","التل","حرستا","دوما","عربين","زملكا","سقبا","حمورية","جديدة عرطوز","قطنا","الكسوة","النبك","يبرود"]
};

function updateAreas(cityId,areaId){
  const city=document.getElementById(cityId).value;
  const areaSelect=document.getElementById(areaId);
  areaSelect.innerHTML='<option value="">اختر المنطقة</option>';
  (areas[city]||[]).forEach(area=>{
    const option=document.createElement("option");
    option.value=area;
    option.textContent=area;
    areaSelect.appendChild(option);
  });
}

function calculateMaterials(){
  const width=Number(document.getElementById("wallLength").value);
  const height=Number(document.getElementById("wallHeight").value);
  const materialWidth=Number(document.getElementById("calcMaterial").value);
  const result=document.getElementById("calcResult");
  if(!width||!height||width<=0||height<=0){alert("يرجى إدخال طول وارتفاع صحيحين.");return}
  const wallArea=width*height;
  const pieceWidth=materialWidth/100;
  const pieces=Math.ceil(width/pieceWidth);
  result.style.display="block";
  result.innerHTML="<strong>نتيجة الحساب التقديري</strong><br>"+
    "مساحة الجدار: "+wallArea.toFixed(2)+" م²<br>"+
    "عرض المادة: "+materialWidth+" سم<br>"+
    "عدد القطع التقريبي: "+pieces+" قطعة";
}

/* =====================================
   وظائف السحب
===================================== */
function openLotteryForm(){
  document.getElementById("lotteryBox").style.display="block";
  document.getElementById("lotteryEnterButton").style.display="none";
}

function openLotteryTab(event,tabId){
  document.querySelectorAll(".lottery-tab-content").forEach(tab=>tab.classList.remove("active"));
  document.querySelectorAll(".lottery-tab-button").forEach(button=>button.classList.remove("active"));
  document.getElementById(tabId).classList.add("active");
  event.currentTarget.classList.add("active");
}

function copyLotteryText(){
  const text=document.getElementById("lotteryShareText").value;
  copyText(text,"lotteryCopyStatus","✅ تم نسخ النص كاملًا، يمكنك الآن لصقه ومشاركته.");
}

let lotteryScreenshots=[null,null,null];

function previewLotteryImage(input,number){
  const file=input.files&&input.files[0];
  if(!file)return;

  if(!file.type.startsWith("image/")){
    alert("يرجى اختيار ملف صورة.");
    input.value="";
    return;
  }

  lotteryScreenshots[number-1]=file;
  const reader=new FileReader();

  reader.onload=function(e){
    const preview=document.getElementById("lotteryPreview"+number);
    preview.innerHTML="";
    const img=document.createElement("img");
    img.src=e.target.result;
    img.alt="لقطة المشاركة "+number;
    preview.appendChild(img);
  };

  reader.readAsDataURL(file);
  const status=document.getElementById("lotteryStatus"+number);
  status.textContent="✓ تم اختيار لقطة الشاشة";
  status.style.color="#28a745";
  checkLotteryForm();
}

document.getElementById("lotteryName").addEventListener("input",checkLotteryForm);
document.getElementById("lotteryPhone").addEventListener("input",checkLotteryForm);

function checkLotteryForm(){
  const name=document.getElementById("lotteryName").value.trim();
  const phone=document.getElementById("lotteryPhone").value.trim();
  const allPhotos=lotteryScreenshots.every(Boolean);
  document.getElementById("lotterySubmitButton").disabled=!(allPhotos&&name&&phone);
}

function sendLotteryWhatsApp(){
  const name=document.getElementById("lotteryName").value.trim();
  const phone=document.getElementById("lotteryPhone").value.trim();

  if(!lotteryScreenshots.every(Boolean)){
    alert("يرجى اختيار لقطات الشاشة الثلاث.");
    return;
  }
  if(!name){alert("يرجى إدخال الاسم الكامل.");return}
  if(!phone){alert("يرجى إدخال رقم الهاتف.");return}

  const message=`🎁 اشتراك جديد في السحب

🏆 مسابقة شهرية
👑 عدد الرابحين: 3

🎁 الجائزة:
مبلغ مادي أو ديكور شاشة أو جائزة أخرى

👤 الاسم:
${name}

📱 رقم الهاتف:
${phone}

📸 حالة المشاركة:
تم اختيار لقطات الشاشة الثلاث داخل المنصة.

✅ بانتظار مراجعة الاشتراك

⚠️ الصور محفوظة لدى المشترك داخل المتصفح ولن يتم إرسالها عبر هذه الرسالة.`;

  window.open("https://wa.me/"+whatsappNumber+"?text="+encodeURIComponent(message),"_blank");
}

/* =====================================
   وظائف دعوات الأصدقاء
===================================== */
function showInviteForm(type){
  document.getElementById("invited-by-friend").style.display="none";
  document.getElementById("invite-friend").style.display="none";

  if(type==="yes"){
    document.getElementById("invited-by-friend").style.display="block";
  }else if(type==="no"){
    document.getElementById("invite-friend").style.display="block";
  }
}

function getFriendInvitationMessage(){
  return `🎁 جوائز نقدية، إكساء منزلك مجانًا وخصومات على خدماتنا قد تكون من نصيبك من خلال دعوة أصدقائك.

🏠 إذا كنت مهتمًا بالديكور والإكساء، حابب عرّفك على «ديكور غو».

✨ مع ديكور غو فيك:

📐 تخطط وتحسب تكلفة مشروعك
🛍️ تتصفح خدمات ومواد الديكور
👷 تطلب معاينة مجانية
📱 وتتابع كل شيء من موبايلك

📲 حمّل تطبيق ديكور غو:
https://apk.e-droid.net/apk/app4030820-alhd2n.apk?v=4

🌐 منصة ديكور غو:
https://yyalmaz-prog.github.io/Decor-Go/

📢 تابعنا على تيليجرام:
https://t.me/DecorGoagha

🎁 وإذا وصلت إلى ديكور غو عن طريقي،
ادخل إلى تبويبة «دعوات الأصدقاء»
واختر:

«نعم، تمت دعوتي عن طريق صديق»

ثم اكتب اسمي ورقم هاتفي،
لتدخل السحب وتزيد فرصك في الربح.

❤️ أهلاً وسهلاً فيك مع ديكور غو`;
}

function shareFriendInvitation(){
  const message=getFriendInvitationMessage();
  window.open("https://wa.me/?text="+encodeURIComponent(message),"_blank");
}

function copyFriendInvitation(){
  copyText(
    getFriendInvitationMessage(),
    null,
    "✅ تم نسخ الدعوة بنجاح! يمكنك الآن لصقها وإرسالها إلى أصدقائك."
  );
}

function sendInvitedByFriend(){
  const name=document.getElementById("inviterName").value.trim();
  const phone=document.getElementById("inviterPhone").value.trim();

  if(!name){alert("يرجى كتابة اسم الشخص الذي دعاك.");return}
  if(!phone){alert("يرجى كتابة رقم هاتف الشخص الذي دعاك.");return}

  const message=`👥 دعوات الأصدقاء - DECOR GO

تمت دعوتي عن طريق صديق.

👤 اسم الشخص الذي دعاني:
${name}

📱 رقم هاتف الشخص الذي دعاني:
${phone}`;

  window.open("https://wa.me/"+whatsappNumber+"?text="+encodeURIComponent(message),"_blank");
}

/* أداة نسخ مشتركة */
function copyText(text,statusId,successMessage){
  function showSuccess(){
    if(statusId){
      document.getElementById(statusId).textContent=successMessage;
    }else{
      alert(successMessage);
    }
  }

  function fallback(){
    const textarea=document.createElement("textarea");
    textarea.value=text;
    textarea.style.position="fixed";
    textarea.style.left="-9999px";
    document.body.appendChild(textarea);
    textarea.focus();
    textarea.select();

    try{
      const copied=document.execCommand("copy");
      if(copied)showSuccess();
      else alert("تعذر النسخ تلقائياً. يرجى تحديد النص ونسخه.");
    }catch(error){
      alert("تعذر النسخ تلقائياً. يرجى المحاولة مرة أخرى.");
    }
    document.body.removeChild(textarea);
  }

  if(navigator.clipboard&&window.isSecureContext){
    navigator.clipboard.writeText(text).then(showSuccess).catch(fallback);
  }else{
    fallback();
  }
}

renderCategories();
renderProducts();
renderCart();
</script>

</body>
</html>
