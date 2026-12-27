!doctype html>
<html lang="en">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<title>Saqib Online Store</title>
<style>
:root{--ink:#18212f;--muted:#667085;--brand:#145b49;--brand2:#e7f4ef;--line:#e7eaf0;--bg:#f7f8fa;--white:#fff}*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.5 system-ui,-apple-system,Segoe UI,Arial,sans-serif}.top{background:#103f35;color:#fff;text-align:center;padding:8px 12px;font-size:13px}.wrap{max-width:1100px;margin:auto;padding:0 18px}.nav{display:flex;align-items:center;justify-content:space-between;gap:12px;padding:18px 0}.logo{font-size:21px;font-weight:800;color:var(--brand)}.navright{display:flex;gap:9px;align-items:center}.btn,button{border:0;border-radius:10px;padding:10px 14px;background:var(--brand);color:white;font-weight:700;cursor:pointer}.btn.light,button.light{background:var(--brand2);color:var(--brand)}.hero{background:linear-gradient(120deg,#e8f5ef,#f6efe2);border-radius:22px;padding:38px 30px;display:grid;grid-template-columns:1.4fr 1fr;gap:18px;align-items:center}.hero h1{font-size:clamp(30px,5vw,48px);line-height:1.1;margin:0 0 12px}.hero p{color:#475467;max-width:520px}.hero-art{font-size:95px;text-align:center}.searchrow{display:flex;gap:10px;margin:25px 0 15px}.searchrow input{flex:1;min-width:0;padding:13px 15px;border:1px solid var(--line);border-radius:11px;font:inherit;background:#fff}.chips{display:flex;gap:8px;flex-wrap:wrap;margin-bottom:20px}.chip{background:#fff;color:var(--ink);border:1px solid var(--line);padding:8px 13px;border-radius:99px}.chip.active{background:var(--brand);color:#fff}.sectionhead{display:flex;align-items:end;justify-content:space-between;margin:24px 0 14px}.sectionhead h2{margin:0;font-size:24px}.muted{color:var(--muted);font-size:13px}.grid{display:grid;grid-template-columns:repeat(3,1fr);gap:15px}.card{background:#fff;border:1px solid var(--line);border-radius:16px;overflow:hidden}.photo{height:145px;display:grid;place-items:center;background:#f1f4f2;font-size:65px}.info{padding:14px}.info h3{margin:0 0 5px;font-size:17px}.price{font-weight:800;color:var(--brand);margin:9px 0}.card button{width:100%}.notice{background:#fff;border:1px solid var(--line);padding:17px;border-radius:14px;margin:24px 0}.footer{margin-top:35px;padding:25px 0;background:#103f35;color:#eaf4f0}.footer a{color:#fff}.empty{padding:30px;text-align:center;color:var(--muted);background:#fff;border-radius:14px}.small{font-size:12px;color:var(--muted)}
@media(max-width:700px){.hero{grid-template-columns:1fr;padding:26px 20px}.hero-art{font-size:65px}.grid{grid-template-columns:repeat(2,1fr)}.nav{align-items:flex-start}.logo{font-size:18px}.navright{flex-wrap:wrap;justify-content:flex-end}.grid .photo{height:115px;font-size:52px}}
@media(max-width:420px){.grid{grid-template-columns:1fr 1fr}.info{padding:10px}.info h3{font-size:15px}.card button{padding:9px 6px;font-size:12px}}
</style>
</head>
<body>
<div class="top" id="topline">Welcome to Saqib Online Store • Easy ordering on WhatsApp</div>
<header class="wrap nav"><div class="logo">🛍️ Saqib Online Store</div><div class="navright"><button class="light" onclick="toggleLang()" id="langbtn">اردو</button><button onclick="showCart()" id="cartbtn">Cart (0)</button></div></header>
<main class="wrap">
<section class="hero"><div><h1 id="heroTitle">Everything you need, in one place.</h1><p id="heroText">Browse our sample collection and place your order directly through WhatsApp. Friendly service, simple shopping.</p><a href="#products"><button id="shopbtn">Shop products</button></a></div><div class="hero-art">🛒📦✨</div></section>
<div class="searchrow"><input id="search" type="search" placeholder="Search products…" oninput="render()"><button onclick="document.getElementById('search').value='';render()" class="light" id="clearbtn">Clear</button></div>
<div class="chips" id="chips"></div>
<div class="sectionhead"><div><h2 id="productTitle">Popular products</h2><div class="muted" id="subTitle">Sample items — replace these with your real products.</div></div></div>
<div class="grid" id="grid"></div>
<div class="notice"><strong id="orderTitle">How to order</strong><p id="orderText" style="margin:6px 0 0">Choose a product and tap “Order on WhatsApp”. Before publishing, add your WhatsApp number in the website code and replace the sample products and prices.</p></div>
</main>
<footer class="footer"><div class="wrap"><strong>Saqib Online Store</strong><p id="footerText">Online shopping made simple.</p><div class="small" style="color:#c8d8d2">© <span id="year"></span> Saqib Online Store. All rights reserved.</div></div></footer>
<script>
// IMPORTANT: Replace 923001234567 with your WhatsApp number including country code, without + or spaces.
const WHATSAPP_NUMBER = '923001234567';
// Edit this sample catalogue: name, Urdu name, category, price (PKR), and emoji.
const products = [
 {name:'Classic T-Shirt',ur:'کلاسک ٹی شرٹ',cat:'Clothes',price:1200,emoji:'👕'},
 {name:'Everyday Sneakers',ur:'روزمرہ کے جوتے',cat:'Shoes',price:2800,emoji:'👟'},
 {name:'Wrist Watch',ur:'کلائی کی گھڑی',cat:'Accessories',price:1900,emoji:'⌚'},
 {name:'Wireless Headphones',ur:'وائرلیس ہیڈفون',cat:'Electronics',price:2200,emoji:'🎧'},
 {name:'Travel Backpack',ur:'سفر کا بیگ',cat:'Bags',price:1600,emoji:'🎒'},
 {name:'Water Bottle',ur:'پانی کی بوتل',cat:'Home',price:650,emoji:'🧴'}
];
let urdu=false, category='All', cart=[];
const labels={en:{all:'All',Clothes:'Clothes',Shoes:'Shoes',Accessories:'Accessories',Electronics:'Electronics',Bags:'Bags',Home:'Home',order:'Order on WhatsApp',add:'Add to cart',empty:'No products found.',cart:'Cart',checkout:'Send order on WhatsApp',remove:'Remove',total:'Total',top:'Welcome to Saqib Online Store • Easy ordering on WhatsApp',hero:'Everything you need, in one place.',desc:'Browse our sample collection and place your order directly through WhatsApp. Friendly service, simple shopping.',popular:'Popular products',sub:'Sample items — replace these with your real products.',how:'How to order',howtext:'Choose a product and tap “Order on WhatsApp”. Before publishing, add your WhatsApp number in the website code and replace the sample products and prices.',foot:'Online shopping made simple.',search:'Search products…'},ur:{all:'تمام',Clothes:'کپڑے',Shoes:'جوتے',Accessories:'لوازمات',Electronics:'الیکٹرانکس',Bags:'بیگز',Home:'گھر کی اشیاء',order:'واٹس ایپ پر آرڈر',add:'کارٹ میں شامل کریں',empty:'کوئی چیز نہیں ملی۔',cart:'کارٹ',checkout:'واٹس ایپ پر آرڈر بھیجیں',remove:'ہٹائیں',total:'کل رقم',top:'ثاقب آن لائن اسٹور میں خوش آمدید • واٹس ایپ پر آسان آرڈر',hero:'آپ کی ضرورت کی ہر چیز، ایک جگہ۔',desc:'ہماری مصنوعات دیکھیں اور واٹس ایپ کے ذریعے آرڈر کریں۔',popular:'مشہور مصنوعات',sub:'یہ نمونہ مصنوعات ہیں؛ اپنی اصل مصنوعات شامل کریں۔',how:'آرڈر کیسے کریں؟',howtext:'پروڈکٹ منتخب کریں اور واٹس ایپ پر آرڈر دبائیں۔ ویب سائٹ شائع کرنے سے پہلے کوڈ میں اپنا واٹس ایپ نمبر اور اصل مصنوعات شامل کریں۔',foot:'آن لائن خریداری اب آسان۔',search:'پروڈکٹ تلاش کریں…'}};
function t(k){return labels[urdu?'ur':'en'][k]||k}
function render(){document.documentElement.lang=urdu?'ur':'en';document.getElementById('topline').textContent=t('top');document.getElementById('heroTitle').textContent=t('hero');document.getElementById('heroText').textContent=t('desc');document.getElementById('shopbtn').textContent=urdu?'خریداری شروع کریں':'Shop products';document.getElementById('productTitle').textContent=t('popular');document.getElementById('subTitle').textContent=t('sub');document.getElementById('orderTitle').textContent=t('how');document.getElementById('orderText').textContent=t('howtext');document.getElementById('footerText').textContent=t('foot');document.getElementById('search').placeholder=t('search');document.getElementById('langbtn').textContent=urdu?'English':'اردو';document.getElementById('cartbtn').textContent=t('cart')+' ('+cart.length+')';
const cats=['All',...new Set(products.map(p=>p.cat))];document.getElementById('chips').innerHTML=cats.map(c=>`<button class="chip ${category===c?'active':''}" onclick="category='${c}';render()">${c==='All'?t('all'):t(c)}</button>`).join('');
const q=document.getElementById('search').value.toLowerCase();const list=products.map((p,i)=>({...p,i})).filter(p=>(category==='All'||p.cat===category)&&(p.name.toLowerCase().includes(q)||p.ur.includes(q)||p.cat.toLowerCase().includes(q)));
document.getElementById('grid').innerHTML=list.length?list.map(p=>`<article class="card"><div class="photo">${p.emoji}</div><div class="info"><h3>${urdu?p.ur:p.name}</h3><div class="small">${t(p.cat)}</div><div class="price">Rs. ${p.price.toLocaleString('en-PK')}</div><button onclick="addCart(${p.i})">${t('add')}</button><button class="light" style="margin-top:7px" onclick="orderOne(${p.i})">${t('order')}</button></div></article>`).join(''):`<div class="empty" style="grid-column:1/-1">${t('empty')}</div>`;
}
function toggleLang(){urdu=!urdu;render()}
function addCart(i){cart.push(i);render();}
function orderOne(i){sendWhatsApp([i]);}
function showCart(){if(!cart.length){alert(urdu?'آپ کا کارٹ خالی ہے۔':'Your cart is empty.');return;}let text=(urdu?'میرا آرڈر:':'My order:')+'\n'+cart.map(i=>products[i].name+' - Rs. '+products[i].price).join('\n')+'\n'+(urdu?'کل: ':'Total: ')+'Rs. '+cart.reduce((s,i)=>s+products[i].price,0);if(confirm(text+'\n\n'+(urdu?'واٹس ایپ کھولیں؟':'Open WhatsApp?'))){sendWhatsApp(cart)}}
function sendWhatsApp(items){const msg='Assalam-o-Alaikum, I want to order from Saqib Online Store:\n'+items.map(i=>products[i].name+' - Rs. '+products[i].price).join('\n')+'\nTotal: Rs. '+items.reduce((s,i)=>s+products[i].price,0);if(WHATSAPP_NUMBER==='923294928955'){alert('Please replace the demo WhatsApp number in the code before taking orders.');return;}window.open('https://wa.me/'+WHATSAPP_NUMBER+'?text='+encodeURIComponent(msg),'_blank')}
document.getElementById('year').textContent=new Date().getFullYear();render();
</script>
</body></html>
