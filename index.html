<!doctype html><html lang="tr"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1"><title>NorthMarkt</title>
<link rel="icon" type="image/jpeg" href="logo.jpg"><link rel="apple-touch-icon" href="logo.jpg"><link rel="preconnect" href="https://cefpyyyqfebcpfkrfmqn.supabase.co">
<link href="https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,500;0,700;1,900&display=swap" rel="stylesheet">
<style>
:root{--bg:#06142e;--panel:#0c2248;--ice:#eef4ff;--blue:#1f8bff;--mute:#93a9cf}
*{box-sizing:border-box}body{margin:0;background:var(--bg);color:var(--ice);font:500 15px Montserrat,sans-serif}
header{display:flex;gap:14px;align-items:center;flex-wrap:wrap;padding:12px 4vw;border-bottom:4px solid var(--blue);background:#04102a}
header img{width:56px;height:56px;border-radius:8px}h1{margin:0;font:italic 900 28px Montserrat,sans-serif}
nav{display:flex;flex-wrap:wrap;gap:4px;margin-left:auto}
main{max-width:1000px;margin:auto;padding:20px 4vw}
button,input,select{font:inherit;padding:9px 12px;border-radius:6px;border:1px solid #2b4a80;background:var(--panel);color:var(--ice)}
button{cursor:pointer;font-weight:700}button.on,button.main{background:var(--blue);border-color:var(--blue)}
.wrap{overflow-x:auto}table{width:100%;border-collapse:collapse}th,td{padding:10px 8px;text-align:left;border-bottom:1px solid #1b376b;white-space:nowrap}th{color:var(--mute);font-size:12px}
form{display:flex;flex-wrap:wrap;gap:8px;margin:12px 0}#auth{max-width:340px;margin:40px auto;padding:0 16px}#auth form{flex-direction:column}
.score{text-align:center;background:var(--panel);padding:18px;border-radius:10px;margin-bottom:8px}.score b{display:block;font:italic 900 44px Montserrat,sans-serif}
.muted{color:var(--mute)}[hidden]{display:none!important}

body{min-height:100vh;background:radial-gradient(900px 500px at 85% 0,#1257b855,transparent),radial-gradient(700px 500px at 0 100%,#00c2ff22,transparent),var(--bg) fixed}
header{background:linear-gradient(100deg,#020a1f,#0b3478 60%,#1479e8);border-bottom:0;box-shadow:0 4px 30px #1f8bff66;position:sticky;top:0;z-index:2}
header img{box-shadow:0 0 18px #5ec8ffaa}h1{font-size:32px;background:linear-gradient(#fff 45%,#9fd4ff);-webkit-background-clip:text;color:transparent}
main{max-width:1150px}h2{font:italic 900 30px Montserrat,sans-serif;border-left:6px solid #35c4ff;padding-left:12px}
button{transition:none}button:hover{filter:brightness(1.25);transform:translateY(-2px);box-shadow:0 6px 18px #1f8bff66}
button.main,button.on{background:linear-gradient(180deg,#45c2ff,#1668e8);border-color:#8fdcff;box-shadow:0 0 16px #1f8bff88;color:#fff}
nav button{border-radius:99px;background:#ffffff14;border-color:#ffffff30}nav button.on{background:#fff;color:#0b3478}
input,select{background:#081b3f}input:focus,select:focus{outline:2px solid #35c4ff;box-shadow:0 0 14px #35c4ff66}
.wrap{background:linear-gradient(180deg,#102d63,#0a1f46);border:1px solid #2d5fae;border-radius:14px;box-shadow:0 10px 30px #0007;margin-bottom:18px}
th{background:linear-gradient(90deg,#1668e8,#0e8fd6);color:#fff}tr:hover td{background:#35c4ff1c}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(160px,1fr));gap:14px}
.stat{padding:16px;border-radius:14px;background:linear-gradient(135deg,var(--c),#0a1f46 85%);border:1px solid var(--c);box-shadow:0 8px 24px #0006}
.stat b{display:block;font:italic 900 30px Montserrat,sans-serif}
.tag{display:inline-block;padding:3px 10px;border-radius:99px;background:var(--c);color:#04102a;font-weight:700;font-size:12px}
.val{color:#4dffb4;font-weight:700}.score{background:linear-gradient(120deg,#1668e8,#0a1f46,#1668e8);border:1px solid #8fdcff;box-shadow:0 0 30px #1f8bff77}
#auth form,#profile{background:#0c2248cc;border:1px solid #2d5fae;border-radius:16px;padding:20px;box-shadow:0 0 40px #1f8bff33}
#auth>.muted button{margin-left:6px}
@media(prefers-reduced-motion:reduce){button{transition:none}}
</style></head><body>
<header><img src="logo.jpg" alt="North Roleplay"><h1>NorthMarkt</h1><nav id="nav"></nav></header>
<div id="auth" hidden>
<form id="login"><input name="email" type="email" placeholder="E-posta" required><input name="password" type="password" placeholder="Şifre" minlength="6" required><button class="main">Giriş yap</button></form>
<button id="discord" class="main" style="width:100%">Discord ile giriş yap</button><p class="muted">Hesabın yok mu? <button type="button" id="toggle" aria-expanded="false">Kayıt ol</button></p>
<form id="signup" hidden><input name="email" type="email" placeholder="E-posta" required><input name="password" type="password" placeholder="Şifre (en az 6 karakter)" minlength="6" required><input name="rp" placeholder="RP içi isim" minlength="3" maxlength="30" required><select name="pos" required></select><button class="main">Kayıt ol</button></form>
</div>
<form id="profile" hidden style="max-width:340px;margin:40px auto"><p>Oyuncu profilini oluştur</p><input name="rp" placeholder="RP içi isim" minlength="3" maxlength="30" required><select name="pos" required></select><button class="main">Profili oluştur</button></form>
<main id="main" hidden></main>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2.45.4/dist/umd/supabase.js"></script>
<script>
// Supabase > Project Settings > API kısmındaki bilgileri buraya yaz
const URL_='https://cefpyyyqfebcpfkrfmqn.supabase.co', KEY='sb_publishable_3BHAkp6gaAfh8eNru0nzaA_-9ka4jzU';
const db=supabase.createClient(URL_,KEY), $=s=>document.querySelector(s);
const POS=['SOL KANAT','SAĞ KANAT','SANTRAFOR','OFANSİF ORTA SAHA','ORTA SAHA','DEFANSİF ORTA SAHA','SAĞ BEK','SOL BEK','STOPER','KALECİ'];
const ATT={shot:'Şut',pass:'Pas',pace:'Hız',defense:'Defans',keeping:'Kalecilik'};
// Mevkiye göre güç ağırlıkları: şut, pas, hız, defans, kalecilik
const W=p=>p=='KALECİ'?[0,.1,0,.1,.8]:/BEK|STOPER|DEFANSİF/.test(p)?[.05,.2,.25,.5,0]:p=='ORTA SAHA'?[.2,.4,.2,.2,0]:[.4,.25,.3,.05,0];
const power=p=>Math.round(Object.keys(ATT).reduce((s,k,i)=>s+p[k]*W(p.position)[i],0));
const value=p=>Math.round((power(p)/10)**4/50)/2+.5; // milyon €
const money=v=>v.toFixed(1)+' M€';
const esc=s=>String(s??'').replace(/[&<>"']/g,c=>'&#'+c.charCodeAt(0)+';');
const table=(h,r)=>r.length?`<div class="wrap"><table><tr>${h.map(x=>`<th>${x}</th>`).join('')}</tr>${r.map(x=>`<tr>${x.map(c=>`<td>${c}</td>`).join('')}</tr>`).join('')}</table></div>`:'<p class="muted">Henüz kayıt yok.</p>';
let D={},admin=false,tab='Puan durumu';
const tn=id=>esc(D.teams.find(t=>t.id==id)?.name||'Serbest');

const elapsed=m=>(Date.now()-new Date(m.starts_at))/1000;
const goals=(m,t)=>D.goals.filter(g=>g.match_id==m.id&&g.team==t).length;
const score=m=>[goals(m,m.home),goals(m,m.away)];
const finished=()=>D.matches.filter(m=>elapsed(m)>=900);
const when=m=>new Date(m.starts_at).toLocaleString('tr',{dateStyle:'short',timeStyle:'short'});
function live(){
 return D.matches.filter(m=>elapsed(m)>=0&&elapsed(m)<900).map(m=>{const min=Math.min(90,Math.floor(elapsed(m)/10));
  return `<div class="score">${tn(m.home)} – ${tn(m.away)}<b>${score(m).join(' : ')}</b>${min<45?'1. yarı':'2. yarı'}, ${min}. dakika</div>${D.live.filter(e=>e.match_id==m.id).map(e=>`<p>${e.min}' ${esc(e.txt)}</p>`).join('')}`}).join('')||'<p class="muted">Şu an oynanan maç yok.</p>';
}
function bet(){
 const open=D.matches.filter(m=>elapsed(m)<0),mine=m=>D.bets.find(b=>b.match_id==m.id),me=D.players.find(p=>p.id==uid);
 return `<p>Bakiyen: <b>${me.coins} NorthCoin</b></p>`+(open.map(m=>`<h3>${tn(m.home)} – ${tn(m.away)}</h3><p class="muted">${when(m)}</p>`+(mine(m)?'<p>Bu maça bahis yaptın.</p>':`<form data-f="bet" data-id="${m.id}"><select name="p"><option value="1">1 (ev) · ${m.o1}</option><option value="X">Beraberlik · ${m.ox}</option><option value="2">2 (deplasman) · ${m.o2}</option></select><input name="amount" type="number" min="1" max="${me.coins}" placeholder="Miktar" required><button class="main">Bahis yap</button></form>`)).join('')||'<p class="muted">Bahse açık maç yok.</p>')
  +'<h3>Bahislerim</h3>'+table(['Maç','Tahmin','Miktar','Oran','Kazanç'],D.bets.map(b=>{const m=D.matches.find(x=>x.id==b.match_id);return[tn(m.home)+' – '+tn(m.away),b.pick,b.stake,b.odd,b.won??'Bekliyor']}))
  +'<h3>En zenginler</h3>'+table(['Oyuncu','NorthCoin'],[...D.players].sort((a,b)=>b.coins-a.coins).slice(0,10).map(p=>[esc(p.rp_name),p.coins]));
}
function standings(){
 const s={};D.teams.forEach(t=>s[t.id]={n:esc(t.name),o:0,g:0,b:0,m:0,a:0,y:0,p:t.bonus||0});
 const done=finished();
 done.forEach(m=>{const sc=score(m);[m.home,m.away].forEach((id,i)=>{const x=s[id],f=sc[i],c=sc[1-i];x.o++;x.a+=f;x.y+=c;if(f>c){x.g++;x.p+=3}else if(f==c){x.b++;x.p++}else x.m++})});
 const rows=Object.values(s).sort((a,b)=>b.p-a.p||(b.a-b.y)-(a.a-a.y)||b.a-a.a);
 return table(['#','Takım','O','G','B','M','AG','YG','AV','P'],rows.map((x,i)=>[i+1,x.n,x.o,x.g,x.b,x.m,x.a,x.y,x.a-x.y,`<b>${x.p}</b>`]))
  +'<h3>Sonuçlar</h3>'+table(['Ev sahibi','Skor','Deplasman'],done.map(m=>[tn(m.home),score(m).join(' - '),tn(m.away)]));
}
const pages={
 'Puan durumu':standings,
 'Oyuncular':()=>table(['Oyuncu','Mevki','Takım','Güç',...Object.values(ATT),'Değer'],[...D.players].sort((a,b)=>value(b)-value(a)).map(p=>[esc(p.rp_name),p.position,tn(p.team_id),`<b>${power(p)}</b>`,...Object.keys(ATT).map(k=>p[k]),money(value(p))])),
 'Takımlar':()=>D.teams.map(t=>{const q=D.players.filter(p=>p.team_id==t.id);return `<h3>${esc(t.name)}: ${money(q.reduce((s,p)=>s+value(p),0))}</h3>`+table(['Oyuncu','Mevki','Güç','Değer'],q.map(p=>[esc(p.rp_name),p.position,power(p),money(value(p))]))}).join('')||'<p class="muted">Henüz takım yok.</p>',
 'Transferler':()=>table(['Tarih','Oyuncu','Eski takım','Yeni takım'],D.transfers.map(x=>[new Date(x.at).toLocaleDateString('tr'),esc(x.player),esc(x.from_team||'Serbest'),esc(x.to_team||'Serbest')])),
 'Fikstür':()=>table(['Tarih','Ev sahibi','Deplasman','1','X','2'],D.matches.filter(m=>elapsed(m)<0).map(m=>[when(m),tn(m.home),tn(m.away),m.o1,m.ox,m.o2])),
 'Gol krallığı':()=>{const ids=finished().map(m=>m.id),c={};D.goals.filter(g=>ids.includes(g.match_id)).forEach(g=>c[g.scorer]=(c[g.scorer]||0)+1);
  return table(['#','Oyuncu','Takım','Gol'],Object.entries(c).sort((a,b)=>b[1]-a[1]).map(([id,n],i)=>{const p=D.players.find(x=>x.id==id);return[i+1,esc(p?.rp_name),tn(p?.team_id),n]}))},
 'Canlı maç':live,
 'Bahis':bet,
 'Yönetim':()=>{const opt=D.teams.map(t=>`<option value="${t.id}">${esc(t.name)}</option>`).join('');
  return `<h3>Takım ekle</h3><form data-f="team"><input name="name" placeholder="Takım adı" required><button class="main">Takımı ekle</button></form>
  <h3>Otomatik fikstür (herkes herkesle)</h3><form data-f="fixture"><label>İlk hafta (boşsa yarın) <input name="at" type="datetime-local"></label><label>Hafta arası (gün) <input name="gap" type="number" min="1" value="1" style="width:80px"></label><label><input name="double" type="checkbox"> Rövanşlı</label><button class="main">Otomatik fikstür oluştur</button></form>
  <h3>Puan ekle veya sil</h3>`+D.teams.map(t=>`<form data-f="bonus" data-id="${t.id}"><b>${esc(t.name)}</b><input name="bonus" type="number" value="${t.bonus||0}" style="width:90px"><button>Kaydet</button></form>`).join('')+`
  <h3>Maç planla (saat boşsa hemen başlar)</h3><form data-f="match"><label>Ev sahibi <select name="home">${opt}</select></label><label>Deplasman <select name="away">${opt}</select></label><input name="at" type="datetime-local"><button class="main">Maçı planla</button></form>
  <h3>Oyuncu ara ve düzenle</h3><input id="search" placeholder="Oyuncu ismi yaz" value="${esc(term)}" autocomplete="off">`+D.players.map(p=>`<form data-f="player" data-id="${p.id}"><input name="rp_name" value="${esc(p.rp_name)}" minlength="3" maxlength="30" required aria-label="RP ismi"><select name="team_id"><option value="">Serbest</option>${D.teams.map(t=>`<option value="${t.id}" ${t.id==p.team_id?'selected':''}>${esc(t.name)}</option>`).join('')}</select>${Object.entries(ATT).map(([k,v])=>`<label>${v} <input name="${k}" type="number" min="1" max="99" value="${p[k]}" style="width:70px"></label>`).join('')}<button>Kaydet</button><button type="button" data-del="${p.id}">Oyuncuyu sil</button></form>`).join('')
  +'<h3>Ev sahibi ve deplasman (başlamamış maçlar)</h3>'+table(['Tarih','Ev sahibi','Deplasman',''],D.matches.filter(m=>elapsed(m)<0).map(m=>[when(m),tn(m.home),tn(m.away),`<button type="button" data-swap="${m.id}">Yer değiştir</button>`]))}
};
// Özet kartları ve renkli etiketler
function stats(){
 const c=[['Oyuncu',D.players.length,'#1668e8'],['Takım',D.teams.length,'#7b4dff'],['Toplam piyasa değeri',money(D.players.reduce((s,p)=>s+value(p),0)),'#0f9d6e'],['Canlı maç',D.matches.filter(m=>elapsed(m)>=0&&elapsed(m)<900).length,'#e0364f']];
 return `<div class="stats">${c.map(([a,b,k])=>`<div class="stat" style="--c:${k}">${a}<b>${b}</b></div>`).join('')}</div>`;
}
function paint(){
 document.querySelectorAll('#main table').forEach(t=>{
  const head=[...t.rows[0].cells].map(c=>c.textContent);
  [...t.rows].slice(1).forEach(r=>[...r.cells].forEach((c,i)=>{
   const x=c.textContent,tag=k=>c.innerHTML=`<span class="tag" style="--c:${k}">${c.innerHTML}</span>`;
   if(head[i]=='Mevki')tag(x=='KALECİ'?'#ffc83d':/BEK|STOPER/.test(x)?'#5ea8ff':/ORTA/.test(x)?'#4dffb4':'#ff7a8a');
   if(head[i]=='Güç')tag(+x>=80?'#4dffb4':+x>=65?'#8fdcff':'#c5d3ea');
   if(head[i]=='Değer')c.className='val';
  }));
 });
}
function draw(){
 $('#nav').innerHTML=Object.keys(pages).filter(k=>k!='Yönetim'||admin).map(k=>`<button class="${k==tab?'on':''}">${k}</button>`).join('')+'<button>Çıkış</button>';
 $('#main').innerHTML=stats()+`<h2>${tab}</h2>`+pages[tab]();paint();find();
}
// Tüm sorgular aynı anda gider
async function load(){
 db.rpc('settle').then();
 const r=await Promise.all([db.from('teams').select('*'),db.from('players').select('*'),db.from('bets').select('*'),
  db.from('matches').select('*').order('starts_at'),db.from('transfers').select('*').order('at',{ascending:false}),
  db.from('match_events').select('*').eq('goal',true),db.rpc('is_admin')]);
 const bad=r.find(x=>x.error);if(bad){alert(bad.error.message);throw bad.error}
 const[teams,players,bets,matches,transfers,goals,adm]=r.map(x=>x.data);
 const ids=matches.filter(m=>{const s=(Date.now()-new Date(m.starts_at))/1000;return s>=0&&s<900}).map(m=>m.id);
 const live=ids.length?(await db.from('match_events').select('*').in('match_id',ids).order('min',{ascending:false})).data||[]:[];
 D={teams,players,bets,matches,transfers,goals,live};admin=adm;
}
// Yalnızca veri değiştiyse yeniden çizer (yazdığın form silinmesin)
async function refresh(){
 const old=JSON.stringify(D),n=finished().length;await load();
 if(tab=='Canlı maç'||n!=finished().length||old!=JSON.stringify(D))draw();
}
// Daire yöntemiyle her takım her takımla eşleşir
async function fixture(v){
 let ids=D.teams.filter(t=>D.players.some(p=>p.team_id==t.id)).map(t=>t.id);
 if(ids.length<2)return alert('Oyuncusu olan en az 2 takım gerekli.');
 const first=v.at?new Date(v.at):new Date(Date.now()+864e5);
 if(first<new Date())return alert('İleri bir tarih seç.');
 if(ids.length%2)ids.push(null);
 const rounds=[];
 for(let r=0;r<ids.length-1;r++){
  rounds.push(ids.slice(0,ids.length/2).map((x,i)=>{const y=ids[ids.length-1-i];return r%2?[y,x]:[x,y]}).filter(m=>m[0]&&m[1]));
  ids.splice(1,0,ids.pop());
 }
 if(v.double)rounds.push(...rounds.map(r=>r.map(([a,b])=>[b,a])));
 let n=0;
 for(const[w,r]of rounds.entries())for(const[a,b]of r){
  const kickoff=new Date(first);kickoff.setDate(kickoff.getDate()+w*v.gap);
  const{error}=await db.rpc('schedule',{h:a,a:b,kickoff:kickoff.toISOString()});
  if(error)return alert(`${n} maç oluşturuldu, sonra durdu: ${error.message}`);
  n++;
 }
 alert(n+' maçlık fikstür oluşturuldu.');
}
// Oyuncu arama
let term='';
function find(){
 const q=term.toLocaleLowerCase('tr');
 document.querySelectorAll('form[data-f=player]').forEach(f=>f.hidden=!f.elements.rp_name.defaultValue.toLocaleLowerCase('tr').includes(q));
}
$('#main').oninput=e=>{if(e.target.id=='search'){term=e.target.value;find()}};
$('#main').onclick=async e=>{
 const{del,swap}=e.target.dataset;let q;
 if(del&&confirm('Oyuncu ve hesabı kalıcı olarak silinsin mi?'))q=db.rpc('delete_player',{p:del});
 if(swap&&confirm('Yer değiştirilsin mi? Bu maça yapılan bahisler iade edilir.'))q=db.rpc('swap_match',{m:+swap});
 if(!q)return;
 const{error}=await q;if(error)return alert(error.message);await load();draw();
};
$('#nav').onclick=async e=>{if(e.target.tagName!='BUTTON')return;const k=e.target.textContent;if(k=='Çıkış'){await db.auth.signOut();return location.reload()}tab=k;draw();refresh()};
$('#main').onsubmit=async e=>{e.preventDefault();const f=e.target,v=Object.fromEntries(new FormData(f));let q;
 if(f.dataset.f=='team')q=db.from('teams').insert(v);
 if(f.dataset.f=='player'){v.team_id=v.team_id||null;q=db.from('players').update(v).eq('id',f.dataset.id)}
 if(f.dataset.f=='match')q=db.rpc('schedule',{h:v.home,a:v.away,kickoff:(v.at?new Date(v.at):new Date()).toISOString()});
 if(f.dataset.f=='bonus')q=db.from('teams').update({bonus:+v.bonus}).eq('id',f.dataset.id);
 if(f.dataset.f=='fixture'){f.querySelector('button').disabled=true;await fixture(v);await load();return draw()}
 if(f.dataset.f=='bet')q=db.rpc('place_bet',{m:f.dataset.id,p:v.p,amount:+v.amount});
 const{error}=await q;if(error)return alert(error.message);await load();alert('Kaydedildi.');draw();
};
$('#login').onsubmit=async e=>{e.preventDefault();const{error}=await db.auth.signInWithPassword(Object.fromEntries(new FormData(e.target)));error?alert('Giriş yapılamadı: '+error.message):start()};
$('#signup').onsubmit=async e=>{e.preventDefault();const v=Object.fromEntries(new FormData(e.target));
 const{data,error}=await db.auth.signUp({email:v.email,password:v.password,options:{data:{rp_name:v.rp.trim(),position:v.pos},emailRedirectTo:location.href}});
 if(error)return alert('Kayıt olunamadı (RP ismi alınmış olabilir): '+error.message);
 data.session?start():alert('E-postana gelen onay bağlantısına tıkla, sonra giriş yap.');
};
let uid;
async function start(){
 const{data}=await db.auth.getSession(),s=data.session;
 $('#auth').hidden=!!s;$('#main').hidden=true;$('#profile').hidden=true;
 if(!s)return;
 uid=s.user.id;const meta=s.user.user_metadata;
 let{data:me}=await db.from('players').select('id').eq('id',uid).maybeSingle();
 if(!me&&meta.rp_name)me=!(await db.rpc('register',{rp:meta.rp_name,pos:meta.position})).error;
 if(!me){$('#profile').hidden=false;return}
 $('#main').hidden=false;$('#main').innerHTML='<p class="muted">Yükleniyor…</p>';await load();draw();
}
$('#toggle').onclick=e=>{const f=$('#signup');f.hidden=!f.hidden;e.target.setAttribute('aria-expanded',!f.hidden)};
$('#discord').onclick=()=>db.auth.signInWithOAuth({provider:'discord',options:{redirectTo:location.origin+location.pathname}});
$('#profile').onsubmit=async e=>{e.preventDefault();const v=Object.fromEntries(new FormData(e.target)),{error}=await db.rpc('register',v);error?alert('Profil oluşturulamadı (isim alınmış olabilir): '+error.message):start()};
document.querySelectorAll('[name=pos]').forEach(e=>e.innerHTML='<option value="">Mevki seç</option>'+POS.map(p=>`<option>${p}</option>`).join(''));
let tick=0;
setInterval(()=>{tick++;if(!$('#main').hidden&&!document.hidden&&(tab=='Canlı maç'?tick%2==0:tick%15==0))refresh()},1000);
start();
</script></body></html>
