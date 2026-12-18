<!DOCTYPE html>
<html lang="az">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#0f0f0f">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-title" content="Baxış">
<title>Baxış</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:system-ui,-apple-system,"Segoe UI",sans-serif;background:#0f0f0f;color:#f1f1f1;-webkit-tap-highlight-color:transparent}
header{position:sticky;top:0;z-index:5;background:#0f0f0f;display:flex;align-items:center;gap:10px;padding:10px 12px;border-bottom:1px solid #222}
.logo{display:flex;align-items:center;gap:6px;font-weight:600;font-size:19px;cursor:pointer;flex:none}
.logo b{width:30px;height:21px;border-radius:6px;background:#D85A30;display:grid;place-items:center;font-size:11px}
#q{flex:1;min-width:0;background:#121212;border:1px solid #303030;color:#fff;border-radius:20px;padding:9px 14px;font-size:15px}
.btn{background:#272727;color:#fff;border:none;border-radius:20px;padding:9px 14px;font-size:14px;cursor:pointer;display:inline-flex;align-items:center;gap:6px;white-space:nowrap}
.btn.on{background:#f1f1f1;color:#0f0f0f}
.btn.red{background:#D85A30}
main{padding:12px;max-width:1100px;margin:0 auto}
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(240px,1fr));gap:18px 12px}
.card{cursor:pointer;min-width:0}
.th{position:relative;aspect-ratio:16/9;border-radius:12px;background:#272727 center/cover no-repeat}
.dur{position:absolute;right:6px;bottom:6px;background:rgba(0,0,0,.8);font-size:12px;padding:1px 5px;border-radius:4px}
.t{font-size:15px;font-weight:500;margin:8px 0 3px;line-height:1.35;word-break:break-word}
.m{font-size:13px;color:#aaa}
h3{font-size:16px;font-weight:500;margin:20px 0 6px}
.empty{text-align:center;padding:60px 20px;color:#aaa}
.empty h2{color:#fff;font-size:19px;margin-bottom:8px;font-weight:500}
video{width:100%;max-height:70vh;background:#000;border-radius:12px;display:block}
.row{display:flex;gap:8px;flex-wrap:wrap;align-items:center;margin:10px 0}
.cmt{padding:10px 0;border-top:1px solid #222;font-size:14px;word-break:break-word}
.txt{flex:1;min-width:0;background:transparent;border:none;border-bottom:1px solid #444;color:#fff;padding:8px 2px;font-size:15px;outline:none}
.err{color:#F09595;font-size:13px;min-height:18px}
.hide{display:none!important}
#prog{font-size:13px;color:#aaa;min-height:18px}
</style>
</head>
<body>
<header>
  <div class="logo" id="logo"><b>&#9654;</b>Baxış</div>
  <input id="q" type="search" placeholder="Videolarında axtar">
  <label class="btn red" for="file">+ Əlavə et</label>
  <input id="file" type="file" accept="video/*" multiple hidden>
</header>
<main>
  <section id="home">
    <div id="prog"></div>
    <div class="row" id="sortRow">
      <button class="btn on" data-s="new">Ən yeni</button>
      <button class="btn" data-s="liked">Bəyəndiklərim</button>
      <button class="btn" data-s="az">A–Z</button>
    </div>
    <div class="grid" id="grid"></div>
    <div class="empty hide" id="empty"><h2></h2><p></p></div>
  </section>

  <section id="watch" class="hide">
    <video id="player" controls playsinline></video>
    <div class="t" id="wt" style="font-size:18px;margin-top:12px"></div>
    <div class="m" id="wm"></div>
    <div class="row">
      <button class="btn" id="like"></button>
      <button class="btn" id="rename">&#9998; Adını dəyiş</button>
      <button class="btn" id="del">&#10005; Sil</button>
      <button class="btn" id="back">&larr; Geri</button>
    </div>
    <h3 id="cn"></h3>
    <div class="row"><input class="txt" id="ci" placeholder="Şərh yaz"><button class="btn" id="cb">Göndər</button></div>
    <div class="err" id="ce"></div>
    <div id="cl"></div>
    <h3>Növbəti</h3>
    <div class="grid" id="next"></div>
  </section>
</main>

<script>
const $=id=>document.getElementById(id);
let db=null,vids=[],cur=null,sort='new',q='';const urls={};

function openDB(){return new Promise(res=>{try{const r=indexedDB.open('baxis',1);
  r.onupgradeneeded=()=>r.result.createObjectStore('v',{keyPath:'id'});
  r.onsuccess=()=>res(r.result);r.onerror=()=>res(null)}catch(e){res(null)}})}
const store=m=>db.transaction('v',m).objectStore('v');
function save(v){if(db)try{store('readwrite').put(v)}catch(e){}}
function removeV(id){if(db)try{store('readwrite').delete(id)}catch(e){}}
function loadAll(){return new Promise(res=>{if(!db)return res([]);try{const r=store('readonly').getAll();
  r.onsuccess=()=>res(r.result||[]);r.onerror=()=>res([])}catch(e){res([])}})}

const ft=s=>{s=Math.floor(s||0);const h=Math.floor(s/3600),m=Math.floor(s%3600/60),x=String(s%60).padStart(2,'0');
  return h?h+':'+String(m).padStart(2,'0')+':'+x:m+':'+x};
const fd=t=>{const d=Math.floor((Date.now()-t)/864e5);
  return d<1?'bu gün':d<7?d+' gün əvvəl':d<30?Math.floor(d/7)+' həftə əvvəl':Math.floor(d/30)+' ay əvvəl'};
const fs=b=>b>=1e9?(b/1e9).toFixed(1)+' GB':Math.max(1,Math.round(b/1e6))+' MB';
const url=v=>urls[v.id]||(urls[v.id]=URL.createObjectURL(v.blob));

function meta(blob){return new Promise(res=>{
  const el=document.createElement('video');el.muted=true;el.playsInline=true;el.preload='metadata';
  const u=URL.createObjectURL(blob);let done=false;
  const fin=(th,d)=>{if(done)return;done=true;URL.revokeObjectURL(u);res({thumb:th,dur:isFinite(d)?d:0})};
  el.onloadedmetadata=()=>{el.currentTime=Math.min(1,(el.duration||3)/3)};
  el.onseeked=()=>{try{const c=document.createElement('canvas');c.width=320;c.height=180;
    const g=c.getContext('2d'),w=el.videoWidth,h=el.videoHeight,s=Math.max(320/w,180/h);
    g.fillStyle='#000';g.fillRect(0,0,320,180);g.drawImage(el,(320-w*s)/2,(180-h*s)/2,w*s,h*s);
    fin(c.toDataURL('image/jpeg',.7),el.duration)}catch(e){fin('',el.duration)}};
  el.onerror=()=>fin('',0);setTimeout(()=>fin('',el.duration),8000);el.src=u})}

$('file').onchange=async e=>{const fl=[...e.target.files];e.target.value='';
  for(let i=0;i<fl.length;i++){const f=fl[i];$('prog').textContent='Əlavə olunur: '+(i+1)+' / '+fl.length;
    const m=await meta(f);
    const v={id:Date.now()+'-'+i,name:f.name.replace(/\.[^.]+$/,''),blob:f,size:f.size,thumb:m.thumb,
      dur:m.dur,added:Date.now(),liked:false,views:0,comments:[]};
    vids.push(v);save(v)}
  $('prog').textContent=db?'':'Bu brauzer videoları yadda saxlaya bilmir. Səhifəni bağlayanda siyahı silinəcək.';
  render()};

function card(v){const d=document.createElement('div');d.className='card';
  d.innerHTML='<div class="th"><span class="dur"></span></div><div class="t"></div><div class="m"></div>';
  const th=d.children[0];if(v.thumb)th.style.backgroundImage='url('+v.thumb+')';
  th.firstChild.textContent=ft(v.dur);d.children[1].textContent=v.name;
  d.children[2].textContent=v.views+' baxış · '+fd(v.added)+' · '+fs(v.size);
  d.onclick=()=>watch(v);return d}

function list(){let l=vids.filter(v=>v.name.toLowerCase().includes(q.toLowerCase()));
  if(sort==='liked')l=l.filter(v=>v.liked);
  return l.sort(sort==='az'?(a,b)=>a.name.localeCompare(b.name,'az'):(a,b)=>b.added-a.added)}

function render(){const g=$('grid');g.innerHTML='';const l=list();l.forEach(v=>g.appendChild(card(v)));
  const e=$('empty');e.classList.toggle('hide',l.length>0);
  if(!vids.length){e.children[0].textContent='İlk videonu əlavə et';
    e.children[1].textContent='"+ Əlavə et" düyməsini bas və telefonundan video seç.'}
  else{e.children[0].textContent='Heç nə tapılmadı';e.children[1].textContent='Başqa söz yoxla və ya filtri dəyiş.'}}

function upd(){$('like').textContent=(cur.liked?'\u2665 Bəyəndin':'\u2661 Bəyən');$('like').classList.toggle('on',cur.liked);
  $('wt').textContent=cur.name;$('wm').textContent=cur.views+' baxış · '+fd(cur.added)+' · '+fs(cur.size)}

function comments(){const l=$('cl');l.innerHTML='';$('cn').textContent=cur.comments.length+' şərh';
  cur.comments.forEach(c=>{const r=document.createElement('div');r.className='cmt';
    r.innerHTML='<div class="m"></div><div></div>';r.children[0].textContent='Siz · '+fd(c.at);
    r.children[1].textContent=c.t;l.appendChild(r)})}

function watch(v){cur=v;v.views++;save(v);
  $('home').classList.add('hide');$('watch').classList.remove('hide');
  const p=$('player');p.src=url(v);p.play().catch(()=>{});
  upd();comments();$('ce').textContent='';
  const n=$('next');n.innerHTML='';list().filter(x=>x!==v).slice(0,8).forEach(x=>n.appendChild(card(x)));
  scrollTo(0,0);if(!history.state)history.pushState({w:1},'')}

function home(){$('player').pause();$('watch').classList.add('hide');$('home').classList.remove('hide');cur=null;render()}

$('player').onended=()=>{const l=list(),i=l.indexOf(cur);if(i>-1&&l[i+1])watch(l[i+1])};
$('like').onclick=()=>{cur.liked=!cur.liked;save(cur);upd()};
$('rename').onclick=()=>{const n=prompt('Yeni ad',cur.name);if(n&&n.trim()){cur.name=n.trim();save(cur);upd()}};
$('del').onclick=()=>{if(!confirm('Bu video silinsin?'))return;
  if(urls[cur.id]){URL.revokeObjectURL(urls[cur.id]);delete urls[cur.id]}
  removeV(cur.id);vids=vids.filter(v=>v!==cur);history.back()};
$('back').onclick=()=>history.back();
window.onpopstate=()=>{if(cur)home()};
const addC=()=>{const t=$('ci').value.trim();if(!t){$('ce').textContent='Əvvəlcə şərh yaz.';return}
  cur.comments.unshift({t,at:Date.now()});save(cur);$('ci').value='';comments()};
$('cb').onclick=addC;$('ci').onkeydown=e=>{if(e.key==='Enter')addC()};$('ci').oninput=()=>$('ce').textContent='';
$('q').oninput=e=>{q=e.target.value.trim();if(cur)history.back();else render()};
$('logo').onclick=()=>{q='';$('q').value='';if(cur)history.back();else render()};
document.querySelectorAll('#sortRow .btn').forEach(b=>b.onclick=()=>{sort=b.dataset.s;
  document.querySelectorAll('#sortRow .btn').forEach(x=>x.classList.toggle('on',x===b));render()});

(async()=>{db=await openDB();vids=await loadAll();
  if(navigator.storage&&navigator.storage.persist)navigator.storage.persist().catch(()=>{});
  if(!db)$('prog').textContent='Bu brauzer videoları yadda saxlaya bilmir. Səhifəni bağlayanda siyahı silinəcək.';
  render()})();
</script>
</body>
</html>
