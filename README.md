<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>สมุดบันทึกริมหน้าต่าง</title>
<link href="https://fonts.googleapis.com/css2?family=Prompt:wght@500;600&family=Sarabun:wght@400;600&display=swap" rel="stylesheet">
<script src="https://cdn.tailwindcss.com/3.4.17"></script>
<style>
:root{--bg:#eef3ee;--ink:#1b2a24;--muted:#54655d;--line:#cdd9d0;--brand:#1f5c4a;--on:#fff}
@media(prefers-color-scheme:dark){:root{--bg:#14201b;--ink:#e8f0ea;--muted:#a5b8ad;--line:#2f4339;--brand:#7fd1b0;--on:#10201a}}
body{background:var(--bg);color:var(--ink);font-family:'Sarabun',system-ui,sans-serif;line-height:1.75}
h1,h2,h3,.logo{font-family:'Prompt',system-ui,sans-serif;line-height:1.3}
.muted{color:var(--muted)}.rule{border-color:var(--line)}
.btn{background:var(--brand);color:var(--on)}
.txt p{font-size:1.125rem;line-height:1.95;margin-bottom:1.4rem}
</style>
</head>
<body>
<header class="max-w-5xl mx-auto px-5 py-6 flex items-center justify-between">
  <a href="#" class="logo text-xl font-semibold">สมุดบันทึกริมหน้าต่าง</a>
  <nav class="flex gap-6"><a href="#" class="hover:underline">หน้าแรก</a><a href="#about" class="hover:underline">เกี่ยวกับ</a></nav>
</header>
<main id="app"></main>
<footer class="max-w-5xl mx-auto px-5 py-10 mt-10 border-t rule muted text-sm">© 2569 สมุดบันทึกริมหน้าต่าง</footer>

<script>
const art=(k,a,b,s)=>`<svg viewBox="0 0 800 500" class="w-full h-full"><defs><linearGradient id="${k}" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="${a}"/><stop offset="1" stop-color="${b}"/></linearGradient></defs><rect width="800" height="500" fill="url(#${k})"/>${s}</svg>`;

const pics={
coffee:art('c1','#f6d9a8','#e8b27a',`<ellipse cx="400" cy="430" rx="190" ry="30" fill="#b9854f"/><path d="M280 230h240v90a120 120 0 0 1-240 0z" fill="#fff7ea"/><path d="M520 255h28a42 42 0 0 1 0 84h-40" fill="none" stroke="#fff7ea" stroke-width="22" stroke-linecap="round"/><ellipse cx="400" cy="230" rx="120" ry="22" fill="#6b3f22"/><path d="M350 190c-24-30 24-50 0-84M410 190c-24-30 24-50 0-84M470 190c-24-30 24-50 0-84" fill="none" stroke="#fff" stroke-width="10" stroke-linecap="round" opacity=".7"/>`),
mountain:art('c2','#bfe3f2','#eaf6ec',`<circle cx="590" cy="130" r="54" fill="#fff3c4"/><polygon points="0,420 220,170 380,360 520,230 800,430 800,500 0,500" fill="#6f9a86"/><polygon points="220,170 180,222 220,208 250,230" fill="#fff" opacity=".9"/><polygon points="0,500 0,430 160,390 340,440 560,395 800,450 800,500" fill="#2f5d4a"/>`),
books:art('c3','#e9e2f3','#f6efe0',`<circle cx="610" cy="130" r="70" fill="#ffe9a8" opacity=".8"/><rect x="150" y="410" width="500" height="26" rx="6" fill="#7a5238"/><rect x="190" y="300" width="70" height="110" rx="4" fill="#1f5c4a"/><rect x="268" y="270" width="60" height="140" rx="4" fill="#f0b429"/><rect x="336" y="320" width="80" height="90" rx="4" fill="#c9503c"/><rect x="430" y="230" width="56" height="180" rx="4" fill="#3b5b8f"/><rect x="494" y="290" width="64" height="120" rx="4" fill="#8fbf9f"/>`),
noodles:art('c4','#fbe3d6','#f4c9a8',`<path d="M180 270h440a220 200 0 0 1-440 0z" fill="#c9503c"/><ellipse cx="400" cy="270" rx="220" ry="40" fill="#f6d58e"/><circle cx="340" cy="262" r="20" fill="#e8f2d8"/><circle cx="460" cy="268" r="18" fill="#7fb069"/><path d="M590 120l-170 150M620 135l-170 140" stroke="#7a5238" stroke-width="10" stroke-linecap="round"/><path d="M340 200c-20-28 20-44 0-80M410 200c-20-28 20-44 0-80M480 200c-20-28 20-44 0-80" fill="none" stroke="#fff" stroke-width="9" stroke-linecap="round" opacity=".7"/>`)
};

const posts=[
{id:'coffee',pic:'coffee',alt:'ถ้วยกาแฟร้อน',tag:'ชีวิตประจำวัน',date:'22 พฤศจิกายน 2569',title:'กาแฟแก้วแรกของวัน',
 ex:'ก่อนเริ่มงาน ผมใช้เวลาสิบนาทีกับกาแฟร้อนๆ หนึ่งแก้ว และมันเปลี่ยนวันของผมได้มากกว่าที่คิด',
 body:['ทุกเช้าผมตื่นก่อนคนอื่นในบ้านครึ่งชั่วโมง ต้มน้ำ บดเมล็ดกาแฟ แล้วยืนมองไอน้ำลอยขึ้นมา ช่วงเวลาสั้นๆ นี้เงียบที่สุดของวัน','พอจิบคำแรก ผมรู้สึกว่าวันนี้เริ่มต้นแล้วจริงๆ ถ้าคุณยังไม่มีกิจวัตรเช้าที่ชอบ ลองหาอะไรเล็กๆ มาเป็นของตัวเอง ไม่ต้องเป็นกาแฟก็ได้']},
{id:'hill',pic:'mountain',alt:'ภูเขายามเช้า',tag:'เดินทาง',date:'15 พฤศจิกายน 2569',title:'เดินขึ้นเขาตอนเช้าตรู่',
 ex:'ตีสี่ครึ่งอากาศเย็นจัด แต่ทางขึ้นเขาตอนนั้นเป็นของเราคนเดียว และพระอาทิตย์ไม่เคยทำให้ผิดหวัง',
 body:['เราเริ่มเดินตอนฟ้ายังมืด เสียงที่ได้ยินมีแค่ลมหายใจและรองเท้าที่เหยียบลงบนดิน พอถึงครึ่งทาง ฟ้าด้านตะวันออกก็เริ่มเป็นสีส้มอ่อน','ที่ยอดเขา เราแบ่งขนมปังกันกินและดูแสงแรกไล่ความมืดออกไป ขากลับขาล้ามาก แต่ใจเบาอย่างประหลาด']},
{id:'books',pic:'books',alt:'หนังสือบนชั้นไม้',tag:'หนังสือ',date:'8 พฤศจิกายน 2569',title:'หนังสือสามเล่มที่ผมอ่านซ้ำ',
 ex:'ไม่ใช่ทุกเล่มที่ควรอ่านครั้งเดียว บางเล่มให้อะไรใหม่ทุกครั้งที่เปิดกลับมา',
 body:['บนชั้นหนังสือของผมมีสามเล่มที่สันยับที่สุด ไม่ใช่เพราะดีที่สุด แต่เพราะผมกลับไปหามันทุกครั้งที่ชีวิตเปลี่ยนไป','ทุกครั้งที่อ่านซ้ำ ผมเจอประโยคที่ไม่เคยสังเกตมาก่อน ซึ่งจริงๆ แล้วคนที่เปลี่ยนไปคือผม ไม่ใช่หนังสือ']},
{id:'noodles',pic:'noodles',alt:'ก๋วยเตี๋ยวชามร้อน',tag:'อาหาร',date:'1 พฤศจิกายน 2569',title:'ก๋วยเตี๋ยวชามโปรดหน้าปากซอย',
 ex:'ร้านเล็กๆ ที่ไม่มีป้ายชื่อ แต่คนต่อแถวทุกเที่ยง น้ำซุปชามนั้นมีอะไรดี',
 body:['ร้านนี้มีโต๊ะแค่หกตัว ป้าเจ้าของร้านจำได้ว่าผมสั่งอะไรโดยที่ผมไม่ต้องพูด น้ำซุปใสแต่หอม เส้นเหนียวนุ่มกำลังดี','บางครั้งอาหารที่ดีที่สุดไม่ต้องหรูหรา แค่คนทำใส่ใจและเราได้นั่งกินแบบไม่ต้องรีบ']}
];

const $=document.getElementById('app');
const img=p=>`<div class="rounded-3xl overflow-hidden aspect-[8/5]" role="img" aria-label="${p.alt}">${pics[p.pic]}</div>`;
const card=p=>`<a href="#${p.id}" class="block group">${img(p)}<p class="muted text-sm mt-4">${p.tag} · ${p.date}</p><h3 class="text-xl font-medium mt-1 group-hover:underline">${p.title}</h3><p class="muted mt-2">${p.ex}</p></a>`;

const home=()=>{const [f,...r]=posts;return `
<section class="max-w-5xl mx-auto px-5 pt-8 pb-10"><h1 class="text-4xl md:text-5xl font-semibold">สมุดบันทึกริมหน้าต่าง</h1><p class="muted mt-4 text-lg max-w-xl">เรื่องเล็กๆ ในแต่ละวัน เล่าด้วยตัวหนังสือและภาพ</p></section>
<section class="max-w-5xl mx-auto px-5 pb-14 grid md:grid-cols-2 gap-8 items-center">
  <a href="#${f.id}">${img(f)}</a>
  <div><p class="muted text-sm">${f.tag} · ${f.date}</p><h2 class="text-3xl font-semibold mt-2">${f.title}</h2><p class="muted mt-4 text-lg">${f.ex}</p><a href="#${f.id}" class="btn inline-block mt-6 px-6 py-3 rounded-full font-medium">อ่านเรื่องนี้</a></div>
</section>
<section class="max-w-5xl mx-auto px-5 pt-10 border-t rule"><h2 class="text-2xl font-semibold">เรื่องล่าสุด</h2><div class="mt-8 grid sm:grid-cols-2 lg:grid-cols-3 gap-8">${r.map(card).join('')}</div></section>`};

const post=i=>{const p=posts[i],a=posts[(i+posts.length-1)%posts.length],b=posts[(i+1)%posts.length];return `
<article class="max-w-2xl mx-auto px-5 pt-6">
  <a href="#" class="muted text-sm hover:underline">← กลับหน้าแรก</a>
  <p class="muted text-sm mt-8">${p.tag} · ${p.date}</p>
  <h1 class="text-4xl md:text-5xl font-semibold mt-2">${p.title}</h1>
  <div class="mt-8">${img(p)}</div>
  <div class="txt mt-8">${p.body.map(t=>`<p>${t}</p>`).join('')}</div>
  <nav class="grid grid-cols-2 gap-6 mt-14 pt-8 border-t rule">
    <a href="#${a.id}" class="hover:underline"><span class="muted text-sm block">เรื่องก่อนหน้า</span>${a.title}</a>
    <a href="#${b.id}" class="hover:underline text-right"><span class="muted text-sm block">เรื่องถัดไป</span>${b.title}</a>
  </nav>
</article>`};

const about=()=>`
<section class="max-w-2xl mx-auto px-5 pt-6"><h1 class="text-4xl md:text-5xl font-semibold">เกี่ยวกับบล็อก</h1>
<div class="txt mt-8"><p>สมุดบันทึกริมหน้าต่างเป็นบล็อกส่วนตัวที่เก็บเรื่องเล็กๆ จากชีวิตประจำวัน เช่น กาแฟตอนเช้า การเดินทาง หนังสือที่ชอบ และอาหารจานโปรด</p><p>เนื้อหาทั้งหมดเป็นข้อความตัวอย่าง แก้ในอาร์เรย์ posts ด้านบนได้เลย</p></div></section>`;

function route(){
  const h=location.hash.slice(1),i=posts.findIndex(p=>p.id===h);
  $.innerHTML=i>=0?post(i):h==='about'?about():home();
  scrollTo(0,0);
}
addEventListener('hashchange',route);route();
</script>
</body>
</html>
