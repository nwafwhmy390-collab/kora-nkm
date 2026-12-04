# kora-nkm

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#090909">
<title>كورهNKM | أخبار كرة القدم</title>
<style>
*{box-sizing:border-box}
:root{--red:#ed252e;--bg:#090909;--panel:#151515;--muted:#999}
body{margin:0;background:var(--bg);color:white;font-family:Arial,Tahoma,sans-serif}
button,input{font:inherit}
button{cursor:pointer}
header{background:#111;border-bottom:2px solid var(--red);padding:15px 5%;display:flex;align-items:center;justify-content:space-between;gap:15px;flex-wrap:wrap;position:sticky;top:0;z-index:5}
.logo{font-size:27px;font-weight:900;color:white}
.logo span{color:var(--red)}
nav{display:flex;gap:8px;flex-wrap:wrap}
nav button,.action{border:0;background:#242424;color:white;padding:10px 13px;border-radius:8px}
nav button.active,nav button:hover,.action{background:var(--red)}
main{max-width:1150px;margin:auto;padding:22px 15px}
.hero{background:linear-gradient(120deg,#30090d,#171717 70%);border:1px solid #642026;border-radius:15px;padding:30px 22px;margin-bottom:24px}
.hero h1{font-size:clamp(27px,5vw,43px);margin:0 0 12px}
.hero p{color:#ddd;line-height:1.8}
.section-title{border-right:4px solid var(--red);padding-right:12px;margin:25px 0 16px}
.toolbar{display:flex;gap:10px;flex-wrap:wrap;margin:15px 0}
input{background:#1b1b1b;color:white;border:1px solid #444;border-radius:8px;padding:12px;min-width:0}
#search{flex:1}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(245px,1fr));gap:15px}
.card{background:var(--panel);border:1px solid #292929;border-radius:12px;overflow:hidden}
.card img{width:100%;height:155px;object-fit:cover;background:#222}
.card-content{padding:15px}
.tag{color:#ff6269;font-size:12px}
.card h3{line-height:1.6}
.card p{color:#bbb;line-height:1.7;font-size:14px}
.card button{border:0;border-radius:7px;background:#292929;color:white;padding:9px}
.empty{background:#171717;padding:25px;text-align:center;border-radius:12px;color:#aaa}
.panel{background:var(--panel);padding:17px;border-radius:12px;margin:18px 0}
.match{display:flex;justify-content:space-between;gap:10px;align-items:center;border-bottom:1px solid #333;padding:13px}
.match:last-child{border:0}
footer{text-align:center;color:#888;border-top:1px solid #333;padding:25px;margin-top:40px}
.hidden{display:none!important}
.modal{position:fixed;inset:0;background:#000d;z-index:10;display:grid;place-items:center;padding:15px}
.modal-box{background:#181818;border:1px solid #a22;border-radius:14px;padding:20px;width:min(500px,100%);max-height:90vh;overflow:auto}
.modal-box input,.modal-box textarea,.modal-box select{display:block;width:100%;margin:10px 0}
.modal-box textarea{background:#1b1b1b;color:white;border:1px solid #444;border-radius:8px;padding:12px;min-height:110px}
.close{float:left;background:#333;color:white;border:0;padding:8px;border-radius:7px}
@media(max-width:550px){header{position:static}.logo{font-size:23px}nav{width:100%}nav button{flex:1;font-size:12px;padding:9px 5px}.hero{padding:22px 16px}}
</style>
</head>
<body>

<header>
 <div class="logo">كوره<span>NKM</span></div>
 <nav>
  <button class="active" data-page="home">الرئيسية</button>
  <button data-page="news">الأخبار</button>
  <button data-page="transfers">الانتقالات</button>
  <button data-page="matches">المباريات</button>
  <button data-page="admin">الإدارة</button>
 </nav>
</header>

<main>
<section id="home">
 <div class="hero">
  <h1>عالم كرة القدم بين يديك ⚽</h1>
  <p>كورهNKM — تابع أخبار الأندية والمنتخبات والانتقالات والمباريات في مكان واحد.</p>
  <button class="action" onclick="showPage('news')">اكتشف الأخبار</button>
 </div>
 <h2 class="section-title">أحدث الأخبار</h2>
 <div id="homeNews" class="cards"></div>
</section>

<section id="news" class="hidden">
 <h2 class="section-title">أخبار كرة القدم</h2>
 <div class="toolbar">
  <input id="search" placeholder="ابحث عن خبر أو نادٍ..." oninput="renderNews()">
  <select id="category" onchange="renderNews()">
   <option value="">كل التصنيفات</option>
   <option>السعودية</option><option>العالمية</option>
   <option>الانتقالات</option><option>المنتخبات</option>
  </select>
 </div>
 <div id="newsList" class="cards"></div>
</section>

<section id="transfers" class="hidden">
 <h2 class="section-title">سوق الانتقالات</h2>
 <div id="transferList" class="cards"></div>
</section>

<section id="matches" class="hidden">
 <h2 class="section-title">المباريات</h2>
 <div class="panel">
  <p>لا توجد بيانات مباريات متصلة حالياً.</p>
  <p style="color:#aaa">ستظهر المواعيد والنتائج بعد ربط مصدر بيانات رياضي موثوق.</p>
 </div>
</section>

<section id="admin" class="hidden">
 <h2 class="section-title">إدارة المحتوى</h2>
 <div class="panel">
  <h3>إضافة خبر جديد</h3>
  <input id="title" placeholder="عنوان الخبر">
  <select id="newCategory">
   <option>السعودية</option><option>العالمية</option>
   <option>الانتقالات</option><option>المنتخبات</option>
  </select>
  <textarea id="description" placeholder="اكتب تفاصيل الخبر ومصدره"></textarea>
  <input id="image" placeholder="رابط صورة الخبر (اختياري)">
  <input id="source" placeholder="رابط المصدر الأصلي (اختياري)">
  <button class="action" onclick="addNews()">نشر الخبر على هذا المتصفح</button>
  <p style="color:#aaa;font-size:13px">هذه الإدارة محلية على جهازك فقط، وليست لوحة إدارة عامة.</p>
 </div>
 <div class="panel">
  <h3>إدارة الأخبار المنشورة</h3>
  <div id="manageList"></div>
 </div>
</section>
</main>

<div id="articleModal" class="modal hidden" onclick="if(event.target===this)closeArticle()">
 <div class="modal-box">
  <button class="close" onclick="closeArticle()">إغلاق ✕</button>
  <div id="articleDetails"></div>
 </div>
</div>

<footer>
 <div class="logo">كوره<span>NKM</span></div>
 <p>منصة أخبار كرة القدم</p>
 <p>© 2026 KoraNKM - جميع الحقوق محفوظة</p>
</footer>

<script>
const KEY="koraNkmArticles";
let articles=JSON.parse(localStorage.getItem(KEY)||"[]");

function save(){
 localStorage.setItem(KEY,JSON.stringify(articles));
 renderNews();
 renderTransfers();
 renderManage();
}
function showPage(page){
 document.querySelectorAll("main section").forEach(s=>s.classList.add("hidden"));
 document.getElementById(page).classList.remove("hidden");
 document.querySelectorAll("nav button").forEach(b=>{
  b.classList.toggle("active",b.dataset.page===page);
 });
 window.scrollTo(0,0);
}
document.querySelectorAll("nav button").forEach(b=>{
 b.addEventListener("click",()=>showPage(b.dataset.page));
});
function safe(text){
 return String(text||"").replace(/[&<>"']/g,c=>({
 "&":"&amp;","<":"&lt;",">":"&gt;",'"':"&quot;","'":"&#39;"
 })[c]);
}
function card(a,i){
 return `<article class="card">
 ${a.image?`<img src="${safe(a.image)}" alt="" onerror="this.style.display='none'">`:""}
 <div class="card-content">
 <span class="tag">${safe(a.category)}</span>
 <h3>${safe(a.title)}</h3>
 <p>${safe(a.description)}</p>
 <button onclick="openArticle(${i})">اقرأ الخبر</button>
 ${a.source?` <a href="${safe(a.source)}" target="_blank" rel="noopener" style="color:#ff666d;font-size:13px">المصدر</a>`:""}
 </div></article>`;
}
function renderNews(){
 let q=(document.getElementById("search")?.value||"").toLowerCase();
 let cat=document.getElementById("category")?.value||"";
 let filtered=articles.filter(a=>
 (a.title+" "+a.description).toLowerCase().includes(q)&&(!cat||a.category===cat)
 );
 document.getElementById("newsList").innerHTML=filtered.length?
 filtered.map(a=>card(a,articles.indexOf(a))).join(""):'<div class="empty">لا توجد أخبار مطابقة حالياً.</div>';
 let home=articles.slice(-3).reverse();
 document.getElementById("homeNews").innerHTML=home.length?
 home.map(a=>card(a,articles.indexOf(a))).join(""):'<div class="empty">لا توجد أخبار منشورة بعد. أضف خبراً من لوحة الإدارة.</div>';
}
function renderTransfers(){
 let items=articles.filter(a=>a.category==="الانتقالات").reverse();
 document.getElementById("transferList").innerHTML=items.length?
 items.map(a=>card(a,articles.indexOf(a))).join(""):'<div class="empty">لا توجد أخبار انتقالات منشورة.</div>';
}
function renderManage(){
 document.getElementById("manageList").innerHTML=articles.length?
 articles.map((a,i)=>`<div class="match"><span>${safe(a.title)}</span><button onclick="deleteNews(${i})">حذف</button></div>`).join(""):'<p>لا توجد أخبار لإدارتها.</p>';
}
function addNews(){
 let title=document.getElementById("title").value.trim();
 let description=document.getElementById("description").value.trim();
 if(!title||!description){alert("أدخل عنوان الخبر والتفاصيل");return}
 articles.push({
 title,description,
 category:document.getElementById("newCategory").value,
 image:document.getElementById("image").value.trim(),
 source:document.getElementById("source").value.trim(),
 date:new Date().toISOString()
 });
 save();
 ["title","description","image","source"].forEach(id=>document.getElementById(id).value="");
 alert("تم حفظ الخبر على هذا المتصفح");
}
function deleteNews(i){
 if(confirm("هل تريد حذف هذا الخبر؟")){articles.splice(i,1);save()}
}
function openArticle(i){
 let a=articles[i];
 document.getElementById("articleDetails").innerHTML=
 `<span class="tag">${safe(a.category)}</span><h2>${safe(a.title)}</h2><p style="line-height:2">${safe(a.description)}</p>${a.source?`<a target="_blank" rel="noopener" href="${safe(a.source)}" style="color:#ff666d">فتح المصدر الأصلي</a>`:""}`;
 document.getElementById("articleModal").classList.remove("hidden");
}
function closeArticle(){document.getElementById("articleModal").classList.add("hidden")}
renderNews();renderTransfers();renderManage();
</script>
</body>
</html>
