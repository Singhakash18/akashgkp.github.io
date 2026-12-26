# akashgkp.github.io
I design a game using Gorakhpur city
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Gorakhpur: Apna Shahar</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Baloo+2:wght@500;700;800&display=swap');
:root{--yellow:#ffcf1a;--ink:#14161f;--red:#d7263d;--green:#127a5a;--cream:#fff8e1;color-scheme:dark;box-sizing:border-box;padding:env(safe-area-inset-top,0) 0 env(safe-area-inset-bottom,0)}
*{box-sizing:inherit;margin:0;-webkit-user-select:none;user-select:none}
html,body{height:100%}
body{display:flex;flex-direction:column;background:var(--ink);color:var(--cream);font:700 15px 'Baloo 2',system-ui,sans-serif}
header,footer{padding:8px 10px;display:flex;gap:8px;flex-wrap:wrap;align-items:center;justify-content:space-between;background:var(--ink)}
header{border-bottom:5px solid var(--yellow)}
footer{border-top:5px solid var(--yellow)}
canvas{flex:1;min-height:0;width:100%;touch-action:none;display:block}
button,select{font:inherit;padding:7px 13px;border:0;border-radius:10px;background:var(--cream);color:var(--ink);box-shadow:0 4px 0 #9b8a55;cursor:pointer}
button:active{transform:translateY(3px);box-shadow:0 1px 0 #9b8a55}
button:focus-visible,select:focus-visible{outline:3px solid #4cc9f0;outline-offset:2px}
button.on{background:var(--red);color:#fff;box-shadow:0 4px 0 #84101f}
#start,#go{background:var(--yellow);box-shadow:0 4px 0 #a87f00}
select{max-width:100%}
#stat{font-size:20px;color:var(--yellow);font-variant-numeric:tabular-nums}
#msg{width:100%;min-height:2.8em;padding:4px 10px;border-radius:8px;background:var(--green);color:#fff}
.pad{display:grid;grid-template-columns:repeat(3,54px);gap:5px;touch-action:none}
.pad button{height:44px;padding:0;border-radius:50%/40%}
.over{position:fixed;inset:0;display:flex;flex-direction:column;gap:14px;align-items:center;justify-content:center;text-align:center;padding:24px;background:rgba(12,14,24,.9);z-index:5;overflow:auto}
.over[hidden],#guide[hidden]{display:none}
.over p{max-width:34em}
.over h1{background:var(--yellow);color:var(--ink);padding:10px 34px;border:6px solid var(--ink);outline:4px solid var(--yellow);border-radius:6px;font-size:clamp(32px,9vw,68px);font-weight:800;line-height:1.2}
#go{font-size:24px;padding:8px 56px}
#big{width:min(100%,100vh);max-height:72%;object-fit:contain;flex:none;border:5px solid var(--yellow);border-radius:12px}
#map{position:fixed;right:8px;width:160px;height:112px;border:4px solid var(--yellow);border-radius:14px;pointer-events:none}
#guide{position:fixed;left:8px;max-width:calc(100% - 190px);padding:8px 14px;border-radius:10px;background:var(--green);border:3px solid #fff;font-size:17px;pointer-events:none}
</style>
</head>
<body>
<header><select id="task" aria-label="Choose task"></select><span id="stat"></span><div id="msg">Choose a task and press Start.</div></header>
<canvas id="c"></canvas>
<div id="guide" hidden></div>
<canvas id="map" width="200" height="140"></canvas>
<div class="over" id="full" hidden><canvas id="big" width="1000" height="700"></canvas><p>Map and game by Akash Singh</p><button id="close">Close map</button></div>
<div class="over" id="intro"><h1>गोरखपुर<br>Apna Shahar</h1><p><b>Created by Akash Singh</b></p><p>Ride, drive, race, deliver chai and talk your way past the traffic police. Finish each level to unlock the next, and follow the orange route.</p><button id="go">Play</button></div>
<div class="over" id="ask" hidden><p id="q"></p><button id="o1"></button><button id="o2"></button></div>
<footer>
<div style="width:100%;text-align:center">Game by Akash Singh</div>
<div><button data-m="walk" class="on">🚶 Walk</button> <button data-m="bike">🏍️ Bike</button> <button data-m="car">🚗 Car</button> <button id="start">Start task</button> <button id="mapbtn">🗺️ Map</button> <select id="see" aria-label="See a place"></select></div>
<div class="pad"><span></span><button data-k="up">▲</button><span></span><button data-k="left">◀</button><button data-k="down">▼</button><button data-k="right">▶</button></div>
</footer>
<script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
<script>
const $=id=>document.getElementById(id),c=$('c');
const P={rail:[900,610,'Railway Station','🚉'],math:[450,150,'Gorakhnath Mandir','🛕'],med:[1010,150,'BRD Medical College','🏥'],gol:[900,800,'Golghar Market','🛍️'],gita:[150,850,'Gita Press','📚'],uni:[1120,610,'DDU University','🎓'],air:[1870,600,'Airport','✈️'],moh:[1620,600,'Mohaddipur','🏘️'],mall:[1350,820,'City Mall','🏬'],asur:[1350,150,'Asuran Chowk','🚓'],tara:[1150,1085,'Taramandal','🔭'],acad:[950,1210,'Central Academy School','🏫'],radi:[1630,325,'Radisson Hotel','🏨'],nauk:[1500,1095,'Naukayan, Ramgarh Tal','⛵']};
const HY=[250,700,1150],VX=[250,750,1250,1750],SIG=[[750,700],[1250,700],[1250,250],[750,1150]];
const TASKS=[
 ['Bike ride to the mandir','bike',['rail','math'],50,100],
 ['Car: airport to station','car',['air','rail'],50,150],
 ['Shopping trip','any',['gol','gita','mall'],80,200],
 ['Walk to Gorakhnath Mandir','walk',['asur','math'],60,100],
 ['Food delivery by bike','bike',['gol','uni','med'],60,180],
 ['Traffic police test (no red lights)','car',['asur','moh'],60,200],
 ['Boating on Ramgarh Tal','walk',['nauk'],90,250],
 ['Chai delivery round','any',['gol','rail','uni','mall'],90,220],
 ['Race: Golghar to Airport','bike',['gol','air'],60,300],
 ['School run and Taramandal visit','any',['acad','tara'],80,180]];
let level=1;try{level=Math.min(TASKS.length,+localStorage.getItem('gkpLevel')||1)}catch(e){}
function levels(sel){$('task').length=0;TASKS.forEach((t,i)=>{const o=new Option(`${i<level?'':'🔒 '}Level ${i+1}: ${t[0]}`,i);o.disabled=i>=level;$('task').add(o)});$('task').value=sel}
levels(level-1);
// shortest way along the roads from (ax,ay) to (bx,by)
function route(ax,ay,bx,by){
 const snap=(px,py)=>{let best,d=1e9;HY.forEach(r=>{if(Math.abs(py-r)<d){d=Math.abs(py-r);best=[px,r]}});VX.forEach(r=>{if(Math.abs(px-r)<d){d=Math.abs(px-r);best=[r,py]}});return best};
 const A=snap(ax,ay),B=snap(bx,by),N=[A,B];VX.forEach(v=>HY.forEach(h=>N.push([v,h])));
 const E=N.map(()=>[]);[[0,HY],[1,VX]].forEach(([k,lines])=>lines.forEach(r=>{const on=N.map((p,i)=>i).filter(i=>N[i][1-k]===r).sort((i,j)=>N[i][k]-N[j][k]);
  for(let n=1;n<on.length;n++){const i=on[n-1],j=on[n],d=N[j][k]-N[i][k];E[i].push([j,d]);E[j].push([i,d])}}));
 const D=N.map(()=>1e9),from=[],done=[];D[0]=0;
 for(;;){let u=-1;D.forEach((d,i)=>{if(!done[i]&&d<1e9&&(u<0||d<D[u]))u=i});if(u<0||u===1)break;done[u]=1;E[u].forEach(([v,d])=>{if(D[u]+d<D[v]){D[v]=D[u]+d;from[v]=u}})}
 const path=[[bx,by]];for(let i=1;i!==undefined;i=from[i])path.unshift(N[i]);path.unshift([ax,ay]);return path}
const goal=()=>run&&(mode==='boat'?lotus[0]:P[run.t[2][run.i]]);
const way=()=>{const t=goal();return !t?[]:mode==='boat'?[[x,y],t]:route(x,y,t[0],t[1])};
function line(m,k,path){if(!path.length)return;m.strokeStyle='#ff9500';m.lineWidth=5;m.beginPath();path.forEach((p,i)=>m[i?'lineTo':'moveTo'](p[0]*k,p[1]*k));m.stroke()}
$('go').onclick=()=>$('intro').hidden=true;
let paused=false,rival=null;
function ask(q,a1,f1,a2,f2){paused=true;keys={};$('q').textContent=q;[['o1',a1,f1],['o2',a2,f2]].forEach(([id,t,fn])=>{$(id).textContent=t;$(id).onclick=()=>{$(id).blur();paused=false;$('ask').hidden=true;fn()}});$('ask').hidden=false}
const pay=n=>{money=Math.max(0,money-n);save()};
let money=500;try{money=+(localStorage.getItem('gkpMoney')??500)}catch(e){}
let x=900,y=700,a=0,mode='walk',run=null,keys={},clock=0,inSig=false,lotus=[];
const say=s=>$('msg').textContent=s;
const save=()=>{try{localStorage.setItem('gkpMoney',money)}catch(e){}};
const red=()=>clock%10<4;
const inLake=(px,py)=>((px-1500)/200)**2+((py-925)/150)**2<1;
const onRoad=(px,py)=>HY.some(r=>Math.abs(py-r)<45&&px>0&&px<2000)||VX.some(r=>Math.abs(px-r)<45&&py>0&&py<1400);
const near=(px,py)=>Object.values(P).some(p=>Math.hypot(px-p[0],py-p[1])<70);
function setMode(m){
 if(mode==='boat')return;
 if(m!=='walk'&&!onRoad(x,y)&&!near(x,y)){say('Walk to a road first to take your vehicle.');return}
 mode=m;document.querySelectorAll('[data-m]').forEach(b=>b.classList.toggle('on',b.dataset.m===m));
}
document.querySelectorAll('[data-m]').forEach(b=>b.onclick=()=>setMode(b.dataset.m));
$('start').onclick=()=>{
 const t=TASKS[$('task').value];
 if(mode==='boat'){mode='walk';x=1520;y=1100}
 run={t,i:0,left:t[3]};rival=null;lotus=[];
 say(`Go to ${P[t[2][0]][2]}. ${t[1]==='any'?'Use any way you like.':'You must '+(t[1]==='walk'?'walk.':'use the '+t[1]+'.')}`);
 $('start').blur();
};
function end(ok,text){
 if(ok){money+=run.t[4];const i=TASKS.indexOf(run.t);if(i===level-1&&level<TASKS.length){level++;try{localStorage.setItem('gkpLevel',level)}catch(e){}text+=` Level ${level} unlocked.`}levels(Math.min(i+1,level-1))}
 if(mode==='boat'){mode='walk';x=1520;y=1100;setMode('walk')}
 run=null;rival=null;lotus=[];save();say(text);
}
const K={ArrowUp:'up',ArrowDown:'down',ArrowLeft:'left',ArrowRight:'right',w:'up',s:'down',a:'left',d:'right'};
onkeydown=e=>{const k=K[e.key];if(k){keys[k]=1;e.preventDefault()}};
onkeyup=e=>{delete keys[K[e.key]]};
onblur=()=>keys={};
document.querySelectorAll('[data-k]').forEach(b=>{
 b.onpointerdown=e=>{e.preventDefault();keys[b.dataset.k]=1};
 b.onpointerup=b.onpointerleave=b.onpointercancel=()=>delete keys[b.dataset.k];
});
function openMap(){
 const m=$('big').getContext('2d');m.fillStyle='#e8efd8';m.fillRect(0,0,1000,700);
 m.fillStyle='#7cc4e0';m.beginPath();m.ellipse(750,462,100,75,0,0,7);m.fill();
 m.fillStyle='#6b6f78';HY.forEach(r=>m.fillRect(0,r/2-14,1000,28));VX.forEach(r=>m.fillRect(r/2-14,0,28,700));
 m.textAlign='center';m.font='bold 17px system-ui';
 Object.values(P).forEach(([px,py,n,ic])=>{m.fillStyle='#111';m.font='24px system-ui';m.fillText(ic,px/2,py/2+8);m.font='bold 17px system-ui';m.lineWidth=4;m.strokeStyle='#fff';m.strokeText(n,px/2,py/2+28,180);m.fillText(n,px/2,py/2+28,180)});
 line(m,.5,way());const t=goal();if(t){m.strokeStyle='#d00';m.lineWidth=5;m.beginPath();m.arc(t[0]/2,t[1]/2,22,0,7);m.stroke()}
 m.fillStyle='#d00';m.beginPath();m.arc(x/2,y/2,10,0,7);m.fill();m.fillText('You',x/2,y/2-16);
 paused=true;keys={};$('full').hidden=false}
const closeMap=()=>{$('full').hidden=true;paused=!$('ask').hidden};
$('mapbtn').onclick=()=>{$('mapbtn').blur();openMap()};$('close').onclick=closeMap;
addEventListener('keydown',e=>{if(e.key==='m'&&$('ask').hidden&&$('intro').hidden)$('full').hidden?openMap():closeMap()});
function update(dt){
 if(paused||!$('intro').hidden)return;
 if(rival){const p=rival.path[0],d=Math.hypot(p[0]-rival.x,p[1]-rival.y),m=170*dt;
  if(d<=m){rival.x=p[0];rival.y=p[1];rival.path.shift();if(!rival.path.length)end(false,'The rival reached first. Try the race again.')}
  else{rival.x+=(p[0]-rival.x)/d*m;rival.y+=(p[1]-rival.y)/d*m}}
 clock+=dt;
 const turn=!!keys.right-!!keys.left,thr=(keys.up?1:0)-(keys.down?.6:0);
 a+=turn*(mode==='walk'?3:2.2)*dt;
 if(thr){
  const v={walk:90,bike:220,car:260,boat:120}[mode]*dt*thr;
  const ok=(px,py)=>px>20&&px<1980&&py>20&&py<1380&&(mode==='boat'?inLake(px,py):mode==='walk'?!inLake(px,py):onRoad(px,py)||near(px,py));
  const nx=x+Math.cos(a)*v,ny=y+Math.sin(a)*v;
  if(ok(nx,y))x=nx;
  if(ok(x,ny))y=ny;
 }
 const s=SIG.some(q=>Math.abs(x-q[0])<45&&Math.abs(y-q[1])<45);
 if(s&&!inSig&&red()&&(mode==='bike'||mode==='car')){
  if(run&&run.t[0].startsWith('Traffic'))pay(100);
  if(run&&run.t[0].startsWith('Traffic'))end(false,'🚓 Red light jumped. Test failed, ₹100 fine.');
  else ask('👮 Traffic police: "Ruko bhaiya! Red light dikhi nahi?"','Pay ₹100 fine',()=>{pay(100);say('Fine paid. Drive safe.')},'Argue: "Sir, light peeli thi!"',()=>{if(Math.random()<.4)say('👮 "Theek hai, is baar chhod rahe hain."');else{pay(200);say('👮 "Bahas karoge? Ab ₹200 do." Fine ₹200.')}});
 }
 inSig=s;
 if(!run)return;
 run.left-=dt;
 if(run.left<=0)return end(false,'Time is up. Press Start task to try again.');
 if(mode==='boat'){
  lotus=lotus.filter(l=>Math.hypot(x-l[0],y-l[1])>30);
  if(!lotus.length)end(true,`All lotus collected. You earned ₹${run.t[4]}.`);
  return;
 }
 const t=run.t,p=P[t[2][run.i]];
 if(Math.hypot(x-p[0],y-p[1])<60&&(t[1]==='any'||t[1]===mode)){
  run.i++;
  if(t[0].startsWith('Race')&&run.i===1)rival={x:900,y:722,path:[[1750,722],[1750,600],[1870,600]]};
  if(p===P.nauk){mode='boat';x=1500;y=1040;lotus=[[1400,900],[1600,880],[1500,820],[1360,960],[1620,980]];say('You are in the boat. Collect all 5 lotus flowers.')}
  else if(run.i===t[2].length)end(true,`Task complete. You earned ₹${t[4]}.`);
  else say(`Done. Now go to ${P[t[2][run.i]][2]}.`);
 }
}
const T=THREE,R=new T.WebGLRenderer({canvas:c,antialias:true}),S=new T.Scene(),C=new T.PerspectiveCamera(62,1,1,3000);
R.setPixelRatio(Math.min(devicePixelRatio,2));R.shadowMap.enabled=true;R.shadowMap.type=T.PCFSoftShadowMap;R.outputEncoding=T.sRGBEncoding;
S.background=new T.Color('#b9d3e8');S.fog=new T.Fog('#b9d3e8',500,1500);
S.add(new T.HemisphereLight('#cfe4ff','#5a4632',.75));
const sun=new T.DirectionalLight('#fff4e0',.95);sun.castShadow=true;sun.shadow.mapSize.set(2048,2048);
Object.assign(sun.shadow.camera,{left:-450,right:450,top:450,bottom:-450,far:1500});S.add(sun,sun.target);
const mat=(col,o={})=>new T.MeshStandardMaterial({color:col,roughness:.8,...o});
function add(geo,m,px,py,pz,par=S){const o=new T.Mesh(geo,m);o.position.set(px,py,pz);o.castShadow=o.receiveShadow=true;par.add(o);return o}
const box=(w,h,d,col,px,py,pz,par,o)=>add(new T.BoxGeometry(w,h,d),mat(col,o),px,py,pz,par);
const cyl=(r,h,col,px,py,pz,par,r2=r)=>add(new T.CylinderGeometry(r,r2,h,14),mat(col),px,py,pz,par);
const flat=(w,d,col,px,pz,h)=>{const o=box(w,1,d,col,px,h,pz);o.castShadow=false;return o};
function grain(o,n){const k=document.createElement('canvas');k.width=k.height=128;const q=k.getContext('2d');q.fillStyle='#fff';q.fillRect(0,0,128,128);for(let i=0;i<2600;i++){const v=150+Math.random()*105|0;q.fillStyle=`rgb(${v},${v},${v})`;q.fillRect(Math.random()*128,Math.random()*128,2,2)}
 const t=new T.CanvasTexture(k);t.wrapS=t.wrapT=T.RepeatWrapping;t.repeat.set(o.geometry.parameters.width/n,o.geometry.parameters.depth/n);o.material.map=t}
const ground=flat(2600,2000,'#6f8f4e',1000,700,-1);grain(ground,90);
HY.forEach(r=>{flat(2000,112,'#b9aa93',1000,r,0);grain(flat(2000,90,'#4a4b4f',1000,r,.4),60);[-40,40].forEach(o=>flat(2000,1.5,'#d8d8d0',1000,r+o,1.3))});
VX.forEach(r=>{flat(112,1400,'#b9aa93',r,700,.2);grain(flat(90,1400,'#4a4b4f',r,700,.6),60);[-40,40].forEach(o=>flat(1.5,1400,'#d8d8d0',r+o,700,1.4))});
for(let i=10;i<2000;i+=60)HY.forEach(r=>{if(!VX.some(v=>Math.abs(i-v)<60))flat(28,3,'#f4d35e',i,r,1)});
for(let i=10;i<1400;i+=60)VX.forEach(r=>{if(!HY.some(v=>Math.abs(i-v)<60))flat(3,28,'#f4d35e',r,i,1.2)});
const lake=add(new T.CircleGeometry(1,64),mat('#3f8f5a',{metalness:.5,roughness:.15}),1500,1.5,925);lake.rotation.x=-Math.PI/2;lake.scale.set(200,150,1);
function windows(col){const k=document.createElement('canvas');k.width=k.height=256;const q=k.getContext('2d');q.scale(4,4);q.fillStyle=col;q.fillRect(0,0,64,64);
 for(let i=6;i<64;i+=20)for(let j=6;j<64;j+=20){q.fillStyle=(i+j)%40===12?'#ffe9a8':'#3d5366';q.fillRect(i,j,12,13)}
 const t=new T.CanvasTexture(k);t.encoding=T.sRGBEncoding;t.anisotropy=8;return new T.MeshStandardMaterial({map:t,roughness:.8})}
const walls=['#d9a066','#e8d8b8','#b5654a','#8fa6b8','#e0b7a0'].map(windows);
for(let i=60;i<2000;i+=85)for(let j=60;j<1400;j+=85){
 if([-35,0,35].some(o=>onRoad(i+o,j)||onRoad(i,j+o))||near(i,j)||near(i,j+40)||inLake(i,j)||inLake(i-40,j)||inLake(i+40,j)||inLake(i,j-40))continue;
 if(i>790&&i<1200&&((j>420&&j<660)||(j>750&&j<920)))continue;
 if(i>860&&i<1240&&((j>960&&j<1120)||(j>1180&&j<1340)))continue;
 if((i>360&&i<540&&j<160)||(i>800&&i<1100&&j>1180)||(i>1540&&i<1710&&j>340&&j<470))continue;
 const n=(i*7+j*3)%11;
 if(n<3){cyl(4,24,'#6b4a2b',i,12,j);add(new T.IcosahedronGeometry(22,1),mat('#3f7d3a',{flatShading:true}),i,38,j)}
 else{const h=34+n*9;add(new T.BoxGeometry(48,h,48),walls[n%5],i,h/2,j);box(52,4,52,'#7a5c4a',i,h+2,j);[-25,25].forEach(o=>{box(2,6,52,'#d8c8b0',i+o,h+7,j);box(52,6,2,'#d8c8b0',i,h+7,j+o)});
  cyl(7,11,'#1c1c1e',i-12,h+10,j-10);[-25,25].forEach(o=>{box(10,18,1,'#5a3420',i,9,j+o);box(18,2,8,'#8d5b3f',i,21,j+o)});box(58,7,2,'#c9b79c',i,3.5,j+33)}}
function label(t,px,py,pz){const k=document.createElement('canvas');k.width=512;k.height=80;const q=k.getContext('2d');q.fillStyle='rgba(29,43,83,.85)';q.fillRect(0,0,512,80);q.fillStyle='#fff';q.font='bold 40px system-ui';q.textAlign='center';q.fillText(t,256,54,500);
 const o=new T.Sprite(new T.SpriteMaterial({map:new T.CanvasTexture(k)}));o.scale.set(100,16,1);o.position.set(px,py,pz);S.add(o)}
for(const k in P){const[px,pz,n]=P[k];label(n,px,85,pz);
 if(k==='math'){}
 else if(k!=='nauk'&&k!=='rail'&&k!=='gol'&&k!=='tara'&&k!=='acad'&&k!=='radi'){const col={rail:'#a63d2f',med:'#f1f1f1',mall:'#5b8fb9',air:'#c9d1d9'}[k]||'#d4a373';box(66,36,26,col,px,18,pz-38);box(72,5,32,'#6d2e1f',px,38,pz-38)}}
const sig=SIG.map(([px,pz])=>{cyl(3,60,'#222',px+52,30,pz-52);const l=add(new T.SphereGeometry(8),new T.MeshBasicMaterial(),px+52,64,pz-52);
 const cop=new T.Group();S.add(cop);cop.position.set(px-56,0,pz-56);cyl(5,18,'#c2a878',0,9,0,cop);add(new T.SphereGeometry(4),mat('#e0ac69'),0,22,0,cop);cyl(5,3,'#fff',0,27,0,cop);return l});
const G={walk:new T.Group(),bike:new T.Group(),car:new T.Group(),boat:new T.Group()};Object.values(G).forEach(o=>S.add(o));
function person(par,h){[-3,3].forEach(z=>box(4,10,4,'#1d2b53',0,h+5,z,par));box(7,12,12,'#e63946',0,h+16,0,par);add(new T.SphereGeometry(5),mat('#c68642'),0,h+27,0,par)}
const wheel=(par,px,pz,r)=>{const w=cyl(r,5,'#111',px,r,pz,par);w.rotation.x=Math.PI/2};
person(G.walk,0);
person(G.walk,0);
const chrome={metalness:.9,roughness:.25},black={metalness:.6,roughness:.3};
[-17,17].forEach(px=>{add(new T.TorusGeometry(8,2.2,10,24),mat('#111'),px,10,0,G.bike);add(new T.TorusGeometry(5.8,.7,6,24),mat('#ddd',chrome),px,10,0,G.bike);
 for(let i=0;i<4;i++)box(11,.5,.5,'#bbb',px,10,0,G.bike,chrome).rotation.z=i*Math.PI/4;
 add(new T.TorusGeometry(10.5,1.2,6,16,Math.PI*.7),mat('#0d0d10',black),px,10,0,G.bike).rotation.z=.45});
const tank=add(new T.SphereGeometry(6,20,14),mat('#0d0d10',black),4,20,0,G.bike);tank.scale.set(1.6,.85,1);
box(17,3,7,'#3a2416',-9,20,0,G.bike);box(11,9,8,'#888',1,11,0,G.bike,chrome);box(9,6,9,'#222',-7,13,0,G.bike);
const pipe=cyl(1.6,28,'#ddd',-9,7,6,G.bike);pipe.rotation.z=Math.PI/2;pipe.material=mat('#ddd',chrome);
[-3,3].forEach(z=>box(1.6,22,1.6,'#ccc',14,19,z,G.bike,chrome).rotation.z=.38);
add(new T.SphereGeometry(3.8,16,12),mat('#ddd',chrome),13,27,0,G.bike);box(1.5,1.5,18,'#222',8,29,0,G.bike);
[-5,5].forEach(z=>box(5,13,3,'#17171a',-1,15,z,G.bike));person(G.bike,8);add(new T.SphereGeometry(5.6,16,12),mat('#111',black),0,36,0,G.bike);
const paint={metalness:.6,roughness:.25};
box(56,12,28,'#c1121f',0,12,0,G.car,paint);box(30,11,25,'#c1121f',-5,23,0,G.car,paint);box(31,8,26,'#1b263b',-5,23,0,G.car,paint);
[-18,18].forEach(px=>[-14,14].forEach(pz=>wheel(G.car,px,pz,7)));[-9,9].forEach(z=>{box(2,4,5,'#fff6c2',28,13,z,G.car);box(2,4,5,'#ff2020',-28,13,z,G.car)});
box(54,9,26,'#8a5a2b',0,6,0,G.boat);person(G.boat,5);
function board(t,px,py,pz,w,bg,fg){const k=document.createElement('canvas');k.width=512;k.height=64;const q=k.getContext('2d');q.fillStyle=bg;q.fillRect(0,0,512,64);q.fillStyle=fg;q.font='bold 40px system-ui';q.textAlign='center';q.fillText(t,256,46,495);
 const m=new T.MeshBasicMaterial({map:new T.CanvasTexture(k)});add(new T.PlaneGeometry(w,w/8),m,px,py,pz+.2);add(new T.PlaneGeometry(w,w/8),m,px,py,pz-.2).rotation.y=Math.PI}
// Railway station: facade, arches, clock tower, platform, tracks and train
box(220,48,40,'#e9cf9f',920,24,550);box(228,6,48,'#9b2c1f',920,51,550);
for(let px=830;px<=1010;px+=30){if(Math.abs(px-920)<20)continue;box(14,24,2,'#4a2c22',px,12,571);const o=cyl(7,2,'#4a2c22',px,24,571);o.rotation.x=Math.PI/2}
box(44,80,46,'#b5452f',920,40,551);add(new T.ConeGeometry(34,26,4),mat('#7a1f16'),920,93,551).rotation.y=Math.PI/4;
box(24,34,3,'#3b221a',920,17,575);const dial=cyl(11,2,'#fff',920,66,575);dial.rotation.x=Math.PI/2;box(2,9,1,'#111',920,70,577);box(7,2,1,'#111',923,66,577);
board('गोरखपुर जंक्शन  GORAKHPUR JN',920,44,576,170,'#ffd60a','#111');
flat(370,30,'#a8a29a',1005,505,2);
for(let px=830;px<=1180;px+=50){box(3,30,3,'#555',px,15,505)}box(370,3,36,'#c44536',1005,31,505);
flat(370,34,'#6b5d52',1005,465,1);[456,474].forEach(z=>box(370,2,2,'#c9ced6',1005,3,z,S,{metalness:.8}));
for(let px=825;px<1190;px+=12)flat(4,28,'#3e2c20',px,465,1.6);
for(let i=0;i<4;i++){const px=860+i*84;box(78,24,22,i?'#1d4e89':'#b23a48',px,19,465);box(70,8,23,'#dbe9f4',px,23,465);box(80,4,20,'#aab',px,33,465);[-28,28].forEach(o=>{const w=cyl(5,24,'#111',px+o,6,465);w.rotation.x=Math.PI/2})}
// Station Road: name boards, street lamps and e-rickshaws
[840,1150].forEach(px=>{cyl(2,30,'#888',px,15,642);board('स्टेशन रोड  Station Road',px,34,642,90,'#0b6e4f','#fff')});
for(let px=330;px<1980;px+=130){if(VX.some(v=>Math.abs(px-v)<70))continue;cyl(1.5,44,'#444',px,22,752);box(3,2,14,'#444',px,44,745);add(new T.SphereGeometry(3.5),new T.MeshBasicMaterial({color:'#fff1b0'}),px,42,739)}
[830,975,1030,1140].forEach(px=>{const z=650;box(24,5,15,'#2a9d8f',px,8,z);box(17,11,14,'#1b263b',px-2,16,z);box(22,3,17,'#ffd60a',px-1,23,z);[[-8,-8],[-8,8],[10,0]].forEach(([o,q])=>wheel({add:m=>{m.position.x+=px;m.position.z+=z;S.add(m)}},o,q,4))});
// Golghar market: shops with awnings and Hindi signboards, plus shoppers
['मिठाई भंडार','कपड़ा घर','जूता महल','मोबाइल शॉप','किताब घर','चाट कॉर्नर'].forEach((n,i)=>{const px=815+i*56+(i>2?20:0),z=870,col=['#e76f51','#2a9d8f','#e9c46a','#8e7dbe','#5b8fb9','#d62828'][i];
 box(52,38+i%3*8,34,'#f1dcc0',px,19+i%3*4,z);box(40,18,2,'#3a2a20',px,9,z-18);
 const aw=box(52,2,18,col,px,23,z-25);aw.rotation.x=-.3;board(n,px,33,z-18,50,col,'#fff');
 cyl(3,12,col,px+8,6,z-36);add(new T.SphereGeometry(3.5),mat('#c68642'),px+8,16,z-36)});
board('गोलघर बाज़ार  Golghar Bazar',915,70,868,150,'#7b2cbf','#fff');
const traffic=[...Array(24)].map((_,i)=>{const h=i%2===0,line=h?HY[(i>>1)%3]:VX[(i>>1)%4],d=(i>>2)%2?1:-1,o=new T.Group(),kind=i%3,col=['#f4f4f2','#9aa0a6','#1f4e8c','#7b1f24','#222428'][i%5];S.add(o);
 if(kind===0){box(46,10,24,col,0,11,0,o,paint);box(26,10,22,'#1b263b',-3,21,0,o,paint);box(22,2,23,col,-3,27,0,o,paint);[-14,14].forEach(p=>[-12,12].forEach(z=>wheel(o,p,z,6)))}
 else if(kind===1){box(30,9,20,'#1f7a4d',0,9,0,o);box(24,12,19,'#222',-2,19,0,o);box(30,3,22,'#f2c200',-1,27,0,o);wheel(o,13,0,5);[-10,10].forEach(z=>wheel(o,-10,z,5))}
 else{wheel(o,-10,0,6);wheel(o,10,0,6);box(18,6,5,col,0,10,0,o,paint);box(6,13,9,'#3b4a5a',-2,21,0,o);add(new T.SphereGeometry(4),mat('#222'),-1,32,0,o)}
 return{o,h,line,d,p:(i*263)%(h?2000:1400),v:70+(i*17)%50}});
function moveTraffic(dt){traffic.forEach(t=>{const len=t.h?2000:1400,lane=t.line+(t.h?-22:22)*t.d,px=t.h?t.p:lane,pz=t.h?lane:t.p;
 const ahead=(qx,qz,lo,hi)=>{const f=((t.h?qx:qz)-t.p)*t.d,side=Math.abs((t.h?qz:qx)-lane);return side<20&&f>lo&&f<hi};
 const stop=(red()&&SIG.some(q=>ahead(t.h?q[0]:lane,t.h?lane:q[1],55,75)))||ahead(x,y,0,55)||traffic.some(u=>u!==t&&ahead(u.o.position.x,u.o.position.z,0,60));
 if(!stop)t.p=(t.p+t.v*t.d*dt+len)%len;
 t.o.position.set(px,1,pz);t.o.rotation.y=t.h?(t.d>0?0:Math.PI):-t.d*Math.PI/2})}
SIG.forEach(([px,pz])=>{for(let k=-36;k<=36;k+=12){[-56,56].forEach(o=>{flat(14,6,'#eee',px+o,pz+k,1.6);flat(6,14,'#eee',px+k,pz+o,1.7)})}});
const foe=new T.Group();S.add(foe);wheel(foe,-13,0,8);wheel(foe,13,0,8);box(24,8,7,'#1d4ed8',0,14,0,foe);box(8,16,11,'#111',-3,26,0,foe);add(new T.SphereGeometry(5),mat('#d00'),-2,39,0,foe);
const mc=$('map').getContext('2d');
function mini(tg){mc.fillStyle='#31402c';mc.fillRect(0,0,200,140);mc.fillStyle='#2f7fa8';mc.beginPath();mc.ellipse(150,92,20,15,0,0,7);mc.fill();mc.fillStyle='#bbb';HY.forEach(r=>mc.fillRect(0,r/10-3,200,6));VX.forEach(r=>mc.fillRect(r/10-3,0,6,140));
 line(mc,.1,way());
 const dot=(px,py,col,r)=>{mc.fillStyle=col;mc.beginPath();mc.arc(px/10,py/10,r,0,7);mc.fill()};
 Object.values(P).forEach(p=>dot(p[0],p[1],'#fff3d6',3));if(tg)dot(tg[0],tg[1],'#ffd60a',6);if(rival)dot(rival.x,rival.y,'#3b82f6',5);dot(x,y,'#ff2d2d',5)}
// Taramandal (planetarium): round hall with a dome
cyl(48,28,'#e6ddc8',1150,14,1025);add(new T.SphereGeometry(46,32,16,0,Math.PI*2,0,Math.PI/2),mat('#9fb8c8',{metalness:.7,roughness:.25}),1150,28,1025);box(26,22,12,'#7a3b2e',1150,11,1072);
board('तारामंडल  TARAMANDAL',1150,36,1080,100,'#1d2b53','#fff');
// Gorakhnath Mandir: white marble front, three shikharas, domes, flags and steps
{const W='#f2f0ea',X=450,Z=90;box(130,48,50,W,X,24,Z);box(134,4,54,'#222',X,50,Z);
 [-44,0,44].forEach(o=>{const h=o?52:44;cyl(9,h,W,X+o,52+h/2,Z-6,S,19);for(let t=1;t<5;t++)cyl(19-t*2.1,2,'#d5d1c6',X+o,52+t*h/5,Z-6);
  add(new T.SphereGeometry(11,20,10),mat(W),X+o,53+h,Z-6).scale.y=.5;add(new T.SphereGeometry(5),mat('#b8862b',{metalness:.8}),X+o,61+h,Z-6);cyl(.5,18,'#555',X+o,72+h,Z-6);box(9,5,.5,'#e23b1f',X+o+5,78+h,Z-6)});
 add(new T.SphereGeometry(20,24,12,0,7,0,1.6),mat(W),X,54,Z+14);
 box(84,4,22,'#c62828',X,23,Z+34);[-36,-13,13,36].forEach(o=>cyl(2.6,22,W,X+o,11,Z+40));[-25,0,25].forEach(o=>box(16,19,1,'#14100e',X+o,9.5,Z+26));
 board('श्री गोरखनाथ मन्दिर',X,40,Z+26,90,'#1a1a1a','#fff3c4');
 for(let t=0;t<3;t++)flat(120-t*8,8,'#d9d6ce',X,Z+62-t*7,1+t);
 [-68,68].forEach(o=>[48,70,92].forEach(d=>{cyl(1,26,W,X+o,13,Z+d);add(new T.SphereGeometry(3),mat('#ffe9a8'),X+o,28,Z+d);cyl(4,6,'#e8590c',X+o*.9,3,Z+d)}))}
// Central Academy: colourful balconies, entrance arch and name
{const Z=1285;['#f26b2a','#b9d63a','#f26b2a','#b9d63a'].forEach((col,i)=>{const px=850+i*40;box(40,72,36,col,px,36,Z);
  [6,28,50].forEach(h=>{box(26,13,1,'#6b4a2b',px,h+8,Z-19);box(40,2,8,'#f3e3b8',px,h+17,Z-22);box(40,1,1,'#dff3ee',px,h+7,Z-26);for(let r=-18;r<=18;r+=6)box(.7,7,.7,'#dff3ee',px+r,h+3.5,Z-26)})});
 box(76,70,36,'#f4d35e',1028,35,Z);[-30,30].forEach(o=>cyl(3,52,'#fff',1028+o,26,Z-30));box(72,4,20,'#f4d35e',1028,32,Z-26);
 const arc=add(new T.TorusGeometry(30,5,8,32,Math.PI),mat('#fbe7a1'),1028,54,Z-30);
 board('CENTRAL ACADEMY',1028,62,Z-37,66,'#fbe7a1','#7a1f16');box(30,18,30,'#f4d35e',990,81,Z);
 flat(240,34,'#b89b6e',940,1242,1);for(let px=830;px<1060;px+=16){if(Math.abs(px-950)<30)continue;cyl(3,6,'#222',px,3,1232);add(new T.SphereGeometry(4),mat(px%32?'#d62828':'#ffb703'),px,10,1232)}}
// Ramgarh Tal: Float restaurant, Naukayan platform and fountains
{const fl=new T.Group();fl.position.set(1430,0,855);S.add(fl);box(96,6,46,'#333',0,4,0,fl);
 [14,32,50].forEach(h=>{box(84,13,36,'#16242c',0,h,0,fl,{metalness:.6,roughness:.3});add(new T.BoxGeometry(90,1.6,42),new T.MeshBasicMaterial({color:'#2ee6e6'}),0,h+8,0,fl);for(let px=-42;px<=42;px+=14)add(new T.BoxGeometry(1,15,1),new T.MeshBasicMaterial({color:'#2ee6e6'}),px,h,19,fl)});
 board('FLOAT 24x7',1430,70,875,64,'#111','#ffd27a');
 cyl(42,6,'#c9806a',1550,4,950);flat(8,130,'#ddd',1550,1030,5);
 [[1640,900],[1575,815],[1660,960]].forEach(([px,pz])=>{cyl(9,4,'#555',px,3,pz);[-.3,-.15,0,.15,.3].forEach(t=>{const o=add(new T.CylinderGeometry(.4,1.8,70,6),new T.MeshBasicMaterial({color:'#e8f7ff',transparent:true,opacity:.65}),px+t*35,38,pz);o.rotation.z=-t;o.castShadow=false})})}
// Radisson hotel: dark tower with glass wings on a podium
{const X=1630,Z=405,glass=windows('#7fa8c9');box(130,30,60,'#4a4a4e',X,15,Z);
 add(new T.BoxGeometry(56,130,36),windows('#3a3b40'),X,95,Z);add(new T.BoxGeometry(30,115,32),glass,X-45,87,Z);add(new T.BoxGeometry(24,150,32),glass,X+42,105,Z);
 board('Radisson',X,148,Z-19,48,'#2f3034','#fff')}
const beam=add(new T.CylinderGeometry(22,22,200,20,1,true),new T.MeshBasicMaterial({color:'#ffdd00',transparent:true,opacity:.35,side:T.DoubleSide}),0,100,0);
const pool=[...Array(5)].map(()=>add(new T.SphereGeometry(10),mat('#ff70a6'),0,6,0));
const arrow=add(new T.ConeGeometry(5,16,4),new T.MeshBasicMaterial({color:'#ffdd00'}),0,0,0);
const cam=new T.Vector3(x-150,90,y);
const dots=[...Array(90)].map(()=>add(new T.CircleGeometry(4,12),new T.MeshBasicMaterial({color:'#ff9500'}),0,3,0));dots.forEach(o=>o.rotation.x=-Math.PI/2);
function showWay(){const pts=[],path=way();for(let i=1;i<path.length;i++){const[a1,b1]=path[i-1],[a2,b2]=path[i],n=Math.floor(Math.hypot(a2-a1,b2-b1)/28);for(let k=1;k<=n;k++)pts.push([a1+(a2-a1)*k/n,b1+(b2-b1)*k/n])}
 dots.forEach((o,i)=>{o.visible=!!pts[i];if(pts[i])o.position.set(pts[i][0],mode==='boat'?3:2.6,pts[i][1])})}
const VIEW=[['📍 See a place'],['Gorakhnath Mandir',450,250,-1],['Central Academy',950,1150,1],['Float and Ramgarh Tal',1430,700,1],['Radisson',1630,250,1],['Taramandal',1150,1150,-1],['Railway Station',920,700,-1],['Golghar Market',915,700,1]];
VIEW.forEach((v,i)=>$('see').add(new Option(v[0],i)));
$('see').onchange=()=>{const v=VIEW[$('see').value];$('see').value=0;$('see').blur();if(!v[1])return;
 if(run){say('Finish your task first, then visit places.');return}
 mode='walk';x=v[1];y=v[2];a=v[3]*Math.PI/2;setMode('bike');cam.set(x-Math.cos(a)*130,80,y-Math.sin(a)*130);say(`You are in front of: ${v[0]}.`)};
function guide(){const t=goal(),el=$('guide');el.hidden=!t;if(!t)return;el.style.top=c.offsetTop+8+'px';
 const path=way();let dist=0;for(let i=1;i<path.length;i++)dist+=Math.hypot(path[i][0]-path[i-1][0],path[i][1]-path[i-1][1]);
 const n=path.slice(1).find(p=>Math.hypot(p[0]-x,p[1]-y)>35)||path[path.length-1];let d=Math.atan2(n[1]-y,n[0]-x)-a;d=Math.atan2(Math.sin(d),Math.cos(d));
 const turn=Math.abs(d)<.6?'⬆️ Go straight':Math.abs(d)>2.5?'⬇️ Turn back':d>0?'➡️ Turn right':'⬅️ Turn left';
 const need=run.t[1]==='any'||mode==='boat'||run.t[1]===mode?'':` (switch to ${run.t[1]})`;
 el.textContent=`${turn}. ${mode==='boat'?'Lotus':t[2]}: ${Math.round(dist)} m${need}`}
let prev=clock;
function draw(){
 moveTraffic(clock-prev);prev=clock;
 const w=c.clientWidth,h=c.clientHeight;if(c.width!==Math.floor(w*R.getPixelRatio())||c.height!==Math.floor(h*R.getPixelRatio())){R.setSize(w,h,false);C.aspect=w/h;C.updateProjectionMatrix()}
 for(const k in G){G[k].visible=k===mode;G[k].position.set(x,1,y);G[k].rotation.y=-a}
 cam.lerp(new T.Vector3(x-Math.cos(a)*130,80,y-Math.sin(a)*130),.1);C.position.copy(cam);C.lookAt(x+Math.cos(a)*60,15,y+Math.sin(a)*60);
 sun.position.set(x+300,400,y+150);sun.target.position.set(x,0,y);
 sig.forEach(l=>l.material.color.set(red()?'#ff1f1f':'#22dd44'));
 pool.forEach((o,i)=>{o.visible=!!lotus[i];if(lotus[i])o.position.set(lotus[i][0],6,lotus[i][1])});
 const tg=run&&(mode==='boat'?lotus[0]:P[run.t[2][run.i]]);
 beam.visible=arrow.visible=!!tg;
 mini(tg);showWay();guide();$('map').style.top=c.offsetTop+8+'px';foe.visible=!!rival;if(rival){foe.position.set(rival.x,1,rival.y);const n=rival.path[0];if(n)foe.rotation.y=-Math.atan2(n[1]-rival.y,n[0]-rival.x)}
 if(tg){beam.position.set(tg[0],100,tg[1]);arrow.position.set(x,52,y);arrow.rotation.set(0,-Math.atan2(tg[1]-y,tg[0]-x),-Math.PI/2,'YXZ')}
 R.render(S,C);
 $('stat').textContent=`₹${money}`+(run?`  ⏱ ${Math.ceil(run.left)}s`:'');
}
setMode('bike');
let last=0;
requestAnimationFrame(function loop(n){update(Math.min(.05,(n-last)/1000));last=n;draw();requestAnimationFrame(loop)});
</script>
</body>
</html>
