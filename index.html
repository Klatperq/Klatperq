<html lang="th">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>บล็อก</title>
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
img{background:var(--line)}
</style>
</head>
<body>
<header class="max-w-5xl mx-auto px-5 py-6 flex items-center justify-between">
  <a href="#" id="logo" class="logo text-xl font-semibold"></a>
  <nav class="flex gap-6"><a href="#" class="hover:underline">หน้าแรก</a><a href="#about" class="hover:underline">เกี่ยวกับ</a></nav>
</header>
<main id="app"></main>
<footer id="foot" class="max-w-5xl mx-auto px-5 py-10 mt-10 border-t rule muted text-sm"></footer>

<script>
/* ===================== แก้เฉพาะส่วนนี้ ===================== */
const BLOG_NAME = 'สมุดบันทึกริมหน้าต่าง';
const TAGLINE   = 'เรื่องเล็กๆ ในแต่ละวัน เล่าด้วยตัวหนังสือและภาพ';

// photo = ลิงก์รูปปก (ลิงก์ตรงที่ลงท้ายด้วย .jpg/.png)
// more  = รูปเพิ่มเติมในบทความ (ไม่ใส่ก็ได้)
// ตอนนี้ใช้ลิงก์ตัวอย่างจาก picsum.photos เพื่อให้เห็นว่าระบบทำงาน ให้แทนด้วยลิงก์รูปของคุณ
const POSTS = [
 { id:'coffee', title:'กาแฟแก้วแรกของวัน', tag:'ชีวิตประจำวัน', date:'22 พฤศจิกายน 2569',
   photo:'https://picsum.photos/seed/coffee/800/500', alt:'ภาพประกอบเรื่องกาแฟ',
   excerpt:'ก่อนเริ่มงาน ผมใช้เวลาสิบนาทีกับกาแฟร้อนๆ หนึ่งแก้ว และมันเปลี่ยนวันของผมได้มากกว่าที่คิด',
   body:['ทุกเช้าผมตื่นก่อนคนอื่นในบ้านครึ่งชั่วโมง ต้มน้ำ บดเมล็ดกาแฟ แล้วยืนมองไอน้ำลอยขึ้นมา ช่วงเวลาสั้นๆ นี้เงียบที่สุดของวัน',
         'พอจิบคำแรก ผมรู้สึกว่าวันนี้เริ่มต้นแล้วจริงๆ ถ้าคุณยังไม่มีกิจวัตรเช้าที่ชอบ ลองหาอะไรเล็กๆ มาเป็นของตัวเอง ไม่ต้องเป็นกาแฟก็ได้'],
   more:['https://picsum.photos/seed/coffee2/800/500'] },

 { id:'hill', title:'เดินขึ้นเขาตอนเช้าตรู่', tag:'เดินทาง', date:'15 พฤศจิกายน 2569',
   photo:'https://picsum.photos/seed/hill/800/500', alt:'ภาพประกอบเรื่องเดินเขา',
   excerpt:'ตีสี่ครึ่งอากาศเย็นจัด แต่ทางขึ้นเขาตอนนั้นเป็นของเราคนเดียว และพระอาทิตย์ไม่เคยทำให้ผิดหวัง',
   body:['เราเริ่มเดินตอนฟ้ายังมืด เสียงที่ได้ยินมีแค่ลมหายใจและรองเท้าที่เหยียบลงบนดิน พอถึงครึ่งทาง ฟ้าด้านตะวันออกก็เริ่มเป็นสีส้มอ่อน',
         'ที่ยอดเขา เราแบ่งขนมปังกันกินและดูแสงแรกไล่ความมืดออกไป ขากลับขาล้ามาก แต่ใจเบาอย่างประหลาด'],
   more:[] },

 { id:'books', title:'หนังสือสามเล่มที่ผมอ่านซ้ำ', tag:'หนังสือ', date:'8 พฤศจิกายน 2569',
   photo:'https://picsum.photos/seed/books/800/500', alt:'ภาพประกอบเรื่องหนังสือ',
   excerpt:'ไม่ใช่ทุกเล่มที่ควรอ่านครั้งเดียว บางเล่มให้อะไรใหม่ทุกครั้งที่เปิดกลับมา',
   body:['บนชั้นหนังสือของผมมีสามเล่มที่สันยับที่สุด ไม่ใช่เพราะดีที่สุด แต่เพราะผมกลับไปหามันทุกครั้งที่ชีวิตเปลี่ยนไป',
         'ทุกครั้งที่อ่านซ้ำ ผมเจอประโยคที่ไม่เคยสังเกตมาก่อน ซึ่งจริงๆ แล้วคนที่เปลี่ยนไปคือผม ไม่ใช่หนังสือ'],
   more:[] },

 { id:'noodles', title:'ก๋วยเตี๋ยวชามโปรดหน้าปากซอย', tag:'อาหาร', date:'1 พฤศจิกายน 2569',
   photo:'https://picsum.photos/seed/noodles/800/500', alt:'ภาพประกอบเรื่องก๋วยเตี๋ยว',
   excerpt:'ร้านเล็กๆ ที่ไม่มีป้ายชื่อ แต่คนต่อแถวทุกเที่ยง น้ำซุปชามนั้นมีอะไรดี',
   body:['ร้านนี้มีโต๊ะแค่หกตัว ป้าเจ้าของร้านจำได้ว่าผมสั่งอะไรโดยที่ผมไม่ต้องพูด น้ำซุปใสแต่หอม เส้นเหนียวนุ่มกำลังดี',
         'บางครั้งอาหารที่ดีที่สุดไม่ต้องหรูหรา แค่คนทำใส่ใจและเราได้นั่งกินแบบไม่ต้องรีบ'],
   more:[] }
];

const ABOUT = ['บล็อกส่วนตัวที่เก็บเรื่องเล็กๆ จากชีวิตประจำวัน เช่น กาแฟตอนเช้า การเดินทาง หนังสือที่ชอบ และอาหารจานโปรด',
               'เนื้อหาทั้งหมดเป็นข้อความตัวอย่าง แก้ในอาร์เรย์ POSTS ได้เลย'];
/* ===================== ส่วนล่างไม่ต้องแก้ ===================== */

const FALLBACK = 'data:image/svg+xml,' + encodeURIComponent('<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 500"><rect width="800" height="500" fill="#cdd9d0"/><text x="400" y="260" font-size="32" text-anchor="middle" fill="#54655d" font-family="sans-serif">ไม่พบรูปภาพ</text></svg>');

// รูปโหลดไม่ขึ้นหรือลืมใส่ลิงก์ → ขึ้นกรอบเทาแทน หน้าเว็บไม่พัง
const pic = (src, alt, cls='') =>
  `<img src="${src||FALLBACK}" alt="${alt}" loading="lazy" onerror="this.onerror=null;this.src=FALLBACK" class="w-full aspect-[8/5] object-cover rounded-3xl ${cls}">`;

const card = p => `<a href="#${p.id}" class="block group">${pic(p.photo,p.alt)}
  <p class="muted text-sm mt-4">${p.tag} · ${p.date}</p>
  <h3 class="text-xl font-medium mt-1 group-hover:underline">${p.title}</h3>
  <p class="muted mt-2">${p.excerpt}</p></a>`;

const home = () => { const [f,...r] = POSTS; return `
<section class="max-w-5xl mx-auto px-5 pt-8 pb-10">
  <h1 class="text-4xl md:text-5xl font-semibold">${BLOG_NAME}</h1>
  <p class="muted mt-4 text-lg max-w-xl">${TAGLINE}</p></section>
<section class="max-w-5xl mx-auto px-5 pb-14 grid md:grid-cols-2 gap-8 items-center">
  <a href="#${f.id}">${pic(f.photo,f.alt)}</a>
  <div><p class="muted text-sm">${f.tag} · ${f.date}</p>
    <h2 class="text-3xl font-semibold mt-2">${f.title}</h2>
    <p class="muted mt-4 text-lg">${f.excerpt}</p>
    <a href="#${f.id}" class="btn inline-block mt-6 px-6 py-3 rounded-full font-medium">อ่านเรื่องนี้</a></div></section>
<section class="max-w-5xl mx-auto px-5 pt-10 border-t rule">
  <h2 class="text-2xl font-semibold">เรื่องล่าสุด</h2>
  <div class="mt-8 grid sm:grid-cols-2 lg:grid-cols-3 gap-8">${r.map(card).join('')}</div></section>`; };

const post = i => {
  const p = POSTS[i], a = POSTS[(i+POSTS.length-1)%POSTS.length], b = POSTS[(i+1)%POSTS.length];
  return `<article class="max-w-2xl mx-auto px-5 pt-6">
  <a href="#" class="muted text-sm hover:underline">← กลับหน้าแรก</a>
  <p class="muted text-sm mt-8">${p.tag} · ${p.date}</p>
  <h1 class="text-4xl md:text-5xl font-semibold mt-2">${p.title}</h1>
  <div class="mt-8">${pic(p.photo,p.alt)}</div>
  <div class="txt mt-8">${p.body.map(t=>`<p>${t}</p>`).join('')}</div>
  ${(p.more||[]).map(u=>pic(u,p.alt,'mb-6')).join('')}
  <nav class="grid grid-cols-2 gap-6 mt-14 pt-8 border-t rule">
    <a href="#${a.id}" class="hover:underline"><span class="muted text-sm block">เรื่องก่อนหน้า</span>${a.title}</a>
    <a href="#${b.id}" class="hover:underline text-right"><span class="muted text-sm block">เรื่องถัดไป</span>${b.title}</a>
  </nav></article>`; };

const about = () => `<section class="max-w-2xl mx-auto px-5 pt-6">
  <h1 class="text-4xl md:text-5xl font-semibold">เกี่ยวกับบล็อก</h1>
  <div class="txt mt-8">${ABOUT.map(t=>`<p>${t}</p>`).join('')}</div></section>`;

function route(){
  const h = location.hash.slice(1), i = POSTS.findIndex(p=>p.id===h);
  document.getElementById('app').innerHTML = i>=0 ? post(i) : h==='about' ? about() : home();
  scrollTo(0,0);
}
document.title = BLOG_NAME;
document.getElementById('logo').textContent = BLOG_NAME;
document.getElementById('foot').textContent = '© 2569 ' + BLOG_NAME;
addEventListener('hashchange', route); route();
</script>
</body>
</html>
